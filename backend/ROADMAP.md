# Програма навчання Backend

## Мета

Strong Junior Full-Stack Developer, який самостійно створює REST API, моделює реляційну БД, працює з SQL, реалізує авторизацію, тести та deployment. Основний акцент на практиці, а внутрішня реалізація технологій пояснюється лише там, де допомагає писати надійний код.

## Формат

Уроки 1–4 збережено за попередньою програмою. Починаючи з уроку 5, кожен урок триває 30 хвилин:
- 3 хв - повторення;
- 10 хв - теорія та приклади;
- 15 хв - практичне завдання;
- 2 хв - контрольні питання.

Основна програма: 160 уроків. Уроки 5–160 займають 78 годин без урахування додаткової самостійної практики та доопрацювання фінального проєкту. NestJS (161–174) - додаткові 7 годин. За потреби складне практичне завдання розбивається на кілька 30-хвилинних сесій.

Позначка [x] означає, що матеріал уроку вже розглянуто, а не обов'язково що всі вправи виконано. Поточний урок - 6 (матеріал опубліковано, проходження ще не підтверджено).

## Основи Back-End

- [x] 1. Основи Back-End
- [x] 2. HTTP та HTTPS
- [x] 3. HTTP Status Codes, Cookies та CORS
- [x] 4. Початок роботи з Node.js

## Асинхронність та файли в Node.js

- [x] 5. Синхронні та асинхронні операції
- [ ] [6. Blocking, Non-blocking та основи Event Loop](lessons/006-blocking-event-loop.md)
- [ ] 7. Обробка помилок у Promise та async/await
- [ ] 8. Promise.all, Promise.allSettled та паралельні запити
- [ ] 9. fs: читання файлів
- [ ] 10. Створення, запис і видалення файлів
- [ ] 11. Модуль path
- [ ] 12. Читання та запис JSON
- [ ] 13. Repository і API GET з файловим сховищем
- [ ] 14. Створення через API та Race Condition

## TypeScript на Back-End

- [ ] 15. Налаштування Node.js + TypeScript
- [ ] 16. tsconfig.json
- [ ] 17. tsc та tsx
- [ ] 18. Типізація асинхронних функцій
- [ ] 19. Типи моделей
- [ ] 20. Generics та utility types
- [ ] 21. unknown, type guards та вхідні дані
- [ ] 22. Типізація HTTP request/response
- [ ] 23. Типізація конфігурації та env
- [ ] 24. Перенесення Task Manager на TypeScript

## Express та REST API

- [ ] 25. Налаштування Express
- [ ] 26. Request та Response
- [ ] 27. GET-запити
- [ ] 28. POST і JSON
- [ ] 29. Route params
- [ ] 30. Query params
- [ ] 31. PUT та PATCH
- [ ] 32. DELETE
- [ ] 33. Express Router
- [ ] 34. Middleware
- [ ] 35. Власні middleware
- [ ] 36. Controller та Service
- [ ] 37. Repository та структура застосунку
- [ ] 38. REST і проєктування маршрутів
- [ ] 39. DTO
- [ ] 40. Валідація з Zod
- [ ] 41. Централізована обробка помилок
- [ ] 42. CORS та підключення Front-End
- [ ] 43. Swagger / OpenAPI
- [ ] 44. Завершення REST API Task Manager

## PostgreSQL і SQL

- [ ] 45. Реляційні бази даних
- [ ] 46. PostgreSQL, psql та pgAdmin
- [ ] 47. Database, schema, table
- [ ] 48. Створення таблиць і типи даних
- [ ] 49. Primary Key та UUID
- [ ] 50. Constraints
- [ ] 51. INSERT
- [ ] 52. SELECT
- [ ] 53. WHERE
- [ ] 54. LIKE, IN, BETWEEN
- [ ] 55. NULL та COALESCE
- [ ] 56. ORDER BY, LIMIT, OFFSET
- [ ] 57. UPDATE
- [ ] 58. DELETE та TRUNCATE
- [ ] 59. ALTER TABLE та DROP
- [ ] 60. Foreign Key
- [ ] 61. Зв'язки 1:1 та 1:N
- [ ] 62. Зв'язки N:N
- [ ] 63. INNER JOIN
- [ ] 64. LEFT, RIGHT та FULL JOIN
- [ ] 65. Агрегатні функції
- [ ] 66. GROUP BY та HAVING
- [ ] 67. Підзапити
- [ ] 68. CTE та UNION
- [ ] 69. Window functions
- [ ] 70. Проєктування ER-діаграм
- [ ] 71. Нормальні форми
- [ ] 72. Практика проєктування БД
- [ ] 73. Індекси
- [ ] 74. EXPLAIN та оптимізація
- [ ] 75. Транзакції та ACID
- [ ] 76. Конкурентний доступ і блокування

## Робота з PostgreSQL у Node.js

