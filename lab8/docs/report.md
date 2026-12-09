\# Лабораторная работа №8. Xano



\*\*Студент:\*\* Акульчик

\*\*Репозиторий:\*\* visual-programming-labs-akulchik

\*\*Ссылка на Swagger:\*\* \[ВСТАВЬ СЮДА ССЫЛКУ ИЗ АДРЕСНОЙ СТРОКИ SWAGGER]



\## 1. Предметная область и модель данных

С помощью встроенного ИИ (Workspace Agent) была сгенерирована и реализована предметная область \*\*«Трекер прочитанных книг и книжных коллекций»\*\*.



\*\*Таблицы:\*\*

1\. \*\*readers\*\* (Читатели): id (PK), created\_at (timestamp), full\_name (text), email (text).

2\. \*\*collections\*\* (Коллекции): id (PK), created\_at (timestamp), name (text), description (text), owner\_ref (reference → readers).

3\. \*\*books\*\* (Книги): id (PK), created\_at (timestamp), title (text), author (text), total\_pages (integer), status (enum), rating (integer), collection\_ref (reference → collections).



\*\*Связи (Reference):\*\*

\- `books.collection\_ref` → `collections.id` (книга принадлежит коллекции).

\- `collections.owner\_ref` → `readers.id` (коллекция создана читателем).



\## 2. Промпт для ИИ и что исправлено

\*\*Промпт:\*\* «Я нахожусь в пустой таблице... переименуй в books, добавь поля title, author, total\_pages, status (enum), rating. Создай таблицы readers и collections. Настрой связи... Создай API группу lab8-akulchik-api и 4 эндпоинта для books».

\*\*Что исправлено:\*\* ИИ успешно создал структуру с первого раза. Вручную пришлось только проверить, что связи (Reference) установлены правильно, и сгенерировать данные (ИИ создал случайные данные, но для лабораторной это допустимо).



\## 3. Реализованные эндпоинты (CRUD)

1\. `GET /books` — получение списка всех книг (с поддержкой query-параметра `author` для фильтрации).

2\. `GET /books/{id}` — получение конкретной книги по ID (path-параметр).

3\. `POST /books` — создание новой книги.

4\. `PATCH /books/{id}` — обновление данных книги по ID.

5\. `DELETE /books/{id}` — удаление книги по ID (создан автоматически вместе с остальными).



\## 4. Проверка через Swagger

Работа API была проверена через встроенную документацию Swagger. 

\- Скриншот `05-swagger1.png` демонстрирует успешный запрос к списку книг (GET /books).

\- Скриншот `05-swagger2.png` демонстрирует успешное получение книги по её ID (GET /books/{id}).



\## 5. Скриншоты

!\[Dashboard](../screenshots/01-dashboard.png)

!\[Database: Books](../screenshots/03-database-books.png)

!\[Database: Collections](../screenshots/03-database-collections.png)

!\[Database: Readers](../screenshots/03-database-readers.png)

!\[API Endpoints](../screenshots/04-endpoints.png)

!\[Swagger test 1](../screenshots/05-swagger1.png)

!\[Swagger test 2](../screenshots/05-swagger2.png)



\## 6. Выводы

Я освоил Xano как платформу для no-code разработки бэкенда. Научился создавать структуру базы данных, настраивать связи между таблицами через Reference и генерировать REST API эндпоинты. Также я понял, как тестировать работу API через Swagger, передавать path- и query-параметры. Использование встроенного ИИ-агента Xano показало, как можно автоматизировать рутинную работу по созданию таблиц и эндпоинтов.

## 7. Реализованные Ачивки

**Ачивка 6: Отправка email**
- Был создан новый эндпоинт `POST /send-email` в группе `lab8-akulchik-api`.
- Внутри Function Stack использована встроенная функция **Send Email**.
- Настроены параметры: To (личная почта), Subject ("Тест отправки email из Xano API (Lab8)"), Body (текст приветствия).
- Учтён лимит бесплатного тарифа (не более 100 писем). Эндпоинт успешно протестирован, письмо получено.
- Скриншоты: ![Swagger эндпоинт](../screenshots/07-achievement-email-swagger.png), ![Полученное письмо](../screenshots/06-achievement-email-result.png)