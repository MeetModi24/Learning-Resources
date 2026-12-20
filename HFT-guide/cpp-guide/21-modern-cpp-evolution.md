# Module 21 — The evolution of modern C++ (C++11 → C++20), viewed through HFT

This module is the version-by-version map for the whole guide. Earlier modules teach the underlying ideas—lifetime, value categories, ownership, templates, containers, memory and concurrency. This module explains how the language and standard library evolved, what each release made possible, and which features are worth reaching for in a low-latency system.

**A language feature is not automatically a performance feature.** Some additions make correctness easier, some improve expressiveness, some enable compile-time specialization, and a few provide useful low-level primitives. Generated machine code and system design still decide latency.

## 1. Standards at a glance

| Standard | What changed | HFT relevance |
|---|---|---|
| C++98/03 | Classes, templates, STL, RAII, deterministic destruction | Foundation; understand legacy APIs and object semantics |
| C++11 | Move semantics, smart pointers, lambdas, atomics, threads, constexpr, variadic templates | Essential: ownership, queues, concurrency, avoiding copies |
| C++14 | Generic lambdas, relaxed constexpr, return-type deduction | Useful refinements; less of a design shift |
| C++17 | string_view, optional, variant, if constexpr, structured bindings, charconv, PMR, filesystem, parallel algorithms | Very practical for parsing, APIs, allocation and generic code |
| C++20 | Concepts, ranges, span, <bit>, <=>, coroutines, modules, jthread, atomic wait/notify, expanded constexpr | Major compile-time and library upgrade; selectively useful in hot paths and infrastructure |

A project compiled with C++20 can use earlier features too. The standard flag selects the language and library rules available; it does not mean every feature should be used everywhere.

## 2. C++98/03: the foundation (briefly)

C++98/03 established the object-oriented and generic-programming foundations still used today: classes, constructors/destructors, templates, exceptions, references, operator overloading, and STL containers/algorithms. RAII and deterministic destruction are not legacy ideas; they remain central to modern C++.

For HFT, understand object lifetime, initialization, copying, destruction, container complexity and invalidation, and the build model (headers, translation units, ODR, compilation and linking). Recognize legacy ownership conventions such as owning raw pointers and auto_ptr; do not copy those conventions into new code.

The biggest historical limitation was that copying was the default way to transfer values. C++11 changed that substantially.

## 3. C++11: the modern-C++ foundation

C++11 changed everyday C++ programming. These features remain essential even when writing C++17/20.

### 3.1 Move semantics and rvalue references

Before move semantics, returning or passing a resource-owning object could require copying its resource. C++11 introduced rvalue references and move operations so a type can transfer ownership instead of duplicating it.

~~~cpp
std::vector<Order> make_batch() {
    std::vector<Order> batch;
    // populate batch
    return batch; // usually NRVO; otherwise eligible for implicit move
}
~~~

Do not read this as “always call std::move on return.” NRVO is often preferable, and return std::move(local) can inhibit it. See Modules 5 and 11 for value categories, reference collapsing, forwarding, moved-from states and noexcept moves.

**HFT connection:** queues, buffers, messages and ownership-bearing objects need deliberate copy/move behavior. Moving a vector transfers its allocation; it does not make copying arbitrary large objects cheap.

### 3.2 Smart pointers and RAII

C++11 added unique_ptr, shared_ptr and weak_ptr to express ownership in types. Prefer unique ownership by default; use shared ownership only when lifetime is genuinely shared. A shared_ptr copy updates a reference count and may involve atomic operations, so it is not a free substitute for an observer pointer.

**HFT connection:** use RAII for sockets, file descriptors, locks and buffers, but keep ownership transfers and allocations out of latency-critical loops where practical. See Modules 9 and 14.

### 3.3 Lambdas, auto, range-for and nullptr

Lambdas make local behavior composable; auto avoids repeating complicated types; range-for simplifies traversal; nullptr is a null pointer value rather than an integer zero.

~~~cpp
auto is_live = [](const Order& o) { return o.remaining_qty > 0; };
for (const auto& order : orders) {
    if (is_live(order)) process(order);
}
~~~

A lambda has a unique closure type. Passing it as a template parameter can preserve inlining; converting it to std::function introduces type erasure and may add indirection or allocation. See Module 19.

