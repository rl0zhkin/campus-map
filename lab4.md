# Лабораторная работа 4. Паттерны GoF в коде Campus Map

В проекте Campus Map нет паттернов GoF «в чистом виде» с абстрактными классами. Но три паттерна видны явно и используются по назначению: Адаптер, Стратегия и Наблюдатель.

---

## 1. Адаптер (Adapter)

**Файл:** `campus-map/packages/backend/src/modules/rt/realtime.gateway.ts`

Класс `WsRealtimeSocket` оборачивает объект `ws` (библиотека WebSocket) и приводит его к интерфейсу `RealtimeSocket` из общего пакета `@campus-map/shared`.

```ts
/** Адаптер реального ws-соединения к транспортному интерфейсу RealtimeSocket. */
class WsRealtimeSocket implements PingCapableSocket {
  readonly rooms = new Set<string>();
  private readonly pongListeners: (() => void)[] = [];

  constructor(private readonly ws: WebSocket) {}

  send(data: string): void {
    if (this.ws.readyState === WebSocket.OPEN) {
      this.ws.send(data);
    }
  }

  close(code?: number, reason?: string): void {
    try {
      this.ws.close(code, reason);
    } catch {
      // Соединение уже закрыто.
    }
  }

  on(event: 'message' | 'close' | 'error', listener: (...args: unknown[]) => void): void {
    if (event === 'message') {
      this.ws.on('message', (data) => listener(data.toString('utf8')));
    } else if (event === 'close') {
      this.ws.on('close', (code, reason) => listener(code, reason.toString()));
    } else {
      this.ws.on('error', (error) => listener(error));
    }
  }

  ping(): void {
    if (this.ws.readyState === WebSocket.OPEN) {
      this.ws.ping();
    }
  }

  onPong(listener: () => void): void {
    this.pongListeners.push(listener);
    this.ws.on('pong', () => {
      for (const callback of this.pongListeners) callback();
    });
  }
}
```

**Что даёт:** шлюз `RealtimeGatewayService` работает только с интерфейсом `RealtimeSocket` и не зависит от библиотеки `ws`. В тестах можно подставить простой фейковый сокет без реального WebSocket. Сменить транспорт (например, на другую библиотеку) можно в одном месте — в адаптере.

---

## 2. Стратегия (Strategy)

**Файл:** `campus-map/packages/backend/src/modules/acc/auth/captcha-verifier.ts`

Есть интерфейс `CaptchaVerifier` и его реализация `PassThroughCaptchaVerifier` (заглушка для MVP). Провайдер выбирается в NestJS через `useClass` в `auth.module.ts`, а `AuthService` получает его по токену `CAPTCHA_VERIFIER`.

```ts
export const CAPTCHA_VERIFIER = Symbol('CAPTCHA_VERIFIER');

export interface CaptchaVerifier {
  verify(token: string, ctx: RequestContext): Promise<boolean>;
}

/**
 * Заглушка проверки капчи для MVP: принимает любой непустой токен.
 * В production провайдер CAPTCHA_VERIFIER заменяется реальной проверкой.
 */
@Injectable()
export class PassThroughCaptchaVerifier implements CaptchaVerifier {
  async verify(token: string, _ctx: RequestContext): Promise<boolean> {
    return token.trim().length > 0;
  }
}
```

**Что даёт:** алгоритм проверки капчи отделён от логики входа и регистрации. Для production достаточно написать новый класс с интерфейсом `CaptchaVerifier` и подменить его в `auth.module.ts` — код `AuthService` менять не нужно. В тестах легко подставить свою проверку.

---

## 3. Наблюдатель (Observer)

**Файл:** `campus-map/packages/backend/src/modules/rt/realtime.gateway.ts`

`RealtimeGatewayService` подписывается на поток событий `RealtimeService` и рассылает каждое событие подключённым клиентам, которые подписаны на нужные комнаты.

```ts
onModuleInit(): void {
  this.unsubscribe = this.realtime.onEvent((event) => this.deliverEvent(event));
  this.heartbeatTimer = setInterval(() => {
    this.runHeartbeat();
  }, REALTIME_POLICY.heartbeatIntervalMs);
  this.heartbeatTimer.unref?.();
}

private deliverEvent(event: DomainEvent): void {
  for (const connection of [...this.connections.values()]) {
    if (!this.eventMatchesRooms(event, connection)) continue;
    if (connection.replaying) {
      connection.pendingEvents.push(event);
      continue;
    }
    this.deliverToConnection(connection, event);
  }
  // ...
}
```

