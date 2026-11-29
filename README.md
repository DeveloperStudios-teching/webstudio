# NightForge Studio

Статичен сайт за GitHub Pages с Firebase-базиран админ панел. Няма нужда от build стъпка.

## Пускане на GitHub Pages

1. Отвори **Settings → Pages** в GitHub репото.
2. Избери **Deploy from a branch**, клон `main`, папка `/ (root)`, и натисни **Save**.
3. Ако предпочиташ GitHub Actions, можеш да добавиш workflow за публикуване на статичните файлове.

## Firebase настройка на админ панела

1. Създай проект във [Firebase Console](https://console.firebase.google.com/) и добави **Web app**.
2. В **Authentication → Sign-in method** включи **Email/Password**; после в **Users** създай акаунт за администратора. Не добавяй публична регистрация към панела.
3. Създай **Cloud Firestore** database.
4. Копирай `apiKey`, `authDomain`, `projectId` и `appId` от **Project settings → Your apps** в `firebase-config.js`. Тези web-конфигурационни стойности са публични за браузъра; **никога не слагай service-account private key, парола или secret token в сайта**.
5. В **Authentication → Users** отвори администраторския акаунт, копирай неговия **UID**, замени `YOUR_ADMIN_UID` във `firestore.rules` и публикувай правилата от **Firestore Database → Rules**.
6. Отвори `/admin.html` на публикувания сайт и влез с Firebase потребителя. Панелът управлява заглавието, описанието, имейла и услугите. Запазените данни са в `siteContent/main`.

Правилата позволяват публично четене само на съдържанието на сайта, но запис — само на зададения администраторски UID. Не използвай отворени правила като `allow read, write: if true`. Ако промениш `firebase-config.js`, commit-ни файла в репото (там са само публични web app настройки) и публикувай сайта отново.

## Важно

Админ панелът не може да променя файловете на GitHub сайта директно; той записва съдържанието във Firestore. За да отразяват редакциите си заглавието, описание и услугите на публичния сайт, трябва да се добави и публично зареждане на Firestore съдържанието към `index.html` (текущата начална страница показва вградения примерен текст). Не въвеждай пароли или ключове в публични issue/чатове.
