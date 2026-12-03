# C-Safe: A Safety-Enhancement Proposal for the C Language

<p align="right">
  <a href="README.en.md"><img src="https://img.shields.io/badge/lang-English-blue?style=flat-square" alt="English"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/lang-%E4%B8%AD%E6%96%87-red?style=flat-square" alt="中文"></a>
</p>

> **Research direction:** Exploring the possibility of introducing memory-safety mechanisms into the C language
> **Document version:** Concept draft v0.1
> **Technical direction:** Preliminary exploration based on Clang/LLVM
> **Core idea:** Trying to introduce ownership, borrowing, lifetime and bounds checking while preserving, as far as possible, C's syntax, ABI and existing engineering ecosystem, in order to explore a feasible way of improving memory safety in C.
> **Project status:** Currently at an early concept and technology-research stage. No complete language specification or working compiler implementation exists yet. The technical route, implementation difficulty and feasibility all remain to be studied and validated. This project does not promise that all of the ideas described here can be realized.

---

## 1. Overview

### 1.1 Background

C offers high performance, low runtime overhead, close-to-hardware semantics, ABI stability and a mature ecosystem, which is why it remains important in embedded systems, operating systems, drivers, protocol stacks, DSP algorithms and basic software.

But C itself does not enforce checks for many common safety problems, for example:

- null pointer dereference;
- buffer out-of-bounds access;
- use-after-free;
- double free;
- memory leaks;
- dangling pointers;
- reads of uninitialized memory;
- incorrect pointer aliasing and lifetime management;
- unreleased resources;
- concurrent data races.

Rust prevents a large class of memory-safety problems at compile time through ownership, borrowing and lifetime mechanisms. But Rust differs noticeably from C in syntax, type system, engineering ecosystem and development practice, so directly migrating existing C projects is usually expensive.

This project therefore explores a different route:

**Keep C as the foundation, and add safety semantics plus compile-time analysis capability, so that C code can gradually approach Rust-like safety guarantees.**

### 1.2 Goals

The main goals of C-Safe are as follows:

| Goal | Description |
| --- | --- |
| Memory safety | Detect null pointers, out-of-bounds access, dangling pointers, use-after-free and similar problems at compile time wherever possible |
| Ownership management | Make clear who is responsible for releasing memory, avoiding double free and resource leaks |
| Borrow checking | Restrict unsafe pointer aliasing and mutable access |
| Lifetime checking | Avoid returning or storing references that are already invalid |
| C compatibility | Be compatible with existing C syntax, headers and calling conventions wherever possible |
| ABI compatibility | Keep the ABI unchanged as far as possible for ordinary C code that does not use safety extensions |
| Performance | Prefer static analysis and avoid unnecessary runtime overhead |
| Incremental migration | Allow legacy code and safety-enhanced code to coexist |
| Embedded support | Support MMIO, DMA, interrupts, volatile, bare-metal and RTOS scenarios |

### 1.3 Non-goals

C-Safe should not pursue the following goals in the first phase:

1. It does not require implementing the complete Rust type system at once.
2. It does not require all existing C code to become memory-safe automatically without modification.
3. It does not require prohibiting raw pointers completely.
4. It does not require all safety checks to be implemented through runtime mechanisms.
5. It does not promise that the safety of a whole program can still be proven when arbitrary external code, unannotated functions, DMA or hardware behavior are involved.

A safety guarantee holds only within the scope of the check rules actually enabled and the code boundaries involved.

---

## 2. Overall Design Principles

### 2.1 Dual-mode design

The initial idea is to provide two compilation modes.

| Mode | Description |
| --- | --- |
| Legacy C Mode | Traditional C semantics, compatible with existing code wherever possible |
| C-Safe Mode | Additional safety-semantic checks enabled on top of C syntax |

For example:

```bash
clang main.c -o main
```

means ordinary C mode.

```bash
clang -fsafe-c main.c -o main
```

means C-Safe checks are enabled.

The actual command-line option name can be adjusted during implementation.

### 2.2 Incremental safety

The initial inclination is not to require a whole project to switch to strict safety mode at once.

A more reasonable approach is:

1. Legacy code keeps traditional C semantics.
2. New code prefers the safety-enhanced semantics.
3. Legacy code is brought in gradually through function contracts, attributes or wrapper layers.
4. Parts that cannot be statically proven safe are explicitly marked as unsafe boundaries.
5. As the project migrates, the coverage of safety checks is expanded step by step.

### 2.3 Minimal changes to C's basic expression

The initial inclination is not to add many new keywords.

