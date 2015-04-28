# Feature list in WebKit
    - [WebCore](http://trac.webkit.org/browser/trunk/Source/WebCore/features.json)
        - Streams
        - CSS Grid Layout Level 1
        - CSS Selectors Level 4
        - CSS Media Queries Level 4
        - CSS Positioned Layout Module Level 3
        - CSS Shapes Level 1
        - Element.closest()
        - Force Click Events (Prototyping)
        - Readable Streams
        - CSS Selector :any-link
        - CSS Selector :lang() level 4
        - CSS Selector :matches()
        - CSS Selector :not() level 4
        - CSS Selector :nth-child(An+B of selector list) and :nth-last-child(An+B of selector list)
        - CSS Selector :placeholder-shown
        - Case-insensitive attribute selectors
        - Interaction Media Features (pointer, hover, any-pointer, any-hover)
        - MicroData (Removed)
        - Navigator.hardwareConcurrency
        - Position: sticky
        - Readable Streams
        - Shape outside for floats
        - Shared Web Workers(Removed)
    - [JavaScriptCore](http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/features.json)
        - ASM.js
        - ES6
            - Classes
            - WeakMap
            - Map data structure
            - Set data structure
            - Number extensions (ES6)
            - Octal and binary literals
            - Promise Objects
            - Symbol Objects
            - for...of loops
        - ES7
            - Array.prototype.includes

# HTML/DOM/CSS

## ForceMouseEvent

`window.WebKitMouseForceEvent`, `HTMLElement#webkitmouseforcecancelled`, `HTMLElement#webkitmouseforcechanged`, `HTMLElement#webkitmouseforceclick`, `HTMLElement#webkitmouseforcedown`, `HTMLElement#webkitmouseforceup`, `HTMLElement#webkitmouseforcewillbegin`
`MouseEvent#force` property が追加されました

```IDL
 interface MouseEvent : UIEvent {
     [Conditional=POINTER_LOCK]      readonly attribute long             movementX;
     [Conditional=POINTER_LOCK]      readonly attribute long             movementY;
+    [Conditional=MOUSE_FORCE_EVENTS]readonly attribute double           force;
 }
```


# ES6

## Object.assign

Object.assign(obj, source1, ... sourceN) は、 sources 自身が持っている列挙可能なプロパティ(prototypeは参照しない)を obj に mixin します。

```js
// Cloning an object
var source = { a: 1 };
var cloned = Object.assign({}, source); // { a: 1 }
```

```js
// Merging objects
var source1 = { a: 1 };
var source2 = { b: 2 };
var source3 = { c: 3 };
var source4 = { c: 4 }; // overwrite!
var result = Object.assign({}, source1, source2, source3, source4); // { a: 1, b: 2, c: 4 }
source1.a = 999; // ineffective
console.log(result); // { a: 1, b: 2, c: 4 }
```

## Object.getOwnPropertySymbols

Object.getOwnPropertySymbols(obj) はオブジェクトが持つ全てのシンボルキーの配列を返します。

```js
var obj = {};
var key = "es3keyword";
var sym = Symbol("es6symbol");

obj[key] = 1;
obj[sym] = 2;

var kv1 = Object.getOwnPropertyNames(obj);   // ["es3keyword"]
var kv2 = Object.getOwnPropertySymbols(obj); // [Symbol(es6symbol)]
```

Object.getOwnPropertySymbols(obj) で得られた配列は for ... in や for ... of でイテレートする事はできますが、
Array#join を行うと TypeError が発生し、JSON.stringify を行うと存在しないかのように扱われます。ご注意ください。

```
console.log(kv1.join("")); // "es3keyword"
console.log(kv2.join("")); // TypeError
JSON.stringify(kv2);       // "[null]"
```

## Object Literal Property Value Shorthand

```js
var a = 1, b = 2;
var es5obj = { a: 1, b: 2 };
var es6obj = { a, b }; // プロパティ名と変数名が同じなら省略可能
```

## Octet and Binary literal

ES6 では、数値の先頭が `0o` か `0O` なら8進数として扱い、
`0b` または `0B` なら 2進数として扱います。

```js
0o12 === 0x0a
Number("0o12") === 0x0a
```

```
0b1010 === 0x0a
Number("0b1010") === 0x0a
```

