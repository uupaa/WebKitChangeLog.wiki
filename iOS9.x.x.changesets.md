## iOS 9.x.x Changesets

WebKit 600.1.4 以降の変化をまとめました。  
WebKit の Changeset から読み取れる情報を元に構成されており、検証中のものが多く含まれています。あくまで予想です。

- Feature List
    - 将来的に利用可能になる予定の機能の一覧(features.json)の提供が開始されました (2015-03-30)
        - これは IE の [feature table](https://status.modern.ie/) や
          Chromium の [feature table](https://www.chromestatus.com/features) と同様の情報を提供するための物と期待しています。
    - [Source/WebCore/features.json](http://trac.webkit.org/browser/trunk/Source/WebCore/features.json)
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
    - [Source/JavaScriptCore/features.json](http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/features.json)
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
- HTML/DOM/CSS
    - Forceクリックイベントのサポートに向けた作業が開始されました
        - `WebKitMouseForceEvent`
        - `webkitmouseforcecancelled`, `webkitmouseforcechanged`, `webkitmouseforceclick`, `webkitmouseforcedown`, `webkitmouseforceup`, `webkitmouseforcewillbegin`
        - MouseEvent#force property が追加されました

            ```IDL
             interface MouseEvent : UIEvent {
                 [Conditional=POINTER_LOCK]      readonly attribute long             movementX;
                 [Conditional=POINTER_LOCK]      readonly attribute long             movementY;
            +    [Conditional=MOUSE_FORCE_EVENTS]readonly attribute double           force;
             }
            ```

    - CSS Animations Level 2 のサポートに向けた作業が開始されました。`CSS_ANIMATIONS_LEVEL_2`
        - `-webkit-animation-trigger`
    - ES6 のテンプレート文字列を node.cloneNode(true)できない不具合が修正されました
    - `<attachment>` の実装が始まりました
    - CSS 4 の実装が始まりました
    - `calc()` の不具合が多数修正されました
    - CSS calc で grad や ms などの単位系が利用可能になりました
    - `-webkit-animation-*` のプレフィックスが取れました
    - `-webkit-transform-*` のプレフィックスが取れました
    - `style="mix-blend-mode:plus-lighter"` と `plus-darker` がサポートされました
- JavaScript/ES6/ES7
    - `String.codePointAt()` が実装されました
    - `Object.is` が実装されました
    - `WeakSet` が実装されました
    - `Symbol` が実装されました
    - `Array.prototype.values` が実装されました
    - `Object.getOwnPropertySymbols` が実装されました
    - Object Literal Property Value Shorthand が実装されました

        ```js
            var a = 1, b = 2;
            var es5obj = { a: 1, b: 2 };
            var es6obj = { a, b }; // プロパティ名と変数名が同じなら省略可能
        ```

    - Octet literal の実装が入りました。 `Number("0o12") === 0x0a`
    - Binary literal の実装が入りました。 `Number("0b1010") === 0x0a`
    - String Iterator の実装が入りました。
    - `class Foo extends Base { super }` が利用可能になりました
    - `Array.from()`, `Array.of()` が実装されました
    - `Number.isNaN()`, `Number.isSafeInteger()` が実装されました
    - `Number.EPSILON`, `Number.MAX_SAFE_INTEGER`, `Number.MIN_SAFE_INTEGER` が実装されました
    - `Number.isFinite()`, `Number.isInteger()`, `Number.parseFloat()`, `Number.parseInt()` が実装されました
    - `String#repeat()`, `String#startWith()`, `String#endWith()`, `String#includes()` が実装されまました
    - `console.table()` が実装されました
    - `Promise.cast()` が削除されました
- Canvas
    - `drawImage()` の security hole が修正されました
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
- WebAudio
    - WebAudio 再生中 ▶ phone call ▶ WebAudio をリスタートできない不具合が修正されました


