## Functions

<dl>
<dt><a href="#getInputData">getInputData()</a> ⇒ <code>Object</code></dt>
<dd><p>Returns an object containing references to input elements on the page.</p></dd>
<dt><a href="#versionDropdown">versionDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Creates a version dropdown menu in the app UI with custom text labels for certain options.</p></dd>
<dt><a href="#setDropdownOptions">setDropdownOptions(element, values, [texts])</a> ⇒ <code>undefined</code></dt>
<dd><p>Sets the options in a dropdown element based on an array
of values and corresponding text.</p></dd>
<dt><a href="#autoShow">autoShow()</a> ⇒ <code>void</code></dt>
<dd><p>Automatically sets up input fields, checkboxes, stores, and datalists with appropriate functions.</p></dd>
<dt><a href="#showAll">showAll()</a> ⇒ <code>void</code></dt>
<dd><p>Displays all input fields, checkboxes, dropdowns, and other relevant elements to the webpage.</p></dd>
<dt><a href="#wikiCode">wikiCode(element, dest)</a></dt>
<dd><p>Updates a destination element with the sanitized value of a source element's value or content.</p></dd>
<dt><a href="#checkboxWikiCode">checkboxWikiCode(element)</a></dt>
<dd><p>Handles the change event for a checkbox and updates a DOM element's text and page data accordingly.</p></dd>
<dt><a href="#storeData">storeData(element, [key])</a></dt>
<dd><p>Stores the value of a DOM element in the page data object.</p></dd>
<dt><a href="#externalLinks">externalLinks()</a> ⇒ <code>void</code></dt>
<dd><p>Adds target and rel attributes to all external links on the page.</p></dd>
<dt><a href="#openWikiLinksExternally">openWikiLinksExternally()</a> ⇒ <code>void</code></dt>
<dd><p>Update all wiki links on the page to open in a new tab.</p></dd>
<dt><a href="#wikiCodeSimple">wikiCodeSimple(element)</a></dt>
<dd><p>Places a value from an element into an output element. Does not sanitize wikitext. Can also handle one-to-many relationships.</p></dd>
<dt><a href="#addStaticPageData">addStaticPageData(key, value)</a></dt>
<dd><p>Adds static page data to the pageData object. This data is read-only and cannot be changed or deleted.</p></dd>
<dt><a href="#sanitiseString">sanitiseString(input)</a> ⇒ <code>string</code></dt>
<dd><p>Sanitizes a given string by removing all non-link wiki markup, and trimming the result.</p></dd>
<dt><a href="#image">image(element)</a> ⇒ <code>void</code></dt>
<dd><p>Handles a file input change event, sanitizes the filename, and generates wiki code.
Throws an error if the file size is larger than 10MB.</p></dd>
<dt><a href="#toggleSection">toggleSection(sectionName, button, [attributeName])</a></dt>
<dd><p>Toggles the visibility of all elements with a matching <code>data-${attributeName}</code> attribute
based on the given <code>sectionName</code>. If called without arguments, initializes button element <code>data-display${id}</code>
attributes for all buttons with class 'sectionToggle'.</p></dd>
<dt><a href="#researchTeamDropdown">researchTeamDropdown([inputElement])</a> ⇒ <code>void</code></dt>
<dd><p>Generates a dropdown for selecting a research team.</p></dd>
<dt><a href="#researchTeam">researchTeam()</a> ⇒ <code>void</code></dt>
<dd><p>Adds a &quot;researchteam&quot; value to <code>pageData</code>, and displays it on the page.</p>
<p>If no &quot;researchteam&quot; value is given, this function will add a default value based on the &quot;civilized&quot; value in <code>pageData</code>.</p>
<p>Additionally, this function expands some &quot;civilized&quot; specific &quot;researchteam&quot; values, and updates the displayed value on the page.</p></dd>
<dt><a href="#docBy">docBy()</a> ⇒ <code>void</code></dt>
<dd><p>Adds documentation to a page if the documenter is not the same as the discoverer.
If docByExternal is defined, it will call that function instead.</p></dd>
<dt><a href="#displayResearch">displayResearch()</a> ⇒ <code>string</code></dt>
<dd><p>Adjusts the researchteam for display in a sentence.</p></dd>
<dt><a href="#formatName">formatName(documenter)</a> ⇒ <code>string</code></dt>
<dd><p>Formats a name to conform to wiki standards.
Plain name is italicised, while a linked name has no formatting.</p></dd>
<dt><a href="#hideDiscoverer">hideDiscoverer([keepId], [removeId])</a> ⇒ <code>undefined</code></dt>
<dd><p>Hides the discoverer input fields for a set of paired inputs if one input is populated.
If no input IDs are specified, shows all input fields.</p></dd>
<dt><a href="#addInfoBullet">addInfoBullet()</a> ⇒ <code>void</code></dt>
<dd><p>Enables bulletpoint content if more than one sentence.</p></dd>
<dt><a href="#errorMessage">errorMessage(element, [msg])</a> ⇒ <code>void</code></dt>
<dd><p>Displays an error message for a given input element in a table cell.</p></dd>
<dt><a href="#validateCoords">validateCoords([error])</a> ⇒ <code>string</code></dt>
<dd><p>Validates input coordinates in the format &quot;+/-ddd.dd, +/-ddd.dd&quot;. Throws an error message if the input is invalid.</p></dd>
<dt><a href="#hideInput">hideInput(element, [displayValue])</a> ⇒ <code>void</code></dt>
<dd><p>Hides an input cell and its label cell.</p></dd>
<dt><a href="#enPrefix">enPrefix(text, [dest])</a> ⇒ <code>string</code></dt>
<dd><p>Returns the English article &quot;a&quot; or &quot;an&quot; which should be used before a given word.</p></dd>
<dt><a href="#regexMatch">regexMatch(string, regex)</a> ⇒ <code>boolean</code></dt>
<dd><p>Returns true if a string matches a given regular expression.</p></dd>
<dt><a href="#docByResearchteam">docByResearchteam()</a> ⇒ <code>string</code></dt>
<dd><p>Returns documentation text for a discovery page based on the research team that documented it.</p></dd>
<dt><a href="#numberStats">numberStats(element, [decimals], [outputRaw])</a> ⇒ <code>string</code> | <code>Object</code></dt>
<dd><p>This function calculates the sum, average, minimum, and maximum of a set of numbers, and formats the results for display on a web page. If no arguments are provided, the function will automatically find and calculate the numbers for all elements with the <code>numberStats</code> property.</p></dd>
<dt><a href="#numberError">numberError(element, [value], [decimals], [outputRaw])</a> ⇒ <code>string</code> | <code>number</code></dt>
<dd><p>Validates that a given input element contains only numeric characters, and displays an error message if it doesn't.</p></dd>
<dt><a href="#getNumber">getNumber(number, [decimals], [outputRaw])</a> ⇒ <code>string</code> | <code>number</code></dt>
<dd><p>Parses a string containing a number and returns it as a formatted number string or numeric value.</p></dd>
<dt><a href="#datalists">datalists(object)</a></dt>
<dd><p>Creates HTML5 datalists with the provided entries and appends them to the <body> tag.</p></dd>
<dt><a href="#forceDatalist">forceDatalist(element)</a> ⇒ <code>void</code></dt>
<dd><p>Validates the option selected in a datalist element.</p></dd>
<dt><a href="#checkDataIntegrity">checkDataIntegrity([element], [simple])</a> ⇒ <code>string</code></dt>
<dd><p>Checks the integrity of the page data and returns an error message if there's an issue.</p></dd>
<dt><a href="#removeNewlines">removeNewlines(text)</a> ⇒ <code>string</code></dt>
<dd><p>Removes all newlines from a given string.</p></dd>
<dt><a href="#getSelectedText">getSelectedText(section)</a> ⇒ <code>void</code></dt>
<dd><p>Returns the selected text within a given section of the wiki page, after performing some preprocessing to remove unwanted text.</p></dd>
<dt><a href="#enableTextMarking">enableTextMarking()</a> ⇒ <code>void</code></dt>
<dd><p>Enables text marking on the page. If in debug mode, marks all text. Otherwise, marks only text that has errors.</p></dd>
<dt><a href="#preventCopy">preventCopy()</a> ⇒ <code>void</code></dt>
<dd><p>Checks data integrity and displays an error message if data is missing or incorrect</p></dd>
<dt><a href="#assignDefaultValue">assignDefaultValue(element, [value])</a> ⇒ <code>void</code></dt>
<dd><p>Assigns a default value to an element if it is empty</p></dd>
<dt><a href="#removeSection">removeSection(array)</a> ⇒ <code>void</code></dt>
<dd><p>Removes all sections in a given array</p></dd>
<dt><a href="#removeSpecificSection">removeSpecificSection(sectionName, [attribute])</a> ⇒ <code>void</code></dt>
<dd><p>Removes a specific section based on its name and an attribute</p></dd>
<dt><a href="#hideOrgName">hideOrgName()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the original name in wikicode if not provided</p></dd>
<dt><a href="#getChildIndex">getChildIndex(array, data)</a> ⇒ <code>number</code></dt>
<dd><p>Returns the next available child index of an array of objects, based on a given property.</p></dd>
<dt><a href="#sortObj">sortObj(obj, [number])</a> ⇒ <code>Object</code></dt>
<dd><p>Sorts an object alphabetically by keys.</p></dd>
<dt><a href="#extractNumber">extractNumber(string)</a> ⇒ <code>string</code></dt>
<dd><p>Returns a number containing all the integers in a given string.
This function only works for integers.
If there are no integers, returns an empty string.</p></dd>
<dt><a href="#oddEven">oddEven(number)</a> ⇒ <code>string</code></dt>
<dd><p>Returns a string indicating whether a given number is even or odd.</p></dd>
<dt><a href="#loadHTML">loadHTML(html, [varObj], [funcArray])</a> ⇒ <code>string</code> | <code>Document</code></dt>
<dd><p>Replace specified variables in a HTML string, and add eventListeners to the resulting DOM.</p></dd>
</dl>

