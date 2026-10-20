# Porównanie IBM MQ z 10 open-source'owymi alternatywami

> **53 kryteria porównawcze.** Wartości przepustowości, latencji i rozmiarów pakietów są orientacyjne — zależą od sprzętu, konfiguracji i wersji. Przed decyzją zalecane są własne testy obciążeniowe (np. OpenMessaging Benchmark).

**Systemy porównywane:** IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto


## Informacje ogólne

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Licencja** | Komercyjna (IBM, płatna) | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 | Apache 2.0 |
| **Język implementacji** | Java/C++ | Java | Java | Java/Scala | Erlang | Java | Go | C | Erlang | C |
| **Rok pierwszego wydania** | 1993 | 2004 | 2015 | 2011 | 2007 | 2016 | 2020 | 2018 | 2016 | 2010 |
| **Protokół natywny** | MQI (własny), JMS | OpenWire, JMS | AMQP/JMS/Core | własny (TCP) | AMQP 0-9-1 | własny (TCP/binarny) | własny (text/TCP) | RESP (Redis) | MQTT | MQTT |
| **Model danych** | kolejka + topic | kolejka + topic | kolejka + topic (anycast/multicast) | topic + partycje | exchange → kolejka | topic + subskrypcje | stream + consumer | strumień klucz-wartość | topic MQTT | topic MQTT |

## Pakiet i wdrożenie

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Wielkość pakietu instalacyjnego** | ~1 GB+ (cały pakiet) | ~60 MB | ~65 MB | ~100 MB (binarka) | ~20 MB (broker) + Erlang ~60 MB | ~400 MB | ~20 MB (jeden binarny) | ~5 MB | ~50 MB | ~1 MB |
| **Wymagane zależności runtime** | własny runtime | JVM | JVM | JVM | Erlang/OTP | JVM (ZooKeeper/BookKeeper) | brak | brak | Erlang/OTP | brak |
| **Wielkość obrazu Docker (orientacyjnie)** | brak oficjalnego OSS | ~500 MB | ~500 MB | ~500 MB | ~150 MB | ~1,5 GB | ~30 MB | ~50 MB | ~200 MB | ~10 MB |
| **RAM minimalna (kontekst testowy)** | ~1 GB+ | ~512 MB | ~512 MB | ~1 GB | ~200 MB | ~2 GB | ~50 MB | ~50 MB | ~300 MB | ~10 MB |
| **Instalacja** | instalator IBM, ciężki | rozpakować + JVM | rozpakować + JVM | rozpakować + JVM, ZooKeeper/KRaft | pakiet OS + Erlang | rozpakować, klaster skomplikowany | 1 plik binarny | 1 plik binarny / pakiet | pakiet / Docker | pakiet / 1 plik binarny |
| **Konteneryzacja (gotowy Docker)** | – (brak oficjalnego obrazu OSS) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Kubernetes (operator/Helm)** | – | częściowo | częściowo | ✔ (Strimzi) | ✔ (Cluster Operator) | ✔ | ✔ (NATS Operator) | ✔ (Redis Operator) | ✔ (EMQX Operator) | częściowo |

## Wiadomości

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Maks. rozmiar wiadomości (domyślny)** | 100 MB (praktycznie bez limitu) | ~4 MB | ~4 MB | 1 MB | 128 MB (64 MB przed 3.13) | 5 MB | 1 MB | 512 MB (ale RAM!) | 256 MB | ~256 MB |
| **Dopasowanie do dużych plików / transferu plików** | bardzo dobre (tradycja file transfer) | słabe | słabe | chunking / claim-check pattern | słabe | słabe | słabe | słabe | słabe | słabe |
| **Format wiadomości** | bajty + nagłówek MQ (MQMD) | bajty + właściwości JMS | bajty + właściwości | bajty (klucz, wartość) | bajty + atrybuty AMQP | bajty + metadane | bajty | pola tekstowe/hash | payload binarny MQTT | payload binarny MQTT |
| **Wzorzec point-to-point (kolejka)** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Wzorzec publish-subscribe** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Request-Reply / korelacja** | ✔ | ✔ | ✔ | częściowo | ✔ | częściowo | ✔ | częściowo | częściowo | częściowo |
| **Priorytet wiadomości** | ✔ | ✔ | ✔ | ✘ | ✔ | ✘ | ✘ | ✘ | ✘ | ✘ |
| **Grupowanie / ordering wiadomości** | ograniczone | Message Groups | Message Groups | partycje (klucz) | Single Active Consumer | Key_Shared | workqueue | ID monotoniczny | współdzielone subskrypcje | ✘ |

