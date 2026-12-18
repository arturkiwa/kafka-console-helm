# Wybór bramy wejściowej przy wdrożeniu Istio: uwagi do porównania kontrolerów

## Kontekst

Porównanie kontrolerów (Testy kontrolerów Ingress + API GatewayAPI) odpowiada na pytanie, **jak najtaniej przenieść obecne Ingressy** z wycofanego ingress-nginx.
Nie odpowiada na pytanie, **jaka brama pasuje do klastra, w którym będzie Istio**. To dwa różne pytania i mogą mieć różne odpowiedzi.

## Co pominięto

**Współpracę bramy z meshem.** Tego kryterium w ogóle nie ma w tabeli, a przy Istio decyduje.

- Brama spoza Istio (F5 NIC, F5 NGF) nic nie wie o meshu. Domyślnie wysyła ruch prosto na IP podów, z pominięciem serwisu.
- Skutek: ruch z bramy omija waypoint, czyli warstwę L7 Istio. Pierwszy serwis za bramą (zwykle frontend) nie ma w Istio i Kiali metryk HTTP, statusu zdrowia ani polityk L7 dla ruchu z zewnątrz. Sprawdzone na klastrze testowym.
- Można to obejść, przełączając bramę na adres serwisu (`nginx.org/use-cluster-ip` w F5 NIC, `useClusterIP` w `UpstreamSettingsPolicy` w NGF). Wtedy jednak brama ma jeden adres docelowy i przestają działać:
  - sticky sessions,
  - ponawianie żądań na innym podzie (`next-upstream`),
  - pasywne wycinanie wadliwych podów (`max-fails`).

  Sprawdzone na klastrze testowym (F5 NIC).
- Brama Istio ma do tego przewidziany mechanizm: etykieta `istio.io/ingress-use-waypoint=true` na serwisie lub namespace'ie kieruje ruch z wejścia przez waypoint (dokumentacja Istio, od 1.25). Sticky da się wtedy zrobić po stronie Istio (DestinationRule, `consistentHash` + `httpCookie`). Dokumentacja sama nazywa to jednak „soft session affinity”, więc **wymaga testu**.

## Co naciągnięto

1. **Istio oceniono przez stare API, a NGF przez nowe.**
   Dokument twierdzi, że Istio spełnia wymagania tylko własnymi CRD (VirtualService, DestinationRule, ServiceEntry, EnvoyFilter), „bez związku z Ingress API ani Gateway API”. To nieprawda. Istio implementuje Kubernetes Gateway API (Gateway + HTTPRoute) i według dokumentacji „intends to make it the default API for traffic management in the future”. Uczciwe porównanie to HTTPRoute w NGF z HTTPRoute w Istio.

2. **To samo obejście policzono raz na plus, raz na minus.**
   Gateway API nie umie przepisywać ścieżek i nagłówków z przechwyconymi grupami regex.
   - Przy NGF dokument sam to przyznaje (URLRewrite tylko ze stałymi wartościami, poprawka dopiero „obiecana” w kolejnej wersji, Host header zwraca 400). Obejściem jest `SnippetsFilter`, czyli wstrzyknięcie surowej konfiguracji nginx. Mimo to w tabeli NGF ma wszędzie „TAK” i ocenę „Niska/Średnia (1-3) manifestów”.
   - Przy Istio obejściem jest `EnvoyFilter`, czyli też surowa konfiguracja proxy. Tu ocena brzmi „skomplikowane, 4-5 manifestów, trudna migracja”.

3. **„Istio = 3 komponenty / 3 charty (base, istiod, gateway)” jako minus.**
   Skoro wdrażamy Istio dla mTLS, base i istiod i tak będą w klastrze. Bramy nie wdraża się osobno. Dokumentacja Istio: „In the default configuration, a gateway Deployment and Service is automatically provisioned based on the Gateway configuration.” Przy Istio w klastrze brama Istio to **zero dodatkowych komponentów**, a NGF to dodatkowy produkt.

