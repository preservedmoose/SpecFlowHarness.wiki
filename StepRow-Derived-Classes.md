There are some rules around the construction of the classes that are used for passing tables from the SpecFlow to the **Given**/**When**/**Then** steps.

![ss](https://cloud.githubusercontent.com/assets/26547539/24111198/7a40d3d4-0d74-11e7-8c50-3d6eb37e2601.png)

Although, in the example shown in the **Then Steps** documentation, there are many *String* fields but only one *Int32* field (the *Count* property), we would normally expect to use lots of specific types.
Consequently, we have exposed many string converters in the library (as can be seen on the diagram above).

*Remember that strings currently need to be non-null for the comparison logic to work as expected.*

In this example, the class is used in a **Then** step, which is why it implements the `Convert` method, and needs to be able to perform a comparison of two sets.
To be able to do this, it is necessary to implement the `IEquatable` interface and the `Equals` method; the compiler will not allow the class to be used for this purpose without it (the `CompareTo` extension method will not be callable).

## Overkill:

Normally, when implementing the `IEquatable` interface, it is suggested to also override these methods too:

```csharp
public override bool Equals(object obj)
public override int GetHashCode()
```

However, the library is written in such a way that these are *never* used and this is therefore unnecessary.
