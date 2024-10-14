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


## Automated Testing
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

### Overview of WAVE by WebAIM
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

#### Errors
We are going to start with the home page of [Renzo Gracie Academy](https://renzogracieacademy.com/). We'll then run the WebAIM extension and it will list the issues, and visually place icons next to the issues on the page.

The next thing we'll do is go to the Details tab, and uncheck all of the items other than Errors. 


    