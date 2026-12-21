# Istio ambient – tylko mTLS (instrukcja krok po kroku)

Cel: cały ruch między podami w klastrze szyfrowany (mTLS).
Bez bramy Istio, bez waypointów, bez trybu STRICT. Wejście do klastra zostaje na istniejącym ingress-nginx.
Metryki HTTP ruchu wchodzącego bierzemy z ingress-nginx.

Środowisko, dla którego to sprawdzono: Kubernetes z kubespray, CNI Cilium, IPv6 wyłączone na węzłach, Istio 1.32.1.

Wszystkie polecenia wykonujesz z maszyny, na której działa `kubectl` z dostępem do klastra.
W miejsca `<...>` wpisujesz swoje wartości.

---

## Krok 1. Przygotowanie Cilium

Istio ambient nie zadziała z domyślnymi ustawieniami Cilium. Trzeba zmienić dwie rzeczy w ConfigMapie `cilium-config`.

### 1.1. Sprawdź obecne ustawienia

```bash
kubectl -n kube-system get cm cilium-config -o yaml | grep -E 'cni-exclusive|kube-proxy-replacement|bpf-lb-sock-hostns-only|enable-bpf-masquerade'
```

### 1.2. Zmień ustawienia

```bash
kubectl -n kube-system edit cm cilium-config
```

W edytorze ustaw (wartości w cudzysłowie, bo to tekst):

| Klucz | Wartość | Po co |
|---|---|---|
| `cni-exclusive` | `"false"` | Inaczej Cilium kasuje konfigurację CNI Istio i pody nie wejdą do meshu. |
| `bpf-lb-sock-hostns-only` | `"true"` | Tylko jeśli `kube-proxy-replacement` jest włączone. Inaczej Cilium omija Istio przy ruchu na Service. |
| `enable-bpf-masquerade` | nie może być `"true"` | Według dokumentacji Istio psuje sondy zdrowia (health checks). |

Zapisz i wyjdź z edytora.

### 1.3. Zrestartuj Cilium (ustawienia czyta tylko przy starcie)

```bash
kubectl -n kube-system rollout restart ds/cilium
kubectl -n kube-system rollout status ds/cilium
```

Czekaj, aż wypisze `successfully rolled out`.

### 1.4. Utrwal to w kubespray

Ręczna zmiana zniknie przy następnym uruchomieniu kubespray. Te same ustawienia trzeba wpisać do zmiennych Cilium w inwentarzu kubespray.

---

## Krok 2. Pobranie istioctl

```bash
# sprawdź najnowszą wersję
curl -s https://api.github.com/repos/istio/istio/releases/latest | grep tag_name

# wpisz wersję z wyniku powyżej (np. 1.32.1)
export ISTIO_VERSION=1.32.1

# pobierz
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=$ISTIO_VERSION sh -

# zainstaluj binarkę
sudo install -m 0755 istio-$ISTIO_VERSION/bin/istioctl /usr/local/bin/istioctl

# sprawdź
istioctl version --remote=false
```

Ma wypisać wersję, którą pobrałeś.

---

## Krok 3. Instalacja Istio w trybie ambient

```bash
istioctl install --set profile=ambient -y
```

Profil `ambient` instaluje tylko trzy rzeczy: `istiod`, `istio-cni` i `ztunnel`. Żadnej bramy.

### 3.1. Wyłączenie IPv6 w ztunnel i istio-cni

Na klastrze z wyłączonym IPv6 ztunnel nie startuje z błędem
`os error 97 - address family not supported by protocol`.
Trzeba ustawić zmienną `IPV6_ENABLED=false` w ztunnel i w istio-cni:

```bash
kubectl -n istio-system set env ds/ztunnel IPV6_ENABLED=false
kubectl -n istio-system set env ds/istio-cni-node IPV6_ENABLED=false
```

Uwaga: ponowne `istioctl install` cofnie tę zmianę. Po każdym `istioctl install` lub aktualizacji Istio wykonaj te dwa polecenia jeszcze raz.

### 3.2. Sprawdź, czy wszystko działa

```bash
kubectl get pods -n istio-system
```

Wszystko ma mieć status `Running`:
- `istiod-...` – jeden lub więcej,
- `istio-cni-node-...` – po jednym na każdy węzeł,
- `ztunnel-...` – po jednym na każdy węzeł.

Jeśli coś nie jest `Running`, zobacz log:

```bash
kubectl logs -n istio-system <nazwa-poda>
```

---

## Krok 4. Ingress-nginx bez hostNetwork

