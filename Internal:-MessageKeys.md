`MessageKey` is generated for subscriber and the `MessageRecord`. These keys are used to compare if a message should be posted to any particular subscriber. 

The key encompasses all the attributes of a key which are 
|Attribute|Type|Purpose|
|---------|----|-------|
|Message Type|`Class<?>`|Differentiates messages by type|
|Source Type|`Class<?>`|Selects subscribers by source-type|
|Source Instance|`Object`|Selects subscribers by specific source-instance|
|Source Qualifier|`Annotation`|A qualifier used for *source-instance* injection|
|Source Qualifier Type|`Class<? extends Annotation>`|A qualifier used by poster to add a source qualifier|
|Is Source Optional|boolean|Selects subscribers for source injection either as optional or required|