**Что даёт:** сервисы, которые создают метки, комментарии и другие события, не знают о WebSocket-клиентах. Они только публикуют событие в `RealtimeService`. Шлюз сам получает его по подписке и доставляет в нужные комнаты (`map:*`, `marker:*`, `user:*`). Отписка хранится в `this.unsubscribe` и вызывается при остановке модуля (`onModuleDestroy`), поэтому нет утечек подписок.

---

## Диаграммы последовательности

### 1. Вход пользователя с проверкой капчи (паттерн Стратегия)

Показан `POST /api/v1/auth/login`. Если с одного IP слишком много попыток, `AuthService` вызывает `CaptchaVerifier.verify()`. Сейчас это `PassThroughCaptchaVerifier`, в production его можно заменить другой реализацией.

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant Controller as AuthController
    participant Service as AuthService
    participant Repo as AuthRepository
    participant Captcha as CaptchaVerifier
    participant Hasher as PasswordHasher
    participant DB as PostgreSQL

    Client->>Controller: POST /api/v1/auth/login
    Controller->>Service: login(input, ctx)
    Service->>Repo: consumeIpLoginAttempt(ip)
    Repo->>DB: UPDATE login_rate_limits
    DB-->>Repo: attempts, window_started_at
    Repo-->>Service: ipAttempts

    alt Попыток с IP слишком много
        alt captcha_token не передан
            Service-->>Client: 429 CAPTCHA_REQUIRED
        else captcha_token передан
            Service->>Captcha: verify(token, ctx)
            Captcha-->>Service: true / false
            alt Капча не прошла
                Service-->>Client: 429 CAPTCHA_REQUIRED
            end
        end
    end

    Service->>Repo: findUserByUsername(username)
    Repo->>DB: SELECT из users
    DB-->>Repo: user
    Repo-->>Service: user
    alt Пользователь не найден
        Service-->>Client: 401 INVALID_CREDENTIALS
    end

    Service->>Repo: getLoginSecurity(user.id)
    Repo-->>Service: security
    alt Учётная запись заблокирована
        Service-->>Client: 423 ACCOUNT_LOCKED
    end

    Service->>Hasher: verify(password_hash, password)
    Hasher-->>Service: true / false
    alt Пароль неверный
        Service->>Repo: recordFailedLogin(user.id)
        Repo-->>Service: failed
        Service-->>Client: 401 INVALID_CREDENTIALS или 423 ACCOUNT_LOCKED
    end

    alt Пользователь заблокирован
        Service-->>Client: 403 USER_BLOCKED
    end

    Service->>Repo: resetLoginSecurity(user.id)
    Service->>Repo: touchLastSeen(user.id)
    Service->>Repo: createSession(user.id, refresh.hash, expiresAt)
    Repo->>DB: INSERT INTO sessions
    Repo-->>Service: session
    Service->>Service: buildAuthResult(user, session.id, refresh.token)
    Service-->>Controller: AuthResult (access и refresh токены)
    Controller-->>Client: 200 AuthResult
```

### 2. Создание метки и рассылка события по WebSocket (паттерны Наблюдатель и Адаптер)

Показан `POST /api/v1/markers`. `MarkersService` сохраняет метку и публикует событие `marker.created` в `RealtimeService`. Шлюз `RealtimeGatewayService` получает событие по подписке и отправляет его клиентам через адаптер `WsRealtimeSocket`.

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant Controller as MarkersController
    participant Service as MarkersService
    participant Repo as MarkersRepository
    participant Geo as GeoService
    participant RT as RealtimeService
    participant DB as PostgreSQL
    participant Gateway as RealtimeGatewayService
    participant Socket as WsRealtimeSocket
    participant WS as WebSocket-клиент

    Note over Gateway,RT: При старте модуля Gateway вызывает realtime.onEvent(...)

    Client->>Controller: POST /api/v1/markers
    Controller->>Service: create(cmd, viewer, idempotencyKey)
    Service->>Service: validateFields(), validatePhotos()
    Service->>Repo: createMarker(input)
    Repo->>DB: INSERT INTO markers
    DB-->>Repo: id
    Repo-->>Service: id
    Service->>Repo: findById(id, viewer.id)
    Repo-->>Service: row
    Service->>Service: toDtos([row])
    Service->>Geo: findBuildingAtPoint(lat, lon)
    Geo->>DB: SELECT из buildings (ST_Contains)
    DB-->>Geo: building_id
    Geo-->>Service: buildingId
    Service->>RT: publish('marker.created', rooms, dto)
    RT->>DB: INSERT INTO realtime_events ... RETURNING seq
    DB-->>RT: seq, occurred_at
    RT-->>Service: DomainEvent
    RT-->>Gateway: emitter.emit('event', event)
    Service-->>Controller: MarkerDto
    Controller-->>Client: 201 MarkerDto

    loop Для каждого соединения в комнатах события
        Gateway->>Gateway: eventMatchesRooms(event, connection)
        Gateway->>Socket: send(JSON события)
        Socket->>WS: ws.send(data)
    end
```

