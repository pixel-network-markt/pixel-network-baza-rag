# Pixel Marketing - Główna Instrukcja Nowej Strony

> Data utworzenia: 2025-12-25

## 🎯 Cel Projektu

Stworzenie **nowoczesnej, responsywnej i interaktywnej** strony internetowej dla Pixel Marketing z wykorzystaniem:
- **Node.js** - backend
- **Tailwind CSS** - stylowanie
- **Gradient brandu** - kolory marki
- **Animacje** - interaktywność

---

## 🎨 Kolory Marki (POPRAWNE)

### Gradient Główny
```css
background: linear-gradient(to right, #1DD8FF, #AF81F3);
```

- **Lewy kolor**: `#1DD8FF` (cyjan/turkusowy)
- **Prawy kolor**: `#AF81F3` (fioletowy)

### Zastosowanie Gradientu
- Przyciski CTA
- Nagłówki sekcji
- Elementy wyróżniające
- Tła sekcji hero
- Podkreślenia i akcenty

### Kolory Dodatkowe
- **Tekst ciemny**: `#1C1C1E` (prawie czarny)
- **Tekst jasny**: `#FFFFFF` (biały)
- **Tło jasne**: `#F5F5F7` (jasnoszary)
- **Tło ciemne**: `#000000` lub gradient

---

## 📱 Responsywność - Wymagania

### Breakpointy (Tailwind CSS)
```
sm:  640px  - telefony (landscape)
md:  768px  - tablety
lg:  1024px - laptopy
xl:  1280px - desktopy
2xl: 1536px - duże ekrany
```

### Priorytety Responsywności
1. **Mobile First** - projektowanie od najmniejszego ekranu
2. **Touch Friendly** - przyciski min. 44x44px
3. **Czytelność** - fonty min. 16px na mobile
4. **Obrazy** - responsive images (srcset)
5. **Menu** - hamburger menu na mobile

---

## ⚡ Interaktywność - Wymagania

### Animacje Podstawowe
- **Hover effects** - na przyciskach i linkach
- **Smooth scroll** - płynne przewijanie do sekcji
- **Fade in** - pojawianie się elementów przy scrollu
- **Slide in** - wsuwanie się sekcji
- **Gradient animation** - animowany gradient na hero

### Interaktywne Elementy
- **Formularze** - walidacja real-time
- **Przyciski CTA** - efekty hover z gradientem
- **Portfolio** - hover z powiększeniem/overlay
- **Menu** - animowane rozwijanie
- **Loading states** - spinners przy wysyłce form

---

## 🏗 Struktura Strony

### Sekcje (od góry)

1. **Navigation** - sticky menu z gradientem
2. **Hero Section** - gradient background, animowany tekst
3. **Usługi** - 6 kart z ikonami i hover effects
4. **Portfolio** - grid z projektami, lightbox
5. **O mnie** - zdjęcie + tekst, animacja fade-in
6. **Proces** - timeline z animacją
7. **Testimoniale** - slider z opiniami (opcjonalnie)
8. **CTA Section** - duży przycisk z gradientem
9. **Kontakt** - formularz + dane kontaktowe
10. **Footer** - linki, social media, copyright

---

## 🛠 Stack Technologiczny

### Backend (Node.js)
- **Express.js** - serwer
- **Nodemailer** - wysyłka emaili z formularza
- **Body-parser** - parsowanie danych
- **CORS** - jeśli potrzebne

### Frontend
- **HTML5** - semantyczny markup
- **Tailwind CSS** - utility-first styling
- **Vanilla JS** lub **Alpine.js** - interaktywność
- **AOS** lub **GSAP** - biblioteka animacji (opcjonalnie)

### Build Tools
- **PostCSS** - przetwarzanie Tailwind
- **Autoprefixer** - prefiksy CSS
- **PurgeCSS** - optymalizacja rozmiaru CSS

---

## 📋 Funkcjonalności - Lista

✅ Wymagane:
- [ ] Responsive design (mobile, tablet, desktop)
- [ ] Sticky navigation
- [ ] Smooth scroll
- [ ] Formularz kontaktowy działający
- [ ] Walidacja formularzy
- [ ] Animacje scroll (fade-in, slide-in)
- [ ] Hover effects na wszystkich interaktywnych elementach
- [ ] Portfolio z filtrowaniem (opcjonalnie)
- [ ] Loading states
- [ ] SEO meta tags
- [ ] Open Graph tags (social media)

🎨 Dodatkowe (Nice to have):
- [ ] Dark mode toggle
- [ ] Parallax effects
- [ ] Particle background (hero)
- [ ] Testimonial slider
- [ ] Blog dynamiczny
- [ ] Multi-language (PL/EN)

---

## 🎬 Priorytet Animacji

### Must Have (Konieczne):
1. Smooth scroll między sekcjami
2. Fade-in na sekcjach przy scrollu
3. Hover effect na przyciskach (gradient)
4. Menu animation (mobile)

### Nice to Have (Dodatkowe):
5. Gradient animation (hero background)
6. Slide-in dla kart usług
7. Counter animation (liczby w statystykach)
8. Typing effect (hero heading)
9. Parallax scroll

---

## 📏 Standardy Kodowania

### Tailwind CSS
- Używaj utility classes
- Custom components w `@layer components`
- Kolory gradientu jako custom colors w config

### JavaScript
- ES6+ syntax
- Moduły ES
- Event delegation
- Debounce dla scroll events

### Dostępność (A11y)
- Semantyczne HTML5 tagi
- Alt text dla obrazów
- ARIA labels gdzie potrzebne
- Kontrast kolorów WCAG AA
- Keyboard navigation

---

## 🚀 Roadmap Implementacji

### Faza 1: Setup (Dzień 1)
- Inicjalizacja projektu Node.js
- Instalacja Tailwind CSS
- Konfiguracja kolorów gradientu
- Struktura folderów

### Faza 2: Layout (Dzień 2-3)
- Navigation + responsywne menu
- Footer
- Layout podstawowy
- Typography

### Faza 3: Sekcje (Dzień 4-6)
- Hero z gradientem
- Sekcja usług
- Portfolio
- Formularz kontaktowy

### Faza 4: Animacje (Dzień 7)
- Scroll animations
- Hover effects
- Transitions

### Faza 5: Backend (Dzień 8)
- Express server
- Nodemailer setup
- Form handling

### Faza 6: Optymalizacja (Dzień 9-10)
- Performance
- SEO
- Testing
- Deploy

---

## 📞 Dane do Integracji

- Email: biuro@pixelmarketing.pl
- Telefon: +48 537 163 074
- Adres: Mickiewicza 1a/10, Środa Śląska
- Social media: Facebook, Instagram, TikTok, LinkedIn

---

## 💡 Następne Kroki

1. ✅ Przeczytaj tę instrukcję
2. ⏭️ Zobacz folder `funkcje/` - lista wszystkich funkcjonalności
3. ⏭️ Zobacz folder `animacje/` - dokumentacja animacji
4. ⏭️ Zobacz folder `nodejs/` - setup backendu
5. ⏭️ Zobacz folder `tailwind-css/` - konfiguracja stylów
6. ⏭️ Rozpocznij implementację według roadmapy
