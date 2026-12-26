# Урок 4. Початок роботи з Node.js

## Мета
Навчитися запускати JavaScript поза браузером, створити npm-проєкт, використовувати модулі та змінні середовища.

## Теорія

Node.js - середовище виконання JavaScript на сервері та в інших позабраузерних застосунках. Воно надає API для роботи з файловою системою, мережею тощо. npm - менеджер пакетів.

```bash
node -v
npm -v
mkdir node-basics
cd node-basics
npm init -y
```

package.json містить інформацію про проєкт, scripts, dependencies, devDependencies; package-lock.json фіксує дерево встановлених залежностей для відтворюваного встановлення. node_modules не комітять у Git.

CommonJS: `require()` / `module.exports`. ES Modules: `import` / `export`. Для ESM у файлах .js вказуємо type: module у package.json або використовуємо .mjs.

```bash
npm pkg set type=module
npm pkg set scripts.start="node index.js"
npm install dotenv
```

## Приклад

config.js:

```js
import 'dotenv/config';

export const PORT = Number(process.env.PORT ?? 3000);
```

index.js:

```js
import { createServer } from 'node:http';
import { PORT } from './config.js';

const server = createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/health') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    return res.end(JSON.stringify({ status: 'ok' }));
  }

  res.writeHead(404, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ error: 'Not found' }));
});

server.listen(PORT, () => console.log(`Listening on ${PORT}`));
```

.env.example:

```dotenv
PORT=3000
```

.gitignore:

```gitignore
node_modules/
.env
.env.*
!.env.example
```

.env створюється локально з прикладу; секрети не комітяться. process.env містить рядкові значення або undefined, тому конфігурацію потрібно перетворювати і перевіряти. Production secret values задаються через конфігурацію середовища.

```bash
cp .env.example .env
npm start
# В іншому терміналі:
curl -i http://localhost:3000/health
```

## Практика

1. Створи npm-проєкт та налаштуй ESM.
2. Реалізуй показаний сервер.
3. Додай GET /hello, який повертає JSON з повідомленням.
4. Зміни PORT через .env, перезапусти сервер і перевір нову адресу.
5. Переконайся, що package-lock.json та .env.example доступні для Git, а .env і node_modules виключені.

## Контрольні питання

1. Що таке Node.js і npm?
2. Чим package.json відрізняється від package-lock.json?
3. Чим dependencies відрізняються від devDependencies?
4. Які відмінності між CommonJS і ES Modules?
5. Для чого process.env та .env?
6. Чому не можна публікувати .env?
7. Як запустити Node.js-сервер?
