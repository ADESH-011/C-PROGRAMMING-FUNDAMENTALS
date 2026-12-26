# C Programming Study & Systems Notes

Incremental practice notes covering chapters `CH-01-Intro` through `CH-12-Dynamic-Memory` and `PROJECT-01`–`PROJECT-10`.

## PROJECT-10 review: refactoring duplicate parsing logic

- **Date:** 2026-08-18
- **Topic:** `project-10-review`
- **Note:** Documented walkthrough checklist for `PROJECT-10` focusing on refactoring duplicate parsing logic and clean `-Wall -Wextra` builds.

## PROJECT-06 edge-case checklist

- **Date:** 2026-08-19
- **Topic:** `project-06-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-06`: empty input, boundary lengths, and clean return codes.

## PROJECT-05 common C pitfalls

- **Date:** 2026-08-19
- **Topic:** `project-05-pitfalls`
- **Note:** Captured common mistakes seen in `PROJECT-05` regarding file persistence edge cases on empty files and how to diagnose them with `-g` and sanitizers.

## CH-09-Strings common C pitfalls

- **Date:** 2026-09-11
- **Topic:** `ch-09-strings-pitfalls`
- **Note:** Captured common mistakes seen in `CH-09-Strings` regarding manual strlen, strcmp, and whitespace trimming and how to diagnose them with `-g` and sanitizers.

## PROJECT-03 edge-case checklist

- **Date:** 2026-09-11
- **Topic:** `project-03-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-03`: empty input, boundary lengths, and clean return codes.

## Fixed-width integer types

- **Date:** 2026-09-11
- **Topic:** `stdint-types`
- **Note:** Use `int32_t`, `uint64_t`, and `size_t` from `<stdint.h>`/`<stddef.h>` when exact width or non-negative indexing matters.

## Signed vs unsigned overflow rules

- **Date:** 2026-09-11
- **Topic:** `integer-overflow`
- **Note:** Unsigned overflow wraps modulo 2^N cleanly; signed integer overflow is undefined behavior and should be guarded before arithmetic.

## PROJECT-04 review: bounds checking on array-backed storage

- **Date:** 2026-09-20
- **Topic:** `project-04-review`
- **Note:** Documented walkthrough checklist for `PROJECT-04` focusing on bounds checking on array-backed storage and clean `-Wall -Wextra` builds.

## CH-01-Intro common C pitfalls

- **Date:** 2026-09-26
- **Topic:** `ch-01-intro-pitfalls`
- **Note:** Captured common mistakes seen in `CH-01-Intro` regarding hello-world I/O and exit codes and how to diagnose them with `-g` and sanitizers.

## Initializing pointers safely

- **Date:** 2026-09-26
- **Topic:** `null-init`
- **Note:** Initialize unassigned pointers to `NULL` and reset freed pointers to `NULL` to avoid dangling dereferences.

## Const correctness in function APIs

- **Date:** 2026-09-26
- **Topic:** `const-params`
- **Note:** Mark read-only pointer parameters `const T *` to document immutability and let the compiler catch accidental writes.

## Boundary testing with assert.h

- **Date:** 2026-09-26
- **Topic:** `assert-precond`
- **Note:** Cover empty inputs, single-element arrays, duplicates, and `INT_MIN`/`INT_MAX` extremes in C test harnesses.

## PROJECT-08 common C pitfalls

- **Date:** 2026-09-27
- **Topic:** `project-08-pitfalls`
- **Note:** Captured common mistakes seen in `PROJECT-08` regarding memory cleanup on early-return error paths and how to diagnose them with `-g` and sanitizers.

## PROJECT-07 edge-case checklist

- **Date:** 2026-09-27
- **Topic:** `project-07-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-07`: empty input, boundary lengths, and clean return codes.

## PROJECT-03 review: modularizing display formatting helpers

- **Date:** 2026-09-28
- **Topic:** `project-03-review`
- **Note:** Documented walkthrough checklist for `PROJECT-03` focusing on modularizing display formatting helpers and clean `-Wall -Wextra` builds.

## PROJECT-10 time and space complexity

- **Date:** 2026-09-28
- **Topic:** `project-10-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-10` (refactoring duplicate parsing logic).

## Zero-initialization with calloc

- **Date:** 2026-09-30
- **Topic:** `calloc-zero`
- **Note:** Use `calloc(count, elem_sz)` when zeroed memory is needed—it also guards multiplication overflow automatically.

## Header include guards

- **Date:** 2026-10-02
- **Topic:** `header-guards`
- **Note:** Protect `.h` declarations with `#ifndef`/`#define`/`#endif` to prevent duplicate symbol errors across translation units.

## CH-04-Conditionals edge-case checklist

- **Date:** 2026-10-02
- **Topic:** `ch-04-conditionals-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-04-Conditionals`: empty input, boundary lengths, and clean return codes.

## PROJECT-06 review: menu loop exit safety and buffer clearing

- **Date:** 2026-10-02
- **Topic:** `project-06-review`
- **Note:** Documented walkthrough checklist for `PROJECT-06` focusing on menu loop exit safety and buffer clearing and clean `-Wall -Wextra` builds.

## Choosing safe sentinel values

- **Date:** 2026-10-04
- **Topic:** `sentinel-values`
- **Note:** Prefer returning status codes plus output pointers when every numeric value in the type range is valid data.

## CH-12-Dynamic-Memory common C pitfalls

- **Date:** 2026-10-04
- **Topic:** `ch-12-dynamic-memory-pitfalls`
- **Note:** Captured common mistakes seen in `CH-12-Dynamic-Memory` regarding dynamic vector growth and cleanup paths and how to diagnose them with `-g` and sanitizers.

## Open-addressing load factors

- **Date:** 2026-10-05
- **Topic:** `hash-table`
- **Note:** Resize hash tables once load exceeds ~0.70 and handle tombstones cleanly on deletion.

## CH-10-Structures edge-case checklist

- **Date:** 2026-10-05
- **Topic:** `ch-10-structures-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-10-Structures`: empty input, boundary lengths, and clean return codes.

## PROJECT-01 review: CLI input validation and state transitions

- **Date:** 2026-10-05
- **Topic:** `project-01-review`
- **Note:** Documented walkthrough checklist for `PROJECT-01` focusing on CLI input validation and state transitions and clean `-Wall -Wextra` builds.

## Checking fopen and fclose errors

- **Date:** 2026-10-07
- **Topic:** `fopen-check`
- **Note:** Always validate `fopen` returns non-NULL and inspect `fclose` on writable streams to catch delayed flush errors.

## Reverse loops with size_t indices

- **Date:** 2026-10-08
- **Topic:** `unsigned-reverse`
- **Note:** Use `for (size_t i = n; i-- > 0; )` to iterate backwards without underflow wraparound.

## Matching printf format specifiers

- **Date:** 2026-10-08
- **Topic:** `format-spec`
- **Note:** Pair `size_t` with `%zu`, `ptrdiff_t` with `%td`, and `uint64_t` with `PRIu64` from `<inttypes.h>`.

## CH-08-Arrays review: linear search, binary search, and matrix ops

- **Date:** 2026-10-09
- **Topic:** `ch-08-arrays-review`
- **Note:** Documented walkthrough checklist for `CH-08-Arrays` focusing on linear search, binary search, and matrix ops and clean `-Wall -Wextra` builds.

## CH-07-Pointers review: pointer swapping and address tracing

- **Date:** 2026-10-09
- **Topic:** `ch-07-pointers-review`
- **Note:** Documented walkthrough checklist for `CH-07-Pointers` focusing on pointer swapping and address tracing and clean `-Wall -Wextra` builds.

## CH-10-Structures time and space complexity

- **Date:** 2026-10-12
- **Topic:** `ch-10-structures-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-10-Structures` (nested records and array-of-structs sorting).

## Comparing C99, C11, and C17

- **Date:** 2026-10-15
- **Topic:** `c-standards`
- **Note:** Specify `-std=c11` explicitly so loop-scoped declarations, `<stdbool.h>`, and fixed-width types behave consistently.

## CH-08-Arrays time and space complexity

- **Date:** 2026-10-15
- **Topic:** `ch-08-arrays-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-08-Arrays` (linear search, binary search, and matrix ops).

## Non-overlapping buffers and restrict

- **Date:** 2026-10-15
- **Topic:** `restrict-alias`
- **Note:** Use `memcpy` for non-overlapping copies and `memmove` whenever source and destination ranges may overlap.

## PROJECT-10 edge-case checklist

- **Date:** 2026-10-16
- **Topic:** `project-10-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-10`: empty input, boundary lengths, and clean return codes.

## CH-07-Pointers common C pitfalls

- **Date:** 2026-10-25
- **Topic:** `ch-07-pointers-pitfalls`
- **Note:** Captured common mistakes seen in `CH-07-Pointers` regarding pointer swapping and address tracing and how to diagnose them with `-g` and sanitizers.

## Designated initializers in C99

- **Date:** 2026-10-25
- **Topic:** `designated-init`
- **Note:** Initialize structs with `.field = value` so omitted members default to zero and field order changes stay readable.

## Explicit switch break and fallthrough

- **Date:** 2026-10-25
- **Topic:** `switch-fallthrough`
- **Note:** Document intentional switch fallthroughs and include a `default` branch to catch unexpected enum values.

## Keeping ternary expressions readable

- **Date:** 2026-10-25
- **Topic:** `ternary-readability`
- **Note:** Reserve `?:` for simple value selection and prefer `if`/`else` for multi-branch state mutations.

## CH-01-Intro time and space complexity

- **Date:** 2026-10-26
- **Topic:** `ch-01-intro-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-01-Intro` (hello-world I/O and exit codes).

## CH-04-Conditionals common C pitfalls

- **Date:** 2026-10-26
- **Topic:** `ch-04-conditionals-pitfalls`
- **Note:** Captured common mistakes seen in `CH-04-Conditionals` regarding branch coverage and edge cases and how to diagnose them with `-g` and sanitizers.

## Comparing floating-point numbers

