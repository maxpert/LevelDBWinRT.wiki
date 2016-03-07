# WriteOptions

``WriteOptions`` object is used to control the granularity of how a write is performed. Right now it has just one Property:

* ``Sync`` a boolean indicating if the changes should be flushed to disk immediately.

# ReadOptions

``ReadOptions`` object is used to control the granularity of read operations, this gives you access to attributes like ``Snapshot`` and ``FillCache``

* ``Snapshot`` indicates reader to use a particular database state snapshot while doing reads. This allows you to have a frozen view of database.
* ``FillCache`` instructs read operation to use cache the results; the cache size depends on ``Options.CacheBlockSize`` used when opening database. *Note that the cache holds uncompressed data, and therefore it should be sized according to application level data sizes, without any reduction from compression.*

