`MessageKey` is generated for subscriber and the `MessageRecord`. These keys are used to compare if a message should be posted to any particular subscriber. 

The key encapsulates all the attributes of a key which are defined as follows
|Usecase|Attribute|Type|Purpose|
|-------|---------|----|-------|
|P, S|*Message Type*|`Class<?>`|Differentiates messages by type|
|S|*Source Type*|`Class<?>`|Selects subscribers by source-type|
|P|*Source Instance*|`Object`|Selects subscribers by specific source-instance|
|P, S|*Source Qualifier*|`Annotation`|A qualifier used for *source-instance* injection|
|P|*Source Qualifier Type*|`Class<? extends Annotation>`|A qualifier used by poster to add a source qualifier|
|S|*Is Source Optional*|`boolean`|Selects subscribers for source injection either as optional or required|
> **Note:** where *P* is for posting a message and *S* is for subscriber
