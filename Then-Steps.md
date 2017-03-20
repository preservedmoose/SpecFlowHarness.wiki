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
