These are the key settings that we should set for a *StepRow* derived class:

1. The
````csharp
[Binding]
````
 <span style="color:blue">[Binding]</span>`` attribute is essential for SpecFlow to know that this class can be used for tables.
2. It is necessary to derive from the `StepRow` base class and also to pass the class name to it.
This is the core class for the library and it is necessary to pass the class, as a generic, because much of the code works using reflection and it needs to understand what the type is in order to parse the table data into it in a strongly typed manner.
3. The class should be marked as `sealed`.
This is both logical and good practise, as the class may be compared.
4. The properties should be `private set`.
This class should be an immutable object.
5. Strings should be initialised to `string.Empty`.
Any conversions should check and set the strings to `string.Empty`.
Therefore the strings will never be null and the comparison logic will work as expected.
6. To use the class in a **Then** step, it will be necessary to implement the `IEquatable` interface.
The `Equals` method can just call the helper method to do the work using reflection.
