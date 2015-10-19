iOS 10 に入るかもしれない変化をまとめました。  
WebKit の Changeset から読み取れる情報を元に構成されており、検証中のものが多く含まれています。あくまで予想です。

- HTML/DOM
    - HTMLSlotElement が追加されました
    - Shdow DOM の実装が再開されました

        ```js
        var shadowHost = document.querySelector("tagName");
        shadowHost.attachShadow({ mode: "open" });
        ```
- CSS
    - ShadowRoot 関連の `:host` pseudo class が実装されました
    - CSS Variables が再実装されました
    - [`unset` keyword](https://developer.mozilla.org/en-US/docs/Web/CSS/unset) が実装されました
    - [`all` property](https://developer.mozilla.org/en-US/docs/Web/CSS/all)が実装されました
    - `revert` が実装されました

- JavaScript
    - ES6 Modules の追加実装が活発に行われています。iOS 9 のリリースに間に合わなかった実装もだいたい出揃ってきました(Proxy, TailCall, Modulesはこれからです)
        - `String.prototype.normalize` が実装されました
        - `TypedArray.prototype functionality` が実装されました。TypedArray で forEach などが利用可能になりました

- Canvas
    - CanvasRenderingContext2D::commit が NOPで実装されました。ここから CanvasProxy 関連の実装が行われるかもしれません
- Media
    - navigator.mediaDevices.enumerateDevices() が実装されました
- IndexedDB
    - iOS 9 までの実装は Legacy IDB と呼称される事になりました。仕切り直しです
- ShadowDOM
    - 再実装が始まりました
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

- WebComponents, Custom Elements, HTML imports
    - しばらくは実装する予定がないそうです
- その他

