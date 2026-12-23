---
tags:
  - java
  - spring-boot
  - diploma
  - skypro
---

# Дипломный проект: Платформа для перепродажи вещей (Ads Online) — Подробный отчёт к защите

> [!info] О чём этот документ
> Это полная техническая документация и шпаргалка для защиты дипломного проекта **Ads application** (`ru.skypro:ads`).  
> Здесь подробно разобраны: идея проекта, стек технологий, архитектура слоёв, база данных и миграции, безопасность и роли (`USER` / `ADMIN`), работа с картинками, все REST-эндпоинты, тесты и готовый план выступления для демо-видео + ответы на частые вопросы.

---

## 1. Суть проекта и общая картина

**Ads application** — это серверная часть (backend) веб-платформы объявлений по перепродаже вещей (аналог Авито).  
Фронтенд уже готов и запускается в Docker-контейнере (`ghcr.io/dmitry-bizin/front-react-avito:v1.21` на `http://localhost:3000`), а вся бизнес-логика, хранение данных, аутентификация, проверка прав и работа с изображениями реализованы на **Java + Spring Boot** (`http://localhost:8080`).

### Основные возможности системы
1. **Регистрация и аутентификация** пользователей с хранением паролей в зашифрованном виде (BCrypt) в PostgreSQL.
2. **Ролевая модель (`USER` и `ADMIN`):**
   - `USER` может создавать объявления и комментарии, а редактировать/удалять — **только свои**.
   - `ADMIN` может модерировать (редактировать и удалять) **любые** объявления и комментарии.
3. **Управление профилем:** просмотр данных, обновление имени/фамилии/телефона, смена пароля с проверкой старого, загрузка и замена аватара.
4. **Объявления (CRUD):** публикация объявления с фото, просмотр ленты всех объявлений (доступно даже без входа), просмотр полной карточки товара с контактами автора, список своих объявлений, редактирование, замена картинки, удаление.
5. **Комментарии (CRUD):** просмотр комментариев под объявлением, добавление, редактирование и удаление комментариев.
6. **Хранение и отдача изображений:** сохранение картинок объявлений и аватаров в файловую систему сервера и их отдача по HTTP с нужным `Content-Type`.

---

## 2. Стек технологий (что и зачем используется)

| Технология / библиотека | Версия / деталь | Зачем используется в проекте |
| :--- | :--- | :--- |
| **Java** | `11` (сборка на JDK 17) | Основной язык разработки. |
| **Spring Boot** | `2.7.15` | Каркас приложения, автоконфигурация, встроенный Tomcat на порту `8080`. |
| **Spring Web (MVC)** | `spring-boot-starter-web` | REST-контроллеры, сериализация JSON (Jackson), `MultipartFile` для картинок, CORS. |
| **Spring Security** | `spring-boot-starter-security` | Basic-аутентификация, защита URL по ролям (`SecurityFilterChain`), `PasswordEncoder` (`BCrypt`), `@EnableGlobalMethodSecurity`. |
| **Spring Validation** | `spring-boot-starter-validation` | Декларативная валидация входящих DTO (`@Valid`, `@Size`, `@Min`, `@Max`, `@Pattern`, `@NotBlank`). |
| **Spring Data JPA + Hibernate** | `spring-boot-starter-data-jpa` | ORM-слой для работы с таблицами через сущности (`@Entity`) и репозитории (`JpaRepository`). |
| **PostgreSQL** | `org.postgresql:postgresql` | Основная реляционная БД (`ads_db`) для хранения пользователей, объявлений и комментариев. |
| **Liquibase** | `liquibase-core` | Версионирование и автоматическое создание схемы БД через XML-миграции (`db/changelog/*.xml`). `ddl-auto=validate` проверяет, что JPA-сущности строго совпадают с таблицами. |
| **MapStruct** | `1.5.5.Final` | Автогенерация мапперов (`UserMapper`, `AdMapper`, `CommentMapper`) на этапе компиляции для перевода `Entity ↔ DTO` без ручного шаблонного кода. |
| **Lombok** | `optional` | Сокращение шаблонного кода (`@Data`, `@Getter`, `@Setter`, `@RequiredArgsConstructor`, `@Slf4j`). |
| **Springdoc OpenAPI / Swagger UI** | `1.7.0` | Автогенерация документации `/v3/api-docs` и интерактивного UI `/swagger-ui.html`. |
| **JUnit 5 + MockMvc + H2** | `spring-boot-starter-test`, `spring-security-test`, `h2` | Unit-тесты мапперов и интеграционные тесты контроллеров/репозиториев на in-memory БД H2 в режиме PostgreSQL (`MODE=PostgreSQL`). |
| **Docker** | — | Запуск готового React-фронтенда (`front-react-avito:v1.21`) и `Dockerfile` для упаковки нашего бэкенда. |