### 3.4 Threads, atomics and the memory model

C++11 standardized std::thread, mutexes, condition variables, atomics and memory ordering. This gives the language a formal model for inter-thread visibility and data races.

**HFT connection:** understand happens-before and acquire/release publication before attempting lock-free structures. See Modules 17 and 18. A data race is undefined behavior; volatile does not make shared data thread-safe.

### 3.5 Other C++11 foundations

- constexpr: compile-time constant expressions, initially more restricted than today.
- enum class: scoped, strongly typed enumerations.
- Variadic templates: type-safe parameter packs used throughout the STL.
- alignas and alignof: explicit alignment, useful for cache-line separation.
- static_assert: compile-time invariants.
- noexcept: communicates non-throwing behavior and affects move optimizations.
- Uniform initialization: brace initialization, with important initializer-list caveats.

These are foundational; their HFT use is covered in the corresponding modules.

## 4. C++14: refinement rather than reinvention

C++14 made C++11 easier to use. Learn these, but do not spend as much time on them as on C++17/20.

### 4.1 Generic lambdas

A lambda parameter can use auto, making the closure's call operator a template:

~~~cpp
auto less_by_price = [](const auto& a, const auto& b) {
    return a.price < b.price;
};
~~~

This is useful for generic algorithms without a separately named function object. Parameter types are still checked at compile time.

### 4.2 Return type deduction and relaxed constexpr

Ordinary functions can use deduced return types, and constexpr functions can contain more than a single return expression. These changes reduce boilerplate and support more compile-time helpers.

### 4.3 Variable templates and digit separators

~~~cpp
template<class T>
constexpr bool is_order_type_v = std::is_trivially_copyable<T>::value;
constexpr std::uint64_t max_orders = 1'000'000;
~~~

C++14 improves expression of compile-time logic; it does not replace the need to understand template instantiation, type traits or the resulting binary (Modules 6 and 12).

## 5. C++17: the practical productivity and library upgrade

C++17 deserves substantial attention because it introduced library types and utilities that make APIs safer and parsing more efficient, alongside language improvements that simplify generic code.

### 5.1 Structured bindings

Structured bindings name the parts of a tuple-like or aggregate object:

~~~cpp
std::map<OrderId, Order> orders;
for (const auto& [id, order] : orders) {
    inspect(id, order);
}
~~~

The declaration controls copying: auto [k, v] creates a decomposition object, while const auto& [k, v] binds to the existing element. In a map, the key is const. Do not accidentally copy large mapped values in a hot traversal.

### 5.2 Selection statements with initializers

~~~cpp
if (auto it = levels.find(price); it != levels.end()) {
    consume(it->second);
}
~~~

The iterator's lifetime is limited to the if statement, keeping lookup state close to the branch that uses it.

### 5.3 if constexpr, fold expressions and compile-time dispatch

if constexpr discards the non-selected branch during template instantiation:

~~~cpp
template<class T>
void serialize(const T& value) {
    if constexpr (std::is_integral_v<T>) {
        write_integer(value);
    } else {
        write_custom(value);
    }
}
~~~

Fold expressions reduce variadic packs:

~~~cpp
template<class... Ts>
bool all_valid(const Ts&... values) {
    return (... && valid(values));
}
~~~

Useful for generic fixed-capacity structures and compile-time policies. They do not mean every template should become metaprogramming; template code has build-time and binary-size costs (Modules 12 and 19).

### 5.4 std::string_view: fast read-only text parameters, with a lifetime contract

string_view is a non-owning view over characters. It avoids constructing a temporary std::string when a function only needs to inspect text:

~~~cpp
void parse_symbol(std::string_view symbol); // no ownership, no required allocation

std::string message = receive_message();
parse_symbol(message);                      // safe during this call
~~~

It is not null-terminated by contract, does not own the characters, and must not outlive the storage. Returning a view into a local string or storing a view after the source buffer is reused creates a dangling view.

**HFT connection:** useful for symbol lookup and parsing interfaces where the source buffer remains alive. It is not a universal replacement for std::string; use an owning string when data must survive independently. Compare with C++20 std::span in Module 20.

