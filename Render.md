### Render
- iOS 10
    - [193885](http://trac.webkit.org/changeset/193885) [iOS] Suspend and resume device motion and device orientation updates when page is hidden and visible, respectively
    - [192023](http://trac.webkit.org/changeset/192023) Accept 8 and 4 value hex colors (#RRGGBBAA)
    - [190605](http://trac.webkit.org/changeset/190605) data: URLs should not be preloaded
- iOS 9
    - [186155](http://trac.webkit.org/changeset/186155) [iOS] Missing tiles inside position:fixed on scrolling
    - [185284](http://trac.webkit.org/changeset/185284) [iOS] Don't force compositing layers for no-op 3D transforms on low-memory devices.
    - [176212](http://trac.webkit.org/changeset/176212) Throttle timers that change the style of elements outside the viewport
    - [174971](http://trac.webkit.org/changeset/174971) Introduce an isCSSAnimated flag on RenderElement for performance
    - [174716](http://trac.webkit.org/changeset/174716) REGRESSION (Safari 7.1/8.0): Border-radius and overflow hidden renders incorrectly.
    - [173741](http://trac.webkit.org/changeset/173741) Improve fullscreen video rotation animation.
    - [172832](http://trac.webkit.org/changeset/172832) overflow:scroll elements should support rubber-banding.
    - [172797](http://trac.webkit.org/changeset/172797) Dashed/dotted borders do not paint.
- iOS 8
    - [172153](http://trac.webkit.org/changeset/172153) Text-shadow with (0, 0) offset and radius = 0 is ugly.
    - [171101](http://trac.webkit.org/changeset/171101) [iOS] Don't progressively re-render tiles while pinch-zooming under memory pressure.
    - [170830](http://trac.webkit.org/changeset/170830) [GIF] Don't throttle layer flushes when the main resource is a GIF
    - [170282](http://trac.webkit.org/changeset/170282) Make offset from ancestor computation explicit by moving it to the callers.
    - [169715](http://trac.webkit.org/changeset/169715) REGRESSION: missing underline under CJK text
    - [169300](http://trac.webkit.org/changeset/169300) [iOS][WK2] The page scale factor randomly resets to initial scale when editing
    - [168830](http://trac.webkit.org/changeset/168830) GIF animations don't restart after scrolling on iOS WebKit1
    - [168424](http://trac.webkit.org/changeset/168424) REGRESSION: Animated GIF inside compositing layer never resumes animation when scrolled back into view
    - [167694](http://trac.webkit.org/changeset/167694) Do not paint border image when the border rect is empty.
    - [167598](http://trac.webkit.org/changeset/167598) REGRESSION ([r160908](http://trac.webkit.org/changeset/160908)): Safari doesn't draw rotated images properly first time
    - [167498](http://trac.webkit.org/changeset/167498) Worse animation performance on pages with 3D transforms
    - [167266](http://trac.webkit.org/changeset/167266) Run filter animations in the UI process with UI-side compositing
    - [165918](http://trac.webkit.org/changeset/165918) REGRESSION(r156316): Scrollbar on a large document is broken
    - [165740](http://trac.webkit.org/changeset/165740) Safari should not render a cell if the `<td>` is empty
    - [157056](http://trac.webkit.org/changeset/157056) Animated images are not restarted when page visibility changes
    - [153701](http://trac.webkit.org/changeset/153701) Background doesn't fully repaint when body has margins.
- iOS 7
    - [151772](http://trac.webkit.org/changeset/151772) `background-color` and `text-decoration` are not preserved when merging paragraphs
    - [151624](http://trac.webkit.org/changeset/151624) Fixed backgrounds in composited layers not repainted on scrolling
    - [151623](http://trac.webkit.org/changeset/151623) Painting of fixed background images is wrong in composited layers
    - [151327](http://trac.webkit.org/changeset/151327) REGRESSION: Lines jump up and down while typing Chinese or Japanese
    - [149918](http://trac.webkit.org/changeset/149918) REGRESSION (r14568http://trac.webkit.org/changeset/1615910): No box shadow rendered on element with positioned child that obscures it

### SVG
- iOS 10
    - [195745](http://trac.webkit.org/changeset/195745) [SVG] Add support for `lighter` operator in feComposite
        ```html
        <filter id="composite7" filterUnits="objectBoundingBox" primitiveUnits="objectBoundingBox">
            <feFlood flood-color="#f00" flood-opacity="1" result="res1" x="0%" y="0%" width="75%" height="75%"/>
            <feFlood flood-color="#00f" flood-opacity="1" result="res2" x="25%" y="25%" width="75%" height="75%"/>
            <feComposite id="fecomposite7" operator="lighter" in2="res1" in="res2"/>
        </filter>
        ```

    - [195614](http://trac.webkit.org/changeset/195614) Let SVG images not taint canvases except when containing foreignObjects
    - [192788](http://trac.webkit.org/changeset/192788) Browser does not fall back to SVG attribute value when CSS style value is invalid or not supported
    - [192023](http://trac.webkit.org/changeset/192023) Accept 8 and 4 value hex colors (#RRGGBBAA)
    - [191494](http://trac.webkit.org/changeset/191494) [SVG] Support for SVG beginEvent event and onbegin attribute
    - [191392](http://trac.webkit.org/changeset/191392) [SVG] Support for the SVG onend attribute
    - [190890](http://trac.webkit.org/changeset/190890) [SVG] Handle endEvent for svg animations
    - [190816](http://trac.webkit.org/changeset/190816) Dynamic background color changes do not update until a layout is forced
- iOS 9
    - [188271](http://trac.webkit.org/changeset/188271) `feMorphology` is not rendered correctly on Retina display
    - [185395](http://trac.webkit.org/changeset/185395) SVG Fragment is not rendered if it is the css background image of an HTML element
    - [183956](http://trac.webkit.org/changeset/183956) Applying a filter on an SVG element, which is larger than 4096 pixels, causes this element to be rendered shifted to the left
    - [181155](http://trac.webkit.org/changeset/181155) [iOS] SVG fonts are garbled
    - [179626](http://trac.webkit.org/changeset/179626) When using SVG as an image, we should load datauri images when these images are not in the image cache.
    - [177330](http://trac.webkit.org/changeset/177330) Import Mozilla test suite for SVG.
    - [177155](http://trac.webkit.org/changeset/177155) [SVG Masking] Enable the use of <mask> elements for -webkit-mask-image
    - [176798](http://trac.webkit.org/changeset/176798) [SVG Masking] Add support for referencing <mask> elements from -webkit-mask-image
    - [176630](http://trac.webkit.org/changeset/176630) Missing support for innerHTML on SVGElement
- iOS 8
    - [170433](http://trac.webkit.org/changeset/170433) [CSS][Canvas] Add all blend modes to feBlend. feBlend should support all blend modes from CSS and Canvas
    - [169689](http://trac.webkit.org/changeset/169689) Subpixel rendering] Mask with transformed text does not render.
    - [169591](http://trac.webkit.org/changeset/169591) Lists styled with SVG fonts are not rendered as expected
    - [169522](http://trac.webkit.org/changeset/169522) getBBox() returns (0,0) when width or height is zero.
    - [169368](http://trac.webkit.org/changeset/169368) Remove special case for transparent SVG root layers
    - [169118](http://trac.webkit.org/changeset/169118) Only set title on SVG documents
    - [168915](http://trac.webkit.org/changeset/168915) element may reference arbitrary DOM element before running its insertion logic
    - [168674](http://trac.webkit.org/changeset/168674) root element accepts background color but fails to repaint it
    - [168651](http://trac.webkit.org/changeset/168651) `<svg>` with opacity and compositing double-applies its opacity
    - [168645](http://trac.webkit.org/changeset/168645) outline property is broken and inefficient
    - [168358](http://trac.webkit.org/changeset/168358) [SVG2] Share "on"- event attributes with HTMLElement
    - [168350](http://trac.webkit.org/changeset/168350) Adapt inline SVG sizing behavior to Firefox and Blink
    - [168313](http://trac.webkit.org/changeset/168313) [SVG2] tabindex support in SVG2
    - [164294](http://trac.webkit.org/changeset/164294) [CSS Blending] Add -webkit-blend-mode support for SVG.
    - [163453](http://trac.webkit.org/changeset/163453) SVG preserveAspectRatio=none is not honored.
    - [163440](http://trac.webkit.org/changeset/163440) Remove ENABLE(SVG) guards
    - [163286](http://trac.webkit.org/changeset/163286) Fix context save/restore mistake spotted in SVGInlineTextBox::paintTextWithShadows
    - [162438](http://trac.webkit.org/changeset/162438) Fix SVG animations which set rx or ry attributes
    - [161964](http://trac.webkit.org/changeset/161964) Background-blend-mode doesn't work for an element with an SVG image as background and border-style or padding set.
    - [159559](http://trac.webkit.org/changeset/159559) Cannot animate "points" attribute for <svg:polygon>
    - [156393](http://trac.webkit.org/changeset/156393) Support kerning with SVG web fonts
    - [155178](http://trac.webkit.org/changeset/155178) Support SVG filters on -webkit-filter() function
    - [154896](http://trac.webkit.org/changeset/154896) SVG error parsing empty path
- iOS 7
    - [152167](http://trac.webkit.org/changeset/152167) Introduce SVGGraphicsElement IDL interface
    - [152105](http://trac.webkit.org/changeset/152105) [IOS] crash while navigating with SVG
    - [152020](http://trac.webkit.org/changeset/152020) Speed up SVG sprites by only painting the source rect in SVGImage::draw
    - [151525](http://trac.webkit.org/changeset/151525) Fix crashes due to failed ImageBuffer allocation. `SVGImage::drawPatternForContainer()`
    - [151265](http://trac.webkit.org/changeset/151265) SVG objects are misplaced when SVG root has CSS transform.
    - [146515](http://trac.webkit.org/changeset/146515) SVG text path referencing parent text infinite loops

### Font
- iOS 9
    - [188146](http://trac.webkit.org/changeset/188146) Implement font-feature-settings. `node.style.webkitFontFeatureSettings`
    - [186205](http://trac.webkit.org/changeset/186205) [iOS] Support bold and thin italicized system fonts
        - `<div style="font:100px -apple-system"><span style="font-weight:100">a</span><span style="font-weight:700">a</span></div>`
    - [177774](http://trac.webkit.org/changeset/177774) [Mac] Enable kerning, ligatures, and printer fonts
    - [176453](http://trac.webkit.org/changeset/176453) [CSS Font Loading] Switch to dispatching events asynchronously
    - [173531](http://trac.webkit.org/changeset/173531) Enable CSS Font Loading on Mac.
    - [173521](http://trac.webkit.org/changeset/173521) Initial implementation of SVG to OTF font converter.
- iOS 8
    - [167046](http://trac.webkit.org/changeset/167046) Remove "System Font" from whitelisted DRT fonts and char width calculations
    - [165455](http://trac.webkit.org/changeset/165455) Add "System Font" to the list of whitelisted DRT fonts
- iOS 7
    - [150897](http://trac.webkit.org/changeset/150897) Share FontGlyphs
    - [149698](http://trac.webkit.org/changeset/149698) Support -webkit-system-font on OS X.
    - [149102](http://trac.webkit.org/changeset/149102) SVG: Fix viewBox animations on shapes with non-scaling-stroke.

### WebGL2
- iOS 10
    - [189581](http://trac.webkit.org/changeset/189581) [WebGL][GLES] bad shaders should not be linked not only for GL but also for GL ES
    - [189407](http://trac.webkit.org/changeset/189407) Update WebGL 1.0.3 conformance tests
- iOS 9
    - [186868](http://trac.webkit.org/changeset/186868) Tag WebGL layers with sRGB colorspace
    - [186198](http://trac.webkit.org/changeset/186198) Disable the experimental WebGL2 implementation
    - [185128](http://trac.webkit.org/changeset/185128) Crash in GraphicsContext3D::getInternalFramebufferSize
    - [181596](http://trac.webkit.org/changeset/181596) Instancing draw calls.
    - [181573](http://trac.webkit.org/changeset/181573) Multiple Render Targets
    - [181571](http://trac.webkit.org/changeset/181571) Vertex Array Objects.
    - [180285](http://trac.webkit.org/changeset/180285) Promote various WebGL1 extensions to core for WebGL2.
    - [179842](http://trac.webkit.org/changeset/179842) Texture call format, internal format, and type validation.
    - [179530](http://trac.webkit.org/changeset/179530) Implement spec section 3.7.1 Setting and getting state (Part 2).
    - [179482](http://trac.webkit.org/changeset/179482) Implement spec section 3.7.1 Setting and getting state (Part 1).
    - [179233](http://trac.webkit.org/changeset/179233) Disable various extensions on WebGL2 context that have been promoted to core.
    - [179158](http://trac.webkit.org/changeset/179158) Actually allow for experimental-webgl2 context creation. `canvas.getContext("experimental-webgl2")`
    - [179142](http://trac.webkit.org/changeset/179142) Update IDL for WebGL2.
    - [178963](http://trac.webkit.org/changeset/178963) Create empty interface files for new WebGL2 objects.
    - [178674](http://trac.webkit.org/changeset/178674) WebGL2 (spec section 3.1): Add new types to WebGL2 API.
    - [178390](http://trac.webkit.org/changeset/178390) Support webgl2 context creation.

### WebGL
- iOS 10
    - [195837](http://trac.webkit.org/changeset/195837) Check vertex array bounds before permitting a glDrawArrays to execute
    - [194933](http://trac.webkit.org/changeset/194933) [iOS] Antialiasing doesn't work in WebGL
    - [192607](http://trac.webkit.org/changeset/192607) WebGL slow video to texture. Support a direct GPU-to-GPU copy of video textures.
    - [190446](http://trac.webkit.org/changeset/190446) Expose `WEBGL_debug_renderer_info`
    - [189216](http://trac.webkit.org/changeset/189216) [Cairo][WebGL] Upload the accelerated canvas as a texture by copying via GPU directly
- iOS 9
    - [180609](http://trac.webkit.org/changeset/180609) Destroy the GLContext if a GPU restart has been detected.
    - [179859](http://trac.webkit.org/changeset/179859) Update 1.0.2 conformance layout tests and address new failure.
    - [177235](http://trac.webkit.org/changeset/177235) Implement EXT_blend_minmax as a WebGL 1 extension.
    - [177194](http://trac.webkit.org/changeset/177194) Implement frag depth as a WebGL 1 extension.
    - [177099](http://trac.webkit.org/changeset/177099) Implement Multiple Render Targets as WebGL 1 extension.
    - [177002](http://trac.webkit.org/changeset/177002) Implementation EXT_sRGB as a WebGL1 extension.
    - [174915](http://trac.webkit.org/changeset/174915) Use glFinish instead of glFlush when drawing WebGL output to screen.
    - [174855](http://trac.webkit.org/changeset/174855) Calling glReadPixels with BGRA format on an NVIDIA machine with an opaque context returns the wrong alpha values.
    - [174744](http://trac.webkit.org/changeset/174744) glReadPixels on NVIDIA cards returns the wrong values for the alpha channel when alpha is off.
    - [174414](http://trac.webkit.org/changeset/174414) Safari 8 on OSX 10.10 does not run WebGL in Retina HiDPI mode.
    - [173776](http://trac.webkit.org/changeset/173776) Multithreaded WebGL is a bad idea - remove it.
    - [173323](http://trac.webkit.org/changeset/173323) Increase number of maximum active WebGL contexts.
- iOS 8
    - [170718](http://trac.webkit.org/changeset/170718) Fix crash when glsl expressions are too complex.
    - [170849](http://trac.webkit.org/changeset/170849) [iOS] Fix crash with too many nested glsl functions.
    - [170295](http://trac.webkit.org/changeset/170295) [iOS] Fix video in WebGL.
    - [170285](http://trac.webkit.org/changeset/170285) [iOS] Use WebGLLayer rather than PlatformLayer in GraphicsContext3D
    - [170271](http://trac.webkit.org/changeset/170271) WebGL layer may use GC3D after free with remote layer hosting
    - [170128](http://trac.webkit.org/changeset/170128) [iOS] Fixed WEBGL_compressed_texture_pvrtc.
    - [169730](http://trac.webkit.org/changeset/169730) [iOS] Fix EXT_shader_texture_lod.
    - [169714](http://trac.webkit.org/changeset/169714) [iOS] Implement OES_vertex_array_object for iOS.
    - [169654](http://trac.webkit.org/changeset/169654) [iOS] Float texture extension has a slightly different name
    - [169601](http://trac.webkit.org/changeset/169601) Enable WebGL on Windows.
    - [168639](http://trac.webkit.org/changeset/168639) Implement EXT_shader_texture_lod in WebGL.
    - [167126](http://trac.webkit.org/changeset/167126) need error checking after texture uploads
    - [167109](http://trac.webkit.org/changeset/167109) need error checking after texture and buffer uploads in some cases
    - [166563](http://trac.webkit.org/changeset/166563) Enable MSAA support for WebGL Canvas
    - [164607](http://trac.webkit.org/changeset/164607) Disabled WebGL on WinCairo. WebGL has not worked on WinCairo since [r163079](http://trac.webkit.org/changeset/163079)
    - [164468](http://trac.webkit.org/changeset/164468) Remove unused chromium stuff in Extensions3D
    - [163646](http://trac.webkit.org/changeset/163646) doesn't update with remotely hosted layers
    - [163181](http://trac.webkit.org/changeset/163181) Guard GLContextEGL::platformContext() with USE(3D_GRAPHICS)
    - [163127](http://trac.webkit.org/changeset/163127) WebGL load policy should be queried for the top level document.
    - [162565](http://trac.webkit.org/changeset/162565) Implement ANGLE_instanced_arrays
    - [162085](http://trac.webkit.org/changeset/162085) Validation function for compressed formats incorrect
    - [162031](http://trac.webkit.org/changeset/162031) WebGLRenderingContext::validateCompressedTexDimensions improperly calculates values
    - [162000](http://trac.webkit.org/changeset/162000) Add support for handling WebGL load policies.
    - [161907](http://trac.webkit.org/changeset/161907) Invalid range checking in WebGLRenderingContext::validateTexFuncLevel
    - [161789](http://trac.webkit.org/changeset/161789) Revise typed array implementations to match ECMAScript and WebGL Specification
    - [161702](http://trac.webkit.org/changeset/161702) Revise typed array implementations to match ECMAScript and WebGL Specification
    - [161693](http://trac.webkit.org/changeset/161693) iOS doesn't have `<OpenGL/gl.h>` fix iOS build.
    - [161688](http://trac.webkit.org/changeset/161688) Implement OES texture half float linear
    - [161684](http://trac.webkit.org/changeset/161684) Correct uniform input validation for texture sampler uniform
    - [161274](http://trac.webkit.org/changeset/161274) Revise WebGL DataView test to match ECMAScript Draft Specification
    - [160567](http://trac.webkit.org/changeset/160567) Check for global variable precision mismatch between vertex and fragment shaders.
    - [160119](http://trac.webkit.org/changeset/160119) Support for texImage2D of type HALF_FLOAT_OES
    - [160030](http://trac.webkit.org/changeset/160030) Implement OES texture float linear
    - [157843](http://trac.webkit.org/changeset/157843) Implement a software rendering option on Mac
    - [157647](http://trac.webkit.org/changeset/157647) Unable to upload <img src="foo.svg"> as WebGL texture
    - [157138](http://trac.webkit.org/changeset/157138) Support unprefixed WebGL context creation
    - [156352](http://trac.webkit.org/changeset/156352) Implement symbol name hashing for WebGL shaders
    - [155409](http://trac.webkit.org/changeset/155409) Allow multithreaded OpenGL contexts
    - [155379](http://trac.webkit.org/changeset/155379) Enable WebGL for OS X nightlies
    - [155189](http://trac.webkit.org/changeset/155189) WebGL rendering is slow.
    - [154793](http://trac.webkit.org/changeset/154793) CoreGraphics can provide greyscale image data
- iOS 7
    - [152531](http://trac.webkit.org/changeset/152531) REGRESSION(r151957): WebGL textures do not show
    - [151226](http://trac.webkit.org/changeset/151226) Support using GLContext from multiple threads
    - [146820](http://trac.webkit.org/changeset/146820) WEBGL_compressed_texture_pvrtc needs implementation
    - [146795](http://trac.webkit.org/changeset/146795) Enabled canvas.getContext("webgl") on Desktop Chrome
    - [144535](http://trac.webkit.org/changeset/144535) Support for texImage2D of type HALF_FLOAT_OES with ArrayBufferView.

### Image
- iOS 10
    - [194503](http://trac.webkit.org/changeset/194503) APNG decoder: only decode the frames up to haltAtFrame
- iOS 9
    - [181553](http://trac.webkit.org/changeset/181553) Add APNG support
- iOS 8
    - [163928](http://trac.webkit.org/changeset/163928) [GIF] animations should be suspended when outside of viewport
- iOS 7
    - [150666](http://trac.webkit.org/changeset/150666) [GIF] Animated GIFs don't repaint after TiledCoreAnimationDrawingArea un-suspends painting
    - [149033](http://trac.webkit.org/changeset/149033) [JPEG][BlackBerry] Add support for JPEG image quality during encoding.
    - [147048](http://trac.webkit.org/changeset/147048) [Webp] Add webp image color profile support

### Canvas

- iOS 10
    - [195415](http://trac.webkit.org/changeset/195415) GraphicsContext: low quality drawImage and drawImageBuffer should use InterpolationLow
    - [192023](http://trac.webkit.org/changeset/192023) Accept 8 and 4 value hex colors (#RRGGBBAA)
    - [191064](http://trac.webkit.org/changeset/191064) Implement CanvasRenderingContext2D::commit
    - [190912](http://trac.webkit.org/changeset/190912) Add basic canvas tests
        - [190913](http://trac.webkit.org/changeset/190913) Add canvas path tests
        - [190917](http://trac.webkit.org/changeset/190917) Add canvas path fill tests
        - [190918](http://trac.webkit.org/changeset/190918) Add canvas line segment tests
        - [190919](http://trac.webkit.org/changeset/190919) Add missing paint objects for arc and arcTo fills
        - [190920](http://trac.webkit.org/changeset/190920) Add canvas line path tests
        - [190921](http://trac.webkit.org/changeset/190921) Add canvas line dash test
    - [190383](http://trac.webkit.org/changeset/190383) Add support for the `CanvasRenderingContext2D.imageSmoothingQuality` property
        ```js
        var ctx = canvas.getContext("2d");
        ctx.imageSmoothingEnabled = true;
        ctx.imageSmoothingQuality = "low"; // "low", "medium", "high"
        ```

    - [189421](http://trac.webkit.org/changeset/189421) Crash when font completes downloading after calling 2D canvas `setText`() multiple times
    - [189216](http://trac.webkit.org/changeset/189216) [Cairo][WebGL] Upload the accelerated canvas as a texture by copying via GPU directly
    - [188968](http://trac.webkit.org/changeset/188968) [Cairo] Accelerated canvas should fall back to non-accelerated canvas on creation failure
- iOS 9
    - [188379](http://trac.webkit.org/changeset/188379) [Cairo] Improve image quality when using newer versions of cairo/pixman
    - [188194](http://trac.webkit.org/changeset/188194) Remove the webkit prefix from CanvasRenderingContext2D `imageSmoothingEnabled`
    - [188148](http://trac.webkit.org/changeset/188148) Shadows don't draw on `fillText` when using a gradient fill
    - [185779](http://trac.webkit.org/changeset/185779) Extremely large canvas crashes on pre-El Capitan machines.
        - MacOS では Canvas の最大サイズが 8192 x 8192 になった
    - [185603](http://trac.webkit.org/changeset/185603) Canvas dimensions should be limited to 4096x4096 pixels on iOS devices.
        - http://trac.webkit.org/changeset/180492 の修正が再度変更され iOS では Canvas の最大サイズが 4096 x 4096 になった
    - [184093](http://trac.webkit.org/changeset/184093) Merge r183088 - [Cairo] Implement `Path::addPath`
    - [182750](http://trac.webkit.org/changeset/182750) Canvas `drawImage()` has a security hole when the image isn't yet fully loaded.
    - [181415](http://trac.webkit.org/changeset/181415) Users of Heap::deprecatedReportExtraMemory should switch to reportExtraMemoryAllocated+reportExtraMemoryVisited
    - [181301](http://trac.webkit.org/changeset/181301) [iOS][cocoa][CG] Have Canvas use the IOSurfacePool
    - [180882](http://trac.webkit.org/changeset/180882) Make clip-path work on `<video>`, `<canvas>` etc.
    - [180790](http://trac.webkit.org/changeset/180790) Add support for canvas `ellipse` method
    - [180583](http://trac.webkit.org/changeset/180583) [iOS Media] Be specific about which document to use for the timeline background canvas. `-webkit-canvas`
    - [180520](http://trac.webkit.org/changeset/180520) [iOS] Max canvas size is lower than expected
    - [180511](http://trac.webkit.org/changeset/180511) Drawing an SVG image into a canvas using drawImage() ignores globalAlpha.
    - [180492](http://trac.webkit.org/changeset/180492) Print a console warning when HTMLCanvasElement exceeds the maximum size
        - MaxCanvasArea を超えた場合に警告を出すようになった
        - MaxCanvasArea の値は iOS8までは 4580 * 1145 で、それ以外の環境では 32768 * 8192 だった
            - http://trac.webkit.org/browser/trunk/Source/WebCore/html/HTMLCanvasElement.cpp?rev=180492#L72
            - iOS 8 以降は GL_MAX_TEXTURE_SIZE = 2048 のデバイス(iPhone3GS/4)を気にする必要がなくなったため、[180520](http://trac.webkit.org/changeset/180520) の修正で 16384 * 16384 に統一された
                - http://trac.webkit.org/browser/trunk/Source/WebCore/html/HTMLCanvasElement.cpp#L72
    - [178637](http://trac.webkit.org/changeset/178637) Out of bounds write in canvas.toDataURL
    - [176144](http://trac.webkit.org/changeset/176144) Import w3c tests for canvas
        - 804 tests are ported from w3c canvas test suite. There are 39 tests failed on WebKit
          and there are 45 tests need to be changed such that they can be automatically verified.
    - [173709](http://trac.webkit.org/changeset/173709) Unreviewed. Use a power-of-2 image size instead so that WebGL tests won’t complain.
    - [173591](http://trac.webkit.org/changeset/173591) CanvasRenderingContext2D should update the computed style while setting the font.
    - [172871](http://trac.webkit.org/changeset/172871) Google Canvas2D maps are too slow and uncontrollable with Safari with full screen mode.
        - Canvas のGPUアクセラレーションがOFFになる条件が変更。2048px 固定からOSが返すIOSurfaceGetPropertyMaximum の値になった
        - https://developer.apple.com/library/mac/documentation/Miscellaneous/Reference/IOSurfaceAPI_header_reference/Reference/reference.html#//apple_ref/c/func/IOSurfaceGetPropertyMaximum
        - http://answers.unity3d.com/questions/563094/mobile-max-texture-size.html
        - これにより、2048px 以上の Canvas を生成すると GPUアクセラレーションモード を OFF に出来るというワークアラウンドな知識はもはや通用しない
- iOS 8
    - [172723](http://trac.webkit.org/changeset/172723) Implement CanvasRenderingContext2D [direction](http://www.whatwg.org/specs/web-apps/current-work/multipage/scripting.html#dom-context-2d-direction) attribute
    - [172119](http://trac.webkit.org/changeset/172119) [iOS] strokeRect does not honor lineJoin.
    - [170872](http://trac.webkit.org/changeset/170872) [iOS] Turn on accelerated drawing for WebKit2 by default
        - DEFAULT_ACCELERATED_DRAWING_ENABLED
        - DEFAULT_CANVAS_USES_ACCELERATED_DRAWING
    - [170675](http://trac.webkit.org/changeset/170675) [iOS] Subsampled JPEG images do not draw correctly via the canvas APIs.
    - [169484](http://trac.webkit.org/changeset/169484) Remove redundant GraphicsContext::drawImage() function.
    - [168092](http://trac.webkit.org/changeset/168092) Calling createPattern with a broken image must throw an invalidstate error
    - [167451](http://trac.webkit.org/changeset/167451) Remove CANVAS_PATH where possible
    - [167248](http://trac.webkit.org/changeset/167248) Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - [167123](http://trac.webkit.org/changeset/167123) Optimize Canvas fill and drawImage with SourceIn, DestinationIn, SourceOut, and DestinationAtop using transparencyLayer.
    - [166836](http://trac.webkit.org/changeset/166836) stroke and strokeRect with SourceIn, DestinationIn, SourceOut, DestinationAtop and Copy have errors
    - [166746](http://trac.webkit.org/changeset/166746) lineDashOffset does not handle negative numbers correctly
    - [166660](http://trac.webkit.org/changeset/166660) Enable the CANVAS_PATH feature for Windows.
    - [166246](http://trac.webkit.org/changeset/166246) Implement ImageData constructors and WebWorkers exposure
    - [165976](http://trac.webkit.org/changeset/165976) Canvas methods clip/fill/stroke should not except 0 argument
    - [165927](http://trac.webkit.org/changeset/165927) Implement isPointInPath and isPointInStroke with Path2D argument
    - [165910](http://trac.webkit.org/changeset/165910) Implement method addPath for Path2D. ` new Path2D().addPath(new Path2D())`
    - [165651](http://trac.webkit.org/changeset/165651) Refactor Path to Path2D and remove currentPath
    - [155596](http://trac.webkit.org/changeset/155596) Canvas fillText and measureText handle ideographic spaces differently
    - [155137](http://trac.webkit.org/changeset/155137) Rename supportsContext to probablySupportsContext
    - [154819](http://trac.webkit.org/changeset/154819) canvas drawing on itself doesn't work with accelerated canvas
    - [154316](http://trac.webkit.org/changeset/154316) Canvas putImageData is not working as expected.  ImageBufferCairo::putImageArray didn't perform pre-multiply in case of zero alpha value.  If the alpha value is not 255, image data should always be pre-multiplied.
    - [153961](http://trac.webkit.org/changeset/153961) memory corruption with putImageData and accelerated canvas.
- iOS 7
    - [151298](http://trac.webkit.org/changeset/151298) Expose HTMLCanvasElement supportsContext
    - [150137](http://trac.webkit.org/changeset/150137) Remove an overloaded strokeRect in &lt;canvas&gt;
    - [150040](http://trac.webkit.org/changeset/150040) toDataURL can return an empty image in some cases
    - [149723](http://trac.webkit.org/changeset/149723) Make optional arguments in CanvasRenderingContext2D match the spec.
    - [149504](http://trac.webkit.org/changeset/149504) border-radius clipping a canvas does not always clip
    - [149261](http://trac.webkit.org/changeset/149261) [Mac] Disable canvas backing store scaling (HIGH_DPI_CANVAS)
    - [148859](http://trac.webkit.org/changeset/148859) Division by zero in CSSGradientValue::addStops()
    - [143505](http://trac.webkit.org/changeset/143505) Enable CANVAS_PATH flag
    - [143502](http://trac.webkit.org/changeset/143502) [Chromium] Add runtime flag for CanvasPath


### Web Animation
- iOS 9
- iOS 8
    - [166535](http://trac.webkit.org/changeset/166535) Remove WEB_ANIMATIONS. (Remove this feature flag until we plan to implement).
    - [157479](http://trac.webkit.org/changeset/157479) Add ENABLE_WEB_ANIMATIONS flag

### Subpixel Rendering
- iOS 9
    - [185343](http://trac.webkit.org/changeset/185343) Clip-path does not work properly on subpixel positions.
    - [185152](http://trac.webkit.org/changeset/185152) Composited layer with subpixel gap does not get painted properly when its position changes.
    - [177412](http://trac.webkit.org/changeset/177412) Animating HTML elements leaves trails when embedded to a subpxiel positioned iframe.
- iOS 8
    - [169620](http://trac.webkit.org/changeset/169620) border-radius painting falls back to rectangle when the snapped rounded rect becomes non-renderable.
    - [169615](http://trac.webkit.org/changeset/169615) Buttons in default media controls shift vertically when controls fade in or out.
    - [169515](http://trac.webkit.org/changeset/169515) Selection gap produces a pixel line overlap on inline boxes.
    - [169257](http://trac.webkit.org/changeset/169257) Make webkit-box-shadow painting subpixel aware.
    - [167129](http://trac.webkit.org/changeset/167129) [WK1] Trail of cruft in redraw during animations.
    - [163171](http://trac.webkit.org/changeset/163171) Change RenderBoxModelObject's border functions' signature to support subpixel border painting.
    - [163159](http://trac.webkit.org/changeset/163159) Change drawRect()/drawLine() signature to support subpixel rendering.
    - [163156](http://trac.webkit.org/changeset/163156) Make RoundedRect layout unit aware.
    - [162742](http://trac.webkit.org/changeset/162742) layout Default style of input type=checkbox/radio (0.5ex) adds 1px extra margin on both left and right.
    - [162732](http://trac.webkit.org/changeset/162732) Make PaintInfo layout unit aware.

