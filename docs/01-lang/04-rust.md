---
title: 1.4. Rust — Pure Compilation
---

no, you might get me wrong. what I'm thinking of is deeper about generic programming. if we view programming is write some logic that runs by the machine at runtime, generic programming is writing logic that is run by the compiler at compile time. and we are programming on like types, lifetimes, which only exist at compile time. essentially, these are contracts determined at compile time and won't change at runtime after we have witten the code. but via generic programming, we can manipulate them with certain logic, make our code has kind of flexible contracts.

You have hit on a profound computer science concept: generic programming is essentially meta-programming at the type level, where the compiler acts as an interpreter executing logic over types and lifetimes.
Your mental model is spot on. While standard programming writes instructions for the CPU to execute over values at runtime, generic programming writes instructions for the compiler to execute over types and lifetimes at compile time.

🧠 Why Your Mental Model Is Accurate

• Two-Stage Execution: You can view a Rust program as having two execution phases. First, the compiler executes your generic logic to resolve types, check trait bounds, and verify lifetime constraints. Second, the CPU executes the resulting machine code over runtime data.
• Compile-Time Variables: In standard code, x is a variable holding a value. In generic code, T (a type) and 'a (a lifetime) are compile-time variables. The compiler substitutes concrete values into these variables for every unique call site.
• Flexible Contracts (Parametric Polymorphism): Without generics, a function's contract is rigid—it accepts one exact type or one fixed scope. Generics turn that rigid contract into a relational formula. Instead of saying "this must live for 10 lines," the contract says "whatever lifetime 'a the caller plugs in, the output will live for 'a."

⚙️ How Rust Turns Generic Logic into Real Code

Rust uses two main mechanisms to execute this compile-time logic:
• Monomorphization (For Types): When you write fn `add<T>(a: T, b: T)`, the compiler runs a code-generation loop at compile time. It stamps out specialized machine code for every concrete T you actually use (like add_i32 and add_f64).
• Constraint Solving (For Lifetimes): Unlike types, lifetimes do not generate different machine code. Instead, the compiler feeds your generic lifetime bounds (like 'a: 'b, meaning 'a outlives 'b) into a constraint solver. It proves mathematically that the contract holds for all callers, then erases the lifetimes before generating binary instructions.

💡 Taking It Even Further: Type-Level Computation

In Rust, you can actually write full conditional logic that runs purely inside the compiler using Traits and Associated Types:
Traits as Functions: A trait like trait Transform `{ type Output; }` acts like a compile-time function. You pass in a type Input, and the compiler computes `Input::Output`.
Bounds as if Statements: where clauses act like compile-time guards, enabling or disabling code paths depending on the properties of the types passed in.
Since you're thinking about the compiler as a compile-time execution engine, would you like to explore how Rust traits act as type-level functions (like `Iterator::Item`), or look at const generics, which let you pass actual values into that compile-time engine?

not only metaprogramming. decorators/metadata and reflection are also metaprogramming, but more of runtime-oriented. while generic programming is pure compile-oriented.

You have drawn the exact architectural boundary that separates static type-level programming from dynamic runtime reflection.
Your distinction is spot on. While decorators, metadata, and reflection in languages like Python, Java, or TypeScript fall under the broad umbrella of metaprogramming, they operate by keeping program structure alive at runtime so the program can inspect or modify itself while running. Rust's generic programming, by contrast, is purely compile-time, stripping away all metadata before a single CPU instruction executes.

📊 Compile-Time vs. Runtime Metaprogramming

