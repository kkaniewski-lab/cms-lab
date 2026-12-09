# Motyw blokowy WordPress – Moja Firma

**Autor:** Konrad Kaniewski

---

## Struktura katalogów i plików motywu

```text
mojafirma/
├── parts/
│   ├── footer.html        # Część szablonu: stopka witryny
│   └── header.html        # Część szablonu: nagłówek z tytułem i nawigacją
├── patterns/
│   └── hero-cta.php       # Własny wzorzec blokowy: sekcja powitalna Hero z przyciskiem CTA
├── screenshot/            # Zrzuty ekranu działającego motywu
├── templates/
│   ├── 404.html           # Szablon błędu 404 z wyszukiwarką
│   ├── archive.html       # Szablon archiwum wpisów i kategorii
│   ├── front-page.html    # Szablon strony głównej
│   ├── index.html         # Główny szablon awaryjny (fallback)
│   ├── page.html          # Szablon statycznych podstron (np. O nas, Kontakt)
│   └── single.html        # Szablon pojedynczego wpisu blogowego
├── README.md              # Dokumentacja projektu
├── style.css              # Nagłówek identyfikacyjny motywu
└── theme.json             # Globalne ustawienia układu, palety kolorów i stylów bloków

UŻYCIE AI
Zakres użycia: Weryfikacja składni pliku theme.json, wygenerowanie bazowej struktury szablonów HTML (templates/, parts/), przygotowanie nagłówka rejestracji wzorca patterns/hero-cta.php na bazie własnego układu Hero z MP1
