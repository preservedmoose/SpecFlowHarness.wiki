We now have a simpler way to ensure that there is proper data validation on our classes and that our classes are free to use the correct types and have a good naming convention.

The problem that we were addressing was that there was not a standardised way to deal with data types, possibly leading to name confusion, errors due to lack of nullity checks and messy conversion code.
All of these issues can now be avoided by following the type standards described in the section 2 of this document and avoiding using the Table class directly.

Using the new library, the code should be clearer and all conversions should be performed the same way.

* all of the conversion errors are being collated and returned and it requires little effort on our part
* no longer required to perform multiple iterations to find all conversion and data errors
* no nullable types for enumerations or integers, so no need for null checks

So, we end up with cleaner and more legible code that is strongly typed.
This should make it easier for us to use and passes off the pain of conversion to the base class.