- **Date:** 2026-10-27
- **Topic:** `float-epsilon`
- **Note:** Avoid direct `==` on `float`/`double`; compare `fabs(a - b) < eps` to tolerate binary rounding drift.

## Circular queue index wraparound

- **Date:** 2026-10-27
- **Topic:** `ring-buffer`
- **Note:** Track head, tail, and count modulo capacity so enqueue and dequeue stay O(1) with zero shifting.

## PROJECT-08 review: memory cleanup on early-return error paths

- **Date:** 2026-10-27
- **Topic:** `project-08-review`
- **Note:** Documented walkthrough checklist for `PROJECT-08` focusing on memory cleanup on early-return error paths and clean `-Wall -Wextra` builds.

## CH-07-Pointers time and space complexity

- **Date:** 2026-10-29
- **Topic:** `ch-07-pointers-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-07-Pointers` (pointer swapping and address tracing).

## Avoiding unbounded VLAs

- **Date:** 2026-10-29
- **Topic:** `vla-tradeoffs`
- **Note:** Prefer heap allocation via `calloc` or bounded stack arrays over VLAs to prevent silent stack overflows.

## CH-08-Arrays edge-case checklist

- **Date:** 2026-10-29
- **Topic:** `ch-08-arrays-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-08-Arrays`: empty input, boundary lengths, and clean return codes.

## CH-11-File-IO review: line counting and CSV record parsing

- **Date:** 2026-10-29
- **Topic:** `ch-11-file-io-review`
- **Note:** Documented walkthrough checklist for `CH-11-File-IO` focusing on line counting and CSV record parsing and clean `-Wall -Wextra` builds.

## File-local helper functions

- **Date:** 2026-10-29
- **Topic:** `static-linkage`
- **Note:** Mark module-private helpers `static` to limit symbol visibility and avoid link-time name collisions.

## Preventing dangling else ambiguities

- **Date:** 2026-10-29
- **Topic:** `dangling-else`
- **Note:** Always brace single-statement `if`/`else` blocks so future edits cannot silently detach control flow.

## CH-02-Variables review: type ranges and sizeof inspection

- **Date:** 2026-10-29
- **Topic:** `ch-02-variables-review`
- **Note:** Documented walkthrough checklist for `CH-02-Variables` focusing on type ranges and sizeof inspection and clean `-Wall -Wextra` builds.

## Modifying caller pointers via T**

- **Date:** 2026-10-30
- **Topic:** `double-ptr`
- **Note:** Use `Node **head` in linked-list insert/delete helpers to unify empty-list and non-empty head updates.

## Representing variants with tagged unions

- **Date:** 2026-10-30
- **Topic:** `tagged-union`
- **Note:** Pair an `enum` discriminator tag with a `union` payload so callers always inspect the active member safely.

## In-place array partitioning

- **Date:** 2026-10-30
- **Topic:** `two-pointer`
- **Note:** Reverse slices, deduplicate sorted data, and partition elements in O(1) extra space with two indices.

## CH-10-Structures common C pitfalls

- **Date:** 2026-10-30
- **Topic:** `ch-10-structures-pitfalls`
- **Note:** Captured common mistakes seen in `CH-10-Structures` regarding nested records and array-of-structs sorting and how to diagnose them with `-g` and sanitizers.

## CH-09-Strings edge-case checklist

- **Date:** 2026-10-30
- **Topic:** `ch-09-strings-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-09-Strings`: empty input, boundary lengths, and clean return codes.

## CH-12-Dynamic-Memory time and space complexity

- **Date:** 2026-10-30
- **Topic:** `ch-12-dynamic-memory-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-12-Dynamic-Memory` (dynamic vector growth and cleanup paths).

## Testing read results instead of feof

- **Date:** 2026-10-30
- **Topic:** `feof-pitfall`
- **Note:** Drive read loops from `fgets`/`fread` return values; `feof` only becomes true after an attempted read fails.

## PROJECT-02 edge-case checklist

- **Date:** 2026-10-31
- **Topic:** `project-02-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-02`: empty input, boundary lengths, and clean return codes.

## PROJECT-02 review: error handling on malformed user input

- **Date:** 2026-10-31
- **Topic:** `project-02-review`
- **Note:** Documented walkthrough checklist for `PROJECT-02` focusing on error handling on malformed user input and clean `-Wall -Wextra` builds.

## CH-07-Pointers edge-case checklist

- **Date:** 2026-10-31
- **Topic:** `ch-07-pointers-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-07-Pointers`: empty input, boundary lengths, and clean return codes.

## CH-05-Loops common C pitfalls

- **Date:** 2026-11-01
- **Topic:** `ch-05-loops-pitfalls`
- **Note:** Captured common mistakes seen in `CH-05-Loops` regarding nested pattern loops and termination proofs and how to diagnose them with `-g` and sanitizers.

## Range queries with prefix sums

- **Date:** 2026-11-01
- **Topic:** `prefix-sums`
- **Note:** Precompute cumulative totals in O(n) so repeated subarray sum queries answer in O(1).

## CH-12-Dynamic-Memory review: dynamic vector growth and cleanup paths

- **Date:** 2026-11-01
- **Topic:** `ch-12-dynamic-memory-review`
- **Note:** Documented walkthrough checklist for `CH-12-Dynamic-Memory` focusing on dynamic vector growth and cleanup paths and clean `-Wall -Wextra` builds.

## CH-12-Dynamic-Memory edge-case checklist

- **Date:** 2026-11-03
- **Topic:** `ch-12-dynamic-memory-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-12-Dynamic-Memory`: empty input, boundary lengths, and clean return codes.

## CH-03-Instructions time and space complexity

- **Date:** 2026-11-03
- **Topic:** `ch-03-instructions-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-03-Instructions` (expression evaluation order and casting).

## CH-01-Intro edge-case checklist

- **Date:** 2026-11-03
- **Topic:** `ch-01-intro-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-01-Intro`: empty input, boundary lengths, and clean return codes.

## CH-09-Strings time and space complexity

- **Date:** 2026-11-03
- **Topic:** `ch-09-strings-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-09-Strings` (manual strlen, strcmp, and whitespace trimming).

## Converting linear recursion to loops

- **Date:** 2026-11-03
- **Topic:** `tail-iteration`
- **Note:** Replace deep tail-recursive traversals with iterative `while` loops to guarantee O(1) stack memory.

## CH-04-Conditionals review: branch coverage and edge cases

- **Date:** 2026-11-04
- **Topic:** `ch-04-conditionals-review`
- **Note:** Documented walkthrough checklist for `CH-04-Conditionals` focusing on branch coverage and edge cases and clean `-Wall -Wextra` builds.

## CH-08-Arrays common C pitfalls

- **Date:** 2026-11-04
- **Topic:** `ch-08-arrays-pitfalls`
- **Note:** Captured common mistakes seen in `CH-08-Arrays` regarding linear search, binary search, and matrix ops and how to diagnose them with `-g` and sanitizers.

## PROJECT-09 common C pitfalls

- **Date:** 2026-11-06
- **Topic:** `project-09-pitfalls`
- **Note:** Captured common mistakes seen in `PROJECT-09` regarding test cases for boundary numeric inputs and how to diagnose them with `-g` and sanitizers.

## PROJECT-02 time and space complexity

- **Date:** 2026-11-06
- **Topic:** `project-02-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-02` (error handling on malformed user input).

## CH-02-Variables time and space complexity

- **Date:** 2026-11-06
- **Topic:** `ch-02-variables-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-02-Variables` (type ranges and sizeof inspection).

## Safe realloc via temporary pointer

- **Date:** 2026-11-07
- **Topic:** `realloc-temp`
- **Note:** Assign `tmp = realloc(p, new_sz)` and only overwrite `p` on success so the original block isn't leaked on failure.

## Robust integer parsing with strtol

- **Date:** 2026-11-07
- **Topic:** `strtol-parse`
- **Note:** Check `errno == ERANGE`, `end != str`, and `*end == '\0'` instead of trusting `atoi` on untrusted strings.

## Portable binary serialization

- **Date:** 2026-11-08
- **Topic:** `binary-io`
- **Note:** Write explicit byte order fields rather than dumping raw host-endian structs directly with `fwrite`.

## Avoiding hidden state in strtok

- **Date:** 2026-11-08
- **Topic:** `strtok-reentrant`
- **Note:** Remember `strtok` mutates input buffers and holds static state; prefer `strtok_r` or manual `strchr` scanning.

## PROJECT-09 edge-case checklist

- **Date:** 2026-11-09
- **Topic:** `project-09-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-09`: empty input, boundary lengths, and clean return codes.

## Insertion sort for small arrays

- **Date:** 2026-11-11
- **Topic:** `insertion-sort`
- **Note:** Fast on nearly sorted or tiny slices (<32 items) thanks to contiguous writes and minimal branch overhead.

## Stable merge sort buffer reuse

- **Date:** 2026-11-11
- **Topic:** `merge-sort`
- **Note:** Allocate one scratch buffer up front rather than calling `malloc` inside every recursive merge step.

## CH-11-File-IO common C pitfalls

- **Date:** 2026-11-11
- **Topic:** `ch-11-file-io-pitfalls`
- **Note:** Captured common mistakes seen in `CH-11-File-IO` regarding line counting and CSV record parsing and how to diagnose them with `-g` and sanitizers.

## Running AddressSanitizer and UBSan

- **Date:** 2026-11-11
- **Topic:** `asan-ubsan`
- **Note:** Test dynamic memory exercises with `-fsanitize=address,undefined -g -O1` to trap leaks and out-of-bounds reads.

## Struct padding and member ordering

- **Date:** 2026-11-11
- **Topic:** `padding-align`
- **Note:** Order struct members from largest alignment to smallest to minimize internal padding bytes.

## PROJECT-03 common C pitfalls

- **Date:** 2026-11-11
- **Topic:** `project-03-pitfalls`
- **Note:** Captured common mistakes seen in `PROJECT-03` regarding modularizing display formatting helpers and how to diagnose them with `-g` and sanitizers.

## CH-03-Instructions edge-case checklist

- **Date:** 2026-11-12
- **Topic:** `ch-03-instructions-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-03-Instructions`: empty input, boundary lengths, and clean return codes.

