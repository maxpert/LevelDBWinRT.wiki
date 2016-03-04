# Design Philosophy 

 LevelDBWinRT is supposed to do **nothing extra** other than giving you direct interface to LevelDB. This means:

* No locking for multi-threading
* No async/await implementation for tasks out of the block
* Calling thread is blocked on method calls.

It's up-to programmer to implement appropriate locking and Task scheduling.

# No Async task methods

 One can really implement simple extension methods on DB class to have methods like GetAsync. It's not implemented in library out of the box; keep in mind it's a bare-bone wrapper. It's not trying to do anything extra at all! 