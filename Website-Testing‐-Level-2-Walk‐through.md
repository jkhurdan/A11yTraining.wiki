> [!WARNING]
> The walk-through below, represents the minimum level of testing, and may not represent the full scope of accessibility issues

## Automated testing
Please see our full write up on [Testing with WAVE by WebAIM](https://github.com/jkhurdan/A11yTraining/wiki/Web-Audits-(Level-2)#testing-with-wave-by-webaim)

## Manual testing (for Blind Users)
<p> There are 3 levels of screen reader users we've outline below, which is based on user skill level. For something to be considered accessible, a tool needs to be able to be used with just basic knowledge of a screen reader. As such, at this stage, we will only be testing at a Level 1: Basic Access User. 

See our page on [Levels of Screen Reader Users](https://github.com/jkhurdan/A11yTraining/wiki/How-to-use-a-Screen%E2%80%90Reader#levels-of-screen-reader-users)

### Basic Commands 
The following takes into account you using the Caps Lock key as your identifier for NVDA, if you didn't select this option at the start-up screen, use Insert instead. For VoiceOver Alt + Command Key as your VO identifier.

<table>
    <tr>
        <th> Description </th>
        <th> NVDA Commands  </th>
        <th> VoiceOver Commands </th>
    </tr>
    <tr> 
        <td> Stop Speech </td>
        <td> Control </td>
        <td> Control </td>
    </tr>
    <tr>
        <td> Pause Speech </td>
        <td> Shift </td>
        <td>  Control </td>
    </tr>
    <tr>
        <td> Quit NVDA/VO </td>
        <td> Caps Lock + Q </td>
        <td> VO +F5 </td>
    </tr>
    <tr> 
        <td> Read All</td>
        <td> Caps Lock + Down Arrow (Desktop Layout) 
            <br> Caps Lock + A (Laptop Layout) </td>
        <td> VO + A </td>
    </tr>
    <tr>
        <td> Read Next/Previous item/line </td>
        <td> Up and Down Arrow Keys </td>
        <td> VO + Right/Left Arrow </td>
    </tr>
    <tr>
        <td> Read next clickable item </td>
        <td> Tab 
            <br> Shift + Tab (Previous item)
        </td>
        <td> Tab
<br> Shift + Tab (Previous item) </td>
    </tr>
    <tr>
        <td> Activate button or link </td>
        <td> Enter </td>
        <td> Enter </td>
    </tr>

</table>

### Forms and Interactive Content 
<table>
    <tr>
        <th> Description </th>
        <th> NVDA Commands  </th>
        <th> VoiceOver Commands </th>
    </tr>
    <tr> 
        <td> Navigation Checkboxes </td>
        <td> Down Arrow or X </td>
        <td> VO + Down Arrow </td>
    </tr>
    <tr> 
        <td> Select or Deselect Checkboxes </td>
        <td> Space bar </td>
        <td> Space bar </td>
    </tr>
    <tr> 
        <td> Navigate Radio Button (also Selects it) </td>
        <td> Down Arrow </td>
        <td> VO + Down Arrow </td>
    </tr>
    <tr> 
        <td> Select Radio button </td>
        <td>  Because you can only select one option as you press your down arrow it will automatically select the next option. You can use the up/down arrows to select your answer, and then press tab to move to next question or submit option. </td>
        <td> Same as NVDA </td>
    </tr>
    <tr> 
        <td> Open Combo-Boxes/Drop downs </td>
        <td>  Alt + Down Arrow </td>
        <td> Listen for VO prompt </td>
    </tr>
    <tr> 
        <td> Browses/select Options </td>
        <td>  Down arrow <br> For single select, press tab after selection, for multi-select see below. </td>
        <td> Down arrow
<br> For single select, press tab after selection, for multi-select see below </td>
    </tr>
    <tr> 
        <td> Select multiple options </td>
        <td>  Shift plus Up/Down arrow </td>
        <td>  Shift plus Up/Down arrow  </td>
    </tr>
    <tr> 
        <td> Focus Mode </td>
        <td>  Insert + Space bar <br> Focus mode is designed to narrow the focus to just the form controls opposed to standard browsing controls. </td>
        <td> n/a </td>
    </tr>
    
</table>

### Instructions
1. Once you've launched your page, use your Up and Down arrows to read through the content. Make notes on the following:
>  * How easy is it to navigate through the site?
>  * Is there a skip navigation button
>  * Are there items that are not read Correctly, i.e images
>  * Did it read in the correct order that you anticipated?
>  * Did you reach a point in the page you couldn't move past (aka a keyboard trap)?

2. Use your up/down and tab key to see if you can interact with any interactive items (like image sliders)
3. Use your up/down and tab key to see if you can easy get to and do any actionable item (like log-ins, subscribe, donate, etc)
4. Find any forms and use the commands above to see if the forms are reading correctly
5. Purposefully make mistakes in the form to ensure that the error messages are read correctly
6. Review the form to ensure the user can review the options they have selected before hitting submit

## Manual Testing for Low Vision
1. Increase the webpage by 400% in your browser:
* Is the menu still accessible?
* Is all of the content still reable?
* Did the text reflow correctly?

2. Using WAVE, are there any contrast issues?

## Manual Testing for d/Deaf and Hard of Hearing
1. Are there any Video/Audio content, and if so does it have correct captions?

## Manual Testing for Cognitive disabilities

## Not included in this testing