## PROJECT-03 time and space complexity

- **Date:** 2026-11-12
- **Topic:** `project-03-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-03` (modularizing display formatting helpers).

## CH-05-Loops time and space complexity

- **Date:** 2026-11-12
- **Topic:** `ch-05-loops-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-05-Loops` (nested pattern loops and termination proofs).

## Compilation stages in GCC

- **Date:** 2026-11-13
- **Topic:** `gcc-pipeline`
- **Note:** Trace preprocessing (`-E`), assembly (`-S`), object compilation (`-c`), and linking for multi-file builds.

## PROJECT-05 review: file persistence edge cases on empty files

- **Date:** 2026-11-14
- **Topic:** `project-05-review`
- **Note:** Documented walkthrough checklist for `PROJECT-05` focusing on file persistence edge cases on empty files and clean `-Wall -Wextra` builds.

## PROJECT-04 time and space complexity

- **Date:** 2026-11-14
- **Topic:** `project-04-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-04` (bounds checking on array-backed storage).

## Managing recursion stack depth

- **Date:** 2026-11-15
- **Topic:** `recursion-stack`
- **Note:** Ensure every recursive function has a strict base case that reduces problem size and check stack limits on deep trees.

## Tracking loop invariants in searches

- **Date:** 2026-11-15
- **Topic:** `loop-invariants`
- **Note:** Verify `low <= high` and midpoint formula `low + (high - low) / 2` to prevent index overflow in binary search.

## PROJECT-05 time and space complexity

- **Date:** 2026-11-16
- **Topic:** `project-05-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-05` (file persistence edge cases on empty files).

## PROJECT-06 time and space complexity

- **Date:** 2026-11-17
- **Topic:** `project-06-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-06` (menu loop exit safety and buffer clearing).

## Safe line reads with fgets

- **Date:** 2026-11-17
- **Topic:** `fgets-newline`
- **Note:** Replace `gets` with `fgets(buf, sizeof buf, stdin)` and strip trailing `\n` using `strcspn(buf, "\n")`.

## CH-06-Functions edge-case checklist

- **Date:** 2026-11-17
- **Topic:** `ch-06-functions-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-06-Functions`: empty input, boundary lengths, and clean return codes.

## Iterative linked-list reversal

- **Date:** 2026-11-17
- **Topic:** `linked-list`
- **Note:** Track `prev`, `curr`, and `next` pointers carefully to reverse singly linked lists in O(n) time and O(1) space.

## CH-04-Conditionals time and space complexity

- **Date:** 2026-11-19
- **Topic:** `ch-04-conditionals-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-04-Conditionals` (branch coverage and edge cases).

## Pass-by-value vs pointer out-params

- **Date:** 2026-11-21
- **Topic:** `pass-by-value`
- **Note:** Return small structs directly by value; pass pointers when mutating caller state or avoiding large copies.

## CH-02-Variables common C pitfalls

- **Date:** 2026-11-22
- **Topic:** `ch-02-variables-pitfalls`
- **Note:** Captured common mistakes seen in `CH-02-Variables` regarding type ranges and sizeof inspection and how to diagnose them with `-g` and sanitizers.

## Allocating with sizeof *ptr

- **Date:** 2026-11-22
- **Topic:** `malloc-sizeof`
- **Note:** Write `T *p = malloc(n * sizeof *p)` so refactoring the pointer type never leaves a stale element size.

## Array-to-pointer decay

- **Date:** 2026-11-22
- **Topic:** `array-decay`
- **Note:** Pass explicit length `size_t n` alongside array parameters because `sizeof(arr)` inside functions returns pointer size.

## Input loops with do-while

- **Date:** 2026-11-23
- **Topic:** `do-while-menus`
- **Note:** Validate interactive CLI menus by checking `scanf` return count and flushing stray characters until `\n`.

## Strict compiler warning flags

- **Date:** 2026-11-23
- **Topic:** `strict-flags`
- **Note:** Compile exercises with `-Wall -Wextra -Wpedantic -Werror` to catch implicit conversions and unused values early.

## CH-09-Strings review: manual strlen, strcmp, and whitespace trimming

- **Date:** 2026-11-23
- **Topic:** `ch-09-strings-review`
- **Note:** Documented walkthrough checklist for `CH-09-Strings` focusing on manual strlen, strcmp, and whitespace trimming and clean `-Wall -Wextra` builds.

## Row-major matrix cache locality

- **Date:** 2026-11-23
- **Topic:** `row-major`
- **Note:** Iterate 2D arrays outer-row then inner-column (`a[i][j]`) so sequential reads hit contiguous cache lines.

## Maximum subarray sum via Kadane

- **Date:** 2026-11-23
- **Topic:** `kadane`
- **Note:** Maintain running best ending here and global max in a single O(n) pass handling all-negative arrays properly.

## Deleting BST nodes with two children

- **Date:** 2026-11-24
- **Topic:** `bst-delete`
- **Note:** Replace with the inorder successor value from the right subtree, then recursively remove that successor leaf.

## PROJECT-08 time and space complexity

- **Date:** 2026-11-25
- **Topic:** `project-08-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-08` (memory cleanup on early-return error paths).

## Floyd cycle detection notes

- **Date:** 2026-11-28
- **Topic:** `cycle-detect`
- **Note:** Advance slow by one step and fast by two steps; meeting inside the loop detects cycles without hash tables.

## CH-03-Instructions common C pitfalls

- **Date:** 2026-11-28
- **Topic:** `ch-03-instructions-pitfalls`
- **Note:** Captured common mistakes seen in `CH-03-Instructions` regarding expression evaluation order and casting and how to diagnose them with `-g` and sanitizers.

## Dispatch tables with function pointers

- **Date:** 2026-12-03
- **Topic:** `fn-pointers`
- **Note:** Map CLI menu commands to handler function pointers for cleaner extensibility than long `if/else` ladders.

## Short-circuit evaluation in guards

- **Date:** 2026-12-04
- **Topic:** `short-circuit`
- **Note:** Place null-pointer and bounds checks left of `&&` so right-hand dereferences only run when safe.

## PROJECT-04 common C pitfalls

- **Date:** 2026-12-04
- **Topic:** `project-04-pitfalls`
- **Note:** Captured common mistakes seen in `PROJECT-04` regarding bounds checking on array-backed storage and how to diagnose them with `-g` and sanitizers.

## PROJECT-04 edge-case checklist

- **Date:** 2026-12-05
- **Topic:** `project-04-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-04`: empty input, boundary lengths, and clean return codes.

## CH-01-Intro review: hello-world I/O and exit codes

- **Date:** 2026-12-05
- **Topic:** `ch-01-intro-review`
- **Note:** Documented walkthrough checklist for `CH-01-Intro` focusing on hello-world I/O and exit codes and clean `-Wall -Wextra` builds.

## Operator precedence in bitwise checks

- **Date:** 2026-12-07
- **Topic:** `precedence`
- **Note:** Parenthesize `(flags & MASK) != 0` because `!=` binds tighter than bitwise `&`.

## CH-03-Instructions review: expression evaluation order and casting

- **Date:** 2026-12-08
- **Topic:** `ch-03-instructions-review`
- **Note:** Documented walkthrough checklist for `CH-03-Instructions` focusing on expression evaluation order and casting and clean `-Wall -Wextra` builds.

## String tables for enum debugging

- **Date:** 2026-12-08
- **Topic:** `enum-names`
- **Note:** Maintain parallel `static const char *` tables sized to an `ENUM_COUNT` sentinel for readable error logs.

## PROJECT-02 common C pitfalls

- **Date:** 2026-12-08
- **Topic:** `project-02-pitfalls`
- **Note:** Captured common mistakes seen in `PROJECT-02` regarding error handling on malformed user input and how to diagnose them with `-g` and sanitizers.

## Preserving the NUL terminator

- **Date:** 2026-12-10
- **Topic:** `null-term`
- **Note:** Always allocate `len + 1` bytes for C strings and verify trailing `\0` after manual character writes.

## Iterative Euclidean GCD algorithm

- **Date:** 2026-12-10
- **Topic:** `gcd-euclid`
- **Note:** Compute `gcd(a, b)` using modulo swaps and guard `lcm = (a / gcd) * b` to limit overflow risk.

## Flattening nested conditionals

- **Date:** 2026-12-11
- **Topic:** `guard-clauses`
- **Note:** Return early on invalid inputs to keep happy-path control flow aligned at one indentation level.

## PROJECT-09 review: test cases for boundary numeric inputs

- **Date:** 2026-12-13
- **Topic:** `project-09-review`
- **Note:** Documented walkthrough checklist for `PROJECT-09` focusing on test cases for boundary numeric inputs and clean `-Wall -Wextra` builds.

## PROJECT-01 time and space complexity

- **Date:** 2026-12-13
- **Topic:** `project-01-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-01` (CLI input validation and state transitions).

## Why snprintf beats strncpy

- **Date:** 2026-12-13
- **Topic:** `strncpy-gotcha`
- **Note:** Use `snprintf(dst, dst_sz, "%s", src)` because it guarantees NUL termination and reports truncation length.

## CH-10-Structures review: nested records and array-of-structs sorting

- **Date:** 2026-12-15
- **Topic:** `ch-10-structures-review`
- **Note:** Documented walkthrough checklist for `CH-10-Structures` focusing on nested records and array-of-structs sorting and clean `-Wall -Wextra` builds.

## PROJECT-05 edge-case checklist

- **Date:** 2026-12-16
- **Topic:** `project-05-edges`
- **Note:** Recorded edge cases to verify when compiling and running `PROJECT-05`: empty input, boundary lengths, and clean return codes.

## Scaled pointer arithmetic rules

- **Date:** 2026-12-17
- **Topic:** `ptr-arithmetic`
- **Note:** Adding `k` to `T *p` advances by `k * sizeof(T)` bytes; pointer subtraction is only valid within the same array.

## Packing boolean flags with bitmasks

- **Date:** 2026-12-19
- **Topic:** `bitwise-flags`
- **Note:** Combine flags with `|`, test with `&`, clear with `&= ~mask`, and toggle with `^` using unsigned literals.