<a name="getInputData"></a>

## getInputData() ⇒ <code>Object</code>
<p>Returns an object containing references to input elements on the page.</p>

**Kind**: global function  
**Returns**: <code>Object</code> - <p>An object with properties &quot;inputs&quot;, &quot;checkboxes&quot;, &quot;stores&quot;, &quot;defaults&quot;, &quot;simple&quot;, and &quot;lists&quot;, each containing an array of relevant input elements.</p>  
<a name="versionDropdown"></a>

## versionDropdown() ⇒ <code>void</code>
<p>Creates a version dropdown menu in the app UI with custom text labels for certain options.</p>

**Kind**: global function  
<a name="setDropdownOptions"></a>

## setDropdownOptions(element, values, [texts]) ⇒ <code>undefined</code>
<p>Sets the options in a dropdown element based on an array
of values and corresponding text.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | <p>The dropdown element to update.</p> |
| values | <code>Array</code> |  | <p>An array of values to use for each option.</p> |
| [texts] | <code>Array</code> | <code>values</code> | <p>An optional array of text to use for each option. If no text is provided, the value will be used instead.</p> |

<a name="autoShow"></a>

## autoShow() ⇒ <code>void</code>
<p>Automatically sets up input fields, checkboxes, stores, and datalists with appropriate functions.</p>

