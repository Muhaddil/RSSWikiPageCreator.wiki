## Functions

<dl>
<dt><a href="#switchTheme">switchTheme()</a> ⇒ <code>void</code></dt>
<dd><p>Changes the theme of the page and sets a localStorage variable to track the theme between page loads.</p></dd>
<dt><a href="#showSettings">showSettings()</a> ⇒ <code>void</code></dt>
<dd><p>Displays the settings modal and restores default values.</p></dd>
<dt><a href="#updateDefaultValues">updateDefaultValues()</a> ⇒ <code>void</code></dt>
<dd><p>Called when user submits values. Stores entered values in localstorage.</p></dd>
<dt><a href="#readDefaultValues">readDefaultValues()</a> ⇒ <code>void</code></dt>
<dd><p>Populates input fields with default values on page load and on reset.
Retrieves default values from local storage, if available.</p></dd>
<dt><a href="#restoreDefaults">restoreDefaults()</a> ⇒ <code>void</code></dt>
<dd><p>Sets dialog options back to their default values when the user resets custom globals.</p></dd>
<dt><a href="#validateGlyphSettings">validateGlyphSettings(input)</a></dt>
<dd><p>Validates a glyph user input and updates the UI with any errors</p></dd>
</dl>

<a name="switchTheme"></a>

## switchTheme() ⇒ <code>void</code>
<p>Changes the theme of the page and sets a localStorage variable to track the theme between page loads.</p>

**Kind**: global function  
<a name="showSettings"></a>

## showSettings() ⇒ <code>void</code>
<p>Displays the settings modal and restores default values.</p>

**Kind**: global function  
<a name="updateDefaultValues"></a>

## updateDefaultValues() ⇒ <code>void</code>
<p>Called when user submits values. Stores entered values in localstorage.</p>

**Kind**: global function  
<a name="readDefaultValues"></a>

## readDefaultValues() ⇒ <code>void</code>
<p>Populates input fields with default values on page load and on reset.
Retrieves default values from local storage, if available.</p>

**Kind**: global function  
<a name="restoreDefaults"></a>

## restoreDefaults() ⇒ <code>void</code>
<p>Sets dialog options back to their default values when the user resets custom globals.</p>

**Kind**: global function  
<a name="restoreDefaults..inputs"></a>

### restoreDefaults~inputs : <code>NodeList</code>
<p>The input HTML elements in the footer.</p>

**Kind**: inner constant of [<code>restoreDefaults</code>](#restoreDefaults)  
<a name="validateGlyphSettings"></a>

## validateGlyphSettings(input)
<p>Validates a glyph user input and updates the UI with any errors</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLInputElement</code> | <p>The user's glyph input</p> |
