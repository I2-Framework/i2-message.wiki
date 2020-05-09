`MessageKey` is generated for subscriber and the `MessageRecord`. These keys are used to compare if a message should be posted to any particular subscriber. 

The key encapsulates all the attributes of a key which are defined as follows

|Usecase|Attribute|Type|Purpose|
|-------|---------|----|-------|
|P, S|*msgType*|`Class<?>`|Differentiates messages by type|
|S|*srcType*|`Class<?>`|Selects subscribers by source-type|
|P|*srcInst*|`Object`|Selects subscribers by specific source-instance|
|P, S|*srcQualifier*|`Annotation`|A qualifier used for *source-instance* injection|
|P|*srcQualifierType*|`Class<? extends Annotation>`|A qualifier used by poster to add a source qualifier|
|S|*srcIsOptional*|`boolean`|Selects subscribers for source injection either as optional or required|
> **Note:** where *P* is for posting a message and *S* is for subscriber

## Subscriber to Message Matching State Machine
So the `MessageKey` keys are used to match zero or more *subscribers* with a *message*. Both the *subscriber* and the *message* have keys which simply use `MessageKey.equals(MessageKey key)` to see if they match.

**Table describing all possible states for a subscriber, when they receive a message:**
|msgType|srcType|srcInst|srcQ|srcQType|srcOptional|MessageRecord|Match?|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|:heavy_check_mark:|