An example of a simple **Given** step is shown below, with annotations providing explanation.

![ss](https://cloud.githubusercontent.com/assets/26547539/24111211/7fcb55cc-0d74-11e7-9fcd-87214099fa5e.png)

In this example, the step does not pass a table (although it often will) but passes some other parameters.
The **CycleType** is a *class*, the **YearMonth** is a *struct* and the **DateTime** is a *value* type.
There are transforms created to handle parsing these when provided with the string from SpecFlow.

```csharp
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
```

As can be seen, the cycle type has an extra part and filters off the “ cycle” part of the text.
The DateTime is parsed by the library as there is a built in override for that.

```csharp
[StepArgumentTransformation(@"(.+)")]
public DateTime TransformTo_DateTime(String fromValue)
{
	var converter = _container.Resolve<IConverter>();

	var toValue = _converter.ToValue<DateTime>(fromValue);
	return toValue;
}
```

There are also handlers for *Boolean, Int16, Int32, Int64, Single, Double* and *Decimal*.
There is also support for lists of these values, including an extra one for lists of type *String*.
