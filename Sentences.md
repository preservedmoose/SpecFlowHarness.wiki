We often pass variables on the sentence that we are using and the library extends help in this regard.

	And we test Timely cycle and 2015-07 period for time 2015-07-06 14:10

This means that there are parameters that we should check in the receiving step definition.
In this scenario, we would have step definition code like the following:

```csharp
	[When(@"we test (.+?) and (.+?) for time (.+?)")]
	public void When_WeTestCycleAndYearMonthAndTime(CycleType cycleType, YearMonth yearMonth, DateTime dateTime)
	{
		SetCurrentCulture();
		...
		cycleType.Should().NotBeNull("The Cycle Type was not found!");
		yearMonth.Should().NotBeNull("The Year Month was not found!");
		dateTime.Should().NotBe(DateTime.MinValue, "The DateTime was not set!");
	}
```

Using fluent assertions, we can validate the data passed in to catch errors early to make sure that they are valid before we start calling code.

In the case of the *YearMonth* parameter, the SpecFlow code has no way of knowing how to parse the data.
We can use the library to help us here and also the core SpecFlow functionality.
The feature can be extended in the Transforms.cs file, as follows:

```csharp
	[StepArgumentTransformation(@"(.+)")]
	public YearMonth TransformAnyYearMonth(string value)
	{
		var converter = _container.Resolve<IConverter>();

		var yearMonth = converter.ToObject<YearMonth>(value);
		return yearMonth;
	}
```

The ability to have SpecFlow handle these types is built in, but we can use the the library to handle the actual parsing of the data, so that it is consistent with how we parse tables, for example.

There are a series of built in handlers in the library that were created to help with this.
For the *YearMonth* example, it worked because it implemented the *IConvertibleFromString* interface.
However, there are implementations for all types supported by the library by use of the Converter class.
E.g.

```csharp
	[When(@"we have these integers: (.+)")]
	public void When_WeHaveTheseStrings(IReadOnlyCollection<int> values)
```

We do not need to do anything here as the code for this conversion is already implemented and we will receive the list with data parsed as we would expect.
