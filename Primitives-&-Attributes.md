A primitive is an element for which there is a direct relationship with the platform being used for the user interface e.g. input boxes, labels, images.

Primitives are represented by the **IPrimitive** interface - this specifies that any implementation should provide an **IEquatable** implementation, a custom Hash code and provide an **Attributes** property.

Attributes are one of the key concepts of the way Birch operates. 

Birch, as discussed elsewhere is in essence nothing more that a library that looks for differences between classes. When it identifies those differences it constructs a sequences of operations to that the class from one state to another.  Attributes play a key role in achieving this. An example may suffice.

Let's consider a class which represents a text field. Typically there would be many properties available and if we were going to compare the differences between two instances we would have to:

1. Compare each property.
2. For any property that has changed remember them.
3. For each of those properties which have changed, apply those changes to the user interface.  

For the typical class hierarchy that exists within object oriented user interfaces this could result in a lot of class specific code being used.

Birch, rightly or wrongly, takes a different approach.

1. All of the properties of each primitive is held within a dictionary.
1. When a comparison is made, these dictionaries are compared.
1. For each dictionary difference, the appropriate attribute 'mapper' is used to apply the changes.

What this means in practice is there are very few classes actually used to represent the user interface. Instead co-variant interface definitions in extension methods are used to select the relevant properties/methods/events when the user is creating their user interface.

A typical extension method highlighting this, utilising the interface **IReflectedPrimitive**.

~~~~
        private static readonly Attribute<System.Boolean> Attribute_Boolean_BaselineAligned = AttributeReflectionHelper.ResolveFor<Android.Widget.LinearLayout, System.Boolean>
        (v => v.BaselineAligned);


        public static TControl BaselineAligned<TControl>(this TControl component, System.Boolean pBaselineAligned)  where TControl:IReflectedPrimitive<Android.Widget.LinearLayout>
        {
            if (Components.Primitives.NeverInclude)   
            {
                Android.Widget.LinearLayout t = default;
                t.BaselineAligned = default;
            }

            component.Attributes.SetAttribute(Attribute_Boolean_BaselineAligned,pBaselineAligned);
            return component;
        }
~~~~

Unless you are onboarding a new platform or looking to write your own attributes you typically don't have to worry about this.








