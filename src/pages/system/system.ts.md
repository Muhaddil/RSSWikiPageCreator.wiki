## Functions

<dl>
<dt><a href="#locationSentence">locationSentence()</a></dt>
<dd><p>Generates a sentence that describes the location of the page.</p></dd>
<dt><a href="#planetInputs">planetInputs()</a> ⇒ <code>void</code></dt>
<dd><p>Inserts the planet table into the code.</p></dd>
<dt><a href="#addResourceInput">addResourceInput(element, sectionTarget)</a> ⇒ <code>undefined</code></dt>
<dd><p>Adds a new resource input section and updates the global elements list.</p></dd>
<dt><a href="#getResourceInputSections">getResourceInputSections(sectionTarget)</a> ⇒ <code>Array.&lt;HTMLElement&gt;</code></dt>
<dd><p>Returns an array of DOM elements that have the attribute &quot;data-resource&quot;
and the attribute &quot;data-planet&quot; that matches the specified &quot;sectionTarget&quot; value.</p></dd>
<dt><a href="#getResourceInputSectionCount">getResourceInputSectionCount(inputs)</a> ⇒ <code>number</code></dt>
<dd><p>Returns the count of unique 'resource' input sections in the provided array.</p></dd>
<dt><a href="#removeResource">removeResource(resourceID)</a> ⇒ <code>void</code></dt>
<dd><p>Removes a specified resource from the page.</p></dd>
<dt><a href="#moonSwitch">moonSwitch(element)</a> ⇒ <code>void</code></dt>
<dd><p>Toggles between &quot;Moon&quot; and &quot;Planet&quot; descriptions for an element and expands a descriptor dropdown.</p></dd>
<dt><a href="#expandDescriptor">expandDescriptor(element, planetClass)</a> ⇒ <code>void</code></dt>
<dd><p>Expand a descriptor from a user input and use it to build output for a specified element.</p></dd>
<dt><a href="#merchantUpgrades">merchantUpgrades(group)</a> ⇒ <code>void</code></dt>
<dd><p>Generates a list of upgrades for Space Station Merchants.</p></dd>
<dt><a href="#addTradeableSections">addTradeableSections()</a></dt>
<dd><p>This function defines commonly used elements and variables, assigns functions to certain input elements, and adds new tradeable input and output sections to the appropriate elements in the trade terminal. It also disables the &quot;Add Tradeable&quot; button if the number of sections would exceed 5.</p></dd>
<dt><a href="#enableTradeableAdd">enableTradeableAdd()</a> ⇒ <code>void</code></dt>
<dd><p>Enables the &quot;add tradeable&quot; button in the terminal input section.</p></dd>
<dt><a href="#regionLong">regionLong()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the text content of the 'regionLong' element to the full name of the region
or a modified version of the name if it contains more than one word.</p></dd>
<dt><a href="#addResource">addResource(element)</a> ⇒ <code>undefined</code></dt>
<dd><p>Creates or updates the <code>resources</code> object with a new resource and generates the output to display.</p></dd>
<dt><a href="#biomeLinks">biomeLinks(element)</a> ⇒ <code>void</code></dt>
<dd><p>Generates links to biomes based on given element's value and destination planet number.</p></dd>
<dt><a href="#infestedBiomeLinks">infestedBiomeLinks(dest, bool)</a> ⇒ <code>void</code></dt>
<dd><p>Adds or removes links to the infested biome page depending on whether they are checked or not.</p></dd>
<dt><a href="#setBiomeText">setBiomeText(obj)</a> ⇒ <code>void</code></dt>
<dd><p>Set the text of specified elements with data from an array of values.</p></dd>
<dt><a href="#expectedPrefixSentence">expectedPrefixSentence()</a> ⇒ <code>void</code></dt>
<dd><p>Updates the output element to display the expected system name prefix for the current system, based on its region and glyphs.</p></dd>
<dt><a href="#spaceStationSection">spaceStationSection()</a> ⇒ <code>Object</code></dt>
<dd><p>Creates a section for a space station based on the input data.</p></dd>
<dt><a href="#autoBH">autoBH()</a> ⇒ <code>undefined</code></dt>
<dd><p>Autofills the color input with 'Black Hole' if the SIV is 79.</p></dd>
<dt><a href="#autoPirate">autoPirate(element)</a></dt>
<dd><p>Autofills <code>conflictInput</code> and <code>wealthInput</code> if <code>Pirate</code> is selected on either.</p></dd>
<dt><a href="#combineEconConf">combineEconConf()</a> ⇒ <code>void</code></dt>
<dd><p>Autofills conflict/economy/wealth if faction includes 'Abandoned' or 'Uncharted'</p></dd>
<dt><a href="#addTemplate">addTemplate([element])</a></dt>
<dd><p>Adds or removes a template element depending on the checked status of the supplied checkbox.
If no checkbox is supplied, adds element for all system extras checkboxes.</p></dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>void</code></dt>
<dd><p>Generates an array for the page gallery based on the faction of the current page.
If the faction is 'Uncharted' or includes 'Abandoned', the last element is removed.</p></dd>
<dt><a href="#searchUpgrades">searchUpgrades(element)</a> ⇒ <code>void</code></dt>
<dd><p>Searches for and highlights checkboxes based on a search term.</p></dd>
</dl>

