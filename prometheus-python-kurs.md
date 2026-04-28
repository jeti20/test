# Kompletny kurs: Tworzenie metryk Prometheus z Pythona

> Dokument do nauki i jako referencja. Idziemy od fundamentów do realnych wzorców produkcyjnych.

---

## Spis treści

1. [Jak naprawdę działa Prometheus](#1-jak-naprawdę-działa-prometheus)
2. [Node Exporter - czym jest, a czym nie jest](#2-node-exporter---czym-jest-a-czym-nie-jest)
3. [Dwie ścieżki dla Pythona](#3-dwie-ścieżki-dla-pythona)
4. [Anatomia metryki](#4-anatomia-metryki)
5. [Cztery typy metryk - kiedy którego użyć](#5-cztery-typy-metryk---kiedy-którego-użyć)
6. [Ścieżka A: textfile collector (Node Exporter)](#6-ścieżka-a-textfile-collector-node-exporter)
7. [Ścieżka B: prometheus_client (własny endpoint)](#7-ścieżka-b-prometheus_client-własny-endpoint)
8. [Skrypty krótko żyjące - Pushgateway](#8-skrypty-krótko-żyjące---pushgateway)
9. [Etykiety (labels) - co robić, czego unikać](#9-etykiety-labels---co-robić-czego-unikać)
10. [Konwencje nazewnicze](#10-konwencje-nazewnicze)
11. [Konfiguracja Prometheusa do scrapowania](#11-konfiguracja-prometheusa-do-scrapowania)
12. [Częste błędy i jak ich uniknąć](#12-częste-błędy-i-jak-ich-uniknąć)
13. [Pełny przykład end-to-end](#13-pełny-przykład-end-to-end)

---

## 1. Jak naprawdę działa Prometheus

Zanim napiszesz pierwszą metrykę, musisz zrozumieć model **pull** - bo wszystko inne z niego wynika.

Prometheus **nie odbiera** metryk. On sam co X sekund (domyślnie 15s) wykonuje HTTP GET na endpoint `/metrics` Twojej aplikacji. Endpoint zwraca zwykły tekst w specyficznym formacie:

```
# HELP http_requests_total Liczba zapytań HTTP
# TYPE http_requests_total counter
http_requests_total{method="GET",endpoint="/api"} 1234
http_requests_total{method="POST",endpoint="/api"} 56
```

Konsekwencje tego modelu, które MUSISZ zrozumieć:

- Metryki to **stan w danym momencie**, nie strumień zdarzeń. Prometheus pyta "ile razy do tej pory?", nie "co się właśnie wydarzyło?".
- Twoja aplikacja musi **żyć** w momencie scrape'a. Skrypt który uruchamia się na 2 sekundy i kończy - Prometheus go nie złapie. Stąd potrzeba textfile collectora albo Pushgateway.
- Liczniki **monotonicznie rosną** w pamięci aplikacji. Resety zdarzają się tylko przy restarcie - i Prometheus to wykrywa.
- Wartości historyczne pamięta tylko Prometheus po swojej stronie. Twoja aplikacja zna tylko **bieżącą wartość**.

To jest fundament. Jeśli Ci to "kliknie", reszta będzie naturalna.

---

## 2. Node Exporter - czym jest, a czym nie jest

**Czym jest:** gotową aplikacją w Go, która eksportuje metryki systemowe linuxa - obciążenie CPU, użycie RAM, I/O dysków, ruch sieciowy, load average, temperatury, itd. Uruchamiasz ją jako binary lub kontener i już - wystawia setki metryk na `http://host:9100/metrics`.

**Czym NIE jest:** biblioteką do pisania własnych metryk. Nie możesz "stworzyć metryki dla Node Exportera" w sensie programistycznym - on ma swoje wbudowane kolektory napisane w Go.

**Ale:** Node Exporter ma jeden mechanizm rozszerzeń przydatny dla Twoich Pythonowych skryptów - **textfile collector**. To plugin, który skanuje wskazany katalog (np. `/var/lib/node_exporter/textfile_collector/`) i każdy plik `*.prom` w tym katalogu serwuje jako część swoich własnych metryk.

Czyli: Twój skrypt Pythona zapisuje plik `backup_metrics.prom`, Node Exporter go czyta przy każdym scrape'ie, Prometheus widzi te metryki tak, jakby były natywne. Nie potrzebujesz żadnego serwera HTTP w Pythonie.

To jest najczęstszy realny scenariusz "metryki w Pythonie + Node Exporter" i pokażę go w sekcji 6.

---

## 3. Dwie ścieżki dla Pythona

W zależności od tego co robi Twój kod, wybierasz inną drogę:

**Ścieżka A - textfile collector przez Node Exporter**
- Cron joby, skrypty backupu, healthchecki, ETL
- Skrypty które uruchamiają się okresowo i kończą działanie
- Nie chcesz uruchamiać własnego serwera HTTP
- **Wymaga:** Node Exporter z włączonym kolektorem textfile

**Ścieżka B - biblioteka `prometheus_client`**
- Długo żyjące aplikacje (web app, worker, daemon)
- Aplikacja wystawia **własny** endpoint `/metrics` na osobnym porcie
- Prometheus scrape'uje **bezpośrednio Twoją aplikację**, nie Node Exportera
- **Wymaga:** `pip install prometheus_client`

**Ścieżka C - Pushgateway (przypadek graniczny)**
- Skrypty krótko żyjące w środowiskach gdzie nie ma textfile collectora
- Push metrics do pośrednika, którego scrape'uje Prometheus
- **Używaj tylko gdy A i B się nie nadają** - Pushgateway ma swoje pułapki

W większości real-life setupów masz mix: aplikacje na ścieżce B + skrypty cron na ścieżce A.

---

## 4. Anatomia metryki

Jedna metryka w formacie tekstowym wygląda tak:

```
# HELP nazwa_metryki Opis dla człowieka
# TYPE nazwa_metryki counter
nazwa_metryki{etykieta1="wartość",etykieta2="wartość"} 42.0 1735689600000
```

Składniki:

- **`# HELP`** - opcjonalny, ale zawsze pisz. Komentarz dla operatora.
- **`# TYPE`** - typ metryki (counter/gauge/histogram/summary).
- **Nazwa metryki** - identyfikator. Konwencja: `snake_case`, sufiks `_total` dla liczników, jednostka w nazwie (`_seconds`, `_bytes`).
- **Etykiety w `{}`** - opcjonalne pary klucz-wartość, dzielą metrykę na wymiary.
- **Wartość** - liczba (float64).
- **Timestamp** - opcjonalny, w milisekundach. **Pomijaj go** - Prometheus użyje czasu scrape'a, co jest prawie zawsze tym co chcesz.

Każda unikalna kombinacja `(nazwa, etykiety)` to **osobny szereg czasowy**. To bardzo ważne - patrz sekcja 9.

---

## 5. Cztery typy metryk - kiedy którego użyć

To jest decyzja którą podejmujesz przy każdej metryce. Zrobiona dobrze - wszystko działa. Zrobiona źle - dane są bezużyteczne.

### Counter (licznik)

**Tylko rośnie.** Resetuje się do zera tylko przy restarcie aplikacji. Przykłady: liczba obsłużonych zapytań, liczba błędów, liczba przetworzonych rekordów, suma bajtów wysłanych.

```python
from prometheus_client import Counter

requests_total = Counter('http_requests_total', 'Total HTTP requests', ['method', 'status'])

requests_total.labels(method='GET', status='200').inc()      # +1
requests_total.labels(method='GET', status='200').inc(5)     # +5
```

W zapytaniach PromQL używasz `rate()` lub `increase()`, a nie surowej wartości. Surowa wartość licznika rzadko ma sens - liczy się tempo.

**Nigdy nie zmniejszaj counter'a.** Jeśli kusi Cię żeby to zrobić - to jest gauge, nie counter.

### Gauge (miernik)

**Rośnie i maleje.** Reprezentuje aktualną wartość. Przykłady: liczba aktywnych połączeń, użycie pamięci, temperatura, długość kolejki, liczba userów online.

```python
from prometheus_client import Gauge

queue_size = Gauge('worker_queue_size', 'Items in queue')

queue_size.set(42)        # ustaw wartość
queue_size.inc()          # +1
queue_size.dec()          # -1
queue_size.set_to_current_time()  # przydatne dla "ostatnio uruchomione"
```

Gauge w PromQL używasz bezpośrednio - aktualna wartość ma sens.

### Histogram

Mierzy **rozkład** wartości - typowo czasy odpowiedzi albo rozmiary requestów. Pod spodem to wiele liczników (jeden na "kubełek").

```python
from prometheus_client import Histogram

# kubełki w sekundach - dopasuj do swojego latency profilu
request_duration = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['endpoint'],
    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0)
)

# najprostszy sposób - context manager
with request_duration.labels(endpoint='/api').time():
    do_work()

# albo ręcznie
request_duration.labels(endpoint='/api').observe(0.234)
```

Histogram daje Ci później w PromQL możliwość wyliczania percentyli przez `histogram_quantile()`. **To jest lepszy wybór niż summary w 95% przypadków**, bo można agregować po wielu instancjach.

Wybór kubełków jest **kluczowy**. Domyślne wartości pasują do typowego HTTP latency, ale jak mierzysz coś innego (np. czas backupu w godzinach) - musisz podać własne. Zła seria kubełków = bezużyteczne dane.

### Summary

Też mierzy rozkład, ale percentyle wylicza po stronie aplikacji. **Nie da się ich agregować między instancjami.** Używaj tylko jak naprawdę wiesz dlaczego.

```python
from prometheus_client import Summary

processing_time = Summary('processing_seconds', 'Time processing item')

with processing_time.time():
    process()
```

W praktyce: domyślnie zawsze wybieraj **histogram**.

### Tabelka decyzyjna

| Pytanie | Typ |
|---|---|
| "Ile razy się zdarzyło X?" | Counter |
| "Jaka jest aktualna wartość X?" | Gauge |
| "Jak długo trwało X?" / "Jakiego rozmiaru było X?" | Histogram |
| "Jak długo trwało X i potrzebuję percentyli na pojedynczej instancji?" | Summary |

---

## 6. Ścieżka A: textfile collector (Node Exporter)

Najczęstszy realny scenariusz dla skryptów Pythona.

### Krok 1: konfiguracja Node Exportera

Włącz textfile collector, wskazując katalog:

```bash
node_exporter --collector.textfile.directory=/var/lib/node_exporter/textfile_collector
```

Albo w systemd unit file (`/etc/systemd/system/node_exporter.service`):

```
[Service]
ExecStart=/usr/local/bin/node_exporter \
  --collector.textfile.directory=/var/lib/node_exporter/textfile_collector
```

```bash
sudo mkdir -p /var/lib/node_exporter/textfile_collector
sudo chown node_exporter:node_exporter /var/lib/node_exporter/textfile_collector
sudo systemctl restart node_exporter
```

### Krok 2: skrypt Pythona pisze plik `.prom`

Najprostszy wariant - ręcznie generujesz tekst:

```python
#!/usr/bin/env python3
"""Skrypt backupu - po zakończeniu zapisuje metryki dla Prometheus."""
import os
import time
import tempfile

METRICS_DIR = '/var/lib/node_exporter/textfile_collector'
METRIC_FILE = 'backup_job.prom'

def write_metrics(success: bool, duration_seconds: float, bytes_backed_up: int):
    """Atomowy zapis pliku metryk."""
    content = f"""# HELP backup_last_run_timestamp_seconds Unix time ostatniego uruchomienia backupu
# TYPE backup_last_run_timestamp_seconds gauge
backup_last_run_timestamp_seconds {int(time.time())}

# HELP backup_last_success_timestamp_seconds Unix time ostatniego udanego backupu
# TYPE backup_last_success_timestamp_seconds gauge
backup_last_success_timestamp_seconds {int(time.time()) if success else 0}

# HELP backup_duration_seconds Czas trwania ostatniego backupu w sekundach
# TYPE backup_duration_seconds gauge
backup_duration_seconds {duration_seconds:.3f}

# HELP backup_size_bytes Rozmiar ostatniego backupu w bajtach
# TYPE backup_size_bytes gauge
backup_size_bytes {bytes_backed_up}

# HELP backup_success Czy ostatni backup się powiódł (1=tak, 0=nie)
# TYPE backup_success gauge
backup_success {1 if success else 0}
"""
    final_path = os.path.join(METRICS_DIR, METRIC_FILE)
    
    # KLUCZOWE: zapisz do tmp w tym samym katalogu, potem rename.
    # Inaczej Node Exporter może przeczytać pół-zapisany plik.
    with tempfile.NamedTemporaryFile(
        mode='w', dir=METRICS_DIR, delete=False, suffix='.tmp'
    ) as f:
        f.write(content)
        tmp_path = f.name
    
    os.rename(tmp_path, final_path)


if __name__ == '__main__':
    start = time.time()
    try:
        # ... tutaj prawdziwa robota backupu ...
        size = do_backup()
        write_metrics(success=True, duration_seconds=time.time() - start, bytes_backed_up=size)
    except Exception as e:
        write_metrics(success=False, duration_seconds=time.time() - start, bytes_backed_up=0)
        raise
```

### Krok 3: ten sam plik przez `prometheus_client`

Biblioteka ma helper który robi to samo bardziej elegancko:

```python
from prometheus_client import CollectorRegistry, Gauge, write_to_textfile
import time

registry = CollectorRegistry()

last_run = Gauge('backup_last_run_timestamp_seconds', 
                 'Unix time ostatniego uruchomienia', registry=registry)
duration = Gauge('backup_duration_seconds', 
                 'Czas trwania backupu', registry=registry)
success = Gauge('backup_success', 
                'Czy backup się powiódł', registry=registry)
size = Gauge('backup_size_bytes', 
             'Rozmiar backupu', registry=registry)

start = time.time()
try:
    backup_size = do_backup()
    success.set(1)
    size.set(backup_size)
except Exception:
    success.set(0)
    size.set(0)
    raise
finally:
    last_run.set_to_current_time()
    duration.set(time.time() - start)
    # write_to_textfile robi atomic rename pod spodem
    write_to_textfile(
        '/var/lib/node_exporter/textfile_collector/backup_job.prom',
        registry
    )
```

### Co należy wiedzieć o textfile collectorze

- **Atomowy zapis to nie luksus, to wymóg.** Zapisuj do `.tmp` i `os.rename()` - rename jest atomowy w POSIX.
- **Pliki nie wygasają.** Jak skrypt przestanie działać, stare wartości będą serwowane w nieskończoność. Zawsze dodaj metrykę typu `*_last_run_timestamp_seconds` i alertuj na "stare timestampy" w PromQL: `time() - backup_last_run_timestamp_seconds > 3600`.
- **Counter w textfile to zwykle zła abstrakcja.** Skrypt który kończy się i zaczyna nie ma "stanu w pamięci" - jeśli ustawisz licznik na 5, potem na 3, Prometheus uzna to za reset i policzy źle. Dla skryptów cron używaj **gauge** ("ile było w tej iteracji") albo **timestamp** ("kiedy ostatnio coś się stało").
- **Permissions:** Node Exporter musi móc czytać pliki. Skrypt musi móc je pisać. Najprościej: jeden user dla obu, albo `chmod 644` dla plików.

---

## 7. Ścieżka B: prometheus_client (własny endpoint)

Dla aplikacji która żyje cały czas - web app, worker, daemon.

### Instalacja

```bash
pip install prometheus_client
```

### Najprostszy serwer

```python
from prometheus_client import start_http_server, Counter, Gauge, Histogram
import time
import random

# DEFINICJE METRYK - tworzysz je RAZ na starcie aplikacji, w globalnym scope
REQUESTS = Counter(
    'app_requests_total',
    'Total requests processed',
    ['endpoint', 'status']
)

ACTIVE_CONNECTIONS = Gauge(
    'app_active_connections',
    'Currently active connections'
)

REQUEST_DURATION = Histogram(
    'app_request_duration_seconds',
    'Request duration in seconds',
    ['endpoint'],
    buckets=(0.01, 0.05, 0.1, 0.5, 1.0, 5.0)
)


def handle_request(endpoint: str):
    ACTIVE_CONNECTIONS.inc()
    try:
        with REQUEST_DURATION.labels(endpoint=endpoint).time():
            time.sleep(random.uniform(0.01, 1.5))
            
            if random.random() < 0.05:
                REQUESTS.labels(endpoint=endpoint, status='500').inc()
                raise RuntimeError("losowy błąd")
            
            REQUESTS.labels(endpoint=endpoint, status='200').inc()
    finally:
        ACTIVE_CONNECTIONS.dec()


if __name__ == '__main__':
    # Wystawia /metrics na 0.0.0.0:8000
    start_http_server(8000)
    print("Metryki dostępne pod http://localhost:8000/metrics")
    
    while True:
        try:
            handle_request(random.choice(['/users', '/orders', '/items']))
        except RuntimeError:
            pass
        time.sleep(0.5)
```

Sprawdzasz: `curl http://localhost:8000/metrics` - zobaczysz Twoje metryki + sporo automatycznych metryk procesu Pythona (GC, deskryptory plików, użycie pamięci - to robi `prometheus_client` z automatu).

### Integracja z Flask

```python
from flask import Flask, request
from prometheus_client import Counter, Histogram, generate_latest, CONTENT_TYPE_LATEST
import time

app = Flask(__name__)

REQUESTS = Counter(
    'flask_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)
LATENCY = Histogram(
    'flask_request_duration_seconds',
    'Request latency',
    ['endpoint']
)


@app.before_request
def before():
    request._start_time = time.time()


@app.after_request
def after(response):
    duration = time.time() - request._start_time
    endpoint = request.endpoint or 'unknown'
    
    REQUESTS.labels(
        method=request.method,
        endpoint=endpoint,
        status=response.status_code
    ).inc()
    LATENCY.labels(endpoint=endpoint).observe(duration)
    
    return response


@app.route('/metrics')
def metrics():
    return generate_latest(), 200, {'Content-Type': CONTENT_TYPE_LATEST}


@app.route('/api/hello')
def hello():
    return {'msg': 'hi'}
```

Dla FastAPI istnieje gotowa biblioteka `prometheus-fastapi-instrumentator` która robi to wszystko za Ciebie - polecam.

### Multiprocess (gunicorn, uwsgi)

Jeśli używasz gunicorna z wieloma workerami, **standardowy in-memory registry nie zadziała** - każdy worker miałby własne liczniki. Rozwiązanie:

```python
import os
os.environ['PROMETHEUS_MULTIPROC_DIR'] = '/tmp/prometheus_multiproc'

from prometheus_client import multiprocess, CollectorRegistry, generate_latest

def metrics_endpoint():
    registry = CollectorRegistry()
    multiprocess.MultiProcessCollector(registry)
    return generate_latest(registry)
```

Plus konfiguracja w `gunicorn.conf.py`:

```python
def child_exit(server, worker):
    from prometheus_client import multiprocess
    multiprocess.mark_process_dead(worker.pid)
```

To jest jedna z tych rzeczy o których łatwo zapomnieć i potem się dziwisz dlaczego liczby są dziwne.

### Dekoratory - skrót dla powtarzających się wzorców

```python
from prometheus_client import Counter, Histogram

CALLS = Counter('myfunc_calls_total', 'Calls to myfunc')
DURATION = Histogram('myfunc_duration_seconds', 'Duration of myfunc')

@DURATION.time()           # automatycznie mierzy czas
@CALLS.count_exceptions()  # liczy wyjątki
def myfunc():
    pass
```

---

## 8. Skrypty krótko żyjące - Pushgateway

Gdy skrypt biega krótko, a nie masz dostępu do textfile collectora (np. CI job, kontener jednorazowy).

```python
from prometheus_client import CollectorRegistry, Gauge, push_to_gateway

registry = CollectorRegistry()
g = Gauge('job_last_success_timestamp_seconds', 'Last success', registry=registry)
g.set_to_current_time()

push_to_gateway(
    'pushgateway.example.com:9091',
    job='nightly_etl',
    registry=registry
)
```

**Pułapki Pushgateway:**

- Pushgateway przechowuje wartości "na zawsze" dopóki nie usuniesz ich explicite. Stare metryki będą serwowane w nieskończoność.
- Liczniki **nie mają sensu** w Pushgateway. Tylko gauge'y/timestampy.
- W zasadach Prometheusa to **anti-pattern dla większości przypadków** - oficjalna dokumentacja mówi wprost "use only for service-level batch jobs". Jak masz wybór - wybierz textfile collector.

---

## 9. Etykiety (labels) - co robić, czego unikać

Etykiety są mocą Prometheusa, ale też miejscem gdzie najłatwiej wystrzelić sobie w stopę.

### Dobra etykieta

- Ma **skończoną i niewielką liczbę wartości** (kilka, kilkanaście, max kilkaset).
- Wartości są **stabilne** - nie zmieniają się przy każdym requeście.
- Pozwalają na sensowną agregację: "pokaż latency per endpoint", "pokaż błędy per status code".

Przykłady: `method`, `status_code`, `endpoint`, `region`, `database`, `queue_name`, `severity`.

### Zła etykieta - cardinality explosion

**Cardinality** to liczba unikalnych szeregów czasowych. Każda nowa wartość etykiety = nowy szereg = pamięć i CPU w Prometheusie. Jeśli dasz jako etykietę `user_id`, `request_id`, `email`, `timestamp` - rozłożysz Prometheusa.

```python
# ŹLE - katastrofa pamięciowa
errors.labels(user_id='12345', request_id='abc-def-...').inc()

# DOBRZE
errors.labels(error_type='validation', endpoint='/users').inc()
```

Reguła: **jeśli wartość pochodzi od użytkownika lub jest unikalna per request - to nie jest etykieta**. To jest log line albo trace.

### Stałe etykiety na poziomie deploymentu

Etykiety które są takie same dla całej aplikacji (`environment="prod"`, `service="api"`, `version="1.2.3"`) **nie powinny być w kodzie** - ustaw je w konfiguracji Prometheusa albo przez `relabel_configs`. Inaczej zaśmiecisz kod aplikacji.

Wyjątek: jeśli musisz koniecznie - użyj `Info` metryki:

```python
from prometheus_client import Info

build_info = Info('app_build', 'Build info')
build_info.info({'version': '1.2.3', 'commit': 'abc123', 'build_date': '2024-01-15'})
```

---

## 10. Konwencje nazewnicze

Trzymanie się konwencji nie jest pedanterią - dashboardy, alerty i biblioteki na nich polegają.

- **`snake_case`** zawsze: `http_requests_total`, nie `httpRequestsTotal`.
- **Prefix domeną** aplikacji: `myapp_db_connections_active`, nie samo `connections_active`.
- **Sufiks `_total`** dla counterów: `requests_total`, `errors_total`, `bytes_processed_total`.
- **Jednostka w nazwie**: `_seconds`, `_bytes`, `_meters`. Nigdy nie `_milliseconds` ani `_kilobytes` - Prometheus przyjmuje SI base units.
- **Histogram** nie potrzebuje `_total` - to nie counter z perspektywy semantycznej. Ale jego wewnętrzny licznik `_count` go ma (biblioteka tworzy go sama).
- **Plurals dla liczników, singular dla gauge'y** zwykle czytają się lepiej: `requests_total` (counter), `queue_size` (gauge).

Dobre nazwy:
```
http_requests_total
http_request_duration_seconds
db_connections_active
backup_last_success_timestamp_seconds
disk_used_bytes
```

Złe nazwy:
```
requests              # bez sufiksu, bez prefiksu
HTTPRequestsTotal     # nie snake_case
latency_ms            # zła jednostka
queue                 # nieinformatywne
```

---

## 11. Konfiguracja Prometheusa do scrapowania

Po stronie Prometheusa (`prometheus.yml`):

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # Node Exporter - łapie też metryki z textfile collectora
  - job_name: 'node'
    static_configs:
      - targets: ['server1:9100', 'server2:9100']

  # Aplikacja Pythonowa ze ścieżki B
  - job_name: 'myapp'
    static_configs:
      - targets: ['app1:8000', 'app2:8000']
        labels:
          environment: 'production'  # etykieta dodawana przez Prometheus
          service: 'api'

  # Pushgateway
  - job_name: 'pushgateway'
    honor_labels: true  # ważne - bez tego Prometheus nadpisze etykietę 'job'
    static_configs:
      - targets: ['pushgateway:9091']
```

Po restarcie Prometheusa: `http://prometheus:9090/targets` pokaże stan.

Sprawdzanie metryk w UI Prometheusa: `http://prometheus:9090/graph` i wpisuj nazwy metryk.

---

## 12. Częste błędy i jak ich uniknąć

**Tworzenie metryki w funkcji handler.** Metryki definiuj raz, w globalnym scope modułu. Tworzenie ich za każdym requestem to bug.

```python
# ŹLE
def handle():
    counter = Counter('foo', 'bar')  # za każdym razem nowa! albo crash przy duplikacie
    counter.inc()

# DOBRZE
COUNTER = Counter('foo', 'bar')

def handle():
    COUNTER.inc()
```

**Zapominanie o `.labels()`.** Jeśli metryka ma etykiety, musisz je podać przed `.inc()`/`.set()`/`.observe()`.

```python
# ŹLE - to wyrzuci błąd
REQUESTS.inc()

# DOBRZE
REQUESTS.labels(method='GET', status='200').inc()
```

**Mylenie counter z gauge.** "Liczba aktywnych połączeń" to gauge, nie counter. "Liczba wszystkich obsłużonych requestów od startu" to counter. Jak zrobisz odwrotnie - PromQL wyplują śmieci.

**Zła konfiguracja kubełków histogramu.** Domyślne kubełki (5ms-10s) są dobre dla web HTTP. Dla zadań trwających minuty/godziny - przeskaluj.

```python
# Dla backupów które trwają minuty/godziny
backup_duration = Histogram(
    'backup_duration_seconds',
    'Backup duration',
    buckets=(60, 300, 600, 1800, 3600, 7200, 14400)  # 1min - 4h
)
```

**Brak monitoringu samego monitoringu.** Zawsze alertuj na `up == 0` (Prometheus nie może doczepić się do targeta) i na "stare timestampy" w textfile metrykach.

**Pisanie do textfile bez atomic rename.** Node Exporter może przeczytać pół-pliku i wyrzucić błąd parsera. Zawsze tmp file + rename.

**Cardinality explosion przez user-supplied input.** Najczęstszy zabójca Prometheusa. Nigdy nie etykietuj surowymi wartościami od użytkownika.

**Mierzenie wszystkiego.** Każda metryka kosztuje. Skup się na tym co rzeczywiście zobaczysz w dashboardzie albo użyjesz w alercie. Reszta to szum.

---

## 13. Pełny przykład end-to-end

Realny scenariusz: skrypt cron który raz na godzinę synchronizuje dane z zewnętrznego API do bazy. Chcemy wiedzieć: czy się udało, ile rekordów, jak długo trwało, kiedy ostatnio.

```python
#!/usr/bin/env python3
"""
sync_external_api.py - cron job uruchamiany co godzinę.

Eksportuje metryki do Node Exporter textfile collectora.
Wymaga: pip install prometheus_client requests
"""
import logging
import sys
import time
from pathlib import Path

import requests
from prometheus_client import (
    CollectorRegistry,
    Counter,
    Gauge,
    write_to_textfile,
)

METRICS_FILE = '/var/lib/node_exporter/textfile_collector/api_sync.prom'
API_URL = 'https://example.com/api/data'

logging.basicConfig(level=logging.INFO, format='%(asctime)s %(levelname)s %(message)s')
log = logging.getLogger(__name__)


def setup_metrics():
    """Tworzy świeży registry dla tej iteracji."""
    registry = CollectorRegistry()
    
    metrics = {
        'last_run': Gauge(
            'api_sync_last_run_timestamp_seconds',
            'Unix timestamp ostatniego uruchomienia',
            registry=registry,
        ),
        'last_success': Gauge(
            'api_sync_last_success_timestamp_seconds',
            'Unix timestamp ostatniego udanego uruchomienia',
            registry=registry,
        ),
        'duration': Gauge(
            'api_sync_duration_seconds',
            'Czas trwania ostatniej synchronizacji',
            registry=registry,
        ),
        'success': Gauge(
            'api_sync_success',
            '1 jeśli ostatni run udany, 0 jeśli błąd',
            registry=registry,
        ),
        'records': Gauge(
            'api_sync_records_processed',
            'Liczba rekordów przetworzonych w ostatnim runie',
            ['operation'],  # insert/update/delete
            registry=registry,
        ),
        'errors': Counter(
            # Counter w textfile - tutaj OK bo to suma per run, nie running total
            # Ale traktujemy jako "ile w ostatnim runie" - więc gauge byłby semantycznie czystszy
            'api_sync_run_errors_total',
            'Liczba błędów w ostatnim runie',
            ['error_type'],
            registry=registry,
        ),
    }
    return registry, metrics


def fetch_data() -> list:
    response = requests.get(API_URL, timeout=30)
    response.raise_for_status()
    return response.json()


def upsert_records(records: list) -> dict:
    inserts = updates = deletes = 0
    for record in records:
        # ... logika ...
        inserts += 1
    return {'insert': inserts, 'update': updates, 'delete': deletes}


def main() -> int:
    registry, m = setup_metrics()
    start = time.time()
    success = False
    
    try:
        m['last_run'].set_to_current_time()
        
        log.info("Pobieranie danych z API")
        records = fetch_data()
        log.info("Otrzymano %d rekordów", len(records))
        
        log.info("Zapisywanie do bazy")
        counts = upsert_records(records)
        
        for op, count in counts.items():
            m['records'].labels(operation=op).set(count)
        
        m['last_success'].set_to_current_time()
        success = True
        log.info("Synchronizacja zakończona pomyślnie")
        return 0
        
    except requests.exceptions.RequestException as e:
        log.error("Błąd API: %s", e)
        m['errors'].labels(error_type='api').inc()
        return 1
    except Exception as e:
        log.exception("Nieoczekiwany błąd")
        m['errors'].labels(error_type='unknown').inc()
        return 2
    finally:
        m['duration'].set(time.time() - start)
        m['success'].set(1 if success else 0)
        
        try:
            Path(METRICS_FILE).parent.mkdir(parents=True, exist_ok=True)
            write_to_textfile(METRICS_FILE, registry)
            log.info("Metryki zapisane do %s", METRICS_FILE)
        except Exception as e:
            log.error("Nie udało się zapisać metryk: %s", e)


if __name__ == '__main__':
    sys.exit(main())
```

W `crontab`:

```
0 * * * * /usr/bin/python3 /opt/scripts/sync_external_api.py >> /var/log/api_sync.log 2>&1
```

Po stronie Prometheusa - przykładowe alerty (`alerts.yml`):

```yaml
groups:
- name: api_sync
  rules:
  - alert: ApiSyncStale
    expr: time() - api_sync_last_run_timestamp_seconds > 5400  # >90 min
    for: 5m
    annotations:
      summary: "Sync API nie uruchamiał się od ponad 90 minut"
      
  - alert: ApiSyncFailing
    expr: api_sync_success == 0
    for: 10m
    annotations:
      summary: "Ostatni sync API się nie powiódł"
      
  - alert: ApiSyncSlow
    expr: api_sync_duration_seconds > 600
    annotations:
      summary: "Sync API trwa ponad 10 minut"
```

Przykładowe zapytania PromQL do dashboardu:

```promql
# Czas od ostatniego udanego synca (w minutach)
(time() - api_sync_last_success_timestamp_seconds) / 60

# Rekordy przetworzone per typ operacji w ostatnim runie
api_sync_records_processed

# Czy sync działa
api_sync_success
```

---

## Zwięzły cheat sheet

```python
# Import
from prometheus_client import Counter, Gauge, Histogram, Summary, Info

# Definicja w globalnym scope
REQUESTS = Counter('app_requests_total', 'help', ['method', 'status'])
QUEUE = Gauge('app_queue_size', 'help')
LATENCY = Histogram('app_latency_seconds', 'help', ['endpoint'],
                   buckets=(0.01, 0.1, 1.0, 10.0))

# Użycie
REQUESTS.labels(method='GET', status='200').inc()
QUEUE.set(42)
QUEUE.inc(); QUEUE.dec()
with LATENCY.labels(endpoint='/api').time():
    do_work()

# Ekspozycja - opcja 1: własny serwer
from prometheus_client import start_http_server
start_http_server(8000)

# Ekspozycja - opcja 2: textfile
from prometheus_client import write_to_textfile, CollectorRegistry
write_to_textfile('/var/lib/node_exporter/textfile_collector/job.prom', registry)

# Ekspozycja - opcja 3: pushgateway
from prometheus_client import push_to_gateway
push_to_gateway('pushgateway:9091', job='myjob', registry=registry)
```

---

## Co dalej

- **PromQL** - drugi ważny temat, bez którego metryki są bezużyteczne. `rate()`, `histogram_quantile()`, `sum by()`, `irate()`.
- **Grafana** - dashboardy które robią z metryk coś czytelnego.
- **Alertmanager** - reguły alertów + routing (Slack, PagerDuty, email).
- **OpenTelemetry** - następna generacja: metryki + tracing + logi w jednym standardzie. Warto śledzić, ale `prometheus_client` jest dziś bezpiecznym wyborem produkcyjnym.

Oficjalne dokumenty:
- https://prometheus.io/docs/instrumenting/writing_clientlibs/
- https://prometheus.io/docs/practices/naming/
- https://github.com/prometheus/client_python
- https://github.com/prometheus/node_exporter#textfile-collector