For example, developers should not be required from the start to use a completely different style of declaration:

```c
owned int *p;
borrowed int *q;
```

These may be considered as future syntax forms, but they are not standard C syntax.

A more conservative initial approach is to express safety contracts with Clang attributes or macros:

```c
#define CSAFE_OWNER \
    __attribute__((annotate("csafe_owner")))

#define CSAFE_BORROWED \
    __attribute__((annotate("csafe_borrowed")))

#define CSAFE_NONNULL \
    __attribute__((annotate("csafe_nonnull")))
```

Example:

```c
int *CSAFE_OWNER create_buffer(unsigned int size);

void process_buffer(
    int *CSAFE_BORROWED CSAFE_NONNULL buffer,
    unsigned int size
);
```

The above is only a design illustration. The actual attribute placement, type propagation and diagnostic rules need to be decided during the Clang AST design stage.

---

## 3. Safety Type Model

C-Safe does not need to replace C's pointer types immediately; it can first add an extra semantic classification to pointers.

The initial idea is to divide pointers into four main categories.

### 3.1 Raw Pointer

Traditional C pointers:

```c
int *p;
```

Characteristics:

- ownership is not expressed;
- lifetime is not expressed;
- pointer arithmetic is allowed;
- it can be stored in multiple variables;
- the type alone tells the compiler nothing about whether the target memory is valid.

Raw pointers are used for legacy code, hardware addresses, low-level interfaces and FFI.

In C-Safe mode, a raw pointer should be treated as a type with insufficient safety information. The compiler may allow it to exist, but give diagnostics for dangerous operations, or require them to be used inside an explicitly unsafe region.

### 3.2 Owned Pointer

An owned pointer means the current variable owns the responsibility for releasing the referenced resource.

Illustration:

```c
int *p = create_buffer(128);
```

Its semantics should include:

- the current variable is the owner of the resource;
- in principle a resource has exactly one owner;
- when the owner leaves its valid lifetime, the resource must be released or transferred;
- after ownership is transferred, the original variable must not access the resource any more;
- the same resource must not be released twice.

For example:

```c
int *p = create_buffer(128);

/* transfer ownership of the resource to q */
int *q = csafe_move(p);

/* p is now invalid and must not be dereferenced */
```

`csafe_move()` is a conceptual interface. It could later be designed as a compiler builtin, or realized through dedicated attributes and semantic rules.

### 3.3 Borrowed Pointer

A borrowed pointer only allows temporary access to a resource and carries no release responsibility.

Immutable borrow:

```c
void print_buffer(const int *buffer, unsigned int size);
```

Mutable borrow:

```c
void modify_buffer(int *buffer, unsigned int size);
```

The inclination is to adopt core rules close to Rust:

- multiple immutable borrows of the same resource may coexist;
- at most one mutable borrow of the same resource may exist within a borrow scope;
- while a mutable borrow exists, the resource must not be accessed through other aliases;
- a borrow must not outlive the owner of the resource;
- a borrower must not release the borrowed resource.

Note that C's `const` only means the object cannot be modified through an expression of that type; it is not equivalent to a Rust immutable borrow. C-Safe needs to establish its own borrow semantics, and cannot infer ownership and alias safety from `const` alone.

### 3.4 Shared Pointer

In some scenarios several modules genuinely need to hold a resource together.

For example:

- data objects shared by multiple tasks;
- reference-counted objects;
- network buffers;
- contexts held by asynchronous callbacks;
- device resources managed jointly by several modules.

A shared-ownership model could be provided:

```c
struct object *obj = csafe_shared_create();
struct object *obj2 = csafe_shared_clone(obj);
```

The initial idea is not to implement a complex shared-ownership system in the first phase. A reference-counting runtime library with an explicit interface could come first, clearly distinguished from ordinary raw pointers.

Shared ownership does not automatically imply thread safety. Whether the reference count itself is atomic, and whether the object contents may be modified concurrently, must be specified separately.

---

## 4. Ownership Semantics

### 4.1 Uniqueness of ownership

For owned resources there should be exactly one valid owner at any time.

Illustration:

```c
int *a = csafe_alloc(128);
int *b = csafe_move(a);
```

After the ownership transfer:

- `b` becomes the owner of the resource;
- `a` enters the Moved state;
- dereferencing, releasing or transferring `a` again should produce a compile error.

### 4.2 Ownership transfer

The initial idea is to provide an explicit transfer operation:

```c
int *csafe_move_ptr(int *ptr);
```

But an ordinary function call cannot naturally change the compiler state of the caller's variable. A real move operation is better implemented as compiler builtin semantics, for example:

