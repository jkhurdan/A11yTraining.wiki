<details>
<summary> Resource Links </summary>
<p> 
<ul>
<li> <a href="https://www.nvaccess.org/get-help/"> NVDA IT Help pages </a> </li>
<li> <a href="https://download.nvaccess.org/documentation/en/userGuide.html"> NDVA User Guide </a> </li>
<li> <a href="https://download.nvaccess.org/documentation/en/userGuide.html#NVDAQuickStartGuide"> NVDA Quick Start </a> </li>
<li> <a href="https://helpx.adobe.com/acrobat/desktop/get-started/preferences-and-settings/keyboard-shortcuts.html"> Adobe Acrobat Keyboard Shortcuts </a> </li>
<li> <a href="https://helpx.adobe.com/reader/desktop/accessibility-features.html"> Adobe Acrobat Accessibility features/settings </a> </li>
<li> <a href="http://dequeuniversity.com/screenreaders/nvda-keyboard-shortcuts#nvda-nvda_shortcut_keys"> Deque University quick guide to NVDA commands </a> </li>
</ul>
</details>

## Screen Reader Ecosystem
<img width="1038" height="457" alt="image" src="https://github.com/user-attachments/assets/92a570fd-1d95-4ff6-b81a-dc9e539c3301" />

## Understanding Blind Users
Blindess is defined legally in the US as having central acuity of 20/200 or less in the better eye, evenwith corrective lenses, or a visual field of 20 degrees or less. It's important to note, that many people who are blind, still have some vision. People who are blind, will typically use a screen reader.  A screen reader converts text, buttons, images and other screen elements into speech or braille. It also allows users to interact with the content on their screen using their keyboard only. There are many reason why and individual might choose not to use a screen reader. Many individuals with low-vision will continue to use what vision they have, which can cause further eye strain. Using a screen reader, can often times be a difficult decision as it comes with the acceptance that you are blind.

There are 3 main levels of screen reader users: 
<table>
    <tbody><tr>
        <th width="150px"> Level </th>
        <th> Description </th>
        <th> Common Commands </th>
    </tr>
    <tr> 
        <td> Level 1: Basic access user (beginnger) </td>
        <td> Basic understanding of how to use the screen reader. May use it only when 'needed'. These individuals may be:
            <ul>
                <li> Newly diagnosed </li>
                <li> Non-Tech Savvy individuals </li>
                <li> Individuals with Low-Vision who avoids using this software </li>
            </ul>
        </td>
        <td> Tab, Arrow Keys, Space, Enter </td>
    </tr>
    <tr> 
        <td> Level 2: Every-day users (intemediate) </td>
        <td> Every-day User, who knows the most commonly used features. They are likely connected with the commission, and has received basic training. These individuals may have/be:
            <ul>
                <li> Connected with a state agency like the Commission for the Blind </li>
                <li> Have gone to a school for the blind </li>
                <li> Utilizes other tools as part of an ecosystem to navigate the world </li>
            </ul>  
        </td>
        <td> Use of a rotator, able to navigate via list of links, headings, landmarks, etc. Often times this persons device is set up for optimal use by a screen reader. </td>
    </tr>
    <tr>
        <td> Level 3: Advanced Users </td>
        <td> Often times this is a highly technical person, who utilizes advanced or developing features of a tool. They are more likely to switch between multiple devices, and types of screen readers. </td>
        <td> May use speech command function, OCR page functions, etc. </td>
    </tr>
</tbody></table>

###  Screen Reader Usage 
Most users on a Windows device, will use both NVDA and JAWS. Those on an iOS or MacOS device will likely be using VoiceOver. Here are few facts to keep in mind:

* According to a 2024 survey by WebAim, "63% of those with disabilities considered their proficiency to be 'Advanced'" [^1]. In order to ensure that every person is able to use an item, we test it based on the least proficent user. When we do usability testing, we will denote however areas that an intermediate or advanced person could utilize, and provide those keyboard commands for reference for a beginner. 
* "71.6% of respondents use more than one desktop/laptop screen reader. 43% use three or more, and 17.4% use four or more different screen readers. VoiceOver users most commonly use additional screen readers[^2]." According to the survey most individusal with disabilities reported JAWS as their primary screen reader, while also reporting they used NVDA most commonly [^2].
* The majority of users will use Chrome with JAWS (24.7%) or NVDA (21.3%) [^3]. As such when we test we use a chrome browser.
* 86.1% reported having a Windows device, with only 9.6% reported having a Mac [^4]. 

[^1]: https://webaim.org/projects/screenreadersurvey10/#proficiency 
[^2]: https://webaim.org/projects/screenreadersurvey10/#used
[^3]: https://webaim.org/projects/screenreadersurvey10/#browsercombos
[^4]: https://webaim.org/projects/screenreadersurvey10/#os



