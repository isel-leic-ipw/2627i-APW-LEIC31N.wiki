
# Lesson 01 (_07-09-2026 (G.2.07)_) - Presentation

**Summary**

- Course presentation -- IPW
- Course and Class Resources

- Technologies (in the following order and weight):
  1. Javascript (75%)
  2. HTTP (20%)
  3. HTML e CSS (with user interface) (5%)

- Web Application = HTTP Server (2, can be 1) + Browser Client (3, 2, 1)
  E.g .net, kotlin, Java or Spring (em Daw)

---
**Resources**

- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N)
- [Wiki](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/wiki)

---

# Lesson 02 (_09-09-2026 (G.2.07)_) - JavaScript language: Introduction

**Summary**

- V8 JavaScript Engine -- open-source virtual machine project by Google, an integral part of the Chrome browser, released in 2008.
- **V8** as a **managed execution environment**, with the same characteristics as other environments such as the JVM or the CLR.
- Components are distributed as JavaScript source code. JavaScript can also be seen as an **intermediate language**, targeted by compilers of languages such as Scala or Clojure, among others.
- The Node.js environment combines the **V8 virtual machine + a model for component distribution and reuse** -- the **NPM** package manager.

- Standard for a scripting language: **ECMA-262**.

- Historical evolution of JavaScript, from its appearance in 1995 as a scripting language for the browser up to ECMAScript 6.

- Development environment:
  - Editor, e.g. Visual Studio Code, Notepad++, IntelliJ, etc.
  - `use strict` mode
  - **ESLint** -- JavaScript linter

- Characteristics of JavaScript as a programming language: dynamic, functional, untyped and interpreted.

- Scopes:
  - `let` and `const` -- variables that **CANNOT** be used outside the block where they were declared. _Temporal Dead Zone_
  - `var` -- scoped to the function where it is declared. Recommendation: do **NOT** use.
- ECMAScript edition 6 type system: `Object` and **primitives** (everything that is not an `Object`).
- Primitive types: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
- `typeof` and `instanceof` operators.
- **Template strings** -- support for _expression interpolation_ `=>` `${expression}`

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20260909_182538UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/4d1b974)
- [Wiki](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/wiki)

---

# Lesson 03 (_14-09-2026 (G.2.07)_) - JavaScript objects, arrays and functions

**Summary**

- JavaScript has **no ahead-of-time compilation**; the runtime does **JIT** compilation, so every error - syntax or behaviour - shows up only at **runtime**.
- The set of types is **fixed**: `number`, `boolean`, `string`, `undefined`, plus `object`, `array` and `function`. There is no `char`, and `number` is subject to precision loss. `typeof null` returning `"object"` is a historical quirk.
- String literals may be delimited by `"`, `'` or backticks; **template strings** allow `${expression}` interpolation instead of repeated concatenation.
- JavaScript has **objects but no classes** - it is *object-based*, not object-oriented, and builds on **prototypes**. Contrast with Kotlin, where a class restricts what an instance may contain.
- Names are **bindings**: an association between a name and a value. Variables hold **references**, so assigning one variable to another copies the reference, not the object. Strings are **immutable**.
- Key definition: **an object is a dynamic container of bindings** - an associative container of name/value pairs.
  - Properties are added by assignment and removed with `delete`.
  - Writing a non-existent property **creates** it; reading one returns `undefined` and creates nothing.
  - Trade-off: no single place in the code states which properties an object has.
- Objects nest to arbitrary depth. `JSON` (**JavaScript Object Notation**) therefore needs no mapping work in JavaScript, unlike strongly typed languages.
- Two access notations:
  - **Dot** (`obj.name`) - the property name written literally.
  - **Subscript** (`obj["name"]`) - the expression is evaluated and converted to a string.
  - Subscript is **mandatory** when the name is only known at runtime, or is not a valid identifier (e.g. `"num $ x"`).
- **An array is an object** whose elements are properties named by their numeric index - which is why only subscript notation reaches them.
  - `length` is the highest assigned index **plus one**, so a far-off index creates a **sparse** array.
  - Assigning to `length` truncates; `a.length = 0` clears the array and the values do not come back.
  - Named properties can be added to an array but are **not counted** by `length`.
