> [!NOTE]
> This content is intended for individuals who have no background in coding, or web design. It is meant to be used by those who consider themselves to have no tech-skills.

## Forward
When we learn to draw, often times we start by learning how to draw basic shapes in perspective. From there we learn how to draw forms and structure. Lastly we learn how to add details, shadows, etc. 

As we learn to practice accessibility, we too have to start off by learning basic shapes. This guide is not a comprehensive tutorial on web audits, its meant to be a starting point for those to learn how to draw basic shapes, and provide next steps in practicing accessibility.

## What is Accessibility?
There are several important laws in the U.S, like the like the ADA, and Section 504 of the Rehabilitation Act, which ensure equal access under the Law to individuals with disabilities. As its core accessibility is acknowledging the diverse abilities of people, and ensure that the services, programs and information we are putting out is able to everyone. 

As we start to talk about web accessibility in specific, individuals may be interacting with your content using assistive technology and so its important that we taking these tools into account.

## Web Content Accessibility Guidelines (WCAG)
Web Content Accessibility Guidelines (WCAG) is developed through the [W3C process](https://www.w3.org/WAI/standards-guidelines/w3c-process/) in cooperation with individuals and organizations around the world, with a goal of providing a single shared standard for web content accessibility that meets the needs of individuals, organizations, and governments internationally.

It's important to note that WCAG is just one, of several standards, the W3C has on how to build the web more accessibility. Others include guidelines for Authoring tools like content management systems, guidelines for browsers and other User Agency tool, in addition to technical specifications for Audio/Video, Pronunciation and much more.

The current version is 2.2, however your company's policy may adhere to a previous version like 2.1. 

WCAG has 3 layers, which you see in the taxonomy of its conformance standards

<table>
<tr>
<th> Principles </th>
<th> Guidelines </th>
<th> Conformance <br> Standard Num </th>
<th> Name of standard </th>
</tr>
<tr>
<td> 1. </td>
<td> 1. </td>
<td> 1. </td>
<td> Non-Text Content </td>
</table>

There are 4 Principles, however for this training you don't need to know these:
1. Perceivable: <br> Can users perceive the information being presented
2. Operable: <br> Can users operate the interface
3. Understandable: <br> Can users understand the information as well as the operation of the interface
4. Robust: <br> Can users access the content as technology advances (i.e Mobile content)

WCAG uses a good, better, best model. This means each conformance standard is given a grade of A, AA, AAA (the AAA indicating the best model). When you hear that your site needs to conform to WCAG 2.1 AA, that means that you are required to meet all conformance standards in version 2.1 that are graded up to AA. (So all those graded as A, and AA).

For the purposes of this training, we aren't going to go over these, but its important to know that WCAG is the measure of whether or not a site is accessible.

## Categories
We are going to be breaking down websites in 4 categories to look at, and then reviewing tools you can use to review those areas

### Structural

**Site Navigation:** 

This may be the most important element for you to check, as most blind users will interact with your content via headings, or the CTRL+F find function.
To check this we will be using the [Skip to Headings browser extension](https://chromewebstore.google.com/detail/skipto-landmarks-headings/fjkpbfcodhflpdildjbmdhhmcoplghgf?pli=1)

When you click on the extension you will see a category marked HEADINGS. Here are the things you want to check:
* Are there headings present on the page?
* Do all of the headings represent a 'section' or is it being used for style reasons only? (Another way to think about this, is if I created a word outline of my content, would that heading be a section with information under it?)
* Are there empty headings? These are blank spaces that get coded as a heading, and need to be cleaned up.
* Headings should represent a logical structure. For example, are there heading 3s that follow a heading 1? 

**Keyboard Support**

Important to note, the following isn't a full keyboard test. You can find more information on how to conduct a full keyboard test at [nomouse.org](https://nomouse.org/). The following is a basic test to get us in the habit of doing manual keyboard testing.

* When you go to the page, start by pressing tab. You should see a link appear that reads: 'Skip to Content'. It may say something similar like skip navigation, or skip to main, but none the less it should appear. If it does not, that is an issue to note. Be sure to click enter on this to confirm that the Skip to Content link works.
<br> Those who use technology to access your webpage use this link to avoid having the navigation read out every time a new page loads.

* Continue to press tab to see if you can navigate through the website menu, and other elements. Important to note, pressing tab only take you through the links and other active elements on the page.

**Landmarks/ARIA:**

HTML 5 introduced section tags, which are major landmarks on a page. These include things like a, Header region, Main content region, navigation region, footer, etc. This allows users to jump to those sections on your webpage. 

When you use the [Skip to Headings browser extension](https://chromewebstore.google.com/detail/skipto-landmarks-headings/fjkpbfcodhflpdildjbmdhhmcoplghgf?pli=1), it should list these in the LANDMARKS category. 

When developers create those sections, they can also use ARIA tags, which is additional information you provide to a screen reader (the tool blind people use to access your site). If the landmark just says 'Contentinfo' that is a good indicator that they created that section but haven't provided any additional information (via an ARIA tag) to allow the screen reader to know what that section is.

### Content

**Headings:**

We already talked about headings above. 

**Images** 

We're going to review all the images using the [Image Alt Text Viewer] (https://chromewebstore.google.com/detail/image-alt-text-viewer/nhmihbneenlkbjjpbimhegikadfleccd?hl=en) browser extension. When you click on the tool, it should display the alt text above the associated image.

Here are some things to check for:
* Does the image have an alt-text? If an image is marked as decorative, meaning that it shouldn't have an alt-text the overlay will say Empty Alt attribute. You should review all of these to ensure all images that should have an alt-text does.
* Is the alt-text appropriate? The alt text of the image will display above the image and you can review if its accurate.
* Are there missing items? In some cases you may see buttons other graphical items not displayed with an overlay. These are items may need an alt text, but there no alt tag present.

**Color Contrast**

Color Contrast requires a tool to measure the value of two colors to see if it meets the appropriate ratio provided by WCAG. To test this we will use [WebAims Wave tool bar](https://wave.webaim.org/extension/). They have a standalone [Color Contrast Checker](https://webaim.org/resources/contrastchecker/),however manually checking every item is time consuming.

We have avoided using automated testing tools up to this point, as they provide technical information, and looking at everything can be overwhelming. When you activate the extension you will see icons overlay on your site. **Do Not Panic**. Not all of these are issues, and we will be ignoring all of them.

The only thing we will focus on is the last tab (Where it says Summary, Details, Reference, order, etc) that reads Contrast. Click on this tab.

You will see a grid of red icons. If the image of the red icon is greyed out, it means its a hidden element on the page. Click on one of the icons and it will take you to the element in question. For each of these you will need to manually check the items. To do so:
* Click on one of the red icons
* The page should jump to the element in question. On the wave panel, click the color picker and manual hover over the color of the item. 
Do this for both the Foreground and background.

You can now review the results to see if it was actually an issue,or a false positive. In many cases the automated tool is reading the site before it fully loads to the user, and so may be reading background and foreground colors that aren't actually present. In many cases you won't need to check all the elements and you can discern all of the links are the same color for example.

If it is a true issue, you can adjust the slider on the foreground or background until it meets the color value to pass WCAG AA.

**Tables/Layout**

First, never use tables as means of layout. If this is the case, please consult your web site owner.

Next, we have to have a brief understanding of how tables work. When you code tables you start by identifying that its a table you are creating.
```html
<table>

</table>
```

The next thing we do is identify all of our table rows, with the tag 'tr':

```html
<table>
   <tr> ... </tr>
   <tr> ... </tr>
</table>
```

Each cell is then defined in that table row. If its a table heading, you use TH, and if its a table data, you use TD.

```html
<table>
   <tr> 
      <th> Do </th>
      <th> Don't </th>
   </tr>
   <tr> 
      <td> Look both ways before crossing the street </td>
      <td> Run across with out checking for traffic </td>
   </tr>
</table>
```

This is how the table is then represented on the internet:
<table>
   <tr> 
      <th> Do </th>
      <th> Don't </th>
   </tr>
   <tr> 
      <td> Look both ways before crossing the street </td>
      <td> Run across with out checking for traffic </td>
   </tr>
</table>

What's important to understand is table headings need to be marked with a TH tag. We can visually check table by doing the following:
* Right click on the page and click on inspect
* A pane on the right side should appear. Don't freak out, we're not looking at code. Click on the icon to the far left that looks like an arrow inside a dashed box. (To the left of Elements, Console, sources...)
* This now lets you move your mouse over the webpage to see how any element is coded. As you move your mouse over your table, the table heads should show as TH. If there's a #Blue or something else after this, you can ignore that. That's indicating the styling. What's important is for every heading you see, the TH tag is present.

You can also use this technique to check headings, and other elements.

### Audio/Video

**Open Captions vs Closed Captions**
Captions are on-screen text descriptions that display a video's dialogue, identify speakers, and describe other relevant sounds that are otherwise inaccessible to people who are d/Deaf or hard of hearing. Captions are synchronized with the video image so that viewers have equivalent access to the content that is originally presented in sound, regardless of whether they receive that content via audio or text. Captions are either open or closed.

Open captions always are embedded into the video and as result is always in view and cannot be turned off. Closed captions is added to the metadata of the video via a .SRT or .VTT file (which the player then adds to the video as an overlay on top of the video). These typically can be turned on and off by the viewer.

Closed captions, being a separate file, isn't always shared as the video is shared. We recommend using open captioning solutions, as those remain on the video regardless of how the video is shared within and outside of the video platform (i.e cross posting to instagram and facebook).

**Captioning Vs Transcripts**

Transcripts refers to audio that is converted into written text, whereas captioning divides that transcript text into time-coded chunks, known as “caption frames.” For things like audio-only items or where you have static speakers, (i.e a podcast, TED talks), a transcript is an acceptable form of providing an alternate format.

In cases where people are interacting and there's things happening, then captioning is the better format.

### Interactive Content

**Keyboard traps**

A keyboard trap is when you enter an area and are unable to exit with your keyboard only. For example if you enter into a widget, try to use your escape key to exit out of it. Another common example are pop up module boxes. Can you use your escape or tab keys to exit out.

**Forms**
Forms require manual testing. You can review our page on [How to use a screen reader](https://github.com/jkhurdan/A11yTraining/wiki/How-to-use-a-Screen%E2%80%90Reader). 

## Web Design
Most websites today are built using a Content Management tool like Drupal or WordPress. Many content creators then have access to what is called a WYSIWYG (what you see is what you get) editor. This looks similar to your word interface. 

**Page builders**

With WordPress, Drupal or other builders you are often given the option to use drag and drop items to edit the content 'on the page' itself. These areas are sometimes called cards, but in a nutshell its a precoded box you can drag onto the page. For example a 'meet the teams' box might include an area to upload a photo of staff, a place for their title, and a place for a short description. These elements in the box are all coded in the back end of the site. Sometimes for example the persons name, may be coded as a H3, which would then break the logical structure of the site. 

In cases like this, you will have to work with your web developers to fix these issues.

**Documents**

The majority of documents on your site will most likely be PDFS. Below are some steps to take to address and filter out what truly needs to be a PDF vs what doesn't.
* Duplicate PDFs?
* Archived and unneeded?
* Should it be a webpage?
* Should it be a webform?
* Did we convert this from another format? Did we need to?

Process should be:
1. Remove
2. Reorganize
3. Reformat

Those left are those you keep as PDFs.

For Microsoft files, we recommend using the Accessibility Checker

## Third Party Content (Social Media)
We recommend you visit our training on [Social Media Accessibility](https://github.com/jkhurdan/A11yTraining/wiki/Social-Media-Accessibility)

## Next Steps

Using automated tools and conducting manual checks, is an important part of doing web audits. If you are new, the next steps would be to learn how to use Web Aim Wave tool bar, and familiarize yourself with the first set of principles in WCAG.
 