### Misc
- latest (iOs 10.x.x)
    - [189659](http://trac.webkit.org/changeset/189659) [iOS] Allow UDP networking
    - [188960](http://trac.webkit.org/changeset/188960) Add some new emoji with modifiers and new sequence.
    - [188820](http://trac.webkit.org/changeset/188820) Decode data URLs in web process
- latest (iOS 9.x.x)
    - [188484](http://trac.webkit.org/changeset/188484) Web Inspector: Add visual editors for CSS properties
    - [188068](http://trac.webkit.org/changeset/188068) Toggle GPS state based on page visibility to save battery
    - [187886](http://trac.webkit.org/changeset/187886) Implement NPAPI redirect handling
    - [185885](http://trac.webkit.org/changeset/185885) Support releasing media sessions
    - [183909](http://trac.webkit.org/changeset/183909) [iOS][WK2] Pause/resume database thread when UIProcess enters/leaves the background
    - [181351](http://trac.webkit.org/changeset/181351) Add support for more emoji with variation.
    - [181286](http://trac.webkit.org/changeset/181286) [iOS] Add WebKitSystemInterface for iOS 8.2
    - [181107](http://trac.webkit.org/changeset/181107) Add basic support for character sets to the URL Filter parser.
    - [180621](http://trac.webkit.org/changeset/180621) [ARIA] Implement support for ARIA 1.1 'searchbox' role
    - [180600](http://trac.webkit.org/changeset/180600) [ARIA] Implement support for ARIA 1.1 'switch' role
    - [179567](http://trac.webkit.org/changeset/179567) Additional emoji support.
    - [177603](http://trac.webkit.org/changeset/177603) [iOS] Add WebKitSystemInterface for iOS 8.1
    - [175595](http://trac.webkit.org/changeset/175595) [iOS] Add long press support for links in WKPDFView
    - [175514](http://trac.webkit.org/changeset/175514) Workaround for Cortex-A53 erratum 835769
    - [175389](http://trac.webkit.org/changeset/175389) Enable bmalloc in 32bit builds
    - [174927](http://trac.webkit.org/changeset/174927) [SOUP] Disable SSLv3
    - [174827](http://trac.webkit.org/changeset/174827) [iOS] Crash when load is canceled while waiting for the user to type HTTP authentication credentials
    - [174819](http://trac.webkit.org/changeset/174819) [EFL] window.screen.width returns wrong value if more displays are available
    - [174808](http://trac.webkit.org/changeset/174808) Update target platform to remove Leopard, Snow Leopard, Lion. Add Yosemite.
    - [174633](http://trac.webkit.org/changeset/174633) [EFL] Enable WebP support.
    - [173949](http://trac.webkit.org/changeset/173949) Remove WinCE port from trunk
- WebKit 600.1.4 (iOS 8.x.x)
    - [173651](http://trac.webkit.org/changeset/173651) Add [Wayland](http://ja.wikipedia.org/wiki/Wayland)Display.
    - [172758](http://trac.webkit.org/changeset/172758) Remove ENABLE(SUBPIXEL_LAYOUT).
    - [172548](http://trac.webkit.org/changeset/172548) Enable CSS_SCROLL_SNAP for iOS
    - [172316](http://trac.webkit.org/changeset/172316) Get rid of SCRIPTED_SPEECH
    - [172259](http://trac.webkit.org/changeset/172259) Get rid of INPUT_SPEECH
    - [172194](http://trac.webkit.org/changeset/172194) ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED is not used anywhere. Remove it.
    - [171651](http://trac.webkit.org/changeset/171651) [iOS][WK2] Add support for caret movement for the 3rd party keyboard protocol.
    - [171336](http://trac.webkit.org/changeset/171336) [iOS][WK2] Improve event throttling for Scroll Events.
    - [170978](http://trac.webkit.org/changeset/170978) [Memory][iOS][WK2] Don't uninstall the memory pressure listener after first signal.
    - [170933](http://trac.webkit.org/changeset/170933) [CSS][Canvas][Color] color parsing accepts invalid color identifiers
    - [170670](http://trac.webkit.org/changeset/170670) [Speak][iOS][WK2] Support for Speak selection.
    - [170501](http://trac.webkit.org/changeset/170501) [iOS][Fast Malloc] Bump FastMalloc thread cache max size to 1MB on iOS.
    - [170425](http://trac.webkit.org/changeset/170425) Remove build guard for progress element. PROGRESS_ELEMENT
    - [170420](http://trac.webkit.org/changeset/170420) [Fast Malloc][iOS] Run the FastMalloc scavenger thread on iOS as well.
    - [170353](http://trac.webkit.org/changeset/170353) Enable concurrent JIT on EFL.
    - [170235](http://trac.webkit.org/changeset/170235) Removing PAGE_VISIBILITY_API compile guard.
    - [170009](http://trac.webkit.org/changeset/170009) [Stable][UserAgent] Fix the "Safari" part of the UA
    - [169607](http://trac.webkit.org/changeset/169607) [MathML] operators not stretched horizontally
    - [169445](http://trac.webkit.org/changeset/169445) [GTK] Add HighDPI support for non-accelerated compositing contents
    - [169380](http://trac.webkit.org/changeset/169380) Remove BLOB guards
    - [168839](http://trac.webkit.org/changeset/168839) Remove CSS_STICKY_POSITION guards
    - [167872](http://trac.webkit.org/changeset/167872) [EFL] Remove indexedDB's dependency on leveldb and disable indexedDB
    - [167786](http://trac.webkit.org/changeset/167786) Rename "IMAGE_CONTROLS" feature to "SERVICE_CONTROLS"
    - [167632](http://trac.webkit.org/changeset/167632) [DataCue][Mac] implement WebKitDataCue `window.webkitDataCue`
    - [167503](http://trac.webkit.org/changeset/167503) [iOS][WK2] Make window.scroll() and window.scrollBy() work
    - [167502](http://trac.webkit.org/changeset/167502) [bmalloc] Added an XSmall line size
    - [167488](http://trac.webkit.org/changeset/167488) Remove NETWORK_INFO support
    - [167480](http://trac.webkit.org/changeset/167480) origin spoofing possible (HTTP Origin, postMessage event.origin) due to inappropriate URL escape sequence decoding
    - [166950](http://trac.webkit.org/changeset/166950) [bmalloc] Added bmalloc to the WebKit workspace.
    - [166947](http://trac.webkit.org/changeset/166947) [bmalloc] Build bmalloc on iOS too
    - [166893](http://trac.webkit.org/changeset/166893) [bmalloc] Initial commit.
    - [166667](http://trac.webkit.org/changeset/166667) Let's benchmark malloc
    - [166385](http://trac.webkit.org/changeset/166385) [iOS][WK2] Share network process code between iOS and Mac
    - [166384](http://trac.webkit.org/changeset/166384) [iOS] Add support for AirPlay picker in WK2 for iOS.
    - [165998](http://trac.webkit.org/changeset/165998) [iOS] asynchronous media callbacks should happen on the web thread
    - [165014](http://trac.webkit.org/changeset/165014) [iOS][WK2] Support IOS Accessibility in WK2
    - [164807](http://trac.webkit.org/changeset/164807) speechSynthesis.speak of a zero length utterance kills future speech
    - [163701](http://trac.webkit.org/changeset/163701) Remove unused ENABLE(REPAINT_THROTTLING) flag.
    - [163602](http://trac.webkit.org/changeset/163602) [iOS][WK2] should use accelerated drawing by default, except in the simulator
        - Turn full-page accelerated drawing on for iOS, except the simulator which doesn't support it.
        - Turn canvas accelerated drawing on for all platforms except the iOS simulator, for the same reason.
        - The defaults remain the same for non-iOS platforms.
    - [163588](http://trac.webkit.org/changeset/163588) [iOS][WK2] can't access the GPU
    - [163483](http://trac.webkit.org/changeset/163483) Remove ENABLE(DIRECTORY_UPLOAD).
    - [163440](http://trac.webkit.org/changeset/163440) Remove ENABLE(SVG) guards
    - [163079](http://trac.webkit.org/changeset/163079) Remove the ACCELERATED_COMPOSITING flag
    - [162839](http://trac.webkit.org/changeset/162839) Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - [162837](http://trac.webkit.org/changeset/162837) Remove repaint throttling. Nowadays we throttle layer flushes. This code is unnecessary.
    - [161597](http://trac.webkit.org/changeset/161597) Remove blackberry from WebCore/platform
    - [161591](http://trac.webkit.org/changeset/161591) Remove the WebKit layer of the Blackberry port
    - [153928](http://trac.webkit.org/changeset/153928) Bootstrap canvas profiler
    - [152911](http://trac.webkit.org/changeset/152911) OSX: ePub: Unable to select text in vertical Japanese book
- WebKit 537.51 (iOS 7.x.x)
    - [152529](http://trac.webkit.org/changeset/152529) Workaround for x86 optimizer bug in MSVC 2012.
    - [152207](http://trac.webkit.org/changeset/152207) REGRESSION(151586): multipart/x-mixed-replace images are broken
    - [151858](http://trac.webkit.org/changeset/151858) GraphicsContext3DNEON.h cannot be found on Windows and does not need to be found.
    - [150840](http://trac.webkit.org/changeset/150840) Disable some feature flags.
        + Disabled flags:
            * ENABLE_CSS_COMPOSITING
            * ENABLE_CSS_EXCLUSIONS
            * ENABLE_CSS_SHADERS
            * ENABLE_IFRAME_SEAMLESS
            * ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED
            * ENABLE_SHARED_WORKERS
    - [148782](http://trac.webkit.org/changeset/148782) WWDC session videos don’t play at developer.apple.com
    - [148757](http://trac.webkit.org/changeset/148757) Remove the OpenVG backend
    - [148439](http://trac.webkit.org/changeset/148439) Schedule rendering at regular interval (60fps)
    - [147470](http://trac.webkit.org/changeset/147470) [Skia] Enable GPU-accelerated Skia path for FEComposite filter.
    - [144043](http://trac.webkit.org/changeset/144043) Implement JIT on Windows 64 bits


