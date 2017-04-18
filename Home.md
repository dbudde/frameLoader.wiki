**frameLoader** is a jQuery UI based widget that automatically resizes iFrames based on the iFrame content. **frameLoader** is built on top of [windowMessenger](https://github.com/dbudde/windowMessenger), which handles the communication between the parent window and the iFrame. Both widgets are jQuery and jQuery UI dependent.

Using **frameLoader** is very simple. In the page containing the iFrame (the parent) you just need to add some code similar to this.

    <script src="/js/windowMessenger.js"></script>
    <script src="/js/frameLoader.js" data-source="frame.html"></script>