---

## 3. Архитектура приложения и слои

Проект построен по классической **многослойной архитектуре (Layered Architecture)** с соблюдением принципа единственной ответственности (SRP):

```mermaid
flowchart LR
    Front["React Frontend<br/>(localhost:3000)"]
    Filter["BasicAuthCorsFilter<br/>+ Spring Security FilterChain"]
    Ctrl["Controllers<br/>(Auth, Users, Ads, Comments, Image)"]
    Advice["GlobalExceptionHandler<br/>(@RestControllerAdvice)"]
    Sec["CustomUserDetailsManager<br/>+ SecurityAccessHelper"]
    Svc["Services<br/>(Auth, User, Ad, Comment, Image)"]
    Map["MapStruct Mappers<br/>(User, Ad, Comment)"]
    Repo["JPA Repositories<br/>(User, Ad, Comment)"]
    DB[("PostgreSQL<br/>ads_db")]
    FS[("Файловая система<br/>./images")]

    Front -->|"HTTP + Basic Auth"| Filter
    Filter --> Ctrl
    Ctrl --> Svc
    Ctrl -.->|"Ошибки 400/401/403/404"| Advice
    Svc --> Sec
    Svc --> Map
    Svc --> Repo
    Svc --> FS
    Sec --> Repo
    Repo --> DB
```

### За что отвечает каждый пакет (`ru.skypro.homework`)
1. **`config`** — конфигурация Spring Security (`WebSecurityConfig`).
2. **`filter`** — HTTP-фильтр `BasicAuthCorsFilter`, добавляющий заголовок `Access-Control-Allow-Credentials: true` для корректной работы Basic Auth с фронтендом на `localhost:3000`.
3. **`constant`** — общие константы `ApiConstants` (`FRONTEND_ORIGIN`, `ROLE_PREFIX`, `IMAGES_URL_PREFIX`), чтобы избежать дублирования строк.
4. **`controller`** — приём HTTP-запросов, валидация входных данных (`@Valid`), извлечение текущего пользователя (`Authentication`), делегирование в сервисы и возврат `ResponseEntity` с нужным HTTP-статусом.
5. **`dto`** — объекты передачи данных (Data Transfer Objects), точно повторяющие контракт `openapi.yaml`. Нужны, чтобы не отдавать наружу JPA-сущности, пароли и внутренние связи.
6. **`entity`** — JPA-сущности, отражающие таблицы БД (`users`, `ads`, `comments`).
7. **`repository`** — интерфейсы Spring Data JPA (`JpaRepository`) для SQL-запросов к БД.
8. **`mapper`** — MapStruct-интерфейсы для конвертации `Entity ↔ DTO` и обновления существующих сущностей (`@MappingTarget`).
9. **`service` / `service.impl`** — вся бизнес-логика, транзакции (`@Transactional`), проверки прав и паролей, работа с файлами.
10. **`security`** — адаптация Spring Security под нашу таблицу `users` (`CustomUserDetails`, `CustomUserDetailsManager`) и проверка авторства/роли (`SecurityAccessHelper`).
11. **`exception`** — кастомные исключения и глобальный перехватчик `GlobalExceptionHandler`.

