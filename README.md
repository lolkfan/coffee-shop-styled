# Revo Coffee — Стилизованный сайт (Практика №3)

![Revo Coffee](assets/img/LOGO.png)

## 📋 Описание проекта

**Revo Coffee (Версия 3.0)** — полностью стилизованный интернет-магазин премиального кофе, созданный в рамках **Практической работы №3** по дисциплине "Основы фронтенд-разработки".

Проект расширяет семантическую HTML-разметку из практики №2, добавляя профессиональную CSS-стилизацию с использованием методологии **БЭМ** (Блок-Элемент-Модификатор).

## 🎯 Цели практической работы

- ✅ Освоение методологии организации CSS (БЭМ)
- ✅ Работа с типографикой и веб-шрифтами
- ✅ Создание интерактивных элементов
- ✅ Реализация навигации по якорным ссылкам
- ✅ Применение современных CSS-техник

## 🛠 Используемые технологии

- **HTML5** — семантическая разметка
- **CSS3** — стилизация и анимации
- **БЭМ** — методология организации кода
- **Google Fonts** — Montserrat (900), Nunito (400, 600, 700)
- **CSS Variables** — система дизайн-токенов
- **Git** — система контроля версий
- **GitHub Pages** — хостинг

## 📁 Структура проекта

```
coffee-shop/
├── index.html                # Главная страница с БЭМ-классами
├── css/
│   └── style.css            # Основной файл стилей
├── assets/
│   ├── img/                 # Изображения (10 файлов)
│   ├── icons/               # Иконки (7 файлов)
│   └── fonts/               # Шрифты (пусто, используем Google Fonts)
├── README.md                # Этот файл
└── .gitignore              # Игнорируемые файлы
```

## 🎨 Дизайн-система

### Цветовая палитра

```css
--color-primary: #415167;      /* Темно-синий (основной) */
--color-accent: #C7A17A;       /* Кофейный (акцент) */
--color-accent-light: #F9F5E8; /* Светло-бежевый */
--color-dark: #151D28;         /* Почти черный (текст) */
--color-light: #EDF0F5;        /* Светло-серый (фон) */
```

### Типографика

**Шрифты:**
- **Montserrat Black (900)** — для крупных заголовков
- **Nunito Regular (400)** — для основного текста
- **Nunito SemiBold (600)** — для подзаголовков
- **Nunito Bold (700)** — для акцентов

**Размеры:**
- Display Large: 54px (3.375rem)
- Display Medium: 30px (1.875rem)
- Title: 24px (1.5rem)
- Subtitle: 20px (1.25rem)
- Body: 16px (1rem)
- Small: 14px (0.875rem)

### Отступы (Spacing Scale)

```css
--spacing-xs: 8px    (0.5rem)
--spacing-sm: 16px   (1rem)
--spacing-md: 24px   (1.5rem)
--spacing-lg: 32px   (2rem)
--spacing-xl: 48px   (3rem)
--spacing-2xl: 64px  (4rem)
```

## 🧩 БЭМ Методология

### Примеры использования

#### Блоки (независимые компоненты)
```css
.header { }
.hero { }
.product { }
.footer { }
```

#### Элементы (части блока)
```css
.header__logo { }
.hero__title { }
.product__image { }
.footer__link { }
```

#### Модификаторы (варианты состояний)
```css
.button--primary { }
.card--featured { }
.nav__link--active { }
```

### Структура классов

```html
<!-- Блок -->
<article class="product">
    <!-- Элементы блока -->
    <img class="product__image" src="...">
    <h3 class="product__title">...</h3>
    <p class="product__description">...</p>
    
    <!-- Элемент с вложенным элементом -->
    <div class="product__footer">
        <p class="product__price">...</p>
        <button class="product__button button">...</button>
    </div>
</article>
```

## ✨ Ключевые особенности

### 1. CSS Reset
Полный сброс стилей браузера для кросс-браузерной совместимости.

### 2. CSS Variables
Централизованная система дизайн-токенов для цветов, типографики и отступов.

### 3. Интерактивность

**Состояния элементов:**
- `:hover` — изменение при наведении
- `:focus` — выделение при фокусе (клавиатура)
- `:active` — отклик на клик
- `:disabled` — неактивное состояние

**Примеры:**
```css
/* Плавное всплытие карточек */
.product:hover {
    transform: translateY(-8px);
    box-shadow: var(--shadow-lg);
}

/* Увеличение кнопок */
.button:hover {
    transform: translateY(-2px);
    box-shadow: var(--shadow-md);
}

/* Подчеркивание ссылок */
.nav__link:hover::after {
    width: 100%;
}
```

### 4. Плавная прокрутка

```css
html {
    scroll-behavior: smooth;
    scroll-padding-top: 80px; /* Учет sticky header */
}
```

### 5. Анимации

```css
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}
```

### 6. Accessibility (Доступность)

- Четкие фокусные состояния
- Поддержка `prefers-reduced-motion`
- Семантические теги
- ARIA-атрибуты готовы к добавлению

## 📄 Секции сайта

