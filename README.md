# Криптографічні функції для роботи з паролями

Проект містить реалізацію трьох функцій для безпечної роботи з хешуванням даних та паролів з використанням криптографічних алгоритмів SHA-256 та PBKDF2.

## 📋 Зміст

- [Функції](#функції)
  - [generateHash](#generatehash)
  - [generatePasswordHash](#generatepasswordhash)
  - [verifyPassword](#verifypassword)
- [Встановлення](#встановлення)
- [Використання](#використання)
- [Приклади](#приклади)
- [Безпека](#безпека)

## 🔧 Функції

### generateHash

Генерує SHA-256 хеш з заданого рядка.

**Параметри:**
- `input` (string) - Рядок, який потрібно захешувати

**Повертає:**
- (string) - Хеш у шістнадцятковому форматі

**Приклад:**
```javascript
import { generateHash } from './main.js';

const hash = generateHash('Hello, World!');
console.log(hash);
// Виведе: dffd6021bb2bd5b0af676290809ec3a53191dd81c7f70a4b28688a362182986f
```

### generatePasswordHash

Генерує хеш пароля за допомогою PBKDF2 алгоритму з використанням солі. Забезпечує захист від атак brute-force та rainbow tables.

**Параметри:**
- `password` (string) - Пароль, який потрібно захешувати
- `salt` (string) - Сіль у форматі шістнадцяткового рядка
- `iterations` (number, optional) - Кількість ітерацій хешування (за замовчуванням: 10000)
- `keylen` (number, optional) - Довжина ключа у байтах (за замовчуванням: 64)
- `digest` (string, optional) - Алгоритм хешування (за замовчуванням: 'sha512')

**Повертає:**
- (string) - Хеш пароля у шістнадцятковому форматі

**Приклад:**
```javascript
import { generatePasswordHash } from './main.js';
import { randomBytes } from 'crypto';

const password = 'superSecret123';
const salt = randomBytes(16).toString('hex');
const hash = generatePasswordHash(password, salt);

// Зберігаємо salt і hash у базі даних
console.log('Salt:', salt);
console.log('Hash:', hash);
```

### verifyPassword

Перевіряє відповідність введеного пароля збереженому хешу. Використовує PBKDF2 алгоритм для безпечної перевірки.

**Параметри:**
- `inputPassword` (string) - Пароль, введений користувачем
- `storedHash` (string) - Збережений хеш пароля з бази даних
- `salt` (string) - Сіль, використана при генерації хешу
- `iterations` (number, optional) - Кількість ітерацій (має відповідати значенню при генерації, за замовчуванням: 10000)
- `keylen` (number, optional) - Довжина ключа (має відповідати значенню при генерації, за замовчуванням: 64)
- `digest` (string, optional) - Алгоритм хешування (має відповідати значенню при генерації, за замовчуванням: 'sha512')

**Повертає:**
- (boolean) - `true` якщо пароль вірний, `false` - якщо невірний

**Приклад:**
```javascript
import { verifyPassword } from './main.js';

// Припустимо, що ми отримали ці дані з бази даних
const storedHash = '...';
const storedSalt = '...';

// Перевіряємо пароль при вході користувача
const inputPassword = 'superSecret123';
const isValid = verifyPassword(inputPassword, storedHash, storedSalt);

if (isValid) {
  console.log('Доступ дозволено');
} else {
  console.log('Невірний пароль');
}
```

## 📦 Встановлення

1. Переконайтеся, що у вас встановлений Node.js (версія 14 або вище)
2. Клонуйте або завантажте проект
3. Файл `package.json` вже налаштований для використання ES модулів

```bash
# Перевірка версії Node.js
node --version
```

## 🚀 Використання

### Запуск прикладів

```bash
node main.js
```

### Імпорт у власному проекті

```javascript
import { generateHash, generatePasswordHash, verifyPassword } from './main.js';
```

## 💡 Приклади

### Повний процес реєстрації та входу користувача

```javascript
import { generatePasswordHash, verifyPassword } from './main.js';
import { randomBytes } from 'crypto';

// 1. Реєстрація користувача
const userPassword = 'mySecurePassword123';
const salt = randomBytes(16).toString('hex');
const passwordHash = generatePasswordHash(userPassword, salt);

// Зберігаємо в "базі даних" (об'єкт для прикладу)
const database = {
  userId: 1,
  username: 'john_doe',
  salt: salt,
  passwordHash: passwordHash
};

console.log('Користувач зареєстрований!');

// 2. Вхід користувача
const loginAttempt = 'mySecurePassword123';
const isAuthenticated = verifyPassword(
  loginAttempt,
  database.passwordHash,
  database.salt
);

if (isAuthenticated) {
  console.log('Успішний вхід!');
} else {
  console.log('Невірний пароль!');
}
```

### Генерація хешу для верифікації даних

```javascript
import { generateHash } from './main.js';

const data = JSON.stringify({ userId: 123, amount: 1000 });
const dataHash = generateHash(data);

// Надсилаємо дані і хеш
console.log('Дані:', data);
console.log('Хеш для перевірки цілісності:', dataHash);

// При отриманні перевіряємо
const receivedData = JSON.stringify({ userId: 123, amount: 1000 });
const receivedHash = generateHash(receivedData);

if (dataHash === receivedHash) {
  console.log('Дані не змінені');
} else {
  console.log('Дані було змінено!');
}
```

## 🔒 Безпека

### Рекомендації

1. **Ніколи не зберігайте паролі в чистому вигляді** - завжди зберігайте тільки хеш
2. **Зберігайте сіль разом з хешем** - кожен пароль має мати унікальну сіль
3. **Використовуйте достатню кількість ітерацій** - мінімум 10000, краще більше для критичних систем
4. **Не передавайте паролі через незахищені канали** - використовуйте HTTPS
5. **Регулярно оновлюйте параметри хешування** - зі зростанням обчислювальної потужності збільшуйте кількість ітерацій

### Алгоритми

- **SHA-256** - криптографічно стійкий алгоритм хешування для даних
- **PBKDF2** - алгоритм для безпечного хешування паролів, стійкий до brute-force атак

### Параметри PBKDF2

- **iterations: 10000** - мінімальна рекомендована кількість ітерацій
- **keylen: 64** - довжина ключа у байтах (512 біт)
- **digest: sha512** - використання SHA-512 для внутрішніх обчислень

## 🧪 Тестування

Функції готові для тестування з використанням JEST або інших фреймворків.

Приклад тесту:

```javascript
import { generateHash } from './main.js';

test('generateHash генерує коректний SHA-256 хеш', () => {
  const input = 'Hello, World!';
  const hash = generateHash(input);
  
  expect(hash).toBe('dffd6021bb2bd5b0af676290809ec3a53191dd81c7f70a4b28688a362182986f');
  expect(hash).toHaveLength(64); // SHA-256 завжди 64 символи в hex
});
```

## 📝 Технічні деталі

- **Мова:** JavaScript (ES6+)
- **Модульна система:** ESM (ECMAScript Modules)
- **Вбудовані залежності:** crypto (Node.js)
- **Версія Node.js:** 14+

## 👨‍💻 Автор

Hillel JavaScript Course - Lesson 36

## 📄 Ліцензія

Цей проект створений для навчальних цілей.
