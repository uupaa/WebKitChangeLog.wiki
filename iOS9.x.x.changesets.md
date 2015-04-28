## iOS 9.x.x Changesets

WebKit 600.1.4 以降の変化をまとめました。  
WebKit の Changeset から読み取れる情報を元に構成されており、検証中のものが多く含まれています。あくまで予想です。

- Feature List (2015-03-30)
    - WebKit版の feature list の提供が始まるかもしれません ( [例](./Examples#featurelistinwebkit) )
        - [WebCore](http://trac.webkit.org/browser/trunk/Source/WebCore/features.json)
        - [JavaScriptCore](http://trac.webkit.org/browser/trunk/Source/JavaScriptCore/features.json)
    - これは [Chromium feature list](https://www.chromestatus.com/features) や [IE feature list](https://status.modern.ie/) とよく似た情報を、サードパーティ開発者(我々WebDeveloper)に提供する準備のようにも見えます

- HTML/DOM/CSS
    - `ForceMouseEvent` の実装が開始されました ( [例](./Examples#forcemouseevent) )
    - CSS Animations Level 2 のサポートに向けた作業が開始されました。`CSS_ANIMATIONS_LEVEL_2`
        - `-webkit-animation-trigger`
    - ES6 のテンプレート文字列を node.cloneNode(true)できない不具合が修正されました
    - `<attachment>` の実装が始まりました
    - CSS 4 の実装が始まりました
    - `calc()` の不具合が多数修正されました
    - CSS calc で grad や ms などの単位系が利用可能になりました
    - CSS `-webkit-animation-*` のプレフィックスが取れました
    - CSS `-webkit-transform-*` のプレフィックスが取れました
    - CSS `mix-blend-mode:plus-lighter"` と `mix-blend-mode:plus-darker` が実装されました
    - CSS `font-synthesis` が実装されました
- JavaScript/ES6/ES7
    - `template literals` が実装されました
    - `Number.clz` が削除され `Math.clz32` が実装されました
    - `String.fromCodePoint` が実装されました
    - `String.codePointAt` が実装されました
    - `Object.is` が実装されました
    - `WeakSet` が実装されました
    - `Symbol` が実装されました
    - `Array.prototype.values` が実装されました
    - `Object.assign` が実装されました ( [例](./Examples#objectassign) )
    - `Object.getOwnPropertySymbols` が実装されました ( [例](./Examples#objectgetownpropertysymbols) )
    - Object Literal Property Value Shorthand が実装されました ( [例](./Examples#object-literal-property-value-shorthand) )
    - Octet literal と Binary literal の実装が入りました ( [例](./Examples#octet-and-binary-literal) )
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