---

## Примеры модульных тестов (15)

Всего в проекте 179 модульных тестов. Ниже — 15 примеров из разных частей кода. Тесты запускаются через Vitest (`npm test`).

### 1. Проверка контракта ошибок — `packages/shared/src/__tests__/shared.test.ts`

```ts
it('распознаёт ProblemDetails', () => {
  expect(
    isProblemDetails({
      type: 'https://api.campus-map.ru/problems/validation-error',
      title: 'Ошибка валидации',
      status: 422,
      code: 'VALIDATION_ERROR',
      request_id: 'req_1',
      fields: [{ field: 'text', code: 'REQUIRED', message: 'Укажите текст' }],
    }),
  ).toBe(true);
});
```

### 2. Нормализация username — `packages/shared/src/__tests__/shared.test.ts`

```ts
it('нормализует и валидирует username', () => {
  expect(normalizeUsername('Ivan_P')).toBe('ivan_p');
  expect(isValidUsername('ivan_p')).toBe(true);
  expect(isValidUsername('ab')).toBe(false);
  expect(isValidUsername('ivan p')).toBe(false);
});
```

### 3. Имена комнат realtime — `packages/shared/src/__tests__/shared.test.ts`

```ts
it('строит комнаты по соглашению', () => {
  expect(ROOMS.global).toBe('map:global');
  expect(ROOMS.map('building-1')).toBe('map:building-1');
  expect(ROOMS.marker('marker-1')).toBe('marker:marker-1');
  expect(ROOMS.user('user-1')).toBe('user:user-1');
});
```

### 4. Валидация регистрации — `packages/backend/test/acc-auth.test.ts`

Функция `createAuthHarness()` создаёт `AuthService` с моками репозитория, капчи и реальным хешером паролей.

```ts
it('отклоняет слабый пароль и некорректный username', async () => {
  const { repo, service, ctx } = createAuthHarness();

  await expect(
    service.register({ username: 'validname', password: 'short' }, ctx),
  ).rejects.toMatchObject({ code: 'WEAK_PASSWORD', status: 422 });
  await expect(
    service.register({ username: 'A', password: 'strong-password' }, ctx),
  ).rejects.toMatchObject({ code: 'VALIDATION_ERROR', status: 422 });
  expect(repo.createUserWithSession).not.toHaveBeenCalled();
});
```

### 5. Требование капчи при входе — `packages/backend/test/acc-auth.test.ts`

```ts
it('требует капчу после 100 попыток входа в минуту с одного IP', async () => {
  const { repo, captcha, service, ctx } = createAuthHarness();
  repo.consumeIpLoginAttempt.mockResolvedValue({
    attempts: 100,
    window_started_at: new Date(),
  });

  await expect(
    service.login({ username: 'student', password: 'correct-password' }, ctx),
  ).rejects.toMatchObject({ code: 'CAPTCHA_REQUIRED', status: 429 });
  expect(repo.findUserByUsername).not.toHaveBeenCalled();

  repo.findUserByUsername.mockResolvedValue(
    makeUser({ password_hash: correctHash }),
  );
  repo.getLoginSecurity.mockResolvedValue(null);
  repo.createSession.mockImplementation(async () => makeSession());

  await service.login(
    { username: 'student', password: 'correct-password', captcha_token: 'token' },
    ctx,
  );
  expect(captcha.verify).toHaveBeenCalledWith('token', ctx);
});
```

### 6. Заголовок Retry-After в ошибках — `packages/backend/test/problem-details.test.ts`