```c
int *b = __csafe_move(a);
```

Here `__csafe_move` is only a design placeholder, not an existing Clang builtin.

### 4.3 Resource release

Resource release needs to work together with the ownership rules.

```c
int *buffer = csafe_alloc(128);

if (buffer == NULL) {
    return -1;
}

csafe_free(buffer);
```

In safety mode the compiler needs to check:

- whether a non-owned pointer is being released;
- whether a resource is released twice;
- whether a released resource is used afterwards;
- whether an owning variable leaves scope without releasing or transferring its resource;
- whether control-flow branches lead to inconsistent release states.

### 4.4 Resources beyond memory

The ownership model can be extended gradually to:

- memory managed by `malloc/free`;
- file descriptors;
- file handles;
- sockets;
- DMA buffers;
- locks;
- peripheral resources;
- RTOS task or queue handles.

It is worth considering a unified creation, transfer and release contract for resource types.

---

## 5. Borrowing and Lifetimes

### 5.1 Borrowing rules

The initial idea is to treat the following rules as the core of safety mode:

1. Multiple read-only borrows may coexist.
2. While a mutable borrow exists, no other borrow may access the same resource.
3. A borrow must not outlive the owner.
4. A borrower must not release the resource.
5. A borrow pointing to a local variable must not be returned.
6. A short-lived borrow must not be stored into a longer-lived object.

### 5.2 Lifetime example

Incorrect example:

```c
int *get_value(void)
{
    int value = 10;
    return &value;
}
```

After the function returns, the lifetime of `value` has ended and the returned pointer is dangling.

C-Safe should diagnose this at compile time.

Correct example:

```c
int get_value(void)
{
    int value = 10;
    return value;
}
```

Or the caller provides the storage:

```c
void get_value(int *output)
{
    *output = 10;
}
```

The second form still needs a parameter contract that makes clear the validity, writability and lifetime requirements of `output`.

### 5.3 Returned borrow relationships

The lifetime of a pointer returned by some functions depends on an input parameter.

For example:

```c
const char *find_name(const struct user *user);
```

The return value may point to a member inside `user`.

The compiler needs to know:

- which parameter the returned pointer depends on;
- the lifetime of the object the parameter points to;
- whether the return value may be written;
- whether the return value may be null.

The relationship can be expressed through attributes, conceptually for example:

```c
const char *find_name(
    const struct user *user
) __attribute__((annotate("csafe_return_borrowed_from:1")));
```

The concrete attribute format needs a unified design and must not be defined arbitrarily in different modules.

### 5.4 How borrowing checks might be implemented

The preliminary inclination is to use control-flow graphs (CFG) and data-flow analysis.

Within a function, it would track:

- pointer provenance;
- owner state;
- borrow state;
- lifetime range;
- pointer aliases;
- resource release state;
- states merged at control-flow joins.

Borrow checking should be conservative: if the compiler cannot prove an operation safe, it may warn or require explicitly entering an unsafe region, rather than assuming safety by default.

---

## 6. Bounds and Array Safety

### 6.1 Problem

Traditional C functions usually receive only a pointer and do not know its actual length:

```c
void copy_data(char *dst, const char *src, unsigned int size);
```

The compiler cannot tell from `dst` and `src` alone whether accesses are out of bounds.

### 6.2 Bounds contracts

The idea is to add a length relationship to pointers:

```c
void copy_data(
    char *dst,
    const char *src,
    unsigned int size
);
```

The design goal is to let the compiler understand:

- `dst` has at least `size` writable elements;
- `src` has at least `size` readable elements;
- accesses inside the function do not exceed the corresponding bounds.

A `counted_by`-like attribute could express this:

```c
struct packet {
    unsigned int length;
    unsigned char data[]
        __attribute__((annotate("csafe_counted_by:length")));
};
```

The above is a conceptual example. An actual implementation can refer to Checked C and related Clang bounds-safety designs, but must determine its own type rules, ABI strategy and diagnostic behavior.

### 6.3 Span types

An explicit pointer-plus-length type could be provided:

```c
struct csafe_span {
    void *data;
    unsigned int length;
};
```

Read-only version:

```c
struct csafe_const_span {
    const void *data;
    unsigned int length;
};
```

Usage example:

```c
void process(struct csafe_span buffer);
```

A span lets length information travel with the data, but it is a struct and may change the function ABI and calling convention. It therefore cannot silently replace all traditional C pointer parameters.

Suggestions:

