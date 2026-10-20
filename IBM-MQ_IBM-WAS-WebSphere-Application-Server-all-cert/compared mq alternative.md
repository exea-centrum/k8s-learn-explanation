Poniżej znajduje się rozszerzone porównanie **50 cech** dla **12 rozwiązań** (IBM MQ jako punkt odniesienia + 11 open source). Nacisk położono na rozmiar pakietów, architekturę klastrów, komunikację gniazd (socket) i odporność na awarie.

> **Ważne zastrzeżenie:** Wiele wartości (zwłaszcza limity rozmiaru wiadomości i zachowanie klastrów) zależy od wersji, konfiguracji i wdrożenia. Poniższe dane pochodzą z dokumentacji lub wyników wyszukiwania; tam, gdzie wyników nie było lub są niejednoznaczne, oznaczono to jako „brak danych" lub „zależne od konfiguracji". **ZeroMQ nie jest brokerem** — to biblioteka komunikatów, więc wiele cech brokerskich ma u niego wartość „nie dotyczy".

### Legenda kolumn

| Skrót | Rozwiązanie |
|:---|:---|
| **IBM MQ** | Komercyjny wzorzec odniesienia |
| **AMQ Classic** | Apache ActiveMQ (Classic) |
| **Artemis** | Apache ActiveMQ Artemis |
| **Kafka** | Apache Kafka |
| **RabbitMQ** | RabbitMQ |
| **Pulsar** | Apache Pulsar |
| **NATS** | NATS (Core + JetStream) |
| **Redis** | Redis (Streams / Lists) |
| **EMQX** | EMQX |
| **Mosquitto** | Mosquitto |
| **Qpid** | Apache Qpid / Qpid Dispatch |
| **ZeroMQ** | ZeroMQ (0MQ) |

---

### Porównanie 50 cech

