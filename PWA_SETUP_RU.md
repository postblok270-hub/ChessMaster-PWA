# Chess Master — установка как приложение (PWA)

Эти файлы добавляют возможность установить сайт на главный экран Android.
Это **не APK**. Приложение открывается отдельно, без обычной панели браузера,
а оболочка и файлы приложения кэшируются для повторного открытия.

## 1. Добавь файлы в корень GitHub-репозитория

Загрузи:
- `manifest.webmanifest`
- `sw.js`
- папку `icons` с `chess-icon.svg`

Не удаляй существующие `index.html`, `src` и другие файлы проекта.

## 2. Подключи manifest и регистрацию Service Worker в index.html

Внутри секции `<head>` добавь:

```html
<link rel="manifest" href="./manifest.webmanifest">
<meta name="theme-color" content="#10131b">
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Перед закрывающим `</body>` добавь:

```html
<script>
  if ("serviceWorker" in navigator) {
    window.addEventListener("load", () => {
      navigator.serviceWorker.register("./sw.js").catch(console.error);
    });
  }
</script>
```

Сохрани файл через Commit changes.

## 3. Опубликуй сайт через GitHub Pages

1. В репозитории открой **Settings**.
2. Найди **Pages**.
3. В разделе **Build and deployment** выбери **Deploy from a branch**.
4. В Branch выбери `main`, папку `/ (root)`, нажми **Save**.
5. Подожди публикации. Адрес будет вида `https://ИМЯ-ПОЛЬЗОВАТЕЛЯ.github.io/ИМЯ-РЕПОЗИТОРИЯ/`.

## 4. Установи на Android

1. Открой опубликованный HTTPS-адрес в Chrome.
2. Нажми меню ⋮.
3. Выбери **Установить приложение** или **Добавить на главный экран**.

## Важно

- PWA не является APK и не устанавливается через APK-файл.
- Если в корне репозитория нет `index.html` или в нём не подключены файлы `src`, сайт не запустится.
- Service Worker кэширует оболочку и ресурсы того же сайта; внешние библиотеки из CDN могут требовать интернет.