**Kind**: global function  
**Returns**: <code>void</code> - <p>Nothing is returned by this function.</p>  
<a name="showAll"></a>

## showAll() ⇒ <code>void</code>
<p>Displays all input fields, checkboxes, dropdowns, and other relevant elements to the webpage.</p>

**Kind**: global function  
<a name="wikiCode"></a>

## wikiCode(element, dest)
<p>Updates a destination element with the sanitized value of a source element's value or content.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Object</code> | <p>The source element to retrieve value or content from.</p> |
| dest | <code>string</code> | <p>The ID of the destination element(s) to update, specified in a data attribute on the source element.</p> |

<a name="checkboxWikiCode"></a>

## checkboxWikiCode(element)
<p>Handles the change event for a checkbox and updates a DOM element's text and page data accordingly.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Object</code> | <p>The checkbox element that triggered the event.</p> |

<a name="storeData"></a>

## storeData(element, [key])
<p>Stores the value of a DOM element in the page data object.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>Object</code> |  | <p>The DOM element whose value will be stored.</p> |
| [key] | <code>string</code> | <code>&quot;element.dataset.destNoauto&quot;</code> | <p>The key under which the value will be stored in the page data object. Defaults to the value of the element's <code>dest-noauto</code> attribute.</p> |

<a name="externalLinks"></a>

