An example of a simple When step is shown below, with annotations providing explanation.

![ss](https://cloud.githubusercontent.com/assets/26547539/24111213/823d0dd2-0d74-11e7-9641-f04643a59127.png)

This step shows how to pass the table from SpecFlow and have it translated by the library to our type.
This will only work if the requested type is an *IReadOnlyCollection* as that is the only currently supported implementation.
As a table generally represents an unordered set of data, this works well.
It may be extended to support an *IReadOnlyList* at some time in the future.
