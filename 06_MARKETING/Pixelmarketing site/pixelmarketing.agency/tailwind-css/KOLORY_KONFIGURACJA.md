# Tailwind CSS - Kolory Marki Pixel Marketing

## 🎨 Gradient Brandu

### Kolory Główne
```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: {
          cyan: '#1DD8FF',      // Lewy gradient
          purple: '#af81f3ff',    // Prawy gradient
        }
      }
    }
  }
}
```

---

## 🌈 Zastosowanie Gradientów

### 1. Background Gradient (Linear)
```html
<!-- Gradient poziomy (domyślny) -->
<div class="bg-gradient-to-r from-brand-cyan to-brand-purple">
  Gradient content
</div>

<!-- Gradient ukośny (45deg) -->
<div class="bg-gradient-to-br from-brand-cyan to-brand-purple">
  Diagonal gradient
</div>

<!-- Gradient pionowy -->
<div class="bg-gradient-to-b from-brand-cyan to-brand-purple">
  Vertical gradient
</div>
```

### 2. Text Gradient
```html
<h1 class="bg-gradient-to-r from-brand-cyan to-brand-purple bg-clip-text text-transparent">
  Gradient Text
</h1>
```

### 3. Button z Gradientem
```html
<button class="bg-gradient-to-r from-brand-cyan to-brand-purple text-white px-8 py-4 rounded-lg hover:shadow-lg transition-all">
  CTA Button
</button>
```

---

## 📋 Pełna Konfiguracja Tailwind

### tailwind.config.js
```javascript
module.exports = {
  content: [
    "./src/**/*.{html,js}",
    "./public/**/*.html",
  ],
  theme: {
    extend: {
      colors: {
        // Kolory marki - GRADIENT #1DD8FF -> #AF81F3
        brand: {
          cyan: '#1DD8FF',
          purple: '#AF81F3',
        },
        // Kolory dodatkowe
        dark: {
          900: '#1C1C1E',
          800: '#2C2C2E',
          700: '#3A3A3C',
        },
        light: {
          100: '#F5F5F7',
          200: '#E5E5EA',
          300: '#D1D1D6',
        }
      },
      // ⚠️ CZCIONKI - DO UZUPEŁNIENIA PO WYBRANIU
      fontFamily: {
        // 'body': ['NazwaCzcionki', 'sans-serif'],
        // 'heading': ['NazwaCzcionki', 'sans-serif'],
      },
      backgroundImage: {
        'gradient-brand': 'linear-gradient(to right, #1DD8FF, #AF81F3)',
        'gradient-brand-diagonal': 'linear-gradient(135deg, #1DD8FF, #AF81F3)',
        'gradient-brand-vertical': 'linear-gradient(to bottom, #1DD8FF, #AF81F3)',
      },
      boxShadow: {
        'brand': '0 10px 40px -10px rgba(29, 216, 255, 0.5)',
        'brand-purple': '0 10px 40px -10px rgba(175, 129, 243, 0.5)',
      },
      animation: {
        'gradient': 'gradient 8s linear infinite',
        'fade-in': 'fadeIn 0.6s ease-in-out',
        'slide-in': 'slideIn 0.6s ease-out',
      },
      keyframes: {
        gradient: {
          '0%, 100%': {
            'background-size': '200% 200%',
            'background-position': 'left center'
          },
          '50%': {
            'background-size': '200% 200%',
            'background-position': 'right center'
          },
        },
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideIn: {
          '0%': { transform: 'translateY(30px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
  plugins: [],
}
```

---

## 🎨 Przykłady Użycia Kolorów

### Hero Section z Gradientem
```html
<section class="bg-gradient-to-br from-brand-cyan to-brand-purple min-h-screen flex items-center">
  <div class="container mx-auto px-4">
    <h1 class="text-white text-6xl font-bold">
      Pixel Marketing
    </h1>
    <p class="text-white/90 text-xl mt-4">
      Strony, Sklepy, Szkolenia, Automatyzacje
    </p>
  </div>
</section>
```

### Przycisk z Hover Effect
```html
<button class="
  bg-gradient-to-r from-brand-cyan to-brand-purple
  text-white font-bold py-4 px-8 rounded-lg
  hover:shadow-brand hover:scale-105
  transition-all duration-300
  hover:from-brand-purple hover:to-brand-cyan
">
  Bezpłatna Wycena
</button>
```

### Karta Usługi z Gradient Border
```html
<div class="
  relative p-[2px] rounded-xl
  bg-gradient-to-r from-brand-cyan to-brand-purple
  hover:shadow-brand transition-all
">
  <div class="bg-white rounded-xl p-6 h-full">
    <h3 class="text-2xl font-bold text-dark-900">Usługa</h3>
    <p class="text-dark-700 mt-2">Opis usługi...</p>
  </div>
</div>
```

### Nagłówek z Gradient Text
```html
<h2 class="
  text-5xl font-bold
  bg-gradient-to-r from-brand-cyan to-brand-purple
  bg-clip-text text-transparent
">
  Nasze Usługi
</h2>
```

---

## 📦 Instalacja

### 1. Instalacja Tailwind CSS
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init
```

### 2. Konfiguracja PostCSS
```javascript
// postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  }
}
```

### 3. Dodaj do CSS
```css
/* src/styles/main.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn-brand {
    @apply bg-gradient-to-r from-brand-cyan to-brand-purple;
    @apply text-white font-bold py-4 px-8 rounded-lg;
    @apply hover:shadow-brand hover:scale-105;
    @apply transition-all duration-300;
  }
}
```

---

## 🎯 Kolory w Użyciu

| Element | Klasy Tailwind |
|---------|---------------|
| Przyciski CTA | `bg-gradient-to-r from-brand-cyan to-brand-purple` |
| Nagłówki | `bg-gradient-brand bg-clip-text text-transparent` |
| Hero Section | `bg-gradient-to-br from-brand-cyan to-brand-purple` |
| Border Cards | Gradient border trick |
| Shadows | `shadow-brand` lub `shadow-brand-purple` |
| Links Hover | `hover:text-brand-cyan` |
