# Istio ambient przez Helm – tylko mTLS, odporne na upgrade i drain węzłów

Cel: to samo co w instrukcji z istioctl (`istio-ambient-instrukcja.md`):
- cały ruch między podami w klastrze szyfrowany (mTLS),
- bez bramy Istio, bez waypointów, bez trybu STRICT,
- wejście zostaje na ingress-nginx, metryki HTTP z ingress-nginx.

Do tego: **upgrade Istio i drenowanie węzłów bez zrywania ruchu.**

Środowisko: Kubernetes z kubespray, CNI Cilium, IPv6 wyłączone na węzłach, Istio 1.32.x.
Wszystko, co tu jest, pochodzi z dokumentacji Istio i z plików chartów Istio 1.32 (źródła na końcu).

W miejsca `<...>` wpisujesz swoje wartości.

---

## Jak to działa przy restartach – przeczytaj raz, potem rób kroki

Istio ambient ma trzy elementy. Każdy zachowuje się inaczej przy restarcie:

| Element | Co to | Co się dzieje, gdy restartuje |
|---|---|---|
| `istiod` | Mózg (konfiguracja, certyfikaty). Deployment. | Przy 1 replice chwila bez istiod. Przy 2+ replikach i PDB – nic, zawsze jedna działa. |
| `istio-cni` | Agent na każdym węźle, wpina nowe pody do meshu. DaemonSet. | Według dokumentacji: **nowe pody na tym węźle nie wystartują**, dopóki agent nie wróci. Działające pody działają dalej. |
| `ztunnel` | Szyfruje ruch, jeden na węzeł. DaemonSet. | Według dokumentacji: **krótka przerwa w całym ruchu meshu na tym węźle**, zrywa długie połączenia TCP. |

Zalecenie z dokumentacji Istio: **przed restartem ztunnel na węźle – opróżnij węzeł (cordon + drain).**
Wtedy na węźle nie ma aplikacji, więc restart ztunnel i istio-cni nikomu nie przeszkadza.

Jak to osiągamy w tej instrukcji:

