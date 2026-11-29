# Budżet domowy

Prosta aplikacja PWA do prowadzenia domowego budżetu: dochody, wydatki
stałe i nieregularne, oszczędności, cele oraz historia miesięcy.
Wygląd i menu wzorowane na [tv_db](https://github.com/szymonsechawer/tv_db).

Aplikacja działa w całości w przeglądarce, bez backendu i bez budowania.

## Dane

- Dane zapisują się automatycznie w pamięci przeglądarki na urządzeniu
  (localStorage).
- **Menu → Baza danych → Zapisz do pliku** zapisuje wszystko (miesiące,
  pozycje, odhaczenia, cele, motyw) do pliku `budzet-RRRR-MM-DD.json`.
- **Otwórz plik** wczytuje taki plik, np. na innym urządzeniu.
- Pliki z danymi nie są częścią repozytorium – repozytorium jest publiczne,
  więc nie wrzucaj tu swoich plików JSON.

## Struktura

```
index.html              cała aplikacja (HTML, CSS, JS)
manifest.webmanifest    manifest PWA (dodawanie do ekranu głównego)
service-worker.js       cache plików – działanie offline
icons/                  ikony aplikacji
.github/workflows/      wdrażanie na GitHub Pages
```

## Hosting

Repozytorium publikuje się na GitHub Pages przez workflow
`.github/workflows/static.yml` przy każdym pushu do `main`.
Przy zmianie plików aplikacji podnieś `CACHE_NAME` w `service-worker.js`.
