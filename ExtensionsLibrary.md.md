<h1>SpecFlow Extension Library</h1>

* 1\. [Overview](#Overview)
* 2\. [Types](#Types)
* 3\. [Column Names](#ColumnNames)
* 4\. [Rules of Construction](#RulesOfConstruction)
* 5\. [Sentences](#Sentences)
* 6\. [Tables](#Tables)
    * 1\. [Comparing Data](#ComparingData)
* 7\. [Currently Supported Types](#CurrentlySupportedTypes)
* 8\. [OtherConsiderations](#OtherConsiderations)
* 9\. [Conclusion](#Conclusion)
* A\. [Code Examples](#CodeExamples)
    * 1\. [Given Steps](#GivenSteps)
    * 2\. [When Steps](#WhenSteps)
    * 3\. [Then Steps](#ThenSteps)
    * 4\. [StepRow Derived Classes](#StepRowDerivedClasses)
    * 5\. [Summary](#Summary)

<a name='Overview'></a><h1>1. Overview</h1>

The purpose of this document is to propose a standard way to use SpecFlow files so that we build a library of steps that are easily understood, are documented, and encourage code reuse and good practises.

These guidelines try and control this process so that it is much easier to find data issues and to make the SpecFlow files work more consistently and more easily.
A big part of this is the ability to identify errors in the file as early as possible.
Often, there are a lot of these files and there is a lot of business logic tied up in them, so it is easy to have data errors or invalid column names and so forth, if we do not have some kind of guideline to help us.

In the default SpecFlow library, the data is not checked when passed and there is not a consistent approach to handling data transfer from the feature file to the code.  This can lead to a lot of “noise” in the code as it is likely that strings or nullable types will be used to pass data from the feature file to the code, resulting in a lot of conversion code that may not have consistent implementation.
This lack of a standardised way to deal with data types may cause confusion and time and effort when working through feature files.

It is also really useful to be able to follow variables through all of the steps in a file.
That means that the column names must be consistent so that we can see how everything ties up.
If we can use a more consistent approach then that will help the feature file to be more legible and therefore easier for both the developers to follow and, importantly, for the product owners to read.

Particularly on larger projects, we can create many step files that have methods that we have documented and can be reused, allowing us to parse the data in a specific way and make things easier to implement and test.
The extension library provides tools that will help to find and highlight parse errors and inconsistencies for us during development and testing of the feature files.

<a name='Types'></a><h1>2. Types</h1>

One way to address the problem of identifying data issues early on is if we use types, where we can.
By default, the library uses a lot of strings to pass the table data and then additional parsing to the type needs to take place later.
But, ideally, we should really use types and have the data parsed at the point that we receive it.

Strings are the least favourite thing here.
Actually, it is very similar to databases in that we wish to avoid nulls, then avoid string, then… Using the best type for the data really helps us - Enums, for example, are excellent.

Therefore, it makes sense to avoid null entries and accept defaults as an indication that the value is not set.

Type | Default
-----|--------
Enum			|None
Boolean			|false
Int32/Int64		|0/0l
Single/Double	|0.0f/0.0d
Decimal			|0.0m
DateTime		|0001-01-01 or 0001-01-01 00:00:00 (DateTime.MinValue)
String			|“” (String.Empty)

As shown, we can also use enumerations (Enum) to handle specific custom types.
Ideally, these should always have a default value of `None` and then we can identify if they are set or not.

It is worth noting that the inbuilt SpecFlow method just ignores data that it cannot convert.
If we have an Int64 column and we leave it empty or put in some text, it will just ignore it (actually, it will try to parse it and fail, but will not error) and we will have the default value.
If we set a default value in the constructor of the class, it will be overridden and reset.

To get around these limitations, we have implemented a replacement base class that takes the table returned and parses it to our types.
It also performs validation and returns errors to us.
This way we can control how the data is converted and avoid the problems generated when we use the inbuilt SpecFlow `table.CreateSet<T>()`.

We also have problems when we wish to compare data using the inbuilt SpecFlow `table.CompareToSet(T)` method, and we have provided a custom solution to allow us to compare sets of data instead.

We therefore never need to use the SpecFlow Table class directly and can rely on our strongly typed base class to handle these issues for us instead.

<a name='ColumnNames'></a><h1>3. Column Names</h1>

We can use some predefined naming conventions here to simplify things.

Name|Definition
----|----------
Id		|the actual database Id of an object
Key		|a field that will be used to look up data in a collection (most likely to get the Id)
Tag		|just an identifier so that we can reference it elsewhere
Date	|a date field that should be specified in ISO 8601 format (yyyy-MM-dd)
Is …	|a boolean field

For the key, unlike with databases, it makes more sense to use a string to allow the freedom for the builder of the feature to use anything that they want in there as a tag.  This will then create keys with names that are unique in the feature, so that any bugs where steps are referencing the wrong fields do not pass the test by mistake.
If these were numeric, it is likely that the same values would be used for different objects.

For the names of columns, it is good practise to use full names, as space is not really an issue.  Also, and very importantly, these feature files are meant to be readable by less technical people (the business), so it makes sense to use as clear a naming approach as possible, avoiding acronyms and abbreviations.

Here are some examples of names that should be changed to be clearer:

Name|Clearer Name
----|------------
K			|Key
Loc			|Location
Qty			|Quantity
EPSQ		|Elapsed Scheduled Quantity
Created By	|Creator*
Start/End	|Start/Finish**

* standardise on use of a noun, for consistency - who was it “Created By”? By the ”Creator”.
* The pairing of terms is normally Start/Finish or Begin/End.

<a name='RulesOfConstruction'></a><h1>4. Rules of Construction</h1>

A feature file should always follow the same flow as the system.
If the system needs to create one thing before creating another, then the feature file should do the same.

**Background:** *Prepare the Scenario (for all scenarios)*

The Background section is a Given step that is executed for all Scenarios in a feature file.
This is useful when you have many scenarios that will require the same setup or object creation.

**Given:** *Prepare the Scenario*

The **Given** section denominates the set up for the test.

This includes everything that is a preparation for the test but is not part of the test itself.
A **Given** step should never use business rules.
It is understood that whatever is set up in this region already exists in the system and was validated by the correct test.
To do so, it should use a simulator to input data in the database.
The simulator should be a simple mapper from the step to the database, without business rules.

Where possible (and relevant), always use a direct construction of the data necessary.

**When:** *Test the System*

The **When** section is where you actually perform the test.

These are the steps that call the system so its behavior can be tested.

The behaviour of these steps must be the behavior of the system itself; not closely mimicked, not equal - it must BE the system under test.
As such, these steps should always try to call the actual code that is used in the system.
E.g. for a web site, it would call the controller or the exposed API.
In circumstances where this is not possible the system could call the service or class that would be used.
Always use the code that is actually used by the system (e.g. a Controller or API call).

**Then:** *Compare the results*

The **Then** section is where the results of the system output are tested.

These steps should get the result that was generated on the **When** steps and compare it to the table that you created on the .feature file.
As the validation step for the When statement, this should ideally use services directly for performance reasons.
However, it may make sense to call the code used by the system (e.g. a Controller or API call)  to get the results returned for a report or some other UI status information.
Just be careful that the Controller does not perform an action on the data, as this would be a When condition.

Creating names for these steps is not easy, but we should try and indicate how they do what they do.
Something like “we create these measurements” indicates that we are performing an action as part of the step.

For many of these steps we will follow them with a table.
Putting a colon at the end of the string is a simple and clear way to indicate this.

<a name='Sentences'></a><h1>5. Sentences</h1>

We often pass variables on the sentence that we are using and the library extends help in this regard.

	And we test Timely cycle and 2015-07 period for time 2015-07-06 14:10

This means that there are parameters that we should check in the receiving step definition.
In this scenario, we would have step definition code like the following:

	[When(@"we test (.+?) and (.+?) for time (.+?)")]
	public void When_WeTestCycleAndYearMonthAndTime(CycleType cycleType, YearMonth yearMonth, DateTime dateTime)
	{
		SetCurrentCulture();
		...
		cycleType.Should().NotBeNull("The Cycle Type was not found!");
		yearMonth.Should().NotBeNull("The Year Month was not found!");
		dateTime.Should().NotBe(DateTime.MinValue, "The DateTime was not set!");
	}

Using fluent assertions, we can validate the data passed in to catch errors early to make sure that they are valid before we start calling code.

In the case of the *YearMonth* parameter, the SpecFlow code has no way of knowing how to parse the data.
We can use the library to help us here and also the core SpecFlow functionality.
The feature can be extended in the Transforms.cs file, as follows:

	[StepArgumentTransformation(@"(.+)")]
	public YearMonth TransformAnyYearMonth(string value)
	{
		var converter = _container.Resolve<IConverter>();

		var yearMonth = converter.ToObject<YearMonth>(value);
		return yearMonth;
	}

The ability to have SpecFlow handle these types is built in, but we can use the the library to handle the actual parsing of the data, so that it is consistent with how we parse tables, for example.

There are a series of built in handlers in the library that were created to help with this.
For the *YearMonth* example, it worked because it implemented the *IConvertibleFromString* interface.
However, there are implementations for all types supported by the library by use of the Converter class.
E.g.

	[When(@"we have these integers: (.+)")]
	public void When_WeHaveTheseStrings(IReadOnlyCollection<int> values)

We do not need to do anything here as the code for this conversion is already implemented and we will receive the list with data parsed as we would expect.

<a name='Tables'></a><h1>6. Tables</h1>

When we pass the data to the step definition files, we need to use a structure or class.

	[Binding]
	public sealed class StepTestRow : StepRow<StepTestRow>
	{
		public Boolean IsFixed { get; private set; }

		public Int32 MinimumQuantity { get; private set; }
		public Int32 MaximumQuantity { get; private set; }

		public DateTime StartDate { get; private set; }
		public DateTime FinishDate { get; private set; }

		[Description("An identifier to be used in place of the actual Id generated by the database.")]
		public String Key { get; private set; }
		public String Description { get; private set; }

		public StepTestRow()
		{
			// set default values
			MinimumQuantity = 1000;

			// always default the strings to empty to avoid null checks
			Key = String.Empty;
			Description = String.Empty;
		}

		/// <summary>
		/// perform validation on some properties
		/// </summary>
		protected override void Validation()
		{
			Validate_DateTime(StartDate, s => s.StartDate);
			Validate_DateTime(FinishDate, s => s.FinishDate);
		}
	}

It is worth noting that we keep strings as empty strings and avoid nulls.
As there are private setters and we control the code in the class then we should never need to deal with null strings for our classes.

There are some key things to note here:

1. we mark the class with the *Binding* attribute so that SpecFlow has visibility of it.
2. we derive from our base class *StepRow* so that we can use the features it provides.
3. we pass in our class to the base class so that it knows how to map the SpecFlow table.
4. we mark the class as sealed because it will not be used as a base class for anything else.
5. we mark all of the public attributes as private set; because they should only be populated from the base class during parsing of the SpecFlow table and not be editable externally.

It is also worth noting that we can set default values without losing them.  This is in contrast to what would happen with the built in SpecFlow conversion tool.
We have created the class using fields in the new style, so both the names and the data types have been changed and these should be clearer.
We can even add a *[Description("")]* attribute to these and be clearer still, allowing us to parse this later and create documentation, if we wish.

Normally, we would pass a SpecFlow table to the method on the step definition file for the step we were handling.
However, we no longer need to do this as the base class handles this and the data conversion for us.  We just need to declare the class in the method.

	[Given(@"we create these tests:")]
	public void Given_WeCreateTheseTests(IReadOnlyCollection<StepTestRow> rows)
	{
		// code for this step
		...
	}

We are using an *IReadOnlyCollection* to pass in the table data and it must always be this for the library to be able to parse it.
A read-only collection was chosen because the items should not be altered and are not necessarily ordered; just sets of read-only data (i.e. a table).  This may be extended to support read-only lists too, in a future update.

During parsing of the class, there is a check to see if any columns in the table do not exist in the class and, if so, an exception is thrown.
There is also a check against *nullable* fields in the class.
Otherwise, the table is parsed into the set and any errors are added to the collections of each class.
Having parsed the table to the collection, any errors found in the collection (stored in the ParseErrors field) are collated so that we have all errors for all classes in the collection.
If these  exist, then a detailed exception is thrown with **ALL** of the errors found.

<a name='ComparingData'></a><h2>6.1. Comparing Data</h2>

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

The method is declared as *static* as it needs to parse a collection of the type 

The conversion methods take into account the need to handle commas in numbers, ‘Yes” for boolean true and other settings, as per the normal working of the base class when parsing tables.

Then we need to be able to compare it.
To do this, we need to implement the *IEquatable* interface.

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

The helper method uses reflection to work out what fields to compare and also takes into account what fields were actually used in the SpecFlow.
In this case, if we only had a table with the two date fields, it would only check for equality with those, not all of the fields for the class.

**Note:** when using strings, because we set them to *String.Empty* in the constructor and then make sure any conversion always results in a non-null string, they can just be a direct comparison inside the helper.

In our step definition code, where we wish to perform the actual check, all we have to do is make this call:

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

If the data does not match then the comparator will throw an exception passing the two collections back as a string representation of a table, in a similar fashion to what we have come to expect from SpecFlow.

The code shows the unordered comparison **CompareTo** here, but there is also an unordered comparison **OrderedCompareTo** that can be used, where required.
After the initial effort of creating the class and associated logic, using the class is very simple.

<a name='CurrentlySupportedTypes'></a><h1>7. Currently Supported Types</h1>

The library supports the following sets of values to be parsed.

**Boolean**

(case-insensitive)
* true
* false
* yes
* no

(multiple)
* yes, no, yes, no

**Int16** / **Int32** / **Int64**

* 1234
* 1,234

(multiple)
* 1234, 1235, 1236
* 1,234, 1,235, 1,236

**Single** / **Double** / **Decimal**

* 1234.567
* 1,234.567

(multiple)
* 1234.567, 1234.568, 1234.569
* 1,234.567, 1,234.568, 1,234.569

**DateTime**

There are these supported formats (ISO 8601) that can be parsed:

	“yyyy-MM-dd“
	“yyyy-MM-dd HH:mm“
	“yyyy-MM-dd HH:mm:ss“
	“yyyy-MM-dd HH:mm:ss.f“
	“yyyy-MM-dd HH:mm:ss.ff“
	“yyyy-MM-dd HH:mm:ss.fff“
	“yyyy-MM-dd HH:mm:ss.ffff“
	“yyyy-MM-dd HH:mm:ss.fffff“
	“yyyy-MM-dd HH:mm:ss.fffffff“
	“yyyy-MM-dd HH:mm:ss.ffffffff“

* 2017-02-17
* 2017-02-17 13:15
* 2017-02-17 13:15:33

(multiple)
* 2017-02-17, 2017-02-18, 2017-02-19
* 2017-02-17 13:15, 2017-02-17 13:16, 2017-02-17 13:17
* 2017-02-17 13:15:56, 2017-02-17 13:15:57, 2017-02-17 13:15:58

**String**

Support for strings is implicit.

* Stephen

(multiple)
* Stephen, David, Michael

**Enum**

The library supports any Enum and handles the direct conversion based on the entry names in the type.
If this is not found then the code will look for Description attributes attached to the names.
If these are found, the code will attempt to resolve the Enum using these strings.
For an Enum of *Colour* we might have...

* Blue

(multiple)
* Blue, Green, Yellow

**Object**

The library support objects of any class and defers the parsing logic to the class, as it will be an implementation specific to that particular class.
To handle this, there are two interfaces, of which one is expected to be implemented.

	public interface IConvertibleFromString<TP> where TP : new()
	public interface IConvertibleStaticFromString<TP> where TP : new()

This is expected to be a case-sensitive parse of a string to an object of the represented class.
The first interface, which is the preferred approach, has this method:

	Boolean TryParse(String value);

Here, the base class will create an object of the specified type (using the default constructor) and then call this method to parse the value into this object.
The second interface, which may sometimes be required, has this method:

	Boolean TryParse(String value, out TP result);

This works slightly differently in that it is used when we expect to return a different object than the one created.
So, the base class will create an object of the specified type and then call this method on that object, but will expect a different object to be returned.
This is useful in scenarios where we have predefined static objects that we wish to return.

By implementing one of these interfaces it is possible to define the class in the step row class and have the code automatically parse any string in the table to this given class.

	public YearMonth YearMonthValue { get; private set; }

This is a similar approach to that used for Enums or Strings, as shown above, and allows us to handle any object (structs or classes) in the same way.

For an Object of *CycleTypes* we might have...

* Timely

(multiple)
* Timely, Evening

<a name='OtherConsiderations'></a><h1>8. Other Considerations</h1>

### <a name='Validation'></a>Validation

The library supports limited validation on values.
This allows us to add errors to the ParseErrors list and pull all errors together at the end where we collate them together.
These methods check that the value was set (not equal to 0 or DateTime.MinValue).

* **Validate_Int32**(Int32 value, Expression<Func<TSR, Int32>> expression);
* **Validate_Int64**(Int64 value, Expression<Func<TSR, Int64>> expression);
* **Validate_Decimal**(Decimal value, Expression<Func<TSR, Decimal>> expression);
* **Validate_DateTime**(DateTime value, Expression<Func<TSR, DateTime>> expression);
* **Validate_String**(String value, Expression<Func<TSR, String>> expression);

### <a name='Conversion'></a>Conversion

When performing conversions in our Convert methods, we will need to take other objects and translate them to object of our class.
In particular, we will often need to convert strings to our properties (e.g. converting view models to our class).

To help with this, we have these conversion calls that will perform the translations:

Single values:

1. *Converter.Instance*.**ToValue**<TValue>(String fromValue)
2. *Converter.Instance*.**ToEnum**<TValue>(String fromValue)
3. *Converter.Instance*.**ToObject**<TValue>(String fromValue)
4. *Converter.Instance*.**ToObjectStatic**<TValue>(String fromValue)

Multiple values:

1. *Converter.Instance*.**ToValues**<TValue>(String fromValues)
2. *Converter.Instance*.**ToEnums**<TValue>(String fromValues)
3. *Converter.Instance*.**ToObjects**<TValue>(String fromValues)
4. *Converter.Instance*.**ToObjectsStatic**<TValue>(String fromValues)

Where

1. These methods parse any base type - **Boolean**, **Int32**, **Double**, **String**, **DateTime**…
2. These will parse any **Enum** using the *enum* or the *description*.
3. These will parse any **Object** (*struct* or *class*) that implements the *IConvertibleFromString* interface.
4. These will also parse any **Object** that requires a static implementation.

The converters will accept *null* or *empty string* and try to return a default value.

For **DateTime** types, there is an additional method that allows for custom formats, but the default should work in most cases.

5. *Converter.Instance*.**ToDateTime**(String fromValue, String format)

<a name='Conclusion'></a><h1>9. Conclusion</h1>

We now have a simpler way to ensure that there is proper data validation on our classes and that our classes are free to use the correct types and have a good naming convention.

The problem that we were addressing was that there was not a standardised way to deal with data types, possibly leading to name confusion, errors due to lack of nullity checks and messy conversion code.
All of these issues can now be avoided by following the type standards described in the section 2 of this document and avoiding using the Table class directly.

Using the new library, the code should be clearer and all conversions should be performed the same way.

* all of the conversion errors are being collated and returned and it requires little effort on our part
* no longer required to perform multiple iterations to find all conversion and data errors
* no nullable types for enumerations or integers, so no need for null checks

So, we end up with cleaner and more legible code that is strongly typed.
This should make it easier for us to use and passes off the pain of conversion to the base class.

<a name='CodeExamples'></a><h1>A. Code Examples</h1>

Below is some example code, mainly taken from the the FunctionalTests test project.

<a name='GivenSteps'></a><h2>A.1. Given Steps</h2>

An example of a simple **Given** step is shown below, with annotations providing explanation.

![ss](https://cloud.githubusercontent.com/assets/10927785/24000760/f1699398-0a3a-11e7-971a-ed746f221877.png)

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

![ss](https://cloud.githubusercontent.com/assets/10927785/24000761/f17e5634-0a3a-11e7-8dad-15e130ef8957.png)

This step shows how to pass the table from SpecFlow and have it translated by the library to our type.
This will only work if the requested type is an *IReadOnlyCollection* as that is the only currently supported implementation.
As a table generally represents an unordered set of data, this works well.
It may be extended to support an *IReadOnlyList* at some time in the future.

<a name='ThenSteps'></a><h2>A.3. Then Steps</h2>

An example of a simple **Then** step is shown below, with annotations providing explanation.

![ss](https://cloud.githubusercontent.com/assets/10927785/24000757/f13eddc4-0a3a-11e7-9c49-8c27ed0e90c3.png)

The `expectedRows` are those shown in the SpecFlow and then we need to query the system to get the actual data (we may have this already if we stored it during the **When** step).
These will need to be converted to the same type using some custom logic that we will put inside the class.
This will give us the `actualRows` for us to compare using the library extension method `CompareTo`.
If we wish to compare data in the same order then we can use the `OrderedCompareTo` method.

For the example above, the code in the `StepTestResultRow` class, that performs the conversion from the supplied system data `TestResult` class to the desired `StepTestResultRow` class, looks like this:

![ss](https://cloud.githubusercontent.com/assets/10927785/24000759/f12eceac-0a3a-11e7-9228-6710935db640.png)

All of the values from the *TestResult* class are string and, as can be seen, there are inbuilt helper methods in the library to help with converting these to the types that exist in the *StepTestResultRow* class.
This includes all base types and enums and also extends to any structs or classes that implement the *IConvertibleFromString* interface (*YearMonth* is a struct; *CycleType* is a class).
This is a fairly complete list of all string conversions to values, enums, structs, classes and lists of these.

As this code is inside the *StepTestResultRow* class, it can access all of the properties that have private setters.
It also means that the conversion code can be readily found by developers.

<a name='StepRowDerivedClasses'></a><h2>A.4. StepRow Derived Classes</h2>

There are some rules around the construction of the classes that are used for passing tables from the SpecFlow to the **Given**/**When**/**Then** steps.

![ss](https://cloud.githubusercontent.com/assets/10927785/24000758/f13f7252-0a3a-11e7-849e-252bae19d069.png)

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


