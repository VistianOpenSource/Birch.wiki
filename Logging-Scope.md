The differing sources of logging information within Birch can be turned on or off during the environment setup.

For example, to only see logging from the reflection and collections components, one would specify:

~~~~
builder.With(Settings.LoggingRules, new LoggingRulesList(){Rule.For(Categories.Reflection),Rule.For(Categories.Collections)});
~~~~

The current sources are:

* Reflection
* Host
* Transaction
* Primitives
* Collections
