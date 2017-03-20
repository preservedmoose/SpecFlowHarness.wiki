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

