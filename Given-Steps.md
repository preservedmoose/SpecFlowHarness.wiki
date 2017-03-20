Below is some example code, mainly taken from the the FunctionalTests test project.

<a name='GivenSteps'></a><h2>A.1. Given Steps</h2>

An example of a simple **Given** step is shown below, with annotations providing explanation.

![ss](https://cloud.githubusercontent.com/assets/26547539/24111211/7fcb55cc-0d74-11e7-9fcd-87214099fa5e.png)

This step does not pass a table, although it often will, but passes some other parameters.
The CycleType is a class, the YearMonth is a struct and the DateTime is a value type.
There are transforms created to handle parsing these when provided with the string from SpecFlow.

	[StepArgumentTransformation(@"(.+) cycle")]
	public CycleType TransformCycleType(string value)
	{
		var converter = _container.Resolve<IConverter>();

		var cycleType = converter.ToObjectStatic<CycleType>(value);
		return cycleType;
	}

	[StepArgumentTransformation(@"(.+)")]
	public YearMonth TransformAnyYearMonth(string value)
	{
		var converter = _container.Resolve<IConverter>();

		var yearMonth = converter.ToObject<YearMonth>(value);
		return yearMonth;
	}

As can be seen, the cycle type has an extra part and filters off the “ cycle” part of the text.
The DateTime is parsed by the library as there is a built in override for that.

	[StepArgumentTransformation(@"(.+)")]
	public DateTime TransformTo_DateTime(String fromValue)
	{
		var toValue = _converter.ToValue<DateTime>(fromValue);
		return toValue;
	}

There are also handlers for *Boolean, Int16, Int32, Int64, Single, Double* and *Decimal*.
There is also support for lists of these values, including an extra one for lists of type *String*.

<a name='WhenSteps'></a><h2>A.2. When Steps</h2>

An example of a simple When step is shown below, with annotations providing explanation.

![ss](https://cloud.githubusercontent.com/assets/26547539/24111213/823d0dd2-0d74-11e7-9641-f04643a59127.png)

This step shows how to pass the table from SpecFlow and have it translated by the library to our type.
This will only work if the requested type is an *IReadOnlyCollection* as that is the only currently supported implementation.
As a table generally represents an unordered set of data, this works well.
It may be extended to support an *IReadOnlyList* at some time in the future.

<a name='ThenSteps'></a><h2>A.3. Then Steps</h2>

An example of a simple **Then** step is shown below, with annotations providing explanation.

![ss](https://cloud.githubusercontent.com/assets/26547539/24111217/8424e4da-0d74-11e7-9d86-a1645475e9ba.png)

The `expectedRows` are those shown in the SpecFlow and then we need to query the system to get the actual data (we may have this already if we stored it during the **When** step).
These will need to be converted to the same type using some custom logic that we will put inside the class.
This will give us the `actualRows` for us to compare using the library extension method `CompareTo`.
If we wish to compare data in the same order then we can use the `OrderedCompareTo` method.

For the example above, the code in the `StepTestResultRow` class, that performs the conversion from the supplied system data `TestResult` class to the desired `StepTestResultRow` class, looks like this:

![ss](https://cloud.githubusercontent.com/assets/26547539/24111204/7d5cf584-0d74-11e7-8169-b1c0f161bbad.png)

All of the values from the *TestResult* class are string and, as can be seen, there are inbuilt helper methods in the library to help with converting these to the types that exist in the *StepTestResultRow* class.
This includes all base types and enums and also extends to any structs or classes that implement the *IConvertibleFromString* interface (*YearMonth* is a struct; *CycleType* is a class).
This is a fairly complete list of all string conversions to values, enums, structs, classes and lists of these.

As this code is inside the *StepTestResultRow* class, it can access all of the properties that have private setters.
It also means that the conversion code can be readily found by developers.

<a name='StepRowDerivedClasses'></a><h2>A.4. StepRow Derived Classes</h2>

There are some rules around the construction of the classes that are used for passing tables from the SpecFlow to the **Given**/**When**/**Then** steps.

![ss](https://cloud.githubusercontent.com/assets/26547539/24111198/7a40d3d4-0d74-11e7-8c50-3d6eb37e2601.png)

Although, in the example above, there are many *String* fields, we would normally expect to use specific types (there is one, the **Count** property), which is why we expose so many string converters in the library (look at the previous diagram).
As can be seen, strings currently need to be non-null for the comparison logic to work as expected.

In this example, the class is used in a **Then** step, which is why it implements the `Convert` method, and needs to be able to perform a comparison of two sets.
To be able to do this, it is necessary to implement the `IEquatable` interface and the `Equals` method; the compiler will not allow the class to be used for this purpose without it (the `CompareTo` extension method will not be callable).

Normally, when implementing the `IEquatable` interface, it is suggested to also override these methods too:

	public override bool Equals(object obj)
	public override int GetHashCode()

However, the library is written in such a way that these are never used and are therefore unnecessary,

<a name='Summary'></a><h2>A.5. Summary</h2>

These are the key settings that we should set for a *StepRow* derived class:

1. The `[Binding]` attribute is essential for SpecFlow to know that this class can be used for tables.
2. It is necessary to derive from the `StepRow` base class and also to pass the class name to it.
This is the core class for the library and it is necessary to pass the class, as a generic, because much of the code works using reflection and it needs to understand what the type is in order to parse the table data into it in a strongly typed manner.
3. The class should be marked as `sealed`.
This is both logical and good practise, as the class may be compared.
4. The properties should be `private set`.
This class should be an immutable object.
5. To use the class in a **Then** step, it will be necessary to implement the `IEquatable` interface.
The `Equals` method can just call the helper method to do the work using reflection.
6. Strings should be initialised to `string.Empty`.
Any conversions should check and set the strings to `string.Empty`.
Therefore the strings will never be null and the comparison logic will work as expected.