## externalLinks() ⇒ <code>void</code>
<p>Adds target and rel attributes to all external links on the page.</p>

**Kind**: global function  
<a name="openWikiLinksExternally"></a>

## openWikiLinksExternally() ⇒ <code>void</code>
<p>Update all wiki links on the page to open in a new tab.</p>

**Kind**: global function  
<a name="wikiCodeSimple"></a>

## wikiCodeSimple(element)
<p>Places a value from an element into an output element. Does not sanitize wikitext. Can also handle one-to-many relationships.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The input element to source the value from.</p> |

<a name="addStaticPageData"></a>

## addStaticPageData(key, value)
<p>Adds static page data to the pageData object. This data is read-only and cannot be changed or deleted.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | <p>The key of the data to add.</p> |
| value | <code>\*</code> | <p>The value of the data to add.</p> |

<a name="sanitiseString"></a>

## sanitiseString(input) ⇒ <code>string</code>
<p>Sanitizes a given string by removing all non-link wiki markup, and trimming the result.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The sanitized string with all non-link wiki markup removed.</p>  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>string</code> | <p>The string to sanitize. Must contain only wiki links, templates, and external links in wiki markup.</p> |

**Example**  
```js
// returns "this [[is]] a test [[with some extra markup mixed in]]crazy[http://test-link.com]link[http://another-link.net]abc[[d]]efghijklmnopqrstuv^w_x[[yz[http://nested-link.com]"
const inputString = "this [[is]] a {test} [[with] some {extra} {markup} {mixed [in}]}]crazy[http://test-link.com]link[http://another-link.net][a][b][c][[d]]e{f}g{hi}jkl[m]nop[qrs]t[u]v^w_x[[y]z{[http://nested-link.com]}";
const outputString = sanitiseString(inputString);
```

