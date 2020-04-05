# Topics


## General improvements

* Check if newer/faster optical flow implementations are available
  * Which properly support GPUs
* Provide different caching mechanisms (use a caching layer for abstraction) like in-memory, storage, compressed, …
* Make sV compile on Linux, OS X, and Windows


## Re-usability

* Provide library usable by other projects like Kdenlive (video editing) through MLT
* Start renderer as a service which recieves frames and returns interpolated frames


## CLI

* Instead of rendering directly, generate a script which uses the renderer to render a project
* Extend the renderer executable to support rendering a video directly without having to generate a project file, e.g. by setting a constant speed an in/out points or by providing a serialised curve


## CI

* Packages on GitHub Packages
* Automated build with Actions


## Stability

* Do not accidentially purge `HOME` as in [#130](https://github.com/slowmoVideo/slowmoVideo/issues/130)

