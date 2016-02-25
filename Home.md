# LevelDB Windows Runtime Component

 This project aims to enable usage of LevelDB on Windows Phone 8.1+, Windows 8.1+ platforms, Windows 10 UWP. LevelDB stores keys and values in arbitrary byte arrays, and data is sorted by key. It supports batching writes, forward and backward iteration, and compression of the data via Google's Snappy compression library.

LevelDB is a fast key-value storage library written at Google that provides an ordered mapping from string keys to string values.
LevelDB Authors: Sanjay Ghemawat (sanjay@google.com) and Jeff Dean (jeff@google.com)

# Is it production ready?

 Yes! It is production ready.

# Where to download?

 You can download the extension from Visual Studio by going to Tools > Extensions/Updates or directly by going (here)[https://visualstudiogallery.msdn.microsoft.com/4466a14f-49d7-4440-91e0-dd82d29d683a]. 

# Features
  * Keys and values can be arbitrary byte arrays (Slice.FromArray)
  * Data is stored and sorted by key.
  * Callers can provide custom comparison function to override the sort order (Not implemented yet).
  * Basic Get(key)/Put(key, value)/Delete(key) support.
  * Atomic batch operations can make multiple changes.
  * Users can create transient snapshot to get a consistent view of data.
  * Iterator support, with forward and backward iteration.
  * Basic wrappers for WriteOptions, ReadOptions, Options.
  * Builtin compression support with Snappy.
  * Custom comparator support (experimental).
  * ARM, x86, and x64 architecture support.

# Further reading

  * [Getting Started](https://github.com/maxpert/LevelDBWinRT/wiki/Getting-Started)