> [!WARNING] 
> This page is still being written


## Document Standards
### PDFS

**PDF and WCAG**

Rutgers University requires that all PDFs meet the [WCAG 2.1 AA standards](https://www.w3.org/TR/WCAG21/), which extend the previous WCAG 2.0 standards. While not all criteria will be applicable to every PDF, the standards do cover the majority of functionality commonly within PDFs.

* [The World Wide Web Consortium guide of PDF Techniques for WCAG 2.0](https://www.w3.org/TR/WCAG20-TECHS/pdf)

**PDF/UA**

PDF/UA was created in 2012 to establish a standard for accessibility in PDFs. While it is still used by some sectors as a target and shares some success criteria with WCAG, it is not the same and will not meet all of the requirements for university digital content.

* [A comparison of PDF/UA and WCAG 2.0](https://pdfa.org/infographics-pdfua-and-wcag-2-0/)
* [What’s the Difference Between WCAG, Sec. 508, and PDF/UA standards?](https://www.pubcom.com/blog/standards/wcag-pdf/index.shtml)

**Useful Information**

* [DeQue Quick Reference Guide: Basic PDF Accessibility](https://das.osu.edu/sites/default/files/2023/04/basic-pdf-reference-guide.pdf)
* [Adobe's documentation on PDF accessibility and using Acrobat's accessibility tools](https://helpx.adobe.com/acrobat/using/create-verify-pdf-accessibility.html)

### Microsoft Word, PPT, and Excel
As with PDFs, documents should follow WCAG 2.1 AA standards, as they apply. In addition The Accessible Electronic Documents Community of Practice (AED COP) of the Federal CIO Council has developed guidance for Federal agencies to evaluate digital content for conformance to the [Revised 508 Standards](https://www.access-board.gov/guidelines-and-standards/communications-and-it/about-the-ict-refresh/final-rule/text-of-the-standards-and-guidelines).

Incorporate accessibility up-front, and learn how to create accessible content and test it for conformance to Section 508.

*    [Documents](https://www.section508.gov/create/documents/authoring-guides/)
*    [PDFs](https://www.section508.gov/create/pdfs/authoring-guides/)
*    [Presentations](https://www.section508.gov/create/presentations/authoring-guides/)
*    [Spreadsheets](https://www.section508.gov/create/spreadsheets/authoring-guides/)

## Document Strategy
### Finding your PDFS/Documents
The following is for members of the Rutgers community, that have access to Deque University. This is the preferred method finding all of your documents:

1. Log into  [Deque Axe Monitor](https://it.rutgers.edu/digital-accessibility/deque/)
2. Click on Issues on the top ribbon

 *If you have not run a scan of your site previously,* you will need to hit scan on the top ribbon and start scan first. You can find full instructions on how to do so on our wiki: [Using Deque Axe Monitor](https://github.com/jkhurdan/A11yTraining/wiki/Using-Deque-Axe-Monitor). Once you've finished scanning your site you can proceed to the next step.

3. Make sure the Organization and Project matches the Organization and Project you are looking to review the PDFS for
![image](https://github.com/user-attachments/assets/897f7520-2859-4b52-8e11-71dd682c2b16)

4. In the first field, **URL Contains**, type <code> .pdf </code> . This will search your site for pdf files. You can change this to any document type extension. To find all your PDFs ensure the severity is set to All Issues (to include even those that pass)
5. Click Search
6. In the results area, click the drop down and then Select All. 

![image](https://github.com/user-attachments/assets/ae0c1f06-2432-4aa1-bfa1-6daf884d7d40)

7. Under Actions, click Export (Brief) and then Apply

A CSV file will export to your computer. Open this file.

8. Once you open the CSV file in excel, copy column- URL and paste it into a new sheet. You can click the plus icon on the bottom of the workbook to create a new sheet.

![image](https://github.com/user-attachments/assets/dc189e99-57b0-4774-a50d-e3cc8ff79dec)

9. Select all of the items in Column A, then go to Data in your top ribbon and click on the icon for remove duplicates

![image](https://github.com/user-attachments/assets/9425fb42-12ca-41d6-be55-22dc13a6c9c9)

This will narrow your list to just unique PDFS.

### Site Clone Options
Another way to find all your documents is to clone your site, this can be done by using tools like:
* [HTTrack Website Copier](https://www.httrack.com/page/2/en/index.html)
* [WebCopier for mac](https://download.cnet.com/webcopier/3000-2071_4-10786364.html)


### PDF/Document Filter

In order to be in compliance with the new DOJ ADA Title II regulations, we're recommending the following PDF Filter

```mermaid
flowchart LR
        A(Remove) -->
        B(Reorganize) --> C(Reformat) --> E(((Keep )))
```


The PDF/document filter ask you to:
* Remove
* Reorganize
* Reformat

All those that remain are those that truly should be PDFs.

The strategy more specifically, is going through your documents and:
1. Remove duplicate PDF files or unwanted files
2. Archive PDFs no longer used
3. Should this PDF be a webpage instead?
4. Should this PDF be a web form instead?
5. Did we convert this from another format? Did we need to?

### Checking your PDFS/documents for issues
There are several tools you can use to validate your Documents

PDFs:
* [PDF Validator](https://commonlook.com/accessibility-software/pdf-validator/) - Windows Only
* [Grackle-GO](https://pdfa.org/co-ceo/)- web based

Microsoft Documents:
* [Microsoft Accessibility Checker](https://support.microsoft.com/en-us/office/improve-accessibility-with-the-accessibility-checker-a16f6de0-2f39-4a2b-8bd8-5ad801426c7f)
* [Microsoft Word 2016 Basic Authoring and Testing Guide](https://assets.section508.gov/files/MS%20Word%202016%20Basic%20Authoring%20and%20Testing%20Guide-AED%20COP.docx) (MS Word, March 2019)
* [Microsoft Word 2016 Printable Accessible Testing](https://assets.section508.gov/files/MSWord2016-Printable-Accessiblility-Checklist.docx) (MS Word, June 2019)
* [Microsoft Excel 2016 Basic Authoring and Testing Guide](https://assets.section508.gov/files/MS%20Excel%202016%20Basic%20Authoring%20and%20Testing%20Guide-AED%20COP.docx) (MS Word, March 2019)
* [Microsoft Excel 2016 Printable Accessible Testing Checklist](https://assets.section508.gov/files/MS%20Excel%202016%20Printable%20Accessibility%20Checklist-AED%20COP.doc) (MS Word, March 2019)
* [Microsoft PowerPoint 2016 Authoring and Testing Guide](https://assets.section508.gov/files/MS%20PowerPoint%202016%20Basic%20Authoring%20and%20Testing%20Guide-AED%20COP.docx) (MS Word, March 2019)
* [Microsoft PowerPoint 2016 Testing Checklist](https://assets.section508.gov/files/MS%20PowerPoint%202016%20Printable%20Accessibility%20Checklist-AED%20COP.docx) (MS Word, March 2019)


### Outsourcing vs Remediation of PDFs/Document
