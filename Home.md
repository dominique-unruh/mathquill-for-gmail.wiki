# MathQuill for Gmail

This browser plugin allows you to edit formulas in Gmail messages using a graphical formula editor.

The script uses [MathQuill](http://mathquill.com/) as the formula
editor, and the [CodeCogs server](https://latex.codecogs.com/) (with
their generous permission [\[1\]](#codecogs)) for generating the images.

## Installation

For Firefox, go to https://addons.mozilla.org/en-US/firefox/addon/mathquill-for-gmail/ and install the plugin.

For Chrome, go to https://chrome.google.com/webstore/detail/mathquill-for-gmail/jdliianpdlmcfnjgijmgpmmpomdhllni and install the plugin.

### Install from source

* Download the sources into some directory DIR. (E.g., https://github.com/dominique-unruh/mathquill-for-gmail/archive/install.zip, or clone from https://github.com/dominique-unruh/mathquill-for-gmail/tree/install. Here "install" could also be "master" or a tag for a specific version.)
* Install DIR as a plugin in your browser:
    * In Firefox, open about:debugging, and in the "Add Ons"-tab, click "Load Temporary Add-on". Then select any file in DIR.
    * In Chrome/Chromium, go to chrome://extensions/, select "Developer mode", click "Load unpacked extension...", and select DIR.

If you edit the source in DIR, you will have to click "Reload" on the page where you installed the plugin.

Installing from source may work with other browsers, too, if they support [WebExtensions](https://developer.mozilla.org/en-US/Add-ons/WebExtensions), but I have not tried this out.

## Usage

When editing a mail, press Ctrl-M to insert a formula. Edit the formula that appears in the interactive formula editor. Press enter to convert it into a picture. (You have to exit the formula editor via enter, otherwise the picture will not be updated.)

To edit an existing formula, either click on it, or position the cursor after it and press Ctrl-M.

Further topics:
* [[Using the plugin on other webpages]]

## Quirks

The plugin has a number of quirks:
* If you close the compose window, or Gmail while a formula editor is still open, a textbox and some useless characters will be included in your mail. Always leave the formula editor with enter. ([Issue #3](https://github.com/dominique-unruh/mathquill-for-gmail/issues/3))
* When clicking on a formula to edit it, the formula editor will appear, but there will also be Gmail's menu for resizing the picture! You can simply ignore it, it vanishes as soon as you start typing. ([Issue #4](https://github.com/dominique-unruh/mathquill-for-gmail/issues/4))

(For anything you would like fixed, please express so in the corresponding [issue](https://github.com/dominique-unruh/mathquill-for-gmail/issues). I am more likely to try and fix a problem if there is expressed interest.)

----

<sup><a name="codecogs"/>[1] Please note that if you are generating a lot of equations from a single domain, i.e. over 3000/day, then you may need to arrange a commercial licence with CodeCogs to support continued hosting of the service. Please see their terms and conditions: http://www.codecogs.com/latex/usage.php.</sup>