## Explicit signedness for char buffers

- **Date:** 2026-12-20
- **Topic:** `char-signedness`
- **Note:** Treat raw binary bytes as `unsigned char` before indexing lookup tables or passing to `<ctype.h>` helpers.

## Single-owner memory lifecycle

- **Date:** 2026-12-21
- **Topic:** `ownership`
- **Note:** Document which function allocates and which frees every heap object to eliminate double-free and leak bugs.

## CH-06-Functions common C pitfalls

- **Date:** 2026-12-22
- **Topic:** `ch-06-functions-pitfalls`
- **Note:** Captured common mistakes seen in `CH-06-Functions` regarding modular header separation and prototypes and how to diagnose them with `-g` and sanitizers.

## CH-06-Functions review: modular header separation and prototypes

- **Date:** 2026-12-22
- **Topic:** `ch-06-functions-review`
- **Note:** Documented walkthrough checklist for `CH-06-Functions` focusing on modular header separation and prototypes and clean `-Wall -Wextra` builds.

## CH-11-File-IO edge-case checklist

- **Date:** 2026-12-23
- **Topic:** `ch-11-file-io-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-11-File-IO`: empty input, boundary lengths, and clean return codes.

## PROJECT-01 common C pitfalls

- **Date:** 2026-12-23
- **Topic:** `project-01-pitfalls`
- **Note:** Captured common mistakes seen in `PROJECT-01` regarding CLI input validation and state transitions and how to diagnose them with `-g` and sanitizers.

## CH-02-Variables edge-case checklist

- **Date:** 2026-12-24
- **Topic:** `ch-02-variables-edges`
- **Note:** Recorded edge cases to verify when compiling and running `CH-02-Variables`: empty input, boundary lengths, and clean return codes.

## CH-11-File-IO time and space complexity

- **Date:** 2026-12-28
- **Topic:** `ch-11-file-io-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-11-File-IO` (line counting and CSV record parsing).

## CH-05-Loops review: nested pattern loops and termination proofs

- **Date:** 2026-12-28
- **Topic:** `ch-05-loops-review`
- **Note:** Documented walkthrough checklist for `CH-05-Loops` focusing on nested pattern loops and termination proofs and clean `-Wall -Wextra` builds.

## Heap audit checklist

- **Date:** 2026-12-29
- **Topic:** `valgrind-check`
- **Note:** Verify zero definitely-lost bytes, zero invalid reads, and zero uninitialized conditional jumps under Valgrind.

## CH-06-Functions time and space complexity

