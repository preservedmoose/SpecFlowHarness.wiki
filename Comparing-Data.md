It is common in **Then** steps to have a call to retrieve some data from the system and then compare these results with the data that we passed in to the method as a SpecFlow table.

However, with our new strongly typed approach, we no longer have a SpecFlow table and cannot lever the current approach of calling the `table.CompareToSet(T)` method.

We would generally convert the returned data to a custom class, a class that represents the table being passed in, and then use this class for the table comparison call.
We need to do this same step, but using our new class, and then compare this with the data we passed in.
We have a specific method in the base class for this.

The conversion should be fairly simple as we have these helper methods for converting strings to types.

Single values:

* *Converter.Instance*.**ToValue**<TValue>(String fromValue)
* *Converter.Instance*.**ToEnum**<TValue>(String fromValue)
* *Converter.Instance*.**ToObject**<TValue>(String fromValue)
* *Converter.Instance*.**ToObjectStatic**<TValue>(String fromValue)

Multiple values:

* *Converter.Instance*.**ToValues**<TValue>(String fromValues)
* *Converter.Instance*.**ToEnums**<TValue>(String fromValues)
* *Converter.Instance*.**ToObjects**<TValue>(String fromValues)
* *Converter.Instance*.**ToObjectsStatic**<TValue>(String fromValues)

Consequently, we can create the following code in the *StepTestResultRow* class.

```csharp
public static IReadOnlyCollection<StepTestResultRow> Convert(IReadOnlyCollection<TestResult> rows)
{
	var results = rows.Select(row => new StepTestResultRow
	{
		IsFixed = Converter.Instance.ToValue<Boolean>(row.IsFixed),

		MinimumQuantity = Converter.Instance.ToValue<Int32>(row.MinimumQuantity),
		MaximumQuantity = Converter.Instance.ToValue<Int32>(row.MaximumQuantity),

		StartDate = Converter.Instance.ToValue<Int32>(row.StartDate),
		FinishDate = Converter.Instance.ToValue<Int32>(row.FinishDate),

		Key = row.Key ?? String.Empty,
		Description = row.Description ?? String.Empty
	}).ToList();

	return results;
}
```

The method is declared as *static* as it needs to parse a collection of the type 

The conversion methods take into account the need to handle commas in numbers, ‘Yes” for boolean true and other settings, as per the normal working of the base class when parsing tables.

Then we need to be able to compare it.
To do this, we need to implement the *IEquatable* interface.

```csharp
public sealed class StepTestResultRow : StepRow<StepTestResultRow>, IEquatable<StepTestResultRow>
{
	...
	public bool Equals(StepTestResultRow other)
	{
		var isEqual = HelperEquals(other);
		return isEqual;
	}
	... 
}
```

The helper method uses reflection to work out what fields to compare and also takes into account what fields were actually used in the SpecFlow.
In this case, if we only had a table with the two date fields, it would only check for equality with those, not all of the fields for the class.

**Note:** when using strings, because we set them to *String.Empty* in the constructor and then make sure any conversion always results in a non-null string, they can just be a direct comparison inside the helper.

In our step definition code, where we wish to perform the actual check, all we have to do is make this call:

```csharp
[Then(@"we have these test results:")]
public void Then_WeHaveTheseTestResults(IReadOnlyCollection<StepTestResultRow> expectedRows)
{
	SetCurrentCulture();

	// compare with data from the system
	var testData = …<get data from the system>;
	var actualRows = StepTestResultRow.Convert(testData);

	// call the comparator to compare our two sets
	expectedRows.CompareTo(actualRows);
}
```

If the data does not match then the comparator will throw an exception passing the two collections back as a string representation of a table, in a similar fashion to what we have come to expect from SpecFlow.

The code shows the unordered comparison **CompareTo** here, but there is also an unordered comparison **OrderedCompareTo** that can be used, where required.
After the initial effort of creating the class and associated logic, using the class is very simple.
