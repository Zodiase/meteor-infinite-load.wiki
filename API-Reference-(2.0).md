## Classes

<dl>
<dt><a href="#InfiniLoadBase">InfiniLoadBase</a></dt>
<dd><p>Common interface shared by both client and server code.
For inheritance only, should not be instantiated directly.</p>
</dd>
<dt><a href="#InfiniLoadClient">InfiniLoadClient</a> ⇐ <code><a href="#InfiniLoadBase">InfiniLoadBase</a></code></dt>
<dd><p>Client side interface for loading collection data incrementally.</p>
</dd>
<dt><a href="#InfiniLoadServer">InfiniLoadServer</a> ⇐ <code><a href="#InfiniLoadBase">InfiniLoadBase</a></code></dt>
<dd><p>Server side interface for loading collection data incrementally.</p>
</dd>
</dl>

<a name="InfiniLoadBase"></a>

## InfiniLoadBase
Common interface shared by both client and server code.
For inheritance only, should not be instantiated directly.

**Kind**: global class  

* [InfiniLoadBase](#InfiniLoadBase)
    * [new InfiniLoadBase(collection, [options])](#new_InfiniLoadBase_new)
    * _instance_
        * [.originalCollection](#InfiniLoadBase+originalCollection) ⇒ <code>Mongo.Collection</code>
        * [.id](#InfiniLoadBase+id) ⇒ <code>String</code>
        * [.collectionName](#InfiniLoadBase+collectionName) ⇒ <code>String</code>
    * _static_
        * [.getInstanceCollectionName(collectionName, instanceId)](#InfiniLoadBase.getInstanceCollectionName) ⇒ <code>String</code>
        * [._registerInstance(instance)](#InfiniLoadBase._registerInstance)
    * _inner_
        * [~CommonOptions](#InfiniLoadBase..CommonOptions) : <code>Object</code>

<a name="new_InfiniLoadBase_new"></a>

### new InfiniLoadBase(collection, [options])
Common constructor shared by both client and server code.


| Param | Type | Description |
| --- | --- | --- |
| collection | <code>Mongo.Collection</code> | The collection this InfiniLoad instance belongs to. |
| [options] | <code>[CommonOptions](#InfiniLoadBase..CommonOptions)</code> | Optional configurations. |

<a name="InfiniLoadBase+originalCollection"></a>

### infiniLoadBase.originalCollection ⇒ <code>Mongo.Collection</code>
Returns the collection this InfiniLoad instance belongs to.

**Kind**: instance property of <code>[InfiniLoadBase](#InfiniLoadBase)</code>  
<a name="InfiniLoadBase+id"></a>

### infiniLoadBase.id ⇒ <code>String</code>
Returns the ID of this InfiniLoad instance.
IDs are unique for each collection they belong to.

**Kind**: instance property of <code>[InfiniLoadBase](#InfiniLoadBase)</code>  
<a name="InfiniLoadBase+collectionName"></a>

### infiniLoadBase.collectionName ⇒ <code>String</code>
Returns the name of the dedicated collection for this InfiniLoad instance.

**Kind**: instance property of <code>[InfiniLoadBase](#InfiniLoadBase)</code>  
<a name="InfiniLoadBase.getInstanceCollectionName"></a>

### InfiniLoadBase.getInstanceCollectionName(collectionName, instanceId) ⇒ <code>String</code>
Returns the name of the dedicated collection for the specified InfiniLoad instance.

**Kind**: static method of <code>[InfiniLoadBase](#InfiniLoadBase)</code>  

| Param | Type | Description |
| --- | --- | --- |
| collectionName | <code>String</code> | Name of the collection this InfiniLoad instance belongs to. |
| instanceId | <code>String</code> | ID of this InfiniLoad instance. |

<a name="InfiniLoadBase._registerInstance"></a>

### InfiniLoadBase._registerInstance(instance)
Add the instance to the tracking list. Throws if it already exists.

**Kind**: static method of <code>[InfiniLoadBase](#InfiniLoadBase)</code>  

| Param | Type |
| --- | --- |
| instance | <code>[InfiniLoadBase](#InfiniLoadBase)</code> | 

<a name="InfiniLoadBase..CommonOptions"></a>

### InfiniLoadBase~CommonOptions : <code>Object</code>
Configurable options existing on both client side and server side.

**Kind**: inner typedef of <code>[InfiniLoadBase](#InfiniLoadBase)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| id | <code>String</code> | <code>&quot;default&quot;</code> | The ID of this instance unique within this collection. Case in-sensitive. |
| verbose | <code>Boolean</code> | <code>false</code> | Set to `true` to turn on the verbose mode. More logs will be spit out. |

<a name="InfiniLoadClient"></a>

## InfiniLoadClient ⇐ <code>[InfiniLoadBase](#InfiniLoadBase)</code>
Client side interface for loading collection data incrementally.

**Kind**: global class  
**Extends:** <code>[InfiniLoadBase](#InfiniLoadBase)</code>  

* [InfiniLoadClient](#InfiniLoadClient) ⇐ <code>[InfiniLoadBase](#InfiniLoadBase)</code>
    * [new InfiniLoadClient(collection, [options])](#new_InfiniLoadClient_new)
    * _instance_
        * [.rawCollection](#InfiniLoadClient+rawCollection) ⇒ <code>Mongo.Collection</code>
        * [.stats](#InfiniLoadClient+stats) ⇒ <code>[StatsDocument](#InfiniLoadServer..StatsDocument)</code>
        * [.limit](#InfiniLoadClient+limit) ⇒ <code>Number</code>
        * [.started](#InfiniLoadClient+started) ⇒ <code>Boolean</code>
        * [.ready](#InfiniLoadClient+ready) ⇒ <code>Boolean</code>
        * [.busy](#InfiniLoadClient+busy) ⇒ <code>Boolean</code>
        * [.originalCollection](#InfiniLoadBase+originalCollection) ⇒ <code>Mongo.Collection</code>
        * [.id](#InfiniLoadBase+id) ⇒ <code>String</code>
        * [.collectionName](#InfiniLoadBase+collectionName) ⇒ <code>String</code>
        * [.find()](#InfiniLoadClient+find)
        * [.findOne()](#InfiniLoadClient+findOne)
        * [.count()](#InfiniLoadClient+count) ⇒ <code>Number</code>
        * [.countMore()](#InfiniLoadClient+countMore) ⇒ <code>Number</code>
        * [.countNew()](#InfiniLoadClient+countNew) ⇒ <code>Number</code>
        * [.countTotal()](#InfiniLoadClient+countTotal) ⇒ <code>Number</code>
        * [.hasMore()](#InfiniLoadClient+hasMore) ⇒ <code>Boolean</code>
        * [.hasNew()](#InfiniLoadClient+hasNew) ⇒ <code>Boolean</code>
        * [.loadMore([amount])](#InfiniLoadClient+loadMore) ⇒ <code>Promise</code>
        * [.loadNew()](#InfiniLoadClient+loadNew) ⇒ <code>Promise</code>
        * [.setServerParameters(data)](#InfiniLoadClient+setServerParameters) ⇒ <code>Promise</code>
        * [.getServerParameters()](#InfiniLoadClient+getServerParameters) ⇒ <code>Object</code>
        * [.on(events, handler)](#InfiniLoadClient+on) ⇒ <code>[InfiniLoadClient](#InfiniLoadClient)</code>
        * [.off(events, handler)](#InfiniLoadClient+off) ⇒ <code>[InfiniLoadClient](#InfiniLoadClient)</code>
        * [.start([template])](#InfiniLoadClient+start) ⇒ <code>Promise</code>
        * [.sync()](#InfiniLoadClient+sync) ⇒ <code>Promise</code>
        * [.stop()](#InfiniLoadClient+stop) ⇒ <code>Promise</code>
    * _inner_
        * [~ClientOptions](#InfiniLoadClient..ClientOptions) : <code>Object</code>

<a name="new_InfiniLoadClient_new"></a>

### new InfiniLoadClient(collection, [options])
Creates a new client side InfiniLoad instance for a Mongo.Collection.


| Param | Type | Description |
| --- | --- | --- |
| collection | <code>Mongo.Collection</code> | The collection this InfiniLoad instance belongs to. |
| [options] | <code>[ClientOptions](#InfiniLoadClient..ClientOptions)</code> | Optional configurations. |

<a name="InfiniLoadClient+rawCollection"></a>

### infiniLoadClient.rawCollection ⇒ <code>Mongo.Collection</code>
Get the dedicated collection for this instance for this collection.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+stats"></a>

### infiniLoadClient.stats ⇒ <code>[StatsDocument](#InfiniLoadServer..StatsDocument)</code>
Get the stats document.
A reactive data source.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+limit"></a>

### infiniLoadClient.limit ⇒ <code>Number</code>
Get the current load limit.
A reactive data source.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+started"></a>

### infiniLoadClient.started ⇒ <code>Boolean</code>
Returns true if running and not stopping.
A reactive data source.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+ready"></a>

### infiniLoadClient.ready ⇒ <code>Boolean</code>
Returns true if data is ready.
A reactive data source.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+busy"></a>

### infiniLoadClient.busy ⇒ <code>Boolean</code>
Returns true if there are unresolved requests.
A reactive data source.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadBase+originalCollection"></a>

### infiniLoadClient.originalCollection ⇒ <code>Mongo.Collection</code>
Returns the collection this InfiniLoad instance belongs to.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadBase+id"></a>

### infiniLoadClient.id ⇒ <code>String</code>
Returns the ID of this InfiniLoad instance.
IDs are unique for each collection they belong to.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadBase+collectionName"></a>

### infiniLoadClient.collectionName ⇒ <code>String</code>
Returns the name of the dedicated collection for this InfiniLoad instance.

**Kind**: instance property of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+find"></a>

### infiniLoadClient.find()
Same as `Mongo.Collection.prototype.find`.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+findOne"></a>

### infiniLoadClient.findOne()
Same as `Mongo.Collection.prototype.findOne`.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+count"></a>

### infiniLoadClient.count() ⇒ <code>Number</code>
Return the number of documents that have been loaded.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+countMore"></a>

### infiniLoadClient.countMore() ⇒ <code>Number</code>
Return the number of old documents that have not been loaded yet.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+countNew"></a>

### infiniLoadClient.countNew() ⇒ <code>Number</code>
Return the number of new documents that have not been loaded yet.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+countTotal"></a>

### infiniLoadClient.countTotal() ⇒ <code>Number</code>
Return the number of all documents in the collection.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+hasMore"></a>

### infiniLoadClient.hasMore() ⇒ <code>Boolean</code>
Returns `true` if there are more old documents to load.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+hasNew"></a>

### infiniLoadClient.hasNew() ⇒ <code>Boolean</code>
Returns `true` if there are more new documents to load.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+loadMore"></a>

### infiniLoadClient.loadMore([amount]) ⇒ <code>Promise</code>
Load more old documents from server.
If this called before starting, an error will be thrown.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [amount] | <code>Number</code> | <code>0</code> | The amount to load. If omitted, the default amount would be used. |

<a name="InfiniLoadClient+loadNew"></a>

### infiniLoadClient.loadNew() ⇒ <code>Promise</code>
Load all new documents from server.
If this called before starting, an error will be thrown.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+setServerParameters"></a>

### infiniLoadClient.setServerParameters(data) ⇒ <code>Promise</code>
Set the parameters sent to the server side.
If used before starting, registering any ready callbacks will not take effect.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  

| Param | Type |
| --- | --- |
| data | <code>Object</code> | 

<a name="InfiniLoadClient+getServerParameters"></a>

### infiniLoadClient.getServerParameters() ⇒ <code>Object</code>
Get the last parameters received by the server.
The data returned is not necessarily the same as the value just set since
    the value may not have been received by the server yet.
A reactive data source.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+on"></a>

### infiniLoadClient.on(events, handler) ⇒ <code>[InfiniLoadClient](#InfiniLoadClient)</code>
Attach an event handler function for one or more events.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
**Returns**: <code>[InfiniLoadClient](#InfiniLoadClient)</code> - For chaining.  

| Param | Type | Description |
| --- | --- | --- |
| events | <code>String</code> | A list of space separated event names. |
| handler | <code>function</code> | The callback function. |

<a name="InfiniLoadClient+off"></a>

### infiniLoadClient.off(events, handler) ⇒ <code>[InfiniLoadClient](#InfiniLoadClient)</code>
Remove an event handler.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
**Returns**: <code>[InfiniLoadClient](#InfiniLoadClient)</code> - For chaining.  

| Param | Type | Description |
| --- | --- | --- |
| events | <code>String</code> | A list of space separated event names. |
| handler | <code>function</code> | The matching callback function. |

<a name="InfiniLoadClient+start"></a>

### infiniLoadClient.start([template]) ⇒ <code>Promise</code>
Start all the automations. If a template instance is provided, all the automations will be attached to it so they will be terminated automatically.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  

| Param | Type |
| --- | --- |
| [template] | <code>Blaze.TemplateInstance</code> | 

<a name="InfiniLoadClient+sync"></a>

### infiniLoadClient.sync() ⇒ <code>Promise</code>
Force a new subscription with the current settings.
This is useful for waiting previous server updates to propagate to client.
If this called before starting, an error will be thrown.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient+stop"></a>

### infiniLoadClient.stop() ⇒ <code>Promise</code>
Stop all the automations.

**Kind**: instance method of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
<a name="InfiniLoadClient..ClientOptions"></a>

### InfiniLoadClient~ClientOptions : <code>Object</code>
Configurable options for client side.

**Kind**: inner typedef of <code>[InfiniLoadClient](#InfiniLoadClient)</code>  
**Extends:** <code>[CommonOptions](#InfiniLoadBase..CommonOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| initialLimit | <code>Number</code> | <code>10</code> | The max number of documents to load on start. |
| limitIncrement | <code>Number</code> | <code>initialLimit</code> | The number of additional documents to load on `.loadMore()` by default. |

<a name="InfiniLoadServer"></a>

## InfiniLoadServer ⇐ <code>[InfiniLoadBase](#InfiniLoadBase)</code>
Server side interface for loading collection data incrementally.

**Kind**: global class  
**Extends:** <code>[InfiniLoadBase](#InfiniLoadBase)</code>  

* [InfiniLoadServer](#InfiniLoadServer) ⇐ <code>[InfiniLoadBase](#InfiniLoadBase)</code>
    * [new InfiniLoadServer(collection, [options])](#new_InfiniLoadServer_new)
    * _instance_
        * [.originalCollection](#InfiniLoadBase+originalCollection) ⇒ <code>Mongo.Collection</code>
        * [.id](#InfiniLoadBase+id) ⇒ <code>String</code>
        * [.collectionName](#InfiniLoadBase+collectionName) ⇒ <code>String</code>
    * _inner_
        * [~SubscribeOptions](#InfiniLoadServer..SubscribeOptions) : <code>Object</code>
        * [~SelectorFactory](#InfiniLoadServer..SelectorFactory) ⇒ <code>Object</code>
        * [~SortFactory](#InfiniLoadServer..SortFactory) ⇒ <code>Object</code>
        * [~FieldsFactory](#InfiniLoadServer..FieldsFactory) ⇒ <code>Object</code>
        * [~Affiliation](#InfiniLoadServer..Affiliation) : <code>function</code>
        * [~ServerOptions](#InfiniLoadServer..ServerOptions) : <code>Object</code>
        * [~SubscribeOptions](#InfiniLoadServer..SubscribeOptions) : <code>Object</code>
        * [~StatsDocument](#InfiniLoadServer..StatsDocument) : <code>Object</code>

<a name="new_InfiniLoadServer_new"></a>

### new InfiniLoadServer(collection, [options])
Creates a new server side InfiniLoad instance for a Mongo.Collection.


| Param | Type | Description |
| --- | --- | --- |
| collection | <code>Mongo.Collection</code> | The collection this InfiniLoad instance belongs to. |
| [options] | <code>[ServerOptions](#InfiniLoadServer..ServerOptions)</code> | Optional configurations. |

<a name="InfiniLoadBase+originalCollection"></a>

### infiniLoadServer.originalCollection ⇒ <code>Mongo.Collection</code>
Returns the collection this InfiniLoad instance belongs to.

**Kind**: instance property of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  
<a name="InfiniLoadBase+id"></a>

### infiniLoadServer.id ⇒ <code>String</code>
Returns the ID of this InfiniLoad instance.
IDs are unique for each collection they belong to.

**Kind**: instance property of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  
<a name="InfiniLoadBase+collectionName"></a>

### infiniLoadServer.collectionName ⇒ <code>String</code>
Returns the name of the dedicated collection for this InfiniLoad instance.

**Kind**: instance property of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  
<a name="InfiniLoadServer..SubscribeOptions"></a>

### InfiniLoadServer~SubscribeOptions : <code>Object</code>
**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestId | <code>String</code> | A unique identifier for each subscription request. |
| args | <code>Object</code> | Arguments passed to find option factories. |
| limit | <code>Number</code> | How many documents to return. |
| lastLoadTime | <code>Number</code> | Cut-off time between new and old documents.           This is tracked by the client so other parameters can be changed without moving the cut-off line. |
| quit | <code>Boolean</code> | Set to `true` to ask server to clean up subscription. |

<a name="InfiniLoadServer..SelectorFactory"></a>

### InfiniLoadServer~SelectorFactory ⇒ <code>Object</code>
Return dynamic selector object based on user info and client parameters.

**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>String</code> | The ID of the current user. |
| params | <code>Object</code> | Parameters set by client. |

<a name="InfiniLoadServer..SortFactory"></a>

### InfiniLoadServer~SortFactory ⇒ <code>Object</code>
Return dynamic sort object based on user info and client parameters.

**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>String</code> | The ID of the current user. |
| params | <code>Object</code> | Parameters set by client. |

<a name="InfiniLoadServer..FieldsFactory"></a>

### InfiniLoadServer~FieldsFactory ⇒ <code>Object</code>
Return dynamic fields object based on user info and client parameters.

**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>String</code> | The ID of the current user. |
| params | <code>Object</code> | Parameters set by client. |

<a name="InfiniLoadServer..Affiliation"></a>

### InfiniLoadServer~Affiliation : <code>function</code>
Use the add callback to add affiliated documents.

**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| doc | <code>Object</code> |  |
| add | <code>function</code> | Same as `this.added` in `Meteor.publish`; pass the collection name as the first parameter, document ID as the second, and the document as the third. |

<a name="InfiniLoadServer..ServerOptions"></a>

### InfiniLoadServer~ServerOptions : <code>Object</code>
Configurable options for server side.

**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  
**Extends:** <code>[CommonOptions](#InfiniLoadBase..CommonOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| selector | <code>Object</code> &#124; <code>[SelectorFactory](#InfiniLoadServer..SelectorFactory)</code> | <code>{}</code> | The selector object or a factory function for generating the selector object. |
| sort | <code>Object</code> &#124; <code>[SortFactory](#InfiniLoadServer..SortFactory)</code> | <code>{}</code> | The sort object or a factory function for generating the sort object. |
| fields | <code>Object</code> &#124; <code>[FieldsFactory](#InfiniLoadServer..FieldsFactory)</code> | <code>{}</code> | The fields object or a factory function for generating the fields object. |
| timeField | <code>String</code> &#124; <code>Object</code> | <code>{name: &quot;createTime&quot;, type: &quot;number&quot;}</code> | The name and type of the field used for temporal sorting.           If a `string` is provided, it is considered the name of the field and type is the default value `"number"`. |
| affiliation | <code>[Affiliation](#InfiniLoadServer..Affiliation)</code> | <code></code> | Use this function to add more documents to be published alongside. |
| slowdown | <code>Number</code> | <code>0</code> | How much time in milliseconds to wait before publishing data. |

<a name="InfiniLoadServer..SubscribeOptions"></a>

### InfiniLoadServer~SubscribeOptions : <code>Object</code>
**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| requestId | <code>String</code> | A unique identifier for each subscription request. |
| args | <code>Object</code> | Arguments passed to find option factories. |
| limit | <code>Number</code> | How many documents to return. |
| lastLoadTime | <code>Number</code> | Cut-off time between new and old documents.           This is tracked by the client so other parameters can be changed without moving the cut-off line. |

<a name="InfiniLoadServer..StatsDocument"></a>

### InfiniLoadServer~StatsDocument : <code>Object</code>
**Kind**: inner typedef of <code>[InfiniLoadServer](#InfiniLoadServer)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| subscriptionId | <code>String</code> | The ID of the subscription. |
| requestId | <code>String</code> | The unique identifier for the subscription request. |
| lastLoadTime | <code>Number</code> | Cut-off time between new and old documents. |
| latestDocTime | <code>Number</code> | The time field value of the latest document. |
| totalDocCount | <code>Number</code> | How many documents in the collection that match the find options. |
| newDocCount | <code>Number</code> | How many documents are above than the cut-off line. |
| oldDocCount | <code>Number</code> | How many documents are below than the cut-off line. |
| loadedDocCount | <code>Number</code> | How many documents are sent to the client. This value is never larger than the find limit. |
| selector | <code>Object</code> | The final selector object used in find. |
| sort | <code>Object</code> | The final sort object used in find. |
| fields | <code>Object</code> | The final fields object used in find. |
| limit | <code>Number</code> | The find limit. |
| serverArgs | <code>Object</code> | A copy of the server parameters received from client. |

