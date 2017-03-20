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

```csharp
public interface IConvertibleFromString<TP> where TP : new()
public interface IConvertibleStaticFromString<TP> where TP : new()
```

This is expected to be a case-sensitive parse of a string to an object of the represented class.
The first interface, which is the preferred approach, has this method:

```csharp
Boolean TryParse(String value);
```

Here, the base class will create an object of the specified type (using the default constructor) and then call this method to parse the value into this object.
The second interface, which may sometimes be required, has this method:

```csharp
Boolean TryParse(String value, out TP result);
```

This works slightly differently in that it is used when we expect to return a different object than the one created.
So, the base class will create an object of the specified type and then call this method on that object, but will expect a different object to be returned.
This is useful in scenarios where we have predefined static objects that we wish to return.

By implementing one of these interfaces it is possible to define the class in the step row class and have the code automatically parse any string in the table to this given class.

```csharp
public YearMonth YearMonthValue { get; private set; }
```

This is a similar approach to that used for Enums or Strings, as shown above, and allows us to handle any object (structs or classes) in the same way.

For an Object of *CycleTypes* we might have...

* Timely

(multiple)
* Timely, Evening
