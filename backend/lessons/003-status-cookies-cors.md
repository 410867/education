# Урок 3. HTTP Status Codes, Cookies та CORS

## Мета
Вибирати HTTP-статуси, розуміти cookies, сесії та типові CORS-помилки з Front-End.

## Статуси HTTP

- 1xx - інформаційні.
- 2xx - успішна відповідь: 200 OK, 201 Created, 204 No Content.
- 3xx - перенаправлення та інші подібні відповіді: 301, 302, 304.
- 4xx - проблема з боку запиту: 400 Bad Request, 401 Unauthorized (немає дійсної автентифікації), 403 Forbidden (доступ заборонено), 404 Not Found, 409 Conflict, 422 Unprocessable Content, 429 Too Many Requests.
- 5xx - помилки сервера: 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable.

Відповідь 204 не містить тіла. fetch зазвичай не відхиляє Promise лише через статус 4xx/5xx; перевіряй response.ok.

## Cookies

Cookie - невелика порція даних, яку браузер зберігає для відповідної області та надсилає у наступних застосовних запитах. Сервер може повернути заголовок Set-Cookie.

```http
Set-Cookie: sessionId=example; HttpOnly; Secure; SameSite=Lax; Path=/
```

- HttpOnly - JavaScript не може прочитати cookie через document.cookie.
- Secure - надсилання через захищене з'єднання (з урахуванням поведінки localhost).
- SameSite - обмеження надсилання cookie в cross-site контексті, допомагає знизити ризик CSRF.
- Path, Domain, Max-Age - область і час життя cookie.

Сесія - стан автентифікації, який може зберігатися на сервері; cookie містить ідентифікатор сесії. Не зберігай відкриті паролі у cookies.

## CORS

Origin - комбінація схеми, хоста та порту. Наприклад, http://localhost:5173 та http://localhost:3000 - різні origins.

CORS визначає, чи браузер дозволяє JavaScript одного origin читати відповідь іншого origin. Для деяких запитів він спочатку виконує OPTIONS preflight. CORS не замінює authentication або authorization і не є загальною забороною звертатися до API через curl чи сервер.

Для дозволеного клієнта сервер може повертати:

```http
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Credentials: true
```

Для credentialed cross-origin fetch використовується `credentials: 'include'`; сервер має дозволити credentials і вказати конкретний дозволений origin, а не *. Також діють обмеження cookies.

## Практика

1. У DevTools → Network знайди HTTP-статус і заголовки відповіді.
2. У DevTools → Application знайди cookies знайомого сайту, їх атрибути (не публікуй значення).
3. Визнач статус відповіді для успішної реєстрації, невірних даних, відсутнього ресурсу, заборони доступу та помилки БД.
4. Поясни, чому API може працювати через curl, але браузер не дає Front-End прочитати відповідь.

## Контрольні питання

1. Чим 401 відрізняється від 403?
2. Коли повертати 201 та 204?
3. Що таке cookie і session?
4. Для чого HttpOnly, Secure та SameSite?
5. Що таке origin і CORS?
6. Що таке preflight?
7. Чи захищає CORS від усіх неавторизованих запитів?
