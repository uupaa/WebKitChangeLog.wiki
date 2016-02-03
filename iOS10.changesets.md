iOS 10 に入るかもしれない変化をまとめました。  
WebKit の Changeset から読み取れる情報を元に構成されており、検証中のものが多く含まれています。あくまで予想です。

- HTML
    - [195627](http://trac.webkit.org/changeset/195627) `HTMLDataElement` が実装されました
    - [192953](http://trac.webkit.org/changeset/192953) `<picture>` が実装されました
    - Custom Elements
        - [195087](http://trac.webkit.org/changeset/195087) `document.defineCustomElement` が実装されました
        - 実装が開始されました

- DOM
    - [189950](http://trac.webkit.org/changeset/189950) HTMLSlotElement が追加されました

        ```js
        var shadowHost = document.querySelector("tagName");
        shadowHost.attachShadow({ mode: "open" });
        ```

- Shadow DOM
    - [195682](http://trac.webkit.org/changeset/195682) Add `Node#treeRoot`
    - [190256](http://trac.webkit.org/changeset/190256) Blinkと分離した時に一度は削除された Shadow DOM ですが、改めて実装が開始しました

- CSS
    - [195892](http://trac.webkit.org/changeset/195892) Support `break-after`, `break-before` and `break-inside`.
    - [191590](http://trac.webkit.org/changeset/191590) `border-image-repeat: space` が実装されました
    - [191452](http://trac.webkit.org/changeset/191452) [`touch-action: manipulation`](https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action) が実装されました
    - [191252](http://trac.webkit.org/changeset/191252) `revert` が実装されました
    - [191178](http://trac.webkit.org/changeset/191178) [`all` property](https://developer.mozilla.org/en-US/docs/Web/CSS/all)が実装されました
    - [191151](http://trac.webkit.org/changeset/191151) [`unset` keyword](https://developer.mozilla.org/en-US/docs/Web/CSS/unset) が実装されました
    - [191128](http://trac.webkit.org/changeset/191128) CSS Variables が再実装されました
    - [189841](http://trac.webkit.org/changeset/189841) ShadowRoot 関連の `:host` pseudo class が実装されました

- SVG
    - [195745](http://trac.webkit.org/changeset/195745) `<feComposite operator="lighter">` が実装されました
    - [195614](http://trac.webkit.org/changeset/195614) SVG を Canvas に流しこむ際に foreignObjects が含まれていなかったら汚染フラグを立たせないようにします

- JavaScript
    - ES2016
        - [196042](http://trac.webkit.org/changeset/196042) [JSC] make Object.getOwnPropertyDescriptors() work with non-JSObject types
        - [196040](http://trac.webkit.org/changeset/196040) [JSC] Implement `Object.getOwnPropertyDescriptors` proposal
    - ES2015
        - [196033](http://trac.webkit.org/changeset/196033) [ES6] bound functions .name property should be "bound " + the target function's name
        - Modules の追加実装が活発に行われています。iOS 9 のリリースに間に合わなかった実装もだいたい出揃ってきました(Proxy, TailCall, Modulesはこれからです)
        - Builtin クラスの subclass 化が可能になりました
            - [Function](http://trac.webkit.org/changeset/195070)
            - [String](http://trac.webkit.org/changeset/194998)
            - [Boolean, Number, Map, RegExp, Set](http://trac.webkit.org/changeset/194643)
            - [Array](http://trac.webkit.org/changeset/194612)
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
    - JavaScript Level 0
        - [195694](http://trac.webkit.org/changeset/195694) `window.atob()` が改行とスペースを無視するようになりました
    - INTL
        - [195138](http://trac.webkit.org/changeset/195138) `Date.prototype.toLocaleString()`  が実装されました
        - [194387](http://trac.webkit.org/changeset/194387) `DateTimeFormat.prototype.resolvedOptions()` が実装されました
        - [194328](http://trac.webkit.org/changeset/194328) `String.prototype.localeCompare()` が実装されました
        - [193679](http://trac.webkit.org/changeset/193679) `String.prototype.toLocaleUpperCase()` が実装されました
        - [193611](http://trac.webkit.org/changeset/193611) `String.prototype.toLocaleLowerCase()` が実装されました
        - [193493](http://trac.webkit.org/changeset/193493) `Number.prototype.toLocaleString()` が実装されました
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

- Media
    - [192602](http://trac.webkit.org/changeset/192602) `MediaDevices.getSupportedConstraints` が実装されました
    - [192027](http://trac.webkit.org/changeset/192027) 音声トラックを持たないvideo要素は音楽の再生の邪魔をしないようになりました
    - [189982](http://trac.webkit.org/changeset/189982) navigator.mediaDevices.enumerateDevices() が実装されました

- Network
    - XMLHttpRequest
        - [195010](http://trac.webkit.org/changeset/195010) cross-origin redirects 問題が修正されました
    - Fetch API
        - [195954](http://trac.webkit.org/changeset/195954) `new Request()` が実装されました
        - [195530](http://trac.webkit.org/changeset/195530) `new Headers()` が実装されました
        - [194140](http://trac.webkit.org/changeset/194140) 実装が始まりました

- Render
    - Canvas
        - [191064](http://trac.webkit.org/changeset/191064) CanvasRenderingContext2D::commit が NOPで実装されました
            - [CanvasProxy は2015/12 に検討中止になりました。現在はそれに代わる OffscreenCanvas の仕様策定が進められています](https://github.com/uupaa/LatestLog/blob/master/2015-12.md#canvasproxy-api-died-consideration-of-offscreencanvas-began)
    - WebGL
        - [192607](http://trac.webkit.org/changeset/192607) `<video>` からのテクスチャの取り込み速度が改善されました
    - WebAnimations
        - [192093](http://trac.webkit.org/changeset/192093) 実装が始まりました
    - Image
        - APNG
            - [194503](http://trac.webkit.org/changeset/194503) APNG decoder のメモリ効率が改善されました(iOS9 では富豪的なメモリの使い方をしていました)
    - Color format
        - [192023](http://trac.webkit.org/changeset/192023) `#RGBA`, `#RRGGBBAA` color format をサポートしました。DOM, HTML, SVG, CSS, Canvas などで RGBA32 format を利用できます。

- Storage
    - IndexedDB
        - [189746](http://trac.webkit.org/changeset/189746) iOS 9 までの実装は Legacy IDB と呼ばれ、新しい実装は Modern IDB と呼ばれる事になりました。Modern IDB の実装が進んでいます
    - Application Cache
        - [195729](http://trac.webkit.org/changeset/195729) `window.ApplicationCache` が公開されました

- Thread
    - WebWorkers
        - [195101](http://trac.webkit.org/changeset/195101) ReadableStream が WebWorker で利用可能になりました
        - [194960](http://trac.webkit.org/changeset/194960) Worker 上で Streams API をサポートするための実装が始まりました
        - [192810](http://trac.webkit.org/changeset/192810) `location.origin` が実装されました

- UI
    - Browser
        - [195826](http://trac.webkit.org/changeset/195826) Disable text interaction with pencil.
        - [195607](http://trac.webkit.org/changeset/195607) 幅が明示されていないドキュメントでは高速タップは機能しなくなります

- Other
    - WebComponents
        - しばらくは実装する予定がないそうです
    - HTML imports
        - しばらくは実装する予定がないそうです