### 5.5 std::optional, std::variant and std::any

- optional<T>: a value may be absent. Prefer it to sentinel values when “not found” is a real state.
- variant<Ts...>: one value from a closed set of alternatives, with the active alternative tracked by the object.
- any: a type-erased container for an arbitrary copyable value.

~~~cpp
std::optional<PriceLevel> find_level(Price p);

using FeedEvent = std::variant<Add, Cancel, Replace>;
void on_event(const FeedEvent& event) {
    std::visit([](const auto& e) { handle(e); }, event);
}
~~~

A variant can be an alternative to a virtual hierarchy when the set of event types is closed. It still has a runtime discriminator and visitor dispatch; benchmark it against templates or explicit tagged dispatch for the hot path. any is usually more dynamic than a matching core needs. These types are not automatically faster than pointers or virtual calls.

### 5.6 std::byte and std::from_chars / std::to_chars

Use std::byte when a value represents raw storage rather than a character. For numeric protocol parsing and formatting, from_chars and to_chars avoid locale-sensitive stream machinery and can avoid temporary strings:

~~~cpp
#include <charconv>
#include <system_error>

std::uint64_t quantity{};
const char* first = text.data();
const char* last  = first + text.size();

auto [ptr, ec] = std::from_chars(first, last, quantity);
if (ec != std::errc{} || ptr != last) {
    reject_message();
}
~~~

Check both the error code and how much input was consumed. These APIs are relevant to feed handlers, but benchmark the complete parser, not only the conversion call.

### 5.7 Polymorphic memory resources (PMR)

C++17 added <memory_resource>, including std::pmr::memory_resource and PMR containers. This separates a container's interface from its allocation strategy:

~~~cpp
#include <memory_resource>
#include <vector>

std::byte arena[64 * 1024];
std::pmr::monotonic_buffer_resource resource{
    arena, sizeof(arena), std::pmr::null_memory_resource()
};
std::pmr::vector<Order> batch{&resource};
~~~

This can reduce general-purpose allocator traffic for phase-oriented workloads. Understand resource lifetime, exhaustion behavior, upstream resource, alignment and thread-safety. A monotonic resource does not reclaim individual deallocations; it releases storage as a whole.

**HFT connection:** useful for per-message batches, startup/configuration, snapshots, or bounded temporary work. For the matching core, a fixed pool or preallocated arena with explicit capacity may offer a simpler and more predictable contract.

### 5.8 Other C++17 features worth recognizing

- CTAD: deduce template arguments from constructor arguments.
- Inline variables: an ODR-safe definition pattern for variables in headers.
- Guaranteed copy elision for specified prvalue initialization cases; distinct from optional NRVO.
- [[nodiscard]], [[maybe_unused]], [[fallthrough]]: compiler-visible intent.
- std::filesystem: portable filesystem paths and operations, generally control-plane rather than hot-path code.
- Parallel algorithms and execution policies: useful for suitable bulk work, not a promise that par is faster or deterministic.
- std::clamp, std::size, std::data, std::apply, std::invoke, std::byte.
- std::shared_mutex and associative-container improvements such as try_emplace.

## 6. C++20: constraints, views, bit operations and modern concurrency

C++20 is another major step. The features below are grouped by the problem they solve.

### 6.1 Concepts and requires-expressions

Concepts give names to compile-time requirements and let APIs state their contracts:

~~~cpp
#include <concepts>
#include <type_traits>

template<class T>
concept PriceLike =
    std::totally_ordered<T> &&
    std::is_trivially_copyable_v<T>;

template<PriceLike P>
void insert_order(P price);
~~~

Concepts improve diagnostics and overload selection; they do not validate runtime values. “Trivially copyable” does not mean “safe to serialize as portable network bytes”: padding, endianness, object representation and protocol layout still matter. See Module 12.

### 6.2 std::span: a bounded view over contiguous storage

span<T> carries a pointer and an element count, but owns neither:

~~~cpp
void decode(std::span<const std::byte> packet);

std::array<std::byte, 1500> buffer{};
decode(buffer);
decode(std::span{buffer}.subspan(8, 32));
~~~

