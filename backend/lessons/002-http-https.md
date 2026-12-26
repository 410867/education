# Урок 2. HTTP та HTTPS

## Мета
Розуміти структуру HTTP-запиту та відповіді, методи, URL, заголовки і відмінність HTTPS.

## Теорія

HTTP - протокол обміну запитами та відповідями. HTTPS - HTTP через захищене TLS-з'єднання, що забезпечує шифрування, цілісність даних і перевірку ідентичності сервера за коректної валідації сертифіката.

Приклад URL: `https://api.example.com:443/products/42?currency=UAH`.
- https - схема;
- api.example.com - домен;
- 443 - порт (стандартний для HTTPS, тому часто пропускається);
- /products/42 - шлях;
- currency=UAH - параметр запиту.

Основні методи:
- GET - отримання ресурсу;
- POST - надсилання даних на обробку, часто створення;
- PUT - повна заміна представлення ресурсу;
- PATCH - часткова зміна;
- DELETE - видалення.

Запит містить метод, ціль, заголовки й іноді тіло. Відповідь містить статус, заголовки й за потреби тіло. JSON - поширений формат даних API.

## Приклад HTTP request

```http
POST /products HTTP/1.1
Host: api.example.com
Content-Type: application/json

{"name":"Keyboard","price":1200}
```

## Приклад HTTP response

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":42,"name":"Keyboard","price":1200}
```

## Приклад Front-End

```js
async function getProducts() {
  const response = await fetch('/api/products');
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
```

HTTP є stateless: кожен запит має містити достатній контекст; сервер може зберігати стан сесії, але протокол сам його не підтримує.

## Практика

1. Відкрий DevTools → Network на знайомому вебсайті, перезавантаж його, вибери запит і знайди метод, статус, URL, request/response headers.
2. Виконай:

```bash
curl -i https://example.com
curl -I https://example.com
```

3. Опиши методи для отримання, створення, зміни й видалення завдання в Task Manager.

## Контрольні питання

1. Чим HTTP відрізняється від HTTPS?
2. Що входить до запиту та відповіді?
3. Чим POST відрізняється від GET?
4. Чим PUT відрізняється від PATCH?
5. Для чого Content-Type?
6. Що означає stateless?
7. Чи замінює HTTPS перевірку прав доступу на сервері?