- old interfaces keep using traditional pointers;
- new interfaces may use spans explicitly;
- safety checks are introduced gradually through contracts or wrapper layers;
- ABI changes need to be explicitly chosen by the interface designer.

---

## 7. Null Pointer and Initialization Safety

### 7.1 Null pointer attributes

The idea is to distinguish:

- Nonnull: guaranteed not to be null;
- Nullable: null allowed.

Illustration:

```c
int process(
    int *buffer __attribute__((annotate("csafe_nonnull")))
);
```

Or the attributes can be wrapped in unified macros.

### 7.2 Null pointer checks

For parameters marked Nonnull, the compiler should check:

- whether a null pointer may be passed at the call site;
- whether the function contains unnecessary or contradictory null checks;
- whether a return value violates the Nonnull contract;
- whether null state changes after assignment, conditional expressions and function calls.

For cases that cannot be determined statically, runtime checks can be inserted according to configuration.

### 7.3 Uninitialized variables

Safety mode should track variable initialization state.

For example:

```c
int value;
printf("%d\n", value);
```

should produce an uninitialized-read diagnostic.

The analysis needs to cover:

- ordinary local variables;
- struct members;
- array elements;
- conditional branches;
- loops;
- function return paths.

---

## 8. Unsafe Regions and Hardware Interfaces

C-Safe targets system software and embedded development, so it cannot simply forbid all low-level operations.

The following scenarios usually need special handling:

- MMIO registers;
- DMA buffers;
- interrupt service routines;
- `volatile` accesses;
- assembly code;
- hardware address mapping;
- interaction with external firmware or closed-source libraries;
- RTOS kernel interfaces;
- startup code and linker-script-related objects.

### 8.1 Unsafe region

The idea is to provide an explicit unsafe boundary:

```c
CSAFE_UNSAFE_BEGIN

/* MMIO, DMA, or other operations whose safety cannot be proven by ordinary static analysis */

CSAFE_UNSAFE_END
```

This is only a conceptual macro form. A better long-term solution would let the Clang AST recognize a real `unsafe` semantic region.

Unsafe does not mean "no checking": it means the developer takes on extra safety responsibility. The compiler can still perform ordinary warnings, type checking and available static analysis inside it.

### 8.2 MMIO

MMIO addresses are usually not ordinary heap memory and cannot be handled by an ordinary `malloc/free` ownership model.

For example:

```c
#define UART_BASE 0x40000000U

volatile unsigned int *uart_reg =
    (volatile unsigned int *)UART_BASE;
```

C-Safe should allow such addresses to be accessed through explicit hardware interfaces or unsafe boundaries.

### 8.3 DMA

A DMA buffer may be accessed by both the CPU and a peripheral.

The following must be made clear:

- whether the CPU currently has access rights;
- whether DMA is using the buffer;
- when the CPU may access the buffer again;
- whether cache-coherency operations have completed;
- how a DMA completion event ends the current borrow.

This kind of safety is not only a pointer-lifetime issue; it involves hardware state machines, cache coherency and concurrency synchronization, and must be modeled through dedicated APIs or contracts.

### 8.4 volatile and atomic

The two must not be conflated:

- `volatile` mainly constrains how the compiler optimizes specific accesses and is commonly used for MMIO;
- `atomic` provides atomicity for concurrent accesses and the corresponding memory-ordering semantics;
- `volatile` is not thread safety;
- `volatile` does not automatically eliminate data races.

C-Safe should follow C's atomic types and memory model, and add the necessary concurrency checks on top.

---

## 9. Concurrency Safety

The initial idea is to place concurrency safety in a later phase, not as the primary goal of the MVP.

In the future the following could be added:

- shared mutable state checks;
- lock-protection contracts;
- atomic variable access checks;
- cross-thread ownership transfer;
- paired lock acquire/release checks;
- access constraints between interrupt context and ordinary task context.

For example, an attribute could express that a struct member must only be accessed under a particular lock.

But a distinction must be drawn between:

1. memory safety;
2. data-race freedom;
3. deadlock freedom;
4. real-time and timing correctness.

These are different analysis goals, and passing one kind of check must not be described as "fully concurrency-safe".

---

## 10. ABI and Compatibility Strategy

### 10.1 Basic principle

**For ordinary C code that does not use C-Safe extensions, keep the original ABI as far as possible.**

The preliminary inclination is to adopt the following strategy:

