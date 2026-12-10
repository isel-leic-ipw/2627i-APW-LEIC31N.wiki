- [Lesson 01 - Presentation](#lesson-01---presentation)
- [Lesson 02 - JavaScript language: Introduction](#lesson-02---javascript-language-introduction)
- [Lesson 03 - JavaScript objects, arrays and functions](#lesson-03---javascript-objects-arrays-and-functions)
- [Lesson 04 - Higher-order functions and closures](#lesson-04---higher-order-functions-and-closures)
- [Lesson 05 - JavaScript modules and unit testing](#lesson-05---javascript-modules-and-unit-testing)
- [Lesson 06 - Asynchronous programming: callbacks and promises](#lesson-06---asynchronous-programming-callbacks-and-promises)
- [Lesson 09 - HTTP, fetch and caching API responses](#lesson-09---http-fetch-and-caching-api-responses)
- [Lesson 10 - async/await and Promise combinators](#lesson-10---asyncawait-and-promise-combinators)
- [Lesson 11 - Web architecture and HTTP](#lesson-11---web-architecture-and-http)
- [Lesson 12 - Designing a Web API: OpenAPI and Express](#lesson-12---designing-a-web-api-openapi-and-express)
- [Lesson 13 - Express: routes, request/response and middlewares](#lesson-13---express-routes-requestresponse-and-middlewares)
- [Lesson 14 - Assignment 2, application modules and dependency injection](#lesson-14---assignment-2-application-modules-and-dependency-injection)
- [Lesson 15 - API authentication: Bearer tokens and middleware](#lesson-15---api-authentication-bearer-tokens-and-middleware)
- [Lesson 16 - Practical class: support for Assignment 2](#lesson-16---practical-class-support-for-assignment-2)
- [Lesson 17 - Error handling: application errors and HTTP errors](#lesson-17---error-handling-application-errors-and-http-errors)
- [Lesson 18 - Express Router and module refactoring](#lesson-18---express-router-and-module-refactoring)
- [Lesson 19 - HTML and CSS fundamentals](#lesson-19---html-and-css-fundamentals)
- [Lesson 20 - CSS selectors, values and Bootstrap](#lesson-20---css-selectors-values-and-bootstrap)
- [Lesson 21 - Serving HTML with Express: static files and template engines](#lesson-21---serving-html-with-express-static-files-and-template-engines)
- [Lesson 22 - Template engines with Handlebars and HTML forms](#lesson-22---template-engines-with-handlebars-and-html-forms)
- [Lesson 24 - Website routes, HTML forms and the POST/Redirect/GET pattern](#lesson-24---website-routes-html-forms-and-the-postredirectget-pattern)
- [Lesson 25 - HTML file uploads, REST origins and HTTP cookies](#lesson-25---html-file-uploads-rest-origins-and-http-cookies)
- [Lesson 26 - Assignment 2 evaluation and Assignment 3 status](#lesson-26---assignment-2-evaluation-and-assignment-3-status)
- [Lesson 27 - Client-side JavaScript: the DOM and browser events](#lesson-27---client-side-javascript-the-dom-and-browser-events)

# Lesson 01 - Presentation

_07-09-2026 (E.1.08)_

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

---

# Lesson 02 - JavaScript language: Introduction

_09-09-2026 (E.1.08; G.0.18 LS4)_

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

---

# Lesson 03 - JavaScript objects, arrays and functions

_14-09-2026 (E.1.08)_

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

---

# Lesson 04 - Higher-order functions and closures

_16-09-2026 (E.1.08; G.0.18 LS4)_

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

---

# Lesson 05 - JavaScript modules and unit testing

_21-09-2026 (E.1.08)_

**Summary**

- Original JavaScript was designed for small scripts embedded in HTML pages: no notion of **module**, and several script files were effectively one single program sharing a **single global scope**.
  - Consequences: name collisions between files and third-party code, and global variables silently overwritten.
- **Copy-paste** as the naive reuse technique and why it does not scale: each copy evolves independently and new versions of the original code must be copied again.
- Demo (`singlemodule.js`): two "libraries" in one file both define `addAll` - one sums its integer arguments, the other sums the integer property values of an object - and the **last declaration wins**.
- Module systems in the JavaScript ecosystem:
  - **CommonJS** (`require`), created by Node.js (Ryan Dahl, 2009) because the language had none; not a standard and not supported by browsers.
  - **ECMAScript Modules (ESM)**, standardised in **ES6 (2015)**, supported by Node.js and by browsers - the one used in this course.
  - The Node.js documentation shows both forms (CJS / ESM) for every core module (e.g. `fs`).
- File extensions: `.mjs` marks an ES module, `.js` a classic script (alternatively, `"type": "module"` in `package.json`); recent Node.js versions already detect ESM syntax in `.js` files.
- Splitting the example into `module1.mjs`, `module2.mjs` and `app.js`:
  - Each module has its **own scope**: top-level variables with the same name in different modules do not interfere.
  - Everything is **private by default**; only symbols marked with `export` (functions, variables, objects) are visible outside.
  - `import { add, addAll } from './module1.mjs'` imports only the named symbols needed.
  - Importing two symbols with the same name fails with *"Identifier 'addAll' has already been declared"*; solved with a local **alias**: `import { addAll as addAllObject } from './module2.mjs'`. The alias only renames the symbol in the importing module.
  - Importing a symbol the module no longer exports fails with *"The requested module does not provide an export named ..."*.
- **Encapsulation**: in ESM a symbol is either public or private - unlike OO languages (`protected`, package/assembly visibility) - and namespaces/packages in OO languages solve the same name-collision problem.
- Exported symbols form a **contract**: adding new exports or changing the implementation without changing behaviour is fine; renaming or removing exports breaks clients.
- **Divide and conquer**: long functions become impossible to change; a function that is hard to name is doing too much and should be split.
  - Every `if` at least doubles the paths to test; pure, single-path functions are the easiest to test.
  - Well-designed code is easy to test - hard-to-test code is a sign of bad design.
- **Unit tests** as the first client of a module; "unit" refers to what is tested (a function, a method, a class), not to the framework used. Test doubles for external dependencies such as databases.
- **Package management**: `npm` (Node Package Manager) installs packages from the central registry; a **package** can be made of several modules.
  - `package.json` describes the package: `dependencies`, `devDependencies`, `scripts`.
  - `node_modules/` holds direct and **transitive** dependencies (25 folders just for `mocha`) and is never committed - `pnpm install` / `npm install` restores it from `package.json`.
  - **`pnpm`** (`npm install -g pnpm`, the only global install needed) stores each package version once per machine and links it into projects, avoiding duplicated `node_modules`.
  - `--save-dev` / `-D` adds a **dev dependency** (needed only for development, e.g. test frameworks).
- Testing with **Mocha**:
  - Tests live in a `test/` folder by convention and should be organised in several files like any other code.
  - `describe(name, fn)` groups tests (can be nested); `it(name, fn)` defines a test - functions passed as arguments and called by Mocha.
  - `"test": "mocha"` script in `package.json`, run with `pnpm test`.
  - Mocha does not include assertions: Node's built-in `node:assert` (`assert.equal(actual, expected)`) or **Chai**'s BDD style (`expect(addAll(1,2,3,4,5)).to.equal(15)`, chains like `to.be.an('array').that.does.not.include(3)`).
  - A failed assertion throws and the test report shows expected vs actual values.
- Expected in the assignments: unit tests covering valid and invalid parameters and **boundary values** (e.g. an empty array or no arguments).

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20260921_202551UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/69572a8)
- [A brief history of ES Modules](https://dev.to/dodson/a-brief-history-of-es-modules-2fld)

---

# Lesson 06 - Asynchronous programming: callbacks and promises

_23-09-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Introduced the concept of synchronous vs asynchronous processing in the context of modern multi-core CPUs
- Explained JavaScript's single-threaded execution model and why all I/O operations in Node.js are asynchronous
- Demonstrated the callback pattern as the original async mechanism in Node.js
- Introduced Promises as the modern standard for async programming in JavaScript
- Showed promise chaining with `.then()` and error handling with `.catch()`
- Demonstrated closures as a tool to preserve context across async operations
- Previewed `async`/`await` as a future topic

**Topics Covered**

- Why CPU clock speeds have plateaued and manufacturers moved to multi-core architectures
- Synchronous vs asynchronous processing: definitions, tradeoffs, and real-world analogies
- JavaScript's single-threaded model: one thread of execution, no blocking operations
- The event loop: FIFO queue for async operation results, non-interruptible code execution
- Callback pattern: passing a function to an async operation to be called on completion
- Node.js filesystem module: sync and callback variants of `readFile`
- Promises: pending, fulfilled, and rejected states
- `.then()` chaining: each `.then()` returns a new Promise, enabling sequential async pipelines
- Promise flattening: when a `.then()` callback returns a Promise, JavaScript unwraps it automatically
- Closures in async code: using a factory function to capture context at the time an async operation is initiated
- `fetch()` API: returns a `Promise<Response>`, `.json()` returns a `Promise<Object>`
- `catch()` for error handling on rejected Promises
- Practical demo: fetching multiple Chuck Norris API jokes concurrently with indexed context via closures
- Rule of thumb for lambdas: use only when the function body is a single expression and used in one place only

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20260923_181735UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/2e2e2e3)

---

# Lesson 09 - HTTP, fetch and caching API responses

_07-10-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Reviewed Promises and the native `fetch` function in Node.js for making HTTP requests
- Introduced HTTP as a protocol for transferring content (HTML, JSON, images, CSS, JS, etc.)
- Demonstrated the RAWG Games API: obtaining an API key, listing games, filtering with query string parameters (`page`, `page_size`), and fetching individual game details
- Built a custom `myFetch` wrapper module to intercept and cache API responses in memory
- Extended the cache to persist data to a JSON file using `fs` module (`readFile`, `writeFile`, `existsSync`)
- Discussed `Promise.resolve()` and `Promise.reject()` for wrapping already-resolved values
- Introduced the concept of mocking/caching external APIs during development to avoid hitting rate limits

**Topics Covered**

- HTTP protocol basics: requests, responses, URIs, content types
- Browser Developer Tools: Network tab, observing HTTP requests (a single page load triggered 89 requests)
- JSON format: definition, role as a data transfer format, `JSON.parse()` and `JSON.stringify()`
- `fetch` API: returns a `Promise<Response>`, `response.json()` also returns a Promise
- Promise chaining with `.then()`, returning promises through chains
- RAWG Games API: endpoint `/games`, query string parameters, pagination, game detail endpoint `/games/{id}`
- Building a `myFetch` module as a Decorator/Interceptor pattern over native `fetch`
- In-memory cache using a plain JavaScript object as a key-value map (URL as key)
- `Promise.resolve(value)` to wrap a cached object back into a Promise
- File system persistence: `fs.readFile`, `fs.writeFile`, `fs.existsSync` (sync only for startup/shutdown)
- Top-level `await` in ES modules for initializing the cache before the module is used
- Rate limiting problem: a student exhausted daily API quota and had to wait 24 hours, motivating the caching solution
- Pending-promise cache as a solution to duplicate concurrent requests for the same resource

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261007_181817UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/c6853fa)

---

# Lesson 10 - async/await and Promise combinators

_12-10-2026 (E.1.08)_

**Summary**

- Reviewed the caching implementation built in the previous lesson, using two caches: one for resolved objects and one for pending requests.
- Introduced `async`/`await` as syntactic sugar over Promises, demonstrating how to rewrite Promise chains using the alternative syntax.
- Warned about the pitfalls of `async`/`await`, particularly the risk of serializing asynchronous operations unintentionally.
- Covered `Promise.all` and `Promise.any` as cases where direct Promise API usage is necessary.
- Demonstrated how to wrap a callback-based API (`setTimeout`) into a Promise by manually constructing one with `new Promise(resolve, reject)`.
- Introduced HTTP fundamentals: the request/response model, message format, HTTP methods, status code series, and a brief history of the web and HTTP.

**Topics Covered**

- Caching strategy: resolved objects cache + pending requests cache to avoid duplicate network calls
- `async`/`await` syntax: rewriting `.then()`/`.catch()` chains in a more readable style
- `async` functions always return a Promise, even when returning a plain value
- Risk of unintentional serialization when using `await` sequentially on independent async operations
- `Promise.all(arrayOfPromises)`: resolves with an array of results when all promises resolve
- `Promise.any(arrayOfPromises)`: resolves with the result of the first promise to resolve
- Cases where `async`/`await` cannot replace the Promise API directly (e.g., launching concurrent operations)
- Manually creating a Promise with `new Promise((resolve, reject) => ...)` for callback-based APIs
- Wrapping `setTimeout` into a `delay(ms)` function that returns a Promise
- ES module exports: named exports vs. default export, and how to import each
- HTTP as an application-layer protocol over TCP; HTTPS adds TLS for encryption
- HTTP request format: method, URI, HTTP version, headers, blank line, optional body
- HTTP response format: version, status code, reason string, headers, blank line, body
- HTTP methods: `GET`, `POST`, `PUT`, `DELETE` and their semantic meanings
- Status code series: 2xx success, 3xx redirection, 4xx client error, 5xx server error
- Common codes: 200 OK, 201 Created, 404 Not Found, 500 Internal Server Error
- Brief history: ARPANET, Tim Berners-Lee at CERN, HTML, HTTP, and the web browser
- Distinction between the internet (network infrastructure) and the web (information system on top)
- Next session: building an HTTP API for the course application based on HTTP principles

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261012_201532UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/fbd3ca9)

---

# Lesson 11 - Web architecture and HTTP

_14-10-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Lesson 11 of IPW, focused on the fundamentals of the web architecture and HTTP
- Covered the TCP/IP stack, its layers, and where HTTP fits as an application-layer protocol
- Introduced the W3C, its history, and the Architecture of the World Wide Web document
- Explained the three pillars of the web: Identification (URIs), Interaction (HTTP), and Data Formats
- Detailed URI structure, the difference between URLs and URNs, and the importance of stable URIs
- Covered HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) and their semantics
- Explained the stateless nature of HTTP and how cookies/tokens compensate for it
- Introduced the concepts of safe and idempotent methods, and their practical importance in networked applications
- Briefly mentioned Roy Thomas Fielding and the origin of REST principles

**Topics Covered**

- TCP/IP stack: a suite of protocols supporting the internet, named after two of its protocols (TCP and IP)
  - Layers: physical/link, internet (IP), transport (TCP, UDP), application (HTTP, etc.)
  - IPv4: 32-bit addresses (2^32 total); IPv6: 128-bit addresses (2^128 total), introduced due to IPv4 exhaustion
- HTTP as an application-layer protocol
  - Stateless: the server retains no memory of past interactions
  - Statelessness chosen for scalability, simplicity, performance, and fault tolerance
  - Cookies and tokens used to maintain session state at the application level
- W3C (World Wide Web Consortium)
  - Founded in 1994 by Tim Berners-Lee, three years after the first web implementation (1991)
  - Defines standards for web technologies
  - Published "Architecture of the World Wide Web" (2004)
- Three pillars of the web (per W3C Architecture document)
  - Identification: resources identified by URIs (Uniform Resource Identifiers)
  - Interaction: HTTP as the communication protocol between client and server
  - Data Formats: representations returned by the server (HTML, JSON, XML, images, etc.)
- URIs, URLs, and URNs
  - URI: generic identifier for a resource; two subsets are URL and URN
  - URL (Uniform Resource Locator): identifies a resource by its location; all URLs are URIs
  - URN (Uniform Resource Name): identifies a resource by name, without specifying location
    - Examples: ISBN numbers, email addresses, phone numbers
  - URL structure: scheme + `://` + host/domain + optional port + path + optional query string + optional fragment
  - Default ports: HTTP = 80, HTTPS = 443
  - "Cool URIs don't change": URIs should be stable; servers should respond with 301/308 if a resource moves
  - URIs should never contain mutable resource data (e.g., use opaque IDs or GUIDs, not names)
- Resource vs. Representation
  - A resource is an abstract conceptual entity identified by a URI
  - The server returns a representation of the resource (JSON, HTML, etc.), not the resource itself
- HTTP Methods and their semantics
  - `GET`: retrieve a representation; must not alter server state; safe and idempotent
  - `DELETE`: remove the resource; idempotent; the URI must never be reused for a different resource
  - `PUT`: fully replace a resource at a known URI; idempotent; can also create if URI is deterministic
  - `PATCH`: partial update of a resource; not idempotent by default
  - `POST`: submit data to a parent resource to create a new child; not idempotent; server returns the new resource URI
- Safe vs. idempotent methods
  - Safe: execution is read-only, no server-side state changes; only `GET` (and `HEAD`, `OPTIONS`) qualify
  - Idempotent: repeating the same request N times produces the same server state as doing it once
    - `GET`, `PUT`, `DELETE` are idempotent; `POST` is not
  - Practical importance: in unreliable networks, clients can safely retry idempotent requests automatically
    - If a response is not received, it is unknown whether the request or the response was lost
    - For idempotent methods, retrying is safe; for `POST`, retrying risks creating duplicate resources
- Roy Thomas Fielding and REST
  - Co-author of the HTTP/1.1 specification (published 1999)
  - REST principles defined in Chapter 5 of his doctoral thesis (approximately 2000)
  - REST formalised architectural constraints already implicit in HTTP that the industry was not following

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261014_183518UTC-Meeting%20Recording.mp4)
- [Gemini session](https://share.gemini.google/M6tGSkNQqMyM)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N)

---

# Lesson 12 - Designing a Web API: OpenAPI and Express

_19-10-2026 (E.1.08)_

**Summary**

- Introduction to Web APIs: resources, URIs, and HTTP methods
- Defining API resources and operations for a Shopping List application
- Introduction to OpenAPI specification and its relation to Swagger
- Practical setup of a Node.js project using the Express framework
- Registering routes in Express corresponding to the defined API resources

**Topics Covered**

- Web API fundamentals
  - Resources identified by URIs
  - HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) map to operations on resources
  - Three pillars of the web: identification (URI), interaction (HTTP), format (JSON)
- Resource design for the Shopping List API
  - Three resource types: lists (`/lists`), a single list (`/lists/:listId`), list items (`/lists/:listId/items`), a single item (`/lists/:listId/items/:itemId`), and a toggle resource (`/lists/:listId/items/:itemId/toggle`)
  - Subjects in functional requirements map to resources; verbs map to operations
  - Some resources are implicit (e.g., "items of a list" as a container resource)
- HTTP method semantics
  - `POST` to a container resource creates a new child resource
  - `PUT` replaces a resource in full; requires knowing the URI beforehand
  - `DELETE` on a container would delete the container, not its children
  - Toggle state change uses `POST` because no prior state knowledge is needed
- OpenAPI specification
  - Originally the Swagger Specification, donated to the Linux Foundation in 2015, now the OpenAPI standard
  - Describes resources, valid operations, request bodies, and response schemas
  - Supported in YAML and JSON; YAML preferred for readability
  - Enables auto-generated documentation, client code generation, and API mocking
  - First deliverable when building or consuming any Web API
- Express framework setup
  - `pnpm init` creates `package.json`
  - Express wraps the built-in Node.js `http` module with higher-level routing
  - Use ES Modules (`import`) instead of CommonJS (`require`)
  - `app.get(path, handler)`, `app.post(...)`, `app.put(...)`, `app.delete(...)` register routes
  - Express uses colon syntax for path parameters (e.g., `:listId`)
  - Unregistered paths automatically return 404
- API operations defined (9 total)
  - `GET /lists`: retrieve all lists
  - `POST /lists`: create a list
  - `GET /lists/:listId`: retrieve a single list
  - `PUT /lists/:listId`: update a list
  - `DELETE /lists/:listId`: delete a list
  - `POST /lists/:listId/items`: add an item to a list
  - `DELETE /lists/:listId/items/:itemId`: remove an item
  - `POST /lists/:listId/items/:itemId/toggle`: toggle item purchased state
- Next steps
  - Implement the handler functions registered today
  - Second assignment (group project) releasing this week; builds on these concepts

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261019_202115UTC-Meeting%20Recording.mp4)
- [Gemini session](https://share.gemini.google/fBunIkUEWeRR)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/0370258)
- [Shopping List App](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/57d5b9d)

---

# Lesson 13 - Express: routes, request/response and middlewares

_21-10-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Introduced Express.js as a high-level framework built on top of Node's native HTTP module
- Explained what defines a web application (HTTP protocol, URI identification, media types)
- Covered Express routing: combining HTTP method and path pattern to register handler functions
- Demonstrated the request/response cycle and the obligation to always send a response
- Introduced middlewares: what they are, how they chain, and how to register them globally or per route
- Configured the built-in `express.json()` middleware to parse JSON request bodies
- Accessed request data from body, path parameters, and query string
- Introduced `nodemon` for automatic server restarts during development
- Introduced the REST Client VS Code plugin as a lightweight alternative to Postman/Bruno
- Refactored code by separating route handlers into a dedicated `api.js` module

**Topics Covered**

- Definition of a web application: uses HTTP, URI-based resource identification, and media types
- Node's native `http` module as the foundation for both HTTP client and server roles
- Express as a server-side framework; `fetch` as the native HTTP client function
- Framework vs. library: inversion of control, Express owns the main flow after `listen()`
- Express routing: `app.get()`, `app.post()`, `app.put()`, `app.delete()` with path patterns
- Variable path segments (e.g. `/lists/:listId`) and accessing them via `request.params`
- Accessing query string parameters via `request.query`
- Accessing request headers via `request.get('header-name')`
- Accessing the request body via `request.body` after configuring `express.json()`
- Middleware concept: functions receiving `(req, res, next)`, must call `next()` or send a response
- `app.use()` for global middleware registration; middleware order matters
- Built-in middlewares: `express.json()` (JSON bodies) and `express.urlencoded()` (HTML form bodies)
- Third-party middlewares for other formats (e.g. `cookie-parser`)
- `nodemon`: monitors files and restarts the server automatically on changes
- REST Client VS Code plugin: sends raw HTTP requests from `.http` files, shareable with the team
- Bruno as an alternative to Postman: each request stored as an individual file, Git-friendly
- API skeleton with 5 resources and 8 routes, all handlers returning placeholder responses
- Code organisation: extracting route handlers into `api.js`, keeping `server.js` focused on setup

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261021_181457UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/966cab7)

---

# Lesson 14 - Assignment 2, application modules and dependency injection

_26-10-2026 (E.1.08)_

**Summary**

- Lesson 14 of APW covered the second assignment (Games API / My Entertainment Registry), dependency injection, and module structure for Node.js/Express applications.
- The assignment requires building a REST API using Node.js, Express, and the RAWG Video Games Database API, with data managed in memory for this first phase.
- The instructor demonstrated how to structure the application into distinct modules (server, web API, services, data) and explained why HTTP concerns must stay out of the services layer.
- Dependency injection was introduced as a technique to decouple modules, using closures to export a factory function instead of exporting functions directly.

**Topics Covered**

- Assignment overview: Games API with RAWG API integration
  - Endpoints: list games, get game details, create/edit/delete lists, add/remove games from lists
  - Constraints: max 10 games per list, no duplicate games per list, lists tied to authenticated user
  - Deliverables: OpenAPI spec, HTTP request file, Node.js/Express server
  - API keys must not be committed to Git; use `.gitignore` and environment/config files
  - Use `fetch` only for external HTTP requests, no additional HTTP libraries
- Application module structure
  - `server.js`: registers routes, starts the server
  - `gamer-web-api.js`: handles HTTP request/response, calls services
  - `game-service.js`: all business logic, no HTTP knowledge allowed
  - `raw-games-data.js`: calls RAWG external API
  - `gamer-data-mem.js`: in-memory data store (phase 1), replaced by DB in phase 2
- REST API design process recommended before coding
  - Identify resources and map valid operations to each
  - Generate OpenAPI spec from that mapping
  - Use Problem Details (RFC 9457) for structured error responses
- Dependency injection via closures
  - Problem: hardcoded `import` creates tight coupling between modules
  - Solution: each module exports a single factory function that receives its dependencies as parameters
  - Factory function uses closure so inner functions capture the injected dependency
  - The `server.js` (or a dedicated dependency manager module) is responsible for wiring all modules together
  - Enables easy swapping of implementations (e.g., in-memory vs. database vs. mock for testing)
- In-memory data store implementation sketch
  - Global `lists` object keyed by `userId`, each value an array of list objects
  - Auto-incrementing `nextId` managed by the data module
  - `createList(userId, name, description)`: creates object, assigns ID, pushes to user array, returns resolved promise
  - `getList(userId, listId)`: uses `Array.find`, returns resolved promise
  - All functions return promises even in memory implementation, to match async interface
- User identification: to be covered next class
  - Will use the `Authorization` header with a token to identify the current user
- Recommended implementation approach
  - Start from requirements, identify resources and operations
  - Implement one endpoint at a time end-to-end (API handler, service function, data function)
  - Avoids long periods with nothing working; yields incremental, testable results

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261026_210959UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/1c92f43)

---

# Lesson 15 - API authentication: Bearer tokens and middleware

_28-10-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Covered HTTP authentication mechanisms for REST APIs, focusing on Bearer Token auth
- Explained why APIs must be stateless and how clients must send identity on every request
- Introduced Base64 encoding and why it is used in Basic Authentication
- Walked through OpenAPI spec updates to add security definitions and a new `/users` endpoint
- Refactored project structure into `web/`, `services/`, and `data/` layers
- Implemented `createUser` endpoint that generates a GUID token via `crypto.randomUUID()`
- Designed an authentication middleware that extracts and validates the Bearer token, then attaches user info to `request.user`
- Discussed HTTP status codes relevant to auth: 401 (unauthenticated), 403 (forbidden), 409 (conflict), 201 (created)

**Topics Covered**

- Stateless HTTP and the need for clients to send identity on every request
- Authentication options for APIs:
  - Basic Auth: `Authorization: Basic <base64(username:password)>`
  - Bearer Token: `Authorization: Bearer <token>`
  - API Keys, OAuth, OpenID (overview only)
- Base64 encoding: not encryption, just a safe character-set convention (A-Z, a-z, 0-9, +, /, =)
- ASCII vs Unicode: 7-bit (128 chars) vs Unicode code space up to `U+10FFFF` (~1.1M code points; 16-bit code units in UTF-16)
- Bearer token flow:
  - Client calls `POST /users` with a username, receives a GUID token
  - All subsequent requests send `Authorization: Bearer <token>`
- `crypto.randomUUID()` for generating GUIDs as tokens
- OpenAPI spec changes:
  - Global security: `bearerAuth` applied to all endpoints
  - New `/users` path with `POST` operation, `UserInput` and `UserResult` schemas
  - Endpoints not requiring auth: `POST /users`, get game details
- Project folder refactor:
  - `web/` for HTTP handlers (shopping list and users Web API)
  - `services/` for business logic
  - `data/` for data access
  - `docs/` for OpenAPI spec
- Authentication middleware (`tokenValidator`):
  - Checks for `Authorization` header
  - Validates `Bearer` prefix and extracts token
  - Calls `getUserIdFromToken` in data layer to resolve user
  - Attaches result to `request.user` so all downstream handlers can access the user ID
- Registering middleware with `app.use('/lists', tokenValidator)` to scope it to protected routes
- HTTP status codes recap: 200, 201, 202, 301, 302, 400, 401, 403, 404, 500, 502, 503
- 502 Bad Gateway: use when your API fails because a third-party API (e.g., RAWG) is unavailable
- OTP and OAuth/OpenID as future authentication phases
- Code naming convention: always use English for variable names, function names, and comments

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261028_191817UTC-Meeting%20Recording.mp4)
- [Gemini session](https://share.gemini.google/FDFFdJ22iOMh)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/4fa3809)

---

# Lesson 16 - Practical class: support for Assignment 2

_02-11-2026 (E.1.08)_

**Summary**

- Practical class dedicated to supporting the development of the second practical assignment

---
**Resources**

- [Assignment 2](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/wiki/APW_IP-2627-1-A2)

---

# Lesson 17 - Error handling: application errors and HTTP errors

_04-11-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Lesson 17 focused on error handling in a layered web API architecture
- Covered the separation between application-level errors and HTTP errors
- Introduced the concept of two error modules: one for application errors, one for HTTP error mapping
- Demonstrated how to implement an Express error-handling middleware to centralize error responses
- Emphasized the importance of keeping internal and external representations separate

**Topics Covered**

- Error handling motivation
  - Errors can originate from infrastructure, application logic, data, or authorization
  - Services must validate all inputs because they cannot assume who calls them
- Application errors module (`errors.js`)
  - Defines all application-level error types as named properties
  - Each property is a function receiving parameters (e.g., name, message) and returning an error object
  - Error objects carry an internal code and a message, no HTTP-specific fields
  - Using functions instead of plain objects allows customizing the message per throw site
  - All errors centralized in one module regardless of whether they originate in services or data layer
- HTTP errors module (`httpErrors.js`)
  - Responsible for mapping application error codes to HTTP status codes and response bodies
  - Uses an `errorsMapper` object keyed by error code, each value a function returning `{ status, body }`
  - Includes a `defaultError` (500 Internal Server Error) for unmapped errors
  - Exports an Express error-handler middleware (4-parameter function: `err, req, res, next`)
- Express error-handling middleware
  - Registered via `app.use(errorHandler)` after other routes
  - Express identifies it as an error handler because it has exactly 4 parameters
  - Calls `next` only when the error is unrecognized, delegating to the default Express handler
  - Removes the need to repeat `try/catch` or `.catch()` in every route handler
- Internal vs. external representation
  - Application errors must never leak HTTP-specific fields (e.g., status codes)
  - HTTP response bodies must not expose raw internal error objects
  - Keeping them separate allows changing internal implementation without breaking the published API contract
  - "You cannot break the API" once it is published and clients depend on it
- Problem JSON (RFC 7807)
  - Students must map their HTTP error bodies to the Problem JSON format in their assignment
  - The example app returns only a `message` field; the assignment requires the full standard format
- Practical notes for the assignment
  - Add `invalid_user` error to the errors module (missing from the sample app)
  - Use `invalid_parameter` as a generic error for missing/invalid required arguments, passing the parameter name
  - Always add a new entry to `errorsMapper` whenever a new application error is created

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261104_192045UTC-Meeting%20Recording.mp4)
- [Code repository (code after class)](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/b8b3f74)
- [Code repository (fully functional app)](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/ce8accc)

---

# Lesson 18 - Express Router and module refactoring

_09-11-2026 (E.1.08)_

**Summary**

- Reviewed changes committed after the previous class: added add, delete, and partition methods to the shopping list; implemented remaining HTTP methods in the services and client layers.
- Introduced Express `Router` as a way to modularise route registration, avoiding the need to pass the Express `app` instance to every web API module.
- Refactored `ShoppingListWebApi` and `UsersWebApi` to each create and return their own `Router` instead of receiving `app` as a dependency.
- Refactored the server to import each router and register it under a versioned prefix (`/api/v1`).
- Moved `tokenValidator` out of the closure inside `UsersWebApi` and exported it so other modules (e.g. `ShoppingListWebApi`) can import it directly.
- Refactored `HttpErrors` module to follow the same initialisation pattern: it now exports a function that receives `app` and registers the error handler globally.
- Explained the role of the `express.json()` middleware: parses `application/json` request bodies (only relevant for `PUT` and `POST`) and places the result on `request.body`.
- Discussed where to register global vs. route-specific middleware, noting that `express.json()` will eventually move out of the server once a non-JSON website section is added.
- Verified the refactored application works end-to-end: listing, creating, and retrieving shopping lists via the updated API paths.

**Topics Covered**

- Express `Router` object: concept of a "mini-application" for grouping routes and middleware
- Why creating multiple Express `app` instances is problematic and how `Router` solves it
- Versioned API path prefixing: `/api/v1` registered in the server via `app.use`
- Module initialisation pattern: each web API module exports a function that returns a `Router`
- Exporting `tokenValidator` from `UsersWebApi` for reuse across other web API modules
- `express.json()` middleware: purpose, behaviour, and scope (global vs. per-router)
- Server responsibilities: create modules, wire dependencies, register routers, start listening
- Separation of concerns: each module owns its own route definitions and required middleware
- Guard pattern for uninitialised module dependencies: `let userServices = null` with a runtime throw if not initialised before use

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261109_214802UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/2e06963)

---

# Lesson 19 - HTML and CSS fundamentals

_11-11-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Covered the fundamentals of HTML as a format for web resource representation in browsers.
- Introduced HTML document structure, elements, tags, and attributes.
- Explained semantic HTML and the importance of meaning over visual presentation.
- Introduced CSS as a separate language for styling, distinct from HTML structure.
- Demonstrated CSS selectors, properties, and the cascading mechanism.
- Announced the next phase of the course project: building an HTML/CSS web interface for the existing Web API.

**Topics Covered**

- Web architecture recap: resource identification, HTTP interaction, and resource formats
- HTML as a format: Hypertext Markup Language, origin, and role in browsers
- HTML document structure:
  - `<!DOCTYPE html>` declaration
  - Root `<html>` element
  - `<head>` for metadata vs. `<body>` for visible content
- Elements, tags, and attributes:
  - Opening and closing tags
  - Attributes as name/value pairs inside opening tags
  - Self-closing elements: `<img>`, `<br>`, `<hr>`
- Key HTML elements:
  - Headings `<h1>` to `<h6>`
  - Paragraphs `<p>`
  - Hyperlinks `<a>` with `href` attribute (anchor, HTTP GET on click)
  - Images `<img>` with `src` attribute (triggers an additional HTTP GET)
- Semantic HTML elements for page structure:
  - `<header>`, `<footer>`, `<nav>`, `<section>`, `<article>`, `<aside>`
  - Semantics enable browsers to adapt layout per device (responsive behaviour)
- `<div>` vs. `<span>`:
  - Both carry no semantic meaning, used only for grouping and styling
  - `<div>` is a block-level element; `<span>` is an inline element
  - Block elements occupy the full available width; inline elements coexist side by side
- When to use `article`, `section`, or `div`:
  - `article`: independent, self-contained content distributable on its own
  - `section`: thematic grouping that contributes to document structure
  - `div`: grouping purely for styling purposes, no structural meaning
- CSS introduction:
  - Cascading Style Sheets: separate language for presentation
  - HTML has ~103 to 115 elements; CSS has ~700 properties (1000+ including vendor prefixes and obsolete ones)
  - CSS rule structure: selector + declaration block (`property: value` pairs)
  - Type selector (e.g. `p`), class selector (e.g. `.important`), universal selector (`*`)
  - The `class` attribute links HTML elements to CSS rules; elements can belong to multiple classes
  - Cascading rules: conflicting properties resolve by specificity, then by order (last wins)
- Linking stylesheets:
  - Inline via `<style>` in `<head>`
  - External via `<link rel="stylesheet" href="styles.css">` for reuse across pages
- CSS Zen Garden demo: same HTML, radically different appearance with different stylesheets
- Project next steps: build an HTML/CSS website consuming the existing Web API

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261111_190211UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/103f9cb)

---

# Lesson 20 - CSS selectors, values and Bootstrap

_16-11-2026 (E.1.08)_

**Summary**

- Continued from the previous lesson on CSS fundamentals.
- Reviewed CSS selectors: type, class, ID, attribute, pseudo-classes, and combinators.
- Demonstrated CSS color models (hex, RGB, HSL) and dimension units (absolute and relative).
- Introduced CSS frameworks, focusing on Bootstrap: components, grid system, breakpoints, containers, and responsive design.
- Showed a live example of the Shopping List app using Bootstrap components.

**Topics Covered**

- CSS stylesheet linking via the `<link>` element and the `rel` attribute
- Approximately 700 to 750 official CSS properties
- CSS rule structure: selectors, properties, and values
- Color definition methods: named keywords, hexadecimal (3 bytes: R, G, B), `rgb()`, `hsl()`, and `rgba()` for opacity
- Dimension units: absolute (`px`, `cm`, `in`) and relative (`%`)
- Type selectors: apply rules to all elements of a given tag
- Class selectors (`.classname`): apply rules to all elements sharing a `class` attribute value
- ID selectors (`#idname`): apply rules to a single unique element per page
- Attribute selectors: `[attr]`, `[attr=value]`, `[attr^=value]` (starts with), `[attr$=value]` (ends with), `[attr*=value]` (contains)
- Combinator selectors: descendant (space), child (`>`), general sibling (`~`), adjacent sibling (`+`)
- Pseudo-classes: `:hover`, `:active`, `:focus`, `:checked`, `:nth-child(odd/even)`, `:first-child`, `:last-child`
- Zebra striping tables and lists using `:nth-child(odd)` and `:nth-child(even)`
- CSS frameworks overview: Bootstrap (originated at Twitter) and Material Design (Google)
- Responsive design: adapting layout to any screen size using a single codebase
- Viewport meta tag: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Bootstrap grid system: 12-column grid, `container`, `row`, and `col-*` classes
- Bootstrap breakpoints: xs (<576px), sm (≥576px), md (≥768px), lg (≥992px), xl (≥1200px), xxl (≥1400px)
- Media queries: conditional CSS per breakpoint using `min-width` or `max-width`
- Mobile-first principle: style for the smallest breakpoint first, then layer up
- Bootstrap components demonstrated: navbar, alerts, cards, accordion, carousel, badges, toasts, spinners, list groups
- Including Bootstrap via a `<link>` to the CSS and the bundle `<script>` (JS)
- Shopping List app walkthrough: 3-row layout (nav, main, footer), Bootstrap navbar, alert, card, and list-group components
- Students may use Bootstrap in the project; CSS design is not assessed, only functionality

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261116_211213-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/bbf7be4)

---

# Lesson 21 - Serving HTML with Express: static files and template engines

_18-11-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Covered the difference between file system URIs and HTTP URIs, and why a web server is needed to serve resources over HTTP.
- Built a basic Express HTTP server step by step, serving static HTML and CSS files.
- Introduced the `express.static` middleware for serving static assets from a directory.
- Introduced the concept of template engines, specifically Handlebars, for generating dynamic HTML content.

**Topics Covered**

- URI schemes: `file://` vs. `http://`, and what each implies about resource location and access
- Role of the HTTP server in returning resources to the browser
- Express as a framework for implementing an HTTP server, not a server itself
- Setting up a basic Express server with pnpm, nodemon, and a `package.json` start script
- How browsers make multiple requests per page load (e.g. the Google homepage triggers 57+ requests)
- `Content-Type` header: how Express sets it, and why it matters (e.g. `text/html`, `text/css`, `application/octet-stream`)
- Reading file contents with `readFile` from `fs/promises` and returning them in HTTP responses
- Decoupling URI paths from file system paths: the client never needs to know where files reside on the server
- `express.static` middleware: serves files from a designated directory (e.g. `public/`), mapping file extensions to MIME types using the `mime` package
- Limitations of static content: CSS can be static, but HTML often needs to be generated dynamically
- Template engines (view engines): merge a template with a data model to produce the final HTML output
- Handlebars: double-curly-brace syntax (`{{ }}`), evolved from Mustache
- Handlebars built-in helpers: `{{#each}}` for iterating over arrays, `{{this}}` to reference the current element
- Other template engines available for Node.js: Pug, EJS, Mustache, among others

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261118_195806UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/5ba9419)

---

# Lesson 22 - Template engines with Handlebars and HTML forms

_23-11-2026 (E.1.08)_

**Summary**

- Lesson 22 covered template/view engines in Node.js with Express, using Handlebars (via the hbs module)
- Demonstrated how to use Handlebars directly (compile, execute with data object) before integrating with Express
- Configured Express view engine (app.set('view engine', 'hbs')) and views directory
- Refactored the Shopping List app to separate web API routes from website routes
- Introduced HTML forms: elements, attributes (action, method), input types, and form submission encoding

**Topics Covered**

- Middleware recap: express.static and express.json as middleware generator functions, not middlewares directly
- Template/view engines: purpose, concept, and how they work (template + data = rendered text)
- Handlebars basics:
  - compile() to produce a reusable template function
  - Mustache syntax {{property}} for dynamic content
  - Built-in helpers: {{#if}}, {{#unless}}, {{#each}}
  - Custom helpers via Handlebars.registerHelper(name, fn)
- hbs module as the Express adapter for Handlebars
- Express view engine configuration: app.set('view engine', 'hbs') and app.set('views', path)
- response.render(viewName, dataObject) to render and send a view
- Separation of web API routes (/api) from website routes (/site) in the Shopping List app
- User middleware to inject a hardcoded user_id into requests (placeholder for future authentication)
- HTML forms:
  - `<form action="..." method="POST|GET">`
  - Input types: text, password, date, color, email, file, submit
  - `<textarea>` and `<select>` (with multiple attribute)
  - Only elements with a name attribute are submitted
  - Encoding format: application/x-www-form-urlencoded (name=value pairs joined by &)
  - GET sends form data in the query string; POST sends it in the body
- express.urlencoded() middleware to parse form-encoded bodies into req.body
- HTML forms only support GET and POST; PUT and DELETE require client-side script (covered in a later phase)

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261123_211037UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/fffa0cc)

---

# Lesson 24 - Website routes, HTML forms and the POST/Redirect/GET pattern

_30-11-2026 (remote)_

**Summary**

- Reviewed the assignment Part 3 requirements: building a web interface (HTML/CSS) for the existing Web API
- Explained the difference between Web API routes and website routes, including the need for extra "form" resources in the website
- Demonstrated how HTML forms only support GET and POST, requiring PUT/DELETE operations to be mapped to POST
- Built list CRUD views and routes: ListView, ListCreate, ListEdit, ListDelete
- Introduced the POST/Redirect/GET pattern to prevent duplicate form submissions
- Explained HTTP redirect responses (301 vs 302) and the Location header

**Topics Covered**

- Assignment Part 3 overview: creating a browser-facing web interface on top of the existing Web API
- HTML form limitations: only GET and POST methods supported
  - All PUT and DELETE operations must be converted to POST in the website layer
- Website vs Web API route differences
  - Extra resources needed in the website (e.g., list/creator, list/:id/editor, list/:id/deleter) to serve HTML forms
- CRUD views for lists
  - ListView: shows list name and description
  - ListCreate: form to create a new list (no pre-filled fields)
  - ListEdit: form to edit a list (fields pre-filled with existing data, includes list ID in URI)
  - ListDelete: intermediate confirmation view before deletion
- HTTP redirect mechanics
  - Status code 3xx series: client must take additional action
  - 301 Moved Permanently vs 302 Found (temporary redirect)
  - Location response header carries the URI the client should request next
  - Express res.redirect() defaults to 302; pass status code as first argument to override
- POST/Redirect/GET pattern
  - Prevents duplicate form submissions on browser refresh
  - After a POST, server responds with a redirect; browser follows with a GET
  - Refresh then repeats the GET, which is idempotent and safe
- Navigability in web applications: using anchor tags and buttons to link between views (back to lists, edit, delete)
- Destructuring in JavaScript: const { name, description } = req.body vs explicit property access
- Practical note: Bootstrap or other CSS frameworks are optional and do not affect grading; code quality is what is evaluated

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261130_212021-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/251570c)
- [Gemini session](https://share.gemini.google/7ZEK5CwuDyTh)




---

# Lesson 25 - HTML file uploads, REST origins and HTTP cookies

_02-12-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Reviewed HTML forms: limitations, supported methods (GET and POST only), encoding types, and file upload behavior
- Introduced the REST architectural style: historical context, Roy Fielding's 2000 dissertation, and why it took years to be adopted
- Covered HTTP cookies in depth: purpose, format, attributes, cross-site cookie concerns, and Express.js integration
- Briefly introduced Elasticsearch as the database for the second part of the course project

**Topics Covered**

**HTML Forms Review**

- Forms only support GET and POST methods
- Form elements: input, textarea, select
- GET submissions send data in the query string; POST sends data in the body
- Default encoding type: application/x-www-form-urlencoded
- File upload requires input type="file", forces POST method and multipart/form-data encoding
- multipart/form-data uses a boundary marker to separate each part (text fields, files)
- Each file part includes: Content-Disposition, filename, Content-Type, and raw binary data

**REST and HTTP History**

- Roy Fielding co-authored the HTTP/1.1 specification (RFC 2068 in 1997, RFC 2616 in 1999) and wrote his dissertation in 2000
- Dissertation title: "Architectural Styles and the Design of Network-based Software Architectures"
- REST formally defined in 2000, but widely adopted only around 2006 to 2009 (Twitter, Facebook era)
- Before REST adoption: only GET and POST were used; PUT and DELETE were ignored
- RPC and CORBA were alternative architectural styles, but did not scale to web proportions
- REST properties align naturally with HTTP, enabling planetary-scale applications

**HTTP Cookies**

- HTTP is stateless by design, to avoid resource costs at massive scale
- Cookies are the mechanism HTTP provides for applications to maintain state
- Server sends the Set-Cookie header in a response; the client stores it and returns it via the Cookie header on subsequent requests
- Cookie format: name=value; name2=value2 (semicolon-separated pairs)
- Set-Cookie is only valid in responses, not requests
- Cookie attributes:
  - Expires / Max-Age: validity period; without these, the cookie is a session cookie (lives in memory only)
  - Domain: which domain the cookie is valid for
  - Path: which path subtree the cookie applies to
  - Secure: only sent over HTTPS
  - HttpOnly: not accessible via client-side JavaScript
  - SameSite: controls cross-site sending (Strict, Lax, None)
- Cross-site cookies enable user tracking across domains, which is why EU legislation requires explicit consent
- Essential (same-domain) cookies do not raise privacy concerns

**Cookies in Express.js**

- Express has no built-in cookie parsing; requires the cookie-parser third-party middleware
- cookie-parser populates request.cookies as a key-value object
- response.cookie(name, value, options) generates the Set-Cookie header
- Options mirror cookie attributes: domain, path, expires, httpOnly, secure, sameSite
- For the project: use session cookies (no expiry), handle login and session maintenance manually
- The cookie-session module is also available but direct cookie handling is preferred for learning

**Project Guidance (Part 2)**

- Authentication: replace the Authorization header with the Cookie header; middleware checks for either
- Cookie value can carry the session token; the server must validate expiry server-side
- Sliding window expiry: refresh a timestamp on each request to implement an inactivity timeout
- Redirect behavior on expired session: use 302 Found with Location pointing to the login page
  - 302: browsers in practice repeat the request as GET, whatever the original method
  - 307: repeats the same HTTP method on redirect
- Database: Elasticsearch (document-based, not relational)
  - Stores JSON documents inside named indices
  - Full REST/HTTP interface: PUT /index to create, POST /index/_doc to add a document, GET /index/_doc/id to retrieve, DELETE /index/_doc/id to delete
  - Node.js client modules for Elasticsearch are forbidden; students must use HTTP directly
  - A Docker image will be provided to avoid local installation

---
**Resources**

- [Recording](https://iselpt-my.sharepoint.com/personal/lfalcao_cc_isel_pt/_layouts/15/stream.aspx?id=%2Fpersonal%2Flfalcao_cc_isel_pt%2FDocuments%2FISEL%2FDisciplinas%2FVideos%2F2026-2027i%20-%20APW-LEIC31N%2FAPW%20-%20LEIC31N-20261202_191514UTC-Meeting%20Recording.mp4)
- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/7f8c446) (labs: cookies and Elasticsearch)
- [Gemini session: Understanding REST API](https://share.gemini.google/wmfkjrFafD3m)
- [Gemini session: Essential HTML Forms](https://share.gemini.google/cGVy3U41kBWc)
- [Gemini session: Understanding HTTP Cookies](https://share.gemini.google/HIxrpXSsD6lk)

---

# Lesson 26 - Assignment 2 evaluation and Assignment 3 status

_07-12-2026 (E.1.08)_

**Summary**

- Lesson dedicated to the assessment of the course project
- Verification and evaluation of the second practical assignment delivery
- Status check of the third practical assignment

**Topics Covered**

- Assignment 2: verification and evaluation of each group's delivery
- Assignment 3: review of each group's progress

---

# Lesson 27 - Client-side JavaScript: the DOM and browser events

_09-12-2026 (E.1.08; G.0.18 LS4)_

**Summary**

- Introduced client-side JavaScript: how to embed and run scripts in HTML pages
- Explained the difference between server-side rendering (previous lessons) and client-side scripting
- Covered the Document Object Model (DOM): structure, navigation, and manipulation
- Demonstrated event-driven programming in the browser using addEventListener
- Showed how to dynamically alter page content using innerHTML and className
- Previewed next steps: using fetch on the client side to make PUT and DELETE HTTP requests
- Briefly introduced the concept of Single Page Applications (SPAs) and client-side frameworks (React, Angular)

**Topics Covered**

- Two-phase project recap: REST API (phase 1) vs. server-rendered website (phase 2)
- Placing JavaScript in HTML: inline `<script>` tags vs. external src attribute
- Client-side vs. server-side execution context: Node globals vs. browser globals
- The window object as the global object in the browser
- The DOM: HTML parsed into a live graph of objects, following a standard specification
- document.querySelector with CSS selectors (ID selector #id, class selector .class)
- Event-driven model: registering handlers with addEventListener, no blocking code
- The DOMContentLoaded event: preferred over placing `<script>` at the bottom of `<body>`
- Manipulating elements: innerHTML, className (not class, which is a reserved keyword)
- Dynamic content generation: adding nodes programmatically vs. setting innerHTML
- fetch available in both Node and the browser for HTTP requests
- SPA architecture: single HTML load, all UI updates via client-side script
- Virtual DOM concept in React: diffing to update only changed nodes
- Frameworks overview: React (Meta), Angular (Google) as abstractions over the browser API

---
**Resources**

- [Code repository](https://github.com/isel-leic-ipw/2627i-APW-LEIC31N/commit/b467663)
- [Gemini session](https://share.gemini.google/KsEwlinHas2d)

---