---

## 4. Модель данных и миграции БД (Этап II)

Схема базы данных полностью описана в Liquibase-миграциях (`src/main/resources/db/changelog/`) и проверяется Hibernate при старте (`spring.jpa.hibernate.ddl-auto=validate`).

```mermaid
erDiagram
    USERS ||--o{ ADS : "author_id (1:N)"
    USERS ||--o{ COMMENTS : "author_id (1:N)"
    ADS ||--o{ COMMENTS : "ad_id (1:N)"

    USERS {
        INT id PK
        VARCHAR_32 email UK "NOT NULL"
        VARCHAR_255 password "NOT NULL (BCrypt)"
        VARCHAR_16 first_name "NOT NULL"
        VARCHAR_16 last_name "NOT NULL"
        VARCHAR_20 phone "NOT NULL"
        VARCHAR_16 role "NOT NULL (USER / ADMIN)"
        VARCHAR_255 image "nullable (/images/...)"
    }

    ADS {
        INT id PK
        VARCHAR_32 title "NOT NULL"
        INT price "NOT NULL"
        VARCHAR_64 description "NOT NULL"
        VARCHAR_255 image "nullable (/images/...)"
        INT author_id FK "NOT NULL -> users.id"
    }

    COMMENTS {
        INT id PK
        VARCHAR_64 text "NOT NULL"
        BIGINT created_at "NOT NULL (epoch ms)"
        INT author_id FK "NOT NULL -> users.id"
        INT ad_id FK "NOT NULL -> ads.id"
    }
```

### Ключевые детали сущностей и связей
- **Все связи `@ManyToOne` и `@OneToMany` используют `fetch = FetchType.LAZY`** — связанные объекты не грузятся из БД лишний раз, если к ним не обращаются. Чтобы при маппинге в DTO не возникало `LazyInitializationException`, методы чтения в сервисах помечены `@Transactional(readOnly = true)`.
- **Каскадное удаление (`CascadeType.ALL, orphanRemoval = true` + `deleteCascade="true"` в Liquibase):** при удалении объявления автоматически удаляются все комментарии под ним.
- **`@EqualsAndHashCode(of = "id")`** на сущностях позволяет корректно сравнивать авторов (например, `author.equals(currentUser)`), не затрагивая ленивые коллекции и пароль.
- **`@ToString(exclude = ...)`** исключает поле `password` и ленивые связи из `toString()`, чтобы пароль не попал в логи и не было бесконечной рекурсии.

---

## 5. Безопасность, аутентификация и роли (Этап III)

### 5.1. Как работает Basic Authentication
Фронтенд при каждом защищённом запросе передаёт HTTP-заголовок:
```text
Authorization: Basic base64Encode(email:password)
```
Spring Security перехватывает запрос в цепочке фильтров `SecurityFilterChain`, декодирует логин (`email`) и пароль, загружает пользователя через `CustomUserDetailsManager.loadUserByUsername(username)` и сверяет пароль через `BCryptPasswordEncoder`.

### 5.2. Почему написан `CustomUserDetailsManager` вместо `JdbcUserDetailsManager`
Стандартный `JdbcUserDetailsManager` ожидает встроенные таблицы Spring Security (`users(username, password, enabled)` и `authorities`), а в нашей БД таблица `users` имеет свою структуру (`email`, `first_name`, `last_name`, `phone`, `role`, `image`).  
Поэтому реализованы:
- **`CustomUserDetails`** — обёртка над `UserEntity`, возвращающая `email` как `username`, хеш пароля и `SimpleGrantedAuthority("ROLE_" + entity.getRole().name())`.
- **`CustomUserDetailsManager`** (`implements UserDetailsManager`) — полноценно реализует все 6 методов (`loadUserByUsername`, `createUser`, `updateUser`, `deleteUser`, `changePassword`, `userExists`) через `UserRepository`.