The view does not extend the buffer's lifetime. Reallocation, destruction, or reuse of backing storage can invalidate it. Dynamic-extent span is commonly pointer-plus-size, but do not promise a particular object size or ABI layout. operator[] has no guaranteed bounds check; validate offsets and lengths at the parser boundary. See Module 20.

### 6.3 Ranges and views

Ranges let algorithms accept ranges directly; views compose lazy transformations:

~~~cpp
auto active = orders
    | std::views::filter([](const Order& o) { return o.remaining_qty > 0; })
    | std::views::take(32);
~~~

“Lazy” means evaluation happens during traversal, not when the view is created. Views may borrow their source, have iterator/sentinel types different from containers, and some views cache state. A pipeline can avoid intermediate containers, but is not automatically faster than a loop. Prefer ranges where they improve clarity; inspect generated code and benchmark before using a complex pipeline in the matching loop.

### 6.4 The <bit> header

C++20 standardizes operations such as popcount, countr_zero, countl_zero, bit_width, has_single_bit, bit_floor and bit_ceil.

~~~cpp
if (occupied != 0) {
    const unsigned best_level = std::countr_zero(occupied);
}
~~~

Important edge case: countr_zero(0) is defined and returns the number of value bits, so test for an empty mask before interpreting the result as a valid level. The standard specifies results, not a specific machine instruction. Compilers often map operations to efficient target instructions when the architecture supports them; inspect assembly and benchmark for your target.

**HFT connection:** a bitmap of occupied price levels can make best-level selection a bit operation rather than a tree traversal. This is an algorithm/data-structure choice, not a universal guarantee that every bitmap book beats every tree. Handle multiple words, empty words, level bounds, and bid versus ask direction correctly.

### 6.5 Comparison and initialization

- Defaulted operator<=> can generate consistent comparisons for value types. Understand strong_ordering, weak_ordering and partial_ordering; floating-point NaN is a reason not to assume every type has a total order.
- Designated initializers make aggregate test fixtures clearer, but C++20 requires designators in declaration order and does not support C-style arbitrary reordering.
- [[no_unique_address]] can allow an empty member to share storage; object layout is still implementation-dependent.
- consteval requires compile-time evaluation; constinit requires static initialization but does not make an object immutable.
- Expanded constexpr enables more compile-time computation, subject to constant-evaluation rules.

See Modules 6, 7, 10 and 20.

### 6.6 jthread, stop tokens and synchronization primitives

jthread provides RAII joining and a cooperative stop mechanism:

~~~cpp
void receiver(std::stop_token stop) {
    while (!stop.stop_requested()) {
        poll_once();
    }
}
std::jthread worker{receiver};
~~~

Destroying a joinable jthread requests stop and joins. A stop request does not forcibly interrupt a blocking system call or kill a thread; the worker must cooperate and blocking waits need a cancellation strategy.

C++20 also adds latch, barrier, counting_semaphore, and atomic wait/notify. These are useful building blocks, but choose synchronization based on ownership, progress guarantees and measured tail latency. See Modules 17 and 18.

### 6.7 Coroutines and modules

Coroutines provide language support for suspend/resume state machines. They can make asynchronous I/O and pipelines easier to structure, but coroutine frame, allocation strategy, scheduler, suspension points and continuation behavior all matter. They are not automatically faster or allocation-free, and are not automatically a good fit for a single-threaded matching loop.

Modules provide a language-level alternative to textual header inclusion and can improve encapsulation/build organization. Toolchain and standard-library module support varies; build-system integration and module interface design are part of the cost.

### 6.8 Other C++20 library additions

Know what these do, even if you do not use all of them:
- source_location: capture call-site file/line/function for diagnostics.
- format: type-safe formatting; often appropriate for logs/control paths, not necessarily latency-critical logging.
- erase / erase_if: concise container erasure.
- map::contains and related lookup conveniences.
- bit_cast: copy object representation between same-sized trivially copyable types; not a portable serialization mechanism.
- atomic_ref: atomic access to an existing suitably aligned object, with strict rules about all concurrent accesses.
- Calendar/time-zone extensions to chrono.

## 7. Which features belong on an HFT hot path?

