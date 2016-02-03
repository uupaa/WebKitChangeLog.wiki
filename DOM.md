### DOM
- iOS 10
    - [195263](http://trac.webkit.org/changeset/195263) `innerHTML` should always add a mutation record for removing all children
    - [195160](http://trac.webkit.org/changeset/195160) Drop obsolete HTMLDocument.width / height attributes (document.width, document.height)
    - [189971](http://trac.webkit.org/changeset/189971) Drop support for Entity Node type
    - [189969](http://trac.webkit.org/changeset/189969) `classList.toggle(name, force)` treats undefined force argument as false
    - [189502](http://trac.webkit.org/changeset/189502) document.importNode(node, deep): deep's default value should be false
    - [189682](http://trac.webkit.org/changeset/189682) Improve Node pre-insertion validation when the parent is a Document
    - [189681](http://trac.webkit.org/changeset/189681) Document.adoptNode() should be able to explicitly adopt a DocumentType node
    - [189680](http://trac.webkit.org/changeset/189680) Document.title does not behave according to specification
    - [189679](http://trac.webkit.org/changeset/189679) document.lastModified should use the user's local time zone
    - [189408](http://trac.webkit.org/changeset/189408) Import a Chromium `<input type=color>` test.
    - [189354](http://trac.webkit.org/changeset/189354) Document.body should return the first body / frameset child of the html element
    - [189271](http://trac.webkit.org/changeset/189271) MutationObserver should accept attributeFilter, attributeOldValue, and characterDataOldValue on their own
    - [189253](http://trac.webkit.org/changeset/189253) [XML] `document.createProcessingInstruction` does not behave according to specification
    - [189225](http://trac.webkit.org/changeset/189225) Range.insersectsNode(node) is supposed to return true if node.parent is null
    - [188917](http://trac.webkit.org/changeset/188917) compareDocumentPosition() should report PRECEDING or FOLLOWING information even if nodes are disconnected
    - [188809](http://trac.webkit.org/changeset/188809) document.getElementsByTagName should return an HTMLCollection
    - [188735](http://trac.webkit.org/changeset/188735) `getElementsByClassName`() should return an `HTMLCollection`
- iOS 9
    - [186803](http://trac.webkit.org/changeset/186803) DOM4: prepend, append, before, after & replace
    - [184435](http://trac.webkit.org/changeset/184435) Add getElementById to DocumentFragment
    - [183967](http://trac.webkit.org/changeset/183967) Consider implementing `Document.scrollingElement`
    - [181396](http://trac.webkit.org/changeset/181396) Optimize offsetWidth and offsetHeight to avoid doing layouts.
    - [177372](http://trac.webkit.org/changeset/177372) Nested template contents are not cloned by document.importNode
    - [177366](http://trac.webkit.org/changeset/177366) Document.contentType implementation
    - [174336](http://trac.webkit.org/changeset/174336) Add a deprecation warning for Element.webkitMatchesSelector
    - [174324](http://trac.webkit.org/changeset/174324) Implement Element.closest() API
- iOS 8
    - [167818](http://trac.webkit.org/changeset/167818) Crash applying editing commands from iframe onload event
    - [162062](http://trac.webkit.org/changeset/162062) DocumentFragment should be constructable.
    - [158186](http://trac.webkit.org/changeset/158186) Text selected with http://trac.webkit.org/changeset/161591 double-click gets unselected after DOM modification
    - [156692](http://trac.webkit.org/changeset/156692) Remove support for DOMFileSystem
    - [154012](http://trac.webkit.org/changeset/154012) NodeList.item() does not behave according to specification
    - [153955](http://trac.webkit.org/changeset/153955) Define DOM_KEY_LOCATION_* constants on KeyboardEvent
    - [153905](http://trac.webkit.org/changeset/153905) Add support for KeyboardEvent.location attribute
- iOS 7
    - [151312](http://trac.webkit.org/changeset/151312) Frame flattening: crash when child iframe is removed during beforeload.
    - [151100](http://trac.webkit.org/changeset/151100) `<select>` element's text is clipped when a height is specified along with CSS line-height.
    - [151009](http://trac.webkit.org/changeset/151009) selectionStart/selectionEnd return "obsolete" values when requested during "input" event
    - [150863](http://trac.webkit.org/changeset/150863) REGRESSION (r150169): Images from file: URLs display after a delay even though they were preloaded by JavaScript
    - [148898](http://trac.webkit.org/changeset/148898) Range.getClientRects() should not include rects for partially selected elements
    - [148614](http://trac.webkit.org/changeset/148614) getAttribute does not behave correctly for mixed-case attributes on HTML elements
    - [148597](http://trac.webkit.org/changeset/148597) execCommand("RemoveFormat") might remove format after the selection
    - [143386](http://trac.webkit.org/changeset/143386) Support both MutationObserver and WebKitMutationObserver
    - [142701](http://trac.webkit.org/changeset/142701) [iOS] Enable PAGE_VISIBILITY_API

### DOM Event
- iOS 10
    - [191299](http://trac.webkit.org/changeset/191299) Add magnify and rotate gesture event support for Mac. `ENABLE_MAC_GESTURE_EVENTS`
    - [191113](http://trac.webkit.org/changeset/191113) [iOS] DOM click event may not be dispatched when page has `:active` style and `<input type="search">`
    - [189386](http://trac.webkit.org/changeset/189386) dispatchEvent() should throw an InvalidStateError if the event's initialized flag is not set
    - [189282](http://trac.webkit.org/changeset/189282) document.createEvent("eventname") should do a case-insensitive match on the event name
- iOS 9
    - [182748](http://trac.webkit.org/changeset/182748) Add force property to MouseEvents
        - `event.force`
    - [181907](http://trac.webkit.org/changeset/181907) Add events related to force click gesture.
        - `WebKitMouseForceEvent`, `webkitmouseforcecancelled`, `webkitmouseforcechanged`, `webkitmouseforceclick`, `webkitmouseforcedown`, `webkitmouseforceup`, `webkitmouseforcewillbegin`
    - [176305](http://trac.webkit.org/changeset/176305) iOS8 new "slow tap" heuristic fires mouse compat events despite preventDefault on touchend
        - "slow tap" - http://developer.telerik.com/featured/300-ms-click-delay-ios-8/
    - [172367](http://trac.webkit.org/changeset/172367) [Mac][LONG_MOUSE_PRESS] Implement long mouse press over links. Part of 135257 - Add long mouse press gesture.
- iOS 8
    - [170808](http://trac.webkit.org/changeset/170808) input type=range element should only fire change events after committing a value.
    - [170629](http://trac.webkit.org/changeset/170629) [iOS][WK2] The long press gesture recognizers should not block the pinch gesture.
    - [170622](http://trac.webkit.org/changeset/170622) [iOS][WK2] Improve double-tap-to-scroll on image documents.
    - [170506](http://trac.webkit.org/changeset/170506) [iOS][WK1] Use native touch event's timestamp for DOM touch event.
    - [169626](http://trac.webkit.org/changeset/169626) [iOS][WK2] WebPage sometimes forces two resize events on animated resize.
    - [169625](http://trac.webkit.org/changeset/169625) [iOS][WK2] Add device orientation
    - [169466](http://trac.webkit.org/changeset/169466) [iOS] Need to notify the keyboard about every KeyDown event.
    - [168038](http://trac.webkit.org/changeset/168038) [iOS][WK2] Fix Page Visibility on iOS
    - [167867](http://trac.webkit.org/changeset/167867) [Touch] TouchEvent is not handled after releasing any point among touched points.
    - [167805](http://trac.webkit.org/changeset/167805) [Touch][iOS] Web process is crashed during dispatching touchEvent created by JS.
    - [167698](http://trac.webkit.org/changeset/167698) [Touch][iOS][WK2] Split iOS touch event dispatch for the regular touch event dispatch
    - [165089](http://trac.webkit.org/changeset/165089) [iOS][WK2] WKScrollView should be able to cancel touches in content view
    - [164871](http://trac.webkit.org/changeset/164871) MouseEvent.offsetX/Y should just return 0,0 for simulated clicks.
    - [164495](http://trac.webkit.org/changeset/164495) 'mouseenter' mouse compat event not fired when listeners for touch events
    - [163558](http://trac.webkit.org/changeset/163558) Wheel events don't latch to inner scrollable elements
    - [162755](http://trac.webkit.org/changeset/162755) Improve latching behavior for wheel events
    - [154673](http://trac.webkit.org/changeset/154673) Implement DOM3 wheel event
- iOS 7
    - [151815](http://trac.webkit.org/changeset/151815) Enable DOM4 Events Constructor
    - [150861](http://trac.webkit.org/changeset/150861) Drag to move DOM nodes does not work
    - [150695](http://trac.webkit.org/changeset/150695) Unprefix Page Visibility API
    - [149173](http://trac.webkit.org/changeset/149173) Mouseenter and mouseleave events not supported
    - [148088](http://trac.webkit.org/changeset/148088) Add support for Page Visibility
    - [143560](http://trac.webkit.org/changeset/143560) Mouseup event does not fire on Scroll Bar

### DOM Timer
- iOS 9
    - [185012](http://trac.webkit.org/changeset/185012) [DOM] Consider throttling DOM timers in iframes outside the viewport
    - [175441](http://trac.webkit.org/changeset/175441) [DOM] Support throttling of DOMTimers using nested setTimeout() calls
    - [173694](http://trac.webkit.org/changeset/173694) [DOM] DOM timer throttling for hidden plugins.
- iOS 8
- iOS 7
    - [146704](http://trac.webkit.org/changeset/146704) [DOM] Add runtime setting for hidden page DOM timer throttling and CSS animation suspension

### Shadow DOM
- iOS 10
    - [195682](http://trac.webkit.org/changeset/195682) Add `Node#treeRoot`
    - [190256](http://trac.webkit.org/changeset/190256) Implement scoped styling for shadow DOM

        ```html
        <my-host></my-host>
        <script>
        var shadowHost = document.querySelector("my-host");
        shadowRoot = shadowHost.attachShadow({ mode: "open" });
        shadowRoot.innerHTML = "<style> div { background: red; } </style>";
        </script>
        ```

    - [189841](http://trac.webkit.org/changeset/189841) Add ShadowRoot interface and Element.prototype.attachShadow
- iOS 9
    - [180490](http://trac.webkit.org/changeset/180490) Convert the caps lock indicator to be implemented using the shadow DOM
- iOS 8
- iOS 7
    - [150430](http://trac.webkit.org/changeset/150430) Simplify Shadow DOM distribution code
    - [150192](http://trac.webkit.org/changeset/150192) Disable the shadow DOM
    - [149786](http://trac.webkit.org/changeset/149786) Disable SHADOW DOM feature in FeatureList.pm
    - [149596](http://trac.webkit.org/changeset/149596) Shadow DOM should be disabled at compile time
    - [142855](http://trac.webkit.org/changeset/142855) Implements a '::distributed()' pseudo element.

### Custom Elements
- iOS 10
    - [195538](http://trac.webkit.org/changeset/195538) `document.createElement` should be able to create a custom element
    - [195087](http://trac.webkit.org/changeset/195087) Add `document.defineCustomElement`
    - [194921](http://trac.webkit.org/changeset/194921) Add a build flag for custom element

