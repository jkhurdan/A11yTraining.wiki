> [!NOTE]
> **Disclaimer:** This training does not represent a full guide to website testing. It is meant to provide intermediate skill levels for doing web audits. For those with no previous coding, or web design experience, please see our other training: [Doing Web Audits- Non technical Staff](https://github.com/jkhurdan/A11yTraining/wiki/Web-Audits-(Non%E2%80%90technical-Staff)) .


## Forward
We highly recommend that before you begin this document, you read the following sections:
* [What is Accessibility](https://github.com/jkhurdan/A11yTraining/wiki/Web-Audits-(Non%E2%80%90technical-Staff)#what-is-accessibility)
* [Introduction to Web Content Accessibility Guidelines (WCAG)](https://github.com/jkhurdan/A11yTraining/wiki/Web-Audits-(Non%E2%80%90technical-Staff)#web-content-accessibility-guidelines-wcag)

In addition we recommend you check out the following plugins for quick visual testing of your page:
* [Skip to Headings browser extension](https://chromewebstore.google.com/detail/skipto-landmarks-headings/fjkpbfcodhflpdildjbmdhhmcoplghgf?pli=1)
* [Image Alt Text Viewer](https://chromewebstore.google.com/detail/image-alt-text-viewer/nhmihbneenlkbjjpbimhegikadfleccd?hl=en)
* [Color Contrast Checker](https://webaim.org/resources/contrastchecker/)


## Automated Testing Tools
Below are some tools we'll mention in this training, there are others out there and this does not constitute as a definitive list.
<table>
<tr>
 <th> Name </th>
 <th> Browsers </th>
</tr>
<tr>
 <td> <a href="https://wave.webaim.org/">WAVE by WebAIM </a> (Free) </td>
 <td> Chrome, Firefox, and Edge </td>
</tr>
<tr>
 <td> <a href="https://accessibleit.disability.illinois.edu/tools/fae">University of Illinois FAE Checker</a> (Free) </td>
 <td> Firefox </td>
</tr>
<tr>
 <td> <a href="https://www.tpgi.com/arc-platform/arc-toolkit/">TPGi ARC Toolkit</a> (Free) </td>
 <td> Chrome and Firefox</td>
</tr>
<tr>
 <td> <a href="https://it.rutgers.edu/digital-accessibility/deque/">Deque Axe Monitor</a> </td>
 <td> Online Scanning tool </td>
</tr>
</table>

## Testing with WAVE by WebAIM
The first tool we are going to go over is the [WAVE toolbar](https://wave.webaim.org/), by WebAIM. We will be evaluating the following page: [https://renzogracieacademy.com/programs/](https://renzogracieacademy.com/programs/). It's important to note the errors mentioned here may have changed by the time you read this training, however the principles remain the same. You will need to install the plug in using the links above.

When you launch the plug in on the page, you will see 6 categories:
<table>
<tr>
 <td> Name </td>
 <th> Type </th>
 <th> Details </th>
</tr>
<tr> 
 <th> Errors </th>
 <td> Automated Review </td>
 <td> These are items that a program could systematically determine were errors. This are often high severity items that should be fixed. </td>
</tr>
<tr> 
 <th> Contrast Errors </th>
 <td> Manual Review </td>
 <td> These are items that the program determined that the foreground and background did not meet the contrast ratio. In many cases you may be given a false positive, as the program might read the initial page background opposed to the background of the individual layers that make up the website. These will need to be manually checked to determine if they in fact true contrast errors. </td>
</tr>
<tr> 
 <th> Alerts </th>
 <td> Manual Review</td>
 <td> These are items that the program determined might be an issue, but is not able to determine if it is a true issue with out human intervention. In some cases these are things that someone can interact with, but it makes the site less usable for individuals with disabilities. </td>
</tr>
<tr> 
 <th> Features </th>
 <td> Manual Review </td>
 <td> These are things that passed the automated test, and are features on the page. You should check these to make sure they are accurate. For example ensuring a form label corresponds to the actual form item </td>
</tr>
<tr> 
 <th> Structural Elements </th>
 <td> Visual Review </td>
 <td> This includes headings, lists, navigational items, etc. These are positive features, but should be manually reviewed visually to ensure accuracy. </td>
</tr>
<tr> 
 <th> ARIA </th>
 <td> Ignore </td>
 <td> In general, less is more when it comes to ARIA tags. For this training, we are going to ignore this category. </td>
</tr>
</table>

In addition there are 6 tabs you will above the top:
<table>
<tr>
 <th> Summary </th>
 <td> This is a summary screen of the number of issues in each category </td>
</tr>
<tr>
 <th> Details </th>
 <td> This is a break down of each issue, by category. You should be able to select and unselect each issue, to see only those in a category on the page. Greyed out icons indicate that they are hidden on the page. Click on any of the icons will take you to the item visually on the page. In addition, if you open the 'Code' window, it will take you to the spot in the code. </td>
</tr>
<tr>
 <th> Reference </th>
 <td> Each item will have an icon with the letter 'i' next to it. Clicking on it will take you to the reference tab, which will tell you why the issue matters, how to fix it, and a link to the Standards and Guidelines. </td>
</tr>
<tr>
 <th> Order </th>
 <td> This shows the reading of the page. This is order that a screen reader would read the page. </td>
</tr>
<tr>
 <th> Structure </th>
 <td> This is an overview of the site headings, and navigational menus </td>
</tr>
<tr>
 <th> Contrast </th>
 <td> This is a built in checker, that allows you select any foreground color and any background color on the page to test the color contrast ratio. </td>
</tr>
</table>

### Conducting an automated scan with WAVE
We will follow the decision tree below on the top 5 pages on your site, based on the results of the WebAIM scan. For each of the categories we are going to ask:
1. Is it a true issue?
2. Can I fix it?

For the false positives, you'll want to keep note of those somewhere, so you remember the next time you run an automated scan these can be ignored. We'll talk later why some issues might be false positives.

All of the validated issues you encounter will then fall into one of two groups: 
A. Those that you can fix yourself
b. Those that require you to speak with your web developer

In many cases, you may have issues that are apart of a template. These can include logos, or color choices. You may need to speak with your developer to have these fixed. Luckily in many cases, changing it one place translates to it being fixed on every page of your site. 

```mermaid
---
title: Automated Scan Decision Tree
---
flowchart TD
    ID1{Valid Issue?}
    ID2{Can I fix it?}
    ID1-- Yes --- ID2
    ID1-- No --- RI(Record Issue)
    ID2 -- Yes --- ID3(Fix the issue)
    ID2 -- No --- WD(Send to web Devs)
    
```

### Errors
**1. Go to page and launch plugin**

We are going to start with the home page of [Renzo Gracie Academy](https://renzogracieacademy.com/). We'll then run the WebAIM extension and it will list the issues, and visually place icons next to the issues on the page.

**2. Uncheck all other categories**

The next thing we'll do is go to the Details tab, and uncheck all of the items other than Errors. 

On the left hand pane you'll notice red icons, grouped by the type of error. In this case we have 2 types of errors: Linked Images missing alt text (7x), and Empty from Labels (5x). Important to note, icons that are greyed out indicate they are hidden on the page. This does not necessarily mean they can be ignored. In some cases, they are hidden because they are part of a show/hide menu or collapsible content. 

**3. Review errors to determine validity**

From here we'll need to review these errors and determine which are true errors and which are false positives. In this case, all of these are true errors. 

**4. Divide into items you can fix, and those you need external help**

Next we'll go through the list of actual issues to determine which we can fix on our end. In this case we found that the main logo was part of the template and required us to speak with our web dev. Additionally, the form labels were part of a feedback plug-in which allowed users to rate their user experience. As we don't own the code for that plug-in we needed to speak with the vendor to have those fixed.

The pictures of the instructors however, was content we likely created and as a result were things with-in our control to fix.

### Contrast Errors
**1. Uncheck all issues but contrast errors**

We'll start by cleaning up the page visually. Uncheck all errors category and check the Contrast Errors category so that only these icons appear on the page.

**2. Go to Contrast tab**

From here, we'll click on the contrast tab on the top of the pane (next to structure). All of your issues (in this case there are 12 of them) will appear.

**3. Validate issues**

As before, we can click on the icon to take us to the issue on the page. As you do so you'll see the Foreground and Background colors change to correspond to that issue. 

In some cases you may notice that the foreground and background colors do not match what you see visually. In these cases you want to manually check using the color picker. 

Click on the Color picker for both Foreground and Background and the application will provide you a color dropper which will allow you pick any color on the screen. Sometimes depending on how the application runs, it evaluate the colors before the page is fully loaded. As a result you may get many false positives in this section.

In this case we were able to visually discern all of the issues were true issues. We can use the Lightness meter, to slide the scale to find the Hex Value of either the foreground or background color that would meet standards.

**4. Divide list and fix what you can**

In some cases you may be able to fix these issues, in others it may be tied to a style sheet that you can't access on your own. For this you'll have to talk with your web developer. These issues will show up on all your pages, for example link colors. However, they are one line of code that can be changed that will fix the issue on all your pages.

### Alerts
**1. Check off only the Alerts**

Let's go back to the Details pane (next to Summary) and check off only the Alerts so that those icons are the only ones that are shown.

In this example we see there are several Alerts:
* 1 x Unlabeled form control
* 2 x Skipped heading level
* 1 x Suspicious Link text
* 9 x Redundant link
* 1 x Noscript eleement
* 2 x Very small text
* 3 x Redundant title text

**2. Validate the issues**

In this example we're going to ignore the heading levels for now. Immediately you'll find with the rest of the list there are things that you understand and those you don't. The issue you don't understand you can click the information icon to get more information on that detail. My recommendation would be to put those on a list to speak with your web developer about.

When we examine this list, we found that the 9x Redundant Links were false positives. In this case the info icon told us that redundant link was adjacent links that go the same URL. In this case each of the links brought you to a different instructors page. So we'll make note of those items are false positives somewhere, so the next time we run this review we don't have recheck this item.

**3. Divide list and fix the issues you can**

As with before, there are issues that you can fix, like the small text or the suspicious link text (e.g click here). Then there are others you may require a web developer to assist with like the noscript element, or the unlabeled form control.

### Structural Elements
We're going to skip Features and come back to that. We noticed that there were 2 skipped headings in issues and so we'll look to fix those now.

**1. Check off only Structural Elements**

As before, the first step is to clean up the list so that we are only seeing the structural elements on the page.

**2. Go to Structure tab**

On the top pane you'll click on Structure (next to Contrast). This will show us how it will appear if a screen reader user pulls up a list of headings.

**3. Find headings that should not be headings**

The first thing we'll check for is for items that should not be headings. Think of headings as section titles in an outline. If the item would not have additional information under it, and it looks like they are only using a heading to provide styling to the text- then it probably shouldn't be a heading.

In this case 'Classes are taught by renowned experts with decades of experience in martial arts' should not be heading, and needs to be fixed.

**4. Find skipped headings**

If you scroll down on the WAVE tool bar those heading alerts will still appear (even if you uncheck them in the details pane). We can review the order of headings to make sure that they are in a structural order. By this I mean that a H1 is followed by a H2. At no point should you skip heads, for example a H1 is followed be a H3. In this case it looks like you went from a H2 to a H4.

WAVE picked up 2 of these errors, and we can see these are true errors. Be sure to visually check the others to ensure there aren't additional ones.

In many cases these are things you can fix on your end by adjusting the heading level.

**5. Compare the order of Headings**

As you look at the screen, you may notice (as in this case) the order of headings don't match how they are visually displayed on the screen. So in this case the instructors (Mike Jaramillo, Robson Gracie Jr, Rafael 'Sapo' Natal, etc) are all listed as H3 under 'Our Partners' as a H2. Visually on the screen however, they appear under the H2: 'Instructors at RGA'.

If a screen reader pulls up this list of Headings, it will appear these individuals are Partners If they read the page using their arrow keys it may read in the order it appears on the screen.

This may be due to how the site is coded, and you should speak with your web developer about this issue.

### Order
**1. Go to Order tab**

Next as we are checking structure, we will check the order. Click on the order tab in the top pane (next to reference).

**2. Review reading order**
On the screen and in the WAVE toolbar you'll see numbers with text next to them. This is the reading order that a screen reader will read the page. You can also view this on the page itself. Scroll through the page to check if the reading order is correct, and that the screen reader wont jump around the page.

### Features
**1. Check off only Features**

We're going to return to the Details tab, and check off only Features now. 

**2. Validate items**

These aren't necessarily issues, these are items that WAVE identified as things that appear to be coded correctly but need to be manually validate. 

In this case you'll see a few things:
* 2 x Null or empty alt text. In this case, the coder identified this as decorative on the page, and WAVE is asking you to make the determination if it is actually decorative. The item in question, are images of the companies logo. Whether of not that is decorative is up to you to determine.
* 2 x Form label. In this case it looks like there is a label on the form element next to name and email, and WAVE is asking you to determine that the label text corresponds to the right form field.
* 2 x Language. In this case they have coded the page as English - US, and it's asking you to verify this. 

### ARIA
ARIA are tags that you can add to elements in your code to provide assistive technology additional information. It's best practice to use this only as needed. As this is more advanced we will ignore this section for now.

## Using FAE Checker
Whereas, WAVE divides the issues into Violations, Manual Checks and Passing elements (represented by Errors, Contrast Errors, Alerts, and Features)- FAE divides the information into content type:
* Landmarks
* Headings
* Color/Content
* Images
* Links
* Tables/Layout
* Forms
* ARIA Widgets
* Audio/Video
* Keyboard Support
* Timing/Live Regions
* Site Navigation

Clicking on any of these issues will show you the items in that category that represent Violations, Warnings, Manual Checks and Passing the conformance standard.

This tool is a little more advanced, and written for people with a little more coding experience. For example 'h1 should be in main or banner landmark' refers to HTML5 structure tags, and that the h1 should rest in the <code> &lt;main&gt; </code> or <code> &lt;header&gt;</code> landmark tags.

With this tool you can click on the item, and continue to drill down to the specific issue. It will highlight the item on the page so you can see the issue, as well as provide you written details about what the issue is.

Like using WAVE, we'll follow the same process:
1. Is it a valid issue?
2. Is it something I can fix?

### Exporting FAE
In the tool, at the bottom right, you'll see an option to Export Data. This will allow you to export the results to a .csv file. Important to note, it will not give you the details of the results, just a summary of them. You will still need to run the tool to locate the issue on the page.

## Using Analytics 
Most websites have an analytics tool, which can tell you important information like the top visited sites, if they are visiting on mobile vs desktop, OS systems, etc. Google Analytics is a free tool if your website does not already have an analytics tools associated with it.

For the site we are evaluating here were the top 5 pages:
* ../about/what-is-brazilian-jiu-jitsu-bjj/
* https://renzogracieacademy.com
* ../renzo-gracie/midtown/calendar/
* ../programs/brazilian-jiu-jitstu-bjj/
* ../academies/

You should run the WAVE toolbar, or other automated scanner of your choice on your top 5 sites as a starting point. 

## Deque Axe-Monitor
See our guide on [using Deque Axe Monitor](https://github.com/jkhurdan/A11yTraining/wiki/Using-Deque-Axe-Monitor)





    