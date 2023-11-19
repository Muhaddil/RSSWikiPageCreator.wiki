## Functions

<dl>
<dt><a href="#plural">plural(number, [dest])</a> ⇒ <code>string</code></dt>
<dd><p>Determines the appropriate verb to use based on the given number, and sends the output to the
specified destination if provided.</p></dd>
<dt><a href="#planetDescriptor">planetDescriptor(element)</a> ⇒ <code>void</code></dt>
<dd><p>Updates the descriptor text for a planet element.</p></dd>
<dt><a href="#locationSentence">locationSentence()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs a sentence describing the location of the current star system.</p></dd>
<dt><a href="#addResource">addResource(element)</a> ⇒ <code>void</code></dt>
<dd><p>Adds a new section for entering a planet resource name.</p></dd>
<dt><a href="#enableResourceAdd">enableResourceAdd()</a> ⇒ <code>void</code></dt>
<dd><p>Enables the resource add button and disables the resource remove buttons if there are less than 4 resource input sections.
Also calls the resourceList function to update the list of resources.</p></dd>
<dt><a href="#resourceList">resourceList()</a> ⇒ <code>void</code></dt>
<dd><p>Gets the data of the resources and generates a list of resources, including their in-game names and shortcuts.
The generated list is then displayed in the HTML elements for the resource list and the resource bullets.</p></dd>
<dt><a href="#sentinelSentence">sentinelSentence()</a> ⇒ <code>void</code></dt>
<dd><p>Generates and assigns a sentence describing [[Sentinel]] activity on this page.</p></dd>
<dt><a href="#addFauna">addFauna(element)</a> ⇒ <code>Promise</code></dt>
<dd><p>Adds a new fauna section to the page and updates the output section accordingly.</p></dd>
<dt><a href="#addFlora">addFlora(element)</a> ⇒ <code>Promise.&lt;void&gt;</code></dt>
<dd><p>Adds a flora element to the page.</p></dd>
<dt><a href="#changeTableEntry">changeTableEntry(element)</a> ⇒ <code>void</code></dt>
<dd><p>Function that handles the change in table entries.</p></dd>
</dl>

<a name="plural"></a>

## plural(number, [dest]) ⇒ <code>string</code>
<p>Determines the appropriate verb to use based on the given number, and sends the output to the
specified destination if provided.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Either &quot;is&quot; or &quot;are,&quot; depending if the number is singular or plural.</p>  

| Param | Type | Description |
| --- | --- | --- |
| number | <code>number</code> | <p>The number used to decide which verb to use.</p> |
| [dest] | <code>string</code> | <p>An optional destination to send the output of the wikiCode() function to.</p> |

<a name="planetDescriptor"></a>

## planetDescriptor(element) ⇒ <code>void</code>
<p>Updates the descriptor text for a planet element.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The planet element to add the descriptor to.</p> |

<a name="locationSentence"></a>

## locationSentence() ⇒ <code>string</code>
<p>Constructs a sentence describing the location of the current star system.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>A string describing the location of the current star system.</li>
</ul>  
<a name="addResource"></a>

## addResource(element) ⇒ <code>void</code>
<p>Adds a new section for entering a planet resource name.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | <p>The button element that was clicked to add a new section.</p> |

<a name="enableResourceAdd"></a>

## enableResourceAdd() ⇒ <code>void</code>
<p>Enables the resource add button and disables the resource remove buttons if there are less than 4 resource input sections.
Also calls the resourceList function to update the list of resources.</p>

**Kind**: global function  
<a name="resourceList"></a>

## resourceList() ⇒ <code>void</code>
<p>Gets the data of the resources and generates a list of resources, including their in-game names and shortcuts.
The generated list is then displayed in the HTML elements for the resource list and the resource bullets.</p>

**Kind**: global function  
<a name="sentinelSentence"></a>

## sentinelSentence() ⇒ <code>void</code>
<p>Generates and assigns a sentence describing [[Sentinel]] activity on this page.</p>

**Kind**: global function  
<a name="addFauna"></a>

## addFauna(element) ⇒ <code>Promise</code>
<p>Adds a new fauna section to the page and updates the output section accordingly.</p>

**Kind**: global function  
**Returns**: <code>Promise</code> - <p>A promise that resolves when the fauna section is successfully added.</p>  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | <p>The button element that was clicked to add the fauna section.</p> |

<a name="addFlora"></a>

## addFlora(element) ⇒ <code>Promise.&lt;void&gt;</code>
<p>Adds a flora element to the page.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The element to add the flora to.</p> |

<a name="changeTableEntry"></a>

## changeTableEntry(element) ⇒ <code>void</code>
<p>Function that handles the change in table entries.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLButtonElement</code> | <p>The HTMLElement that was clicked.</p> |
