### <a name='Validation'></a>Validation

The library supports limited validation on values.
This allows us to add errors to the ParseErrors list and pull all errors together at the end where we collate them together.
These methods check that the value was set (not equal to 0, DateTime.MinValue or string.Empty).

* **ValidateValue**<TValue>(TValue value, Expression<Func<TStepRow, TValue>> expression);
* **ValidateEnum**<TEnum>(TEnum value, Expression<Func<TStepRow, TEnum>> expression);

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

Helpfully, the converters will accept *null* or *empty string* and try to return a default value.

For **DateTime** types, there is an additional method that allows for custom formats, but the default should work in most cases.

5. *Converter.Instance*.**ToDateTime**(String fromValue, String format)