| Lp. | Cecha | IBM MQ | AMQ Classic | Artemis | Kafka | RabbitMQ | Pulsar | NATS | Redis | EMQX | Mosquitto | Qpid | ZeroMQ |
|:---:|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 1 | **Model produktu** | Komercyjny MOM | Broker JMS/AMQP | Broker JMS/AMQP | Distributed log | Broker AMQP | Pub-sub + streaming | Lekki pub-sub + JetStream | In-memory store | Broker MQTT | Lekki broker MQTT | Broker AMQP 1.0 | Biblioteka gniazd |
| 2 | **Licencja** | Komercyjna | Apache 2.0 | Apache 2.0 | Apache 2.0 | MPL 2.0 | Apache 2.0 | Apache 2.0 | BSD/SSPL* | Apache 2.0 | EPL/EPL 2.0 | Apache 2.0 | LGPL |
| 3 | **Główny język** | C/C++ | Java | Java | Scala/Java | Erlang | Java | Go | C | Erlang | C | C++/Java | C++ |
| 4 | **Protokoły natywne** | MQI, JMS, REST, .NET | OpenWire, JMS, AMQP, STOMP, MQTT | JMS, AMQP, MQTT, STOMP, OpenWire | Własny (binarny TCP) | AMQP 0-9-1, MQTT, STOMP | Własny (Pulsar), Kafka (compat) | Własny (NATS) | RESP | MQTT, MQTT-SN | MQTT | AMQP 1.0 | ZMTP (własny) |
| 5 | **Zgodność z JMS** | Tak (bindingi) | Tak (natywna) | Tak (natywna) | Nie | Nie | Nie (poprzez Pulsar IO) | Nie | Nie | Nie | Nie | Tak (Qpid JMS) | Nie |
| 6 | **AMQP 1.0** | Tak | Tak (poprzez plugin) | Tak | Nie (tylko Kafka protocol) | Nie (tylko 0-9-1) | Tak (poprzez Pulsar IO) | Nie | Nie | Nie | Nie | Tak (natywna) | Nie |
| 7 | **MQTT** | Tak (Advanced) | Tak | Tak | Nie (poprzez Kafka Connect) | Tak (plugin) | Nie | Nie | Nie | Tak (natywna) | Tak (natywna) | Nie | Nie |
| 8 | **Model routingu** | Queue + Topic, nazwa kolejki | Queue + Topic (JMS) | Address + Queue (anycast/multicast) | Topic + Partition | Exchange (direct/topic/fanout/headers) + Queue | Topic + Subscription | Subject (hierarchiczny) + Stream | Stream / List / PubSub | Topic + wildcard | Topic + wildcard | Address + Queue | Wzorce gniazd (pub-sub, push-pull, router-dealer) |
| 9 | **Kolejka punkt-do-punktu** | Tak (kolejka) | Tak | Tak | Słaba (poprzez partition) | Tak | Tak (subscription) | Tak (JetStream) | Tak (List/Stream) | Ograniczona (poprzez shared subscription) | Ograniczona | Tak | Tak (push-pull) |
| 10 | **Pub-sub** | Tak (topic) | Tak | Tak (multicast) | Tak | Tak (exchange fanout/topic) | Tak | Tak (natywna) | Tak (PubSub) | Tak | Tak | Tak | Tak |
| 11 | **Trwałość komunikatów** | Tak | Tak (JDBC/Journal) | Tak (Journal) | Tak (log na dysku) | Tak (kolejki trwałe + quorum) | Tak (BookKeeper) | Tak (JetStream) | Ograniczona (RDB/AOF) | Tak | Tak (opcjonalnie) | Tak | **Brak** |
| 12 | **Gwarancja dostarczenia** | Dokładnie raz (transakcje) | Co najmniej raz / dokładnie raz (transakcje) | Co najmniej raz / dokładnie raz | Co najmniej raz / dokładnie raz (z idempotencją) | Co najmniej raz | Co najmniej raz / efektywnie raz | Co najmniej raz (JetStream) | Co najmniej raz | Co najmniej raz | Co najwyżej raz / co najmniej raz (QoS) | Co najmniej raz | Co najwyżej raz (best effort) |
| 13 | **Transakcje** | Tak (XA) | Tak (JMS) | Tak (JMS) | Tak (producer/consumer) | Tak (AMQP) | Tak (producer) | Nie (tylko deduplikacja) | Tak (MULTI/EXEC) | Nie | Nie | Tak | Nie |
| 14 | **Deduplikacja komunikatów** | Tak | Tak  | Tak  | Tak (idempotent producer)  | Częściowa (plugin) | Tak  | Tak (JetStream, msg ID)  | Tak (Stream)  | Brak danych | Brak danych | Brak danych | Nie |
| 15 | **Max rozmiar wiadomości** | **100 MB** (twardy limit)  | ~100 MB+ (konfigurowalny) | Konfigurowalny (domyślnie duży) | Domyślnie ~1 MB, konfigurowalny (np. 5 MB)  | Domyślnie ~128 MB, konfigurowalny (chmura często 50 MB)  | Domyślnie 5 MB (konfigurowalny)  | **1 MB** (twardy limit JetStream)  | 512 MB (String) | Konfigurowalny | Konfigurowalny | Konfigurowalny | Konfigurowalny (ZMQ_MAX_MSGSZ)  |
| 16 | **Segmentacja dużych wiadomości** | Tak (ale nie omija 100 MB)  | Brak danych | Tak (large message) | Tak (poprzez chunking) | Brak danych | Tak (chunking) | Brak danych | Nie | Brak danych | Brak danych | Tak | Aplikacja musi sama |
| 17 | **Max liczba kolejek/topiców** | Bardzo wysoka | Wysoka | Wysoka | Wysoka (partitions) | Wysoka | Bardzo wysoka | Wysoka | Ograniczona RAM | Bardzo wysoka | Średnia | Wysoka | Nie dotyczy |
| 18 | **Skalowanie poziome** | Klastry + queue sharing (z/OS) | Klastry (network of brokers) | Klastry (symmetric, replication) | **Bardzo dobre** (partitions) | Klastry (quorum queues) | **Bardzo dobre** (broker + bookie) | Klastry (RAFT) | Klastry Redis | Klastry EMQX | Ograniczone | Klastry Dispatch | Zdecentralizowana topologia |
| 19 | **Architektura klastra** | Cluster channels + workload exit  | Network of brokers (store-and-forward) | Cluster connection + static/discovery  | Controller + Broker + Partition replicas | Quorum queues (Raft) + classic mirrored | Broker + BookKeeper + ZooKeeper | RAFT (JetStream)  | Redis Cluster | Klastry węzłów | Brak natywnego klastra | Dispatch Router mesh | Mesh/gniazda (brak „klastra") |
| 20 | **HA / failover** | Multi-instance, HA na z/OS | Master/slave, shared store | Live/backup replication  | Replica leader election | Quorum queues | BookKeeper replication | RAFT leader election | Redis Sentinel/Cluster | Klastry | Brak | Dispatch redundancy | Brak (aplikacja) |
| 21 | **Load balancing** | Cluster workload algorithm  | Network of brokers | ON_DEMAND / STRICT / OFF  | Partitions + consumer groups | Queue consumers | Subscription dispatch | Queue group | Redis Cluster slots | shared subscription | Brak | Dispatch routing | Wzorce gniazd |
| 22 | **Georeplikacja** | Tak (multi-cluster) | Tak (network of brokers) | Tak (cluster) | Tak (MirrorMaker) | Tak (federation/shovel) | **Natywna** (geo-replication) | Tak (mirroring)  | Tak (CRDT) | Tak | Brak | Tak (Dispatch) | Aplikacja |
| 23 | **Konsola zarządzania** | MQ Explorer (GUI) + CLI | Web Console + JMX | Web Console + CLI | Brak (zewnętrzne: Kafka UI) | Web UI | Web UI + CLI | CLI + monitoring | Redis CLI | Dashboard | Brak (config) | Dispatch console | **Brak** |
| 24 | **CLI administracyjne** | runmqsc, control commands | activemq | artemis | kafka-topics, kafka-configs | rabbitmqctl | pulsar-admin | nats | redis-cli | emqx ctl | mosquitto | qpid-dispatch | Brak |
| 25 | **Uwierzytelnianie** | Tak (CHLAUTH, CONNAUTH) | Tak (JAAS, LDAP) | Tak (JAAS, LDAP) | Tak (SASL, SSL) | Tak (LDAP, SSL) | Tak (TLS, JWT) | Tak (NKeys, TLS) | Tak (ACL) | Tak (username/cert) | Tak (username/cert) | Tak (SASL, SSL) | Brak wbudowanego |
| 26 | **Autoryzacja / ACL** | Tak (OAM) | Tak | Tak | Tak | Tak | Tak | Tak | Tak (ACL) | Tak | Tak (ACL) | Tak | Brak |
| 27 | **Szyfrowanie transportu** | Tak (TLS) | Tak | Tak | Tak | Tak | Tak | Tak | Tak | Tak | Tak | Tak | Tak (TLS via Curve) |
| 28 | **Komunikacja gniazd (socket)** | TCP/IP, LU6.2, inne | TCP, SSL, HTTP | TCP, SSL | TCP (binarny protokół) | TCP, TLS | TCP, TLS | TCP, TLS | TCP, Unix socket | TCP, TLS, WebSocket | TCP, TLS, WebSocket | TCP, TLS | **Natywna** (TCP, IPC, PGM, inproc) |
| 29 | **Obsługa awarii gniazd** | Detekcja + reconnect | Detekcja + reconnect | Detekcja + reconnect | Retry + reconnect | Detekcja + reconnect | Retry + reconnect | Auto-reconnect | Retry | Auto-reconnect | Auto-reconnect | Reconnect | Aplikacja musi obsłużyć |
| 30 | **Flow control / backpressure** | Tak (channel flow) | Tak (producer flow) | Tak (producer window)  | Tak (producer/consumer) | Tak (prefetch, memory alarm) | Tak (publish buffer) | Tak (max pending) | Ograniczona (RAM) | Tak | Tak | Tak | Tak (HWM)  |
| 31 | **HWM (High Water Mark) / limit bufora** | Konfigurowalny | Konfigurowalny | Konfigurowalny | Konfigurowalny (buffer.memory) | Konfigurowalny (memory alarm) | Konfigurowalny | Konfigurowalny | Ograniczony RAM | Konfigurowalny | Konfigurowalny | Konfigurowalny | **ZMQ_SNDHWM/RCVHWM = 1000** (v3+)  |
| 32 | **Zachowanie przy przepełnieniu bufora** | Blokada / błąd | Blokada / błąd | Blokada / błąd | Blokada (producer) | Blokada (memory alarm) | Blokada / błąd | Blokada / odrzucenie | Odrzucenie | Odrzucenie / blokada | Odrzucenie | Blokada | **Odrzucenie** (domyślnie)  |
| 33 | **Kolejki dead-letter** | Tak (DLQ) | Tak | Tak | Tak (DLQ topic) | Tak (DLX) | Tak (DLQ) | Tak (JetStream) | Brak natywnej | Tak | Tak | Tak | Brak |
| 34 | **Retencja komunikatów** | Konfigurowalna | Konfigurowalna | Konfigurowalna | **Długoterminowa** (log) | Konfigurowalna | **Tiered storage** | Konfigurowalna | Ograniczona RAM | Konfigurowalna | Konfigurowalna | Konfigurowalna | Brak |
| 35 | **Kolejność komunikatów** | Tak (per kolejka) | Tak (per queue) | Tak (per queue) | Tak (per partition) | Tak (per queue) | Tak (per subscription) | Tak (per subject) | Tak (per stream) | Tak (per topic) | Tak | Tak | Tak (per gniazdo) |
| 36 | **Priorytety komunikatów** | Tak | Tak | Tak | Brak natywnych | Tak | Tak | Brak danych | Brak | Tak (MQTT) | Tak (MQTT) | Tak | Brak |
| 37 | **Selekcja / filtrowanie** | Tak (selector) | Tak (JMS selector) | Tak (filter) | Brak (tylko topic) | Tak (headers, routing key) | Tak (filter) | Tak (subject filter) | Brak | Tak (topic wildcard) | Tak (topic wildcard) | Tak | Aplikacja |
| 38 | **Harmonogram / opóźnienie** | Tak (scheduler) | Tak | Tak | Brak natywnego | Tak (plugin) | Tak (delay) | Brak danych | Tak (TTL) | Tak (delay) | Brak danych | Tak | Aplikacja |
| 39 | **Wiadomości request/reply** | Tak | Tak (JMS) | Tak (JMS) | Brak natywnego | Tak (RPC) | Tak | Tak (natywna) | Ograniczona | Tak | Tak | Tak | **Natywna** (REQ/REP) |
| 40 | **Monitorowanie / metryki** | Tak (statystyki, accounting) | JMX | JMX + metrics | JMX + Metrics | Prometheus plugin | Prometheus | Prometheus | INFO command | Prometheus | Brak danych | Prometheus | Brak |
| 41 | **Dojrzałość / wiek** | 1993 | 2004 | 2014 (z HornetQ) | 2011 | 2007 | 2016 | 2011 | 2009 (Streams: 2018) | 2013 | 2008 | 2006 | 2007 |
| 42 | **Aktywna społeczność** | IBM (komercyjna) | Średnia | Średnia | **Bardzo duża** | **Bardzo duża** | Duża | Duża | **Bardzo duża** | Duża (IoT) | Duża (IoT) | Mała/średnia | Duża |
| 43 | **Krzywa nauki** | Wysoka | Średnia | Średnia/wysoka | Średnia | Niska/średnia | Wysoka | Niska | Niska | Niska | **Bardzo niska** | Średnia | Niska (biblioteka) |
| 44 | **Złożoność operacyjna** | Wysoka | Średnia | Średnia | **Wysoka** | Średnia | **Wysoka** | Niska | Niska | Średnia | **Bardzo niska** | Średnia | Niska (brak brokera) |
| 45 | **Wsparcie komercyjne** | IBM (pełne) | Red Hat / firmy trzecie | Red Hat / firmy trzecie | Confluent / firmy trzecie | VMware/Broadcom / firmy trzecie | StreamNative / firmy trzecie | Synadia / firmy trzecie | Redis Ltd | EMQ | Firmy trzecie | Red Hat | Firmy trzecie |
| 46 | **Główne zastosowanie** | Integracja enterprise, finanse, mainframe | Aplikacje Java/JMS | Java/JMS, wydajniejszy Classic | **Streaming zdarzeń**, log commit | Routing elastyczny, messaging klasyczny | Streaming + messaging, multi-tenancy | Ultra-lekki, IoT edge, mikroserwisy | Cache + proste kolejki | **IoT / MQTT na skalę** | Małe IoT, edge, prototypy | AMQP 1.0, routing | Ultra-niskie opóźnienia, aplikacje HPC |
| 47 | **Kluczowa przewaga** | Niezawodność, mainframe, audyt | Kompatybilność JMS | Wydajność JMS | Przepustowość, retencja | Elastyczność routingu | Georeplikacja, tiered storage | Prostota, szybkość | Prostota, ekosystem | Skalowalność MQTT | Lekkość | Czysty AMQP 1.0 | **Brak brokera**, niskie opóźnienia |
| 48 | **Kluczowa wada** | Koszt, złożoność | Monolityczny, wolniejszy rozwój | Mniejsza społeczność niż Kafka | Słaby queue/point-to-point | Słabsze skalowanie horyzontalne niż Kafka | Złożoność operacyjna | Mały max message (1 MB) | Trwałość (RAM), brak DLQ | Głównie MQTT | Tylko MQTT, mała skala | Mała społeczność | **Brak trwałości, brak brokera** |
| 49 | **Odporność na awarie sieci** | Wysoka (retry, DLQ) | Wysoka | Wysoka | Wysoka (replikacja) | Wysoka (quorum) | Wysoka (BookKeeper) | Wysoka (RAFT) | Średnia | Wysoka | Średnia | Wysoka | **Zależy od aplikacji** |
| 50 | **Kiedy wybrać (podsumowanie)** | Gdy wymagana jest niezawodność enterprise, mainframe, audyt i wsparcie komercyjne | Gdy potrzebna jest natywna JMS i dojrzały broker Java | Gdy potrzebna jest JMS + lepsza wydajność niż Classic | Gdy potrzebny jest streaming zdarzeń o dużej przepustowości i długotrwała retencja | Gdy potrzebny jest elastyczny routing i klasyczny messaging | Gdy potrzebna jest georeplikacja i tiered storage | Gdy potrzebna jest lekkość, szybkość i prostota | Gdy potrzebne są proste kolejki i niska latencja | Gdy potrzebny jest MQTT na masową skalę (IoT) | Gdy potrzebny jest lekki MQTT na edge | Gdy potrzebny jest czysty AMQP 1.0 | Gdy potrzebna jest komunikacja o ultra-niskich opóźnieniach bez brokera |

---

### Kluczowe wnioski dotyczące wymaganych obszarów

**Rozmiar pakietów:**
- **IBM MQ** ma **twardy limit 100 MB** na fizyczną wiadomość; segmentacja **nie pozwala go obejść** — nadal trzeba złożyć wiadomość fizyczną ≤ 100 MB . To ważne ograniczenie przy projektowaniu.
- **NATS JetStream** ma **twardy limit 1 MB** — to bardzo restrykcyjne i może wykluczyć NATS z niektórych zastosowań .
- **Kafka** domyślnie ~1 MB, ale konfigurowalny (często 5 MB w praktyce) ; **RabbitMQ** domyślnie znacznie więcej (~128 MB), ale w chmurze często ograniczany do 50 MB .
- **ZeroMQ** pozwala konfigurować `ZMQ_MAX_MSGSZ`, ale nie ma wbudowanej segmentacji — aplikacja musi sama zadbać o duże ładunki.

**Budowa klastrów:**
- **Kafka** i **Pulsar** mają najbardziej dojrzałe i sprawdzone architektury klastrowe do skalowania horyzontalnego (partitions / BookKeeper).
- **IBM MQ** używa cluster channels + workload exit do wyboru celu ; to dojrzałe, ale wymaga starannej konfiguracji.
- **Artemis** oferuje elastyczne topologie klastrów (symmetric, replication) z opcjami `ON_DEMAND`/`STRICT`/`OFF` .
- **ZeroMQ** nie ma „klastra" w sensie brokerskim — topologia jest zdecentralizowana, a niezawodność zależy od aplikacji.

**Komunikacja gniazd (socket) i awarie:**
- Wszystkie brokery (poza ZeroMQ) mają wbudowaną detekcję zerwania połączenia i mechanizmy reconnect/retry.
- **ZeroMQ** daje surowe gniazda o bardzo niskich opóźnieniach, ale **nie gwarantuje dostarczenia** i **nie ma wbudowanego reconnect** — aplikacja musi obsłużyć awarie gniazd, HWM (domyślnie 1000) i ewentualne odrzucenie wiadomości przy przepełnieniu .
- **RabbitMQ** ma memory alarm (domyślnie 40% RAM), który blokuje publisherów przy przekroczeniu progu — to mechanizm backpressure, który trzeba uwzględnić w projekcie .

**Rekomendacja praktyczna:**
- Jeśli potrzebujesz **bezpośredniego odpowiednika IBM MQ** z naciskiem na JMS: **Artemis** (wydajniejszy) lub **AMQ Classic** (dojrzalszy).
- Jeśli potrzebujesz **przepustowości i retencji** jak w IBM MQ, ale nowocześniej: **Kafka** (streaming) lub **Pulsar** (streaming + messaging + georeplikacja).
- Jeśli potrzebujesz **klasycznego messagingu z elastycznym routingiem**: **RabbitMQ**.
- Jeśli potrzebujesz **ultra-niskich opóźnień bez brokera**: **ZeroMQ** — ale świadomie rezygnujesz z trwałości i gwarancji dostarczenia.
- Jeśli potrzebujesz **MQTT na skalę**: **EMQX**.
- **NATS** jest świetny, ale **limit 1 MB** może być dyskwalifikujący dla wielu zastosowań enterprise.