1. **istiod: 2 repliki, na różnych węzłach, z PDB.** Drain węzła nigdy nie zabierze obu naraz.
2. **ztunnel i istio-cni: strategia aktualizacji `OnDelete`.** `helm upgrade` zmienia tylko definicję, ale **nie restartuje** podów. Nowa wersja wchodzi na węzeł dopiero wtedy, gdy Ty usuniesz stary pod – czyli po opróżnieniu węzła. Ty decydujesz kiedy i na którym węźle.
3. **Zwykły drain węzła (bez upgrade'u Istio)** nie rusza ztunnel ani istio-cni, bo to DaemonSety (`kubectl drain --ignore-daemonsets`). Aplikacje zostają przeniesione, ztunnel zostaje do końca. Oba mają priorytet `system-node-critical` (ustawiony w chartach na sztywno).

---

## Krok 1. Przygotowanie Cilium

Identycznie jak w instrukcji z istioctl.

```bash
kubectl -n kube-system get cm cilium-config -o yaml | grep -E 'cni-exclusive|kube-proxy-replacement|bpf-lb-sock-hostns-only|enable-bpf-masquerade'
kubectl -n kube-system edit cm cilium-config
```

| Klucz | Wartość | Po co |
|---|---|---|
| `cni-exclusive` | `"false"` | Inaczej Cilium kasuje konfigurację CNI Istio. |
| `bpf-lb-sock-hostns-only` | `"true"` | Tylko jeśli `kube-proxy-replacement` jest włączone. Inaczej Cilium omija Istio przy ruchu na Service. |
| `enable-bpf-masquerade` | nie może być `"true"` | Według dokumentacji Istio psuje sondy zdrowia. |

```bash
kubectl -n kube-system rollout restart ds/cilium
kubectl -n kube-system rollout status ds/cilium
```

Utrwal te ustawienia w zmiennych Cilium w kubespray – ręczna zmiana zniknie przy następnym uruchomieniu kubespray.

---

## Krok 2. Narzędzia

### 2.1. Helm

Wymagany Helm 3.6 lub nowszy (Helm 4 też jest wspierany).

```bash
helm version
```

### 2.2. istioctl (tylko do sprawdzania, nie do instalacji)

Przyda się do `precheck` przed upgrade'em i do sprawdzania mTLS. Wersja ta sama co charty.

```bash
export ISTIO_VERSION=1.32.1
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=$ISTIO_VERSION sh -
sudo install -m 0755 istio-$ISTIO_VERSION/bin/istioctl /usr/local/bin/istioctl
istioctl version --remote=false
```

### 2.3. Repozytorium chartów Istio

```bash
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update
helm search repo istio/istiod --versions | head      # dostępne wersje
```

---

## Krok 3. Pliki z ustawieniami (values)

Ustawienia trzymamy w plikach, nie w `--set`. Dzięki temu przy każdym upgrade podajesz te same pliki i nic nie ginie.

Utwórz katalog, np. `~/istio-helm/`, i w nim trzy pliki.

### 3.1. `values-istiod.yaml`

```yaml
# 2 repliki istiod minimum (autoskalowanie zostaje, max 5).
# Przy autoscaleMin > 1 chart sam tworzy PodDisruptionBudget z minAvailable: 1,
# więc drain węzła nigdy nie zabierze obu replik naraz.
autoscaleEnabled: true
autoscaleMin: 2
autoscaleMax: 5

pdb:
  minAvailable: 1

# Repliki na różnych węzłach (inaczej obie mogą wylądować na jednym
# i drain tego węzła i tak je zabierze).
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: istiod
```

Uwaga: `DoNotSchedule` wymaga co najmniej 2 węzłów, na których istiod może stanąć. Przy 1 węźle druga replika nie wystartuje.

### 3.2. `values-cni.yaml`

```yaml
# Klaster bez IPv6 – wyłącz IPv6 w istio-cni
# (chart zamienia to na zmienną AMBIENT_IPV6=false).
ambient:
  ipv6: false

# Nie restartuj podów istio-cni automatycznie przy helm upgrade.
# Nowa wersja wchodzi na węzeł dopiero po ręcznym usunięciu starego poda (krok 9).
updateStrategy:
  type: OnDelete
```

### 3.3. `values-ztunnel.yaml`

```yaml
# Klaster bez IPv6 – bez tego ztunnel nie startuje
# (błąd: os error 97 - address family not supported by protocol).
env:
  IPV6_ENABLED: "false"

# Nie restartuj podów ztunnel automatycznie przy helm upgrade.
# Nowa wersja wchodzi na węzeł dopiero po ręcznym usunięciu starego poda (krok 9).
updateStrategy:
  type: OnDelete

# Ile sekund ztunnel ma przy wyłączaniu na dokończenie otwartych połączeń
# (ztunnel używa tej wartości minus 1 s). Domyślnie 30.
# Zwiększ, jeśli masz długie połączenia, które powinny się spokojnie zamknąć.
terminationGracePeriodSeconds: 30
```

---

## Krok 4. Instalacja

Kolejność jest ważna. Każde polecenie czeka (`--wait`), aż element wstanie.

```bash
cd ~/istio-helm
export ISTIO_VERSION=1.32.1

# 1. CRD i zasoby bazowe – zawsze pierwsze
helm install istio-base istio/base -n istio-system --create-namespace \
  --version $ISTIO_VERSION --wait

# 2. istiod
helm install istiod istio/istiod -n istio-system \
  --version $ISTIO_VERSION --set profile=ambient -f values-istiod.yaml --wait

# 3. istio-cni
helm install istio-cni istio/cni -n istio-system \
  --version $ISTIO_VERSION --set profile=ambient -f values-cni.yaml --wait

# 4. ztunnel
helm install ztunnel istio/ztunnel -n istio-system \
  --version $ISTIO_VERSION -f values-ztunnel.yaml --wait
```

`--set profile=ambient` jest przy istiod i istio-cni (tak podaje dokumentacja). Przy ztunnel go nie ma.

---

## Krok 5. Sprawdzenie instalacji

```bash
helm ls -n istio-system
```
Mają być 4 pozycje: `istio-base`, `istiod`, `istio-cni`, `ztunnel`, wszystkie `deployed`.

```bash
kubectl get pods -n istio-system -o wide
```
Wszystko `Running`:
- `istiod-...` – **2 sztuki, na różnych węzłach** (kolumna NODE),
- `istio-cni-node-...` – po jednej na węzeł,
- `ztunnel-...` – po jednej na węzeł.

```bash
kubectl get pdb -n istio-system
```
Ma być PDB `istiod` z `MIN AVAILABLE 1` i `ALLOWED DISRUPTIONS 1`.

```bash
kubectl get ds -n istio-system -o custom-columns=NAME:.metadata.name,STRATEGY:.spec.updateStrategy.type
```
Oba DaemonSety: `OnDelete`.

```bash
kubectl get ds ztunnel -n istio-system -o yaml | grep -A1 IPV6_ENABLED
kubectl get cm -n istio-system -o yaml | grep AMBIENT_IPV6
```
Ma być `"false"`.

---

## Krok 6. Ingress-nginx bez hostNetwork

Identycznie jak w instrukcji z istioctl. Pod z `hostNetwork: true` nie wejdzie do meshu.

```bash
kubectl get pods -n nginx-ingress-controller -o yaml | grep hostNetwork
```

Jeśli `hostNetwork: true`:

```bash
kubectl get deploy,ds -n nginx-ingress-controller
kubectl -n nginx-ingress-controller edit ds <nazwa>     # albo: edit deploy <nazwa>
```

W `spec.template.spec` ustaw `hostNetwork: false`. Nginx musi być wtedy wystawiony przez Service `LoadBalancer`/`NodePort` albo `hostPort`. Sprawdź z zewnątrz:

```bash
curl -I http://<twoja-domena>/
```

Utrwal w kubespray:

```bash
grep -rn host_network roles/kubernetes-apps/ingress_controller/ inventory/
```

---

## Krok 7. Włączenie mTLS dla namespace'ów

```bash
kubectl label namespace <app-ns> istio.io/dataplane-mode=ambient
kubectl label namespace nginx-ingress-controller istio.io/dataplane-mode=ambient
```

Restart podów nie jest potrzebny.

### Sprawdzenie

```bash
istioctl ztunnel-config workloads | grep <app-ns>
istioctl ztunnel-config workloads | grep nginx-ingress-controller
```
Kolumna `PROTOCOL`: `HBONE`.

Puść ruch do aplikacji, potem:

```bash
kubectl get pods -n <app-ns> -o wide                         # węzeł poda
kubectl get pods -n istio-system -o wide | grep ztunnel      # ztunnel na tym węźle
kubectl logs -n istio-system <ztunnel-z-tego-węzła> | grep "connection complete"
```
W liniach mają być `src.identity="spiffe://..."`, `dst.identity="spiffe://..."` i `dst.addr=...:15008`.

---

## Krok 8. Metryki HTTP z ingress-nginx

Identycznie jak w instrukcji z istioctl, krok 7: `--enable-metrics=true`, port 10254, adnotacje `prometheus.io/scrape: "true"` i `prometheus.io/port: "10254"`.

```bash
kubectl -n nginx-ingress-controller port-forward <pod-kontrolera> 10254:10254
curl -s localhost:10254/metrics | grep nginx_ingress_controller_requests
```

---

## Krok 9. Upgrade Istio bez przerw w ruchu

Kolejność według dokumentacji Istio: **base → istiod → istio-cni → ztunnel**.
Control plane (istiod) zawsze przed istio-cni i ztunnel. Różnica wersji maksymalnie jedna wersja minor (np. 1.32 → 1.33, nie 1.32 → 1.34).

### 9.1. Przygotowanie

```bash
export ISTIO_VERSION=<nowa-wersja>        # np. 1.33.0

# nowy istioctl w tej samej wersji (krok 2.2), potem:
istioctl x precheck
```
Ma wypisać: `No issues found when checking the cluster. Istio is safe to install or upgrade!`

```bash
helm repo update istio
cd ~/istio-helm
```

### 9.2. base i istiod (bez przerwy w ruchu)

```bash
helm upgrade istio-base istio/base -n istio-system --version $ISTIO_VERSION

helm upgrade istiod istio/istiod -n istio-system \
  --version $ISTIO_VERSION --set profile=ambient -f values-istiod.yaml --wait
```

istiod ma 2 repliki, więc wymiana odbywa się stopniowo i zawsze jakaś działa.

```bash
kubectl get pods -n istio-system -l app=istiod -o wide      # nowe pody Running
```

### 9.3. istio-cni i ztunnel – tylko definicja, bez restartu

```bash
helm upgrade istio-cni istio/cni -n istio-system \
  --version $ISTIO_VERSION --set profile=ambient -f values-cni.yaml

helm upgrade ztunnel istio/ztunnel -n istio-system \
  --version $ISTIO_VERSION -f values-ztunnel.yaml
```

Bez `--wait`: dzięki `OnDelete` pody i tak się teraz nie zrestartują. Na węzłach dalej działa stara wersja – to jest w porządku.

### 9.4. Wymiana na węzłach – jeden węzeł na raz

Dla **każdego** węzła po kolei:

```bash
NODE=<nazwa-węzła>

# 1. zablokuj nowe pody na węźle i przenieś z niego aplikacje
kubectl cordon $NODE
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data

# 2. zobacz pody Istio na tym węźle
kubectl get pods -n istio-system -o wide --field-selector spec.nodeName=$NODE

# 3. usuń stare pody istio-cni i ztunnel z tego węzła (nazwy z wyniku powyżej)
kubectl delete pod -n istio-system <istio-cni-node-xxxxx> <ztunnel-xxxxx>

# 4. poczekaj, aż nowe wstaną (Running, READY 1/1)
kubectl get pods -n istio-system -o wide --field-selector spec.nodeName=$NODE -w
#    Ctrl+C, gdy oba są Running

# 5. odblokuj węzeł
kubectl uncordon $NODE
```

Dopiero gdy węzeł jest odblokowany i aplikacje na nim wstały – następny węzeł.

Dlaczego tak: drain przenosi aplikacje na inne węzły, gdzie ztunnel działa bez zmian. Na pustym węźle restart ztunnel i istio-cni nikogo nie dotyka.

`kubectl drain` szanuje PodDisruptionBudgety. Jeśli drain stoi i czeka – któraś aplikacja (albo istiod) ma PDB, który nie pozwala zabrać kolejnego poda. Sprawdź `kubectl get pdb -A`.

### 9.5. Sprawdzenie po upgrade

```bash
helm ls -n istio-system                                  # nowa wersja chartów
kubectl get pods -n istio-system -o wide                 # wszystko Running
istioctl version                                         # wszystkie elementy w nowej wersji
istioctl ztunnel-config workloads | grep <app-ns>        # HBONE
```

---

## Krok 10. Zwykły drain węzła (bez upgrade'u Istio)

Np. aktualizacja systemu, restart maszyny, kubespray:

```bash
kubectl cordon <węzeł>
kubectl drain <węzeł> --ignore-daemonsets --delete-emptydir-data
# ... prace na węźle / restart ...
kubectl uncordon <węzeł>
```

Nic specjalnego dla Istio:
- ztunnel i istio-cni to DaemonSety – drain ich nie rusza, zostają do końca,
- istiod ma PDB – drain zabierze najwyżej jedną replikę, druga działa,
- po restarcie węzła istio-cni i ztunnel startują same; dopóki istio-cni nie wstanie, nowe pody na tym węźle czekają (zachowanie opisane w dokumentacji – to normalne).

---

## Czego NIE robimy i dlaczego

| Rzecz | Dlaczego nie |
|---|---|
| Tryb STRICT | Ruch w meshu i tak jest szyfrowany. STRICT tylko odrzuca ruch spoza meshu. |
| Waypoint (L7 Istio) | Ruch z nginx idzie na IP podów, waypoint daje wtedy `unknown` w etykietach celu (Istio 1.32.1, istio/istio#53593). Przełączenie nginx na Service psuje sticky sessions. |
| CRD Gateway API | Potrzebne tylko do waypointów i bram. |
| Brama Istio (`istio/gateway`) | Wejście zostaje na ingress-nginx. |
| Rewizje (`revision`) dla ztunnel | Według dokumentacji upgrade ztunnel przerywa ruch na węźle **nawet z rewizjami**. Drain węzła załatwia to prościej. |

---

## Problemy, które już wystąpiły, i rozwiązania

| Objaw | Przyczyna | Rozwiązanie |
|---|---|---|
| ztunnel nie startuje: `os error 97 - address family not supported by protocol` | Wyłączone IPv6 | `values-ztunnel.yaml`: `env.IPV6_ENABLED: "false"`, `values-cni.yaml`: `ambient.ipv6: false` |
| Pody w namespace z etykietą mają `TCP` zamiast `HBONE` | `cni-exclusive: "true"` w Cilium | Krok 1 |
| Pody ingressu mają `TCP` | `hostNetwork: true` w nginx | Krok 6 |
| Ruch na Service omija Istio | Cilium bez `bpf-lb-sock-hostns-only: "true"` | Krok 1 |
| Druga replika istiod `Pending` | Tylko 1 węzeł dostępny dla istiod, a `DoNotSchedule` | Więcej węzłów albo `whenUnsatisfiable: ScheduleAnyway` |
| `kubectl drain` stoi | PDB jakiejś aplikacji lub istiod nie pozwala zabrać poda | `kubectl get pdb -A` |

Diagnostyka, gdy pod nie wchodzi do meshu:

```bash
kubectl get ns <ns> --show-labels                                  # istio.io/dataplane-mode=ambient
kubectl get pods -n <ns> --show-labels | grep dataplane-mode       # nie może być =none
kubectl get pods -n <ns> -o yaml | grep hostNetwork                # nie może być true
kubectl get pods -n istio-system -o wide                           # wszystko Running
kubectl logs -n istio-system <istio-cni-node-z-węzła-poda> | tail -50
```

---

## Deinstalacja

Kolejność według dokumentacji Istio. **Najpierw** zdejmij etykiety, póki ztunnel i istio-cni jeszcze działają – inaczej pody mogą stracić łączność.

```bash
# 1. wyjmij namespace'y z meshu
kubectl label namespace <app-ns> istio.io/dataplane-mode-
kubectl label namespace nginx-ingress-controller istio.io/dataplane-mode-

# 2. odinstaluj w tej kolejności
helm ls -n istio-system
helm delete ztunnel -n istio-system
helm delete istio-cni -n istio-system
helm delete istiod -n istio-system
helm delete istio-base -n istio-system

# 3. CRD Istio – Helm ich nie usuwa (skasuje WSZYSTKIE obiekty Istio)
kubectl get crd -oname | grep --color=never 'istio.io' | xargs kubectl delete

# 4. namespace
kubectl delete namespace istio-system
```

---

## Źródła

- Istio – instalacja ambient przez Helm: https://istio.io/latest/docs/ambient/install/helm/
- Istio – upgrade ambient przez Helm (ztunnel, istio-cni, drain): https://istio.io/latest/docs/ambient/upgrade/helm/
- Istio – Platform prerequisites (Cilium): https://istio.io/latest/docs/ambient/install/platform-prerequisites/
- Istio – Verify mutual TLS: https://istio.io/latest/docs/ambient/usage/verify-mtls-enabled/
- Chart istiod (autoscaleMin, pdb, topologySpreadConstraints): https://raw.githubusercontent.com/istio/istio/release-1.32/manifests/charts/istio-control/istio-discovery/values.yaml
- Chart istiod – szablon PDB: https://raw.githubusercontent.com/istio/istio/release-1.32/manifests/charts/istio-control/istio-discovery/templates/poddisruptionbudget.yaml
- Chart ztunnel (env, updateStrategy, terminationGracePeriodSeconds): https://raw.githubusercontent.com/istio/istio/release-1.32/manifests/charts/ztunnel/values.yaml
- Chart istio-cni (ambient.ipv6, updateStrategy): https://raw.githubusercontent.com/istio/istio/release-1.32/manifests/charts/istio-cni/values.yaml
- Cilium – Integration with Istio: https://docs.cilium.io/en/latest/network/servicemesh/istio/
- ingress-nginx – Monitoring: https://kubernetes.github.io/ingress-nginx/user-guide/monitoring/
- ztunnel – zmienna IPV6_ENABLED: https://raw.githubusercontent.com/istio/ztunnel/master/src/config.rs
