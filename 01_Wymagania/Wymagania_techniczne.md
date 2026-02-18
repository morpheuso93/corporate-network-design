Tłumaczenie wymagań biznesowych na język techniczny.

# Wymagania techniczne

## 1. Dostępność (Availability)
- Sieć rdzeniowa: 99.99% (redundancja sprzętowa)
- Sieć dostępowa: 99.9% (redundancja łączy)
- Czas reakcji na awarię: <15 minut (on-call IT)

## 2. Przepustowość
- Łącze internetowe: Główne: 10 Gbps łącze światłowodowe symetryczne, Awaryjne: 1 Gbps symetryczne (failover LTE)
- Połączenie między budynkami: 10 Gbps światłowód (rezerwacja 50%)
- Sieć wewnętrzna: 1 Gbps do biurek, 10 Gbps do serwerów

## 3. Bezpieczeństwo
- Segmentacja na VLANy (min. 10 wydzielonych sieci)
- Szyfrowanie danych w tranzycie (IPsec, TLS 1.3)
- Monitoring ruchu (NetFlow, logi syslog)
- Backup: kopia co 4h, retention 30 dni

## 4. Skalowalność
- Możliwość dodania 100 nowych użytkowników bez wymiany sprzętu
- Gotowość na IPv6 (dual-stack)