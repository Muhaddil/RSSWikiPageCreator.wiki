## Functions

<dl>
<dt><a href="#docByExternal">docByExternal()</a> ⇒ <code>void</code></dt>
<dd><p>Generates discovered section sentences</p></dd>
<dt><a href="#wikiCodePercentage">wikiCodePercentage(element)</a></dt>
<dd><p>Add percentage sign to e-sell/buy property data for wikiCode output.</p></dd>
<dt><a href="#autoInfested">autoInfested([element])</a> ⇒ <code>boolean</code></dt>
<dd><p>Determines whether or not the given element is infested, and updates the page accordingly.</p></dd>
<dt><a href="#buildDescriptor">buildDescriptor(descriptor, planetClass, filler)</a> ⇒ <code>string</code></dt>
<dd><p>Builds a descriptor for a planet based on its planet class.</p></dd>
<dt><a href="#initialiseSectionInputs">initialiseSectionInputs(sectionSelector)</a> ⇒ <code>void</code></dt>
<dd><p>Initialise form input fields.</p></dd>
</dl>

<a name="docByExternal"></a>

## docByExternal() ⇒ <code>void</code>
<p>Generates discovered section sentences</p>

**Kind**: global function  

* [docByExternal()](#docByExternal) ⇒ <code>void</code>
    * [~research()](#docByExternal..research) ⇒ <code>string</code>
    * [~discoverer()](#docByExternal..discoverer) ⇒ <code>string</code>
    * [~explorer()](#docByExternal..explorer) ⇒ <code>string</code>
    * [~formatDate(date)](#docByExternal..formatDate) ⇒ <code>string</code>

<a name="docByExternal..research"></a>

### docByExternal~research() ⇒ <code>string</code>
<p>Determines the research chapter sentence to use</p>

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - <p>The research chapter sentence to use</p>  
<a name="docByExternal..discoverer"></a>

### docByExternal~discoverer() ⇒ <code>string</code>
<p>Formats the name of the discoverer</p>

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - <p>The formatted name of the discoverer</p>  
<a name="docByExternal..explorer"></a>

### docByExternal~explorer() ⇒ <code>string</code>
<p>Formats and generates sections to be used in the explorer string</p>

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - <p>The final generated explorer string</p>  
<a name="docByExternal..formatDate"></a>

### docByExternal~formatDate(date) ⇒ <code>string</code>
<p>Formats a given date to be in the format 'Month Day, Year'</p>

**Kind**: inner method of [<code>docByExternal</code>](#docByExternal)  
**Returns**: <code>string</code> - <p>The formatted date in the format 'Month Day, Year'</p>  

| Param | Type | Description |
| --- | --- | --- |
| date | <code>string</code> | <p>The date to format in the format 'YYYY-MM-DD'</p> |

<a name="wikiCodePercentage"></a>

## wikiCodePercentage(element)
<p>Add percentage sign to e-sell/buy property data for wikiCode output.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| element | <code>HTMLElement</code> \| <code>null</code> | <code></code> | <p>the element to apply percentage formatting to.</p> |

<a name="autoInfested"></a>

## autoInfested([element]) ⇒ <code>boolean</code>
<p>Determines whether or not the given element is infested, and updates the page accordingly.</p>

**Kind**: global function  
**Returns**: <code>boolean</code> - <ul>
<li>If on a System page, returns true if the element is Infested, false otherwise. If on a Planet/Moon page, updates the output text and pageData object accordingly, and returns nothing.</li>
</ul>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [element] | <code>HTMLElement</code> | <code>globalElements.input.descriptionInput</code> | <p>The element to check for infestation.</p> |

<a name="buildDescriptor"></a>

## buildDescriptor(descriptor, planetClass, filler) ⇒ <code>string</code>
<p>Builds a descriptor for a planet based on its planet class.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The constructed name for the planet.</p>  

| Param | Type | Description |
| --- | --- | --- |
| descriptor | <code>string</code> | <p>The descriptor to be used in the construction of the planet's name.</p> |
| planetClass | <code>string</code> | <p>The classification of the planet, which will be incorporated into the constructed name.</p> |
| filler | <code>string</code> | <p>A string to be added between the planet class and the descriptor for added emphasis in the name.</p> |

<a name="initialiseSectionInputs"></a>

## initialiseSectionInputs(sectionSelector) ⇒ <code>void</code>
<p>Initialise form input fields.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| sectionSelector | <code>string</code> | <p>CSS selector for the input fields to initialise.</p> |
