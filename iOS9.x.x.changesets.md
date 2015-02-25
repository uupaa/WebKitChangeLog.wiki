## iOS 9.x.x Changesets

WebKit 600.1.4 以降の変化をまとめました。

- Canvas
    - Canvas の最大サイズが 2048x2048 から 16384x16384 に変更されました
    - 2048px 以上の Canvas を作成することで GPU アクセラレーションをOFFにするワークアラウンドは機能しなくなりました
- CSS
    - CSS 4 の取り込みが始まりました
    - `calc()` の不具合が多数修正されています
    - grad や ms といった単位が利用可能になりました
    - `-webkit-animation-*` がアンプレフィックスになりました
- Develop
    - console.table が実装されました
- DOM
    - ES6 のテンプレート文字列を cloneNode(true)できない不具合が修正されました
- JavaScript/ES6
    - add `Array.from()`
    - add `Array.of()`
    - add `new Symbol()`
    - add `class Foo { }`
    - add `String#repeat()`
    - add `Number.isNaN()`
    - add `Number.isSafeInteger()`
    - add `Number.EPSILON`
    - add `Number.MAX_SAFE_INTEGER`
    - add `Number.MIN_SAFE_INTEGER`
    - add `Number.isFinite()`
    - add `Number.isInteger()`
    - add `Number.parseFloat()`
    - add `Number.parseInt()`
    - add `String#startWith()`
    - add `String#endWith()`
    - add `String#contains()` -> `String#includes()`
    - drop `Promise.cast()`
- Stream
    - add ReadableStream
- SVG
    - add `-webkit-mask-image`
- WebGL
    - implement some WebGL1 extension support.
    - begin WebGL2 support
- Web Notifications
    - support
- WebSQL
    - remove function on WebWorkers
- WebWorkers
    - remove support for SharedWorkers

