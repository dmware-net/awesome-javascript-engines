# Awesome JavaScript Engines [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Every JavaScript engine worth knowing: browser VMs, embeddable interpreters, engines for microcontrollers, engines in Rust, Go, Java, .NET and Zig, ahead-of-time compilers, and the runtimes built on them.

A *JavaScript engine* parses and runs ECMAScript. A *runtime* puts an engine together with an event loop and APIs such as I/O and timers. Node.js, for example, is a runtime that uses the V8 engine. This list keeps the two apart and, for each runtime, says which engine it uses.

Related lists:
- [Awesome Browsers](https://github.com/dmware-net/awesome-browsers): which browser ships which engine.
- [Awesome Browser Engines](https://github.com/dmware-net/awesome-browser-engines): the rendering engines these VMs are embedded in.
- [Awesome WebViews](https://github.com/dmware-net/awesome-webviews): embedding a whole web engine in an app.

## Contents

- [Browser engines](#browser-engines)
- [Embeddable engines](#embeddable-engines)
- [Microcontroller and IoT engines](#microcontroller-and-iot-engines)
- [Engines written in Rust and Zig](#engines-written-in-rust-and-zig)
- [Engines for the JVM](#engines-for-the-jvm)
- [Engines for .NET](#engines-for-net)
- [Engines written in Go](#engines-written-in-go)
- [Engines written in JavaScript](#engines-written-in-javascript)
- [Engines and translators in other languages](#engines-and-translators-in-other-languages)
- [Ahead-of-time compilers and WebAssembly targets](#ahead-of-time-compilers-and-webassembly-targets)
- [Runtimes and which engine they use](#runtimes-and-which-engine-they-use)
- [Bindings and embedding APIs](#bindings-and-embedding-apis)
- [Research engines](#research-engines)
- [Historical engines](#historical-engines)
- [Conformance and compatibility](#conformance-and-compatibility)
- [Benchmarks](#benchmarks)
- [Tools](#tools)
- [Reading](#reading)
- [Contributing](#contributing)

## Browser engines

These are the engines that run the web. All four ship multiple execution tiers. Code starts in an interpreter, and the hot parts move up to optimising JIT compilers.

| Engine | Maintainer | Written in | JavaScript tiers | WebAssembly tiers | Ships in | License |
|---|---|---|---|---|---|---|
| [V8](https://v8.dev) | Google | C++ | Ignition (interpreter), Sparkplug (baseline), Maglev (mid-tier), TurboFan (optimising) | Liftoff, TurboFan | Chrome and every Chromium browser, Node.js, Deno, Electron, Cloudflare Workers | [BSD-3-Clause](https://github.com/v8/v8) |
| [SpiderMonkey](https://spidermonkey.dev) | Mozilla | C++, some Rust | Baseline interpreter, Baseline JIT, Warp (optimising, on the Ion backend) | Baseline, Ion | Firefox and Gecko forks, Servo, GNOME Shell through GJS, Flow, MongoDB | [MPL-2.0](https://github.com/mozilla-firefox/firefox/tree/main/js) |
| [JavaScriptCore](https://docs.webkit.org/Deep%20Dive/JSC/JavaScriptCore.html) | Apple and the WebKit project | C++, plus the offlineasm portable assembler | LLInt (interpreter), Baseline JIT, DFG (optimising), FTL (top tier, on the B3 backend) | IPInt, BBQ, OMG | Safari and every WebKit port, Bun, Ultralight, Apple's JavaScriptCore framework, older React Native | [LGPL-2.1 and BSD](https://github.com/WebKit/WebKit/tree/main/Source/JavaScriptCore) |
| [LibJS](https://github.com/LadybirdBrowser/ladybird/tree/master/Libraries/LibJS) | Ladybird | C++ | Bytecode interpreter; an earlier JIT experiment was removed | Through LibWasm | Ladybird | BSD-2-Clause |
| [ChakraCore](https://github.com/chakra-core/ChakraCore) | Community; Microsoft originally | C++ | Interpreter, SimpleJit, FullJit | Yes | Edge Legacy and node-chakracore, both retired | MIT |

## Embeddable engines

These are small engines meant to be linked into another program, usually written in C or C++ with a small C API.

- [QuickJS](https://bellard.org/quickjs/) - Fabrice Bellard's compact ES2023 engine. A bytecode interpreter with reference counting plus a cycle collector, and a compiler that can turn scripts into C. ([source](https://github.com/bellard/quickjs))
- [QuickJS-NG](https://github.com/quickjs-ng/quickjs) - A community fork of QuickJS with more frequent releases, new language features, and Windows (MSVC) support.
- [Hermes](https://github.com/meta/hermes) - Meta's engine for React Native. Compiles to bytecode ahead of time so apps start fast. Its Static Hermes branch compiles typed JavaScript to native code.
- [Duktape](https://duktape.org) - An embeddable ES5.1 engine with some ES2015+ features. Ships as one C file plus a header. ([source](https://github.com/svaarala/duktape))
- [MuJS](https://mujs.com) - Artifex's small ES5 interpreter, embedded in MuPDF and mpv. ([source](https://github.com/ccxvii/mujs))
- [Escargot](https://github.com/Samsung/escargot) - Samsung's lightweight engine for mid-range devices such as TVs and wearables.
- [PrimJS](https://github.com/lynx-family/primjs) - A QuickJS-based engine from ByteDance, tuned for the Lynx cross-platform UI framework.
- [njs](https://github.com/nginx/njs) - NGINX's own engine for scripting the server and its proxy. It can also use QuickJS as a backend.
- [ArkCompiler JS runtime](https://gitee.com/openharmony/arkcompiler_ets_runtime) - The JavaScript and ArkTS runtime in OpenHarmony and HarmonyOS. It has an interpreter, a JIT and an AOT compiler.
- [Tiny-JS](https://github.com/gfwilliams/tiny-js) - A very small JavaScript interpreter in C++. It came before Espruino.
- [Jsi](https://github.com/pcmacdon/jsish) - A small, C-embeddable JavaScript interpreter with built-in web server and SQLite support.

## Microcontroller and IoT engines

These engines run on kilobytes of RAM.

- [Espruino](https://www.espruino.com) - A JavaScript interpreter that runs straight from source on microcontrollers, with an IDE and hardware boards. ([source](https://github.com/espruino/Espruino))
- [XS](https://github.com/Moddable-OpenSource/moddable) - The Moddable SDK's engine, which fully conforms to ECMAScript on devices such as the ESP32. Moddable leads work in Ecma TC53, the committee for ECMAScript on embedded systems.
- [JerryScript](https://github.com/jerryscript-project/jerryscript) - Samsung's ES5.1 and ES2015+ engine for devices with as little as 64 KB of RAM.
- [mJS](https://github.com/cesanta/mjs) - Cesanta's restricted JavaScript for microcontrollers, which calls C functions directly through an FFI.
- [Elk](https://github.com/cesanta/elk) - A tiny JavaScript subset for scripting firmware, written as a single C file.
- [Microvium](https://github.com/coder-mike/microvium) - A JavaScript subset that compiles on a desktop machine and runs in a VM as small as 8 KB of ROM.
- [DeviceScript](https://github.com/microsoft/devicescript) - Microsoft's TypeScript-for-microcontrollers project, with its own bytecode VM. Archived.
- [Kaluma](https://github.com/kaluma-project/kaluma) - A JavaScript runtime for the Raspberry Pi RP2040, built on JerryScript.
- [low.js](https://github.com/neonious/lowjs) - A Node.js port for the ESP32, built on Duktape.

## Engines written in Rust and Zig

- [Boa](https://github.com/boa-dev/boa) - An embeddable engine in Rust with high test262 conformance and a bytecode VM.
- [Nova](https://github.com/trynova/nova) - A research engine in Rust built around data-oriented design and garbage-collected handles.
- [Brimstone](https://github.com/Hans-Halverson/brimstone) - An engine in Rust aiming for full spec compliance, with its own garbage collector and regular-expression engine.
- [Kiesel](https://codeberg.org/kiesel-js/kiesel) - An engine written in Zig.
- [yavashark](https://github.com/Sharktheone/yavashark) - A JavaScript and TypeScript engine in Rust.
- [rapidus](https://github.com/maekawatoshiki/rapidus) - An experimental ECMAScript implementation in Rust that included a tracing JIT.
- [Starlight](https://github.com/Starlight-JS/starlight) - A JavaScript engine in Rust with a bytecode VM. Inactive since 2021.

## Engines for the JVM

- [GraalJS](https://github.com/oracle/graaljs) - Oracle's ECMAScript engine on the Truffle framework. It is JIT-compiled by Graal and can be embedded in Java or built as a native image.
- [Rhino](https://github.com/mozilla/rhino) - Mozilla's JavaScript engine in Java. Dating from 1997, it is one of the oldest engines still maintained.
- [Nashorn](https://github.com/openjdk/nashorn) - Oracle's invokedynamic-based engine. It was removed from the JDK in version 15 and continues as a standalone OpenJDK project.

## Engines for .NET

- [Jint](https://github.com/sebastienros/jint) - A JavaScript interpreter for .NET with broad ES2023+ support, widely used for scripting .NET apps.
- [YantraJS](https://github.com/yantrajs/yantra) - Compiles JavaScript to .NET IL.
- [NiL.JS](https://github.com/nilproject/NiL.JS) - A JavaScript engine for .NET.
- [Jurassic](https://github.com/paulbartrum/jurassic) - Compiles ES5 to .NET IL.

## Engines written in Go

- [goja](https://github.com/dop251/goja) - An ECMAScript 5.1+ engine in pure Go with much of ES6, used by many Go tools.
- [Sobek](https://github.com/grafana/sobek) - Grafana's fork of goja, used by the k6 load-testing tool.
- [otto](https://github.com/robertkrimen/otto) - An ES5 interpreter in pure Go.

## Engines written in JavaScript

- [engine262](https://github.com/engine262/engine262) - A spec-exact ECMAScript engine in JavaScript. It is used to prototype TC39 proposals and is often the first engine to implement them.
- [JS-Interpreter](https://github.com/NeilFraser/JS-Interpreter) - A sandboxed ES5 interpreter in JavaScript that can run code step by step. Used by Blockly-style education tools.
- [sval](https://github.com/Siubaak/sval) - A JavaScript interpreter in JavaScript, for running untrusted code in a sandbox.
- [Narcissus](https://github.com/mozilla/narcissus) - Mozilla's meta-circular JavaScript interpreter, used to test language ideas. Archived.

## Engines and translators in other languages

- [Js2Py](https://github.com/PiotrDabkowski/Js2Py) - Translates JavaScript into Python and runs it.
- [Hop.js](https://github.com/manuel-serrano/hop) - Manuel Serrano's multitier JavaScript, which compiles through Scheme (Bigloo) to native code.

## Ahead-of-time compilers and WebAssembly targets

- [Porffor](https://github.com/CanadaHonk/porffor) - Compiles JavaScript ahead of time to WebAssembly and C, with no runtime interpreter.
- [Static Hermes](https://github.com/meta/hermes) - The Hermes branch that compiles typed JavaScript and TypeScript to native code.
- [Javy](https://github.com/bytecodealliance/javy) - Builds JavaScript into WebAssembly modules by embedding QuickJS. From the Bytecode Alliance.
- [StarlingMonkey](https://github.com/bytecodealliance/StarlingMonkey) - SpiderMonkey compiled to WebAssembly as a component-model runtime. It powers Fastly Compute's JavaScript support.
- [ComponentizeJS](https://github.com/bytecodealliance/ComponentizeJS) - Turns JavaScript into WebAssembly components, built on StarlingMonkey.
- [EchoJS](https://github.com/toshok/echojs) - An ahead-of-time JavaScript compiler built on LLVM.
- [Prepack](https://github.com/facebookarchive/prepack) - Meta's partial evaluator, which precomputed JavaScript at build time. Archived.

## Runtimes and which engine they use

| Runtime | Engine | Other major parts | Notes |
|---|---|---|---|
| [Node.js](https://github.com/nodejs/node) | V8 | [libuv](https://github.com/libuv/libuv) (event loop), [llhttp](https://github.com/nodejs/llhttp), [undici](https://github.com/nodejs/undici) (fetch), OpenSSL | The reference server-side runtime. |
| [Deno](https://github.com/denoland/deno) | V8, through [rusty_v8](https://github.com/denoland/rusty_v8) | Rust, Tokio, rustls | Secure by default; runs TypeScript directly. |
| [Bun](https://github.com/oven-sh/bun) | JavaScriptCore | Zig, uSockets and uWebSockets, BoringSSL | A Node-compatible runtime, bundler and package manager. |
| [workerd](https://github.com/cloudflare/workerd) | V8 | KJ and Cap'n Proto (C++) | The runtime behind Cloudflare Workers, using isolates. |
| [LLRT](https://github.com/awslabs/llrt) | QuickJS | Rust, Tokio | AWS's low-latency runtime for Lambda. |
| [txiki.js](https://github.com/saghul/txiki.js) | QuickJS-NG | libuv, libcurl | A small, full-featured runtime. |
| [Andromeda](https://github.com/tryandromeda/andromeda) | Nova | Rust | A Deno-style runtime on a Rust engine. |
| [WinterJS](https://github.com/wasmerio/winterjs) | SpiderMonkey | Rust, Tokio | Wasmer's WinterCG service-worker runtime. Archived. |
| [Elide](https://github.com/elide-dev/elide) | GraalJS | GraalVM, Kotlin | A polyglot runtime for JavaScript, Python and other languages on GraalVM. |
| [GJS](https://gitlab.gnome.org/GNOME/gjs) | SpiderMonkey | GObject Introspection | JavaScript bindings for GNOME; GNOME Shell's UI is written with it. |
| [Electron](https://github.com/electron/electron) | V8 | All of Chromium, plus Node.js | Desktop apps; see [Awesome WebViews](https://github.com/dmware-net/awesome-webviews). |
| [NW.js](https://github.com/nwjs/nw.js) | V8 | All of Chromium, plus Node.js | Electron's predecessor (formerly node-webkit). Node and the page share one JavaScript context. |
| [React Native](https://reactnative.dev) | Hermes by default | JSI, the engine-neutral interface | JavaScriptCore and V8 can also be plugged in through JSI. |
| [Lynx](https://lynxjs.org) | PrimJS | Native UI renderers | ByteDance's cross-platform UI framework. |
| [Moddable SDK](https://github.com/Moddable-OpenSource/moddable) | XS | Hardware drivers and a UI toolkit | JavaScript on ESP32 and other microcontrollers. |
| [Fastly Compute (JavaScript)](https://github.com/fastly/js-compute-runtime) | StarlingMonkey (SpiderMonkey) | WebAssembly | An edge runtime. |
| [RingoJS](https://github.com/ringo/ringojs) | Rhino | The JVM | A CommonJS runtime on the JVM. |
| [node-chakracore](https://github.com/nodejs/node-chakracore) | ChakraCore | Node.js | Archived. |
| [SpiderNode](https://github.com/mozilla/spidernode) | SpiderMonkey | Node.js | Archived. |

## Bindings and embedding APIs

These let you call an engine from another language.

- [rusty_v8](https://github.com/denoland/rusty_v8) - Rust bindings to V8, from the Deno team.
- [mozjs](https://github.com/servo/mozjs) - SpiderMonkey packaged for Rust, used by Servo.
- [rquickjs](https://github.com/DelSkayn/rquickjs) - High-level Rust bindings to QuickJS and QuickJS-NG.
- [Javet](https://github.com/caoccao/Javet) - Embeds V8 and Node.js in Java.
- [J2V8](https://github.com/eclipsesource/J2V8) - Java bindings to V8.
- [ClearScript](https://github.com/ClearFoundry/ClearScript) - Embeds V8 (and, on Windows, JScript and VBScript) in .NET.
- [v8go](https://github.com/tommie/v8go) - Go bindings to V8. This is the maintained fork of [rogchap/v8go](https://github.com/rogchap/v8go).
- [PyMiniRacer](https://github.com/bpcreech/PyMiniRacer) - Minimal V8 bindings for Python.
- [PythonMonkey](https://github.com/Distributive-Network/PythonMonkey) - Embeds SpiderMonkey in Python, with values shared between the two languages.
- [STPyV8](https://github.com/cloudflare/stpyv8) - Python bindings to V8. Archived.
- [mini_racer](https://github.com/rubyjs/mini_racer) - Minimal V8 bindings for Ruby.
- [Zipline](https://github.com/cashapp/zipline) - Runs Kotlin/JS code on QuickJS inside Kotlin Multiplatform apps.
- [quickjs-emscripten](https://github.com/justjake/quickjs-emscripten) - QuickJS compiled to WebAssembly, for running untrusted code in a sandbox in browsers and Node.
- [jsc-android-buildscripts](https://github.com/react-native-community/jsc-android-buildscripts) - Builds JavaScriptCore for Android, for React Native and other embedders.
- [JavaScriptCore framework](https://developer.apple.com/documentation/javascriptcore) - Apple's public API for embedding JavaScriptCore in Swift and Objective-C apps.

## Research engines

- [Higgs](https://github.com/higgsjs/Higgs) - A JIT written in D that researched lazy basic-block versioning (Maxime Chevalier-Boisvert's PhD work).
- [Tachyon](https://github.com/Tachyon-Team/Tachyon) - A meta-circular JavaScript VM written in JavaScript, from the Université de Montréal.

## Historical engines

| Engine | Years | Made by | Notes |
|---|---|---|---|
| Mocha, later LiveScript | 1995 | Netscape | Brendan Eich's original engine. It was rewritten as SpiderMonkey in 1996. |
| JScript | 1996–2020s | Microsoft | Internet Explorer 3 to 8 and Windows Script Host. |
| Rhino | 1997– | Netscape, then Mozilla | Still maintained; see [Engines for the JVM](#engines-for-the-jvm). |
| KJS | 2000–2016 | KDE | Konqueror's engine. Apple forked it to create JavaScriptCore. ([source](https://invent.kde.org/frameworks/kjs)) |
| Linear A, Linear B, Futhark | 1996–2009 | Opera | Engines in Opera's Presto era. |
| Carakan | 2009–2013 | Opera | Opera's last in-house engine, a register-based JIT, used in Opera 10.50 to 12. |
| InScript | 1999– | iCab | iCab's engine before it switched to WebKit. |
| Tamarin | 2006–2019 | Adobe, donated to Mozilla | The ActionScript 3 VM used in Flash Player. Mozilla's plan to merge it into SpiderMonkey was dropped. ([source](https://github.com/adobe/avmplus)) |
| TraceMonkey, JägerMonkey, IonMonkey | 2008–2020 | Mozilla | Earlier SpiderMonkey JITs, replaced by Warp in 2020. |
| SquirrelFish, SquirrelFish Extreme (Nitro) | 2008–2012 | Apple | JavaScriptCore's first bytecode VM and JIT. |
| Chakra (`jscript9`) | 2011–2022 | Microsoft | Internet Explorer 9 to 11, separate from the Edge Chakra that became ChakraCore. |
| [KinomaJS](https://github.com/Kinoma/kinomajs) | 2015–2016 | Kinoma, part of Marvell | An open-source runtime built on XS. Its team went on to found Moddable. |
| Managed JScript | 2007–2009 | Microsoft | JScript on the .NET Dynamic Language Runtime. |
| Nashorn in the JDK | 2014–2020 | Oracle | Shipped in JDK 8 to 14. |

## Conformance and compatibility

- [test262](https://github.com/tc39/test262) - The official ECMAScript conformance test suite.
- [test262.fyi](https://test262.fyi) - Test262 results for dozens of engines, updated daily. The best single view of how complete each engine is.
- [compat-table](https://github.com/compat-table/compat-table) - ECMAScript feature support by engine and version (formerly kangax's table).
- [ECMA-262](https://tc39.es/ecma262/) - The language specification, as a living draft.
- [TC39 proposals](https://github.com/tc39/proposals) - Every proposal and its current stage.

## Benchmarks

- [JetStream](https://github.com/WebKit/JetStream) - A JavaScript and WebAssembly benchmark suite maintained jointly by the browser vendors.
- [Speedometer](https://github.com/WebKit/Speedometer) - A web-app responsiveness benchmark, maintained jointly by the browser vendors.
- [Octane](https://github.com/chromium/octane) - Google's retired JavaScript benchmark. Archived.

## Tools

- [jsvu](https://github.com/GoogleChromeLabs/jsvu) - Installs the latest builds of V8, SpiderMonkey, JavaScriptCore, QuickJS, Hermes and other engines, for running scripts from the command line.
- [esvu](https://github.com/devsnek/esvu) - An alternative to jsvu that covers more engines.
- [Fuzzilli](https://github.com/googleprojectzero/fuzzilli) - A coverage-guided fuzzer for JavaScript engines, from Google Project Zero.
- [AST Explorer](https://astexplorer.net) - Shows the syntax trees that JavaScript parsers produce.

## Reading

- [JavaScript engine fundamentals: Shapes and Inline Caches](https://mathiasbynens.be/notes/shapes-ics) - How every engine makes property access fast.
- [Firing up the Ignition interpreter](https://v8.dev/blog/ignition-interpreter) - V8's bytecode interpreter.
- [Sparkplug: a non-optimizing JavaScript compiler](https://v8.dev/blog/sparkplug) - V8's baseline tier.
- [Maglev: V8's fastest optimizing JIT](https://v8.dev/blog/maglev) - V8's mid-tier compiler.
- [Warp: Improved JS performance in Firefox 83](https://hacks.mozilla.org/2020/11/warp-improved-js-performance-in-firefox-83/) - SpiderMonkey's current optimising design.
- [SpiderMonkey blog](https://spidermonkey.dev/blog/) - Engine news from the Mozilla team.
- [Speculation in JavaScriptCore](https://webkit.org/blog/10308/speculation-in-javascriptcore/) - A long, thorough account of how a tiered JIT works.
- [Introducing the B3 JIT compiler](https://webkit.org/blog/5852/introducing-the-b3-jit-compiler/) - JavaScriptCore's FTL backend.
- [QuickJS documentation](https://bellard.org/quickjs/quickjs.html) - A compact engine design explained by its author.
- [How to read the ECMAScript specification](https://timothygu.me/es-howto/) - A guide to the spec's notation.
- [Crafting Interpreters](https://craftinginterpreters.com) - Not about JavaScript, but the best book on building a bytecode VM.

## Contributing

Contributions are welcome; read the [contribution guidelines](contributing.md) first. An engine entry should say what it is written in, how it executes code, and where it is used.

---

Curated by [DMWare](https://dmware.net). Released under [CC0](LICENSE).