Pod z `hostNetwork: true` nie może wejść do meshu ambient. Bez tego ruch od ingressu do aplikacji nie będzie szyfrowany.

### 4.1. Sprawdź

```bash
kubectl get pods -n nginx-ingress-controller -o yaml | grep hostNetwork
```

Jeśli widzisz `hostNetwork: true` – wykonaj 4.2. Jeśli nic albo `false` – przejdź do kroku 5.

### 4.2. Wyłącz hostNetwork

```bash
kubectl get deploy,ds -n nginx-ingress-controller
kubectl -n nginx-ingress-controller edit ds <nazwa>     # albo: edit deploy <nazwa>
```

W `spec.template.spec` zmień `hostNetwork: true` na `hostNetwork: false` (albo usuń tę linię).
Zapisz i wyjdź.

Bez hostNetwork nginx nie słucha już bezpośrednio na porcie węzła. Musi być wystawiony inaczej: Service typu `LoadBalancer`, `NodePort` albo `hostPort` w kontenerze. Sprawdź, czy strona dalej działa z zewnątrz:

```bash
curl -I http://<twoja-domena>/
```

### 4.3. Utrwal to w kubespray

Tak jak w kroku 1.4: ręczna zmiana zniknie po następnym uruchomieniu kubespray. Znajdź zmienną:

```bash
grep -rn host_network roles/kubernetes-apps/ingress_controller/ inventory/
```

---

## Krok 5. Włączenie mTLS dla namespace'ów

Jedna etykieta na namespace. Restart podów nie jest potrzebny.

```bash
# każdy namespace z aplikacjami
kubectl label namespace <app-ns> istio.io/dataplane-mode=ambient

# namespace ingressu
kubectl label namespace nginx-ingress-controller istio.io/dataplane-mode=ambient
```

Wyłączenie pojedynczego poda z meshu (gdyby było trzeba): etykieta `istio.io/dataplane-mode=none` na podzie.

---

## Krok 6. Sprawdzenie, czy mTLS działa

### 6.1. Czy pody są w meshu

```bash
istioctl ztunnel-config workloads | grep <app-ns>
istioctl ztunnel-config workloads | grep nginx-ingress-controller
```

W kolumnie `PROTOCOL` ma być `HBONE`. Jeśli jest `TCP` – pod nie jest w meshu, zobacz sekcję „Problemy”.

### 6.2. Czy ruch idzie po mTLS

Puść jakiś ruch do aplikacji (np. otwórz stronę w przeglądarce), potem:

```bash
# na którym węźle stoi pod aplikacji
kubectl get pods -n <app-ns> -o wide

# który ztunnel stoi na tym węźle
kubectl get pods -n istio-system -o wide | grep ztunnel

# log tego ztunnela
kubectl logs -n istio-system <ztunnel-z-tego-węzła> | grep "connection complete"
```

W liniach `connection complete` mają być:
- `src.identity="spiffe://..."` i `dst.identity="spiffe://..."` – tożsamości obu stron,
- `dst.addr=...:15008` – port 15008 to szyfrowany tunel.

To znaczy, że mTLS działa.

---

## Krok 7. Metryki HTTP z ingress-nginx

Istio bez waypointa daje tylko metryki TCP (`istio_tcp_*`). Metryki HTTP ruchu wchodzącego bierzemy z ingress-nginx.

### 7.1. Włączenie (instalacja z manifestów / kubespray)

```bash
kubectl -n nginx-ingress-controller edit ds <nazwa>     # albo: edit deploy <nazwa>
```

Dopisz:

```yaml
spec:
  template:
    metadata:
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "10254"
    spec:
      containers:
      - name: controller
        args:
        - ...                          # istniejące argumenty zostają
        - --enable-metrics=true
        ports:
        - name: prometheus
          containerPort: 10254
```

Jeśli Prometheus zbiera metryki przez Service, dodaj w Service kontrolera port:

```yaml
  - name: prometheus
    port: 10254
    targetPort: prometheus
```

### 7.2. Sprawdzenie

```bash
kubectl -n nginx-ingress-controller port-forward <pod-kontrolera> 10254:10254
# w drugim terminalu:
curl -s localhost:10254/metrics | grep nginx_ingress_controller_requests
```

Najważniejsze metryki:
- `nginx_ingress_controller_requests` – liczba żądań,
- `nginx_ingress_controller_request_duration_seconds` – czas obsługi,
- `nginx_ingress_controller_response_size`, `nginx_ingress_controller_request_size` – rozmiary.

Utrwal w kubespray tak jak w krokach 1.4 i 4.3.

---