* [sanitiseString(input)](#sanitiseString) ⇒ <code>string</code>
    * [~removeSpecificMarkup(string, markup)](#sanitiseString..removeSpecificMarkup) ⇒ <code>string</code>
    * [~skipFirst(string, char)](#sanitiseString..skipFirst) ⇒ <code>string</code>

<a name="sanitiseString..removeSpecificMarkup"></a>

### sanitiseString~removeSpecificMarkup(string, markup) ⇒ <code>string</code>
<p>Removes all instances of a specific wiki markup character from a given string.</p>

**Kind**: inner method of [<code>sanitiseString</code>](#sanitiseString)  
**Returns**: <code>string</code> - <p>The string with all instances of the markup character removed.</p>  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | <p>The string to remove markup from.</p> |
| markup | <code>string</code> | <p>The wiki markup character to remove.</p> |

<a name="sanitiseString..skipFirst"></a>

### sanitiseString~skipFirst(string, char) ⇒ <code>string</code>
<p>Removes the first occurrence of a given character in every occurrence of a double-wiki-markup-separated string.</p>

**Kind**: inner method of [<code>sanitiseString</code>](#sanitiseString)  
**Returns**: <code>string</code> - <p>The modified string with the character removed.</p>  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | <p>The string to modify.</p> |
| char | <code>string</code> | <p>The character to remove.</p> |

<a name="image"></a>

## image(element) ⇒ <code>void</code>
<p>Handles a file input change event, sanitizes the filename, and generates wiki code.
Throws an error if the file size is larger than 10MB.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | <p>The file input element to process.</p> |

<a name="toggleSection"></a>

## toggleSection(sectionName, button, [attributeName])
<p>Toggles the visibility of all elements with a matching <code>data-${attributeName}</code> attribute
based on the given <code>sectionName</code>. If called without arguments, initializes button element <code>data-display${id}</code>
attributes for all buttons with class 'sectionToggle'.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| sectionName | <code>string</code> |  | <p>The value of the <code>data-${attributeName}</code> attribute to match.</p> |
| button | <code>HTMLElement</code> |  | <p>The button element that triggered the toggle action.</p> |
| [attributeName] | <code>string</code> | <code>&quot;&#x27;section&#x27;&quot;</code> | <p>The name of the data attribute to match against.</p> |

<a name="researchTeamDropdown"></a>

## researchTeamDropdown([inputElement]) ⇒ <code>void</code>
<p>Generates a dropdown for selecting a research team.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [inputElement] | <code>HTMLInputElement</code> | <code>globalElements.input.researchTeam</code> | <p>The input element to generate the dropdown for.</p> |

<a name="researchTeam"></a>

## researchTeam() ⇒ <code>void</code>
<p>Adds a &quot;researchteam&quot; value to <code>pageData</code>, and displays it on the page.</p>
<p>If no &quot;researchteam&quot; value is given, this function will add a default value based on the &quot;civilized&quot; value in <code>pageData</code>.</p>
<p>Additionally, this function expands some &quot;civilized&quot; specific &quot;researchteam&quot; values, and updates the displayed value on the page.</p>

**Kind**: global function  
<a name="docBy"></a>

## docBy() ⇒ <code>void</code>
<p>Adds documentation to a page if the documenter is not the same as the discoverer.
If docByExternal is defined, it will call that function instead.</p>

**Kind**: global function  
<a name="displayResearch"></a>

## displayResearch() ⇒ <code>string</code>
<p>Adjusts the researchteam for display in a sentence.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Returns a string that describes the research team</p>  
<a name="formatName"></a>

## formatName(documenter) ⇒ <code>string</code>
<p>Formats a name to conform to wiki standards.
Plain name is italicised, while a linked name has no formatting.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>The formatted name.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| documenter | <code>string</code> | <p>The name to be formatted.</p> |

<a name="hideDiscoverer"></a>

## hideDiscoverer([keepId], [removeId]) ⇒ <code>undefined</code>
<p>Hides the discoverer input fields for a set of paired inputs if one input is populated.
If no input IDs are specified, shows all input fields.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| [keepId] | <code>string</code> | <p>ID of paired input to keep visible.</p> |
| [removeId] | <code>string</code> | <p>ID of paired input to hide.</p> |

<a name="addInfoBullet"></a>

## addInfoBullet() ⇒ <code>void</code>
<p>Enables bulletpoint content if more than one sentence.</p>

**Kind**: global function  
<a name="errorMessage"></a>

## errorMessage(element, [msg]) ⇒ <code>void</code>
<p>Displays an error message for a given input element in a table cell.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | <p>The input element for which to display the error.</p> |
| [msg] | <code>string</code> \| <code>null</code> | <code>null</code> | <p>The error message to display. If null, any existing error message is removed.</p> |

<a name="validateCoords"></a>

## validateCoords([error]) ⇒ <code>string</code>
<p>Validates input coordinates in the format &quot;+/-ddd.dd, +/-ddd.dd&quot;. Throws an error message if the input is invalid.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>Returns &quot;error&quot; if the input is invalid, otherwise returns undefined.</li>
</ul>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [error] | <code>Boolean</code> | <code>true</code> | <p>Whether to display an error message if the input is invalid. Defaults to true.</p> |

**Example**  
```js
// The following input would be considered invalid: "12.34, 56.78"
validateCoords();
```
<a name="hideInput"></a>

## hideInput(element, [displayValue]) ⇒ <code>void</code>
<p>Hides an input cell and its label cell.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | <p>The input element to be hidden.</p> |
| [displayValue] | <code>string</code> | <code>null</code> | <p>The CSS display value to apply to the input and label cells. Defaults to an empty string if not specified.</p> |

<a name="enPrefix"></a>

## enPrefix(text, [dest]) ⇒ <code>string</code>
<p>Returns the English article &quot;a&quot; or &quot;an&quot; which should be used before a given word.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The article to use before <code>text</code>.</p>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| text | <code>string</code> |  | <p>The word to prefix with an article.</p> |
| [dest] | <code>string</code> | <code>null</code> | <p>The destination to write the output to using <code>wikiCode()</code>. Optional.</p> |

<a name="regexMatch"></a>

## regexMatch(string, regex) ⇒ <code>boolean</code>
<p>Returns true if a string matches a given regular expression.</p>

**Kind**: global function  
**Returns**: <code>boolean</code> - <ul>
<li>True if the string matches the regex, false otherwise.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | <p>The string to match.</p> |
| regex | <code>RegExp</code> | <p>The regular expression to match against.</p> |

<a name="docByResearchteam"></a>

## docByResearchteam() ⇒ <code>string</code>
<p>Returns documentation text for a discovery page based on the research team that documented it.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>The documentation text, including the research team name if it matches the expected abbreviation.</li>
</ul>  
<a name="numberStats"></a>

## numberStats(element, [decimals], [outputRaw]) ⇒ <code>string</code> \| <code>Object</code>
<p>This function calculates the sum, average, minimum, and maximum of a set of numbers, and formats the results for display on a web page. If no arguments are provided, the function will automatically find and calculate the numbers for all elements with the <code>numberStats</code> property.</p>

**Kind**: global function  
**Returns**: <code>string</code> \| <code>Object</code> - <p>The formatted statistics string (and optionally, the raw calculation values).</p>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> | <code></code> | <p>The HTML element to calculate statistics for.</p> |
| [decimals] | <code>number</code> | <code></code> | <p>The number of decimal places to use in formatted results. If <code>null</code>, the function will use the default number of decimal places.</p> |
| [outputRaw] | <code>boolean</code> | <code>false</code> | <p>Whether to output the raw calculation values along with the formatted results. If <code>true</code>, the function will return an object with <code>formatted</code> and <code>raw</code> properties; if <code>false</code>, it will return only the formatted string.</p> |

<a name="numberError"></a>

## numberError(element, [value], [decimals], [outputRaw]) ⇒ <code>string</code> \| <code>number</code>
<p>Validates that a given input element contains only numeric characters, and displays an error message if it doesn't.</p>

**Kind**: global function  
**Returns**: <code>string</code> \| <code>number</code> - <ul>
<li>The input value, parsed as a number (if valid) or an empty string (if not valid).</li>
</ul>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>Element</code> |  | <p>The input element to validate.</p> |
| [value] | <code>string</code> | <code>&quot;element.value&quot;</code> | <p>The value to validate (defaults to the value of the input element).</p> |
| [decimals] | <code>number</code> | <code></code> | <p>The number of decimal places to use when formatting the input value (if outputRaw is false).</p> |
| [outputRaw] | <code>boolean</code> | <code>false</code> | <p>If true, returns the raw input value without formatting.</p> |

<a name="getNumber"></a>

## getNumber(number, [decimals], [outputRaw]) ⇒ <code>string</code> \| <code>number</code>
<p>Parses a string containing a number and returns it as a formatted number string or numeric value.</p>

**Kind**: global function  
**Returns**: <code>string</code> \| <code>number</code> - <ul>
<li>The parsed number, formatted with commas and the specified number of decimal places (if decimals is non-null), or the raw parsed value (if outputRaw is true).</li>
</ul>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| number | <code>string</code> |  | <p>The string to parse as a number.</p> |
| [decimals] | <code>number</code> | <code></code> | <p>The number of decimal places to use when formatting the output value.</p> |
| [outputRaw] | <code>boolean</code> | <code>false</code> | <p>If true, returns the raw parsed value without formatting.</p> |

<a name="datalists"></a>

## datalists(object)
<p>Creates HTML5 datalists with the provided entries and appends them to the <body> tag.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | <p>An object containing datalist IDs as keys with an array of entries as values.</p> |

**Example**  
```js
// Creates a datalist with ID datalist1 and two entries, "entry1" and "entry2"
datalists({datalist1: ["entry1", "entry2"]});
```
<a name="forceDatalist"></a>

## forceDatalist(element) ⇒ <code>void</code>
<p>Validates the option selected in a datalist element.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | <p>The input element with the datalist.</p> |

<a name="checkDataIntegrity"></a>

## checkDataIntegrity([element], [simple]) ⇒ <code>string</code>
<p>Checks the integrity of the page data and returns an error message if there's an issue.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>A string with an error message if a data integrity issue was found, or an empty string otherwise.</p>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [element] | <code>HTMLElement</code> | <code></code> | <p>The HTML element related to the data check.</p> |
| [simple] | <code>boolean</code> | <code>false</code> | <p>Indicates whether to perform a simple data check.</p> |

<a name="removeNewlines"></a>

## removeNewlines(text) ⇒ <code>string</code>
<p>Removes all newlines from a given string.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>A modified string with all newlines replaced by empty spaces.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>string</code> | <p>The text string to remove newlines from.</p> |

<a name="getSelectedText"></a>

## getSelectedText(section) ⇒ <code>void</code>
<p>Returns the selected text within a given section of the wiki page, after performing some preprocessing to remove unwanted text.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| section | <code>HTMLElement</code> | <p>The HTML element representing the section to search for selected text.</p> |

<a name="enableTextMarking"></a>

## enableTextMarking() ⇒ <code>void</code>
<p>Enables text marking on the page. If in debug mode, marks all text. Otherwise, marks only text that has errors.</p>

**Kind**: global function  
<a name="preventCopy"></a>

## preventCopy() ⇒ <code>void</code>
<p>Checks data integrity and displays an error message if data is missing or incorrect</p>

**Kind**: global function  
<a name="assignDefaultValue"></a>

## assignDefaultValue(element, [value]) ⇒ <code>void</code>
<p>Assigns a default value to an element if it is empty</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | <p>The element to assign a default value to</p> |
| [value] | <code>string</code> | <code>&quot;element.dataset.default&quot;</code> | <p>The default value to assign (if no value is provided, the element's &quot;data-default&quot; attribute will be used)</p> |

<a name="removeSection"></a>

## removeSection(array) ⇒ <code>void</code>
<p>Removes all sections in a given array</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>Array.&lt;HTMLElement&gt;</code> | <p>The array of elements to remove</p> |

<a name="removeSpecificSection"></a>

## removeSpecificSection(sectionName, [attribute]) ⇒ <code>void</code>
<p>Removes a specific section based on its name and an attribute</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| sectionName | <code>string</code> |  | <p>The name of the section to remove</p> |
| [attribute] | <code>string</code> | <code>&quot;&#x27;section&#x27;&quot;</code> | <p>The data-attribute to search for (defaults to &quot;section&quot;)</p> |

<a name="hideOrgName"></a>

## hideOrgName() ⇒ <code>void</code>
<p>Hides the original name in wikicode if not provided</p>

**Kind**: global function  
<a name="getChildIndex"></a>

## getChildIndex(array, data) ⇒ <code>number</code>
<p>Returns the next available child index of an array of objects, based on a given property.</p>

**Kind**: global function  
**Returns**: <code>number</code> - <ul>
<li>The next available child index.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| array | <code>Array</code> | <p>The array of objects to check.</p> |
| data | <code>string</code> | <p>The path to the property to check for an index, in dot notation (e.g. 'dataset.planet').</p> |

<a name="sortObj"></a>

## sortObj(obj, [number]) ⇒ <code>Object</code>
<p>Sorts an object alphabetically by keys.</p>

**Kind**: global function  
**Returns**: <code>Object</code> - <ul>
<li>A new object with the same key-value pairs as the input object, but with the keys sorted alphabetically.</li>
</ul>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| obj | <code>Object</code> |  | <p>The object to be sorted.</p> |
| [number] | <code>boolean</code> | <code>false</code> | <p>A flag indicating whether numbers should be sorted correctly (i.e. by numerical value) or not (i.e. by string value). Default is false.</p> |

<a name="extractNumber"></a>

## extractNumber(string) ⇒ <code>string</code>
<p>Returns a number containing all the integers in a given string.
This function only works for integers.
If there are no integers, returns an empty string.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>A number containing all the integers in the input string. Returns an empty string if no integers were found.</p>  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | <p>The string to extract integers from.</p> |

<a name="oddEven"></a>

## oddEven(number) ⇒ <code>string</code>
<p>Returns a string indicating whether a given number is even or odd.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>A string indicating whether the number is 'even' or 'odd'</p>  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>number</code> | <p>The number to check.</p> |

<a name="loadHTML"></a>

## loadHTML(html, [varObj], [funcArray]) ⇒ <code>string</code> \| <code>Document</code>
<p>Replace specified variables in a HTML string, and add eventListeners to the resulting DOM.</p>

**Kind**: global function  
**Returns**: <code>string</code> \| <code>Document</code> - <ul>
<li>A string of the edited HTML or a dom with attached eventListeners, depending on the input arguments.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| html | <code>string</code> | <p>The string of HTML to be edited.</p> |
| [varObj] | <code>Object</code> | <p>An object containing key-value pairs to replace in the loaded HTML.</p> |
| [funcArray] | <code>Object</code> | <p>An ElementFunctions array containing event listeners to put in the loaded HTML.</p> |