### 5.3. Правила доступа в `WebSecurityConfig`
1. **Доступно всем без авторизации (`permitAll()`):**
   - `GET /ads` — просмотр ленты объявлений на главной странице.
   - `POST /login` и `POST /register` — вход и регистрация.
   - `GET /images/**` — получение картинок объявлений и аватаров (тег `<img>` в браузере не отправляет заголовок `Authorization`).
   - Документация Swagger (`/swagger-ui.html`, `/swagger-ui/**`, `/v3/api-docs/**`).
2. **Доступно только с ролью `USER` или `ADMIN` (`hasAnyRole("USER", "ADMIN")`):**
   - Все остальные маршруты `/ads/**`, `/comments/**`, `/users/**`.
   - Если пользователь не вошёл — Spring Security возвращает **`401 Unauthorized`**.
   - Если вошёл с неподходящей ролью — **`403 Forbidden`**.
3. **Включена защита методов `@EnableGlobalMethodSecurity(prePostEnabled = true)`** и `http.csrf().disable()` (для stateless REST API с Basic Auth) + `.cors()`.

### 5.4. Проверка прав на уровне сервисов (`USER` vs `ADMIN`)
На уровне URL нельзя определить, является ли текущий пользователь автором конкретного объявления с `id = 5` или комментария с `id = 12`. Эту проверку выполняет **`SecurityAccessHelper.verifyAuthorOrAdmin(author, currentUser, authentication)`**:
- Пропускает запрос, если:
  - пользователь имеет роль `ADMIN` (`currentUser.getRole() == Role.ADMIN` или в `authentication.getAuthorities()` есть `ROLE_ADMIN`), **ИЛИ**
  - пользователь является автором ресурса (`author.equals(currentUser)`).
- В противном случае выбрасывает `AccessDeniedException`, который перехватывается в `GlobalExceptionHandler` и превращается в **`403 Forbidden`**.

> [!warning] Зачем проверять это на бэкенде, если на фронте кнопки скрыты?
> Потому что злоумышленник может отправить `DELETE /ads/5` или `PATCH /ads/5` напрямую через Postman или `curl`, минуя интерфейс. Без серверной проверки возникла бы уязвимость (IDOR).

### 5.5. Хранение и смена пароля
- При регистрации в `AuthServiceImpl.register()` пароль сразу шифруется через `passwordEncoder.encode(register.getPassword())` (BCrypt с солью) — в БД никогда не хранится открытый пароль.
- При входе (`POST /login`) `AuthServiceImpl.login()` сверяет пароль через `encoder.matches(rawPassword, encodedPassword)`.
- При смене пароля (`POST /users/set_password`) `UserServiceImpl.setPassword()` проверяет:
  1. Совпадает ли `currentPassword` с текущим хешем в БД (`passwordEncoder.matches(...)`). Если нет → выбрасывает `InvalidPasswordException` → **`400 Bad Request`**.
  2. Если совпадает → кодирует `newPassword` через `passwordEncoder.encode(...)` и сохраняет в БД.

### 5.6. Обработка ошибок (`GlobalExceptionHandler`)
| Исключение | HTTP-статус | Когда возникает |
| :--- | :--- | :--- |
| `BadCredentialsException` | `401 Unauthorized` | Неверные логин/пароль при аутентификации |
| `AccessDeniedException` | `403 Forbidden` | Попытка обычного `USER` изменить/удалить чужое объявление или комментарий |
| `ResourceNotFoundException` | `404 Not Found` | Объявление, комментарий, пользователь или файл изображения не найдены в БД/на диске |
| `InvalidPasswordException`, `IllegalArgumentException`, `MethodArgumentNotValidException` | `400 Bad Request` | Неверный старый пароль, пустой файл изображения, ошибка валидации полей DTO |

