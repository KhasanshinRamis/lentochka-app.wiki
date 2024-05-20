## Config folder

Папка config содержит файл конфигурации firebase

### firebase.ts

**Описание:** Файл firebase.ts содержит конфигурацию Firebase для веб-приложения. Включает в себя параметры авторизации, проекта и хранилища Firebase.

**Основные функции:**
- `initializeApp`: Используется для инициализации приложения Firebase с переданными конфигурационными данными.

**Параметры:**
- `apiKey`: Ключ API Firebase, используемый для аутентификации при доступе к Firebase API.
- `authDomain`: Домен Firebase, используемый для аутентификации пользователей при использовании Firebase Authentication.
- `projectId`: Идентификатор проекта Firebase, используемый для уникальной идентификации проекта в Firebase.
- `storageBucket`: Bucket (хранилище) Firebase, используемое для хранения файлов и других данных в Firebase Storage.
- `messagingSenderId`: Идентификатор отправителя сообщений Firebase, используемый для настройки Firebase Cloud Messaging.
- `appId`: Идентификатор приложения Firebase, используемый для идентификации приложения Firebase в Firebase Console.

**Возвращаемое значение:** Экземпляр инициализированного приложения Firebase.

