### Все репозитории при инициализации получают город, с которым работают: `val someRepository = new Repository("cityName")`
***
## Station
* `getAll: Future[List[Station]]` - Возвращает список всех станций в городе.
* `getAllByLine(lineId: Int): Future[List[Station]]` - Возвращает список всех станций на указанной линии.
* `getById(stationId: Int): Future[Station]` - Возвращает станцию с указанным id.
* `getByName(stationName: String): Future[Station]` - Возвращает станцию с указанным названием.
* `create(params: Station): Future[String]` - Создает в базе данных новую строку с указанными данными станции. В случае - успеха возвращает сообщение о том, что новая строка добавлена в таблицу.
* `update(stationId: Int, params: Station): Future[String]` - Обновляет в базе данных в таблице станций строку с указанным id. В случае - успеха возвращает сообщение о том, что строка обновлена.
* `delete(stationId: Int): Future[String]` - Удаляет из таблицы станций строку с заданным id. В случае - успеха возвращает сообщение о том, что строка удалена.
***
## Transition
* `getAll: Future[List[Transition]]` - Возвращает список всех переходов в городе.
* `getById(transitionId: Int): Future[List[Transition]]` - Возвращает переход с указанным id.
* `create(params: Transition): Future[String]` - Создает в базе данных новую строку с указанными данными перехода. В случае - успеха возвращает сообщение о том, что новая строка добавлена в таблицу.
* `update(params: Transition): Future[String]` - Обновляет в базе данных в таблице переходов строку по указанным данным перехода. В случае - успеха возвращает сообщение о том, что строка обновлена.
* `delete(params: Transition): Future[String]` - Удаляет из таблицы переходов строку о указанным данным перехода. В случае - успеха возвращает сообщение о том, что строка удалена.
***
## Span
* `getAll: Future[List[Span]]` - Возвращает список всех перегонов в городе.
* `getById(spanId: Int): Future[List[Span]]` - Возвращает перегон с указанным id.
* `create(params: Span): Future[String]` - Создает в базе данных новую строку с указанными данными перегона. В случае - успеха возвращает сообщение о том, что новая строка добавлена в таблицу.
* `update(params: Span): Future[String]` - Обновляет в базе данных в таблице перегонов строку по указанным данным перегона. В случае - успеха возвращает сообщение о том, что строка обновлена.
* `delete(params: Span): Future[String]` - Удаляет из таблицы перегонов строку о указанным данным перегона. В случае - успеха возвращает сообщение о том, что строка удалена.
***
## Line
* `getAll: Future[List[Line]]`
* `getById(lnId: Int): Future[Line]`
* `getByName(lnName: String): Future[Line]`
* `getByColor(lnColor: String): Future[Line]`
* `create(params: Line): Future[String]` - Создает в базе данных новую строку с указанными данными линии. В случае - успеха возвращает сообщение о том, что новая строка добавлена в таблицу.
* `update(lnId: Int, params: Line): Future[String]`
* `delete(lnId: Int): Future[String]`