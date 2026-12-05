# GPW Smart Assistant (StockMW) — v3.0 Multi-Portfolio

Aplikacja Streamlit do analizy i zarządzania portfelem na GPW (Giełda Papierów Wartościowych w Warszawie). Obsługuje 3 portfele równolegle: Erste BM, ING, IKE/IKZE DM BOŚ.

## Struktura

```
app.py                      # główny plik (5 tabów)
src/
  stockwatch_scraper.py     # 4-poziomowy scraper: Stockwatch → Biznesradar → Yahoo Finance → mock
  pdf_parser.py             # parser wyciągów PDF z DM BOŚ (IKE/IKZE)
  migrate_to_multiportfolio.py  # jednorazowy skrypt migracji (już wykonany)
data/
  erste/                    # holdings, history, transactions, entry_prices
  ing/
  ikze/
  */portfolio_settings.json # cookie ASP.NET_SessionId — GITIGNORED
config/
  erste_watchlist.json      # watchlisty per-portfolio
  ing_watchlist.json
  ikze_watchlist.json
  strategy.json
```

## Instalacja i uruchomienie

```bash
cd ~/Projekty/gpw-portfolio-app
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Deployment

Repozytorium **MUSI być publiczne** — Streamlit Cloud nie może klonować prywatnych repo na darmowym planie.
URL produkcyjny: https://gpw-ytkoofwmrlmqo2jpq8hnna.streamlit.app/

## Zmienne środowiskowe / sekrety

Brak kluczy API — wszystkie dane są publiczne. Jedyna „wrażliwa" wartość to:
- `ASP.NET_SessionId` — cookie sesji Stockwatch.pl, przechowywane w `data/*/portfolio_settings.json` (gitignored)
- Bez tego cookie scraper fallbackuje do Yahoo Finance (L3) lub danych mock (L4)

## Strategie per-portfolio

- **Erste / ING** — wartościowe: CZ 30%, C/WK 20%, EV/EBITDA 20%, DY 10%, Trend 20%; SL −10%, TP +25%
- **IKE/IKZE** — wzrostowe: EV 30%, Trend 45%, DY 0%; brak SL/TP; alarm ETF ≥5% od 60/40; horyzont 2051

## Ważne ograniczenia techniczne

- `pdfplumber` MUSI być w wersji `<0.11` — nowsza wymaga `pypdfium2` (binarka nie działa na Streamlit Cloud Linux)
- Stockwatch.pl to ASP.NET (nie PHP) — właściwa nazwa cookie: `ASP.NET_SessionId`
- Pliki cookie są wczytywane z `data/*/portfolio_settings.json` — uzupełnij po zalogowaniu się na Stockwatch.pl

## Formaty importu danych

- **Erste BM**: CSV `Instrumenty_finansowe_raport_*.csv` → Tab „Inwestuj" → „Wczytaj plik Erste"
- **ING Bank**: CSV `historiaTransakcji_*.csv` → kodowanie CP1250, format DD-MM-YYYY
- **DM BOŚ (IKE+IKZE)**: PDF „Historia zleceń" → 3 linie na transakcję, cena = wartość/ilość

## Aktualny stan (2026-12-05)

Ostatni commit: `refactor: Tab 3 Erste — tracker zysku (portfel + gotówka − wkład własny)`. Aplikacja działa stabilnie na Streamlit Cloud. 5 tabów w pełni funkcjonalnych.

## Żelazna zasada projektu

Po każdej sesji zaktualizuj `~/Desktop/GPW_Portfolio_Assistant_Status/PROJECT_STATUS.md` z datą, opisem zmian i planami na następną sesję.