## Wydajność

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Przepustowość (msgs/s, orientacyjnie)** | ~10–30 tys. (zależnie od HW) | ~20–40 tys. | ~100 tys.+ | ~1 mln+ (cluster) | ~50–100 tys. | ~1 mln+ (cluster) | ~5 mln+ | ~1 mln+ (in-memory) | ~5 mln (MQTT) | ~100 tys. |
| **Latencja end-to-end** | ~1–10 ms | ~ms–10 ms | ~1 ms | ~5–10 ms (batch) | ~1 ms | ~5 ms | <1 ms | <1 ms | ~1–5 ms | <1 ms |
| **Skalowanie horyzontalne (broker)** | bardzo dobre (ale drogie) | słabe (network of brokers) | średnie | ✔ | średnie (quorum queues) | ✔ | ✔ | średnie (Redis Cluster) | ✔ | słabe |
| **Backpressure / flow control** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Tryb non-persistent (volatile)** | ✔ | ✔ | ✔ | ✘ | ✔ | częściowo | ✔ | n/d | ✔ | ✔ |

## Niezawodność

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Gwarancja dostarczenia** | exactly-once (najsilniejsze) | at-least-once (at-most-once) | at-least-once | at-least-once / exactly-once (transakcje) | at-least-once / at-most-once | at-least-once / exactly-once | at-least-once (exactly-once workqueue) | at-least-once | QoS 0/1/2 (MQTT) | QoS 0/1/2 (MQTT) |
| **Persystencja na dysk** | ✔ (logi + recovery) | ✔ (KahaDB/JDBC) | ✔ (journal) | ✔ (log segmenty) | ✔ (quorum queues Raft) | ✔ (BookKeeper) | ✔ (pliki) | częściowo (AOF/RDB) | częściowo (sesje) | częściowo |
| **HA / replikacja** | Multi-Instance / RDQM | replica / network of brokers | shared store / live-backup | natywna replikacja partycji | quorum queues (Raft), classic mirroring | natywna (BookKeeper) | natywna replikacja | Redis Cluster / repliki | klaster (replikacja sesji) | mosty (słabe) |
| **Automatyczny failover** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Samonaprawa (self-healing)** | wymaga admina | ograniczona | failover, brak pełnej samonaprawy | ✔ (podnoszenie partycji, ISR) | quorum queues samowyzwalają się | ✔ (BookKeeper, load manager) | ✔ (auto-rebalance) | Redis Cluster failover | ✔ (automatyczne węzły) | brak |
| **Odporność na utratę węzła bez utraty danych** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Deduplikacja wiadomości** | przez unikatowe ID aplikacyjne | częściowo | częściowo | ✔ (idempotent producer) | ✘ | ✔ (dedup na brokerze) | ✔ (msg ID) | częściowo | ✘ | ✘ |

## Bezpieczeństwo

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **TLS (szyfrowanie połączeń)** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| **Uwierzytelnianie** | LDAP, Kerberos, certyfikaty | login/hasło, LDAP, Kerberos, certyfikaty | login/hasło, LDAP, certyfikaty | SASL (SCRAM, OAUTHBEARER, Kerberos), mTLS | login/hasło, LDAP, certyfikaty, JWT | JWT, Athenz, Kerberos, mTLS | login/hasło, JWT/NKeys, mTLS | hasło, ACL, TLS client auth | hasło, JWT, certyfikaty, LDAP, OpenID | hasło, certyfikaty |
| **Autoryzacja (ACL)** | ✔ | ✔ | ✔ | ✔ (ACL per topic) | ✔ (vhost, tagi) | ✔ (roles, namespaces) | ✔ (permissions) | ✔ (ACL commands) | ✔ (ACL, reguły) | ✔ (acl file) |
| **Szyfrowanie danych spoczywających** | tak (LUKS) | częściowo (KahaDB encryption) | częściowo | ✔ (SSE na dysku) | ✘ | częściowo | częściowo | częściowo (disk encryption OS) | częściowo | ✘ |

## Operacje

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Narzędzia administracyjne (GUI)** | MQ Explorer, BFG | hawtio/console | hawtio | AKHQ, Kowl, Kafdrop | Management UI (świetne) | Manager, Admin UI | nats CLI, Surveys | RedisInsight | Dashboard (bardzo dobry) | brak (3rd party) |
| **Monitoring (metryki)** | JMX, PCF | JMX | JMX, Prometheus | JMX, Prometheus | Prometheus plugin | Prometheus | Prometheus | Prometheus (exporter) | Prometheus | Prometheus (exporter) |
| **Tracing (OpenTelemetry)** | ✔ | częściowo | częściowo | ✔ | ✔ | ✔ | częściowo | częściowo | ✔ | ✘ |
| **Backup / restore** | saveqmgr, kompletne narzędzia | pliki + narzędzia | pliki journal | snapshots, MirrorMaker | definitions export | admin CLI | nats CLI snapshot | RDB/AOF | eksport konfiguracji | kopiowanie plików |
| **Społeczność / popularność** | brak (komercyjne) | umiarkowana, starsza | rosnąca | bardzo duża | bardzo duża | średnia, rośnie | średnia | bardzo duża | duża (IoT) | duża (IoT) |

