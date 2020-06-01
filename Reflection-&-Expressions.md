Whilst the specification of primitive elements doesn't specify how they are actually implemented, some helper classes exist which utilise reflection and expression parsing to make ones life easier.

The class **BasePrimitive** relies on reflection to provide automatic access to properties, methods and events of the associated view/control. This reflection is either performed for the whole class on first reference or partially when certain properties are referenced.

The use of reflection means that 3rd party controls can be easily integrated without usage of a code generator. For example Pancake, a Xamarin forms component, can be utilised with code like the following:

~~~~
var pancake = new ContentView<PancakeView>(element)
.With(pc => pc.BackgroundColor, Color.Aqua)
.With(c => c.CornerRadius, new CornerRadius(60, 0, 0, 60))
.With(c => c.HeightRequest, 150)
.With(c => c.BackgroundGradientAngle,45)
.With(c => c.BackgroundGradientStops, new GradientStopCollection(){new GradientStop(){Color=Color.Red,Offset=0.0f},new GradientStop(){Color=Color.Blue,Offset=1.0f}});
~~~~

It should however be noted however that there is a code generator which is documented separately. 

**IMPORTANT: ** Whilst the reflection route does allow for components to be quickly onboarded, expressions appear to have quite an overheard in Xamarin. If there are only a few then it wouldn't really matter, but a list of say 300 controls all specified via reflection would take a couple of ms to execute - not noticeable to the user given that all of this work is performed on background threads but not ideal. If the expressions are moved to statics, the problem does go away, and this is how the code generator by default works.
