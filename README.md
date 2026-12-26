# Розробка блокчейну та криптовалюти на Node.js

## Опис проєкту

У межах університетської практичної роботи за матеріалами курсу Udemy досліджено роботу мережі блокчейну на прикладі переказу навчальних монет. Кожен вузол має власний гаманець і копію блокчейну. Підписані транзакції потрапляють до пулу, а під час майнінгу вузол перевіряє їх, формує новий блок і синхронізує ланцюг з іншими вузлами.

## Реалізований функціонал

- Створення та перевірка блоків.
- Формування та перевірка цілісності блокчейну.
- Реалізація механізму Proof of Work.
- Динамічне регулювання складності майнінгу.
- Синхронізація вузлів через WebSocket.
- Створення криптовалютних гаманців.
- Формування та підписання транзакцій.
- Обробка пулу транзакцій.
- Майнінг та нарахування винагороди.
- Розрахунок балансу гаманця.

## Використані технології

| Технологія | Призначення |
|---|---|
| JavaScript, Node.js | Реалізація та виконання серверного коду |
| npm | Керування залежностями |
| Express, body-parser | Обробка HTTP-запитів і зчитування даних у форматі JSON |
| ws | Обмін даними між вузлами через WebSocket |
| crypto-js | Обчислення хешів SHA-256 |
| elliptic | Генерація пар ключів, створення та перевірка цифрових підписів |
| uuid | Генерація ідентифікаторів транзакцій |
| Jest | Автоматизоване тестування |
| nodemon | Перезапуск застосунку після змін у коді під час розробки |

## Встановлення та запуск

Для роботи потрібні Node.js і npm. Проєкт перевірено з Node.js 24.18.0 та npm 11.16.0. Усі команди виконуйте в Windows PowerShell із кореневої папки проєкту.

Встановіть залежності за файлом `package-lock.json`.

```powershell
npm.cmd ci --ignore-scripts --no-audit --no-fund
```

Запустіть перший сервер. За замовчуванням він використовує порт `3001` для HTTP і `5001` для WebSocket.

```powershell
node ./app
```

Залиште перший сервер запущеним. В окремому вікні PowerShell запустіть другий сервер і підключіть його до першого.

```powershell
$env:HTTP_PORT="3002"
$env:P2P_PORT="5002"
$env:PEERS="ws://127.0.0.1:5001"
node ./app
```

## API

| Метод | Маршрут | Призначення |
|---|---|---|
| GET | `/blocks` | Отримати всі блоки ланцюга |
| POST | `/mine` | Створити блок із даними поля `data` |
| GET | `/transactions` | Переглянути пул непідтверджених транзакцій |
| POST | `/transact` | Створити або оновити транзакцію в пулі |
| GET | `/mine-transactions` | Додати до блокчейну блок із перевіреними транзакціями та винагородою майнеру |
| GET | `/public-key` | Отримати публічний ключ гаманця вузла |
| GET | `/balance` | Отримати баланс гаманця за даними блокчейну |

## Приклад роботи

1. Виконайте `GET /balance` на обох серверах. Початковий баланс кожного гаманця становить 500 монет.
2. Виконайте `GET http://127.0.0.1:3002/public-key` на другому сервері. Скопіюйте значення поля `publicKey`.
3. Надішліть запит `POST http://127.0.0.1:3001/transact` із заголовком `Content-Type: application/json`. У тілі запиту замініть значення `recipient` на скопійований ключ.

   ```json
   {
     "recipient": "ПУБЛІЧНИЙ_КЛЮЧ_ДРУГОГО_ГАМАНЦЯ",
     "amount": 100
   }
   ```

4. До підтвердження переказу `GET /balance` на обох серверах повертає 500 монет.
5. Виконайте `GET http://127.0.0.1:3001/mine-transactions`. Після синхронізації вузлів повторно перевірте баланс кожного гаманця через `GET /balance`.

| Гаманець | Початковий баланс | Переказ | Винагорода | Кінцевий баланс |
|---|---:|---:|---:|---:|
| Перший | 500 | −100 | 50 | 450 |
| Другий | 500 | +100 | 0 | 600 |

У цій навчальній системі дані зберігаються в оперативній пам’яті. Після зупинки всіх вузлів історія транзакцій втрачається.

## Тестування

Для одноразового запуску всіх тестів виконайте команду в кореневій папці проєкту.

```powershell
node ./node_modules/jest/bin/jest.js --runInBand
```

Усі 5 наборів тестів пройшли перевірку. Успішно виконано 31 тест із 31.

## Виконані доопрацювання

- Реалізовано обробку помилок WebSocket-з’єднань.
- Виправлено повторне зарахування коштів під час розрахунку балансу.
- Виправлено обробку блоків із текстовими даними.
- Додано маршрут `GET /balance` відповідно до додаткового завдання курсу.

## Джерела

Проєкт є адаптацією оригінального навчального проєкту курсу [Build a Blockchain and a Cryptocurrency from Scratch](https://www.udemy.com/course/build-blockchain/) на Udemy. Автор курсу — David Joseph Katz.

[Оригінальний репозиторій на GitHub](https://github.com/15Dkatz/sf-chain-guides). В оригінальному файлі `package.json` зазначено ліцензію ISC.

<details>
<summary>Текст ліцензії ISC</summary>

В оригінальному проєкті не вказано рік і правовласника для повідомлення про авторські права. У [тексті ліцензії ISC](https://spdx.org/licenses/ISC.html) нижче збережено шаблонні позначення цих полів.

```text
ISC License

Copyright <YEAR> <OWNER>

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR
IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

</details>