| Feature | Initial implementation | ABI impact |
| --- | --- | --- |
| Nonnull | Compile-time attribute | Usually none |
| Borrowed | Compile-time semantic attribute | Usually none |
| Owned | Compile-time semantic attribute | Usually none |
| Lifetime relationships | Compile-time analysis | Usually none |
| Bounds contracts | Attributes or explicit span | Depends on implementation |
| Runtime bounds checks | Inserted check code | May affect performance, not necessarily the ABI |
| Shared ownership | Runtime library or explicit type | Depends on object layout and interface |
| Concurrency contracts | Compile-time attributes and analysis | Usually none |

### 10.2 What should not be promised

The following cannot all be guaranteed unconditionally at the same time:

- every ordinary C pointer keeps a completely unchanged ABI;
- every pointer carries accurate length information;
- every out-of-bounds access is found at compile time;
- any legacy code reaches Rust-level memory safety without modification.

The reason is that a traditional C pointer usually contains only an address, without object bounds, ownership or lifetime metadata.

If runtime checks are needed, extra metadata, shadow memory, wrapper types or explicit length parameters may be required. All of these involve performance, compatibility or migration costs.

C-Safe should therefore treat ABI compatibility as a layered goal rather than an unconditional promise.

---

## 11. Compiler Technical Route

### 11.1 Overall flow

The preliminary idea is to implement the safety-semantic checks in the Clang front end, with LLVM responsible for the subsequent IR optimization and code generation.

```text
                 C source code
                    |
                    v
             Clang Lexer / Parser
                    |
                    v
                 Clang AST
                    |
                    v
             C-Safe Semantic Layer
                    |
          +---------+----------+
          |         |          |
          v         v          v
      Ownership  Borrow    Lifetime
      Analyzer   Checker   Analyzer
          |         |          |
          +---------+----------+
                    |
                    v
             Bounds / Null /
           Resource / Init Check
                    |
                    v
             CFG + Dataflow
                    |
                    v
             Diagnostic Engine
                    |
                    v
                LLVM IR
                    |
                    v
          LLVM Optimization Passes
                    |
                    v
              Machine Code
```

### 11.2 Why start with the Clang front end

Ownership, borrowing and lifetimes are language-semantics problems.

The Clang front end already provides:

- lexical analysis;
- parsing;
- type checking;
- the AST;
- control-flow analysis infrastructure;
- a diagnostic system;
- an attribute system;
- the link to LLVM IR.

Adding C-Safe semantics at the Clang AST and Sema stage is therefore more appropriate than re-deriving ownership information at the LLVM IR stage.

LLVM IR is better suited to:

- necessary runtime checks;
- inserting check code;
- optimization;
- target-specific code generation.

### 11.3 Core modules

The idea is to split the work into the following modules:

| Module | Responsibility |
| --- | --- |
| CSafeAttribute | Parse and manage safety attributes |
| CSafeTypeChecker | Check safety types and conversions |
| OwnershipAnalyzer | Track resource ownership |
| BorrowChecker | Check borrowing and aliasing rules |
| LifetimeAnalyzer | Check object and reference lifetimes |
| BoundsAnalyzer | Check array and pointer access bounds |
| NullAnalyzer | Check null-pointer state |
| InitAnalyzer | Check uninitialized reads |
| ResourceAnalyzer | Check resource creation, transfer and release |
| UnsafeAnalyzer | Manage unsafe regions and boundaries |
| CSafeDiagnostics | Emit safety diagnostics |

### 11.4 Data-flow analysis

Ownership and borrow checking cannot rely on a single statement; the full control flow must be considered.

For example:

```c
int *p = csafe_alloc(16);

if (condition) {
    csafe_free(p);
}

/* whether p is still valid here depends on condition */
use_buffer(p);
```

The compiler needs to compute the state of `p` at the control-flow merge point.

A set of abstract states can be defined:

```text
Uninitialized
Valid
Moved
Freed
MaybeFreed
BorrowedReadOnly
BorrowedMutable
Unknown
```

State transitions are driven by assignment, function calls, release, ownership transfer and control-flow branches.

The first phase does not need complicated whole-program alias analysis. The analysis scope can be limited first, with conservative diagnostics for cases that cannot be determined.

### 11.5 Function contracts

Cross-function analysis needs function contracts.

For example:

```c
int *create_buffer(unsigned int size);
void destroy_buffer(int *buffer);
void process_buffer(int *buffer, unsigned int size);
```

The compiler needs to know:

- whether `create_buffer` returns an owned pointer;
- whether `destroy_buffer` consumes ownership;
- whether `process_buffer` takes a read-only or a mutable borrow;
- whether parameters may be null;
- what the valid length of the pointer is;
- whether the return value depends on an input parameter.

Attributes could express contracts first, and a unified contract specification could be formed gradually afterwards.