- **Date:** 2026-12-29
- **Topic:** `ch-06-functions-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `CH-06-Functions` (modular header separation and prototypes).

## PROJECT-09 time and space complexity

- **Date:** 2026-12-29
- **Topic:** `project-09-complexity`
- **Note:** Noted expected runtime and memory characteristics across core functions in `PROJECT-09` (test cases for boundary numeric inputs).

### 2D matrix transpose & boundary walk (boundary test cases)

- **Date:** 2026-08-18
- **Area:** `dsa/matrix`
- **Focus:** Applied boundary test cases review covering 2d matrix transpose & boundary walk.

### Struct padding & alignment checks (readability notes)

- **Date:** 2026-08-18
- **Area:** `sys/structs`
- **Focus:** Applied readability notes review covering struct padding & alignment checks.

### Bitmask flag extraction & shifting (helper extraction notes)

- **Date:** 2026-08-18
- **Area:** `sys/bitwise`
- **Focus:** Applied helper extraction notes review covering bitmask flag extraction & shifting.

### Selection, insertion & merge sort traces (time/space analysis)

- **Date:** 2026-08-18
- **Area:** `dsa/sorting`
- **Focus:** Applied time/space analysis review covering selection, insertion & merge sort traces.

### In-place string reversal & trimming (time/space analysis)

- **Date:** 2026-08-18
- **Area:** `dsa/strings`
- **Focus:** Applied time/space analysis review covering in-place string reversal & trimming.

### Singly linked list pointer updates (boundary test cases)

- **Date:** 2026-08-18
- **Area:** `dsa/linked-list`
- **Focus:** Applied boundary test cases review covering singly linked list pointer updates.

### Array-backed stack push/pop guards (GDB inspection commands)

- **Date:** 2026-08-18
- **Area:** `dsa/stack`
- **Focus:** Applied GDB inspection commands review covering array-backed stack push/pop guards.

### 2D matrix transpose & boundary walk (undefined-behavior checklist)

- **Date:** 2026-08-19
- **Area:** `dsa/matrix`
- **Focus:** Applied undefined-behavior checklist review covering 2d matrix transpose & boundary walk.

### Pointer const-correctness & arithmetic (time/space analysis)

- **Date:** 2026-08-19
- **Area:** `sys/pointers`
- **Focus:** Applied time/space analysis review covering pointer const-correctness & arithmetic.

### Clean -Wall -Wextra -Wpedantic passes (header prototype contract)

- **Date:** 2026-08-19
- **Area:** `qa/warnings`
- **Focus:** Applied header prototype contract review covering clean -wall -wextra -wpedantic passes.

### Bitmask flag extraction & shifting (undefined-behavior checklist)

- **Date:** 2026-08-19
- **Area:** `sys/bitwise`
- **Focus:** Applied undefined-behavior checklist review covering bitmask flag extraction & shifting.

### Bitmask flag extraction & shifting (GDB inspection commands)

- **Date:** 2026-08-19
- **Area:** `sys/bitwise`
- **Focus:** Applied GDB inspection commands review covering bitmask flag extraction & shifting.

### Leak & uninitialized-read checklists (undefined-behavior checklist)

- **Date:** 2026-08-19
- **Area:** `qa/valgrind`
- **Focus:** Applied undefined-behavior checklist review covering leak & uninitialized-read checklists.

### Circular queue wraparound arithmetic (memory layout & locality)

- **Date:** 2026-08-22
- **Area:** `dsa/queue`
- **Focus:** Applied memory layout & locality review covering circular queue wraparound arithmetic.

### Binary search lower/upper bounds (overflow & NULL guards)

- **Date:** 2026-08-22
- **Area:** `dsa/binary-search`
- **Focus:** Applied overflow & NULL guards review covering binary search lower/upper bounds.

### Binary search lower/upper bounds (memory layout & locality)

- **Date:** 2026-08-22
- **Area:** `dsa/binary-search`
- **Focus:** Applied memory layout & locality review covering binary search lower/upper bounds.

### Leak & uninitialized-read checklists (reference summary)

- **Date:** 2026-08-22
- **Area:** `qa/valgrind`
- **Focus:** Applied reference summary review covering leak & uninitialized-read checklists.

### Array-backed stack push/pop guards (undefined-behavior checklist)

- **Date:** 2026-08-22
- **Area:** `dsa/stack`
- **Focus:** Applied undefined-behavior checklist review covering array-backed stack push/pop guards.

### 2D matrix transpose & boundary walk (helper extraction notes)

- **Date:** 2026-08-24
- **Area:** `dsa/matrix`
- **Focus:** Applied helper extraction notes review covering 2d matrix transpose & boundary walk.

### Command-line argv/strtol validation (reference summary)

- **Date:** 2026-08-24
- **Area:** `sys/cli`
- **Focus:** Applied reference summary review covering command-line argv/strtol validation.

### In-place string reversal & trimming (helper extraction notes)

- **Date:** 2026-08-24
- **Area:** `dsa/strings`
- **Focus:** Applied helper extraction notes review covering in-place string reversal & trimming.

### Selection, insertion & merge sort traces (dry-run trace example)

- **Date:** 2026-08-24
- **Area:** `dsa/sorting`
- **Focus:** Applied dry-run trace example review covering selection, insertion & merge sort traces.

### Circular queue wraparound arithmetic (concept comparison table)

- **Date:** 2026-08-24
- **Area:** `dsa/queue`
- **Focus:** Applied concept comparison table review covering circular queue wraparound arithmetic.

### Clean -Wall -Wextra -Wpedantic passes (GDB inspection commands)

- **Date:** 2026-08-24
- **Area:** `qa/warnings`
- **Focus:** Applied GDB inspection commands review covering clean -wall -wextra -wpedantic passes.

### Struct padding & alignment checks (time/space analysis)

- **Date:** 2026-08-24
- **Area:** `sys/structs`
- **Focus:** Applied time/space analysis review covering struct padding & alignment checks.

### Command-line argv/strtol validation (concept comparison table)

- **Date:** 2026-08-24
- **Area:** `sys/cli`
- **Focus:** Applied concept comparison table review covering command-line argv/strtol validation.

### Circular queue wraparound arithmetic (time/space analysis)

- **Date:** 2026-08-24
- **Area:** `dsa/queue`
- **Focus:** Applied time/space analysis review covering circular queue wraparound arithmetic.

### Command-line argv/strtol validation (boundary test cases)

- **Date:** 2026-08-27
- **Area:** `sys/cli`
- **Focus:** Applied boundary test cases review covering command-line argv/strtol validation.

### Array rotation & reversal (header prototype contract)

- **Date:** 2026-08-27
- **Area:** `dsa/arrays`
- **Focus:** Applied header prototype contract review covering array rotation & reversal.

### In-place string reversal & trimming (undefined-behavior checklist)

- **Date:** 2026-08-27
- **Area:** `dsa/strings`
- **Focus:** Applied undefined-behavior checklist review covering in-place string reversal & trimming.

### Struct padding & alignment checks (undefined-behavior checklist)

- **Date:** 2026-08-27
- **Area:** `sys/structs`
- **Focus:** Applied undefined-behavior checklist review covering struct padding & alignment checks.

### Selection, insertion & merge sort traces (overflow & NULL guards)

- **Date:** 2026-08-27
- **Area:** `dsa/sorting`
- **Focus:** Applied overflow & NULL guards review covering selection, insertion & merge sort traces.

### Binary search lower/upper bounds (boundary test cases)

- **Date:** 2026-08-27
- **Area:** `dsa/binary-search`
- **Focus:** Applied boundary test cases review covering binary search lower/upper bounds.

### Leak & uninitialized-read checklists (helper extraction notes)

- **Date:** 2026-08-30
- **Area:** `qa/valgrind`
- **Focus:** Applied helper extraction notes review covering leak & uninitialized-read checklists.

### Buffered fread/fwrite error handling (overflow & NULL guards)

- **Date:** 2026-08-30
- **Area:** `sys/file-io`
- **Focus:** Applied overflow & NULL guards review covering buffered fread/fwrite error handling.

### Selection, insertion & merge sort traces (undefined-behavior checklist)

- **Date:** 2026-08-30
- **Area:** `dsa/sorting`
- **Focus:** Applied undefined-behavior checklist review covering selection, insertion & merge sort traces.

### Circular queue wraparound arithmetic (reference summary)

- **Date:** 2026-08-30
- **Area:** `dsa/queue`
- **Focus:** Applied reference summary review covering circular queue wraparound arithmetic.

### Struct padding & alignment checks (GDB inspection commands)

- **Date:** 2026-08-30
- **Area:** `sys/structs`
- **Focus:** Applied GDB inspection commands review covering struct padding & alignment checks.

### Binary search lower/upper bounds (header prototype contract)

- **Date:** 2026-09-01
- **Area:** `dsa/binary-search`
- **Focus:** Applied header prototype contract review covering binary search lower/upper bounds.

### Struct padding & alignment checks (overflow & NULL guards)

- **Date:** 2026-09-01
- **Area:** `sys/structs`
- **Focus:** Applied overflow & NULL guards review covering struct padding & alignment checks.

### Heap allocation & cleanup path audits (GDB inspection commands)

- **Date:** 2026-09-01
- **Area:** `sys/malloc`
- **Focus:** Applied GDB inspection commands review covering heap allocation & cleanup path audits.

### Clean -Wall -Wextra -Wpedantic passes (time/space analysis)

- **Date:** 2026-09-01
- **Area:** `qa/warnings`
- **Focus:** Applied time/space analysis review covering clean -wall -wextra -wpedantic passes.

### Clean -Wall -Wextra -Wpedantic passes (overflow & NULL guards)

- **Date:** 2026-09-01
- **Area:** `qa/warnings`
- **Focus:** Applied overflow & NULL guards review covering clean -wall -wextra -wpedantic passes.

### Singly linked list pointer updates (GDB inspection commands)

- **Date:** 2026-09-01
- **Area:** `dsa/linked-list`
- **Focus:** Applied GDB inspection commands review covering singly linked list pointer updates.

### Heap allocation & cleanup path audits (overflow & NULL guards)

- **Date:** 2026-09-01
- **Area:** `sys/malloc`
- **Focus:** Applied overflow & NULL guards review covering heap allocation & cleanup path audits.

### Selection, insertion & merge sort traces (concept comparison table)

- **Date:** 2026-09-12
- **Area:** `dsa/sorting`
- **Focus:** Applied concept comparison table review covering selection, insertion & merge sort traces.

### In-place string reversal & trimming (overflow & NULL guards)

- **Date:** 2026-09-12
- **Area:** `dsa/strings`
- **Focus:** Applied overflow & NULL guards review covering in-place string reversal & trimming.

### Bitmask flag extraction & shifting (empty/single-element checks)

- **Date:** 2026-09-12
- **Area:** `sys/bitwise`
- **Focus:** Applied empty/single-element checks review covering bitmask flag extraction & shifting.

### Heap allocation & cleanup path audits (reference summary)

- **Date:** 2026-09-12
- **Area:** `sys/malloc`
- **Focus:** Applied reference summary review covering heap allocation & cleanup path audits.

### Buffered fread/fwrite error handling (boundary test cases)

- **Date:** 2026-09-12
- **Area:** `sys/file-io`
- **Focus:** Applied boundary test cases review covering buffered fread/fwrite error handling.

### Circular queue wraparound arithmetic (undefined-behavior checklist)

- **Date:** 2026-09-15
- **Area:** `dsa/queue`
- **Focus:** Applied undefined-behavior checklist review covering circular queue wraparound arithmetic.

### 2D matrix transpose & boundary walk (overflow & NULL guards)

- **Date:** 2026-09-15
- **Area:** `dsa/matrix`
- **Focus:** Applied overflow & NULL guards review covering 2d matrix transpose & boundary walk.

### Leak & uninitialized-read checklists (empty/single-element checks)

- **Date:** 2026-09-15
- **Area:** `qa/valgrind`
- **Focus:** Applied empty/single-element checks review covering leak & uninitialized-read checklists.

### Heap allocation & cleanup path audits (time/space analysis)

- **Date:** 2026-09-15
- **Area:** `sys/malloc`
- **Focus:** Applied time/space analysis review covering heap allocation & cleanup path audits.

### Pointer const-correctness & arithmetic (reference summary)

- **Date:** 2026-09-15
- **Area:** `sys/pointers`
- **Focus:** Applied reference summary review covering pointer const-correctness & arithmetic.

### Binary search lower/upper bounds (empty/single-element checks)

- **Date:** 2026-09-15
- **Area:** `dsa/binary-search`
- **Focus:** Applied empty/single-element checks review covering binary search lower/upper bounds.

### Array-backed stack push/pop guards (reference summary)

- **Date:** 2026-09-15
- **Area:** `dsa/stack`
- **Focus:** Applied reference summary review covering array-backed stack push/pop guards.

### Heap allocation & cleanup path audits (memory layout & locality)

- **Date:** 2026-09-15
- **Area:** `sys/malloc`
- **Focus:** Applied memory layout & locality review covering heap allocation & cleanup path audits.

### Heap allocation & cleanup path audits (dry-run trace example)

- **Date:** 2026-09-15
- **Area:** `sys/malloc`
- **Focus:** Applied dry-run trace example review covering heap allocation & cleanup path audits.

### Leak & uninitialized-read checklists (header prototype contract)

- **Date:** 2026-09-15
- **Area:** `qa/valgrind`
- **Focus:** Applied header prototype contract review covering leak & uninitialized-read checklists.

### Array-backed stack push/pop guards (empty/single-element checks)

- **Date:** 2026-09-15
- **Area:** `dsa/stack`
- **Focus:** Applied empty/single-element checks review covering array-backed stack push/pop guards.

### Command-line argv/strtol validation (undefined-behavior checklist)

- **Date:** 2026-09-15
- **Area:** `sys/cli`
- **Focus:** Applied undefined-behavior checklist review covering command-line argv/strtol validation.

### Buffered fread/fwrite error handling (helper extraction notes)

- **Date:** 2026-09-15
- **Area:** `sys/file-io`
- **Focus:** Applied helper extraction notes review covering buffered fread/fwrite error handling.

### In-place string reversal & trimming (header prototype contract)

- **Date:** 2026-09-15
- **Area:** `dsa/strings`
- **Focus:** Applied header prototype contract review covering in-place string reversal & trimming.

### Circular queue wraparound arithmetic (GDB inspection commands)

- **Date:** 2026-09-25
- **Area:** `dsa/queue`
- **Focus:** Applied GDB inspection commands review covering circular queue wraparound arithmetic.

### Pointer const-correctness & arithmetic (undefined-behavior checklist)

- **Date:** 2026-09-25
- **Area:** `sys/pointers`
- **Focus:** Applied undefined-behavior checklist review covering pointer const-correctness & arithmetic.

### In-place string reversal & trimming (empty/single-element checks)

- **Date:** 2026-09-25
- **Area:** `dsa/strings`
- **Focus:** Applied empty/single-element checks review covering in-place string reversal & trimming.

### Clean -Wall -Wextra -Wpedantic passes (empty/single-element checks)

- **Date:** 2026-09-25
- **Area:** `qa/warnings`
- **Focus:** Applied empty/single-element checks review covering clean -wall -wextra -wpedantic passes.

### Buffered fread/fwrite error handling (reference summary)

- **Date:** 2026-09-25
- **Area:** `sys/file-io`
- **Focus:** Applied reference summary review covering buffered fread/fwrite error handling.

### Selection, insertion & merge sort traces (memory layout & locality)

- **Date:** 2026-09-25
- **Area:** `dsa/sorting`
- **Focus:** Applied memory layout & locality review covering selection, insertion & merge sort traces.

### Struct padding & alignment checks (dry-run trace example)

- **Date:** 2026-09-26
- **Area:** `sys/structs`
- **Focus:** Applied dry-run trace example review covering struct padding & alignment checks.

### In-place string reversal & trimming (GDB inspection commands)

- **Date:** 2026-09-26
- **Area:** `dsa/strings`
- **Focus:** Applied GDB inspection commands review covering in-place string reversal & trimming.

### Buffered fread/fwrite error handling (concept comparison table)

- **Date:** 2026-09-26
- **Area:** `sys/file-io`
- **Focus:** Applied concept comparison table review covering buffered fread/fwrite error handling.

### Heap allocation & cleanup path audits (boundary test cases)

- **Date:** 2026-09-26
- **Area:** `sys/malloc`
- **Focus:** Applied boundary test cases review covering heap allocation & cleanup path audits.

### Bitmask flag extraction & shifting (reference summary)

- **Date:** 2026-09-26
- **Area:** `sys/bitwise`
- **Focus:** Applied reference summary review covering bitmask flag extraction & shifting.

### Command-line argv/strtol validation (dry-run trace example)

- **Date:** 2026-09-26
- **Area:** `sys/cli`
- **Focus:** Applied dry-run trace example review covering command-line argv/strtol validation.

### Singly linked list pointer updates (reference summary)

- **Date:** 2026-09-26
- **Area:** `dsa/linked-list`
- **Focus:** Applied reference summary review covering singly linked list pointer updates.

### Command-line argv/strtol validation (time/space analysis)

- **Date:** 2026-09-26
- **Area:** `sys/cli`
- **Focus:** Applied time/space analysis review covering command-line argv/strtol validation.

### Bitmask flag extraction & shifting (time/space analysis)

- **Date:** 2026-09-26
- **Area:** `sys/bitwise`
- **Focus:** Applied time/space analysis review covering bitmask flag extraction & shifting.

### Array-backed stack push/pop guards (concept comparison table)

- **Date:** 2026-10-02
- **Area:** `dsa/stack`
- **Focus:** Applied concept comparison table review covering array-backed stack push/pop guards.

### Array-backed stack push/pop guards (overflow & NULL guards)

- **Date:** 2026-10-02
- **Area:** `dsa/stack`
- **Focus:** Applied overflow & NULL guards review covering array-backed stack push/pop guards.

### Singly linked list pointer updates (memory layout & locality)

- **Date:** 2026-10-02
- **Area:** `dsa/linked-list`
- **Focus:** Applied memory layout & locality review covering singly linked list pointer updates.

### 2D matrix transpose & boundary walk (concept comparison table)

- **Date:** 2026-10-02
- **Area:** `dsa/matrix`
- **Focus:** Applied concept comparison table review covering 2d matrix transpose & boundary walk.

### Binary search lower/upper bounds (time/space analysis)

- **Date:** 2026-10-02
- **Area:** `dsa/binary-search`
- **Focus:** Applied time/space analysis review covering binary search lower/upper bounds.

### Command-line argv/strtol validation (readability notes)

- **Date:** 2026-10-02
- **Area:** `sys/cli`
- **Focus:** Applied readability notes review covering command-line argv/strtol validation.

### Leak & uninitialized-read checklists (memory layout & locality)

- **Date:** 2026-10-02
- **Area:** `qa/valgrind`
- **Focus:** Applied memory layout & locality review covering leak & uninitialized-read checklists.

### Singly linked list pointer updates (concept comparison table)

- **Date:** 2026-10-02
- **Area:** `dsa/linked-list`
- **Focus:** Applied concept comparison table review covering singly linked list pointer updates.

### In-place string reversal & trimming (boundary test cases)

- **Date:** 2026-10-02
- **Area:** `dsa/strings`
- **Focus:** Applied boundary test cases review covering in-place string reversal & trimming.

### Pointer const-correctness & arithmetic (GDB inspection commands)

- **Date:** 2026-10-02
- **Area:** `sys/pointers`
- **Focus:** Applied GDB inspection commands review covering pointer const-correctness & arithmetic.

### Circular queue wraparound arithmetic (dry-run trace example)

- **Date:** 2026-10-02
- **Area:** `dsa/queue`
- **Focus:** Applied dry-run trace example review covering circular queue wraparound arithmetic.

### Pointer const-correctness & arithmetic (helper extraction notes)

- **Date:** 2026-10-02
- **Area:** `sys/pointers`
- **Focus:** Applied helper extraction notes review covering pointer const-correctness & arithmetic.

### Clean -Wall -Wextra -Wpedantic passes (readability notes)

- **Date:** 2026-10-03
- **Area:** `qa/warnings`
- **Focus:** Applied readability notes review covering clean -wall -wextra -wpedantic passes.

### In-place string reversal & trimming (memory layout & locality)

- **Date:** 2026-10-03
- **Area:** `dsa/strings`
- **Focus:** Applied memory layout & locality review covering in-place string reversal & trimming.

### Clean -Wall -Wextra -Wpedantic passes (reference summary)

- **Date:** 2026-10-03
- **Area:** `qa/warnings`
- **Focus:** Applied reference summary review covering clean -wall -wextra -wpedantic passes.

### Command-line argv/strtol validation (empty/single-element checks)

- **Date:** 2026-10-03
- **Area:** `sys/cli`
- **Focus:** Applied empty/single-element checks review covering command-line argv/strtol validation.

### Clean -Wall -Wextra -Wpedantic passes (memory layout & locality)

- **Date:** 2026-10-03
- **Area:** `qa/warnings`
- **Focus:** Applied memory layout & locality review covering clean -wall -wextra -wpedantic passes.

### Selection, insertion & merge sort traces (readability notes)

- **Date:** 2026-10-03
- **Area:** `dsa/sorting`
- **Focus:** Applied readability notes review covering selection, insertion & merge sort traces.

### Singly linked list pointer updates (empty/single-element checks)

- **Date:** 2026-10-03
- **Area:** `dsa/linked-list`
- **Focus:** Applied empty/single-element checks review covering singly linked list pointer updates.

### Bitmask flag extraction & shifting (boundary test cases)

- **Date:** 2026-10-04
- **Area:** `sys/bitwise`
- **Focus:** Applied boundary test cases review covering bitmask flag extraction & shifting.

### Buffered fread/fwrite error handling (empty/single-element checks)

- **Date:** 2026-10-04
- **Area:** `sys/file-io`
- **Focus:** Applied empty/single-element checks review covering buffered fread/fwrite error handling.

### Buffered fread/fwrite error handling (time/space analysis)

- **Date:** 2026-10-04
- **Area:** `sys/file-io`
- **Focus:** Applied time/space analysis review covering buffered fread/fwrite error handling.

### Array-backed stack push/pop guards (dry-run trace example)

- **Date:** 2026-10-04
- **Area:** `dsa/stack`
- **Focus:** Applied dry-run trace example review covering array-backed stack push/pop guards.

### 2D matrix transpose & boundary walk (GDB inspection commands)

- **Date:** 2026-10-04
- **Area:** `dsa/matrix`
- **Focus:** Applied GDB inspection commands review covering 2d matrix transpose & boundary walk.

### Bitmask flag extraction & shifting (concept comparison table)

- **Date:** 2026-10-04
- **Area:** `sys/bitwise`
- **Focus:** Applied concept comparison table review covering bitmask flag extraction & shifting.

### Pointer const-correctness & arithmetic (header prototype contract)

- **Date:** 2026-10-04
- **Area:** `sys/pointers`
- **Focus:** Applied header prototype contract review covering pointer const-correctness & arithmetic.

### Circular queue wraparound arithmetic (empty/single-element checks)

- **Date:** 2026-10-04
- **Area:** `dsa/queue`
- **Focus:** Applied empty/single-element checks review covering circular queue wraparound arithmetic.

### Array rotation & reversal (helper extraction notes)

- **Date:** 2026-10-04
- **Area:** `dsa/arrays`
- **Focus:** Applied helper extraction notes review covering array rotation & reversal.

### Struct padding & alignment checks (helper extraction notes)

- **Date:** 2026-10-04
- **Area:** `sys/structs`
- **Focus:** Applied helper extraction notes review covering struct padding & alignment checks.

### Singly linked list pointer updates (helper extraction notes)

- **Date:** 2026-10-04
- **Area:** `dsa/linked-list`
- **Focus:** Applied helper extraction notes review covering singly linked list pointer updates.

### Selection, insertion & merge sort traces (GDB inspection commands)

- **Date:** 2026-10-06
- **Area:** `dsa/sorting`
- **Focus:** Applied GDB inspection commands review covering selection, insertion & merge sort traces.

### Buffered fread/fwrite error handling (undefined-behavior checklist)

- **Date:** 2026-10-06
- **Area:** `sys/file-io`
- **Focus:** Applied undefined-behavior checklist review covering buffered fread/fwrite error handling.

### Leak & uninitialized-read checklists (readability notes)

- **Date:** 2026-10-06
- **Area:** `qa/valgrind`
- **Focus:** Applied readability notes review covering leak & uninitialized-read checklists.

### Bitmask flag extraction & shifting (overflow & NULL guards)

- **Date:** 2026-10-06
- **Area:** `sys/bitwise`
- **Focus:** Applied overflow & NULL guards review covering bitmask flag extraction & shifting.

### Singly linked list pointer updates (time/space analysis)

- **Date:** 2026-10-06
- **Area:** `dsa/linked-list`
- **Focus:** Applied time/space analysis review covering singly linked list pointer updates.

### Struct padding & alignment checks (reference summary)

- **Date:** 2026-10-06
- **Area:** `sys/structs`
- **Focus:** Applied reference summary review covering struct padding & alignment checks.

### Array rotation & reversal (boundary test cases)

- **Date:** 2026-10-06
- **Area:** `dsa/arrays`
- **Focus:** Applied boundary test cases review covering array rotation & reversal.

### Singly linked list pointer updates (dry-run trace example)

- **Date:** 2026-10-06
- **Area:** `dsa/linked-list`
- **Focus:** Applied dry-run trace example review covering singly linked list pointer updates.

### Array rotation & reversal (overflow & NULL guards)

- **Date:** 2026-10-06
- **Area:** `dsa/arrays`
- **Focus:** Applied overflow & NULL guards review covering array rotation & reversal.

### Array rotation & reversal (memory layout & locality)

- **Date:** 2026-10-06
- **Area:** `dsa/arrays`
- **Focus:** Applied memory layout & locality review covering array rotation & reversal.

### Heap allocation & cleanup path audits (empty/single-element checks)

- **Date:** 2026-10-06
- **Area:** `sys/malloc`
- **Focus:** Applied empty/single-element checks review covering heap allocation & cleanup path audits.

### Array rotation & reversal (reference summary)

- **Date:** 2026-10-06
- **Area:** `dsa/arrays`
- **Focus:** Applied reference summary review covering array rotation & reversal.

### Circular queue wraparound arithmetic (boundary test cases)

- **Date:** 2026-10-06
- **Area:** `dsa/queue`
- **Focus:** Applied boundary test cases review covering circular queue wraparound arithmetic.

### Singly linked list pointer updates (overflow & NULL guards)

- **Date:** 2026-10-06
- **Area:** `dsa/linked-list`
- **Focus:** Applied overflow & NULL guards review covering singly linked list pointer updates.

### Command-line argv/strtol validation (GDB inspection commands)

- **Date:** 2026-10-06
- **Area:** `sys/cli`
- **Focus:** Applied GDB inspection commands review covering command-line argv/strtol validation.

### Array rotation & reversal (GDB inspection commands)

- **Date:** 2026-10-07
- **Area:** `dsa/arrays`
- **Focus:** Applied GDB inspection commands review covering array rotation & reversal.

### Bitmask flag extraction & shifting (dry-run trace example)

- **Date:** 2026-10-07
- **Area:** `sys/bitwise`
- **Focus:** Applied dry-run trace example review covering bitmask flag extraction & shifting.

### Selection, insertion & merge sort traces (header prototype contract)

- **Date:** 2026-10-07
- **Area:** `dsa/sorting`
- **Focus:** Applied header prototype contract review covering selection, insertion & merge sort traces.

### Array rotation & reversal (time/space analysis)

- **Date:** 2026-10-07
- **Area:** `dsa/arrays`
- **Focus:** Applied time/space analysis review covering array rotation & reversal.

### Array rotation & reversal (concept comparison table)

- **Date:** 2026-10-07
- **Area:** `dsa/arrays`
- **Focus:** Applied concept comparison table review covering array rotation & reversal.

### Heap allocation & cleanup path audits (concept comparison table)

- **Date:** 2026-10-07
- **Area:** `sys/malloc`
- **Focus:** Applied concept comparison table review covering heap allocation & cleanup path audits.

### 2D matrix transpose & boundary walk (time/space analysis)

- **Date:** 2026-10-10
- **Area:** `dsa/matrix`
- **Focus:** Applied time/space analysis review covering 2d matrix transpose & boundary walk.

### Struct padding & alignment checks (memory layout & locality)

- **Date:** 2026-10-10
- **Area:** `sys/structs`
- **Focus:** Applied memory layout & locality review covering struct padding & alignment checks.

### In-place string reversal & trimming (dry-run trace example)

- **Date:** 2026-10-10
- **Area:** `dsa/strings`
- **Focus:** Applied dry-run trace example review covering in-place string reversal & trimming.

### Circular queue wraparound arithmetic (header prototype contract)

- **Date:** 2026-10-10
- **Area:** `dsa/queue`
- **Focus:** Applied header prototype contract review covering circular queue wraparound arithmetic.

### Pointer const-correctness & arithmetic (boundary test cases)

- **Date:** 2026-10-10
- **Area:** `sys/pointers`
- **Focus:** Applied boundary test cases review covering pointer const-correctness & arithmetic.

### Selection, insertion & merge sort traces (empty/single-element checks)

- **Date:** 2026-10-10
- **Area:** `dsa/sorting`
- **Focus:** Applied empty/single-element checks review covering selection, insertion & merge sort traces.

### Command-line argv/strtol validation (memory layout & locality)

- **Date:** 2026-10-10
- **Area:** `sys/cli`
- **Focus:** Applied memory layout & locality review covering command-line argv/strtol validation.

### Array rotation & reversal (undefined-behavior checklist)

- **Date:** 2026-10-10
- **Area:** `dsa/arrays`
- **Focus:** Applied undefined-behavior checklist review covering array rotation & reversal.

### Buffered fread/fwrite error handling (GDB inspection commands)

- **Date:** 2026-10-10
- **Area:** `sys/file-io`
- **Focus:** Applied GDB inspection commands review covering buffered fread/fwrite error handling.

### Leak & uninitialized-read checklists (time/space analysis)

- **Date:** 2026-10-14
- **Area:** `qa/valgrind`
- **Focus:** Applied time/space analysis review covering leak & uninitialized-read checklists.

### Buffered fread/fwrite error handling (memory layout & locality)

- **Date:** 2026-10-14
- **Area:** `sys/file-io`
- **Focus:** Applied memory layout & locality review covering buffered fread/fwrite error handling.

### In-place string reversal & trimming (concept comparison table)

- **Date:** 2026-10-14
- **Area:** `dsa/strings`
- **Focus:** Applied concept comparison table review covering in-place string reversal & trimming.

### Array rotation & reversal (dry-run trace example)

- **Date:** 2026-10-14
- **Area:** `dsa/arrays`
- **Focus:** Applied dry-run trace example review covering array rotation & reversal.

### Binary search lower/upper bounds (GDB inspection commands)

- **Date:** 2026-10-14
- **Area:** `dsa/binary-search`
- **Focus:** Applied GDB inspection commands review covering binary search lower/upper bounds.

### Buffered fread/fwrite error handling (dry-run trace example)

- **Date:** 2026-10-14
- **Area:** `sys/file-io`
- **Focus:** Applied dry-run trace example review covering buffered fread/fwrite error handling.

### 2D matrix transpose & boundary walk (empty/single-element checks)

- **Date:** 2026-10-20
- **Area:** `dsa/matrix`
- **Focus:** Applied empty/single-element checks review covering 2d matrix transpose & boundary walk.

### Leak & uninitialized-read checklists (dry-run trace example)

- **Date:** 2026-10-20
- **Area:** `qa/valgrind`
- **Focus:** Applied dry-run trace example review covering leak & uninitialized-read checklists.

### Heap allocation & cleanup path audits (helper extraction notes)

- **Date:** 2026-10-20
- **Area:** `sys/malloc`
- **Focus:** Applied helper extraction notes review covering heap allocation & cleanup path audits.

### Bitmask flag extraction & shifting (readability notes)

- **Date:** 2026-10-20
- **Area:** `sys/bitwise`
- **Focus:** Applied readability notes review covering bitmask flag extraction & shifting.

### Singly linked list pointer updates (header prototype contract)

- **Date:** 2026-10-26
- **Area:** `dsa/linked-list`
- **Focus:** Applied header prototype contract review covering singly linked list pointer updates.

### 2D matrix transpose & boundary walk (reference summary)

- **Date:** 2026-10-26
- **Area:** `dsa/matrix`
- **Focus:** Applied reference summary review covering 2d matrix transpose & boundary walk.

### Singly linked list pointer updates (undefined-behavior checklist)

- **Date:** 2026-10-26
- **Area:** `dsa/linked-list`
- **Focus:** Applied undefined-behavior checklist review covering singly linked list pointer updates.

### Struct padding & alignment checks (concept comparison table)

- **Date:** 2026-10-26
- **Area:** `sys/structs`
- **Focus:** Applied concept comparison table review covering struct padding & alignment checks.

### Array-backed stack push/pop guards (helper extraction notes)

- **Date:** 2026-10-26
- **Area:** `dsa/stack`
- **Focus:** Applied helper extraction notes review covering array-backed stack push/pop guards.

### Array-backed stack push/pop guards (readability notes)

- **Date:** 2026-10-26
- **Area:** `dsa/stack`
- **Focus:** Applied readability notes review covering array-backed stack push/pop guards.

### Pointer const-correctness & arithmetic (empty/single-element checks)

- **Date:** 2026-10-26
- **Area:** `sys/pointers`
- **Focus:** Applied empty/single-element checks review covering pointer const-correctness & arithmetic.

### 2D matrix transpose & boundary walk (readability notes)

- **Date:** 2026-11-01
- **Area:** `dsa/matrix`
- **Focus:** Applied readability notes review covering 2d matrix transpose & boundary walk.

### Array-backed stack push/pop guards (memory layout & locality)

- **Date:** 2026-11-01
- **Area:** `dsa/stack`
- **Focus:** Applied memory layout & locality review covering array-backed stack push/pop guards.

### Binary search lower/upper bounds (helper extraction notes)

- **Date:** 2026-11-01
- **Area:** `dsa/binary-search`
- **Focus:** Applied helper extraction notes review covering binary search lower/upper bounds.

### Heap allocation & cleanup path audits (readability notes)

- **Date:** 2026-11-01
- **Area:** `sys/malloc`
- **Focus:** Applied readability notes review covering heap allocation & cleanup path audits.

### In-place string reversal & trimming (reference summary)

- **Date:** 2026-11-01
- **Area:** `dsa/strings`
- **Focus:** Applied reference summary review covering in-place string reversal & trimming.

### Leak & uninitialized-read checklists (overflow & NULL guards)

- **Date:** 2026-11-07
- **Area:** `qa/valgrind`
- **Focus:** Applied overflow & NULL guards review covering leak & uninitialized-read checklists.

### Bitmask flag extraction & shifting (memory layout & locality)

- **Date:** 2026-11-07
- **Area:** `sys/bitwise`
- **Focus:** Applied memory layout & locality review covering bitmask flag extraction & shifting.

### 2D matrix transpose & boundary walk (memory layout & locality)

- **Date:** 2026-11-07
- **Area:** `dsa/matrix`
- **Focus:** Applied memory layout & locality review covering 2d matrix transpose & boundary walk.

### Clean -Wall -Wextra -Wpedantic passes (dry-run trace example)

- **Date:** 2026-11-07
- **Area:** `qa/warnings`
- **Focus:** Applied dry-run trace example review covering clean -wall -wextra -wpedantic passes.

### 2D matrix transpose & boundary walk (header prototype contract)

- **Date:** 2026-11-07
- **Area:** `dsa/matrix`
- **Focus:** Applied header prototype contract review covering 2d matrix transpose & boundary walk.

### Buffered fread/fwrite error handling (readability notes)

- **Date:** 2026-11-07
- **Area:** `sys/file-io`
- **Focus:** Applied readability notes review covering buffered fread/fwrite error handling.

### Heap allocation & cleanup path audits (header prototype contract)

- **Date:** 2026-11-07
- **Area:** `sys/malloc`
- **Focus:** Applied header prototype contract review covering heap allocation & cleanup path audits.

### Circular queue wraparound arithmetic (helper extraction notes)

- **Date:** 2026-11-16
- **Area:** `dsa/queue`
- **Focus:** Applied helper extraction notes review covering circular queue wraparound arithmetic.

### Pointer const-correctness & arithmetic (concept comparison table)

- **Date:** 2026-11-16
- **Area:** `sys/pointers`
- **Focus:** Applied concept comparison table review covering pointer const-correctness & arithmetic.

### Struct padding & alignment checks (empty/single-element checks)

- **Date:** 2026-11-16
- **Area:** `sys/structs`
- **Focus:** Applied empty/single-element checks review covering struct padding & alignment checks.

### Singly linked list pointer updates (readability notes)

- **Date:** 2026-11-16
- **Area:** `dsa/linked-list`
- **Focus:** Applied readability notes review covering singly linked list pointer updates.

### Pointer const-correctness & arithmetic (readability notes)

- **Date:** 2026-11-16
- **Area:** `sys/pointers`
- **Focus:** Applied readability notes review covering pointer const-correctness & arithmetic.

### Selection, insertion & merge sort traces (helper extraction notes)

- **Date:** 2026-11-16
- **Area:** `dsa/sorting`
- **Focus:** Applied helper extraction notes review covering selection, insertion & merge sort traces.

### Clean -Wall -Wextra -Wpedantic passes (undefined-behavior checklist)

- **Date:** 2026-11-16
- **Area:** `qa/warnings`
- **Focus:** Applied undefined-behavior checklist review covering clean -wall -wextra -wpedantic passes.

### Command-line argv/strtol validation (overflow & NULL guards)

- **Date:** 2026-11-16
- **Area:** `sys/cli`
- **Focus:** Applied overflow & NULL guards review covering command-line argv/strtol validation.

### Leak & uninitialized-read checklists (GDB inspection commands)

- **Date:** 2026-11-16
- **Area:** `qa/valgrind`
- **Focus:** Applied GDB inspection commands review covering leak & uninitialized-read checklists.

### Pointer const-correctness & arithmetic (overflow & NULL guards)

- **Date:** 2026-11-16
- **Area:** `sys/pointers`
- **Focus:** Applied overflow & NULL guards review covering pointer const-correctness & arithmetic.

### Array rotation & reversal (readability notes)

- **Date:** 2026-11-17
- **Area:** `dsa/arrays`
- **Focus:** Applied readability notes review covering array rotation & reversal.

### Pointer const-correctness & arithmetic (memory layout & locality)

- **Date:** 2026-11-17
- **Area:** `sys/pointers`
- **Focus:** Applied memory layout & locality review covering pointer const-correctness & arithmetic.

### Clean -Wall -Wextra -Wpedantic passes (concept comparison table)

- **Date:** 2026-11-17
- **Area:** `qa/warnings`
- **Focus:** Applied concept comparison table review covering clean -wall -wextra -wpedantic passes.

### Leak & uninitialized-read checklists (concept comparison table)

- **Date:** 2026-11-17
- **Area:** `qa/valgrind`
- **Focus:** Applied concept comparison table review covering leak & uninitialized-read checklists.

### Leak & uninitialized-read checklists (boundary test cases)

- **Date:** 2026-11-17
- **Area:** `qa/valgrind`
- **Focus:** Applied boundary test cases review covering leak & uninitialized-read checklists.

### Binary search lower/upper bounds (reference summary)

- **Date:** 2026-11-17
- **Area:** `dsa/binary-search`
- **Focus:** Applied reference summary review covering binary search lower/upper bounds.

### Command-line argv/strtol validation (helper extraction notes)

- **Date:** 2026-11-17
- **Area:** `sys/cli`
- **Focus:** Applied helper extraction notes review covering command-line argv/strtol validation.

### In-place string reversal & trimming (readability notes)

- **Date:** 2026-11-19
- **Area:** `dsa/strings`
- **Focus:** Applied readability notes review covering in-place string reversal & trimming.

### Selection, insertion & merge sort traces (boundary test cases)

- **Date:** 2026-11-19
- **Area:** `dsa/sorting`
- **Focus:** Applied boundary test cases review covering selection, insertion & merge sort traces.

### Command-line argv/strtol validation (header prototype contract)

- **Date:** 2026-11-19
- **Area:** `sys/cli`
- **Focus:** Applied header prototype contract review covering command-line argv/strtol validation.

### Binary search lower/upper bounds (undefined-behavior checklist)

- **Date:** 2026-11-19
- **Area:** `dsa/binary-search`
- **Focus:** Applied undefined-behavior checklist review covering binary search lower/upper bounds.

### Array-backed stack push/pop guards (time/space analysis)

- **Date:** 2026-11-19
- **Area:** `dsa/stack`
- **Focus:** Applied time/space analysis review covering array-backed stack push/pop guards.

### Binary search lower/upper bounds (readability notes)

- **Date:** 2026-11-19
- **Area:** `dsa/binary-search`
- **Focus:** Applied readability notes review covering binary search lower/upper bounds.

### Clean -Wall -Wextra -Wpedantic passes (helper extraction notes)

- **Date:** 2026-11-19
- **Area:** `qa/warnings`
- **Focus:** Applied helper extraction notes review covering clean -wall -wextra -wpedantic passes.

### Bitmask flag extraction & shifting (header prototype contract)

- **Date:** 2026-11-19
- **Area:** `sys/bitwise`
- **Focus:** Applied header prototype contract review covering bitmask flag extraction & shifting.

### Array-backed stack push/pop guards (header prototype contract)

- **Date:** 2026-11-19
- **Area:** `dsa/stack`
- **Focus:** Applied header prototype contract review covering array-backed stack push/pop guards.

### Circular queue wraparound arithmetic (overflow & NULL guards)

- **Date:** 2026-11-23
- **Area:** `dsa/queue`
- **Focus:** Applied overflow & NULL guards review covering circular queue wraparound arithmetic.

### 2D matrix transpose & boundary walk (dry-run trace example)

- **Date:** 2026-11-23
- **Area:** `dsa/matrix`
- **Focus:** Applied dry-run trace example review covering 2d matrix transpose & boundary walk.

### Binary search lower/upper bounds (dry-run trace example)

- **Date:** 2026-11-23
- **Area:** `dsa/binary-search`
- **Focus:** Applied dry-run trace example review covering binary search lower/upper bounds.

### Array-backed stack push/pop guards (boundary test cases)

- **Date:** 2026-11-23
- **Area:** `dsa/stack`
- **Focus:** Applied boundary test cases review covering array-backed stack push/pop guards.

### Binary search lower/upper bounds (concept comparison table)

- **Date:** 2026-11-23
- **Area:** `dsa/binary-search`
- **Focus:** Applied concept comparison table review covering binary search lower/upper bounds.

### Struct padding & alignment checks (header prototype contract)

- **Date:** 2026-11-23
- **Area:** `sys/structs`
- **Focus:** Applied header prototype contract review covering struct padding & alignment checks.

### Pointer const-correctness & arithmetic (dry-run trace example)

- **Date:** 2026-11-23
- **Area:** `sys/pointers`
- **Focus:** Applied dry-run trace example review covering pointer const-correctness & arithmetic.

### Buffered fread/fwrite error handling (header prototype contract)

- **Date:** 2026-11-27
- **Area:** `sys/file-io`
- **Focus:** Applied header prototype contract review covering buffered fread/fwrite error handling.

### Array rotation & reversal (empty/single-element checks)

- **Date:** 2026-11-27
- **Area:** `dsa/arrays`
- **Focus:** Applied empty/single-element checks review covering array rotation & reversal.

### Circular queue wraparound arithmetic (readability notes)

- **Date:** 2026-11-27
- **Area:** `dsa/queue`
- **Focus:** Applied readability notes review covering circular queue wraparound arithmetic.

### Selection, insertion & merge sort traces (reference summary)

- **Date:** 2026-11-27
- **Area:** `dsa/sorting`
- **Focus:** Applied reference summary review covering selection, insertion & merge sort traces.

### Clean -Wall -Wextra -Wpedantic passes (boundary test cases)

- **Date:** 2026-11-27
- **Area:** `qa/warnings`
- **Focus:** Applied boundary test cases review covering clean -wall -wextra -wpedantic passes.

### Struct padding & alignment checks (boundary test cases)

- **Date:** 2026-11-27
- **Area:** `sys/structs`
- **Focus:** Applied boundary test cases review covering struct padding & alignment checks.

### Heap allocation & cleanup path audits (undefined-behavior checklist)

- **Date:** 2026-11-27
- **Area:** `sys/malloc`
- **Focus:** Applied undefined-behavior checklist review covering heap allocation & cleanup path audits.

### 2D matrix transpose & boundary walk (boundary test cases)

- **Date:** 2026-12-26
- **Area:** `dsa/matrix`
- **Focus:** Applied boundary test cases review covering 2d matrix transpose & boundary walk.

### Struct padding & alignment checks (readability notes)

- **Date:** 2026-12-26
- **Area:** `sys/structs`
- **Focus:** Applied readability notes review covering struct padding & alignment checks.

### Bitmask flag extraction & shifting (helper extraction notes)

- **Date:** 2026-12-26
- **Area:** `sys/bitwise`
- **Focus:** Applied helper extraction notes review covering bitmask flag extraction & shifting.

### Selection, insertion & merge sort traces (time/space analysis)

- **Date:** 2026-12-26
- **Area:** `dsa/sorting`
- **Focus:** Applied time/space analysis review covering selection, insertion & merge sort traces.

### In-place string reversal & trimming (time/space analysis)

- **Date:** 2026-12-26
- **Area:** `dsa/strings`
- **Focus:** Applied time/space analysis review covering in-place string reversal & trimming.

### Singly linked list pointer updates (boundary test cases)

- **Date:** 2026-12-26
- **Area:** `dsa/linked-list`
- **Focus:** Applied boundary test cases review covering singly linked list pointer updates.

### Array-backed stack push/pop guards (GDB inspection commands)

- **Date:** 2026-12-26
- **Area:** `dsa/stack`
- **Focus:** Applied GDB inspection commands review covering array-backed stack push/pop guards.

### 2D matrix transpose & boundary walk (undefined-behavior checklist)

- **Date:** 2026-12-26
- **Area:** `dsa/matrix`
- **Focus:** Applied undefined-behavior checklist review covering 2d matrix transpose & boundary walk.

### Pointer const-correctness & arithmetic (time/space analysis)

- **Date:** 2026-12-26
- **Area:** `sys/pointers`
- **Focus:** Applied time/space analysis review covering pointer const-correctness & arithmetic.

### Clean -Wall -Wextra -Wpedantic passes (header prototype contract)

- **Date:** 2026-12-26
- **Area:** `qa/warnings`
- **Focus:** Applied header prototype contract review covering clean -wall -wextra -wpedantic passes.

### Bitmask flag extraction & shifting (undefined-behavior checklist)

- **Date:** 2026-12-26
- **Area:** `sys/bitwise`
- **Focus:** Applied undefined-behavior checklist review covering bitmask flag extraction & shifting.

