# Zapytaj Poznań

**Fabryka PIAST AI · AI for safer city · Politechnika Poznańska · 19–20 grudnia 2026**

![Analiza przejazdu rowerowego przy rondzie Śródka z mapą i zestawieniem źródeł](docs/srodka.png)

Czy warto spowolnić auta przed przejazdem rowerowym przy rondzie Śródka? W tym przykładzie aplikacja proponuje najpierw zmierzyć prędkość na dojeździe. Obok wniosku pokazuje mapę, dostępne dane i braki w pomiarach.

Zespół przygotował dwie wersje demonstracji. [Makieta](demo_v6/) działa w przeglądarce i korzysta z reguł. [Aplikacja](app/README.md) łączy dane GUS z modelami PCSS. Symulowane odpowiedzi mieszkańców nie są wynikami konsultacji społecznych. W scenariuszu wykorzystano syntetyczne notatki SOR.

[Założenia i ograniczenia](KONCEPCJA.md) · [Repozytorium zespołu](https://github.com/PTQ-22/zapytaj-poznan)

## Od czego zacząć

1. [KONCEPCJA.md](KONCEPCJA.md) – aktualny pomysł, sprawdzone liczby, ograniczenia, otwarte sprawy. Czytaj najpierw.
0. [app/](app/) – działająca aplikacja na modelach PCSS i danych GUS: `python3 app/server.py` (wymaga kluczy w `.env`, opis w `app/README.md`).
2. [demo_v6/](demo_v6/) – aktualna makieta: rozmowa po lewej, teczka pytania po prawej. Dowolne pytanie jest rozpoznawane regułami (`engine.js`) i trafia do profili mieszkańców oraz notatek SOR; pytania o ulice także do bazy policji i światłowodu. Notatki SOR i policja są liczone na żywo w przeglądarce (tabela liczników i zdarzenia z godzinami w `data.json`). Reakcje mieszkańców na własne pytania są przykładowe. Wygląd wzorowany na projekcie muutto. Starsze wersje: [demo_v5/](demo_v5/), [demo_v4/](demo_v4/), [demo_v3/](demo_v3/), [demo/](demo/).
3. [research/](research/) – materiały, z których pomysł powstał. Część jest starsza niż obecna koncepcja, patrz uwagi w `research/README.md`.
4. [tools/](tools/) – skrypty, którymi liczono dane. Bez danych źródłowych się nie uruchomią.

## Uruchomienie demo

```sh
cd demo_v6 && python3 -m http.server 8000
```

Otwórz http://localhost:8000. Serwer jest potrzebny, bo strona wczytuje `data.json`.

## Czego tu nie ma

- Notatek SOR od organizatora (`hackathon_dane.csv`) ani pełnego odczytu notatek. W repo są tylko liczby zbiorcze.
- Surowej bazy policyjnej, mapy dróg rowerowych i nagrań ze światłowodu.
- Kluczy do PCSS. Skrypty czytają klucz z lokalnej konfiguracji.