---

## 12. Relation to Existing Work

C-Safe does not start from scratch on all safety techniques. Existing projects offer design references worth studying.

### 12.1 Checked C

Checked C is a C safety-extension direction proposed by Microsoft Research, focusing on:

- bounds checking;
- improved pointer and array safety;
- compatibility with existing C code wherever possible;
- incremental migration;
- an implementation route based on Clang/LLVM.

It is very close to C-Safe's goal of "keep C, add safety semantics".

Checked C's type design, bounds expression, compatibility strategy and migration approach are worth studying closely.

Project resources:

- <https://github.com/microsoft/checkedc>
- <https://www.microsoft.com/en-us/research/project/checked-c/>

### 12.2 Clang Bounds Safety

The Clang community has design work on bounds safety, involving bounds annotations and runtime checks to strengthen C pointer safety.

Note that a design document does not mean all features are already usable in the current Clang release. The implementation status in the target Clang version needs to be verified before actual development.

Reference:

- <https://clang.llvm.org/docs/BoundsSafety.html>

### 12.3 Clang Static Analyzer

Clang Static Analyzer provides path-sensitive static analysis and can find several classes of program defects.

It can serve as an analysis foundation or a complementary tool for C-Safe, but it is not itself a language type system with ownership and borrow rules.

Reference:

- <https://clang.llvm.org/docs/ClangStaticAnalyzer.html>

### 12.4 Frama-C

Frama-C is a tool platform for C program analysis and formal verification, suitable for studying:

- program properties;
- preconditions and postconditions;
- memory access analysis;
- static analysis;
- formal verification.

Reference:

- <https://frama-c.com/>

### 12.5 Rust Borrow Checker / Polonius

Rust's ownership, borrowing and lifetime mechanisms are an important reference for C-Safe's borrow-checking design.

Polonius is a research and implementation project related to Rust borrow checking; it is useful for understanding borrow analysis based on facts and data-flow relations.

References:

- <https://github.com/rust-lang/polonius>
- <https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html>

---

## 13. Main Technical Difficulties

### 13.1 C pointer aliasing

C allows several pointers to point to the same memory region:

```c
int value = 10;

int *a = &value;
int *b = &value;
```

The compiler needs to determine:

- whether `a` and `b` point to the same object;
- whether overlapping accesses occur;
- whether one pointer is released;
- whether the other aliases remain accessible;
- whether a function call may store or modify the pointer.

This is one of the core difficulties in implementing Rust-style borrow checking.

### 13.2 Function pointers and callbacks

A callback may store a pointer into an external context, extending its lifetime beyond the current function.

For example:

```c
register_callback(callback, context);
```

The compiler needs to know:

- whether `context` is stored long-term;
- when the callback runs;
- who is responsible for releasing `context`;
- whether the callback may run concurrently.

In the first phase, such interfaces can be required to provide explicit contracts.

### 13.3 External libraries and FFI

Closed-source libraries, assembly functions and third-party libraries may provide no safety contract.

The preliminary inclination is to treat external functions without a safety contract as untrusted boundaries by default.

Trusted interfaces can be established gradually through wrapper functions, attributes and manual review.

### 13.4 setjmp / longjmp

`longjmp` can skip the normal function return path and break simple assumptions about scope-based resource cleanup.

Its relationship to ownership, automatic resource release and lifetime checking needs to be made clear. In the first phase it can be restricted to unsafe regions, or uses involving safety-relevant resources can be diagnosed directly.

### 13.5 DMA and hardware concurrency

DMA may access memory without the CPU knowing. Ordinary C control-flow analysis alone cannot fully capture hardware access state.

Modeling needs to be supplemented through driver APIs, DMA lifetime contracts and platform-specific rules.

---

## 14. Proposed Project Layout

Adopting a relatively simple directory structure at the start is reasonable:

```text
C-Safe/
├── README.md
├── LICENSE
├── docs/
│   ├── specification/
│   │   ├── overview.md
│   │   ├── type-system.md
│   │   ├── ownership.md
│   │   ├── borrowing.md
│   │   ├── lifetime.md
│   │   ├── bounds-safety.md
│   │   ├── unsafe.md
│   │   └── abi-compatibility.md
│   ├── architecture/
│   │   ├── compiler-architecture.md
│   │   └── dataflow-analysis.md
│   └── roadmap.md
├── compiler/
│   └── clang/
│       └── csafe/
│           ├── CSafeAttribute.cpp
│           ├── CSafeTypeChecker.cpp
│           ├── OwnershipAnalyzer.cpp
│           ├── BorrowChecker.cpp
│           ├── LifetimeAnalyzer.cpp
│           ├── BoundsAnalyzer.cpp
│           └── CSafeDiagnostics.cpp
├── runtime/
│   ├── include/
│   └── src/
├── include/
│   └── csafe/
│       ├── csafe.h
│       ├── ownership.h
│       ├── span.h
│       └── resource.h
├── examples/
│   ├── basic/
│   ├── ownership/
│   ├── bounds/
│   └── embedded/
└── tests/
    ├── syntax/
    ├── ownership/
    ├── borrowing/
    ├── lifetime/
    ├── bounds/
    └── diagnostics/
```