| Feature | Likely role | What to verify |
|---|---|---|
| Move semantics, noexcept moves | Ownership transfer and containers | Whether an actual copy/allocation remains |
| string_view, span | Parsing and buffer APIs | Backing-storage lifetime and bounds |
| from_chars | Numeric parsing | Error handling and end-to-end parser throughput |
| optional, variant | Explicit result/event modeling | Object size, branch/visitor codegen, alternatives |
| PMR / pools | Allocation control | Resource lifetime, exhaustion, thread safety |
| Concepts, if constexpr | Compile-time contracts and specialization | Compile time, binary size, generated code |
| <bit> | Bitmap/index operations | Empty masks, multiword logic, target instructions |
| Ranges | Analytics and readable transformations | Iterator/view lifetime and generated loop |
| Coroutines | Async I/O and orchestration | Frame allocation, scheduler and tail latency |
| jthread, barriers, semaphores | Worker lifecycle and coordination | Blocking behavior, cancellation and shutdown |
| format, filesystem | Diagnostics/control plane | Keep expensive work off the critical path |

A useful rule: **first choose the right data structure and ownership model; then choose syntax**. Modern syntax cannot rescue a pointer-chasing data structure, an allocator on every message, cache-line ping-pong, or a badly designed synchronization boundary.

## 8. A practical language-version strategy

For a codebase targeting C++20:

1. Set the required language standard consistently in every target and test target.
2. Check compiler and standard-library support for the exact feature, not just the compiler's advertised C++20 mode.
3. Use feature-test macros when conditional support is necessary.
4. Keep protocol and ABI boundaries explicit; do not serialize arbitrary object representations.
5. Run sanitizers and correctness tests before microbenchmarks.
6. Benchmark realistic message distributions and report throughput plus latency percentiles (especially p99/p99.9), not only averages.
7. Inspect optimized assembly for claims about inlining, branches and instructions.
8. Keep a simpler implementation as a baseline; retain complexity only when measurements justify it.

Typical local commands (adjust compiler and target architecture):

~~~bash
g++ -std=c++17 -O2 -Wall -Wextra -Wpedantic file.cpp -o app17
g++ -std=c++20 -O2 -Wall -Wextra -Wpedantic file.cpp -o app20

# Sanitizers are correctness builds, not performance builds.
g++ -std=c++20 -O1 -g -fsanitize=address,undefined file.cpp -o app_san
~~~

## 9. Learn and verify

- LearnCpp: [Introduction to C++17](https://www.learncpp.com/cpp-tutorial/introduction-to-c17/) — a checklist of language and library additions.
- LearnCpp: [Introduction to C++20](https://www.learncpp.com/cpp-tutorial/introduction-to-c20/) — a checklist of major C++20 changes.
- LearnCpp: [Introduction to `std::string_view`](https://www.learncpp.com/cpp-tutorial/introduction-to-stdstring_view/) — non-owning string views and their copy/lifetime trade-offs.
- LearnCpp: [Introduction to the standard library algorithms](https://www.learncpp.com/cpp-tutorial/introduction-to-standard-library-algorithms/) — algorithm contracts and C++20 ranges.
- cppreference: [C++11](https://en.cppreference.com/w/cpp/11), [C++14](https://en.cppreference.com/w/cpp/14), [C++17](https://en.cppreference.com/w/cpp/17), [C++20](https://en.cppreference.com/w/cpp/20)
- C++ Core Guidelines: [resource management and interfaces](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)

Use LearnCpp to build intuition and examples; use the standard reference to verify exact guarantees, edge cases and version availability. For every feature you adopt, answer: what problem does it solve, what is its lifetime/ownership contract, what are its runtime costs, and what evidence shows it helps this workload?

## Key takeaways

- C++11 established the modern foundation: move semantics, smart pointers, lambdas, threads and atomics. Understand these deeply.
- C++14 refined the language; learn it, but prioritize the more consequential C++17/20 additions.
- C++17 is especially practical for parsing and API design: string_view, optional, variant, from_chars, PMR, if constexpr and better generic code.
- C++20 adds stronger compile-time contracts and useful views/primitives: concepts, span, ranges, <bit>, comparison, jthread, atomic wait/notify, and more.
- No standard feature promises a particular instruction count, allocation pattern or latency. Correctness, lifetime, generated code and workload measurements decide whether it belongs on the hot path.
