a.k.a. **core.typed**

### Typed Clojure offers optional typing; Lux offers full static typing:

Clojure is a dynamically typed language, and no project is ever going to change that.

The best that Typed Clojure can offer is a means for some individual programmers to annotate their own libraries with types, and sort-of monkey-patch foreign libraries (including Clojure's own libraries) with types, in case they're missing typing information.

Unfortunately, this poses some issues.

One is that Clojure wasn't designed with types in mind, which means some of its functions, macros and other constructs don't play well with attempts to type them.

Typed Clojure, for instance, does not have a complete story when it comes to typing Clojure's libraries, with many functions missing annotations: https://github.com/clojure/core.typed/wiki/clojure.core-Annotations

Not only that, but because the typing is optional, and most Clojure programmers are fine with using dynamic types, the ecosystem is very dependent on the whims and needs of library providers, which often don't match the needs of library users who want types.

This forces library users to provide the types for the libraries they're consuming, instead of being able to just expect the types to be present (a practice that gets old rather quickly).

Community participation to expand the usage of **core.typed** is necessary, but lacking:

* https://github.com/clojure/core.typed/wiki/Low-Hanging-Fruit

* https://github.com/clojure/core.typed/wiki/Typed-Libraries

In contrast, Lux's type-system is a part of the language, and not subject to the whims of users.

There is an implicit contract between library providers and library consumers, that types will be present and that code will conform to the type, and won't deviate from expected behavior.

All Lux libraries are typed.

The type-system is a fundamental component of the compiler.

Types are even available to macros for the purpose of meta-programming.

In short, _the type-system is not a hack_.

### Typed Clojure offers bounded subtyping; Lux offers no subtyping:

https://github.com/clojure/core.typed/wiki/Accurate-downcasting

### Typed Clojure has kinds; Lux doesn't:

https://github.com/clojure/core.typed/wiki/User-Guide#higher-kinded-variables

### Typed Clojure doesn't integrate well with language; Lux's type-system is part of the language:

https://github.com/clojure/core.typed/wiki/Primitives

https://github.com/clojure/core.typed/wiki/User-Guide#functions

https://github.com/clojure/core.typed/wiki/User-Guide#datatypes-and-protocols

https://github.com/clojure/core.typed/wiki/User-Guide#typed-wrapper-macros