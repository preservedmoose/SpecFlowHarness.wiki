Welcome to the SpecFlowHarness wiki!

This project is a wrapper around SpecFlow to provide an enhanced and strongly typed implementation.

As feature files are just plain text files with business logic, this should help testing by providing ways to better capture errors in translation to types and allowing richer feature files.

Translation errors are a real problem in the core library as any errors are just ignored.

As to richer files, things like the use of separators in numbers "1,234,567" instead of "1234567", "Yes" or "No" instead of "true" or "false" and so forth help to make the file much more easily readable to the business.

There is also support for common functionality built in to the tool, which should reduce code conversion logic and keep a consistent approach to handling string to type conversions throughout a SpecFlow project.

For a full list of features, please consult the documentation.