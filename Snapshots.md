Snapshots provide consistent read-only views for all the read operations. Each read operation takes ``ReadOptions`` as a parameter which contains ``Snapshot`` property, if the property is a valid non-NULL snapshot then the read operates on the give version of the DB state. If ``Snapshot`` property is NULL (default value), the read will operate on an implicit snapshot of the current state. You can use ``DB.GetSnapshot()`` as described in example below.

```c#
                using (var snapshot = db.GetSnapshot())
                using (var itr = db.NewIterator(new ReadOptions { Snapshot = snapshot }))
                {
                    ...
                }
```

> **NOTE**: Just like DB object a Snapshot must be cleaned up once you are done using it. *This allows the implementation to get rid of state that was being maintained just to support reading as of that snapshot*. v1.18+ of library achieves this by making ``Snapshot`` object disposable. For previous versions use ``db.ReleaseSnapshot(snapshot)`` to release a snapshot.