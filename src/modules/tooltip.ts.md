## Constants

<dl>
<dt><a href="#cachedImages">cachedImages</a> : <code>Set</code></dt>
<dd><p>A Set which holds images that have been previously loaded and cached.</p></dd>
</dl>

## Functions

<dl>
<dt><a href="#explanation">explanation(heading, text, image)</a></dt>
<dd><p>Displays an explanation modal with optional text and image.</p></dd>
<dt><a href="#addAllTooltips">addAllTooltips([dom])</a> ⇒ <code>void</code></dt>
<dd><p>Adds a tooltip to all HTML elements with the class name 'tooltip'</p></dd>
</dl>

<a name="cachedImages"></a>

## cachedImages : <code>Set</code>
<p>A Set which holds images that have been previously loaded and cached.</p>

**Kind**: global constant  
<a name="explanation"></a>

## explanation(heading, text, image)
<p>Displays an explanation modal with optional text and image.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| heading | <code>string</code> | <p>The heading of the modal.</p> |
| text | <code>string</code> | <p>The text content of the modal.</p> |
| image | <code>string</code> | <p>The URL of the image to display in the modal.</p> |

<a name="addAllTooltips"></a>

## addAllTooltips([dom]) ⇒ <code>void</code>
<p>Adds a tooltip to all HTML elements with the class name 'tooltip'</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [dom] | <code>Object</code> | <code>document</code> | <p>Optional DOM object to query for elements</p> |

<a name="addAllTooltips..constructTooltip"></a>

### addAllTooltips~constructTooltip(element) ⇒ <code>void</code>
<p>Turns HTML tooltip data into actual interactive tooltip</p>

**Kind**: inner method of [<code>addAllTooltips</code>](#addAllTooltips)  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | <p>The tooltip element to be constructed</p> |
