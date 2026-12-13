# Czynniki wpływające na ceny mieszkań w Polsce

Projekt zaliczeniowy z przedmiotu **Analiza i wizualizacja danych – Pandas, Data Frame** (WSB Merito Chorzów, rok akad. 2026/2027).

**Autor:** Cezary Kalinowski, grupa 1CW_II3_INF_PP_N_3

## Opis problemu

Celem projektu jest statystyczna analiza ofert sprzedaży mieszkań w 15 największych miastach Polski i odpowiedź na pytanie, które cechy mieszkania i jego otoczenia w największym stopniu wpływają na cenę za metr kwadratowy. Analiza obejmuje m.in. porównanie miast, wpływ powierzchni, wieku budynku, odległości od centrum i udogodnień (winda, parking, balkon) oraz zmiany cen w okresie sierpień 2023 – czerwiec 2024.

## Dane

| Źródło | Zawartość | Plik w repozytorium |
|---|---|---|
| [Apartment Prices in Poland (Kaggle)](https://www.kaggle.com/datasets/krzysztofjamroz/apartment-prices-in-poland) | miesięczne oferty sprzedaży mieszkań, 08.2023–06.2024, ok. 196 tys. obserwacji | `dane/kaggle/apartments_pl_RRRR_MM.csv` |
| [NBP – Baza cen nieruchomości mieszkaniowych (BaRN)](https://nbp.pl/statystyka-i-sprawozdawczosc/rynek-nieruchomosci/) | kwartalne średnie ceny ofertowe i transakcyjne za m² w 17 miastach | `dane/nbp_ceny_mieszkan.xlsx` |

Pliki z danymi nie są przechowywane w repozytorium (folder `dane/` jest wykluczony w `.gitignore`). Przed uruchomieniem notebooków należy pobrać oba zbiory i umieścić je zgodnie z tabelą powyżej.

## Struktura repozytorium

```
├── dane/                                   dane źródłowe i przetworzone (lokalnie)
├── notebooki/
│   ├── 01_wczytanie_i_preprocessing.ipynb  wczytanie, duplikaty, braki, zmienne pochodne
│   ├── 02_wizualizacja_i_statystyki.ipynb  wykresy, dashboard, statystyki opisowe, rozkłady, testy
│   ├── 03_analiza_zaawansowana.ipynb       korelacja, regresja liniowa i wielokrotna, ANOVA, proporcje
│   └── 04_porownanie_z_NBP.ipynb           porównanie cen ofertowych z danymi NBP
├── raport/                                 raport końcowy i prezentacja
└── requirements.txt
```

Notebooki należy uruchamiać w kolejności numeracji – notebook 01 zapisuje przetworzone dane (`dane/mieszkania.pkl`, `dane/oferty_miesieczne.pkl`), z których korzystają kolejne.

## Uruchomienie

```
pip install -r requirements.txt
jupyter lab
```
