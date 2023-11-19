## Constants

<dl>
<dt><a href="#actionsHTML">actionsHTML</a> : <code>string</code></dt>
<dd><p>Represents the album actions HTML code.</p></dd>
</dl>

## Functions

<dl>
<dt><a href="#albumLink">albumLink(element)</a> ⇒ <code>void</code></dt>
<dd><p>Assigns a link to given element based on the album's PAGENAME.
Expects external 'albumLinkGen()' function which returns the PAGENAME of the album.</p></dd>
<dt><a href="#albumItemType">albumItemType()</a> ⇒ <code>string</code></dt>
<dd><p>Sets the output value for the album item type (the part directly behind the civ in the heading).</p></dd>
<dt><a href="#albumDesc">albumDesc()</a> ⇒ <code>undefined</code></dt>
<dd><p>Updates the album description element on MT pages (after the album macro, used for MT pages).</p></dd>
<dt><a href="#albumDiscoverer">albumDiscoverer()</a> ⇒ <code>string</code></dt>
<dd><p>A function that retrieves information about the discoverer of an album.</p></dd>
<dt><a href="#albumName">albumName()</a> ⇒ <code>void</code></dt>
<dd><p>Sets the name of the album in the global output element.</p></dd>
<dt><a href="#albumOther">albumOther()</a> ⇒ <code>void</code></dt>
<dd><p>Populates the &quot;other&quot; parameter in the album.</p></dd>
<dt><a href="#albumType">albumType()</a> ⇒ <code>string</code></dt>
<dd><p>Sets the album type in the heading before the &quot;entry&quot;.</p></dd>
<dt><a href="#updateAlbumData">updateAlbumData()</a></dt>
<dd><p>Updates the album data in the UI based on the page data.</p></dd>
<dt><a href="#albumFunctions">albumFunctions()</a> ⇒ <code>void</code></dt>
<dd><p>This function contains several sub-functions which are called only when the album is completely loaded. If the album is already loaded, then the sub-functions will execute immediately. If not, the function listens for the 'albumLoaded' event to trigger and then executes the sub-functions.</p></dd>
<dt><a href="#albumData">albumData()</a> ⇒ <code>void</code></dt>
<dd><p>Calls all functions related to album creation and updating.</p></dd>
</dl>

<a name="actionsHTML"></a>

## actionsHTML : <code>string</code>
<p>Represents the album actions HTML code.</p>

**Kind**: global constant  
<a name="albumLink"></a>

## albumLink(element) ⇒ <code>void</code>
<p>Assigns a link to given element based on the album's PAGENAME.
Expects external 'albumLinkGen()' function which returns the PAGENAME of the album.</p>

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>Element</code> | <p>The element to assign the link to.</p> |

<a name="albumItemType"></a>

## albumItemType() ⇒ <code>string</code>
<p>Sets the output value for the album item type (the part directly behind the civ in the heading).</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The type of album item.</p>  
<a name="albumDesc"></a>

## albumDesc() ⇒ <code>undefined</code>
<p>Updates the album description element on MT pages (after the album macro, used for MT pages).</p>

**Kind**: global function  
<a name="albumDiscoverer"></a>

## albumDiscoverer() ⇒ <code>string</code>
<p>A function that retrieves information about the discoverer of an album.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <ul>
<li>Returns the discoverer of an album, or a link to the wiki page if available.</li>
</ul>  
**Example**  
```js
// Sample usage
albumDiscoverer();
```
<a name="albumName"></a>

## albumName() ⇒ <code>void</code>
<p>Sets the name of the album in the global output element.</p>

**Kind**: global function  
<a name="albumOther"></a>

## albumOther() ⇒ <code>void</code>
<p>Populates the &quot;other&quot; parameter in the album.</p>

**Kind**: global function  
<a name="albumType"></a>

## albumType() ⇒ <code>string</code>
<p>Sets the album type in the heading before the &quot;entry&quot;.</p>

**Kind**: global function  
**Returns**: <code>string</code> - <p>The album type.</p>  
<a name="updateAlbumData"></a>

## updateAlbumData()
<p>Updates the album data in the UI based on the page data.</p>

**Kind**: global function  
<a name="albumFunctions"></a>

## albumFunctions() ⇒ <code>void</code>
<p>This function contains several sub-functions which are called only when the album is completely loaded. If the album is already loaded, then the sub-functions will execute immediately. If not, the function listens for the 'albumLoaded' event to trigger and then executes the sub-functions.</p>

**Kind**: global function  
<a name="albumData"></a>

## albumData() ⇒ <code>void</code>
<p>Calls all functions related to album creation and updating.</p>

**Kind**: global function  
