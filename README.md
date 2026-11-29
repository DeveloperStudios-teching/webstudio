# NightForge Studio

Модерна статична версия за GitHub Pages с премиум public interface и dashboard-style Firebase админ панел.

## Страници

- `/` — модерният публичен уебсайт
- `/admin/` — админ панелът с чист URL без `.html`
- `/admin.html` остава само като redirect към `/admin/`

## Firebase setup

1. Създай Firebase Web app.
2. Включи Authentication → Email/Password.
3. Създай администраторски потребител.
4. Създай Cloud Firestore database.
5. Попълни public web стойностите в `firebase-config.js`.
6. В Firestore Rules постави само правилата по-долу, заменяйки UID-то.

```rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /siteContent/{document=**} {
      allow read: if true;
      allow write: if request.auth != null
                   && request.auth.uid == 'YOUR_ADMIN_UID';
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

## Публикуване в GitHub Pages

Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

Чистият URL `/admin/` работи, защото GitHub Pages обслужва `admin/index.html` автоматично. Firebase конфигурацията е public web configuration и не може да съдържа service-account private keys.