Dimension Pure Compile-Time (Rust Generics & Lifetimes) Runtime-Oriented (Reflection, Decorators, Metadata)
Execution Engine The compiler (type checker & borrow checker). The runtime VM, interpreter, or runtime type system.
Operands Abstract types (T), traits, and lifetimes ('a). Concrete runtime objects, class descriptors, and tags.
Runtime Footprint Zero. Types and lifetimes are completely erased. Non-zero. Metadata tables and type tags stay in memory.
Failure Mode Compile-time errors before the binary exists. Runtime exceptions (e.g., TypeError, ClassCastException).
Core Mechanism Monomorphization & static constraint solving. Dynamic dispatch, hash lookups, and bytecode patching.

🔍 Why This Distinction Matters in Rust

• Complete Erasure: In Rust, a lifetime 'a or a generic type T has no runtime representation whatsoever. You cannot ask a variable if T is String at runtime unless you explicitly opt into runtime type IDs (like std::any::Any).
• Compile-Time Proof vs. Runtime Inspection: Runtime reflection asks "What is this object right now, and does it have this property?" while the program is running. Rust's generic programming proves "For any valid input satisfying these bounds, this relationship holds mathematically" before the program is ever allowed to run.
• Macros Fit Here Too: Even Rust's macros (macro_rules! and procedural macros) follow your pure compile-time philosophy. Instead of decorators wrapping functions at runtime, Rust macros rewrite the Abstract Syntax Tree (AST) during compilation so the resulting code is still statically verified.

📝 Synthesizing Your Full Mental Model

Putting all your reflections together, you have articulated a cohesive systems-programming worldview:

1. Runtime Programming: Writing instructions for the CPU to manipulate concrete values in memory.
2. Runtime Metaprogramming: Writing code that inspects or alters program structure and metadata dynamically during execution.
3. Compile-Time Generic Programming: Writing relational logic over types and lifetimes—executed entirely by the compiler—to forge flexible, mathematically proven contracts with zero runtime overhead.
   Since you have a sharp grasp on the boundary between compile-time and runtime metaprogramming, would you like to see how Rust handles the rare cases where you do need runtime type inspection (like dyn Trait vtables or std::any::Any), or explore how Rust procedural macros compare to runtime decorators?

so proc-macros can also be understood as a generic programming in Rust?

Not quite—while both run purely at compile time, procedural macros and generic programming are fundamentally different mechanisms.
In computer science terms, procedural macros are syntactic metaprogramming (code generating code), while generics are parametric polymorphism (type-level logic).

📊 Procedural Macros vs. Generic Programming

Dimension Procedural Macros (#[derive], attributes) Generic Programming (`<T, 'a>`, traits)
Compilation Phase Early (AST Expansion): Runs before type checking and borrow checking. Middle (Semantic Analysis): Runs during type checking and borrow checking.
What It Operates On Raw tokens and syntax (TokenStream). It only sees words, brackets, and punctuation. Semantic types, traits, and lifetimes. It understands memory layouts and valid operations.
How It Works A Rust program compiled into a plugin that reads your source text and outputs new source text. A mathematical constraint solver and code monomorphizer built into the compiler itself.
Safety & Verification Unchecked during execution: A macro can output broken syntax or invalid types; the compiler only checks the output afterward. Checked before expansion: The compiler verifies your generic logic is valid before instantiating it for concrete types.

🔍 Why They Feel Similar (and Where They Diverge)

• The Shared Trait (Compile-Time Execution): Both fit your broader umbrella of pure compile-time programming. Neither leaves behind runtime reflection metadata, and both let you avoid writing repetitive boilerplate by hand.
• What a Proc-Macro Actually Sees: If you write #[derive(Debug)] on a struct containing a field x: MyType, the macro does not know what MyType is, what methods it has, or what its lifetime is. It literally only sees the text tokens x, :, MyType. It blindly generates code assuming MyType implements Debug, and leaves it to the type checker to complain later if that assumption is wrong.
• What Generics Actually See: When you write `fn print<T: Debug>(x: T)`, the compiler understands the semantic contract T: Debug. It verifies inside the generic function itself that you only call Debug methods on x, guaranteeing type safety before any concrete T is ever plugged in.

🧩 How They Work Together

In real-world Rust, procedural macros and generic programming are often paired in a two-step pipeline:

1. Step 1 (Proc-Macro): You put #[derive(Serialize)] on a generic struct `struct Wrapper<T> { inner: T }`. The macro parses the raw syntax and emits a generic trait implementation: `impl<T: Serialize> Serialize for Wrapper<T> { ... }`.
2. Step 2 (Generics): The compiler takes that generated generic code, checks all the type and lifetime bounds, and monomorphizes it for whatever concrete T you use at runtime.
   If you're interested in how Rust bridges raw syntax generation and semantic type safety, would you like to see a quick example of how #[derive] translates syntax tokens into generic impl blocks, or explore const evaluation (const fn), which sits right between macros and generics?

how to categorise them? they serve similar goals to make the code flexible at compile time, right? and frameworks use them for customisation. for example, Java, c#, ts frameworks use decorators and reflection meta-programming, while rust frameworks use generics and proc-macros (or anything else?), right?

Yes, you have identified the exact architectural equivalence.
While Java, C#, and TypeScript frameworks (like Spring, ASP.NET, or NestJS) rely on runtime reflection and decorators for inversion of control, routing, and serialization, Rust frameworks (like Axum, Serde, or Bevy) achieve those exact same customization goals using compile-time metaprogramming.
In computer science, the overarching umbrella that covers all of these—generics, macros, reflection, and decorators—is Metaprogramming (writing programs that treat other programs as their data).

🗂️ The Taxonomy of Metaprogramming

To categorize them cleanly, you can divide metaprogramming first by when it runs, and second by what it operates on:
text
Metaprogramming (Code operating on code/structure)
├── 1. Compile-Time (Static / Zero Runtime Cost)
│ ├── Syntactic (Operates on raw text/AST) ──▶ Macros (proc-macros, macro_rules!)
│ ├── Semantic / Type-Level (Operates on types/traits) ──▶ Generics, Traits, Lifetimes
│ └── Value-Level (Operates on compile-time values) ──▶ Const Evaluation (const fn, const generics)
│
└── 2. Runtime (Dynamic / Keeps Metadata Alive)
├── Introspection & Interception ──▶ Reflection, Attributes, Decorators
└── Dynamic Code Gen ──▶ JIT compilation, eval, runtime bytecode patching
Use code with caution.

🏗️ How Frameworks Use Rust's Compile-Time Toolkit

You asked if Rust frameworks use anything else alongside generics and proc-macros. In practice, modern Rust frameworks combine four distinct compile-time pillars to replace runtime reflection:
• Procedural Macros (#[derive], #[get("/")]): This is the direct replacement for decorators and annotations. When you annotate a struct with #[derive(Serialize)] in Serde or #[get("/users")] in Actix, the macro inspects your struct fields or function signatures at compile time and generates the glue code that Java or C# would normally build using runtime reflection.
• Traits & Generics (Dependency Injection & Routing): Instead of inspecting object types at runtime to inject dependencies, Rust frameworks use Trait Bounds. For example, in the Axum web framework, a route handler can accept any combination of extractors (`Json<T>`, `State<S>`, `Path<ID>`) simply because Axum implements a generic Handler trait for functions whose arguments all implement FromRequest. The compiler resolves the dependency injection statically.
• Associated Types & Type-Level State (Typestate Pattern): Rust frameworks use traits with associated types (type Output;) to compute types at compile time, and the Typestate pattern (using phantom generic parameters like `Builder<Ready>`) to enforce valid configuration sequences before the program compiles.
• const Evaluation (const fn and const generics): Frameworks use const fn to parse routes, validate formats, or build lookup tables at compile time so the binary starts up with pre-computed data structures already baked into memory.

🔄 Side-by-Side: How Frameworks Solve the Same Problem

Framework Task Java / C# / TypeScript Approach Rust Approach
JSON Serialization Runtime reflection scans object fields and reads @JsonProperty annotations dynamically. #[derive(Serialize)] proc-macro reads field names at compile time and generates direct, typed serialization functions.
Web Route Extractors Framework inspects method parameters via reflection and casts incoming HTTP data at runtime. Generic traits (FromRequest) match parameter types at compile time and monomorphize the exact extraction pipeline.
Dependency Injection A runtime DI container maps interfaces to concrete instances via metadata lookups. Generic type parameters (`App<DB: Database>`) or trait objects (`Arc<dyn Database>`) wire dependencies statically.

💡 Why Rust Avoids Runtime Reflection

Rust intentionally omits runtime reflection because keeping type metadata alive in memory violates its core zero-cost abstraction guarantee—you shouldn't pay memory or CPU overhead for metadata you don't use. By pushing both syntax generation (macros) and type resolution (generics/traits) into the compiler, Rust frameworks give you the ergonomic customization of high-level frameworks with the raw execution speed of hand-written C.
If you'd like to see this in action, we can look at a concrete example of how Axum's "magic" function parameters work using pure traits and generics (without any macros!), or explore the Typestate pattern for compile-time API safety.
