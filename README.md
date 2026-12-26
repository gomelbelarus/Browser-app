# A-Browser

Лёгкий браузер для Android 12+ (API 31+) на движке WebView. Интерфейс построен на актуальной дизайн-системе Google — Material Design 3 (M3, также известной как Material You): динамические цвета Material You, тёмная тема и привычная по Via логика вкладок, загрузок и меню.

<a href="https://github.com/gomelbelarus/Browser-app/releases/latest">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/download-button-dark.svg">
    <img src="media/download-button-light.svg" alt="СКАЧАТЬ ПРИЛОЖЕНИЕ" width="700">
  </picture>
</a>

## Внешний вид

Демонстрационные макеты интерфейса приложения на Google Pixel 11 Pro.

### Google Pixel 11 Pro — светлая тема

![Демонстрационный макет «A-Browser» на Google Pixel 11 Pro в светлой теме](media/google-pixel-11-pro-light.png)

### Google Pixel 11 Pro — тёмная тема

![Демонстрационный макет «A-Browser» на Google Pixel 11 Pro в тёмной теме](media/google-pixel-11-pro-dark.png)

## Возможности

- вкладки, закладки, история и загрузки: файлы по сессионным ссылкам качаются с cookies сайта, как в обычной загрузке браузера
- перевод страниц на месте, блокировка рекламы (встроенная база и собственные правила), поиск по картинке и сканирование QR-кодов
- синхронизация настроек, закладок, истории и паролей через WebDAV — подойдёт роутер Netcraze, Nextcloud или Яндекс.Диск
- прокси HTTP и SOCKS с авторизацией, версия сайта для ПК, ночная тема и полноэкранный режим
- самообновление из релизов этого репозитория с проверкой SHA-256; адаптивная иконка и монохромный глиф для Material You

## Обновления

Новые версии публикуются в [Releases](https://github.com/gomelbelarus/Browser-app/releases) этого репозитория. Приложение само предложит обновление не чаще раза в час.