---

## 6. Работа с картинками (Этап IV)

### Как устроено хранение и отдача
Выбран рекомендованный способ хранения: **файлы лежат в файловой системе** (каталог задаётся в `application.properties`: `app.images.dir=${IMAGES_DIR:images}`), а в БД в полях `users.image` и `ads.image` хранится только **относительный URL от корня**: `"/images/<uuid>.<ext>"`.

Почему именно так:
1. БД не раздувается от бинарных BLOB-данных.
2. Фронтенд берёт поле `image` из DTO и автоматически склеивает его с `http://localhost:8080`, получая `http://localhost:8080/images/<uuid>.jpg`.
3. При замене аватара/картинки объявления или удалении объявления `ImageServiceImpl.deleteImage()` удаляет старый файл с диска, не оставляя «мусора».
4. **Защита от Path Traversal:** в `ImageServiceImpl.resolveSafePath()` путь нормализуется (`.normalize()`) и проверяется через `.startsWith(imagesRoot)` — невозможно запросить `../../application.properties`.
5. **MIME-типы:** `ImageController.getImage()` определяет `Content-Type` (`image/png`, `image/jpeg`, `image/gif`, `image/webp`) и возвращает байты с `produces = {IMAGE_PNG_VALUE, IMAGE_JPEG_VALUE, IMAGE_GIF_VALUE, "image/*", APPLICATION_OCTET_STREAM_VALUE}`.

> [!note] Важная особенность готового фронтенда Skypro (`front-react-avito:v1.21`)
> В скомпилированном `bundle.js` фронтенда есть две встроенные особенности:
> 1. Поле фото в форме `/newAd` проверяет `file.size < 1e6` (строго меньше **1 000 000 байт ≈ 976 КБ**). Файлы больше 1 МБ фронт молча не сохраняет и оставляет подпись «Загрузите фотографию».
> 2. Поле «Название» на форме `/newAd` в React-обработчике проверяет длину `>= 8` символов (хотя в OpenAPI и на нашем бэкенде в `CreateOrUpdateAd` стоит `@Size(min = 4, max = 32)`).
> 3. Поле «Телефон» при регистрации проверяется по маске `+7(___)___-__-__` (например, `+7(999)123-45-67`).

---

## 7. Справочник всех REST-эндпоинтов проекта

### Авторизация и регистрация (`AuthController`)
- `POST /register` — регистрация нового пользователя (`201 Created` / `400 Bad Request` если логин занят или невалиден).
- `POST /login` — проверка логина и пароля (`200 OK` / `401 Unauthorized`).

### Пользователи (`UsersController`, `/users`)
- `POST /users/set_password` — смена пароля текущего пользователя (`200 OK` / `400 Bad Request` / `401 Unauthorized`).
- `GET /users/me` — получение профиля текущего пользователя (`User` DTO, `200 OK`).
- `PATCH /users/me` — обновление `firstName`, `lastName`, `phone` (`UpdateUser` DTO, `200 OK`).
- `PATCH /users/me/image` — загрузка/обновление аватара (`multipart/form-data`, `200 OK`).

### Объявления (`AdsController`, `/ads`)
- `GET /ads` — список всех объявлений для главной страницы (`Ads` DTO, **без авторизации**, `200 OK`).
- `POST /ads` — создание объявления (`properties` JSON + `image` файл в `multipart/form-data`, возвращает `Ad` DTO, `201 Created`).
- `GET /ads/{id}` — подробная карточка объявления с данными продавца (`ExtendedAd` DTO, `200 OK` / `404 Not Found`).
- `GET /ads/me` — список объявлений текущего пользователя (`Ads` DTO, `200 OK`).
- `PATCH /ads/{id}` — редактирование заголовка, цены, описания (автор или `ADMIN`, `200 OK` / `403` / `404`).
- `PATCH /ads/{id}/image` — обновление картинки объявления, возвращает `byte[]` (автор или `ADMIN`, `200 OK` / `403` / `404`).
- `DELETE /ads/{id}` — удаление объявления и его комментариев/картинки (автор или `ADMIN`, `204 No Content` / `403` / `404`).

