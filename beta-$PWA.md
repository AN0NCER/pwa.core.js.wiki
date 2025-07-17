`export` **`$PWA`** <- Класс отвечающий за работу **serviceWorker** и контролирующий версии


- **`$PWA.file`** <- serviceWorker подключаемый файл с которым работает **`$PWA`**
- **`$PWA.core`** <- основной класс, который отвечает за версии **serviceWorker**
    - **`$PWA.core.pwa`** <- ссылка на основной класс **$PWA**
    - **`$PWA.core.reload`** <- `boolean` параметр указывающий что нужно ли перезагружать стрницу после устновки новой версии **serviceWorker**
    - **`$PWA.core.storage`** <- класс отвечающий за хранение версий в **sessionStorage** (документация storage находится ниже)
    - **`$PWA.core.update`** <- класс отвечающий за хранение версий в **sessionStorage** (документация storage находится ниже)
        - **`$PWA.core.update.core`** <- ссылка на класс **$PWA.core**
        - **`get $PWA.core.update.has`** <- `boolean` параметр который указывает на то что было ли обновление (имеются не совпадений между двумя версиями hash и version)
        - **`get $PWA.core.update.type`** <- значения нового не совпадающего параметра,имеет следующую иерархию (version -> hash) (то если была изменена версия, то там окажится версия, а если была изменен хэш, то там будет хзш значения, а если оба параметра были изменены то там будет только версия)
        - **`get $PWA.core.update.on()`** <- обновляет значения **`has`** и **`type`**
        - **`get $PWA.core.update.reload()`** <- очищает значение в **`$PWA.core.old`** и оставляет только `new` и в `storage`
    - **`$PWA.core.new`** <- мета информация текущей версии `{version:string, hash:string, date:string}`
    - **`$PWA.core.old`** <- мета информация предыдущей версии `{version:string, hash:string, date:string}`
    - **`$PWA.core.set({ version, hash, source })`** <- функция устанавливает версию приложения (**serviceWorker**) также автоматически вызывается функция `$PWA.meta.set({ version, hash, source })`
- **`$PWA.meta`** <- класс управляющий версиями которые хранятся в *localStorage* (Предназначен для дальнейшей работы с ним. Например: "Отобразить текущую версию на сайте")
    - **`$PWA.meta.pwa`** <- ссылка на основной класс **$PWA**
    - **`$PWA.meta.storage`** <- класс отвечающий за хранение версий в **localStorage** (документация storage находится ниже)
    - **`$PWA.meta.version`** <- текущая версия приложения
    - **`$PWA.meta.hash`** <- текущая сборка приложения
    - **`$PWA.meta.date`** <- дата установки версии
    - **`$PWA.meta.source`** <- ресур откуда был вызван установщик
    - **`$PWA.meta.update`** <- класс для работы с обновлением
        - **`$PWA.meta.update.meta`** <- ссылка на класс **$PWA.meta**
        - **`get $PWA.meta.update.has`** <- сравнивает две версии (старую и новую) возвращает `boolean` если было обновление (!!! Внимание! Сравнивается только версия приложения. Хэш сборки не сравниваются!!!)
        - **`$PWA.meta.update.remove()`** <- удаляет указатель на старую версию после чего `has` будет возвращать `false` до последующего обновленмия
    - **`$PWA.meta.source.set({ version, hash, source })`** <- установка текущей вресии приложения
- **`$PWA.controll`** <- класс для управления **serviceWorker**
    - **`$PWA.controll.pwa`** <- ссылка на основной класс **$PWA**
    - **`$PWA.controll.register()`** <- регистрация **serviceWorker**
- **`$PWA.message`** <- класс для общения между **клиентом** и **serviceWorker**, имеет статистические методы для быстрого вызова
- **`$PWA.events`** <- класс для событий `$PWA`
    - **`$PWA.events.on(event, callback, { once, replay})`** <- подпись на события. `event` имеет параметры `"load"|"update"`
    - **`$PWA.events.off(event, callback)`** <- отписка от события
    - **`$PWA.events.trigger(event, ...argsAndOptions)`** <- принудительный вызов событий
- **`$PWA.update`** <- класс для общения между **клиентом** и новым **serviceWorker** (который еще не установлен)
    - **`$PWA.update.channel`** <- канал `BroadcastChannel` по которому идет общение
    - **`$PWA.update.storage`** <- класс отвечающий за хранение информации в **sessionStorage** если была попытка установки новой версии **serviceWorker** (документация storage находится ниже)
    - **`$PWA.update.addEventListener(type, listener)`** <- добавить прослушиватель к `$PWA.update.channel`
    - **`$PWA.update.removeEventListener(type, listener)`** <- удалить прослушиватель к `$PWA.update.channel`
    - **`$PWA.update.postMessage(message)`** <- отправить сообщение каналу
- **`$PWA.session`** <- класс отвечающий за сесии приложения и установки сесии в **serviceWorker**
    - **`$PWA.session.pwa`** <- ссылка на основной класс **$PWA**
    - **`$PWA.session.storage`** <- класс отвечающий за хранение id сессии в **sessionStorage**
    - **`$PWA.session.sessionID`** <- индентификатор сессии. Обновляется после обновления, или перезахода на сайт
    - **`$PWA.session.newSession()`** <- Создание новой сессии
- **`get $PWA.enabled`** <- возвращает `boolean`, доступен ли **navigator.serviceWorker**

`class` **`storage`** <- умеет работать с данными **localStorage** и  **sessionStorage** в формате json, и хрант данные в приватной переменной `#value`

- **`storage.storage`** <- тип установленного хранилища
- **`storage.getItem(key)`** <- получает данные из хранилища и парсит **json** текст
- **`storage.setItem(key, value)`** <- конвертирует данные в **json** и устанавливает в хранилище
- **`storage.destroy()`** <- очистка значений текущего класса