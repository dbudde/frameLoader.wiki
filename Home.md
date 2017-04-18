**frameLoader** is a jQuery UI based widget that automatically resizes iFrames based on the iFrame content. **frameLoader** is built on top of [windowMessenger](https://github.com/dbudde/windowMessenger), which handles the communication between the parent window and the iFrame. Both widgets are jQuery and jQuery UI dependent.

Using **frameLoader** is very simple. In the page containing the iFrame (the parent) you just need to add some code similar to this.

    <script src="/js/windowMessenger.js"></script>
    <script src="/js/frameLoader.js" data-source="frame.html"></script>

Wherever you place the **frameLoader** script tag, that is where the iFrame will be loaded. In the (child) iFrame page you need to add some code that looks similar to this.

    <script src="/js/windowMessenger.js" data-trustedorigins="http://parentwindow.domain.com"></script>

The _data-trustorigins_ is not required if both the parent window and iFrame are on the same domain. To understand more about [Trusted Origins](https://github.com/dbudde/windowMessenger/wiki#trusted-origins), you can read more about them in the [windowMessenger](https://github.com/dbudde/windowMessenger/wiki) project.

The rest of this document covers the following:

* [Dependencies](#dependencies)
* [Load Options](#load-options)
* [Example](#example)
<br />

## Dependencies
**frameLoader** is a jQuery UI widget and is built to work with [windowMessenger](https://github.com/dbudde/windowMessenger) in order to communicate between the parent window and it's iFrame. As such, there are dependencies on jQuery, jQuery UI and [windowMessenger](https://github.com/dbudde/windowMessenger).  jQuery, jQuery UI, and [windowMessenger](https://github.com/dbudde/windowMessenger) must all be loaded in the parent window and in the iFrame. Only the parent window needs to load the **frameLoader**.
<br />

## Load Options
**frameLoader** allows for a few different options to be defined in the script tag.

* **classes** - A class or classes can be added to the generated iFrame by using `data-classes="class1 class2"`.
* **height** - This is the initial height of the iFrame before it is resized. It can be set using `data-height="50"`.
* **margin** - This refers to the amount of space that **frameLoader** will apply extra at the bottom of the iFrame height when the actual height cannot be directly determined. It can be set using `data-margin="20"` and it defaults to 20.
* **source** - This is the source of the iFrame to be created. If source is not present, then no iFrame will be created and the script tag will be removed. It can be set using `data-source="http://cfapplication.com"`.
<br />

## Example
An example of the **frameLoader** code can be found in the [code repository](https://github.com/dbudde/frameLoader) under the example directory. You can see a [live example](http://cfapplication.com/projects/frameLoader/example/index.html) by clicking on the link as well.