### Комментарии (`CommentsController`, `/ads`)
- `GET /ads/{id}/comments` — список комментариев к объявлению (`Comments` DTO, `200 OK` / `404`).
- `POST /ads/{id}/comments` — добавление комментария (`Comment` DTO, `200 OK` / `404`).
- `PATCH /ads/{adId}/comments/{commentId}` — редактирование комментария (автор комментария или `ADMIN`, `200 OK` / `403` / `404`).
- `DELETE /ads/{adId}/comments/{commentId}` — удаление комментария (автор комментария или `ADMIN`, `200 OK` / `403` / `404`).

### Изображения (`ImageController`, `/images`)
- `GET /images/{fileName}` — получение байтов картинки объявления или аватара (`200 OK` / `404 Not Found`, доступно без авторизации).

---

## 8. Тестирование проекта

В проекте написано 4 тестовых класса (всего **11 тестов**):
1. **`HomeworkApplicationTests`** — проверяет, что Spring-контекст поднимается, Liquibase применяет миграции и Hibernate валидирует схему.
2. **`MapperTests`** (unit-тесты, 3 теста) — проверяют все MapStruct-мапперы (`UserMapper`, `AdMapper`, `CommentMapper`), включая пустые списки без `null`.
3. **`RepositoryIntegrationTest`** (интеграционный тест с H2 в режиме PostgreSQL) — проверяет сохранение и поиск `UserEntity`, `AdEntity`, `CommentEntity`.
4. **`ControllerEndpointsTest`** (интеграционные тесты `MockMvc`, 6 тестов) — проверяют:
   - открытость `/v3/api-docs` и `GET /ads` без авторизации;
   - возврат `401` без логина и `403` при недостаточной роли (`GUEST`);
   - регистрацию, запрет дубликатов (`400`), BCrypt-шифрование в БД, вход (`200` / `401`), редактирование профиля, смену пароля (`400` на неверный старый пароль и вход с новым паролем);
   - полный CRUD объявлений и комментариев, проверку прав владельца (`403` для чужого `USER`) и прав модерации (`200`/`204` для `ADMIN`), `404` после удаления;
   - загрузку и замену аватара (удаление старого файла), отображение `authorImage` в комментариях, обновление картинки объявления и `GET /images/{fileName}` с проверкой байтов и `Content-Type`.

---

## 9. План выступления для демо-видео (Шаг 7 в Skypro)

Длительность видео обычно 3–5 минут. Удобный сценарий по пунктам методички:

1. **О проекте и стеке (30–40 сек):**
   - Рассказать, что это бэкенд для платформы объявлений (Java 11, Spring Boot 2.7, Spring Security Basic Auth, PostgreSQL + Liquibase, MapStruct, Swagger, JUnit 5 + MockMvc + H2).
2. **Модель данных и миграции (40–50 сек):**
   - Показать `db/changelog/001–003` и пакет `entity` (`UserEntity`, `AdEntity`, `CommentEntity`): 3 таблицы, внешние ключи с каскадным удалением, `FetchType.LAZY`.
   - Показать `mapper` (`AdMapper`, `CommentMapper`, `UserMapper`), объяснить, зачем разделять `Entity` и `DTO`.
3. **Безопасность и сервисы (40–60 сек):**
   - Показать `WebSecurityConfig`, `CustomUserDetailsManager` (пользователи в БД + BCrypt), `SecurityAccessHelper` (владелец или `ADMIN` → иначе `AccessDeniedException`), `GlobalExceptionHandler`.
   - Показать `ImageServiceImpl` и `ImageController` (хранение картинок на диске, путь `/images/...` в БД, отдача байтов с нужным MIME-типом).