## Settings
### NVDA
Recommended settings:
* NDVA Modifier: CAPS (you can also use Insert, this is more of a preference)
* Keyboard Layout: Laptop (The desktop version requires a numpad) 
* Speech Mode: Talk (Default)
* Do not launch on start up

### Adobe


## Basic Shortcuts

### NVDA

Name | Desktop key | Laptop key | Touch | Description
-- | -- | -- | -- | --
Starts or restarts NVDA | Control+alt+n | Control+alt+n | none | Starts or restarts NVDA from the Desktop, if this Windows shortcut is enabled during NVDA's installation process. This is a Windows specific shortcut and therefore it cannot be reassigned in the input gestures dialog.
Stop speech | Control | control | 2-finger tap | Instantly stops speaking
Pause Speech | shift | shift | none | Instantly pauses speech. Pressing it again will continue speaking where it left off (if pausing is supported by the current synthesizer)
Repeat last spoken information | NVDA+x | NVDA+x | None | Repeats the last information spoken by NVDA. Pressing twice shows it in a browseable window
NVDA Menu | NVDA+n | NVDA+n | 2-finger double-tap | Pops up the NVDA menu to allow you to access preferences, tools, help, etc.
Toggle Input Help Mode | NVDA+1 | NVDA+1 | none | Pressing any key in this mode will report the key, and the description of any NVDA command associated with it
Quit NVDA | NVDA+q | NVDA+q | none | Exits NVDA
Pass next key through | NVDA+f2 | NVDA+f2 | none | Tells NVDA to pass the next key press straight through to the active application - even if it is normally treated as an NVDA key command
Toggle application sleep mode on and off | NVDA+shift+s | NVDA+shift+z | none | sleep mode disables all NVDA commands and speech/braille output for the current application. This is most useful in applications that provide their own speech or screen reading features. Press this command again to disable sleep mode - note that NVDA will only retain the Sleep Mode setting until it is restarted. |



| Name | Desktop key | Laptop key | Description
-- | -- | -- | --
Say all | NVDA+downArrow | NVDA+a | Starts reading from the current position of the system caret, moving it along as it goes
Read current line | NVDA+upArrow | NVDA+l | Reads the line where the system caret is currently situated. Pressing twice spells the line. Pressing three times spells the line using character descriptions.
Read current text selection | NVDA+Shift+upArrow | NVDA+shift+s | Reads any currently selected text
Report text formatting | NVDA+f | NVDA+f | Reports the formatting of the text where the caret is currently situated. Pressing twice shows the information in browse mode
Report language | none | none | Reports text language. Pressing twice shows the information in a window
Report link destination | NVDA+k | NVDA+k | Pressing once speaks the destination URL of the link at the current caret or focus position. Pressing twice shows it in a window for more careful review
Report caret location | NVDA+numpadDelete | NVDA+delete | Reports information about the location of the text or object at the position of system caret. For example, this might include the percentage through the document, the distance from the edge of the page or the exact screen position. Pressing twice may provide further detail.
Next sentence | alt+downArrow | alt+downArrow | Moves the caret to the next sentence and announces it. (only supported in Microsoft Word and Outlook)
Previous sentence | alt+upArrow | alt+upArrow | Moves the caret to the previous sentence and announces it. (only supported in Microsoft Word and Outlook)

When within a table, the following key commands are also available:

| Name | Key | Description |
-- | -- | --
Move to previous column | control+alt+leftArrow | Moves the system caret to the previous column (staying in the same row)
Move to next column | control+alt+rightArrow | Moves the system caret to the next column (staying in the same row)
Move to previous row | control+alt+upArrow | Moves the system caret to the previous row (staying in the same column)
Move to next row | control+alt+downArrow | Moves the system caret to the next row (staying in the same column)
Move to first column | control+alt+home | Moves the system caret to the first column (staying in the same row)
Move to last column | control+alt+end | Moves the system caret to the last column (staying in the same row)
Move to first row | control+alt+pageUp | Moves the system caret to the first row (staying in the same column)
Move to last row | control+alt+pageDown | Moves the system caret to the last row (staying in the same column)
Say all in column | NVDA+control+alt+downArrow | Reads the column vertically from the current cell downwards to the last cell in the column.
Say all in row | NVDA+control+alt+rightArrow | Reads the row horizontally from the current cell rightwards to the last cell in the row.
Read entire column | NVDA+control+alt+upArrow | Reads the current column vertically from top to bottom without moving the system caret.
Read entire row | NVDA+control+alt+leftArrow | Reads the current row horizontally from left to right without moving the system caret. |


### Adobe

## Manual vs Automated Testing