## Wiadomości

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Dead Letter Queue (kolejka błędów)** | ✔ | ✔ | ✔ | częściowo (DLT wymaga konfiguracji) | ✔ (DLX) | ✔ | workqueue max deliveries | częściowo | częściowo | ✘ |
| **Opóźnione / zaplanowane wiadomości** | ✔ | ✔ | ✔ (delayed delivery) | ✘ (retention hack) | ✔ (delayed message plugin) | ✔ (delayed delivery) | ✘ | ✘ | częściowo | ✘ |
| **TTL / wygaśnięcie wiadomości** | ✔ | ✔ | ✔ | ✘ (tylko retention) | ✔ | ✔ | ✔ | ✘ | ✔ | ✔ |
| **Przeglądanie wiadomości (browsing)** | ✔ | ✔ | ✔ | ✔ (consumer od offsetu) | ✔ (get/management) | ✔ | ✔ (history) | ✔ (XRANGE) | częściowo | ✘ |

## Niezawodność

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Transakcje (ack transakcyjny)** | ✔ (XA, 2PC) | ✔ (XA) | ✔ (XA) | ✔ (transakcje producent) | ✔ (tx, publisher confirms) | częściowo | częściowo | ✘ | częściowo | ✘ |
| **Replikacja geograficzna (georeplikacja)** | bardzo dobra (tradycyjnie stosowane) | częściowo | częściowo (podstawowe) | ✔ (MirrorMaker 2, Cluster Linking) | częściowo (federacja/Shovel) | ✔ (natywna) | ✔ | częściowo | ✔ (klaster/klastry) | częściowo (mosty) |

## Bezpieczeństwo

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Multi-tenancy (izolacja tenantów)** | ✔ | vhost (średnia) | n/d | wspólne klastry, ACL | ✔ (vhosts) | ✔ (tenants/namespaces) | ✔ (accounts) | ✔ (logiczne DB) | ✔ | częściowo |

## Operacje

| Kryterium | IBM MQ (referencja) | ActiveMQ Classic | ActiveMQ Artemis | Kafka | RabbitMQ | Pulsar | NATS JetStream | Redis Streams | EMQX | Mosquitto |
|---|---|---|---|---|---|---|---|---|---|---|
| **Klient JMS dostępny** | natywny (JMS referencyjny) | ✔ | ✔ | ✘ | ✔ (client JMS) | ✔ (client JMS) | ✘ | ✘ | ✘ | ✘ |
| **Mostki protokołowe (MQTT/AMQP/STOMP)** | natywnie MQTT | MQTT, STOMP, AMQP (plugin) | MQTT, STOMP, AMQP | Kafka Connect | MQTT, STOMP, AMQP 1.0 (plugin) | MQTT (proxy), Kinesis | MQTT (wbudowany) | brak | MQTT natywny, inne (bramy) | tylko MQTT |
| **Krzywa uczenia się zespołu** | średnia | niska (znany JMS) | niska-średnia | średnia-wysoka | niska | średnia-wysoka | niska | niska | niska (IoT) | bardzo niska |
| **Łatwość migracji z IBM MQ** | – (to jest punkt odniesienia) | wysoka (JMS) | wysoka (JMS) | niska (zmiana paradygmatu) | średnia (AMQP ≠ MQI) | niska | niska | niska | niska (IoT) | niska |
| **Wersjonowanie / wsparcie LTS** | długie cykle IBM | regularne wydania | regularne wydania | silne wsparcie wersji | wydania + komercyjne wsparcie (Broadcom) | regularne | regularne | Redis OSS / Redis Ltd. | silne (EMQ) | Eclipse Foundation |

---

## Rekomendacje według priorytetu

| Priorytet | Wybór |
|---|---|
| Lekkość + prostota | NATS JetStream, Mosquitto |
| Najbliższy odpowiednik MQ (JMS) | ActiveMQ Artemis |
| Najsilniejsze gwarancje + self-healing | Pulsar, Kafka |
| Bezpieczeństwo + administracja | RabbitMQ |
| IoT / duże pliki | EMQX |