```ts
it('выставляет Retry-After для 429/423', () => {
  const context = new RequestContextService();
  const filter = new ProblemDetailsFilter(context);
  const { host, setHeader } = createHost();

  context.run(
    { request_id: 'req_limited', ip: '127.0.0.1', user_agent: 'vitest' },
    () => {
      filter.catch(
        new AppException('ACCOUNT_LOCKED', { retryAfterSeconds: 900 }),
        host,
      );
    },
  );

  expect(setHeader).toHaveBeenCalledWith('Retry-After', '900');
});
```

### 7. Путь поля при ошибке валидации — `packages/backend/test/problem-details.test.ts`

```ts
it('строит путь поля из вложенных issues', () => {
  expect(
    zodIssuesToFields([{ code: 'invalid_type', path: ['body', 'nested', 0], message: 'bad' }]),
  ).toEqual([{ field: 'body.nested.0', code: 'INVALID_TYPE', message: 'bad' }]);
});
```

### 8. Класс лимита по HTTP-методу — `packages/backend/test/rate-limit.test.ts`

```ts
it('определяет класс операции по HTTP-методу', () => {
  expect(rateLimitKindForMethod('GET')).toBe('read');
  expect(rateLimitKindForMethod('HEAD')).toBe('read');
  expect(rateLimitKindForMethod('POST')).toBe('write');
  expect(rateLimitKindForMethod('PATCH')).toBe('write');
  expect(rateLimitKindForMethod('DELETE')).toBe('write');
  expect(rateLimitKindForMethod('OPTIONS')).toBeNull();
});
```

### 9. Валидация даты события в форме — `packages/frontend/src/utils/draft.test.ts`

```ts
it('проверяет дату события: обязательна, в будущем, не дальше года', () => {
  expect(validateDraft({ ...base, type: 'event' }, t, NOW).eventAt).toBeTruthy();
  expect(
    validateDraft({ ...base, type: 'event', eventAt: '2020-01-01T10:00' }, t, NOW).eventAt,
  ).toBeTruthy();
  expect(
    validateDraft({ ...base, type: 'event', eventAt: '2030-01-01T10:00' }, t, NOW).eventAt,
  ).toBeTruthy();
  expect(
    validateDraft({ ...base, type: 'event', eventAt: '2027-01-10T10:00' }, t, NOW),
  ).toEqual({});
});
```

### 10. Сборка команды создания метки — `packages/frontend/src/utils/draft.test.ts`

```ts
it('собирает команду для события с ISO-датой', () => {
  const draft: MarkerDraft = {
    ...base,
    type: 'event',
    eventAt: '2027-01-10T10:00',
    photos: [{ storage_key: 'a' }, { storage_key: 'b' }],
  };
  const cmd = draftToCreateCommand(draft);
  expect(cmd).toEqual({
    type: 'event',
    text: 'Важное объявление',
    location: { lat: 55.9305, lon: 37.789 },
    photos: [
      { storage_key: 'a', sort_order: 0 },
      { storage_key: 'b', sort_order: 1 },
    ],
    event_starts_at: new Date('2027-01-10T10:00').toISOString(),
  });
});
```

### 11. Расстояние между точками — `packages/frontend/src/utils/geo.test.ts`

```ts
it('haversineMeters считает расстояние по WGS84 симметрично', () => {
  const a = { lat: 55.9305, lon: 37.789 };
  const b = { lat: 55.9315, lon: 37.789 };
  const ab = haversineMeters(a, b);
  const ba = haversineMeters(b, a);
  expect(ab).toBe(ba);
  // 0.001° широты ≈ 111 м
  expect(ab).toBeGreaterThan(105);
  expect(ab).toBeLessThan(118);
});
```

### 12. Разбор координат — `packages/frontend/src/utils/geo.test.ts`

```ts
it('parsePoint разбирает "lat,lon" и отсекает некорректные значения', () => {
  expect(parsePoint('55.93, 37.79')).toEqual({ lat: 55.93, lon: 37.79 });
  expect(parsePoint('-90,-180')).toEqual({ lat: -90, lon: -180 });
  expect(parsePoint('91,37')).toBeNull();
  expect(parsePoint('55,-181')).toBeNull();
  expect(parsePoint('abc,def')).toBeNull();
  expect(parsePoint('55')).toBeNull();
  expect(parsePoint('')).toBeNull();
  expect(parsePoint(null)).toBeNull();
  expect(parsePoint(undefined)).toBeNull();
});
```

