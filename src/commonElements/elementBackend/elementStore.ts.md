## Functions

<dl>
<dt><a href="#updateGlobalElements">updateGlobalElements(object)</a></dt>
<dd><p>Updates global elements with values from an object.</p></dd>
<dt><a href="#getDestElements">getDestElements(dest)</a> ⇒ <code>Array</code></dt>
<dd><p>Returns an array of DOM elements with the specified name or ID.</p></dd>
<dt><a href="#addInputs">addInputs()</a></dt>
<dd><p>Finds all input, select, and text area elements in the current page and adds their IDs to the commonElements list of input IDs.</p></dd>
<dt><a href="#addOutputs">addOutputs()</a></dt>
<dd><p>Finds all output elements in the current page and adds their names or IDs (whichever exists) to the commonElements list of output names/IDs.</p></dd>
</dl>

<a name="updateGlobalElements"></a>

## updateGlobalElements(object)
<p>Updates global elements with values from an object.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| object | <code>Object</code> | <p>The object containing values to be updated.</p> |

<a name="getDestElements"></a>

## getDestElements(dest) ⇒ <code>Array</code>
<p>Returns an array of DOM elements with the specified name or ID.</p>

**Kind**: global function  
**Returns**: <code>Array</code> - <p>An array of matching DOM elements.</p>  

| Param | Type | Description |
| --- | --- | --- |
| dest | <code>string</code> | <p>The name or ID of the elements to search for.</p> |

<a name="addInputs"></a>

## addInputs()
<p>Finds all input, select, and text area elements in the current page and adds their IDs to the commonElements list of input IDs.</p>

**Kind**: global function  
<a name="addOutputs"></a>

## addOutputs()
<p>Finds all output elements in the current page and adds their names or IDs (whichever exists) to the commonElements list of output names/IDs.</p>

**Kind**: global function  
