# Специфікація архітектури компонентів — Завдання 5

## 1. Мета та межі системи
Метою є проєктування компонентної архітектури системи **«Електронна Бібліотека» (`E-Library System`)** у нотації UML Component Diagram (PlantUML).

### Межа системи (System Boundary)
- **Усередині межі (`E-Library System`):** клієнтські застосунки (Web-портал читача та робоче місце бібліотекаря), шар REST API, сервіси бізнес-логіки, планувальник перевірки прострочень, шар доступу до даних (Data Access) та реляційна БД PostgreSQL.
- **Зовні межі (External Systems):**
  1. **`University OAuth2 / Identity Provider`** — зовнішній сервіс автентифікації користувачів і бібліотекарів за протоколом OAuth 2.0 / OIDC (перевірка токенів та ролей).
  2. **`Email / SMTP Gateway (Notification Service)`** — зовнішній поштовий шлюз, якому делегується відправка листів-нагадувань про прострочений термін повернення книги (`UC-10`).

## 2. Склад модулів та інтерфейсів (Provided / Required)

| Компонент | Рівень архітектури | Provided-інтерфейси (надає) | Required-інтерфейси (вимагає) |
|---|---|---|---|
| `Reader Web UI` | Presentation (UI) | — (інтерфейс користувача) | `ILoanAPI`, `ICatalogAPI`, `IOAuth2Client` |
| `Librarian Web UI` | Presentation (UI) | — (інтерфейс бібліотекаря) | `ILoanAPI`, `ICatalogAPI`, `IOAuth2Client` |
| `API Gateway / Controllers` | API / Entrypoint | `ILoanAPI`, `ICatalogAPI` | `ILoanManagement`, `ICatalogSearch`, `ITokenValidation` |
| `Loan Service` | Business Logic | `ILoanManagement` | `ILoanRepository`, `IBookRepository` |
| `Catalog Service` | Business Logic | `ICatalogSearch` | `IBookRepository` |
| `Overdue Scheduler` | Background Worker | — (запуск за розкладом) | `ILoanRepository`, `IEmailNotification` |
| `Loan Repository` | Data Access | `ILoanRepository` | `ISQLConnection` |
| `Book Repository` | Data Access | `IBookRepository` | `ISQLConnection` |
| `PostgreSQL Database` | Persistence (DB) | `ISQLConnection` | — |

## 3. Критерії прийняття (Acceptance Criteria)
1. Діаграма виконана в єдиній нотації — PlantUML Component Diagram.
2. Чітко позначено межу системи; зовнішні інтеграції (`OAuth2 Identity Provider`, `Email / SMTP Gateway`) винесені за межі контуру системи.
3. Усі внутрішні та зовнішні залежності оформлені через явні `provided` та `required` інтерфейси, а не прямими стрілками «компонент → компонент» без контракту.
4. Доступ до бази даних мають виключно компоненти шару Data Access (`Loan Repository`, `Book Repository`); сервіси бізнес-логіки та UI не звертаються до БД напряму.
5. Кожен компонент і його інтерфейси трасуються до сутностей ER-моделі (Завдання 1), прецедентів (Завдання 2), викликів Sequence (Завдання 3) та ролей Activity (Завдання 4).

## 4. Трасування компонентів до попередніх моделей (Завдання 1–4)

| Компонент / Інтерфейс | Трасування до Завдання 1 (ER) | Трасування до Завдання 2 (UC / ADR) | Трасування до Завдання 3 (Sequence) | Трасування до Завдання 4 (Activity) |
|---|---|---|---|---|
| `Reader Web UI` | Сутність `User` (роль читача) | `UC-05` (бронювання), `UC-06` (скасування) | Учасник `UI` (ініціація запитів) | Доріжка `User` |
| `Librarian Web UI` | Сутність `User` (роль бібліотекаря) | `UC-09` (фіксація видачі та повернення) | Розширення для офлайн-етапів | Доріжка `Librarian` |
| `API Gateway / Controllers` | — | Автентифікація та маршрутизація | `LoanController` | Вхідна точка дій `E-Library System` |
| `Loan Service` (`ILoanManagement`) | Робота з `Loan` (`borrowed_at`, `due_date`, `returned_at`) | `ADR 0002` (перевірка боргів), `UC-05`, `UC-06`, `UC-09` | `LoanService` | Блок `E-Library System` (бронювання на 3 дні, видача, повернення) |
| `Catalog Service` (`ICatalogSearch`) | Сутності `Book`, `Author` | Пошук та перевірка наявності примірника | Взаємодія з `BookRepository` | Перевірка відсутності активного `Loan` |
| `Overdue Scheduler` | Поля `Loan.due_date`, `Loan.returned_at` | `UC-10` (нагадування про борг) | Асинхронний фоновий процес | Подія часу `Настав термін due_date` |
| `Loan / Book Repositories` | Таблиці `Loan`, `Book`, `Author` (3NF) | Забезпечення цілісності резерву | `LoanRepository`, `BookRepository` | Операції створення/видалення/оновлення `Loan` |
| `Email / SMTP Gateway` | Контактні дані `User` | `UC-10` (зовнішній актор сповіщень) | Зовнішній сервіс нотифікацій | Доріжка `Notification Service <<System>>` |
| `OAuth2 Identity Provider` | Ідентифікатор `User` | Авторизація ролей Читач / Бібліотекар | Перевірка сесії перед `LoanController` | Розмежування прав `User` та `Librarian` |

## 5. Аудит узгодженості та виявлені розбіжності
1. **Роль бібліотекаря (`Librarian Web UI`):** у Завданні 3 (Sequence) моделювався лише онлайн-запит читача через `UI`, тоді як у Завданні 4 додано фізичну видачу та прийом книги бібліотекарем. У компонентній архітектурі виділено окремий клієнтський модуль `Librarian Web UI`, який використовує той самий контракт `ILoanAPI` з авторизацією ролі через `OAuth2 Identity Provider`.
2. **Виділення фонового планувальника (`Overdue Scheduler`):** у Завданні 4 подія часу `Настав термін due_date` виконувалася всередині загальної доріжки `E-Library System`. На рівні архітектури цю відповідальність винесено в окремий компонент `Overdue Scheduler`, щоб відокремити синхронну обробку HTTP-запитів (`Loan Service`) від періодичної перевірки прострочень.
3. **Відсутність прямого доступу сервісів до БД:** на відміну від спрощеного подання в Activity-діаграмі, де система напряму змінювала поля `Loan`, у компонентній моделі введено шар Data Access (`Loan Repository`, `Book Repository`), який ізолює бізнес-логіку від SQL-діалекту PostgreSQL.
