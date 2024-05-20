# Prisma folder

Папка `prisma` содержит файлы конфигурации и схемы для работы с Prisma, ORM инструментом для взаимодействия с базой данных. В этой папке находится файл `schema.prisma`.

## Файл schema.prisma

Файл `schema.prisma` определяет структуру базы данных и настройки для подключения к ней. Он включает в себя:

- **Datasource**: Конфигурация источника данных, указывающая на использование PostgreSQL и URL подключения к базе данных.
- **Generator**: Настройка генератора клиента Prisma.
- **Enum UserRole**: Перечисление ролей пользователей (ADMIN, USER).
- **Models**: Определение моделей базы данных: `Account`, `User`, `Friends`, `PotentialFriends`, `VerificationToken`, `PasswordResetToken`, `TwoFactorToken`, `Product`, `Basket`, `Order`, `TwoFactorConfirmation`, `Wishlist` и `Category`. 