<a name="locationSentence"></a>

## locationSentence()
<p>Generates a sentence that describes the location of the page.</p>

**Kind**: global function  
<a name="locationSentence..output"></a>

### locationSentence~output : <code>string</code>
<p>The sentence describing the location of the page.</p>

**Kind**: inner constant of [<code>locationSentence</code>](#locationSentence)  
<a name="planetInputs"></a>

## planetInputs() ⇒ <code>void</code>
<p>Inserts the planet table into the code.</p>

**Kind**: global function  

* [planetInputs()](#planetInputs) ⇒ <code>void</code>
    * [~clamp(value, min, max)](#planetInputs..clamp) ⇒ <code>number</code>
    * [~diff()](#planetInputs..diff) ⇒ <code>number</code>
    * [~removePlanet()](#planetInputs..removePlanet) ⇒ <code>void</code>
    * [~addPlanet(i)](#planetInputs..addPlanet) ⇒ <code>void</code>

<a name="planetInputs..clamp"></a>

### planetInputs~clamp(value, min, max) ⇒ <code>number</code>
<p>Clamps a value between a minimum and maximum value.</p>

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  
**Returns**: <code>number</code> - <p>The clamped value.</p>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>number</code> | <p>The value to clamp.</p> |
| min | <code>number</code> | <p>The minimum value to clamp to.</p> |
| max | <code>number</code> | <p>The maximum value to clamp to.</p> |

<a name="planetInputs..diff"></a>

### planetInputs~diff() ⇒ <code>number</code>
<p>Calculates the difference between the number of planet sections in the code and the number of planet sections that should exist based on the number of planets and moons.</p>

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  
**Returns**: <code>number</code> - <p>The difference in the number of planet sections.</p>  
<a name="planetInputs..removePlanet"></a>

### planetInputs~removePlanet() ⇒ <code>void</code>
<p>Removes a planet section from the planet table.</p>

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  
<a name="planetInputs..addPlanet"></a>

### planetInputs~addPlanet(i) ⇒ <code>void</code>
<p>Adds a new planet section to the planet table.</p>

**Kind**: inner method of [<code>planetInputs</code>](#planetInputs)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>number</code> | <p>The index of the planet section to add.</p> |

<a name="addResourceInput"></a>

## addResourceInput(element, sectionTarget) ⇒ <code>undefined</code>
<p>Adds a new resource input section and updates the global elements list.</p>

**Kind**: global function  
**Returns**: <code>undefined</code> - <ul>
<li>Returns nothing.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The HTML element that was clicked.</p> |
| sectionTarget | <code>string</code> | <p>The target section.</p> |

<a name="getResourceInputSections"></a>

## getResourceInputSections(sectionTarget) ⇒ <code>Array.&lt;HTMLElement&gt;</code>
<p>Returns an array of DOM elements that have the attribute &quot;data-resource&quot;
and the attribute &quot;data-planet&quot; that matches the specified &quot;sectionTarget&quot; value.</p>

**Kind**: global function  
**Returns**: <code>Array.&lt;HTMLElement&gt;</code> - <ul>
<li>The array of elements that match the specified criteria.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| sectionTarget | <code>string</code> | <p>The value to match the &quot;data-planet&quot; attribute of the elements to be returned.</p> |

<a name="getResourceInputSectionCount"></a>

## getResourceInputSectionCount(inputs) ⇒ <code>number</code>
<p>Returns the count of unique 'resource' input sections in the provided array.</p>

**Kind**: global function  
**Returns**: <code>number</code> - <ul>
<li>Count of unique 'resource' input sections.</li>
</ul>  

| Param | Type | Description |
| --- | --- | --- |
| inputs | <code>Array.&lt;HTMLInputElement&gt;</code> | <p>Array of input elements containing a dataset property with a 'resource' key.</p> |

<a name="removeResource"></a>

## removeResource(resourceID) ⇒ <code>void</code>
<p>Removes a specified resource from the page.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| resourceID | <code>string</code> | <p>The ID of the resource input element to remove.</p> |

<a name="moonSwitch"></a>

## moonSwitch(element) ⇒ <code>void</code>
<p>Toggles between &quot;Moon&quot; and &quot;Planet&quot; descriptions for an element and expands a descriptor dropdown.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | <p>The element that was clicked.</p> |

<a name="expandDescriptor"></a>

## expandDescriptor(element, planetClass) ⇒ <code>void</code>
<p>Expand a descriptor from a user input and use it to build output for a specified element.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The element containing the user input.</p> |
| planetClass | <code>string</code> \| <code>null</code> | <p>The class of planet or moon.</p> |

<a name="merchantUpgrades"></a>

## merchantUpgrades(group) ⇒ <code>void</code>
<p>Generates a list of upgrades for Space Station Merchants.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| group | <code>string</code> \| <code>null</code> | <p>The ID of the checkbox group to get upgrades for. If not provided, checks all groups.</p> |

<a name="addTradeableSections"></a>

## addTradeableSections()
<p>This function defines commonly used elements and variables, assigns functions to certain input elements, and adds new tradeable input and output sections to the appropriate elements in the trade terminal. It also disables the &quot;Add Tradeable&quot; button if the number of sections would exceed 5.</p>

**Kind**: global function  
**Example**  
```js
addTradeableSections();
```
<a name="enableTradeableAdd"></a>

## enableTradeableAdd() ⇒ <code>void</code>
<p>Enables the &quot;add tradeable&quot; button in the terminal input section.</p>

**Kind**: global function  
<a name="regionLong"></a>

## regionLong() ⇒ <code>void</code>
<p>Sets the text content of the 'regionLong' element to the full name of the region
or a modified version of the name if it contains more than one word.</p>

**Kind**: global function  
<a name="addResource"></a>

## addResource(element) ⇒ <code>undefined</code>
<p>Creates or updates the <code>resources</code> object with a new resource and generates the output to display.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> \| <code>null</code> | <p>The input element from which to get the resource and planet data. If null, no new resource is added.</p> |

<a name="biomeLinks"></a>

## biomeLinks(element) ⇒ <code>void</code>
<p>Generates links to biomes based on given element's value and destination planet number.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLElement</code> | <p>The HTML element that triggered the function.</p> |

<a name="infestedBiomeLinks"></a>

## infestedBiomeLinks(dest, bool) ⇒ <code>void</code>
<p>Adds or removes links to the infested biome page depending on whether they are checked or not.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| dest | <code>string</code> | <p>The name of the destination of the link.</p> |
| bool | <code>boolean</code> | <p>Whether the link is checked or not.</p> |

<a name="setBiomeText"></a>

## setBiomeText(obj) ⇒ <code>void</code>
<p>Set the text of specified elements with data from an array of values.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | <p>An array of values to use for setting the text.</p> |

<a name="expectedPrefixSentence"></a>

## expectedPrefixSentence() ⇒ <code>void</code>
<p>Updates the output element to display the expected system name prefix for the current system, based on its region and glyphs.</p>

**Kind**: global function  
<a name="spaceStationSection"></a>

## spaceStationSection() ⇒ <code>Object</code>
<p>Creates a section for a space station based on the input data.</p>

**Kind**: global function  
**Returns**: <code>Object</code> - <p>An object containing the structure and faction of the section.</p>  
**Example**  
```js
const section = spaceStationSection();
// section = {
//     structure: ['img', 'note', 'terminal'],
//     faction: 'abandoned'
// }
```
<a name="spaceStationSection..defaultDisplay"></a>

### spaceStationSection~defaultDisplay(section) ⇒ <code>boolean</code>
<p>Determines if the default display should be used for a space station section.</p>

**Kind**: inner method of [<code>spaceStationSection</code>](#spaceStationSection)  
**Returns**: <code>boolean</code> - <p>Returns true if the default display should be used, false otherwise.</p>  

| Param | Type | Description |
| --- | --- | --- |
| section | <code>Object</code> | <p>The space station section HTML element.</p> |

<a name="autoBH"></a>

## autoBH() ⇒ <code>undefined</code>
<p>Autofills the color input with 'Black Hole' if the SIV is 79.</p>

**Kind**: global function  
<a name="autoPirate"></a>

## autoPirate(element)
<p>Autofills <code>conflictInput</code> and <code>wealthInput</code> if <code>Pirate</code> is selected on either.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | <p>The element that triggered the function call.</p> |

<a name="combineEconConf"></a>

## combineEconConf() ⇒ <code>void</code>
<p>Autofills conflict/economy/wealth if faction includes 'Abandoned' or 'Uncharted'</p>

**Kind**: global function  
<a name="addTemplate"></a>

## addTemplate([element])
<p>Adds or removes a template element depending on the checked status of the supplied checkbox.
If no checkbox is supplied, adds element for all system extras checkboxes.</p>

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [element] | <code>HTMLInputElement</code> | <code></code> | <p>The checkbox element to check.</p> |

<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>void</code>
<p>Generates an array for the page gallery based on the faction of the current page.
If the faction is 'Uncharted' or includes 'Abandoned', the last element is removed.</p>

**Kind**: global function  
<a name="searchUpgrades"></a>

## searchUpgrades(element) ⇒ <code>void</code>
<p>Searches for and highlights checkboxes based on a search term.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>HTMLInputElement</code> | <p>The input element to search with.</p> |
