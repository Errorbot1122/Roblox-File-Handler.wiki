## Functions

<dl>
<dt><a href="#reMap">reMap(n, start, stop, newStart, newStop, [withinBounds])</a> ⇒ <code>Number</code></dt>
<dd><p>Maps a given range from a specific iterator to a new range.</p>
<p>Credit to RoyallyFlushed (<a href="https://www.roblox.com/users/profile?username=RoyallyFlushed">https://www.roblox.com/users/profile?username=RoyallyFlushed</a>) for the code!!! [<a href="https://devforum.roblox.com/t/lua-map-command/215342%5D">https://devforum.roblox.com/t/lua-map-command/215342]</a></p>
</dd>
<dt><a href="#lerp">lerp(start, end, amt)</a> ⇒ <code>Number</code></dt>
<dd><p>returns the interpolated version inputed range by an amount between 0 and 1. (can go above or below 0 - 1, but not recommended)</p>
</dd>
<dt><a href="#toBytesInt32">toBytesInt32(num)</a> ⇒</dt>
<dd></dd>
<dt><a href="#isXMLTag">isXMLTag(xml_Tag)</a> ⇒ <code>Boolean</code></dt>
<dd><p>Check if the xml_Tag is the parse-able/parsed XML Tag</p>
</dd>
<dt><a href="#isItem">isItem(item)</a> ⇒ <code>Boolean</code></dt>
<dd><p>check if the item is the Item type</p>
</dd>
<dt><a href="#convertValidInstance">convertValidInstance(instance)</a> ⇒ <code>Instance</code></dt>
<dd><p>converts a referent id, item, or</p>
</dd>
<dt><a href="#findFirstItemByClassName">findFirstItemByClassName(itemList, className, parent)</a> ⇒ <code>null</code> | <code>Item</code></dt>
<dd><p>Finds the first instance in &#39;itemList&#39; with the same class as &#39;className&#39;</p>
</dd>
<dt><a href="#convertItemToInstance">convertItemToInstance(item, parent, options)</a> ⇒ <code>Instance</code> | <code>Item</code></dt>
<dd></dd>
</dl>

<a name="reMap"></a>

## reMap(n, start, stop, newStart, newStop, [withinBounds]) ⇒ <code>Number</code>
Maps a given range from a specific iterator to a new range.

Credit to RoyallyFlushed (https://www.roblox.com/users/profile?username=RoyallyFlushed) for the code!!! [https://devforum.roblox.com/t/lua-map-command/215342]

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| n | <code>Number</code> |  | The number you want to map |
| start | <code>Number</code> |  | The starting number of the original range |
| stop | <code>Number</code> |  | The ending number of the original range |
| newStart | <code>Number</code> |  | The starting number of the new range |
| newStop | <code>Number</code> |  | The ending number of the new range |
| [withinBounds] | <code>Boolean</code> | <code>false</code> | Is forced to be inbetween the new range or not. [Defult: false] |

<a name="reMap..value"></a>

### reMap~value : <code>Number</code>
The calulated re-map (Not constrained)

**Kind**: inner property of [<code>reMap</code>](#reMap)  
<a name="lerp"></a>

## lerp(start, end, amt) ⇒ <code>Number</code>
returns the interpolated version inputed range by an amount between 0 and 1. (can go above or below 0 - 1, but not recommended)

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| start | <code>Number</code> | The starting number in the range. |
| end | <code>Number</code> | The ending number in the range. |
| amt | <code>Number</code> | the amount you want to interpolate between 0 and 1. (can go above or below 0 - 1, but not recommended) |

<a name="toBytesInt32"></a>

## toBytesInt32(num) ⇒
**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| num | <code>Number</code> | the number you want to convert |

<a name="isXMLTag"></a>

## isXMLTag(xml_Tag) ⇒ <code>Boolean</code>
Check if the xml_Tag is the parse-able/parsed XML Tag

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| xml_Tag | <code>\*</code> | The object to check |

<a name="isItem"></a>

## isItem(item) ⇒ <code>Boolean</code>
check if the item is the Item type

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| item | <code>\*</code> | The object to check |

<a name="convertValidInstance"></a>

## convertValidInstance(instance) ⇒ <code>Instance</code>
converts a referent id, item, or

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| instance | <code>String</code> \| <code>Item</code> \| <code>Instance</code> | the instance you want to convert |

<a name="findFirstItemByClassName"></a>

## findFirstItemByClassName(itemList, className, parent) ⇒ <code>null</code> \| <code>Item</code>
Finds the first instance in 'itemList' with the same class as 'className'

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| itemList | <code>Array.&lt;Item&gt;</code> | A list of Item objects |
| className | <code>String</code> | The name of the className |
| parent | <code>String</code> \| <code>Item</code> \| <code>Instance</code> | The item's parent |

<a name="convertItemToInstance"></a>

## convertItemToInstance(item, parent, options) ⇒ <code>Instance</code> \| <code>Item</code>
**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| item | <code>Item</code> | The Item you want convert |
| parent | <code>String</code> \| <code>Item</code> \| <code>Instance</code> | The item's parent |
| options | <code>Object</code> | extra options |

