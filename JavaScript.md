### ES2016
- iOS 10
    - [196042](http://trac.webkit.org/changeset/196042) [JSC] make Object.getOwnPropertyDescriptors() work with non-JSObject types
    - [196040](http://trac.webkit.org/changeset/196040) [JSC] Implement `Object.getOwnPropertyDescriptors` proposal
    - [196033](http://trac.webkit.org/changeset/196033) [ES6] bound functions .name property should be "bound " + the target function's name
- iOS 9
    - [181871](http://trac.webkit.org/changeset/181871) Implement `Array.prototype.includes`

### ES2015
- iOS 10
    - [195878](http://trac.webkit.org/changeset/195878) `Array.prototype` native functions should use `Symbol.species` to construct the result
    - [195581](http://trac.webkit.org/changeset/195581) [ES6] Arrow function syntax. Arrow function specific features. Lexical bind "arguments"
    - [195461](http://trac.webkit.org/changeset/195461) [ES6] Arrow function. Default arguments in arrow functions
    - [195460](http://trac.webkit.org/changeset/195460) [ES6] Add `Symbol.species` properties to the relevant constructors
    - [195439](http://trac.webkit.org/changeset/195439) [ES6] Catch parameter should accept BindingPattern
    - [195178](http://trac.webkit.org/changeset/195178) [ES6] Arrow function syntax. Arrow function should support the destructuring parameters.
    - [195070](http://trac.webkit.org/changeset/195070) [ES6] Support subclassing Function Object.
    - [194998](http://trac.webkit.org/changeset/194998) [ES6] Support subclassing the String builtin object
    - [194881](http://trac.webkit.org/changeset/194881) [ES6] keywords ("super", "delete", etc) should be valid method names
    - [194838](http://trac.webkit.org/changeset/194838) [ES6] Iterating over a Set/Map is too slow
    - [194643](http://trac.webkit.org/changeset/194643) [ES6] Boolean, Number, Map, RegExp, and Set should be subclassable
    - [194612](http://trac.webkit.org/changeset/194612) [ES6] Arrays should be subclassable.
    - [193974](http://trac.webkit.org/changeset/193974) [ES6] Add support for Symbol.hasInstance
    - [192914](http://trac.webkit.org/changeset/192914) [ES6] Implement LLInt/Baseline Support for ES6 Generators and enable this feature
    - [192671](http://trac.webkit.org/changeset/192671) [ES6] Add support for rest parameters
    - [191875](http://trac.webkit.org/changeset/191875) [ES6] Support Generator Syntax. add `ENABLE_ES6_GENERATORS` flag.
    - [191815](http://trac.webkit.org/changeset/191815) [ES6] Add support for `Symbol.toStringTag`
    - [191235](http://trac.webkit.org/changeset/191235) [ES6] Implement `String.prototype.normalize`
    - [191110](http://trac.webkit.org/changeset/191110) [ES6] Class expression should have lexical environment that has itself as an imutable binding
    - [191086](http://trac.webkit.org/changeset/191086) [ES6] Class method should not declare any variables to upper scope.
    - [191059](http://trac.webkit.org/changeset/191059) [ES6] Fix TypedArray constructors.
    - [191030](http://trac.webkit.org/changeset/191030) [ES6] Class expression should have lexical environment that has itself as an imutable binding
    - [190916](http://trac.webkit.org/changeset/190916) [ES6] Introduce Symbol type for property type inference
    - [190847](http://trac.webkit.org/changeset/190847) [ES6] classes: When a class extends B, super() invokes B.prototype.constructor() instead of B()
    - [190429](http://trac.webkit.org/changeset/190429) [ES6] Add TypedArray.prototype functionality.
    - [190367](http://trac.webkit.org/changeset/190367) [ES6] Add TypedArray.prototype functionality.
    - [190272](http://trac.webkit.org/changeset/190272) [ES6] Implement ES6 Module loader hook stubs in WebCore
    - [189999](http://trac.webkit.org/changeset/189999) [ES6] Tail call fast path should efficiently reuse the frame's stack space
    - [189941](http://trac.webkit.org/changeset/189941) [ES6] Add more fine-grained APIs and additional hooks to control module loader from WebCore
        - `<script type="module>`
    - [189884](http://trac.webkit.org/changeset/189884) [ES6] Implement tail calls in the LLInt and Baseline JIT
    - [189774](http://trac.webkit.org/changeset/189774) [ES6] Implement tail calls in the LLInt and Baseline JIT
    - [189747](http://trac.webkit.org/changeset/189747) [ES6] Cache the resolution result in JSModuleRecord
    - [189504](http://trac.webkit.org/changeset/189504) [ES6] Implement computed accessors
        ```
        var propName = "es6", value = "";
            obj = {
              get[propName]()  { return 1; }, // computed getter
              set[propName](v) { value = v }  // computed setter
            };
        obj.y = "foo";                              // call obj.set("y", "foo") -> valueSet = "foo"

        obj.y === 1 && valueSet === "foo"           // call obj.get("y")        -> return 1
        ```

    - [189431](http://trac.webkit.org/changeset/189431) Enable ES6 Module in JSC shell by default
    - [189429](http://trac.webkit.org/changeset/189429) Implement ModuleNamespaceObject
    - [189341](http://trac.webkit.org/changeset/189341) Implement ES6 arrow function syntax. Prototype of arrow function should be undefined
    - [189335](http://trac.webkit.org/changeset/189335) Add more strict mode tests
    - [189333](http://trac.webkit.org/changeset/189333) JavaScriptCore should have some ES6 conformance tests
    - [189162](http://trac.webkit.org/changeset/189162) JSON.stringify should ignore object properties that have symbol values and convert the symbol values in array to null
    - [189064](http://trac.webkit.org/changeset/189064) Add TypedArray.prototype functionality.
        - (every):
        - (find):
        - (findIndex):
        - (forEach):
        - (some):
        - (sort.min):
        - (sort.merge):
        - (sort.mergeSort):
        - (sort):
        - (reduce):
        - (reduceRight):
        - (map):
        - (filter):
        - (toLocaleString):
    - [188824](http://trac.webkit.org/changeset/188824) [JSC] Static hash tables should be 100% compile-time constant.
    - [188752](http://trac.webkit.org/changeset/188752) prototyping `module` loader in JSC shell
    - [188545](http://trac.webkit.org/changeset/188545) Implement ES6 arrow function syntax. Arrow function specific features. Lexical bind of this
    - [188532](http://trac.webkit.org/changeset/188532) Implement `Reflect.get`
    - [188529](http://trac.webkit.org/changeset/188529) Implement `Reflect.getOwnPropertyDescriptor`
    - [188498](http://trac.webkit.org/changeset/188498) ES6 `class A { ['a'+'b']() { return 211; } }; (new A).ab() === 211` syntax should allow computed name method
    - [188361](http://trac.webkit.org/changeset/188361) Implement `Reflect.defineProperty`
    - [188355](http://trac.webkit.org/changeset/188355) Add ES6 `Modules` preparsing phase to collect the dependencies
- iOS 9
    - [188264](http://trac.webkit.org/changeset/188264) Implement `Reflect.has`
    - [188262](http://trac.webkit.org/changeset/188262) Implement `Reflect.getPrototypeOf` and `Reflect.setPrototypeOf`
    - [188253](http://trac.webkit.org/changeset/188253) Ensure that `Reflect.enumerate` does not produce the deleted keys
    - [188252](http://trac.webkit.org/changeset/188252) The `prototype` property on interface objects should not be enumerable
    - [188018](http://trac.webkit.org/changeset/188018) Class parser does not allow methods named set and get.
    - [187890](http://trac.webkit.org/changeset/187890) Support Module Syntax
    - [187680](http://trac.webkit.org/changeset/187680) ES6 `class` syntax should use block scoping
    - [187529](http://trac.webkit.org/changeset/187529) Add ENABLE_ES6_MODULES compile time flag with the default value "false"
    - [187483](http://trac.webkit.org/changeset/187483) Implement `Reflect.enumerate`
    - [187479](http://trac.webkit.org/changeset/187479) Implement `Reflect.preventExtensions`
    - [187410](http://trac.webkit.org/changeset/187410) Implement `Reflect.isExtensible`
    - [187408](http://trac.webkit.org/changeset/187408) Implement `Reflect.ownKeys`
    - [187407](http://trac.webkit.org/changeset/187407) Implement `Reflect.apply`
    - [187401](http://trac.webkit.org/changeset/187401) Add Reflect namespace and add `Reflect.deleteProperty`
    - [187351](http://trac.webkit.org/changeset/187351) Add support for default parameters
    - [187012](http://trac.webkit.org/changeset/187012) Add support for block scope `const`
    - [186860](http://trac.webkit.org/changeset/186860) implement block scoping to enable `let`
    - [186822](http://trac.webkit.org/changeset/186822) Recognize calls in tail position
    - [186298](http://trac.webkit.org/changeset/186298) Implement the latest Promise spec in JS
    - [186161](http://trac.webkit.org/changeset/186161) Implement ECMAScript Internationalization API
    - [186047](http://trac.webkit.org/changeset/186047) Implement ES6 arrow function syntax. No Line terminator between function parameters and =>
    - [185989](http://trac.webkit.org/changeset/185989) Implement ES6 arrow function syntax. Parser of arrow function with execution as common function.
    - [185981](http://trac.webkit.org/changeset/185981) Support rest element in destructuring assignments
    - [185791](http://trac.webkit.org/changeset/185791) Destructuring assignment need to accept iterables
    - [185699](http://trac.webkit.org/changeset/185699) Support default values in deconstruction parameter nodes
    - [185577](http://trac.webkit.org/changeset/185577) Introduce %IteratorPrototype% and drop all XXXIteratorConstructor
    - [185432](http://trac.webkit.org/changeset/185432) Implement RegExp.prototype.flags
    - [185041](http://trac.webkit.org/changeset/185041) Drop `WeakMap#clear`
    - [184863](http://trac.webkit.org/changeset/184863) Implement `Array.prototype.copyWithin`
    - [184642](http://trac.webkit.org/changeset/184642) Implement `Object.setPrototypeOf`
    - [184337](http://trac.webkit.org/changeset/184337) Implement tagged templates
    - [183928](http://trac.webkit.org/changeset/183928) Special-case Int32 values in `JSON.stringify`
    - [183552](http://trac.webkit.org/changeset/183552) Implement Unicode code point escapes
    - [183450](http://trac.webkit.org/changeset/183450) Add support for typed arrays to the Array profiling
    - [183373](http://trac.webkit.org/changeset/183373) Implement ES6 template literals
    - [183358](http://trac.webkit.org/changeset/183358) Implement `Math.clz32()`, remove `Number.clz()`
    - [183315](http://trac.webkit.org/changeset/183315) Implement `String.fromCodePoint`
    - [183199](http://trac.webkit.org/changeset/183199) Implement `Object.assign`
    - [183141](http://trac.webkit.org/changeset/183141) Implement `String.codePointAt`
    - [183006](http://trac.webkit.org/changeset/183006) Implement `Object.is`
    - [182994](http://trac.webkit.org/changeset/182994) Implement `WeakSet`
    - [182915](http://trac.webkit.org/changeset/182915) Implement `Symbol.for` and `Symbol.keyFor`
    - [182911](http://trac.webkit.org/changeset/182911) Use specific functions for `@@iterator` functions
    - [182668](http://trac.webkit.org/changeset/182668) Implement `Array.prototype.values`
    - [182653](http://trac.webkit.org/changeset/182653) Enable `Symbol` in web pages
    - [182343](http://trac.webkit.org/changeset/182343) Implement ES6 `Object.getOwnPropertySymbols`
    - [182218](http://trac.webkit.org/changeset/182218) class syntax should allow static setters and getters
    - [181618](http://trac.webkit.org/changeset/181618) Enable ES6 classes by default
    - [181497](http://trac.webkit.org/changeset/181497) Add binary and octal literal support
    - [181419](http://trac.webkit.org/changeset/181419) "static" should not be a reserved keyword in non-strict mode even when ES6 class is enabled
    - [181333](http://trac.webkit.org/changeset/181333) Upgrade Map, Set and WeakMap constructor interface
    - [181293](http://trac.webkit.org/changeset/181293) Support extends and super keywords. `class Foo extends Base { super }`
    - [181183](http://trac.webkit.org/changeset/181183) Object Literal Extensions - Methods. `o={foo(){return 10;}};o.foo()`
    - [181121](http://trac.webkit.org/changeset/181121) Object Literal Extensions - Shorthand Properties (Identifiers). `Object.keys({a,b}).join() === "a,b"`
    - [181084](http://trac.webkit.org/changeset/181084) Implement ES6 StringIterator.
    - [181077](http://trac.webkit.org/changeset/181077) Upgrade ES6 Iterator interfaces
    - [180370](http://trac.webkit.org/changeset/180370) Implement `Array.from()`
    - [179429](http://trac.webkit.org/changeset/179429) Implement ES6 Symbol. `var sym = new Symbol()`
    - [179371](http://trac.webkit.org/changeset/179371) Implement ES6 class syntax without inheritance support. `class Human { constructor() {} method() {} }`
    - [178954](http://trac.webkit.org/changeset/178954) Add a build flag for ES6 class syntax. `ES6_CLASS_SYNTAX`
    - [178662](http://trac.webkit.org/changeset/178662) Support Array.of construction. `Array.of("hello", "Array.of")`
    - [177978](http://trac.webkit.org/changeset/177978) Implement ES6 String.prototype.repeat(count)
    - [177314](http://trac.webkit.org/changeset/177314) cloneNode(true) does not clone nested template elements contents. `${string template}` and `node.cloneNode(true)`
    - [176404](http://trac.webkit.org/changeset/176404) Rename `String.prototype.contains` to `String.prototype.includes`
    - [174049](http://trac.webkit.org/changeset/174049) Simple ES6 feature: Number constructor extras. `Number.isNaN()`, `Number.isSafeInteger()`
    - [174036](http://trac.webkit.org/changeset/174036) Disable function.arguments
    - [173839](http://trac.webkit.org/changeset/173839) Simple ES6 feature: Number constructor extras.
        - `Number.EPSILON`
        - `Number.MAX_SAFE_INTEGER`
        - `Number.MIN_SAFE_INTEGER`
        - `Number.isFinite`
        - `Number.isInteger`
        - `Number.parseFloat`
        - `Number.parseInt`
    - [173761](http://trac.webkit.org/changeset/173761) Simple ES6 feature:String prototype additions.
        - `String#startWith`
        - `String#endWith`
        - `String#contains`
- iOS 8
    - [170517](http://trac.webkit.org/changeset/170517) [iOS] iOS 8 beta 2 ES6 'Set' clear() broken.
    - [169751](http://trac.webkit.org/changeset/169751) In a certain app state, Array.prototype.filter() returns incorrect results
    - [169598](http://trac.webkit.org/changeset/169598) ArrayIterator should not be exposed in Safari 8
    - [169162](http://trac.webkit.org/changeset/169162) Array.prototype.find and findIndex should skip holes
    - [167797](http://trac.webkit.org/changeset/167797) Implement Array.prototype.find()
    - [167380](http://trac.webkit.org/changeset/167380) Simple ES6 feature: `Array.prototype.fill`
    - [167189](http://trac.webkit.org/changeset/167189) Math.fround() should be an intrinsic
    - [165795](http://trac.webkit.org/changeset/165795) Implement Math.hypot
    - [165047](http://trac.webkit.org/changeset/165047) Implement Number.prototype.clz()
    - [160876](http://trac.webkit.org/changeset/160876) Implement ArrayBuffer.isView
    - [159031](http://trac.webkit.org/changeset/159031) Implement Set iterators
    - [159008](http://trac.webkit.org/changeset/159008) Add Map Iterators
    - [158929](http://trac.webkit.org/changeset/158929) Map.forEach crashes on deleted values
    - [158793](http://trac.webkit.org/changeset/158793) Support iteration of the Arguments object. `for (... of arguments)`
    - [158401](http://trac.webkit.org/changeset/158401) Implement basic ES6 Math functions
    - [157545](http://trac.webkit.org/changeset/157545) Implement ES6 spread operator. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator
    - [156791](http://trac.webkit.org/changeset/156791) Implement Array key, value and entries iterators
    - [156785](http://trac.webkit.org/changeset/156785) [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) Implement prefixed-destructuring assignment. `var [a, b] = [b, a];`
    - [156910](http://trac.webkit.org/changeset/156910) Support `for-of` syntax
    - [155473](http://trac.webkit.org/changeset/155473) Support WeakMap
    - [155008](http://trac.webkit.org/changeset/155008) Support structured clone of Map and Set
    - [154916](http://trac.webkit.org/changeset/154916) Implement ES6 Set class
    - [154861](http://trac.webkit.org/changeset/154861) Implement ES6 Map object
    - [154630](http://trac.webkit.org/changeset/154630) Object.defineProperty should be able to create a PropertyDescriptor where m_attributes == 0
- iOS 7
    - [149159](http://trac.webkit.org/changeset/149159) Add support for Math.imul

### ES5
- iOS 10
    - [192855](http://trac.webkit.org/changeset/192855) Use a better RNG for Math.random()
    - [190280](http://trac.webkit.org/changeset/190280) Object.getOwnPropertyNames() does not return named properties
    - [190076](http://trac.webkit.org/changeset/190076) JSC should infer property types
- iOS 9
    - [188333](http://trac.webkit.org/changeset/188333) `XHR.setRequestHeader` should remove trailing and leading whitespaces from the header value
    - [188329](http://trac.webkit.org/changeset/188329) Implementation JavaScript watchdog using WTF::WorkQueue.
    - [186959](http://trac.webkit.org/changeset/186959) Function parameters should be parsed in the same parser arena as the function body
    - [186161](http://trac.webkit.org/changeset/186161) Implement ECMAScript Internationalization API
        - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl
        - http://www.ecma-international.org/ecma-402/1.0/#sec-8
    - [184767](http://trac.webkit.org/changeset/184767) Speed up new array construction in `Array.prototype.splice`
    - [183961](http://trac.webkit.org/changeset/183961) Optimize serialization of quoted JSON strings.
    - [183787](http://trac.webkit.org/changeset/183787) Large array shouldn't be slow
    - [183692](http://trac.webkit.org/changeset/183692) `Math.abs()` returns negative
    - [181868](http://trac.webkit.org/changeset/181868) defineGetter/defineSetter should throw exceptions
    - [177505](http://trac.webkit.org/changeset/177505) [GTK] Add support for FTL JIT on ARM64
    - [177315](http://trac.webkit.org/changeset/177315) [EFL] FTL JIT not working on ARM64
    - [173851](http://trac.webkit.org/changeset/173851) [Cocoa] Add UI delegate callback when window.close() is called
    - [172380](http://trac.webkit.org/changeset/172380) JSC Lexer is allowing octals 08 and 09 in strict mode functions
- iOS 8
    - [171323](http://trac.webkit.org/changeset/171323) [TypedArray] new Int32Array(new ArrayBuffer(100), 1, 1) shouldn't throw an error that says "RangeError: Byte offset and length out of range of buffer"
    - [170063](http://trac.webkit.org/changeset/170063) Avoid synchronous layout in window.scrollTo(0,0) when already at (0,0)
    - [169316](http://trac.webkit.org/changeset/169316) Object.prototype.toString() should use cached strings for null/undefined.
    - [169017](http://trac.webkit.org/changeset/169017) navigator.hardwareConcurrency
    - [167951](http://trac.webkit.org/changeset/167951) String.prototype.trim removes U+200B from strings.
    - [167584](http://trac.webkit.org/changeset/167584) Add Element.matches, the standard name for webkitMatchesSelector
        - Element.matches
        - Element.webkitMatchesSelector

        ```js
        <span id="lower1">lower 1</span>
        document.querySelector("lower1").webkitMatchesSelector("#lower1")
        ```

    - [167481](http://trac.webkit.org/changeset/167481) [iOS][WK2] Implement support for screen.{availHeight, availWidth, height, width} in WebKit2 for iOS.
        - screen.availHeight
        - screen.availWidth
        - screen.height
        - screen.width
    - [167272](http://trac.webkit.org/changeset/167272) [Function#bind] `Function.prototype.bind` itself is too slow
    - [167249](http://trac.webkit.org/changeset/167249) [Array#concat] `Array.prototype.concat` should allocate output storage only once.
    - [167199](http://trac.webkit.org/changeset/167199) [Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - [167165](http://trac.webkit.org/changeset/167165) [Function#bind] Rollout - Rewrite `Function.prototype.bind` as a builtin
    - [167020](http://trac.webkit.org/changeset/167020) [Function#bind] Rewrite `Function.prototype.bind` as a builtin
    - [164924](http://trac.webkit.org/changeset/164924) Optimized `querySelector(All)` when selector contains #id
    - [164835](http://trac.webkit.org/changeset/164835) Slow cases for function.apply and function.call should not require vm re-entry
    - [164819](http://trac.webkit.org/changeset/164819) `Math.{max, min}()` must not return after first NaN value
    - [164738](http://trac.webkit.org/changeset/164738) [Function#apply] `Function.prototype.apply` has a bad time with the spread operator
    - [164139](http://trac.webkit.org/changeset/164139) [Array#...] Implement a few more Array prototype functions in JS
    - [163960](http://trac.webkit.org/changeset/163960) Make it possible to implement JS builtins in JS
    - [163321](http://trac.webkit.org/changeset/163321) Simplified name scope creation for function expressions. 3X speedup on js/regress/script-tests/function-with-eval.js.
    - [163208](http://trac.webkit.org/changeset/163208) [URL] Implement (most of) URL API
    - [163024](http://trac.webkit.org/changeset/163024) Remove ENABLE(JAVASCRIPT_DEBUGGER) guards
    - [159679](http://trac.webkit.org/changeset/159679) Remove ENABLE_WORKERS
    - [158877](http://trac.webkit.org/changeset/158877) DOMTokenList::add can add duplicated values if arguments had duplicated values
    - [158714](http://trac.webkit.org/changeset/158714) `getComputedStyle(x).lineHeight` is affected by zooming
    - [158663](http://trac.webkit.org/changeset/158663) HTMLCollection should not be NodeList
    - [158628](http://trac.webkit.org/changeset/158628) Implement base64url encoding from RFC 4648
    - [154881](http://trac.webkit.org/changeset/154881) `setAttributeNode()` does not set the new value to an existing attribute if specified attribute is in a different case.
    - [154614](http://trac.webkit.org/changeset/154614) `document.body.scrollTop` & `document.documentElement.scrollTop` differ cross-browser.
    - [152859](http://trac.webkit.org/changeset/152859) Make `atob()` / `btoa()` argument non optional
- iOS 7
    - [152554](http://trac.webkit.org/changeset/152554) `Range.getClientRects()` not working correctly for partially contained vertically styled text nodes
    - [152380](http://trac.webkit.org/changeset/152380) Guard remaining calls to decodeURIComponent with a try/catch.
    - [152005](http://trac.webkit.org/changeset/152005) getComputedStyle().width wrong after text changed
    - [151951](http://trac.webkit.org/changeset/151951) Add support for `document.currentScript`
    - [151877](http://trac.webkit.org/changeset/151877) `screen.availWidth` always returns width of primary display
    - [150883](http://trac.webkit.org/changeset/150883) `String(new Date(2010,10,1))` is wrong in KRAT, YAKT
    - [150659](http://trac.webkit.org/changeset/150659) We broke `!(0/0)`
    - [150469](http://trac.webkit.org/changeset/150469) dispatchEvent call can execute javascript and blow away endRoot from underneath
    - [149152](http://trac.webkit.org/changeset/149152) Fix problems with processing negative zero on DFG.
    - [145628](http://trac.webkit.org/changeset/145628) [Array#sort] `Array.prototype.sort` should at least try to be PTIME even when the array is in some bizarre mode
    - [144647](http://trac.webkit.org/changeset/144647) `getComputedStyle` not implemented for `-webkit-columns` shorthand
    - [144485](http://trac.webkit.org/changeset/144485) `getComputedStyle` not implemented for `-webkit-column-rule` shorthand

### JavaScript Lv0
- iOS10
    - [196004](http://trac.webkit.org/changeset/196004) `Object#lookupGetter` / `Object#lookupSetter` does not work for native bindings.
    - [195694](http://trac.webkit.org/changeset/195694) `window.atob` should ignore spaces in input

### Timer
- iOS 9
    - [183985](http://trac.webkit.org/changeset/183985) [JS] Throttle `requestAnimationFrame` in subframes that are outside the viewport
    - [176297](http://trac.webkit.org/changeset/176297) [JS] Add a setting to toggle DOMTimer throttling support
- iOS 8
    - [169299](http://trac.webkit.org/changeset/169299) [JS] [iOS][WK2] REGRESSION (iOS WebKit2): requestAnimationFrame fires more than once between layer tree commits
- iOS 7
    - [150015](http://trac.webkit.org/changeset/150015) [JS] `requestAnimationFrame` performance issues

### Promises
- iOS 9
    - [173681](http://trac.webkit.org/changeset/173681) Drop Promise.cast.
- iOS 8
    - [164722](http://trac.webkit.org/changeset/164722) ENABLE_PROMISES is improperly specified as ENABLE_PROMISE in Features.pm
    - [164396](http://trac.webkit.org/changeset/164396) Convert Promise.prototype.catch to be a built-in
    - [161365](http://trac.webkit.org/changeset/161365) Implement Promise.all()
    - [161330](http://trac.webkit.org/changeset/161330) Implement Promise.race()
    - [161241](http://trac.webkit.org/changeset/161241) Update Promises to the → https://github.com/domenic/promises-unwrapping spec
    - [158317](http://trac.webkit.org/changeset/158317) Add a way to fulfill promises from DOM code
    - [154847](http://trac.webkit.org/changeset/154847) Add ENABLE guards for Promises
    - [154670](http://trac.webkit.org/changeset/154670) Revert "Add support for Promises"
    - [154629](http://trac.webkit.org/changeset/154629) Add support for Promises

### WebAssembly
- iOS 10
    - [190690](http://trac.webkit.org/changeset/190690) Add an LLVM IR generator for WebAssembly
    - [190130](http://trac.webkit.org/changeset/190130) Implement min and max instructions in WebAssembly
    - [190125](http://trac.webkit.org/changeset/190125) Implement the conditional instruction in WebAssembly
    - [190105](http://trac.webkit.org/changeset/190105) Implement the comma instruction in WebAssembly
    - [190080](http://trac.webkit.org/changeset/190080) Implement call statements and call expressions of type void in WebAssembly
    - [190062](http://trac.webkit.org/changeset/190062) Implement Store expressions in WebAssembly
    - [190043](http://trac.webkit.org/changeset/190043) Implement SetLocal and SetGlobal expressions in WebAssembly
    - [190002](http://trac.webkit.org/changeset/190002) Implement the arithmetic instructions for doubles in WebAssembly
    - [189993](http://trac.webkit.org/changeset/189993) Implement linear memory instructions in WebAssembly
        ```js
        function asmModule(global, imports, buffer) {
            "use asm";
            var u8a = new Uint8Array(buffer);

            return {};
        }
        var imports = {};
        var buffer = new ArrayBuffer(16);
        var module = loadWebAssembly("a.wasm", imports, buffer);
        ```

    - [189984](http://trac.webkit.org/changeset/189984) Implement type conversion instructions in WebAssembly
    - [189946](http://trac.webkit.org/changeset/189946) Convert return values from JavaScript functions to the expected types in WebAssembly

        ```js
        function asmModule(global, imports, buffer) {
            "use asm";
            var fn1 = imports.fn1;
            function returnFn1() {
                return fn1() | 0;
            }
            return {
                returnFn1: returnFn1,
            };
        }
        var imports = {
            fn1: () => 1,
        };
        var module = loadWebAssembly("a.wasm", imports);
        module.returnFn1(); // -> 1
        ```

    - [189918](http://trac.webkit.org/changeset/189918) Calling a float function on x86 in WebAssembly incorrectly returns a double
    - [189917](http://trac.webkit.org/changeset/189917) Save and restore callee save registers in WebAssembly
    - [189892](http://trac.webkit.org/changeset/189892) Implement indirect calls in WebAssembly
    - [189846](http://trac.webkit.org/changeset/189846) Implement imported global variables in WebAssembly
    - [189844](http://trac.webkit.org/changeset/189844) Fix asm.js errors in WebAssembly tests
    - [189822](http://trac.webkit.org/changeset/189822) Implement calls to JavaScript functions in WebAssembly
        - `loadWebAssembly`
        - https://github.com/WebAssembly/polyfill-prototype-1/blob/master/jslib/load-wasm.js#L6
    - [189744](http://trac.webkit.org/changeset/189744) Implement the arithmetic instructions for floats in WebAssembly
    - [189645](http://trac.webkit.org/changeset/189645) Implement the relational instructions for floats in WebAssembly
    - [189624](http://trac.webkit.org/changeset/189624) Add initial support for floats in WebAsssembly
    - [189599](http://trac.webkit.org/changeset/189599) Implement switch statements in WebAssembly
    - [189584](http://trac.webkit.org/changeset/189584) Implement global variables in WebAssembly
    - [189582](http://trac.webkit.org/changeset/189582) Convert arguments to WebAssembly functions to the declared types
    - [189563](http://trac.webkit.org/changeset/189563) Implement internal calls in WebAssembly
    - [189549](http://trac.webkit.org/changeset/189549) Implement the relational instructions for doubles in WebAssembly
    - [189532](http://trac.webkit.org/changeset/189532) Refactor the test for the arithmetic instructions in WebAssembly
    - [189514](http://trac.webkit.org/changeset/189514) Implement control flow statements in WebAssembly
    - [189499](http://trac.webkit.org/changeset/189499) Implement all the arithmetic and logical instructions in WebAssembly
    - [189494](http://trac.webkit.org/changeset/189494) Add initial support for doubles in WebAssembly
    - [189458](http://trac.webkit.org/changeset/189458) Implement the relational instructions in WebAssembly
    - [189396](http://trac.webkit.org/changeset/189396) Implement the signed division instruction in WebAssembly
    - [189382](http://trac.webkit.org/changeset/189382) Implement the GetLocal and SetLocal instructions in WebAssembly
    - [189303](http://trac.webkit.org/changeset/189303) Implement some arithmetic instructions in WebAssembly
    - [189284](http://trac.webkit.org/changeset/189284) Initial implementation of WebAssembly function compiler
    - [189079](http://trac.webkit.org/changeset/189079) Create WebAssembly functions
    - [188808](http://trac.webkit.org/changeset/188808) Parse control flow statements in WebAssembly
    - [188778](http://trac.webkit.org/changeset/188778) Implement WebAssembly function parser
    - [188099](http://trac.webkit.org/changeset/188099) Parse the entire WebAssembly modules
    - [187550](http://trac.webkit.org/changeset/187550) Implement WebAssembly module parser
    - [187531](http://trac.webkit.org/changeset/187531) Implement WebAssembly module parser
    - [187254](http://trac.webkit.org/changeset/187254) Implement WebAssembly modules

### INTL
- iOS 10
    - [195431](http://trac.webkit.org/changeset/195431) [INTL] Implement `Array.prototype.toLocaleString` in ECMA-402
    - [195381](http://trac.webkit.org/changeset/195381) [INTL] Implement `Date.prototype.toLocaleTimeString` in ECMA-402
    - [195330](http://trac.webkit.org/changeset/195330) [INTL] Implement `Date.prototype.toLocaleDateString` in ECMA-402
    - [195138](http://trac.webkit.org/changeset/195138) [INTL] Implement `Date.prototype.toLocaleString` in ECMA-402
    - [194395](http://trac.webkit.org/changeset/194395) [INTL] Implement `DateTime Format Functions`
    - [194387](http://trac.webkit.org/changeset/194387) [INTL] Implement `Intl.DateTimeFormat.prototype.resolvedOptions()`
    - [194328](http://trac.webkit.org/changeset/194328) [INTL] Implement `String.prototype.localeCompare` in ECMA-402
    - [194253](http://trac.webkit.org/changeset/194253) [INTL] Implement Collator Compare Functions
    - [193679](http://trac.webkit.org/changeset/193679) [INTL] Implement `String.prototype.toLocaleUpperCase` in ECMA-402
    - [193611](http://trac.webkit.org/changeset/193611) [INTL] Implement `String.prototype.toLocaleLowerCase` in ECMA-402
    - [193493](http://trac.webkit.org/changeset/193493) [INTL] Implement `Number.prototype.toLocaleString` in ECMA-402
    - [191406](http://trac.webkit.org/changeset/191406) [INTL] Implement `Intl.Collator.prototype.resolvedOptions()`
    - [189811](http://trac.webkit.org/changeset/189811) [INTL] Implement `supportedLocalesOf` on Intl Constructors
- iOS 9
    - [187575](http://trac.webkit.org/changeset/187575) [INTL] Implement basic types for ECMAScript Internationalization API


