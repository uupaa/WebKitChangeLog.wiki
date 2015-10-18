## Build

- iOS 10
    - [191130](http://trac.webkit.org/changeset/191130) Add MASM_PROBE support for ARM64.
    - [190841](http://trac.webkit.org/changeset/190841) [iOS] Remove unnecessary iOS version checks
    - [190837](http://trac.webkit.org/changeset/190837) [iOS] Remove project support for iOS 8
- iOS 9
    - [175514](http://trac.webkit.org/changeset/175514) Workaround for Cortex-A53 erratum 835769
    - [175389](http://trac.webkit.org/changeset/175389) Enable bmalloc in 32bit builds
    - [174808](http://trac.webkit.org/changeset/174808) Update target platform to remove Leopard, Snow Leopard, Lion. Add Yosemite.
    - [173949](http://trac.webkit.org/changeset/173949) Remove WinCE port from trunk
- iOS 8
    - [172758](http://trac.webkit.org/changeset/172758) Remove ENABLE(SUBPIXEL_LAYOUT).
    - [172548](http://trac.webkit.org/changeset/172548) Enable CSS_SCROLL_SNAP for iOS
    - [172316](http://trac.webkit.org/changeset/172316) Get rid of SCRIPTED_SPEECH
    - [172259](http://trac.webkit.org/changeset/172259) Get rid of INPUT_SPEECH
    - [172194](http://trac.webkit.org/changeset/172194) ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED is not used anywhere. Remove it.
    - [170425](http://trac.webkit.org/changeset/170425) Remove build guard for progress element. PROGRESS_ELEMENT
    - [170353](http://trac.webkit.org/changeset/170353) Enable concurrent JIT on EFL.
    - [170235](http://trac.webkit.org/changeset/170235) Removing PAGE_VISIBILITY_API compile guard.
    - [169380](http://trac.webkit.org/changeset/169380) Remove BLOB guards
    - [168839](http://trac.webkit.org/changeset/168839) Remove CSS_STICKY_POSITION guards
    - [167872](http://trac.webkit.org/changeset/167872) [EFL] Remove indexedDB's dependency on leveldb and disable indexedDB
    - [167488](http://trac.webkit.org/changeset/167488) Remove NETWORK_INFO support
    - [163701](http://trac.webkit.org/changeset/163701) Remove unused ENABLE(REPAINT_THROTTLING) flag.
    - [163483](http://trac.webkit.org/changeset/163483) Remove ENABLE(DIRECTORY_UPLOAD).
    - [163440](http://trac.webkit.org/changeset/163440) Remove ENABLE(SVG) guards
    - [163079](http://trac.webkit.org/changeset/163079) Remove the ACCELERATED_COMPOSITING flag
    - [161597](http://trac.webkit.org/changeset/161597) Remove blackberry from WebCore/platform
    - [161591](http://trac.webkit.org/changeset/161591) Remove the WebKit layer of the Blackberry port
- iOS 7
    - [152529](http://trac.webkit.org/changeset/152529) Workaround for x86 optimizer bug in MSVC 2012.
    - [151858](http://trac.webkit.org/changeset/151858) GraphicsContext3DNEON.h cannot be found on Windows and does not need to be found.
    - [150840](http://trac.webkit.org/changeset/150840) Disable some feature flags.
        + Disabled flags:
            * ENABLE_CSS_COMPOSITING
            * ENABLE_CSS_EXCLUSIONS
            * ENABLE_CSS_SHADERS
            * ENABLE_IFRAME_SEAMLESS
            * ENABLE_CSS_TRANSFORMS_ANIMATIONS_UNPREFIXED
            * ENABLE_SHARED_WORKERS
    - [152207](http://trac.webkit.org/changeset/152207) REGRESSION(151586): multipart/x-mixed-replace images are broken
    - [144043](http://trac.webkit.org/changeset/144043) Implement JIT on Windows 64 bits