### 1. Header (Шапка)
- Sticky позиционирование
- Логотип Revo
- Навигация (5 пунктов)
- Иконка корзины
- Анимация тени при прокрутке

### 2. Hero (Главный баннер)
- Крупный заголовок (54px)
- Описание бренда
- CTA-кнопка
- Изображение-баннер
- Градиентный фон

### 3. About (О компании)
- 3 карточки преимуществ
- Иконки с анимацией
- Hover-эффекты всплытия

### 4. Products (Каталог)
- 8 карточек товаров
- Grid Layout (адаптивная сетка)
- Hover-эффекты (увеличение изображения)
- Кнопки "В корзину"

### 5. Advantages (Преимущества)
- 3 причины выбрать Revo
- Интерактивные карточки с border
- Hover-масштабирование

### 6. Contacts (Контакты)
- Контактная информация
- Форма обратной связи
- Стилизованные input/textarea
- Focus-состояния

### 7. Footer (Подвал)
- 4 колонки информации
- Навигация
- Социальные сети
- Юридическая информация
- Темный фон (#151D28)

## 🎭 Интерактивные элементы

### Кнопки
```css
.button {
    background: var(--color-accent);
    transition: all 0.3s ease;
}

.button:hover {
    background: var(--color-primary);
    transform: translateY(-2px);
}
```

### Карточки товаров
```css
.product:hover {
    transform: translateY(-8px);
    box-shadow: 0 8px 24px rgba(0,0,0,0.12);
}

.product:hover .product__image {
    transform: scale(1.05);
}
```

### Навигация
```css
.nav__link::after {
    /* Подчеркивание появляется при hover */
    width: 0;
    transition: width 0.3s ease;
}

.nav__link:hover::after {
    width: 100%;
}
```

## 📱 Адаптивность (базовая)

```css
@media (max-width: 768px) {
    /* Уменьшение размеров шрифтов */
    --fs-display-large: 2rem;
    
    /* Вертикальная раскладка header */
    .header__container {
        flex-direction: column;
    }
    
    /* Одноколоночная сетка товаров */
    .products__grid {
        grid-template-columns: 1fr;
    }
}
```

**Примечание:** Полная адаптивная верстка будет реализована в Практике №4.

## 🚀 Публикация на GitHub Pages

### Шаг 1: Копирование файлов из практики №2

```bash
# Скопируй assets из практики 2
cp -r ~/coffee-shop/assets/* ~/coffee-shop-styled/assets/
```

### Шаг 2: Git команды

```bash
cd ~/coffee-shop-styled

git init
git add .
git commit -m "feat: add CSS styling with BEM methodology"

git remote add origin https://github.com/ТВОЙ_ЛОГИН/coffee-shop.git
git branch -M main
git push -u origin main
```

### Шаг 3: Настройка Pages

1. Settings → Pages
2. Source: main, / (root)
3. Save

## ✅ Критерии оценивания

| Критерий | Статус |
|----------|--------|
| Выбор и применение методологии | ✅ БЭМ последовательно |
| Качество именования классов | ✅ Понятные и логичные |
| Работа с типографикой | ✅ Google Fonts подключены |
| Интерактивность элементов | ✅ :hover, :focus, :active |
| Навигация по якорям | ✅ Плавная прокрутка |
| Работоспособность | ✅ GitHub Pages |

## 📚 Дополнительные задания (выполнено)

- ✅ **CSS-переменные** — полная система дизайн-токенов
- ✅ **Микро-анимации** — hover-эффекты на всех элементах
- ✅ **Плавная прокрутка** — `scroll-behavior: smooth`
- ✅ **Контрастность цветов** — соблюдена (WCAG AA)

## 🎓 Обоснование выбора методологии

### Почему БЭМ?

1. **Читаемость** — по имени класса понятна структура
   ```css
   .product__button  /* Кнопка внутри карточки товара */
   ```

2. **Модульность** — блоки независимы друг от друга
   ```css
   .product { }      /* Можно переиспользовать */
   .feature { }      /* Не конфликтует с product */
   ```

3. **Специфичность** — низкая специфичность селекторов
   ```css
   .nav__link { }    /* Специфичность: 0,0,1,0 */
   ```

4. **Масштабируемость** — легко добавлять новые блоки
   ```css
   .reviews { }      /* Новая секция отзывов */
   .reviews__item { }
   ```

5. **Командная работа** — единый стандарт именования

### Альтернативы

- **OOCSS** — больше утилитарных классов, меньше читаемости
- **ACSS** — слишком атомарно для проекта такого масштаба

## 📖 Полезные ссылки

- [БЭМ Методология](https://ru.bem.info/methodology/)
- [Google Fonts](https://fonts.google.com/)
- [CSS Variables (MDN)](https://developer.mozilla.org/ru/docs/Web/CSS/Using_CSS_custom_properties)
- [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)

## 👨‍💻 Автор

**Алексей**  
Практическая работа №3  
Февраль 2026

## 📄 Лицензия

© 2026 Revo Coffee. Учебный проект.

---