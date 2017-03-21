We can use some predefined naming conventions here to simplify things.

Name|Definition
----|----------
Id		|the actual database Id of an object
Key		|a field that will be used to look up data in a collection (most likely to get the Id)
Tag		|just an identifier so that we can reference it elsewhere
Date	|a date field that should be specified in ISO 8601 format (yyyy-MM-dd)
Is …	|a boolean field

The Key column is generally used to identify a key in a dictionary when we wish to pass data between steps.
Unlike with databases, it makes sense for us to use a string for the key to allow the freedom for the builder of the feature to use anything that they want in there as a tag.  This will then create keys with names that are unique in the feature, so that any bugs where steps are referencing the wrong fields do not pass the test by mistake.
If these were numeric, it is likely that the same values would be used for different objects (e.g, these would likely be assigned 1, 2, 3... and therefore there would be keys for different steps with the same values).

For the names of columns, it is good practise to use full names, as space is not really an issue.  Also, and very importantly, these feature files are meant to be readable by less technical people (the business), so it makes sense to use as clear a naming approach as possible, avoiding acronyms and abbreviations.

Here are some examples of names that should be changed to be clearer:

Name|Clearer Name
----|------------
K			|Key
Loc			|Location
Qty			|Quantity
TLA		|Three Lettered Acronym
Created By	|Creator*
Start/End	|Start/Finish**

* standardise on use of a noun, for consistency - who was it “Created By”? By the ”Creator”.
* The pairing of terms is normally Start/Finish or Begin/End.

