# Implementation
Minifeed allows user to see what has changed inside system. Minifeed is powered by Aspect oriented programming and Lucene. Aspects together with service class are located in `interceptor` package. Following domain classes with operations are scanned:

* `ApplicationRun` - Operations create and delete,
* `CanonicOutput` - Operations annotate and delete annotation,
* `Configuration` - Operations create and delete,
* `Formula` - Operations create and delete,
* `Program` - Operations create, update and delete,
* `Revision` - Operations create, update and delete.

Any new class or operation can be extended really simple, either by creating new Aspect class, or just by adding new method in already existing Aspect. Each operation is represented by class `DatabaseEvent`. `DatabaseEvent` consists of following fields:

* `operation` - enumeration of type Operation where possible value are `INSERT`,`UPDATE`,`DELETE`.
* `targetID` - ID of entity, ID is assigned by `Hibernate` right after transaction is commited inside database. Therefore Aspect Pointcuts that require ID should be a called with `@After` annotation.
* `message` - content which is shown in minifeed table.
* `user` - user which executed given operation. 
* `targetClass` - string representation of target operation. This value is later used in jsp view to generate proper link.
* `eventTime` - date and time when operation was executed

Once `DatabaseEvent` is created it may be persisted via `DatabaseEventService`. Because minifeed may contain lot of information there is need for filtering.

# Search
Searching is made by typing desired input to be found inside database/index. By default search is executed after at least 3 characters long input is written inside input field. Otherwise there is no search performed and entire db is fetched limited by view window. As said before filtering is required and it is achieved by custom made query system, which is translated into Lucene query. Input is separated by spaces into `subkeywords` which are divided into several groups. `Subkeyword` is specified by following prefixes:

* `c:` is `targetClass` which is filtered. By default it may contain `canonicoutput`, `revision`, `configuration`, `program`, `applicationrun` and`formula`
* `u:` is `username` who made operation.
* `o:` is `operation` with possible values `insert` (create), `update` and `delete`

# Examples


**Find all operation on `Program` entity that were made by user `anon`**
* `u:anon c:program`

**Find all `Configuration`s that were `created` by user `anon`**
* `u:anon c:configuration o:insert`

**Find all `Revision`s that were `deleted` by user `anon` and message contained substring `7065b`**
* `u:anon c:revision o:delete 7065b`