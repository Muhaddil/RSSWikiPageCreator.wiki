## Functions

<dl>
<dt><a href="#reset">reset()</a> ⇒ <code>void</code></dt>
<dd><p>Resets all fields in the input form to their default values and clears any outputs.</p></dd>
<dt><a href="#copyCode">copyCode(input, wikiCodeId)</a></dt>
<dd><p>Copies the code from the specified input element to the clipboard.</p></dd>
<dt><a href="#downloadFile">downloadFile(button)</a> ⇒ <code>void</code></dt>
<dd><p>Downloads a file with the name of the current page and content of globalElements.output.fullArticle.</p></dd>
<dt><a href="#createPage">createPage(element, [pagename])</a> ⇒ <code>void</code></dt>
<dd><p>Disables pointer events on the given element, gets the name of the page,
creates a wiki link, and assigns the link to the element.</p></dd>
<dt><a href="#assignLink">assignLink(element, link)</a> ⇒ <code>undefined</code></dt>
<dd><p>Assigns the given <code>link</code> to the provided <code>element</code>. Before assigning,
checks if <code>dataIntegrity</code> is valid. If <code>dataIntegrity</code> is invalid,
disables <code>element</code> and displays an error message. Otherwise, assigns
the link to <code>element</code> and opens it in a new tab.</p></dd>
<dt><a href="#toggleRedirect">toggleRedirect()</a></dt>
<dd><p>Toggles the display of copy and create redirect buttons.</p></dd>
</dl>

<a name="reset"></a>

## reset() ⇒ <code>void</code>
<p>Resets all fields in the input form to their default values and clears any outputs.</p>

**Kind**: global function  
<a name="copyCode"></a>

## copyCode(input, wikiCodeId)
<p>Copies the code from the specified input element to the clipboard.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>HTMLElement</code> | <p>The input element containing the code to be copied.</p> |
| wikiCodeId | <code>string</code> | <p>The ID of the wiki code container element.</p> |

<a name="downloadFile"></a>

## downloadFile(button) ⇒ <code>void</code>
<p>Downloads a file with the name of the current page and content of globalElements.output.fullArticle.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| button | <code>HTMLAnchorElement</code> | <p>The anchor element that initiates the file download.</p> |

<a name="createPage"></a>

## createPage(element, [pagename]) ⇒ <code>void</code>
<p>Disables pointer events on the given element, gets the name of the page,
creates a wiki link, and assigns the link to the element.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> |  | <p>The element that the link should be assigned to.</p> |
| [pagename] | <code>string</code> | <code>&quot;pageData.name&quot;</code> | <p>The name of the new wiki page. Defaults to the name specified in the pageData object.</p> |

<a name="assignLink"></a>

## assignLink(element, link) ⇒ <code>undefined</code>
<p>Assigns the given <code>link</code> to the provided <code>element</code>. Before assigning,
checks if <code>dataIntegrity</code> is valid. If <code>dataIntegrity</code> is invalid,
disables <code>element</code> and displays an error message. Otherwise, assigns
the link to <code>element</code> and opens it in a new tab.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Object</code> | <p>The HTML element to assign the link to.</p> |
| link | <code>string</code> | <p>The link to assign to <code>element</code>.</p> |

**Example**  
```js
assignLink(myAnchorElement, 'https://www.example.com')
```
<a name="toggleRedirect"></a>

## toggleRedirect()
<p>Toggles the display of copy and create redirect buttons.</p>

**Kind**: global function  
