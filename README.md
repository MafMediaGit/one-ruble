# 1 рубль

- Главная страница «Перевести 1 ₽ по СБП»: https://mafmediagit.github.io/one-ruble/
- История эксперимента: https://mafmediagit.github.io/one-ruble/story.html
- Цифровой продукт — гайд «Как заработать 1 ₽»: https://mafmediagit.github.io/one-ruble/product.html
- Гайд в HTML: `guide.html`, PDF: `guide.pdf` (сгенерирован из `guide.html` через Chrome headless).

## Как это работает

- Если в `index.html` задан `PAYMENT_LINK` (ссылка на перевод из приложения банка) — показываются кнопка и QR-код.
- Если ссылки нет, но задан `PHONE` — показывается номер для перевода по СБП и кнопка «Скопировать номер».
- Сейчас используется второй вариант: `+7 993 077-46-61`, Ozon Банк.
- На главной есть кнопки «поделиться» (Telegram, WhatsApp, ВКонтакте, копирование ссылки), превью `og.png` и ссылка на гайд.

## Продукт

- `product.html` — страница продажи гайда за 1 ₽ (оплата на доверии: перевёл — открываешь `guide.html` или скачиваешь `guide.pdf`).
- Чтобы обновить PDF после правок гайда: `chrome --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf=guide.pdf file:///.../guide.html`.

## Как обновить сайт

1. Измени файлы в этой папке.
2. Закоммить и запушь в `main` — GitHub Pages обновится автоматически через 1–2 минуты.