## Czego NIE robimy i dlaczego

| Rzecz | Dlaczego nie |
|---|---|
| Tryb STRICT (`PeerAuthentication`) | Nie jest potrzebny: ruch w meshu i tak jest szyfrowany. STRICT tylko odrzuca ruch spoza meshu. |
| Waypoint (L7 Istio) | Ruch z nginx idzie na IP podów. Waypoint go wtedy widzi, ale w metrykach etykiety celu (`destination_*`) są `unknown` (Istio 1.32.1, por. istio/istio#53593). Przełączenie nginx na Service (`service-upstream`) psuje sticky sessions. |
| Brama Istio | Wejście zostaje na ingress-nginx. |

---

## Problemy, które już wystąpiły, i rozwiązania

| Objaw | Przyczyna | Rozwiązanie |
|---|---|---|
| ztunnel nie startuje: `os error 97 - address family not supported by protocol` | Wyłączone IPv6 na węzłach | Krok 3.1 |
| Pody w namespace z etykietą mają `TCP` zamiast `HBONE` | `cni-exclusive: "true"` w Cilium | Krok 1 |
| Pody ingressu mają `TCP`, choć namespace ma etykietę | `hostNetwork: true` w nginx | Krok 4 |
| Waypoint nie dostaje ruchu kierowanego na Service | Cilium bez `bpf-lb-sock-hostns-only: "true"` | Krok 1 |
| `kubectl get gateway` nic nie pokazuje | Nazwa `gateway` jest dwuznaczna (Istio ma własny zasób) | `kubectl get gateways.gateway.networking.k8s.io -A` |

Ogólna diagnostyka, gdy pod nie wchodzi do meshu:

```bash
kubectl get ns <ns> --show-labels                                  # ma być istio.io/dataplane-mode=ambient
kubectl get pods -n <ns> --show-labels | grep dataplane-mode       # nie może być =none
kubectl get pods -n <ns> -o yaml | grep hostNetwork                # nie może być true
kubectl get pods -n istio-system -o wide                           # wszystko Running
kubectl logs -n istio-system <istio-cni-node-z-węzła-poda> | tail -50
```

---

## Wycofanie (deinstalacja)

```bash
# 1. zdejmij etykiety z namespace'ów
kubectl label namespace <app-ns> istio.io/dataplane-mode-
kubectl label namespace nginx-ingress-controller istio.io/dataplane-mode-

# 2. odinstaluj Istio
istioctl uninstall --purge -y
kubectl delete namespace istio-system
```

Ustawień Cilium i nginx nie trzeba cofać: działają też bez Istio.

---

## Dodatek: gdyby na klastrze było stare Istio (np. z sidecarami)

Zrób to przed krokiem 3.

```bash
# 1. co jest zainstalowane
helm list -A | grep -i istio
kubectl get istiooperator -A 2>/dev/null
kubectl get ns -L istio-injection -L istio.io/rev

# 2. usuń STRICT, jeśli jest
kubectl get peerauthentication -A
kubectl delete peerauthentication -n <ns> <nazwa>

# 3. zdejmij sidecary
kubectl label ns <ns> istio-injection-
kubectl label ns <ns> istio.io/rev-
kubectl rollout restart deploy,statefulset,daemonset -n <ns>

# 4. odinstaluj stare Istio (wariant zależny od sposobu instalacji)
istioctl uninstall --purge -y                    # jeśli z istioctl
# helm uninstall <release> -n istio-system       # jeśli z Helma, każdy release
kubectl delete ns istio-system

# 5. usuń CRD Istio (skasuje WSZYSTKIE obiekty Istio: VirtualService, DestinationRule itd.)
kubectl get crd -o name | grep 'istio.io' | xargs -r kubectl delete
```

---

## Źródła

- Istio – Verify mutual TLS: https://istio.io/latest/docs/ambient/usage/verify-mtls-enabled/
- Istio – Platform prerequisites (Cilium): https://istio.io/latest/docs/ambient/install/platform-prerequisites/
- Istio – Waypoint proxies: https://istio.io/latest/docs/ambient/usage/waypoint/
- Cilium – Integration with Istio: https://docs.cilium.io/en/latest/network/servicemesh/istio/
- ingress-nginx – Monitoring: https://kubernetes.github.io/ingress-nginx/user-guide/monitoring/
- ztunnel – zmienna IPV6_ENABLED: https://raw.githubusercontent.com/istio/ztunnel/master/src/config.rs
- istio/istio#53593 (unknown w metrykach waypointa): https://github.com/istio/istio/issues/53593