- Iteration forms: `for...in` binds the **name** of each enumerable property (including an array's indices and its extra named properties); `for...of` iterates **values** of iterables; `Object.keys()`, `Object.values()` and `Object.getOwnPropertyNames()` return arrays.
- **A function is an object**, so properties can be added to it. It **always returns something** - the value after `return`, or `undefined`.
- **Arity is not enforced**: missing parameters are `undefined`, extra arguments are simply unnamed. Parameters exist only to give names to arguments.
- **Implicit conversions** are the language's most dangerous feature: `+` concatenates strings, `true + true` is `2`, non-numeric operands yield `NaN`, objects convert through `[object Object]`. Validation a compiler would do for free becomes the programmer's job.
- Variable arity through the **rest parameter** `...args`, which must come last and collects the remaining arguments into an array; the legacy `arguments` object is discouraged.
- **Methods are properties whose value is a function**: `o.p1 = add` binds the function object, `o.p1 = add(...)` binds its return value. Because the binding is mutable, overwriting a method breaks every later call, far from where the mistake was made.
- Functions can be defined inside functions, passed as arguments and returned - giving **higher-order functions**: code parameterized by code, and code that generates code. Present in JavaScript since 1996.
- Closing note: in an **asynchronous** environment, the order of statements in a file expresses neither the order nor the timing of execution.

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20260914_202335UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/26d3bb2)
- [Wiki](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/wiki)

---

# Lesson 04 (_16-09-2026 (G.2.07)_) - Higher-order functions and closures

**Summary**

- Functions are **first-class citizens**: a function is an object, so it can be stored in variables, passed as an argument and returned, exactly like a `number`, `string` or array.
- Passing a function reference (`foo(f)`) differs from passing the **result of a call** (`foo(f())`), which evaluates `f` first.
- **Literal** vs constructor notation: `"abc"` / `new String(...)`, `[]` / `new Array()`, `{}` / `new Object()`; function literals follow the same idea.
- The function name is **optional**. An anonymous function passed inline is only usable at the call site; a named function expression assigned to a variable can be invoked two ways.
- **Parameterizing code with code**: the algorithm is fixed, the varying part is supplied by the caller as a function - e.g. the comparison criterion of a sort.
- Comparison with **Java**, which has no standalone functions: code is passed by handing over an object, more ceremony than a plain function value.
- Hand-built `filter` as the motivating example - the loop and result array are fixed, the condition varies.
  - **Predicate**: the conventional name for a function taking an element and returning a `boolean`.
  - The same `filter` then reused over arrays of numbers, strings and objects.
- **Arrow functions** as syntactic sugar: no `function` keyword, parentheses optional for a single parameter, braces and `return` omitted for a single-expression body. Returning an object literal needs braces plus an explicit `return`.
- Standard callbacks receive **three arguments** - element, index and the array itself - and the caller may simply not declare the ones it does not need.
- Built-in `Array` methods: `filter`, `map`, `sort`, `forEach`, `find`, `every`, `some`, `flat`, `fill`, `push`. Some return a new array, some a single value (`find`, `every`, `some`), some nothing (`forEach`).
- Being **methods of `Array`** enables **chaining** (`students.filter(...).map(...)`), which reads in execution order, unlike nested standalone calls evaluated inside-out.
- `reduce` as the most general operation: the callback receives `(accumulator, currentValue, index)` plus an optional initial value; without it the first element seeds the accumulator. `filter`, `map` and `sum` implemented on top of it.
- **Closures**: a function defined inside another keeps access to the enclosing function's parameters and locals even after the outer function has returned.
  - The context escapes by returning the inner function, returning an object holding functions, or assigning it to an outer variable.
  - Closure state is **mutable and shared** by all functions declared in the same scope; each call to the outer function creates a **new, independent** closure.
  - Nested functions see the closures of **all** enclosing functions.
- Teaser for **asynchronous programming**: closures preserve the state captured when an async operation started, and non-blocking I/O is what makes better use of the processor.

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20260916_182150UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/4ea7eb3)
- [Wiki](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/wiki)

---
