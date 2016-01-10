iOS 10 に入るかもしれない変化をまとめました。  
WebKit の Changeset から読み取れる情報を元に構成されており、検証中のものが多く含まれています。あくまで予想です。

- HTML/DOM
    - [192953](http://trac.webkit.org/changeset/192953) `<picture>` が実装されました
    - [189950](http://trac.webkit.org/changeset/189950) HTMLSlotElement が追加されました
    - [190256](http://trac.webkit.org/changeset/190256) Shadow DOM の再実装が開始されました

        ```js
        var shadowHost = document.querySelector("tagName");
        shadowHost.attachShadow({ mode: "open" });
        ```
- CSS
    - [191590](http://trac.webkit.org/changeset/191590) `border-image-repeat: space` が実装されました
    - [191452](http://trac.webkit.org/changeset/191452) [`touch-action: manipulation`](https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action) が実装されました
    - [191252](http://trac.webkit.org/changeset/191252) `revert` が実装されました
    - [191178](http://trac.webkit.org/changeset/191178) [`all` property](https://developer.mozilla.org/en-US/docs/Web/CSS/all)が実装されました
    - [191151](http://trac.webkit.org/changeset/191151) [`unset` keyword](https://developer.mozilla.org/en-US/docs/Web/CSS/unset) が実装されました
    - [191128](http://trac.webkit.org/changeset/191128) CSS Variables が再実装されました
    - [189841](http://trac.webkit.org/changeset/189841) ShadowRoot 関連の `:host` pseudo class が実装されました

- JavaScript
    - ES6
        - Modules の追加実装が活発に行われています。iOS 9 のリリースに間に合わなかった実装もだいたい出揃ってきました(Proxy, TailCall, Modulesはこれからです)
        - [194643](http://trac.webkit.org/changeset/194643) Boolean, Number, Map, RegExp, Set の subclass 化が可能になりました
        - [194612](http://trac.webkit.org/changeset/194612) Array の subclass 化が可能になりました
        - [193974](http://trac.webkit.org/changeset/193974) `Symbol.hasInstance` が実装されました
        - [192671](http://trac.webkit.org/changeset/192671) rest parameters が実装されました
        - [191875](http://trac.webkit.org/changeset/191875) Generator Syntax が実装されました
        - [191815](http://trac.webkit.org/changeset/191815) `Symbol.toStringTag` が実装されました。
            - `Object.getOwnPropertyNames(Symbol)` -> `[..."toStringTag"]`
            - `Symbol.toStringTag` は `Object.prototype.toString.call(object)` で使用される文字列になります
        - [191235](http://trac.webkit.org/changeset/191235) `String.prototype.normalize` が実装されました
        - [190429](http://trac.webkit.org/changeset/190429) `TypedArray.prototype` subclass 化が実装されました。TypedArray で forEach などが利用可能になりました
    - ES5
        - [192855](http://trac.webkit.org/changeset/192855) `Math.random()` の内部実装が改善されました。Xorshift+ が採用されました
    - INTL
        - [194387](http://trac.webkit.org/changeset/194387) `DateTimeFormat.prototype.resolvedOptions()` が実装されました
        - [194328](http://trac.webkit.org/changeset/194328) `String.prototype.localeCompare()` が実装されました
        - [193679](http://trac.webkit.org/changeset/193679) `String.prototype.toLocaleUpperCase()` が実装されました
        - [193611](http://trac.webkit.org/changeset/193611) `String.prototype.toLocaleLowerCase()` が実装されました
        - [193493](http://trac.webkit.org/changeset/193493) `Number.prototype.toLocaleString()` が実装されました

- Canvas
    - [191064](http://trac.webkit.org/changeset/191064) CanvasRenderingContext2D::commit が NOPで実装されました
        - [CanvasProxy は2015/12 に検討中止になりました。現在はそれに代わる OffscreenCanvas の仕様策定が進められています](https://github.com/uupaa/LatestLog/blob/master/2015-12.md#canvasproxy-api-died-consideration-of-offscreencanvas-began)

- Media
    - [192602](http://trac.webkit.org/changeset/192602) `MediaDevices.getSupportedConstraints` が実装されました
    - [192027](http://trac.webkit.org/changeset/192027) 音声トラックを持たないvideo要素は音楽の再生の邪魔をしないようになりました
    - [189982](http://trac.webkit.org/changeset/189982) navigator.mediaDevices.enumerateDevices() が実装されました

- Image
    - PNG
        - [194503](http://trac.webkit.org/changeset/194503) APNG decoder のメモリ効率が改善されました(iOS9 では富豪的なメモリの使い方をしていました)

- IndexedDB
    - [189746](http://trac.webkit.org/changeset/189746) iOS 9 までの実装は Legacy IDB と呼ばれ、新しい実装は Modern IDB と呼ばれる事になりました。Modern IDB の実装が進んでいます

- WebGL
    - [192607](http://trac.webkit.org/changeset/192607) `<video>` からのテクスチャの取り込み速度が改善されました

- WebAssembly
    - WebAssembly の実装が活発に行われています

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

- WebAnimations
    - [192093](http://trac.webkit.org/changeset/192093) 実装が始まりました
- Fetch API
    - [194140](http://trac.webkit.org/changeset/194140) 実装が始まりました
- WebWorkers
    - [192810](http://trac.webkit.org/changeset/192810) `location.origin` が実装されました
- Color format
    - [192023](http://trac.webkit.org/changeset/192023) `#RGBA`, `#RRGGBBAA` color format をサポートしました。DOM, HTML, SVG, CSS, Canvas などで RGBA32 format を利用できます。
- WebComponents, Custom Elements, HTML imports
    - しばらくは実装する予定がないそうです

