## Functions

<dl>
<dt><a href="#subtypeDropdown">subtypeDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Set subtype dropdown options based on selected ship type.</p></dd>
<dt><a href="#calcS">calcS()</a> ⇒ <code>undefined</code></dt>
<dd><p>Calculates the spawn chance of an S class ship based on the economy rating and type of the system</p></dd>
<dt><a href="#showHideStarshipSelects">showHideStarshipSelects()</a> ⇒ <code>void</code></dt>
<dd><p>Shows and hides section based on other input.</p></dd>
<dt><a href="#invDropdown">invDropdown()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the dropdown options for the inventory input based on the page data and ship data.</p></dd>
<dt><a href="#calcInv">calcInv()</a> ⇒ <code>void</code></dt>
<dd><p>Calculates inventory size based on type and subtype.</p></dd>
<dt><a href="#costSlotCalc">costSlotCalc()</a> ⇒ <code>void</code></dt>
<dd><p>Calculates the cost and slot count required for the current pageData.</p></dd>
<dt><a href="#loc">loc()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs a location sentence for a discovered ship.</p></dd>
<dt><a href="#capitalDetection">capitalDetection()</a> ⇒ <code>string</code></dt>
<dd><p>Determines whether the discovered ship is a capital ship based on inventory size</p></dd>
<dt><a href="#freighterSpawn">freighterSpawn()</a> ⇒ <code>string</code></dt>
<dd><p>Determines the method of freighter spawn</p></dd>
<dt><a href="#livingShipSpawn">livingShipSpawn()</a> ⇒ <code>string</code></dt>
<dd><p>Determines the method of living ship spawn</p></dd>
<dt><a href="#locText">locText()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs the location sentence based on ship type</p></dd>
<dt><a href="#addInfo">addInfo()</a> ⇒ <code>string</code></dt>
<dd><p>Constructs additional information sentence that includes the catalogue and research team</p></dd>
<dt><a href="#appearanceDropdowns">appearanceDropdowns()</a> ⇒ <code>void</code></dt>
<dd><p>Adds items to the part dropdowns based on the selected ship type.</p></dd>
<dt><a href="#appearanceSentence">appearanceSentence()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the actual appearance sentence of the specified creature, using the information provided in the input fields.</p></dd>
<dt><a href="#albumOtherExternal">albumOtherExternal()</a> ⇒ <code>string</code></dt>
<dd><p>Fills economy, race, and coords for the &quot;other&quot; parameter on starship album entries.</p></dd>
<dt><a href="#albumLinkGen">albumLinkGen()</a> ⇒ <code>string</code></dt>
<dd><p>Generates a link to a starship album based on the properties of the pageData object.</p></dd>
<dt><a href="#getCatalog">getCatalog()</a> ⇒ <code>string</code></dt>
<dd><p>Returns the appropriate album name based on the properties of the pageData object.</p></dd>
<dt><a href="#generateGalleryArray">generateGalleryArray()</a> ⇒ <code>void</code></dt>
<dd><p>Creates an array of gallery images based on the current page data.</p></dd>
<dt><a href="#redirectPage">redirectPage()</a> ⇒ <code>boolean</code> | <code>string</code></dt>
<dd><p>Redirects to a new page if the page name contains any Greek letters.</p></dd>
</dl>

<a name="subtypeDropdown"></a>

## subtypeDropdown() ⇒ <code>void</code>
<p>Set subtype dropdown options based on selected ship type.</p>

**Kind**: global function  
<a name="calcS"></a>

## calcS() ⇒ <code>undefined</code>
<p>Calculates the spawn chance of an S class ship based on the economy rating and type of the system</p>

**Kind**: global function  
<a name="showHideStarshipSelects"></a>

## showHideStarshipSelects() ⇒ <code>void</code>
<p>Shows and hides section based on other input.</p>

**Kind**: global function  
<a name="invDropdown"></a>

## invDropdown() ⇒ <code>void</code>
<p>Sets the dropdown options for the inventory input based on the page data and ship data.</p>

**Kind**: global function  
<a name="calcInv"></a>

## calcInv() ⇒ <code>void</code>
<p>Calculates inventory size based on type and subtype.</p>

**Kind**: global function  
<a name="costSlotCalc"></a>

## costSlotCalc() ⇒ <code>void</code>
<p>Calculates the cost and slot count required for the current pageData.</p>

**Kind**: global function  
<a name="loc"></a>

## loc() ⇒ <code>string</code>
<p>Constructs a location sentence for a discovered ship.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The completed location sentence.</p>  
<a name="capitalDetection"></a>

## capitalDetection() ⇒ <code>string</code>
<p>Determines whether the discovered ship is a capital ship based on inventory size</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>If ship is a capital ship, returns the string 'Capital'; otherwise returns undefined.</p>  
<a name="freighterSpawn"></a>

## freighterSpawn() ⇒ <code>string</code>
<p>Determines the method of freighter spawn</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Returns a sentence describing the freighter spawn location.</p>  
<a name="livingShipSpawn"></a>

## livingShipSpawn() ⇒ <code>string</code>
<p>Determines the method of living ship spawn</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Returns a sentence describing the living ship spawn location and coordinates.</p>  
<a name="locText"></a>

## locText() ⇒ <code>string</code>
<p>Constructs the location sentence based on ship type</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Returns the location sentence.</p>  
<a name="addInfo"></a>

## addInfo() ⇒ <code>string</code>
<p>Constructs additional information sentence that includes the catalogue and research team</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>The additional information sentence</li>
</ul>  
<a name="appearanceDropdowns"></a>

## appearanceDropdowns() ⇒ <code>void</code>
<p>Adds items to the part dropdowns based on the selected ship type.</p>

**Kind**: global function  
<a name="appearanceSentence"></a>

## appearanceSentence() ⇒ <code>void</code>
<p>Sets the actual appearance sentence of the specified creature, using the information provided in the input fields.</p>

**Kind**: global function  
<a name="albumOtherExternal"></a>

## albumOtherExternal() ⇒ <code>string</code>
<p>Fills economy, race, and coords for the &quot;other&quot; parameter on starship album entries.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>Returns a string that includes the filled-out properties.</p>  
<a name="albumLinkGen"></a>

## albumLinkGen() ⇒ <code>string</code>
<p>Generates a link to a starship album based on the properties of the pageData object.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The link to the appropriate starship album.</p>  
<a name="getCatalog"></a>

## getCatalog() ⇒ <code>string</code>
<p>Returns the appropriate album name based on the properties of the pageData object.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The name of the corresponding starship album.</p>  
<a name="generateGalleryArray"></a>

## generateGalleryArray() ⇒ <code>void</code>
<p>Creates an array of gallery images based on the current page data.</p>

**Kind**: global function  
<a name="redirectPage"></a>

## redirectPage() ⇒ <code>boolean</code> \| <code>string</code>
<p>Redirects to a new page if the page name contains any Greek letters.</p>

**Kind**: global function  
**Returns**: <code>boolean</code> \| <code>string</code> - <p>Either false if the page name doesn't contain Greek letters or a string with the name containing Greek letters replaced with their English transliterations.</p>  