The actual code layout should follow the engineering conventions of the chosen LLVM/Clang version; large-scale moving or copying of source code is not advisable before the Clang build system is understood.

---

## 15. Phased Exploration Roadmap

### Phase 1: Clang integration and basic safety checks

Goal: make C-Safe a Clang extension prototype that actually works.

Tasks:

1. Choose the LLVM/Clang version.
2. Complete an LLVM/Clang source build.
3. Add a `-fsafe-c` compile option.
4. Implement parsing of basic safety attributes.
5. Implement Nonnull checking.
6. Implement basic bounds contracts.
7. Implement basic uninitialized-read diagnostics.
8. Establish a test framework and a diagnostic format.

Acceptance criteria:

- ordinary C programs compile normally;
- C-Safe attributes are recognized;
- clear null-pointer and bounds errors produce diagnostics;
- with safety mode disabled, existing compilation behavior stays as unchanged as possible.

### Phase 2: Basic ownership analysis

Goal: track resource ownership in local variables and simple functions.

Tasks:

1. Define the Owned resource contract;
2. recognize resource creation;
3. recognize resource release;
4. check double free;
5. check use-after-free;
6. check resource leaks along simple paths;
7. implement explicit ownership transfer.

Acceptance criteria:

- simple double-free cases are found;
- simple use-after-free cases are found;
- explicit ownership transfers are recognized;
- some simple resource leaks are found.

### Phase 3: Borrowing and lifetimes

Goal: extend from local ownership analysis to borrowing and reference validity.

Tasks:

1. Establish borrow states;
2. check multiple read-only borrows;
3. check mutable-borrow conflicts;
4. check borrows that outlive the owner;
5. check returning the address of a local variable;
6. support parameter and return-value contracts;
7. build a CFG data-flow state merging mechanism.

Acceptance criteria:

- typical dangling pointers are found;
- simple mutable-alias conflicts are found;
- common returned-borrow relationships are checked.

### Phase 4: Cross-function and engineering-level analysis

Goal: let safety checks cover module interfaces in real projects.

Tasks:

1. Standardize function contracts;
2. propagate safety attributes through headers;
3. cross-translation-unit contracts;
4. external functions and FFI boundaries;
5. diagnostic suppression and whitelist mechanisms;
6. compile databases and project-level analysis;
7. performance evaluation and false-positive control.

### Phase 5: Embedded extensions

Goal: adapt to MCU, Linux driver, RTOS and DSP projects.

Tasks:

1. MMIO access model;
2. DMA buffer lifetimes;
3. interrupt-context constraints;
4. volatile and atomic rules;
5. RTOS resource-management contracts;
6. bare-metal runtime support;
7. compatibility verification for common compiler extensions and linking methods.

### Phase 6: Concurrency safety and advanced features

Tasks:

1. lock-protection contracts;
2. shared-state checks;
3. cross-thread ownership transfer;
4. atomic access checks;
5. more precise alias analysis;
6. advanced resource type system;
7. optional runtime checks and safety-level configuration.

---

## 16. Proposed MVP 1.0 Scope

Do not try to build a complete Rust-style borrow checker from the start. The first release should focus on safety capabilities that are verifiable, testable and practically deployable.

The preliminary idea is that MVP 1.0 contains only:

| Feature | Priority | Notes |
| --- | --- | --- |
| Clang build and integration | P0 | Set up a reproducible build environment |
| `-fsafe-c` | P0 | Enable safety mode |
| Safety attribute parsing | P0 | Build the foundation for contract expression |
| Nonnull checking | P0 | Find clear null-pointer risks |
| Basic bounds checking | P0 | Use length contracts to check accesses |
| Simple ownership states | P1 | States such as Valid, Moved, Freed |
| Double-free checking | P1 | Detect repeated release |
| Use-after-free checking | P1 | Detect use after release |
| Simple resource-leak checking | P1 | Check part of the control-flow paths |
| Basic diagnostic tests | P0 | Establish a regression test system |
| Full borrow checking | P2 | Later phase |
| Whole-program lifetime proof | P2 | Later phase |
| Concurrency safety | P3 | Later phase |

