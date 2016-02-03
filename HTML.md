### HTML
- iOS 10
    - [195627](http://trac.webkit.org/changeset/195627) Add support for `HTMLDataElement`
    - [195064](http://trac.webkit.org/changeset/195064) Avoid downloading the wrong image for `<picture>` elements.
    - [192953](http://trac.webkit.org/changeset/192953) Implement the `<picture>` element.
    - [191981](http://trac.webkit.org/changeset/191981) Implement support for the `autocomplete` attribute
        - `HTMLInputElement#autocomplete`
        - `HTMLSelectElement#autocomplete`
        - `HTMLTextAreaElement#autocomplete`
    - [190840](http://trac.webkit.org/changeset/190840) Rewrite HTMLDetailsElement using HTMLSlotElement
    - [189950](http://trac.webkit.org/changeset/189950) Add HTMLSlotElement, Element.slot, and NonDocumentTypeChildNode.assignedSlot
        - `document.createElement("slot")`
    - [189618](http://trac.webkit.org/changeset/189618) Element.tagName should be upper-case for HTML elements in HTML documents
    - [189537](http://trac.webkit.org/changeset/189537) HTMLTableElement.tHead / tFoot / caption should be nullable
- iOS 9
    - [183777](http://trac.webkit.org/changeset/183777) `display:none` iframes cause repeated compositing flushing
    - [181114](http://trac.webkit.org/changeset/181114) `<attachment>` should support indication of download progress.
    - [180785](http://trac.webkit.org/changeset/180785) Adding support for serializing `HTMLAttachment` elements.
    - [180784](http://trac.webkit.org/changeset/180784) `<attachment>` should have an inactive style (gray in background)
    - [180780](http://trac.webkit.org/changeset/180780) `<attachment>` label baseline should match that of the surrounding text
    - [180720](http://trac.webkit.org/changeset/180720) Implement `<attachment>` element appearance on Mac
    - [179102](http://trac.webkit.org/changeset/179102) Setting HTMLMarqueeElement.trueSpeed doesn't work. `marquee.trueSpeed = true`
    - [178097](http://trac.webkit.org/changeset/178097) HTMLSelectElement and HTMLOptionsCollection add() method should support index as second argument.
    - [172989](http://trac.webkit.org/changeset/172989) FileReader cannot read files selected with `<input type="file">` in iOS 8
    - [172914](http://trac.webkit.org/changeset/172914) Merge r172317 - HTML `<sub>` and `<sup>` elements do not work in some 64-bit builds.
    - [172796](http://trac.webkit.org/changeset/172796) Ignore usemap attributes without '#' in img element
    - [172600](http://trac.webkit.org/changeset/172600) srcset with w descriptor doesn't behave as expected when sizes is not supported.
    - [172317](http://trac.webkit.org/changeset/172317) HTML `<sub>` and `<sup>` elements do not work in some 64-bit builds
- iOS 8
    - [170576](http://trac.webkit.org/changeset/170576) Add support for HTMLImageElement's sizes attribute. `<img sizes=...>`
    - [169660](http://trac.webkit.org/changeset/169660) [iOS] Support pasting HTML
    - [169637](http://trac.webkit.org/changeset/169637) Align srcset parser with recent spec changes
    - [169570](http://trac.webkit.org/changeset/169570) [META][iOS] Start ignoring common bogus viewport parameters
        - http://trac.webkit.org/changeset/169570/trunk/Source/WebCore/dom/ViewportArguments.cpp

        ```js
        // A large amount of pages are using the viewport width=device-width + scaling parameters incorrectly. 
        // This has become so pervasive that the vast majority of those pages render better without viewport meta tag than with it. 
        // Clearing the width is a workaround for the most common incorrect viewports. :( 
        ```

    - [168428](http://trac.webkit.org/changeset/168428) Default argument to HTMLTableElement.insertRow() should be -1
    - [168390](http://trac.webkit.org/changeset/168390) Default argument to HTMLTableRowElement.insertCell() should be -1
    - [168365](http://trac.webkit.org/changeset/168365) Default argument to HTMLTableSectionElement.insertRow() should be -1
    - [168180](http://trac.webkit.org/changeset/168180) [iOS][WK2] File Upload Support. `<input type="file">`
    - [167569](http://trac.webkit.org/changeset/167569) Crashes in HTMLFormElement::submit.
    - [163427](http://trac.webkit.org/changeset/163427) Remove `<iframe seamless>` support.
    - [162260](http://trac.webkit.org/changeset/162260) Remove ENABLE_THREADED_HTML_PARSER defines everywhere
    - [162253](http://trac.webkit.org/changeset/162253) Remove HTMLParserThread
    - [162251](http://trac.webkit.org/changeset/162251) Remove files only used by the threaded HTML parser
    - [160072](http://trac.webkit.org/changeset/160072) bgColor, setBgColor, alinkColor, setAlinkColor, and etc... on HTMLBodyElement are useless
    - [159610](http://trac.webkit.org/changeset/159610) Hoist `<template>` to head when found between `</head>` and `<body>` for consistency with `<script>`
    - [159550](http://trac.webkit.org/changeset/159550) Enable HTMLTemplateElement on Mac port
    - [156381](http://trac.webkit.org/changeset/156381) Remove `<content>`
    - [154308](http://trac.webkit.org/changeset/154308) `input[type=range]`: Fix a crash by changing input type in 'input' event handler
    - [153647](http://trac.webkit.org/changeset/153647) `<input type="search">` doesn't correctly handle the "size" attribute
- iOS 7
    - [150102](http://trac.webkit.org/changeset/150102) REGRESSION(r147548): Broken comboboxes
    - [149151](http://trac.webkit.org/changeset/149151) Ignore invalid regular expressions for `input[pattern]`.
    - [145772](http://trac.webkit.org/changeset/145772) `<template>` EOF should unwind the stack of template insertion modes iteratively

