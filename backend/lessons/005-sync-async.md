# Урок 5. Синхронні та асинхронні операції

Тривалість: 30 хвилин.

## Повторення (3 хв)

Що таке Node.js, як запускається JavaScript через node, для чого npm і package.json?

## Теорія та приклади (10 хв)

Синхронні операції виконуються послідовно: наступна інструкція очікує завершення поточної.

```js
console.log('Start');
console.log('Processing');
console.log('End');
```

Асинхронна операція дозволяє не блокувати подальше виконання коду під час очікування. Типові приклади: читання файлу, запити до БД, HTTP-запити.

```js
console.log('Start');

setTimeout(() => {
  console.log('Timer finished');
}, 2000);

console.log('End');
```

Порядок: Start, End, Timer finished (після затримки). setTimeout ставить callback у чергу після спливу щонайменше вказаного часу; точний момент виконання не гарантований.

Promise представляє майбутній результат. Стани: pending, fulfilled, rejected.

```js
function getUsers() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve([{ id: 1, name: 'Max' }]);
    }, 2000);
  });
}

async function main() {
  console.log('Loading users...');
  const users = await getUsers();
  console.log(users);
}

main();
console.log('Application is running');
```

await призупиняє продовження поточної async-функції до завершення Promise, а не зупиняє весь сервер. async-функція завжди повертає Promise. Асинхронність не означає автоматичне виконання CPU-важкого JavaScript у паралель.

Для Back-End важливо не блокувати обслуговування інших запитів, поки один із них очікує даних від БД чи стороннього API.

## Практика (15 хв)

Створи файл index.js:

1. Напиши функцію getProducts(), яка повертає Promise.
2. Через setTimeout після 3 секунд поверни масив продуктів (наприклад, name, price, id).
3. Створи async-функцію main().
4. Усередині main() виведи Loading products..., дочекайся getProducts() через await, виведи продукти.
5. Виклич main() та після цього, поза функцією, виведи Application is running.
6. Запусти `node index.js` та поясни порядок повідомлень.

Очікуваний порядок:

```text
Loading products...
Application is running
[ ...products ]
```

Не підглядай готове рішення до самостійного виконання. Тут затримка імітує зовнішній запит, а не роботу справжньої БД.

## Контрольні питання (2 хв)

1. Чим відрізняються синхронні та асинхронні операції?
2. Чому асинхронність важлива для Back-End?
3. Що саме призупиняє await?

Наступний урок: **6. Blocking, Non-blocking та основи Event Loop.**
