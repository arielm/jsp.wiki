###Modern rooting and garbage collection

Rooting and GC are by far the most complex topics to understand and master. The task is highly complicated by the lack of up-to-date and consistent information, as reflected in the following links:

- [Generational Garbage Collection in Firefox](https://hacks.mozilla.org/2014/09/generational-garbage-collection-in-firefox)
  - Pros: relatively recent and focusing on *generational GC*.
  - Cons: lets you think that *generational GC* is only a matter of performance.
- [GC Rooting Guide](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/GC_Rooting_Guide)
  - Pros: relatively recent and focusing on *generational GC*.
  - Cons: not practical enough regarding how to use the `Heap<T>` construct (necessary for implementing *heap rooting*.)
  - **Pitfalls**: lets you think that the `PersistentRooted<T>` construct is helpful.
- [Exact Stack Rooting](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Internals/GC/Exact_Stack_Rooting)
  - Pros: relatively recent and focusing on *generational GC*.
  - Cons: does not provide any hint regarding how to implement *heap rooting*.
  - **Pitfalls**: lets you think that the `IsPoisonedPtr()` function (critical for testing and understanding) is working as intended.
- [SpiderMonkey Garbage Collector Handle API](https://wiki.mozilla.org/Sfink/Draft_-_GC_Pointer_Handling)
  - Pros: insightful and focusing on *generational GC*.
  - Cons: relatively old, and does everything possible to discourage you even thinking of implementing *heap rooting*.
  - **Pitfalls**: mentions outdated and over-complicated constructs (e.g. `HeapPtr<T>` or `RelocatablePtr<T>`) instead of putting you on tracks (cf the *modern* `Heap<T>` construct.)
- [Garbage collection](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Internals/Garbage_collection)
  - Pros: helps to assemble the parts of the puzzle.
  - Cons: absolutely outdated and inconsistent.
  - **Pitfalls**: focuses on concepts related to *incremental GC*.

More (up-to-date and consistent) information can be found in the code itself:
  - [Overview of the rooting API](https://github.com/mozilla/gecko-dev/blob/esr31/js/public/RootingAPI.h#L21-100)
  - [`Heap<T>`](https://github.com/mozilla/gecko-dev/blob/esr31/js/public/RootingAPI.h#L169-187)
  - [`Persistent<T>`](https://github.com/mozilla/gecko-dev/blob/esr31/js/public/RootingAPI.h#L1129-1138)
