## HTML5 API

### WebAnimations
- iOS10
    - [192093](http://trac.webkit.org/changeset/192093) Add runtime and compile time flags for enabling Web Animations API and model.
        - `add ENABLE_WEB_ANIMATIONS flag`

### Web Crypto
- iOS 9
- iOS 8
    - [163025](http://trac.webkit.org/changeset/163025) Add a WebCrypto test to verify that BigInteger allows for leading zeroes
    - [160455](http://trac.webkit.org/changeset/160455) keys should support structured clone
    - [159966](http://trac.webkit.org/changeset/159966) Support WebCrypto AES-KW
    - [159944](http://trac.webkit.org/changeset/159944) Add support for WebCrypto RSA-OAEP
    - [159578](http://trac.webkit.org/changeset/159578) Use std::function callbacks in CryptoAlgorithm instead of JS promises
    - [159379](http://trac.webkit.org/changeset/159379) no longer uses sequences of ArrayBuffers
    - [159310](http://trac.webkit.org/changeset/159310) Implement raw format for WebCrypto key export
    - [159179](http://trac.webkit.org/changeset/159179) Disable WebCrypto on Mountain Lion
    - [159068](http://trac.webkit.org/changeset/159068) Support WebCrypto KeyPair interface
    - [158582](http://trac.webkit.org/changeset/158582) Implement generateKey for HMAC and AES-CBC
    - [158494](http://trac.webkit.org/changeset/158494) Implement remaining SHA variations for WebCrypto
    - [158427](http://trac.webkit.org/changeset/158427) Add a Mac WebCrypto implementation of HMAC importKey/sign/verify
    - [158396](http://trac.webkit.org/changeset/158396) Enable WebCrypto on Mac
    - [158387](http://trac.webkit.org/changeset/158387) Add SHA-1
    - [158485](http://trac.webkit.org/changeset/158485) Add WebCrypto AES-CBC

### Web Replay
- iOS 9
- iOS 8
    - [172180](http://trac.webkit.org/changeset/172180) dispatch timing information should be stored out-of-line in a replay segment.
    - [167261](http://trac.webkit.org/changeset/167261) memoize fallback time values for document.lastModified
    - [167174](http://trac.webkit.org/changeset/167174) code generator should consider enclosing class when computing duplicate type names
    - [167173](http://trac.webkit.org/changeset/167173) consolidate decoding macros used in SerializationMethods
    - [167157](http://trac.webkit.org/changeset/167157) memoize nondeterministic attributes of the Navigator interface
    - [167140](http://trac.webkit.org/changeset/167140) CodeGeneratorJS should guard includes of replay-related headers
    - [167085](http://trac.webkit.org/changeset/167085) memoize plugin data for navigator.mimeTypes and navigator.plugins
    - [166984](http://trac.webkit.org/changeset/166984) memoize nondeterministic attributes of the Screen interface
    - [166880](http://trac.webkit.org/changeset/166880) detect possible replay divergence from unexpected DOM event dispatches
    - [166856](http://trac.webkit.org/changeset/166856) add methods to encode a frame's index based on its FrameTree position
    - [166851](http://trac.webkit.org/changeset/166851) Enable WEB_REPLAY for PLATFORM(MAC)
    - [166811](http://trac.webkit.org/changeset/166811) capture and replay wheel events and scroll commands
    - [166434](http://trac.webkit.org/changeset/166434) add page-level setting to bypass the MemoryCache
    - [166006](http://trac.webkit.org/changeset/166006) capture and replay mouse events
    - [164986](http://trac.webkit.org/changeset/164986) upstream input storage, capture/replay machinery, and inspector domain

### FullScreen
- iOS 9
    - [185446](http://trac.webkit.org/changeset/185446) [iOS] Update presentation mode JS API to using 'picture-in-picture'
        - rename `optimized` to `picture-in-picture`
        - `video.webkitSupportsPresentationMode`
        - `video.webkitSetPresentationMode`
        - `video.webkitPresentationMode`
        - `enum VideoPresentationMode { "fullscreen", "picture-in-picture", "inline" }; `
    - [181120](http://trac.webkit.org/changeset/181120) Implement new fullscreen media controls on Mac.
    - [177622](http://trac.webkit.org/changeset/177622) [iOS] add optimized fullscreen API
    - [176714](http://trac.webkit.org/changeset/176714) [Media] Audio content shouldn't have fullscreen buttons, even if in a video element
    - [176283](http://trac.webkit.org/changeset/176283) [iOS] allow host application to opt-out of alternate fullscreen
    - [171973](http://trac.webkit.org/changeset/171973) Support both window and view based video fullscreen.
- iOS 8
    - [168169](http://trac.webkit.org/changeset/168169) [Video] Pause playback on exit fullscreen when inline playback not allowed.
    - [167153](http://trac.webkit.org/changeset/167153) [Video][iOS][WK2] Videos should animate into and out of fullscreen.
    - [167044](http://trac.webkit.org/changeset/167044) [Video] Enable fullscreen captions selection
    - [166939](http://trac.webkit.org/changeset/166939) [Video][iOS] Consecutive videos in full screen display only black
    - [166268](http://trac.webkit.org/changeset/166268) [iOS] Enable caption support in full screen.
- iOS 7
    - [151512](http://trac.webkit.org/changeset/151512) [Video] Allow for toggling fullscreen on `<video>` elements
    - [151003](http://trac.webkit.org/changeset/151003) [Video] WebKit's Enter Full Screen for `<video>` elements isn't working

### Web Timing
- iOS 9
- iOS 8
    - [169641](http://trac.webkit.org/changeset/169641) WebTiming information not shown in the inspector
    - [169082](http://trac.webkit.org/changeset/169082) Collect web timing data on iOS.
    - [167377](http://trac.webkit.org/changeset/167377) Add WEB_TIMING support

### Pointer Lock
- iOS 9
- iOS 8
    - [170897](http://trac.webkit.org/changeset/170897) Remove webkit prefix from pointer lock tests.
    - [170648](http://trac.webkit.org/changeset/170648) [iOS] Compile fix with pointer lock enabled.
    - [170585](http://trac.webkit.org/changeset/170585) Remove webkit prefix from pointer lock.
    - [170585](http://trac.webkit.org/changeset/170585) Remove webkit prefix from pointer lock.

### Web Notification
- iOS 9
    - [180871](http://trac.webkit.org/changeset/180871) Make NotificationCenter / Notification suspendable
    - [177073](http://trac.webkit.org/changeset/177073) [GTK][WK2] Add HTML5 Notifications support
- iOS 8
- iOS 7
    - [147979](http://trac.webkit.org/changeset/147979) [Chromium] Remove HTML Notification.
        - http://trac.webkit.org/browser/trunk/Source/WebCore/Modules/notifications/NotificationCenter.idl
            - createNotification
            - checkPermission
            - requestPermission

### Battery
- iOS 7
    - [149600](http://trac.webkit.org/changeset/149600) Make the WebBatteryManagerProxy a supplement to the WebContext
    - [149063](http://trac.webkit.org/changeset/149063) API won't return updated battery status until client calls didChangeBatteryStatus

### Game Pad
- iOS 8
    - [170957](http://trac.webkit.org/changeset/170957) Fire connected/disconnected events for Gamepads.
    - [170911](http://trac.webkit.org/changeset/170911) DOMWindows should register themselves with the GamepadManager when they have event listeners
    - [170553](http://trac.webkit.org/changeset/170553) The user pressing a button on a gamepad should cause gamepads to become visible to all NavigatorGamepads.
    - [170551](http://trac.webkit.org/changeset/170551) HIDGamepads should populate themselves with initial input values.
    - [170549](http://trac.webkit.org/changeset/170549) HIDGamepadProvider should only be active when someone is interested in Gamepads.
    - [170500](http://trac.webkit.org/changeset/170500) Remove use of PlatformStrategies for Gamepad API.
    - [170465](http://trac.webkit.org/changeset/170465) [Mac] Add HID-based gamepad implementation for Mac
    - [170459](http://trac.webkit.org/changeset/170459) Add new platform gamepad abstractions
    - [170400](http://trac.webkit.org/changeset/170400) [Mac] Enable GAMEPAD in the Mac build, but disabled at runtime.
    - [170314](http://trac.webkit.org/changeset/170314) Add skeleton code for updated Gamepad API

### Keyboard
- iOS 9
    - [186073](http://trac.webkit.org/changeset/186073) [iOS] Hardware Keyboard: All combinations of arrow keys and space key do not scroll the view.
    - [185092](http://trac.webkit.org/changeset/185092) [iOS] Hardware Keyboard: All combinations for arrow keys with Shift do not extend the selection.
    - [185088](http://trac.webkit.org/changeset/185088) [iOS] Hardware Keyboard: Command + left arrow does not work.

### Vibration
- iOS 7
    - [152070](http://trac.webkit.org/changeset/152070) cannot be canceled during pattern vibration.
    - [151727](http://trac.webkit.org/changeset/151727) can be canceled even if page visibility status is hidden

### Force Touch
- iOS 9
    - [189944](http://trac.webkit.org/changeset/189944) Heavy taps on links are sometimes interpreted as the preview gesture
        - http://trac.webkit.org/browser/trunk/Source/WebKit2/UIProcess/ios/WKContentViewInteraction.mm#L3353
            - _interactionShouldBeginFromPreviewItemController

                ```objc
                3353	- (BOOL)_interactionShouldBeginFromPreviewItemController:(UIPreviewItemController *)controller forPosition:(CGPoint)position
                3354	{
                3355	    if (!_highlightLongPressCanClick)
                3356	        return NO;
                3357	
                3358	    [self ensurePositionInformationIsUpToDate:position];
                3359	    if (_positionInformation.clickableElementName != "A" && _positionInformation.clickableElementName != "IMG")
                3360	        return NO;
                3361	   
                3362	    String absoluteLinkURL = _positionInformation.url;
                3363	    if (_positionInformation.clickableElementName == "A") {
                3364	        if (absoluteLinkURL.isEmpty())
                3365	            return NO;
                3366	        if (WebCore::protocolIsInHTTPFamily(absoluteLinkURL))
                3367	            return YES;
                3368	        NSURL *targetURL = [NSURL _web_URLWithWTFString:_positionInformation.url];
                3369	        if ([[getDDDetectionControllerClass() tapAndHoldSchemes] containsObject:[targetURL scheme]])
                3370	            return YES;
                3371	        return NO;
                3372	    }
                3373	    return YES;
                3374	}
                ```

### DeviceOrientation
- iOS 9
    - [177198](http://trac.webkit.org/changeset/177198) [iOS] Normalize iOS DeviceOrientation beta/gamma per spec.


### Fetch API
- iOS 10
    - [194140](http://trac.webkit.org/changeset/194140) [Fetch API] Add fetch API compile time flag. `ENABLE_FETCH_API`