### Explicit boundaries of the MVP

The first release should not claim:

- to prove that an arbitrary C program contains no memory errors;
- to fully analyze arbitrary pointer aliasing;
- to understand arbitrary third-party libraries automatically;
- to automatically prove DMA or hardware accesses safe;
- to keep zero runtime overhead in all situations.

The coverage, known limitations and false-positive behavior of every rule should be published explicitly.

---

## 17. Testing Approach

Every safety rule should come with both positive and negative tests.

For example, ownership checking should at least cover:

| Test scenario | Expected result |
| --- | --- |
| Create and release normally | Pass |
| Release the same resource twice | Error |
| Access after release | Error |
| Access the original variable after ownership transfer | Error |
| Release by the new owner after transfer | Pass |
| Only some branches release the resource | Diagnostic based on control-flow state |
| Release through a borrowed pointer | Error |
| Legal read-only borrow | Pass |
| Modify through an alias during a mutable borrow | Error |

Tests should run automatically; integrating with the LLVM/Clang lit test infrastructure is worth considering.

Every diagnostic should be validated for:

- whether a diagnostic is produced;
- whether the severity level is correct;
- whether the source location is accurate;
- whether the message is understandable;
- whether unwanted false positives appear.

---

## 18. Safety Levels (Proposed)

To avoid the misconception that "turning on safety mode means absolute safety", safety configuration could be graded.

| Level | Name | Goal |
| --- | --- | --- |
| Level 0 | Legacy | Traditional C compilation behavior |
| Level 1 | Checked | Basic checks for null pointers, bounds and initialization |
| Level 2 | Ownership | Adds ownership and resource-lifetime analysis |
| Level 3 | Borrowed | Adds borrowing and lifetime checks |
| Level 4 | Strict | Stricter constraints on untrusted boundaries, raw pointers and unsafe operations |

Level names and concrete rules need to be unified when the specification is later formed.

A safety level is not a simple quality score. Each level needs to make clear:

- which checks are enabled;
- which operations are rejected;
- which problems can only be found at runtime;
- which external boundaries lie outside the scope of the proof.

---

## 19. Initial Design Positions

At the current research stage, the following directions are the ones we lean towards first (all are preliminary positions pending validation, not settled conclusions):

1. **Safety mode is opt-in.** Ordinary C code should not suddenly be subject to strict borrow rules.
2. **Clang attributes carry contracts in the early stage.** No large number of new keywords for now.
3. **Ownership and borrowing are primarily compile-time semantics.** Do not introduce a complex runtime object model at the start.
4. **Raw pointers continue to exist.** But in safety mode their lack of safety information should be made explicit.
5. **External functions are untrusted boundaries by default.** They are brought in gradually through contracts and wrapper layers.
6. **ABI compatibility is handled in layers.** Attributes usually do not change the ABI, while types such as an explicit span may.
7. **Embedded hardware operations use explicit unsafe boundaries.** MMIO, DMA and interrupts need dedicated modeling.
8. **MVP first, full borrow checking later.** Every feature should have tests, clear boundaries and reproducible results.

---

## 20. Summary

The core idea of C-Safe is not to reinvent a language completely different from C, but to add a checkable set of safety semantics on top of C.

It wants to keep C's main advantages:

- closeness to hardware;
- high performance;
- a mature toolchain;
- a broad code ecosystem;
- controllable memory layout;
- interoperability with existing system software.

At the same time it introduces modern language safety ideas:

- ownership;
- borrowing;
- lifetimes;
- bounds checking;
- null-pointer constraints;
- resource management;
- concurrent-access constraints.

The most important engineering principle is:

**Do not try to turn all C code into Rust from the start. Build the safety semantics and analysis infrastructure first, then expand the coverage of safe code gradually through incremental migration.**

If the concept moves into implementation, it is advisable to start with the following three pieces of work:

1. *C-Safe Language Specification v0.1*: define types, ownership, borrowing, lifetime and bounds rules.
2. *C-Safe Compiler Architecture v0.1*: clarify the responsibilities of Clang AST, Sema, CFG, data-flow analysis and LLVM IR.
3. An MVP prototype: implement `-fsafe-c`, safety attribute parsing, Nonnull and basic bounds diagnostics.

Before those efforts make progress, it is inadvisable to jump straight into a complete ownership and borrow checker; otherwise both project scope and technical risk become hard to control.
