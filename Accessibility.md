## Screen Readers
On Windows, [Narrator](https://support.microsoft.com/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1) is included by default. [JAWS](https://webaim.org/articles/jaws/) and [NVDA](https://www.nvaccess.org/about-nvda/) can also be installed on Windows. On macOS and iOS, [VoiceOver](https://support.apple.com/guide/voiceover/welcome/10) is installed by default.

## Contrast Checkers
### Palette Generation Tools:
[Adobe Color](https://color.adobe.com/create/color-accessibility), an interactive tool for testing color combinations

[Color Safe](http://colorsafe.co/), a tool for generating text colors based on a selected background color

### Compliance Checkers:
#### Browser Extensions:
[Edge: WCAG Color contrast checker](https://microsoftedge.microsoft.com/addons/detail/wcag-color-contrast-check/idahaggnlnekelhgplklhfpchbfdmkjp)

[Firefox: WCAG Contrast checker](https://addons.mozilla.org/firefox/addon/wcag-contrast-checker/)

[Chrome: Colour Contrast Checker](https://chrome.google.com/webstore/detail/colour-contrast-checker/nmmjeclfkgjdomacpcflgdkgpphpmnfe)

#### Applications:
[Colour Contrast Analyser (CCA)](https://www.tpgi.com/color-contrast-checker/)

<label for="radioTooltip1">Radio Button Option 1:</label>
<input aria-describedby="tooltipDescription1" id="radioTooltip1" type="radio" />
<label for="radioTooltip2">Radio Button Option 2:</label>
<input aria-describedby="tooltipDescription1" id="radioTooltip2" type="radio" />
<div role="tooltip" id="tooltipDescription1">
  <p>Password Rules:</p>
  <ul>
    <li>Minimum of 8 characters</li>
    <li>
      Include at least one lowercase letter, one uppercase letter, one number
      and one special character
    </li>
    <li>Unique to this website</li>
  </ul>
</div>

<style>
  [role="tooltip"] {
  visibility: hidden;
  position: absolute;
  top: 2rem;
  left: 2rem;
  background: black;
  color: white;
  padding: 0.5rem;
  border-radius: 0.25rem;
  /* Give some time before hiding so mouse can exit the input
  and enter the tooltip */
  transition: visibility 0.5s;
}
[aria-describedby]:hover,
[aria-describedby]:focus {
  position: relative;
}
[aria-describedby]:hover + [role="tooltip"],
[aria-describedby]:focus + [role="tooltip"],
[role="tooltip"]:hover,
[role="tooltip"]:focus {
  visibility: visible;
}
</style>