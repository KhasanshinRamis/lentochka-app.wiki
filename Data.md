## Data folder

**Описание:** Папка data содержит модули для работы с данными, такими как пользователи, токены подтверждения, токены сброса пароля и другие.

### account.ts

**Основные функции:**
- `getAccountByUserId(userId: string)`: Получает информацию об учетной записи по идентификатору пользователя.

### line.ts

**Основные функции:**
- `getHashtag(id: string)`: Получает информацию о категории по идентификатору.

### passwordReset.ts

**Основные функции:**
- `getPasswordResetTokenByToken(token: string)`: Получает токен сброса пароля по его значению.
- `getPasswordResetTokenByEmail(email: string)`: Получает токен сброса пароля по адресу электронной почты.

### twoFactorConfirmation.ts

**Основные функции:**
- `getTwoFactorConfirmationByUserId(userId: string)`: Получает подтверждение двухфакторной аутентификации по идентификатору пользователя.

### twoFactorToken.ts

**Основные функции:**
- `getTwoFactorTokenByToken(token: string)`: Получает токен двухфакторной аутентификации по его значению.
- `getTwoFactorTokenByEmail(email: string)`: Получает токен двухфакторной аутентификации по адресу электронной почты.

### user.ts

**Основные функции:**
- `getUserByEmail(email: string)`: Получает информацию о пользователе по адресу электронной почты.
- `getUserById(id: string | undefined)`: Получает информацию о пользователе по идентификатору.

### verificationToken.ts

**Основные функции:**
- `getVerificationTokenByToken(token: string)`: Получает токен подтверждения по его значению.
- `getVerificationTokenByEmail(email: string)`: Получает токен подтверждения по адресу электронной почты.

