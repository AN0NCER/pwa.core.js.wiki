# Структура $PWA - Менеджер Service Worker и Версий PWA

Класс $PWA управляет регистрацией, обновлением и контролем версий serviceWorker, а также взаимодействует с клиентом через события, сообщения и хранилище.

```ts
export const $PWA: {
  file: string; //Путь к serviceWorker-файлу.
  core: Core; // управление версиями приложения
  meta: Meta; // управление версиями в localStorage
  controll: Controll; // регистрация ServiceWorker
  message: typeof Message; // взаимодействие с serviceWorker
  events: Events; // система событий
  update: Update; // работа с новым SW (до активации)
  session: Session; // управление сессией пользователя
  enabled: boolean; // Возвращает true, если поддерживается navigator.serviceWorker.
}
```

## `$PWA.file`

**serviceWorker** подключаемый файл с которым работает **`$PWA`**

- Тип: string
- По умолчанию: '/worker.js'

## `$PWA.core` — управление версиями приложения

Хранит метаинформацию текущей и предыдущей версии, отслеживает обновления.

* `$PWA.core.pwa` — ссылка на основной $PWA
* `$PWA.core.reload` — `boolean`: нужно ли перезагружать страницу при обновлении
* `$PWA.core.new` — `{ version, hash, date }`: текущая версия
* `$PWA.core.old` — { version, hash, date }: предыдущая версия
* `$PWA.core.storage` — обёртка для sessionStorage
* `$PWA.core.set({ version, hash, source })` — установить новую версию
* `$PWA.core.pwa` — ссылка на основной $PWA

### `$PWA.core.update`

Класс проверки обновлений между new и old.

* `$PWA.core.update.core` — ссылка на `$PWA.core`
* `get $PWA.core.update.has` — были ли отличия между версиями (version или hash)
* `get $PWA.core.update.type` — возвращает:
   - `version` - если отличается версия
   - `hash` - если отличается только хэш
* `$PWA.core.update.on()` — обновляет `has` и `type`
* `$PWA.core.update.reload()` — сбрасывает `old`, оставляя только новую версию

## `$PWA.meta` — управление версиями в localStorage

Используется для отображения версии в UI и долговременного хранения.

* `$PWA.meta.pwa` — ссылка на основной `$PWA`
* `$PWA.meta.storage` — обёртка для localStorage
* `$PWA.meta.version` — текущая версия приложения
* `$PWA.meta.hash` — текущая сборка приложения
* `$PWA.meta.date` — дата установки версии
* `$PWA.meta.source` — ресурc откуда был вызван установщик

### `$PWA.meta.update`

Класс для сравнения старой и новой версии:

* `$PWA.meta.update.meta` — ссылка на `$PWA.meta`
* `get $PWA.meta.update.has` — `true`, если `version` изменилась
* `$PWA.meta.update.remove()` — удаляет `old`, обнуляя `has`

## `$PWA.controll` — регистрация ServiceWorker

* `$PWA.controll.pwa` — ссылка на основной `$PWA`
* `$PWA.controll.register()` —  регистрация serviceWorker

## `$PWA.message` — взаимодействие с serviceWorker

`static`-класс для отправки сообщений через `postMessage`.

Методы:

- `META(payload)`
- `SETUP(payload)`
- `SETUP_CLEAR()`
- `RECACHE(payload)`
- `INSTALL()`
- `GET_SETUP(payload)`
- `NEW_SESSION(payload)`

Автоматически обрабатывает ответ и ошибки.

```js
await $PWA.message.META();
await $PWA.message.RECACHE();
await $PWA.message.NEW_SESSION('id123');
```

## `$PWA.events` — система событий

Подписка и вызов событий внутри $PWA.

* `$PWA.events.on(event, callback, { once, replay })` — подписка
* `$PWA.events.off(event, callback)` — отписка
* `$PWA.events.trigger(event, ...args)` — вызвать событие вручную

Поддерживаемые события:

- `"load"` — загрузка PWA
- `"update"` — обнаружено обновление

```js
$PWA.events.on('update', () => {
  console.info('Приложение было обновлено');
});
```

## $PWA.update — работа с новым SW (до активации)

Работает через `BroadcastChannel` и `sessionStorage`.

* `$PWA.update.channel` — экземпляр `BroadcastChannel`
* `$PWA.update.storage` — sessionStorage для данных обновления
* `$PWA.update.addEventListener(type, listener)` — добавить слушатель к `$PWA.update.channel`
* `$PWA.update.removeEventListener(type, listener)` — удалить прослушиватель к `$PWA.update.channel`
* `$PWA.update.postMessage(message)` — отправить сообщение каналу

## $PWA.session — управление сессией приложения

Сохраняет уникальный sessionID и синхронизирует его с serviceWorker.

- `$PWA.session.pwa` - ссылка на `$PWA`
- `$PWA.session.storage` - класс отвечающий за хранение id сессии в **sessionStorage**
- `$PWA.session.sessionID` - идентификатор сессии. Обновляется после обновления, или перазупуска приложения
- `$PWA.session.newSession()` - создать новую сессию

```js
console.log($PWA.session.sessionID);
$PWA.session.newSession();
```

## `$PWA.enabled`

Возвращает true, если поддерживается navigator.serviceWorker.

```js
if (!$PWA.enabled) {
  console.warn('ServiceWorker не поддерживается');
}
```