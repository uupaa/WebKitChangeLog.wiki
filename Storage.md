### WebSQL
- iOS 9
    - [185003](http://trac.webkit.org/changeset/185003) WebSQL default functions can bypass authorizer.
    - [184002](http://trac.webkit.org/changeset/184002) [iOS] WebSQL operations are not performed after device is locked
    - [178188](http://trac.webkit.org/changeset/178188) Start removing Web Database support from workers
- iOS 8
    - [170303](http://trac.webkit.org/changeset/170303) [Cocoa] No way to grant storage quotas for WebSQL
    - [169587](http://trac.webkit.org/changeset/169587) [SQLite] WebKit should adopt journal_mode=wal for all SQLite databases.
- iOS 7
    - [151248](http://trac.webkit.org/changeset/151248) forces 16-bit strings
    - [144760](http://trac.webkit.org/changeset/144760) Improve robustness of WebSQL quota management.
    - [144006](http://trac.webkit.org/changeset/144006) Need a more robust WebSQL disk usage computation.

### IndexedDB
- iOS 10
    - [191198](http://trac.webkit.org/changeset/191198) Modern IDB: Handle `versionchange` events.
    - [191182](http://trac.webkit.org/changeset/191182) Modern IDB: Support `IDBDatabase.close()`.
    - [191156](http://trac.webkit.org/changeset/191156) Modern IDB: Support `IDBDatabase.close()`.
    - [191114](http://trac.webkit.org/changeset/191114) Modern IDB: Add basic transaction committing.
    - [190899](http://trac.webkit.org/changeset/190899) Modern IDB: Start version change transaction for connections to new database.
    - [190884](http://trac.webkit.org/changeset/190884) Modern IDB: Start version change transaction for connections to new database.
    - [190379](http://trac.webkit.org/changeset/190379) Add UniqueIDBDatabase object, IDBBackingStore objects, and a database operation thread.
    - [190291](http://trac.webkit.org/changeset/190291) Add an IDB Server that can roundtrip a request back to the client.
    - [189879](http://trac.webkit.org/changeset/189879) Have window.indexedDB.deleteDatabase return an IDBOpenDBRequest.
    - [189831](http://trac.webkit.org/changeset/189831) Add empty IDBFactory implementation for Modern IDB.
    - [189746](http://trac.webkit.org/changeset/189746) Rename current concrete IDB implementation to "Legacy".
- iOS 9
    - [185604](http://trac.webkit.org/changeset/185604) array index keys are concatenated across cursor lifetime
    - [185599](http://trac.webkit.org/changeset/185599) Records table migration doesn't work with all versions of SQLite.
    - [185480](http://trac.webkit.org/changeset/185480) IndexedDB onupgradeneeded event has incorrect value for oldVersion.
    - [180771](http://trac.webkit.org/changeset/180771) Make IDBDatabase / IDBRequest suspendable
    - [180280](http://trac.webkit.org/changeset/180280) Crashes under IDBDatabase::closeConnection.
    - [175378](http://trac.webkit.org/changeset/175378) IndexedDB is deleting data when a PK is shared amongst two objectStores
    - [173324](http://trac.webkit.org/changeset/173324) IDB version changed events should have a valid eventType().
    - [172603](http://trac.webkit.org/changeset/172603) IndexedDB should respect SchemeRegistry's database access setting.
    - [172193](http://trac.webkit.org/changeset/172193) IDB transactions never reset if the Web Process ends before cleaning up

### Disk Quota
- iOS 7
    - [146764](http://trac.webkit.org/changeset/146764) Support Quota API in Workers.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/quota/WorkerNavigatorStorageQuota.idl?rev=146764
        - navigator.webkitTemporaryStorage
        - navigator.webkitTemporaryStorage.queryUsageAndQuota

### WebStorage
- iOS 9
    - [176794](http://trac.webkit.org/changeset/176794) Add a way to delete local storage origins modified after a given date
- iOS 8
    - [171661](http://trac.webkit.org/changeset/171661) [WK2] Crash when accessing window.localStorage after calling window.close()
    - [170471](http://trac.webkit.org/changeset/170471) Don't allow sudden termination while writing to local storage.
    - [163212](http://trac.webkit.org/changeset/163212) Expose creation and modification times for LocalStorage
- iOS 7
    - [150543](http://trac.webkit.org/changeset/150543) Fix crash when closing a page that's trying to access session storage
    - [149680](http://trac.webkit.org/changeset/149680) Each local storage database should know its origin
    - [148716](http://trac.webkit.org/changeset/148716) Dispatch local storage events
    - [148695](http://trac.webkit.org/changeset/148695) Differentiate between creating local storage maps and session storage maps

### Application Cache
- iOS 9
    - [173419](http://trac.webkit.org/changeset/173419) Application Cache Storage: failed to execute statement "DELETE FROM CacheGroups" error "no such table: CacheGroups".
- iOS 8
    - [169208](http://trac.webkit.org/changeset/169208) [iOS][WK2] Application cache is broken
    - [166847](http://trac.webkit.org/changeset/166847) REGRESSION (NetworkProcess): Subresources fail to load from AppCache
    - [166844](http://trac.webkit.org/changeset/166844) REGRESSION (r163914): Application cache cannot be used in main frame
    - [162789](http://trac.webkit.org/changeset/162789) Remove more unnecessary #if PLATFORM(IOS)s in ApplicationCacheStorage.cpp
    - [161665](http://trac.webkit.org/changeset/161665) Possible crash in ApplicationCache::removeResource.
    - [158450](http://trac.webkit.org/changeset/158450) Expose setApplicationCacheOriginQuota via window.internals
- iOS 7
    - [151099](http://trac.webkit.org/changeset/151099) Webkit crashes while loading content from Application Cache.
    - [149733](http://trac.webkit.org/changeset/149733) Crash when loading link to audio file. Do not access a null pointer frame.


