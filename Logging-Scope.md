The level of logging information can be controlled within Birch.

Different sources of logging information within Birch can be turned on or off during the environment setup.

For example, to only see logging from the reflection and collections components, one would specify:

~~~~
builder.With(Settings.LoggingRules, new LoggingRulesList().Add(Rule.For(Categories.Reflection,true)).Add(Rule.For(Categories.Collections, true)));
~~~~