4. **Обзор тестов (20–30 сек):**
   - Показать `ControllerEndpointsTest` и результат прогона `.\mvnw test` (11/11 passed).
5. **Живая демонстрация на сайте `http://localhost:3000` (1–1.5 мин):**
   - Открыть главную страницу без входа (`GET /ads`).
   - Зарегистрировать пользователя (`USER`) — не забыть про телефон в формате `+7(999)123-45-67`.
   - Войти, зайти в Профиль (`☰ → Профиль`), загрузить аватар и создать объявление через `+` (название от 8 символов, картинка < 1 МБ).
   - Открыть объявление и оставить комментарий (виден аватар и имя автора).
   - Отредактировать объявление/комментарий, затем (по желанию) показать вход под `ADMIN`, который может редактировать/удалить чужое объявление.

---

## 10. Частые вопросы на защите и собеседовании (Шпаргалка)

- **Почему в БД вы использовали `FetchType.LAZY`, а не `EAGER`?**  
  Чтобы при загрузке списка объявлений или пользователей Hibernate не подтягивал лишние коллекции (`comments`, `ads`) и связанные сущности, создавая проблему N+1 и просадку по памяти. А нужные поля в сервисах догружаются в рамках `@Transactional(readOnly = true)`.
- **Зачем разделять `Entity` и `DTO`, если у них похожие поля?**  
  Во-первых, безопасность: `UserEntity` содержит `password`, который нельзя отдавать в JSON. Во-вторых, развязка: структура БД (`id`, `author_id`) может отличаться от контракта API (`pk`, `authorFirstName`, объединение полей из нескольких таблиц в `ExtendedAd`). В-третьих, валидация входящих данных висит на DTO, не засоряя модель БД.
- **Почему используете MapStruct, а не ручной маппинг или ModelMapper?**  
  MapStruct генерирует обычный Java-код на этапе компиляции — без рефлексии в рантайме (максимально быстро) и с проверкой ошибок имён полей ещё при сборке.
- **Почему написали `CustomUserDetailsManager`, а не `JdbcUserDetailsManager`?**  
  Потому что `JdbcUserDetailsManager` жёстко привязан к стандартной схеме Spring Security (`username`, `enabled`, `authorities`), а в нашей БД таблица `users` имеет email, имя, фамилию, телефон, роль и аватар. Своя реализация `UserDetailsManager` работает напрямую через наш `UserRepository`.
- **Как у вас защищено удаление и редактирование чужих объявлений и комментариев?**  
  На уровне URL в `WebSecurityConfig` проверяется аутентификация и роль (`USER`/`ADMIN`), а на уровне бизнес-логики в `AdServiceImpl` и `CommentServiceImpl` вызывается `SecurityAccessHelper.verifyAuthorOrAdmin()`, который проверяет `author.equals(currentUser)` или наличие роли `ADMIN`. Иначе выбрасывается `AccessDeniedException` и `GlobalExceptionHandler` отдаёт `403 Forbidden`.
- **Зачем нужен `Liquibase`, если Hibernate сам умеет создавать таблицы?**  
  В production `ddl-auto=create/update` опасен — может потерять данные или неявно сломать схему. Liquibase хранит историю всех изменений БД в миграциях (`changelog`), а `spring.jpa.hibernate.ddl-auto=validate` при старте гарантирует, что код и схема БД полностью соответствуют друг другу.
- **Почему вы храните картинки на диске, а не в БД в `@Lob`?**  
  Хранение файлов на диске не перегружает базу данных и не тормозит бэкапы/выборки, а в таблице `ads`/`users` хранится только короткая ссылка `/images/<uuid>.<ext>`. При обновлении или удалении старый файл удаляется с диска, а путь защищён от path traversal.
