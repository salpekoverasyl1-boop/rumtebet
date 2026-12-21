# РумТибет — вёрстка лендинга

Итоговый экзамен по HTML и CSS: главная страница туристического сайта «РумТибет» по макету из Figma (десктопная версия).

## Структура

- `index.html` — разметка страницы
- `css/style.css` — стили
- `images/` — фотографии
- `icons/` — логотип и иконки (SVG)
- `fonts/` — локальный шрифт Nunito (woff2)

## Что использовано

- Семантика: `header`, `nav`, `main`, `section`, `article`, `footer`, один `h1`
- Контейнер с `max-width` по центру, Flexbox в шапке, CSS Grid в карточках и галерее
- Фиксированная шапка (`position: fixed`, `z-index`, полупрозрачный фон)
- Рейтинг карточки: `position: absolute` внутри карточки с `position: relative`
- `:hover` и `transition` для ссылок, кнопок и карточек
- Формы поиска тура (`select`, `input type="date"`, `label`) и подписки (`input type="email"`)

Откройте `index.html` в браузере — JavaScript не нужен.
