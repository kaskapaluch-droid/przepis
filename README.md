# Algorytm: Przepis na Naleśniki (wersja web + tablety)

Prosta gra ucząca zasady **algorytmu** (kolejności kroków), zaprojektowana dla uczniów klas 4–6 i szkół specjalnych. Działa w przeglądarce, na komputerach i **tabletach** (duże przyciski XXL).

## Demo lokalne
Po prostu otwórz plik `index.html` w przeglądarce.

## Deployment na Vercel (statyczny hosting)
1. Utwórz repo na GitHubie i wgraj pliki z tej paczki.
2. Na [https://vercel.com](https://vercel.com) → **New Project** → wybierz repo.
3. Ustawienia buildu:
   - Framework Preset: **Other**
   - Build Command: *(puste)*
   - Output Directory: **/**
4. Deploy. To wszystko — to czysta statyczna strona.

> Jeśli zamiast GitHuba wolisz „drag & drop”: na stronie Vercel **Deploy a Project** przeciągnij cały folder paczki — zadziała tak samo.

## Co jest w środku
- `index.html` — cała aplikacja w jednym pliku (HTML/CSS/JS).
- `vercel.json` — mała konfiguracja (ładne URLe, brak slashy na końcu).
- `.gitignore`, `LICENSE (MIT)`, `README.md`.

## Testy
W aplikacji jest przycisk **Testy 🧪**, który sprawdza walidator sekwencji: przypadek poprawny, zamiana kroków, zbyt krótka sekwencja oraz duplikat.

## Licencja
MIT © 2025