4. **Sticky w NGF.**
   Dokument: sticky tylko przez `UpstreamSettingsPolicy`, „nie ma innej opcji”. Według aktualnej dokumentacji NGF sticky robi się polem `sessionPersistence` w HTTPRoute (`sticky cookie`). Ta funkcja:
   - jest z kanału eksperymentalnego Gateway API,
   - wymaga włączenia eksperymentalnych funkcji w NGF,
   - jest już oznaczona jako deprecated (przenoszona do innego zasobu).

   Rozwiązanie, na którym opiera się migracja, jest więc niestabilne.

## Co tracimy, wybierając bramę spoza Istio

| Obszar | Brama F5 (NGF / NIC) | Brama Istio |
|---|---|---|
| mTLS brama → aplikacja | tak, jeśli pod bramy jest w meshu ambient | tak |
| Metryki L7 ruchu wchodzącego w Istio i Kiali | nie, chyba że ClusterIP, ale wtedy bez sticky | tak (`ingress-use-waypoint`) |
| Sticky sessions | tak, ale wtedy bez metryk L7 w Istio | tak, „soft affinity” (do przetestowania) |
| Polityki L7 (autoryzacja, retry, timeouty) dla ruchu z zewnątrz | omijają waypoint | przez waypoint |
| Metryki samej bramy | open source: tylko liczniki połączeń i żądań, bez kodów odpowiedzi; pełne w NGINX Plus | standardowe metryki Istio |
| Aktywne health checki podów | tylko NGINX Plus | nie sprawdzono |
| Produkty do utrzymania | Istio + F5 | samo Istio |

## Co F5 daje naprawdę (dla uczciwości)

- F5 NIC pozwala przenieść obecne Ingressy z mniejszą liczbą zmian (jeden VirtualServer na usługę).
- F5 nie wymaga uczenia się Istio od strony routingu.
- Sticky, ponawianie i pasywne wycinanie wadliwych podów działają po staremu, o ile nie potrzebujemy metryk L7 z Istio.

## Wniosek

Jeśli Istio ma być w klastrze, wybór bramy musi uwzględniać współpracę z meshem. Porównanie tego nie robi, a Istio ocenia przez API, które samo Istio wycofuje na rzecz Gateway API. Przy brakującym kryterium wynik wypada na korzyść F5.

Rzetelny test: **F5 NGF vs brama Istio, oba na Gateway API (HTTPRoute), w klastrze z Istio ambient.** Na każdym sprawdzić:

1. sticky sessions,
2. metryki L7 ruchu wchodzącego (Prometheus i Kiali),
3. przepisywanie ścieżek i nagłówków z grupami regex,
4. Host header,
5. wycinanie wadliwych podów i ponawianie żądań.

## Źródła

- Istio, waypoint i ruch z bramy (`istio.io/ingress-use-waypoint`): https://istio.io/latest/docs/ambient/usage/waypoint/
- Istio Gateway API (automatyczne tworzenie bramy, Gateway API jako przyszły domyślny): https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/
- Istio DestinationRule (consistentHash, „soft session affinity”): https://istio.io/latest/docs/reference/config/networking/destination-rule/
- F5 NIC, adnotacje (`nginx.org/use-cluster-ip`, `max-fails`, `proxy-next-upstream`): https://docs.f5.com/nginx-ingress-controller/configuration/ingress-resources/advanced-configuration-with-annotations/
- F5 NIC, metryki Prometheus: https://docs.f5.com/nginx-ingress-controller/logging-and-monitoring/prometheus/
- NGINX Prometheus Exporter (podział metryk open source i Plus): https://github.com/nginx/nginx-prometheus-exporter
- NGF, session persistence: https://docs.f5.com/nginx-gateway-fabric/2/traffic-management/session-persistence/
- NGF, ruch na IP podów i `useClusterIP`: https://github.com/nginx/nginx-gateway-fabric/pull/5280
