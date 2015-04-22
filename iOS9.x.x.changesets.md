## iOS 9.x.x Changesets

WebKit 600.1.4 以降の変化をまとめました。  
WebKit の Changeset から読み取れる情報を元に構成されており、検証中のものが多く含まれています。あくまで予想です。

- HTML/DOM/CSS
    - CSS Animations Level 2 のサポートに向けた作業が開始されました。`CSS_ANIMATIONS_LEVEL_2`
        - `-webkit-animation-trigger`
    - ES6 のテンプレート文字列を node.cloneNode(true)できない不具合が修正されました
    - `<attachment>` の実装が始まりました
    - CSS 4 の実装が始まりました
    - `calc()` の不具合が多数修正されました
    - CSS calc で grad や ms などの単位系が利用可能になりました
    - `-webkit-animation-*` がアンプレフィックスされました
    - `style="mix-blend-mode:plus-lighter"` と `plus-darker` がサポートされました
- JavaScript/ES6
    - Object Literal Property Value Shorthand が実装されました

        ```js
            var a = 1, b = 2;
            var es5obj = { a: 1, b: 2 };
            var es6obj = { a, b }; // プロパティ名と変数名が同じなら省略可能
        ```

    - Octet literal の実装が入りました。 `Number("0o12") === 0x0a`
    - Binary literal の実装が入りました。 `Number("0b1010") === 0x0a`
    - String
        - String Iterator の実装が入りました
    - add `new Symbol()`
    - add `class Foo extends Base { super }`
    - add `Array.from()`, `Array.of()`
    - add `Number.isNaN()`, `Number.isSafeInteger()`
    - add `Number.EPSILON`, `Number.MAX_SAFE_INTEGER`, `Number.MIN_SAFE_INTEGER`
    - add `Number.isFinite()`, `Number.isInteger()`, `Number.parseFloat()`, `Number.parseInt()`
    - add `String#repeat()`, `String#startWith()`, `String#endWith()`, `String#includes()`
    - add `console.table()`
    - drop `Promise.cast()`
- Canvas
    - 多数のCanvasを持つページにおけるCanvasのキャッシュヒット率が改善されました
    - ctx.ellipse() が実装されました
    - iOS Mobile Safari における Canvas の最大サイズが 2048 x 2048 から 16384 x 16384 に変更されました
    - 2048px 以上の Canvas を作成することで GPU アクセラレーションをOFFにするワークアラウンドは機能しなくなりました
- Stream
    - Stream の実装が始まりました
- SVG
    - `-webkit-mask-image` が実装されました
- WebGL
    - WebGL2 の実装が始まりました
    - 幾つかの WebGL1 extension がサポートされました
- Web Notifications
    - Web Notifications の実装が始まりました
- WebSQL
    - WebWorkers で WebSQL が利用不能になりました
- WebWorkers
    - SharedWorkers が再び利用不能になりました
