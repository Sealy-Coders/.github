# Sealy Coders

Zespół studencki biorący udział w hackathonach programistycznych. Poniższe projekty powstały podczas **HackNation 2026**.

---

## Zespół

| Imię i nazwisko | GitHub | LinkedIn |
| :--- | :--- | :--- |
| **Damian Mitros** | [DamMitros](https://github.com/DamMitros) | [damian-mitros](https://www.linkedin.com/in/damian-mitros) |
| **Aleksandra Stadnicka** | [astadnicka](https://github.com/astadnicka) | [aleksandra-stadnicka](https://www.linkedin.com/in/aleksandra-stadnicka-b68aaa30a/) |
| **Jagoda Kuczkowska** | [kuczkoowska](https://github.com/kuczkoowska) | [jagoda-kuczkowska](https://www.linkedin.com/in/jagoda-kuczkowska-117151354/) |
| **Marta Piotrowska** | [martapiotrowska257](https://github.com/martapiotrowska257) | [marta-piotrowska](https://www.linkedin.com/in/marta-piotrowska-17a93335a) |
| **Szymon Wątorowski** | [szywat](https://github.com/szywat) | [szymon-watorowski](https://www.linkedin.com/in/szymon-watorowski) |

---

## HackNation 2026

### Bliskie Sercu — Misja AED (`sealy-coders/aed`)
> *„Dane, które przywracają rytm.”*

Natywny moduł (`mcod.aed`) zintegrowany bezpośrednio z otwartym kodem portalu **dane.gov.pl** (MCOD), rozwiązujący problem rozproszonych i niezweryfikowanych baz defibrylatorów AED w Polsce.

- **Kluczowe funkcjonalności:**
  - Automatyczny potok agregacji i deduplikacji danych (`scraper.py`, `etl.py`) łączący zasoby `dane.gov.pl` oraz OpenAEDMap / OpenStreetMap.
  - Przypisanie przestrzenne punktów do 2 477 gmin w Polsce (kody TERYT) na podstawie granic GeoJSON (`geo.py`).
  - Parser godzin dostępności w czasie rzeczywistym (`opening_hours.py`, `status.py`).
  - Interaktywna mapa gmin i pojedynczych urządzeń (MapLibre GL) zgodna ze standardami dostępności **WCAG**.
  - Udostępnianie ustrukturyzowanych danych poprzez **JSON:API** oraz eksport do `.xlsx`.
- **Stack technologiczny:** Python, Django (MCOD), PostgreSQL, Elasticsearch, Next.js, MapLibre GL, Docker.
- **Demonstracja wideo:** [Zobacz nagranie projektu AED](https://youtu.be/UAhaButNntQ)
- **Repozytorium:** [`sealy-coders/aed`](https://github.com/sealy-coders/aed)

---

### DocKIO — Odwołania2json (`sealy-coders/json`)
> *Inteligentny silnik zamieniający wielodokumentowe akta spraw KIO w kanoniczny model danych JSON dla Urzędu Zamówień Publicznych (UZP).*

Suwerenne rozwiązanie **on-premise** (bez wymagań GPU), automatyzujące ekstrakcję danych z niejednorodnych dokumentów PDF oraz skanów (odwołań, pełnomocnictw i potwierdzeń przelewów).

- **Kluczowe funkcjonalności:**
  - 5-etapowy potok przetwarzania: ekstrakcja tekstu + słownikowy OCR (Tesseract PL), lokalna klasyfikacja ML, deklaratywna ekstrakcja regułami YAML, agregacja całej sprawy oraz walidacja ze schematami JSON.
  - **Zero zgadywania (`no_guess`)** i pełna audytowalność (`.trace.json`) — każde wyekstrahowane pole posiada dokładny cytat źródłowy, numer strony i wskaźnik pewności.
  - Krzyżowa weryfikacja spójności między dokumentami w ramach jednej sprawy (np. zgodność NIP/KRS odwołującego i mocodawcy).
  - Skuteczność **F1 = 0.998** (1.000 dla pełnomocnictw) potwierdzona 43 testami jednostkowymi.
- **Stack technologiczny:** Python, FastAPI, Streamlit / HTML+JS, scikit-learn (`joblib`), Tesseract OCR, YAML, JSON Schema, Docker.
- **Repozytorium:** [`sealy-coders/json`](https://github.com/sealy-coders/json)
