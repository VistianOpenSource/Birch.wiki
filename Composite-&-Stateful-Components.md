A user interface is specified as a collection of **Primitive** elements. This could however be created either as purely Primitive elements or composite components which create primitive elements during the layout phase.

Composite components during the layout phase create the primitive elements which represent them. There is a logical separation between a composite component and its layout but typically they are both implemented within the same class. A **LayoutResolver** is used to map between a composite instance and the **PerformLayout** implementation.  This is typically hidden from the developer, all they have to do is provide the **PerformLayout** method and the library will do the result.

Stateful components, are composite components but which have state which persists across layouts e.g. think of a class querying a remote API once a second and updating the user interface.

Stateful components have a 'model' associated with them which is what is provided to their associated PerformLayout method.  The models _should_ be immutable but this isn't mandatory.  It is highly preferable that models implement **ICloneable**, but this isn't mandatory, the framework will attempt to clone the model. Roll on C# 9, this problem will go away!

The current state of all stateful components in held in a single state container associated with the **BuildContext**. Whenever a stateful container is required to be laid out, the current state is looked up from this context and then used.

Stateful components can signal that their state has changed through a single call to **SetState**. This automatically increments the mutation counter, a counter of the number of total state mutations that have occurred and the state is then stored. At its leisure, the framework observes this change in state and begins the process of performing a layout.

It should be noted that the mutation counter is used to verify whether proposed layout changes at the commit phase should in-fact be committed, and that other changes to state haven't been made prior to the user interface being updated.