### 13. Относительное время на RU и EN — `packages/frontend/src/utils/format.test.ts`

```ts
it('локализует относительное время RU/EN', () => {
  const justNow = new Date(now - 20_000).toISOString();
  const minutes = new Date(now - 5 * 60_000).toISOString();
  const hours = new Date(now - 3 * 3_600_000).toISOString();
  const days = new Date(now - 2 * 86_400_000).toISOString();

  expect(timeAgo(justNow, 'ru', now)).toBe('только что');
  expect(timeAgo(justNow, 'en', now)).toBe('just now');
  expect(timeAgo(minutes, 'ru', now)).toBe('5 мин назад');
  expect(timeAgo(minutes, 'en', now)).toBe('5 min ago');
  expect(timeAgo(hours, 'ru', now)).toBe('3 ч назад');
  expect(timeAgo(hours, 'en', now)).toBe('3 h ago');
  expect(timeAgo(days, 'ru', now)).toBe('2 дн назад');
  expect(timeAgo(days, 'en', now)).toBe('2 d ago');
});
```

### 14. Инициалы пользователя — `packages/frontend/src/utils/format.test.ts`

```ts
it('берёт до двух первых букв слов', () => {
  expect(initials('Иван Петров')).toBe('ИП');
  expect(initials('  anna  ')).toBe('A');
  expect(initials('Пётр Ильич Чайковский')).toBe('ПИ');
  expect(initials('')).toBe('');
});
```

### 15. Ссылки на фото в mock-режиме — `packages/frontend/src/utils/photos.test.ts`

```ts
it('превращает mock://photo в data-URL SVG', () => {
  const result = resolvePhotoUrl('mock://photo/concert-1');
  expect(result.startsWith('data:image/svg+xml')).toBe(true);
  expect(decodeURIComponent(result)).toContain('concert-1');
});
```

---

## Примеры интеграционных тестов (4)

Файл `packages/backend/test/app.e2e.test.ts`. В тестах поднимается полное Nest-приложение с `AppModule`, запросы идут через `supertest`.

Общая настройка:

```ts
let app: INestApplication;

beforeAll(async () => {
  const moduleRef = await Test.createTestingModule({
    imports: [AppModule],
  }).compile();
  app = moduleRef.createNestApplication();
  configureApp(app);
  await app.init();
});

afterAll(async () => {
  await app.close();
});
```

### 1. Проверка здоровья сервиса

```ts
it('GET /health доступен вне префикса /api/v1', async () => {
  const response = await request(app.getHttpServer()).get('/health').expect(200);
  expect(response.body).toMatchObject({
    status: 'ok',
    service: 'campus-map-backend',
  });
  expect(response.headers['x-request-id']).toMatch(/^req_/);
});
```

### 2. Передача X-Request-Id от клиента

```ts
it('принимает и возвращает X-Request-Id клиента', async () => {
  const response = await request(app.getHttpServer())
    .get('/health')
    .set('X-Request-Id', 'req_from_client')
    .expect(200);
  expect(response.headers['x-request-id']).toBe('req_from_client');
});
```

### 3. Ошибка 404 в формате ProblemDetails

```ts
it('неизвестный маршрут возвращает ProblemDetails с request_id', async () => {
  const response = await request(app.getHttpServer())
    .get('/api/v1/unknown-route')
    .set('Host', '192.168.1.42:3000')
    .set('X-Request-Id', 'req_missing_route')
    .expect(404);
  expect(response.headers['content-type']).toContain('application/problem+json');
  expect(response.headers['x-request-id']).toBe('req_missing_route');
  expect(response.body).toMatchObject({
    type: 'http://192.168.1.42:3000/problems/marker-not-found',
    status: 404,
    request_id: 'req_missing_route',
  });
  expect(typeof response.body.code).toBe('string');
});
```

### 4. Защищённый маршрут без токена

```ts
it('защищённый маршрут без токена возвращает 401 TOKEN_INVALID', async () => {
  const response = await request(app.getHttpServer())
    .post('/api/v1/users/me/password')
    .send({ current_password: 'old-password', new_password: 'new-password' })
    .expect(401);
  expect(response.body).toMatchObject({
    code: 'TOKEN_INVALID',
    status: 401,
  });
});
```