- [ ] 77. Підключення через pg
- [ ] 78. Connection pool
- [ ] 79. SELECT та INSERT у Node.js
- [ ] 80. UPDATE та DELETE у Node.js
- [ ] 81. Параметризовані запити та SQL injection
- [ ] 82. Транзакції в Node.js
- [ ] 83. ORM та Query Builder
- [ ] 84. Налаштування Prisma
- [ ] 85. Prisma schema та models
- [ ] 86. Міграції
- [ ] 87. Seed даних
- [ ] 88. Створення записів
- [ ] 89. Читання та фільтрація
- [ ] 90. Оновлення і видалення
- [ ] 91. Relations
- [ ] 92. include, select та nested operations
- [ ] 93. Пагінація
- [ ] 94. Пошук і сортування
- [ ] 95. Проблема N+1
- [ ] 96. Task Manager API з PostgreSQL

## Authentication, Authorization та Security

- [ ] 97. Authentication vs Authorization
- [ ] 98. Модель користувача
- [ ] 99. Хешування паролів
- [ ] 100. Реєстрація
- [ ] 101. Вхід
- [ ] 102. JWT Access Token
- [ ] 103. Auth middleware
- [ ] 104. Refresh Token
- [ ] 105. Ротація refresh tokens
- [ ] 106. Вихід і відкликання токенів
- [ ] 107. Cookies для авторизації
- [ ] 108. Sessions
- [ ] 109. Ролі користувачів
- [ ] 110. Перевірка власника ресурсу
- [ ] 111. XSS та CSRF
- [ ] 112. SQL injection та SSRF
- [ ] 113. Rate limiting
- [ ] 114. Підтвердження email і скидання пароля
- [ ] 115. OAuth та OpenID Connect
- [ ] 116. Інтеграція авторизації з Front-End

## Production Back-End

- [ ] 117. Модульний моноліт
- [ ] 118. SOLID на практиці
- [ ] 119. Логування
- [ ] 120. Redis
- [ ] 121. Кешування
- [ ] 122. Cache invalidation
- [ ] 123. Черги задач з BullMQ
- [ ] 124. Завантаження файлів
- [ ] 125. Object storage
- [ ] 126. WebSocket
- [ ] 127. Socket.IO
- [ ] 128. Основи тестування
- [ ] 129. Unit tests
- [ ] 130. Mocks та spies
- [ ] 131. Integration tests
- [ ] 132. E2E tests і тестова БД
- [ ] 133. Docker
- [ ] 134. Dockerfile
- [ ] 135. Docker Compose
- [ ] 136. Контейнери Node.js та PostgreSQL
- [ ] 137. Nginx як reverse proxy
- [ ] 138. CI/CD з GitHub Actions
- [ ] 139. Deployment та HTTPS
- [ ] 140. Health checks і резервне копіювання

## Фінальний Full-Stack проєкт

- [ ] 141. Вимоги
- [ ] 142. Архітектура
- [ ] 143. Проєктування БД
- [ ] 144. Структура проєкту
- [ ] 145. Авторизація
- [ ] 146. Профілі
- [ ] 147. Workspaces
- [ ] 148. Команди і запрошення
- [ ] 149. Проєкти
- [ ] 150. Завдання та виконавці
- [ ] 151. Коментарі й вкладення
- [ ] 152. Контроль доступу
- [ ] 153. Пошук, фільтрація та пагінація
- [ ] 154. Real-time оновлення
- [ ] 155. Кешування й оптимізація
- [ ] 156. Інтеграція React або Vue
- [ ] 157. Тести
- [ ] 158. Перевірка безпеки
- [ ] 159. Docker, CI/CD та deployment
- [ ] 160. Документація, портфоліо та підготовка до співбесіди

## Додатково: NestJS

- [ ] 161. Знайомство з NestJS
- [ ] 162. Modules
- [ ] 163. Controllers
- [ ] 164. Providers та Services
- [ ] 165. Dependency Injection
- [ ] 166. DTO та Pipes
- [ ] 167. Prisma і PostgreSQL
- [ ] 168. Middleware
- [ ] 169. Guards
- [ ] 170. Interceptors
- [ ] 171. Exception Filters
- [ ] 172. Авторизація
- [ ] 173. Тестування
- [ ] 174. Перенесення Express-застосунку на NestJS

## Практичні результати

- Перший Node.js API із файловим сховищем.
- REST API Task Manager на Express та TypeScript.
- Реляційна БД PostgreSQL з міграціями, запитами і зв'язками.
- Авторизація, контроль доступу та валідація.
- Фінальний Full-Stack застосунок із командами, проєктами, завданнями, коментарями, тестами та deployment.

Для кожного уроку: конспект у `lessons/`, самостійні рішення у `practice/lesson-XXX/`. Не комітити паролі, токени, `.env`, персональні дані або `node_modules`.
