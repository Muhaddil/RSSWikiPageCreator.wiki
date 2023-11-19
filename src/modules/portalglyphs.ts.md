## Functions

<dl>
<dt><a href="#addPortalGlyphButtons">addPortalGlyphButtons(element, glyphInputBindId)</a> ⇒ <code>void</code></dt>
<dd><p>Adds portal glyph buttons to a specified element.</p></dd>
<dt><a href="#glyphOnClick">glyphOnClick(button)</a> ⇒ <code>void</code></dt>
<dd><p>Handles the onclick event of a glyph button.</p></dd>
<dt><a href="#displayGlyphs">displayGlyphs()</a> ⇒ <code>void</code></dt>
<dd><p>Displays the portal glyphs based on the user's input, and also updates the wiki code and glyph region on the page.</p></dd>
<dt><a href="#deleteCharacter">deleteCharacter(button)</a> ⇒ <code>void</code></dt>
<dd><p>Removes the last character from a given input field, updates the value of the field, and executes <code>triggerEvent</code> with the updated input field.</p></dd>
<dt><a href="#glyphInputOnChange">glyphInputOnChange(input)</a> ⇒ <code>void</code></dt>
<dd><p>This function handles the <code>oninput</code> event for the input field for glyph values.</p></dd>
<dt><a href="#validateGlyphInput">validateGlyphInput(glyphString)</a> ⇒ <code>string</code></dt>
<dd><p>This function validates a string of portal glyphs by filtering out invalid characters and truncating the result to 12 characters or less.</p></dd>
<dt><a href="#validateGlyphs">validateGlyphs(glyphs)</a> ⇒ <code>Object</code> | <code>string</code></dt>
<dd><p>This function validates a string of glyphs and returns the region object.</p></dd>
<dt><a href="#glyphRegion">glyphRegion(glyphs)</a> ⇒ <code>string</code></dt>
<dd><p>Validates whether a set of glyphs is a valid region and outputs the corresponding Wiki code for it.</p></dd>
<dt><a href="#glyphError">glyphError(region, glyphElement)</a> ⇒ <code>void</code></dt>
<dd><p>Displays an error message for a glyph element with an optional invalid region message.</p></dd>
<dt><a href="#glyphs2Coords">glyphs2Coords(glyphs)</a> ⇒ <code>string</code></dt>
<dd><p>Converts a glyph string to coordinates.</p></dd>
</dl>

<a name="addPortalGlyphButtons"></a>

## addPortalGlyphButtons(element, glyphInputBindId) ⇒ <code>void</code>
<p>Adds portal glyph buttons to a specified element.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The element to which the buttons should be added.</p> |
| glyphInputBindId | <code>string</code> | <p>The input binding ID for the glyph press function.</p> |

<a name="glyphOnClick"></a>

## glyphOnClick(button) ⇒ <code>void</code>
<p>Handles the onclick event of a glyph button.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| button | <code>HTMLButtonElement</code> | <p>The button that was clicked</p> |

<a name="displayGlyphs"></a>

## displayGlyphs() ⇒ <code>void</code>
<p>Displays the portal glyphs based on the user's input, and also updates the wiki code and glyph region on the page.</p>

**Kind**: global function  
<a name="deleteCharacter"></a>

## deleteCharacter(button) ⇒ <code>void</code>
<p>Removes the last character from a given input field, updates the value of the field, and executes <code>triggerEvent</code> with the updated input field.</p>

**Kind**: global function  
**Returns**: <code>void</code> - <ul>
<li>This function does not return a value.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| button | <code>HTMLElement</code> | <p>The button element clicked to invoke this function.</p> |

<a name="glyphInputOnChange"></a>

## glyphInputOnChange(input) ⇒ <code>void</code>
<p>This function handles the <code>oninput</code> event for the input field for glyph values.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLInputElement</code> | <p>The input field element for glyph values</p> |

<a name="validateGlyphInput"></a>

## validateGlyphInput(glyphString) ⇒ <code>string</code>
<p>This function validates a string of portal glyphs by filtering out invalid characters and truncating the result to 12 characters or less.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The validated string of portal glyphs</p>  

| Param | Type | Description |
| --- | --- | --- |
| glyphString | <code>string</code> | <p>The string of portal glyphs to validate</p> |

<a name="validateGlyphs"></a>

## validateGlyphs(glyphs) ⇒ <code>Object</code> \| <code>string</code>
<p>This function validates a string of glyphs and returns the region object.</p>

**Kind**: global function  
**Returns**: <code>Object</code> \| <code>string</code> - <ul>
<li>The region object or an empty string if the input does not contain 12 glyphs</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| glyphs | <code>string</code> | <p>The string of glyphs to validate</p> |

<a name="glyphRegion"></a>

## glyphRegion(glyphs) ⇒ <code>string</code>
<p>Validates whether a set of glyphs is a valid region and outputs the corresponding Wiki code for it.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The corresponding Wiki code for the valid region, or an empty string if the region is invalid.</p>  

| Param | Type | Description |
| --- | --- | --- |
| glyphs | <code>Array.&lt;string&gt;</code> | <p>An array of Portal Glyph strings.</p> |

<a name="glyphError"></a>

## glyphError(region, glyphElement) ⇒ <code>void</code>
<p>Displays an error message for a glyph element with an optional invalid region message.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| region | <code>string</code> | <p>The region to validate. If undefined, the error message will display a link to a list of valid regions.</p> |
| glyphElement | <code>HTMLElement</code> | <p>The HTML element representing the incorrect glyph.</p> |

<a name="glyphs2Coords"></a>

## glyphs2Coords(glyphs) ⇒ <code>string</code>
<p>Converts a glyph string to coordinates.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>A string of coordinates in the format &quot;XXXX:YYYY:ZZZZ:SSSS&quot;.</p>  

| Param | Type | Description |
| --- | --- | --- |
| glyphs | <code>string</code> | <p>A string of glyphs representing coordinates.</p> |
