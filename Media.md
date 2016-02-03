## Media

### Audio/Video
- iOS 10
    - [195953](http://trac.webkit.org/changeset/195953) Add `resize` event for HTMLMediaElement
    - [195540](http://trac.webkit.org/changeset/195540) Media "ended" event incorrectly fires when currentTime is set
    - [193762](http://trac.webkit.org/changeset/193762) [iOS] Do not exit fullscreen mode during auto-PiP.
    - [193340](http://trac.webkit.org/changeset/193340) [iOS] Fullscreen -> PiP should resume to Fullscreen, not inline
    - [192966](http://trac.webkit.org/changeset/192966) Add a setting and restriction which will pause invisible autoplaying video
    - [192027](http://trac.webkit.org/changeset/192027) [iOS] `<video>` elements without audio tracks should not interrupt music
- iOS 9
    - [186074](http://trac.webkit.org/changeset/186074) [iOS] Pausing a media element should discard buffered data immediately if under memory pressure.
    - [186054](http://trac.webkit.org/changeset/186054) Drop buffered data in paused media elements on memory pressure.
    - [185402](http://trac.webkit.org/changeset/185402) 3D-transformed video does not display on platforms without accelerated video rendering
    - [185357](http://trac.webkit.org/changeset/185357) [iOS] UI process memory spike, hang when uploading a very large JPEG
    - [180774](http://trac.webkit.org/changeset/180774) MediaSource should be suspendable when closed
    - [180274](http://trac.webkit.org/changeset/180274) [iOS] pause video when a tab moves to the background on some devices
    - [180183](http://trac.webkit.org/changeset/180183) [iOS] Unable to play .mp4 file over http with basic http authentication
    - [178655](http://trac.webkit.org/changeset/178655) HTMLMediaElement::isPlayingAudio() should return false if the element is explicitly muted by script.
    - [175794](http://trac.webkit.org/changeset/175794) Implement round-rect clipping on video elements
    - [175777](http://trac.webkit.org/changeset/175777) [iOS] video is sometimes allowed to play from the background
    - [172828](http://trac.webkit.org/changeset/172828) WebkitWebProcess crashing navigating away from ogg video element.
- iOS 8
    - [172657](http://trac.webkit.org/changeset/172657) Implement a maximum buffer size for SourceBuffer.
    - [171081](http://trac.webkit.org/changeset/171081) [iOS] Some videos play as inline audio-only content.
    - [170815](http://trac.webkit.org/changeset/170815) [iOS] Prevent page zoom if it started in the video element
    - [170485](http://trac.webkit.org/changeset/170485) [iOS] no need to deactivate audio session
    - [170336](http://trac.webkit.org/changeset/170336) HTMLMediaElement seek algorithm should allow cancelling previous seeks.
    - [170075](http://trac.webkit.org/changeset/170075) [Audio][iOS][Background] enable background audio in WK2
    - [169743](http://trac.webkit.org/changeset/169743) [MediaStream] Add getTracks() support to MediaStream.
    - [169611](http://trac.webkit.org/changeset/169611) [MediaStream] MediaStream.addTrack should not check for tracks ended state.
    - [169596](http://trac.webkit.org/changeset/169596) [iOS] allow UA to specify network interface
    - [168125](http://trac.webkit.org/changeset/168125) [Video][Audio][iOS] audio and video should automatically play to active external device
    - [168075](http://trac.webkit.org/changeset/168075) [Video][iOS] do not pause video when entering background while playing to external device
    - [167962](http://trac.webkit.org/changeset/167962) [Video][Mac][iOS] Support caption activation via JS webkitHasClosedCaptions method
        - document.createElement("video").webkitClosedCaptionsVisible
        - document.createElement("video").webkitHasClosedCaptions
    - [167750](http://trac.webkit.org/changeset/167750) [Video][MediaStream] Implement MediaStream active attribute
    - [167670](http://trac.webkit.org/changeset/167670) [Vidoe][Mac] Begin implementation of video using Media Foundation.
    - [167282](http://trac.webkit.org/changeset/167282) [Mac] video.currentTime is sometimes negative.
    - [167057](http://trac.webkit.org/changeset/167057) [iOS] Media controls should resize as the user zooms
    - [166892](http://trac.webkit.org/changeset/166892) [Video][Audio][iOS] MediaDocument should allow autoplay
    - [166423](http://trac.webkit.org/changeset/166423) [Video][Audio] Implement support for SourceBuffer.remove()
    - [166247](http://trac.webkit.org/changeset/166247) [iOS] Playing video does not disable display sleep.
    - [164174](http://trac.webkit.org/changeset/164174) Setting currentTime on HTMLMediaElement with media controller should throw exception.
    - [164142](http://trac.webkit.org/changeset/164142) Add support for specced event handlers to HTMLMediaElement
    - [163958](http://trac.webkit.org/changeset/163958) Update the HTML Media Capture implementation.
    - [162145](http://trac.webkit.org/changeset/162145) Allow MediaSessionManager to restrict inline `<video>` playback
    - [161280](http://trac.webkit.org/changeset/161280) [Video][Audio][iOS] Enable JavaScript Media Controls on iOS.
    - [159363](http://trac.webkit.org/changeset/159363) HTMLMediaElement should not throw an exception from setCurrentTime or fastSeek.
    - [159208](http://trac.webkit.org/changeset/159208) Add support for HTMLMediaElement.fastSeek()
    - [158870](http://trac.webkit.org/changeset/158870) Crash in HTMLMediaElement::contextDestroyed
    - [158760](http://trac.webkit.org/changeset/158760) Add "id" attribute to TextTrack
    - [158599](http://trac.webkit.org/changeset/158599) [Video] Add a setting to disable video plugin proxy support in HTMLMediaElement.
    - [158527](http://trac.webkit.org/changeset/158527) [Video][Audio] Remove HTMLMediaElement.initialTime
    - [158112](http://trac.webkit.org/changeset/158112) Remove HTMLMediaElement.startTime
    - [154944](http://trac.webkit.org/changeset/154944) [Audio] Volume slider value should be 0 when audio is muted
    - [154921](http://trac.webkit.org/changeset/154921) [Video] with object-fit: cover can spill outside the box
    - [153431](http://trac.webkit.org/changeset/153431) REGRESSION(148300) GIFs not reanimated after resumeActiveDOMObjectAndAnimations
- iOS 7
    - [151684](http://trac.webkit.org/changeset/151684) [Video] element delays document load event for ~ 3 seconds
    - [150971](http://trac.webkit.org/changeset/150971) HTMLMediaElement will not unthrottle page when playback stops for nreasons other than user-initiated pause.
    - [150651](http://trac.webkit.org/changeset/150651) [Video][Mac] Set the default audio buffer size to a large value for &lt;video&gt; elements.
    - [150066](http://trac.webkit.org/changeset/150066) [Video] cannot seek after video finished
    - [149237](http://trac.webkit.org/changeset/149237) [Audio][QuickTime] REGRESSION (r147261): Audio controls background not displayed after loading audio file
    - [149232](http://trac.webkit.org/changeset/149232) [Video] playback has corruption on the edges of the video
    - [149111](http://trac.webkit.org/changeset/149111) [Audio] Add audio/speex MIME type as supported
    - [148099](http://trac.webkit.org/changeset/148099) [Video][Audio] Update all float attributes in HTMLMediaElement to double

### MediaStream
- iOS 10
    - [194000](http://trac.webkit.org/changeset/194000) [MediaStream] Add a setting to allow the mock media capture devices to be enabled and disabled
    - [193764](http://trac.webkit.org/changeset/193764) [MediaStream] Rename `UserMediaClient` and `UserMediaController` methods
    - [193389](http://trac.webkit.org/changeset/193389) [MediaStream] Update `MediaStreamTrack.getCapabilities`
    - [192954](http://trac.webkit.org/changeset/192954) [MediaStream] Implement `MediaStreamTrack.getSettings()`
    - [192602](http://trac.webkit.org/changeset/192602) [MediaStream] Implement `MediaDevices.getSupportedConstraints`
    - [192174](http://trac.webkit.org/changeset/192174) [MediaStream] Add mock audio and video sources
    - [191721](http://trac.webkit.org/changeset/191721) [MediaStream] Play MediaStream through media element and rendered to canvas
    - [190262](http://trac.webkit.org/changeset/190262) [MediaStream] Clean up user media request internal API
    - [190115](http://trac.webkit.org/changeset/190115) [MediaStream][Mac] implement `WebAudioSourceProvider`
    - [189982](http://trac.webkit.org/changeset/189982) [MediaStream] Finish implementing `MediaDevices.enumerateDevices`

        ```IDL
        interface MediaDevices {
            [RaisesException] Promise getUserMedia(Dictionary options);
            [RaisesException] Promise enumerateDevices();
        }
        ```

        ```js
        var captureDevices = null;
        var captureDevice = null;

        navigator.mediaDevices.enumerateDevices().then(devices => {
            captureDevices = devices;
            devices.forEach(device => {
                captureDevice = device;
                console.dir(device); // { kind, deviceId, label, groupId }
                // kind is "videoinput" or "audiooutput" or "audioinput"
            });
        });
        navigator.mediaDevices.getUserMedia({ audio: true, video: true }).then(mediaStream => {
            var video = document.querySelector("video");
            video.src = window.URL.createObjectURL(mediaStream);
        }).catch(error => console.error(error.message));
        ```

    - [189686](http://trac.webkit.org/changeset/189686) Add general writable streams tests
- iOS 9
    - [186769](http://trac.webkit.org/changeset/186769) Change MediaPlayer Media Stream method signatures to use references

### MesiaSession
- iOS 9
    - [187006](http://trac.webkit.org/changeset/187006) Media Session: Add support for `Content` interruption types
        - https://mediasession.spec.whatwg.org/#content-attribute-value
    - [186123](http://trac.webkit.org/changeset/186123) Media Session: implement algorithm for updating a media element's session (6.1)
    - [186064](http://trac.webkit.org/changeset/186064) Add support for 'Default' media session types
    - [185389](http://trac.webkit.org/changeset/185389) Implement MediaSessionManager to keep track of all MediaSessions.
    - [185179](http://trac.webkit.org/changeset/185179) Add basic Media Session support to HTMLMediaElement.
        - HTMLMediaElement#kind
        - HTMLMediaElement#session

### MediaSourceExtensions
- iOS 9
    - [187377](http://trac.webkit.org/changeset/187377) [MSE] Incorrect sample timestamps when using "sequence" mode
    - [177225](http://trac.webkit.org/changeset/177225) [MSE] Add support for SourceBuffer.mode

### WebAudio
- iOS 9
    - [184641](http://trac.webkit.org/changeset/184641) AudioContext suspend/resume/close should resolve promises immediately when state is already suspended/active/closed
    - [183424](http://trac.webkit.org/changeset/183424) AudioContext does not remove user-gesture restriction during resume()
    - [182141](http://trac.webkit.org/changeset/182141) [iOS] When Web Audio is interrupted by a phone call, it cannot be restarted.
    - [180934](http://trac.webkit.org/changeset/180934) Make AudioContext suspendable when it is not rendering
    - [179843](http://trac.webkit.org/changeset/179843) [Mac] Disable the currentTime estimation code in HTMLMediaElement for Yosemite+
    - [179838](http://trac.webkit.org/changeset/179838) AudioBufferSourceNodes should accurately play backwards if given a negative playbackRate.
    - [179618](http://trac.webkit.org/changeset/179618) AudioBufferSourceNodes should accurately play backwards if given a negative playbackRate.
    - [176403](http://trac.webkit.org/changeset/176403) Add a way to mute an AudioContext.
    - [176311](http://trac.webkit.org/changeset/176311) start/stop method for AudioBufferSourceNodes and OscillatorNodes can take no args
    - [172816](http://trac.webkit.org/changeset/172816) WebAudio FFT analysis uses incorrect scaling.
    - [172657](http://trac.webkit.org/changeset/172657) [MSE] Implement a maximum buffer size for SourceBuffer
- iOS 8
    - [167309](http://trac.webkit.org/changeset/167309) ScriptProcessorNode is garbage collected while still active if unreachable (breaks multiple webaudio test)
    - [167131](http://trac.webkit.org/changeset/167131) "playbackTime" parameter is not present in AudioProcessingEvent Interface as per W3C spec
    - [159931](http://trac.webkit.org/changeset/159931) Fix a crash in the webaudio source provider when the audio track is going away.
    - [155112](http://trac.webkit.org/changeset/155112) Precision updates in WebAudio.
    - [152846](http://trac.webkit.org/changeset/152846) Only the first call to 'stop' method of AudioBufferSourceNode must be entertained.
    - [152702](http://trac.webkit.org/changeset/152702) Add support for WaveShaperNode.oversample
- iOS 7
    - [152489](http://trac.webkit.org/changeset/152489) Update Exception handling in WebAudio.
    - [151914](http://trac.webkit.org/changeset/151914) WaveTable name has changed to PeriodicWave
    - [151606](http://trac.webkit.org/changeset/151606) REGRESSION (r150651): Web Audio doesn't work at all (silence or squawks) on Mountain Lion
    - [151558](http://trac.webkit.org/changeset/151558) Avoid unwanted thread hops in ScriptProcessorNode when 'onaudioprocess' listener is not set.
    - [151302](http://trac.webkit.org/changeset/151302) Restrict WebAudio from playing when disallowed by page.
    - [151301](http://trac.webkit.org/changeset/151301) [iOS] Upstream iOS WebAudio behavior restrictions.
    - [151101](http://trac.webkit.org/changeset/151101) 'onended' event is not received in AudioBufferSourceNode and OscillatorNode.
    - [150905](http://trac.webkit.org/changeset/150905) Support the 'onended' EventListener property for AudioBufferSourceNode and OscillatorNode.
    - [150810](http://trac.webkit.org/changeset/150810) Made AudioNode an EventTarget
    - [150663](http://trac.webkit.org/changeset/150663) Remove custom code for webkitAudioContext global constructor getter
    - [149175](http://trac.webkit.org/changeset/149175) Remove reduplicative addInput() in AnalyserNode.
    - [148566](http://trac.webkit.org/changeset/148566) Repeated use of decodeAudioData() causes leak
    - [148170](http://trac.webkit.org/changeset/148170) Replace ENABLE_LEGACY_WEB_AUDIO preprocessor statements in IDL files with Conditional attribute
    - [147491](http://trac.webkit.org/changeset/147491) Add support for using ARM FFT in WebAudio
    - [144720](http://trac.webkit.org/changeset/144720) Add audio hardware support for multi-channel by implementing AudioDestinationNode.maxChannelCount
    - [144402](http://trac.webkit.org/changeset/144402) Implement the memory report on IPP FFTFrame on Web Audio
    - [144235](http://trac.webkit.org/changeset/144235) Implement channel up-mixing and down-mixing rules

### WebRTC
- iOS 10
    - [194968](https://trac.webkit.org/changeset/194968) WebRTC: Add support for `RTCRtpSender.replaceTrack()`
    - [192575](http://trac.webkit.org/changeset/192575) WebRTC: Initial testing of updated `RTCPeerConnection` API
    - [192470](http://trac.webkit.org/changeset/192470) WebRTC: Expose RTCPeerConnectionInternals functions to JS builtins.
    - [190713](http://trac.webkit.org/changeset/190713) WebRTC: Add event names needed by updated `RTCPeerConnection`
    - [188493](http://trac.webkit.org/changeset/188493) Implementing enumerateDevices
- iOS 9
    - [186081](http://trac.webkit.org/changeset/186081) Update the MediaStream API
    - [185873](http://trac.webkit.org/changeset/185873) MediaDevices.getUserMedia should migrate from callbacks to DOMPromise
    - [185820](http://trac.webkit.org/changeset/185820) Navigator.webkitGetUserMedia() requires three arguments
    - [182275](http://trac.webkit.org/changeset/182275) Add support for Promise-based MediaDevices.getUserMedia()

