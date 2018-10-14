A [constant pain point](https://github.com/arcadia-unity/Arcadia/issues/200) in Arcadia has been how slow loading Clojure namespaces is. Users have reported a best case of around nine seconds and a worst case of around 30 seconds. The problem is exacerbated in Unity, where the virtual machine is reset every time the user plays their game or edits a C# file, incurring the startup time on multiple occasions during a single development session.

The worst case times are usually due to booting without having AOT compiled any Clojure or Arcadia namespaces, and includes the cost of reading, parsing, analyzing, and compiling every `.clj` file. This optimization focuses on improving the best case start up where all Clojure and Arcadia namespaces are already AOT compiled.

The slowdown is a result of a few things. For one, Clojure is a completely dynamic language and namespaces are not sets of static definitions that can be loaded directly by the VM like a C# namespace, but rather processes that needs to run to completion. These processes manifest in the bytecode primarily as an `Initialize` method for each namespace, with each expression in the namespace compiled into the `Initialize` method's body. For namespaces with many expressions, this method can become very large. The Mono VM must JIT compile every method to native code before it can execute it, and we've observed the time to JIT compile Clojure namespace initialization methods dominating our startups.

In many environments this JIT step can be skipped by compiling to native code ahead of time, but this is not an option in Unity3D, so these optimizations are designed to minimize our JIT costs. Three optimizations work together to achieve this.

## Avoid Static Constant Optimization

By default, ClojureCLR will move every constant expression into a field that is statically initialized. This avoids interning vars or keywords every time a function is invoked. This optimization does not make sense for the top level of a namespace, as that code will only ever be run once, and the resulting static initializer method for all the constant values at the top level of a namespace can be large enough to slow down the JIT. We introduce the dynamic var `clojure.lang.Compiler.RegisterConstants` that is `true `by default but can be bound to `false` to prevent this optimization from running. We bind it to `false` when compiling namespaces.

## Load Clojure Metadata Lazily

A significant portion of namespace initialization code is the construction of Clojure metadata hashmaps (with documentation strings, argument lists etc.) and their assignment to vars. This is wasteful as almost none of this information is used by the runtime. In the common case where the metadata hashmap is constant, we can move its construction out of the namespace initialization logic and into its own type to be loaded lazily in when requested. We store the construction bytecode in the type initializer of 

Three elements of Clojure metadata are actually used by the runtime and receive special treatment: `:dynamic`, `:macro`, and `:private`. Our optimization implements these as instance fields on the Var class, so accessing them does not need to construct and load the whole Clojure metadata hashmap.

## Initialize Namespaces From CLR Metadata

With constants and metadata out of the namespace initialization method, what remains in the `Initialize` method is the compilation of every top level expression in the namespace. This optimization considers them in two categories: `defn`s with constant metadata and everything else. `defn`s with constant metadata receive special treatment because their initialization is identical everywhere and does not require any per-expression JIT compilation. 