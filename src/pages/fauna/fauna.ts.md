## Functions

<dl>
<dt><a href="#genusDropdown">genusDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the genus dropdown based on creature data and current ecosystem.</p></dd>
<dt><a href="#albumDropdown">albumDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Generates dropdowns for album names</p></dd>
<dt><a href="#addInfo">addInfo()</a> ⇒ <code>void</code></dt>
<dd><p>Generates an additional information sentence based on selected criteria and displays it in a specified HTML element.</p></dd>
<dt><a href="#pageName">pageName()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a name to use for a wikilink.</p></dd>
<dt><a href="#genusProduces">genusProduces()</a></dt>
<dd><p>Populates the 'Produces' dropdown or text field based on the current genus and ecosystem.</p></dd>
<dt><a href="#hideSecGenderProps">hideSecGenderProps()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the weight and height of the second gender if none is given or if it is equal to the first gender.</p></dd>
<dt><a href="#specialNotes">specialNotes()</a> ⇒ <code>void</code></dt>
<dd><p>Syncs the <code>notes</code> value to the discovery menu notes input or makes it visible for certain keywords.</p></dd>
<dt><a href="#specialNotesTextFunc">specialNotesTextFunc()</a> ⇒ <code>void</code></dt>
<dd><p>Handles additional observations that don't have the additional observations text.</p></dd>
<dt><a href="#hideCreaturePrio">hideCreaturePrio()</a></dt>
<dd><p>Shows or hides the creature priority radio buttons.</p></dd>
<dt><a href="#creaturePrio">creaturePrio()</a> ⇒ <code>string</code></dt>
<dd><p>Returns the selected value from the 'creature priority' radio buttons.</p></dd>
<dt><a href="#genderProps">genderProps(property1Name, property2Name)</a> ⇒ <code>void</code></dt>
<dd><p>Provides creature height and weight formatting.</p></dd>
<dt><a href="#bundlePropFunctions">bundlePropFunctions()</a> ⇒ <code>void</code></dt>
<dd><p>Bundles property functions for gender, height, and weight.</p></dd>
<dt><a href="#hideAlbumEntry">hideAlbumEntry()</a> ⇒ <code>void</code></dt>
<dd><p>Hides the album entry code and album actions buttons if <code>pageData.catalogue</code> is falsy,
or shows them otherwise.</p></dd>
<dt><a href="#albumOtherExternal">albumOtherExternal()</a> ⇒ <code>string</code></dt>
<dd><p>This function puts the primary height of an album into the album entry.</p></dd>
<dt><a href="#noLineBreak">noLineBreak()</a></dt>
<dd><p>Replaces line breaks in an input element's value with a single space.
Then passes it to wikiCode function to generate wiki code.</p></dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>Array.&lt;string&gt;</code></dt>
<dd><p>Generates an array of strings representing the different pages in the gallery.
If pageData.gender2 is defined, the function sets the genders according to the creaturePrio() system.</p></dd>
<dt><a href="#redirectPage">redirectPage()</a> ⇒ <code>string</code> | <code>undefined</code></dt>
<dd><p>Gives the pagename of the redirect if it is not equal the real pagename.</p></dd>
</dl>

<a name="genusDropdown"></a>

## genusDropdown() ⇒ <code>void</code>
<p>Sets the genus dropdown based on creature data and current ecosystem.</p>

**Kind**: global function  
<a name="albumDropdown"></a>

## albumDropdown() ⇒ <code>void</code>
<p>Generates dropdowns for album names</p>

**Kind**: global function  
<a name="addInfo"></a>

## addInfo() ⇒ <code>void</code>
<p>Generates an additional information sentence based on selected criteria and displays it in a specified HTML element.</p>

**Kind**: global function  
<a name="pageName"></a>

## pageName() ⇒ <code>string</code>
<p>Generates a name to use for a wikilink.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>The name generated for the wikilink.</li>
</ul>  
<a name="genusProduces"></a>

## genusProduces()
<p>Populates the 'Produces' dropdown or text field based on the current genus and ecosystem.</p>

**Kind**: global function  
<a name="hideSecGenderProps"></a>

## hideSecGenderProps() ⇒ <code>void</code>
<p>Hides the weight and height of the second gender if none is given or if it is equal to the first gender.</p>

**Kind**: global function  
<a name="specialNotes"></a>

## specialNotes() ⇒ <code>void</code>
<p>Syncs the <code>notes</code> value to the discovery menu notes input or makes it visible for certain keywords.</p>

**Kind**: global function  
**Example**  
```js
// Example usage:
specialNotes();
```
<a name="specialNotesTextFunc"></a>

## specialNotesTextFunc() ⇒ <code>void</code>
<p>Handles additional observations that don't have the additional observations text.</p>

**Kind**: global function  
<a name="hideCreaturePrio"></a>

## hideCreaturePrio()
<p>Shows or hides the creature priority radio buttons.</p>

**Kind**: global function  
<a name="creaturePrio"></a>

## creaturePrio() ⇒ <code>string</code>
<p>Returns the selected value from the 'creature priority' radio buttons.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The value of the checked radio button.</p>  
<a name="genderProps"></a>

## genderProps(property1Name, property2Name) ⇒ <code>void</code>
<p>Provides creature height and weight formatting.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| property1Name | <code>string</code> | <p>The name of the first property to format.</p> |
| property2Name | <code>string</code> | <p>The name of the second property to format.</p> |

<a name="bundlePropFunctions"></a>

## bundlePropFunctions() ⇒ <code>void</code>
<p>Bundles property functions for gender, height, and weight.</p>

**Kind**: global function  
<a name="hideAlbumEntry"></a>

## hideAlbumEntry() ⇒ <code>void</code>
<p>Hides the album entry code and album actions buttons if <code>pageData.catalogue</code> is falsy,
or shows them otherwise.</p>

**Kind**: global function  
<a name="albumOtherExternal"></a>

## albumOtherExternal() ⇒ <code>string</code>
<p>This function puts the primary height of an album into the album entry.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Returns the primary height with an &quot;m&quot; appended to it.</p>  
<a name="noLineBreak"></a>

## noLineBreak()
<p>Replaces line breaks in an input element's value with a single space.
Then passes it to wikiCode function to generate wiki code.</p>

**Kind**: global function  
<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>Array.&lt;string&gt;</code>
<p>Generates an array of strings representing the different pages in the gallery.
If pageData.gender2 is defined, the function sets the genders according to the creaturePrio() system.</p>

**Kind**: global function  
**Returns**: <code>Array.&lt;string&gt;</code> - <p>An array of strings representing the different pages in the gallery.</p>  
<a name="redirectPage"></a>

## redirectPage() ⇒ <code>string</code> \| <code>undefined</code>
<p>Gives the pagename of the redirect if it is not equal the real pagename.</p>

**Kind**: global function  
**Returns**: <code>string</code> \| <code>undefined</code> - <p>Returns the updated page name if the page has been renamed, otherwise returns undefined.</p>  
