>[!WARNING]
> Level 1 testing is meant for those who struggle understanding and using an automated testing tool like WAVE. It is below the minimum threshold of testing, but recognizes that there are high impact items you could evaluate with out needing to full automated/manual testing. 

We'll be utilizing the following tools for this level:
* [Skip to Headings browser extension](https://chromewebstore.google.com/detail/skipto-landmarks-headings/fjkpbfcodhflpdildjbmdhhmcoplghgf?pli=1)
* [Image Alt Text Viewer](https://chromewebstore.google.com/detail/image-alt-text-viewer/nhmihbneenlkbjjpbimhegikadfleccd?hl=en)
* [Color Contrast Checker](https://webaim.org/resources/contrastchecker/)

## Structural
**Site Navigation**

To check this we will be using the [Skip to Headings browser extension](https://chromewebstore.google.com/detail/skipto-landmarks-headings/fjkpbfcodhflpdildjbmdhhmcoplghgf?pli=1) When you click on the extension you will see a category marked HEADINGS. Here are the things you want to check:

* [ ] Are there headings present on the page?
* [ ] Do all of the headings represent a 'section' or is it being used for style reasons only? (Another way to think about this, is if I created a word outline of my content, would that heading be a section with information under it?)
* [ ] Are there empty headings? These are blank spaces that get coded as a heading, and need to be cleaned up.
* [ ] Headings should represent a logical structure. For example, are there heading 3s that follow a heading 1?

**Keyboard Support**

* [ ] When you go to the page, start by pressing tab. You should see a link appear that reads: 'Skip to Content'. It may say something similar like skip navigation, or skip to main, but none the less it should appear. If it does not, that is an issue to note. Be sure to click enter on this to confirm that the Skip to Content link works.
    Those who use technology to access your webpage use this link to avoid having the navigation read out every time a new page loads.
* [ ] Continue to press tab to see if you can navigate through the website menu, and other elements. Important to note, pressing tab only take you through the links and other active elements on the page.

**Landmarks/ARIA**

When you use the [Skip to Headings browser extension](https://chromewebstore.google.com/detail/skipto-landmarks-headings/fjkpbfcodhflpdildjbmdhhmcoplghgf?pli=1), it should list these in the LANDMARKS category.

* [ ] Is the Main and Nav landmark Present?
* [ ] Do you see items marked as Contentinfo? If so, these are landmarks that do not have an ARIA label identifying what that region is.

## Content
**Headings**

See above.

**Images**

We're going to review all the images using the [Image Alt Text Viewer](https://chromewebstore.google.com/detail/image-alt-text-viewer/nhmihbneenlkbjjpbimhegikadfleccd?hl=en) browser extension. When you click on the tool, it should display the alt text above the associated image.

* [ ] Does the image have an alt-text? If an image is marked as decorative, meaning that it shouldn't have an alt-text the overlay will say Empty Alt attribute. You should review all of these to ensure all images that should have an alt-text does.
* [ ] Is the alt-text appropriate? The alt text of the image will display above the image and you can review if its accurate.
* [ ] Are there missing items? In some cases you may see buttons other graphical items not displayed with an overlay. These are items may need an alt text, but there no alt tag present.

**Color Contrast**

To test this we will use [WebAims Wave tool bar](https://wave.webaim.org/extension/). They have a standalone [Color Contrast Checker](https://webaim.org/resources/contrastchecker/),however manually checking every item is time consuming.

* [ ] Are the color contrast valid issues? If so, you'll fix the ones you can and send the ones you can't to your web developer

**Tables/Layout**

Please see our training on how to use the [Web Developer Inspection tool](https://github.com/jkhurdan/A11yTraining/wiki/Web-Audits-(Non%E2%80%90technical-Staff)#content) located under Content.

* [ ] Does the tables have an TH tag in the heading row/column of the table

**Reflow**

To test this we are going to use the browsers zoom in function. Please zoom to 300%. 

* [ ] Does the content reflow, or does the page require you to scroll left and right to see it?
* [ ] Is all of the content visible? Or does some content now become hidden?

## Audio/Video

* [ ] Are there closed captions, open captions, or transcripts available on multimedia?
* [ ] Can I pause, stop and play that media?

## Interactive Content

**Keyboard traps**

A keyboard trap is when you enter an area and are unable to exit with your keyboard only. For example if you enter into a widget, try to use your escape key to exit out of it. Another common example are pop up module boxes. 
* [ ] Can you use your escape or tab keys to exit out of a widget or pop up?



