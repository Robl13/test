# Mystique by Magda - Animowane Logo

Projekt zawiera animację dla logo z kwiatkiem lotosu na stronie mystiquebymagda.pl

## 📁 Pliki w projekcie

- **animated-logo-demo.html** - Pełne demo animowanego logo (otwórz w przeglądarce)
- **logo-animation.css** - Gotowy CSS do integracji z istniejącą stroną
- **README.md** - Ten plik z instrukcjami

## 🚀 Jak zintegrować z istniejącą stroną

### Opcja 1: Szybka integracja (dla prostego obrazka/SVG)

1. **Dodaj plik CSS do swojej strony:**
   ```html
   <link rel="stylesheet" href="logo-animation.css">
   ```

2. **Dodaj klasę do swojego logo:**
   ```html
   <!-- Przed: -->
   <img src="logo.png" alt="Mystique by Magda">

   <!-- Po: -->
   <div class="mystique-logo-animated fade-in">
       <img src="logo.png" alt="Mystique by Magda">
   </div>
   ```

### Opcja 2: Integracja z WordPress

1. **Przez panel WordPress:**
   - Wejdź w: Wygląd → Dostosuj → Dodatkowy CSS
   - Skopiuj zawartość pliku `logo-animation.css`
   - Wklej i zapisz

2. **Przez FTP/cPanel:**
   - Wgraj plik `logo-animation.css` do folderu `/wp-content/themes/twoj-motyw/css/`
   - W pliku `header.php` lub `functions.php` dodaj:
   ```php
   wp_enqueue_style('logo-animation', get_template_directory_uri() . '/css/logo-animation.css');
   ```

3. **Dodaj klasę do logo:**
   - Znajdź logo w pliku `header.php` lub użyj inspektora przeglądarki
   - Dodaj klasę `mystique-logo-animated` do elementu z logo

### Opcja 3: Dla logo SVG z animacją poszczególnych elementów

Jeśli Twoje logo to plik SVG i chcesz animować poszczególne płatki:

1. Upewnij się, że plik SVG ma odpowiednie klasy dla elementów:
   ```svg
   <svg class="mystique-logo">
       <path class="petal" d="..."/>
       <path class="petal" d="..."/>
       <circle class="center" cx="50" cy="50" r="10"/>
   </svg>
   ```

2. Dodaj klasę `mystique-logo-animated` do kontenera:
   ```html
   <div class="mystique-logo-animated">
       <svg class="mystique-logo">...</svg>
   </div>
   ```

## 🎨 Dostępne klasy CSS

| Klasa | Efekt |
|-------|-------|
| `mystique-logo-animated` | Podstawowa animacja pulsowania/świecenia |
| `mystique-logo-animated fade-in` | Animacja wjazdu przy ładowaniu strony |
| `mystique-logo-animated rotate` | Dodatkowa delikatna rotacja (30s) |

## ⚙️ Dostosowanie animacji

### Zmiana szybkości animacji

W pliku `logo-animation.css` znajdź i zmień wartości:

```css
/* Zmień 3s na inną wartość (np. 2s = szybciej, 5s = wolniej) */
animation: logoGlow 3s ease-in-out infinite;
```

### Zmiana intensywności efektu

```css
/* Zmień wartości scale (domyślnie 1.02 i 1.05) */
50% {
    transform: scale(1.02); /* Zwiększ dla mocniejszego efektu */
}
```

### Wyłączenie hover efektu

Usuń lub zakomentuj tę sekcję w CSS:

```css
/* .mystique-logo-animated:hover img,
.mystique-logo-animated:hover svg {
    transform: scale(1.05);
} */
```

## 🎯 Przykłady użycia

### Przykład 1: Proste logo z delikatną animacją
```html
<div class="mystique-logo-animated">
    <img src="mystique-logo.png" alt="Mystique by Magda" width="200">
</div>
```

### Przykład 2: Logo z animacją wjazdu i rotacją
```html
<div class="mystique-logo-animated fade-in rotate">
    <img src="mystique-logo.png" alt="Mystique by Magda" width="200">
</div>
```

### Przykład 3: Logo w nagłówku (header)
```html
<header>
    <nav>
        <a href="/" class="logo-link">
            <div class="mystique-logo-animated fade-in">
                <img src="mystique-logo.png" alt="Mystique by Magda">
            </div>
        </a>
        <ul>...</ul>
    </nav>
</header>
```

## 📱 Responsywność

Animacje są automatycznie dostosowane do urządzeń mobilnych:
- Mniejsza intensywność efektu hover na mobile
- Wyłączenie animacji dla użytkowników preferujących redukcję ruchu

## 🔧 Rozwiązywanie problemów

**Problem:** Animacja nie działa
- ✅ Sprawdź czy plik CSS jest poprawnie podlinkowany
- ✅ Sprawdź czy klasa `mystique-logo-animated` jest dodana do HTML
- ✅ Otwórz konsolę przeglądarki (F12) i szukaj błędów

**Problem:** Animacja jest za szybka/wolna
- ✅ Zmień wartości czasu w `animation` (np. `3s` → `5s`)

**Problem:** Logo "skacze" lub źle się wyświetla
- ✅ Upewnij się że kontener ma `display: inline-block` lub `display: block`
- ✅ Sprawdź czy nie ma konfliktów z innymi stylami CSS

## 📞 Wsparcie

Jeśli potrzebujesz pomocy z integracją:
1. Otwórz demo `animated-logo-demo.html` w przeglądarce
2. Sprawdź czy efekt działa poprawnie
3. Porównaj strukturę HTML z Twoją stroną

## 📄 Licencja

Kod stworzony dla mystiquebymagda.pl - możesz swobodnie modyfikować i używać.

---

**Stworzone przez Claude** 🤖
**Data:** 2025-12-01
