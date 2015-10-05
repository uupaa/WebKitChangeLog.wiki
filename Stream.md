### Stream
- latest (iOS 10.x.x)
    - [189686](http://trac.webkit.org/changeset/189686) Add general writable streams tests
    - [188580](http://trac.webkit.org/changeset/188580) Update implementation with the latest spec
- latest (iOS 9.x.x)
    - [188127](http://trac.webkit.org/changeset/188127) Create CountQueuingStrategy object as per spec
    - [186769](http://trac.webkit.org/changeset/186769) Change MediaPlayer Media Stream method signatures to use references
    - [186740](http://trac.webkit.org/changeset/186740) Templating ReadableJSStream
    - [186414](http://trac.webkit.org/changeset/186414) Remove ReadableStreamReader.read() custom binding
    - [186323](http://trac.webkit.org/changeset/186323) Remove ReadableStream custom constructor
    - [186257](http://trac.webkit.org/changeset/186257) Remove ReadableStream and Reader cancel() custom binding
    - [186231](http://trac.webkit.org/changeset/186231) Remove ReadableStreamController.enqueue() custom binding
    - [186113](http://trac.webkit.org/changeset/186113) Finish pulling must always be done asynchronously as it is the expected promise behavior (according to the spec)
    - [186112](http://trac.webkit.org/changeset/186112) Synced bad strategy test with reference implementation
    - [186111](http://trac.webkit.org/changeset/186111) Remove ReadableStream.getReader() custom binding
    - [186109](http://trac.webkit.org/changeset/186109) ReadableStreamReader.closed should use DOMPromise
    - [186044](http://trac.webkit.org/changeset/186044) Add support for chunks with customized sizes
    - [186024](http://trac.webkit.org/changeset/186024) Implement ReadableStreamController.desiredSize property
    - [185953](http://trac.webkit.org/changeset/185953) Implement HighWaterMark
    - [185872](http://trac.webkit.org/changeset/185872) Implement ReadableStream js source "'cancel" callback
    - [185826](http://trac.webkit.org/changeset/185826) Implement ReadableStream cancel (abstract part)
    - [185697](http://trac.webkit.org/changeset/185697) Implement ReadableStreamReader.releaseLock
    - [185695](http://trac.webkit.org/changeset/185695) Rejected start promise test does not timeout anymore
    - [185648](http://trac.webkit.org/changeset/185648) ReadableJSStream should handle promises returned by JS source pull callback
    - [185641](http://trac.webkit.org/changeset/185641) Implement ReadableStream locked property
    - [185586](http://trac.webkit.org/changeset/185586) Sync tests with spec
    - [185406](http://trac.webkit.org/changeset/185406) Implement pulling of a source by a ReadableStream
    - [185114](http://trac.webkit.org/changeset/185114) Implement ReadableStreamReader read method in closed and errored state
    - [185039](http://trac.webkit.org/changeset/185039) Implement ReadableStreamController constructor
    - [183107](http://trac.webkit.org/changeset/183107) Implement ReadableStreamController

        ```IDL
        interface ReadableStreamController {
            [Custom, RaisesException] boolean enqueue(any chunk);
            [Custom, RaisesException] void close();
            [Custom, RaisesException] void error(any error);
        };
        ```

    - [182591](http://trac.webkit.org/changeset/182591) Support the start function parameter in ReadableStream constructor
    - [182180](http://trac.webkit.org/changeset/182180) Implement a barebone ReadableStreamReader interface
    - [181736](http://trac.webkit.org/changeset/181736) Update ReadableStream API according new version of the specification
    - [180559](http://trac.webkit.org/changeset/180559) Reading `ReadableStream` ready and closed attributes should not always create a new promise

