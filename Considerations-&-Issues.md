When the representation of a User Interface is specified completely each time in code, there are a few challenges when attempting to 'map' to the platforms views:

1. You have to work out what has changed
1. You need to know how to apply what has changed to the underlying views.

## Working out what has changed

At one level, this is relatively simple-you need to compare two instances of the same class type and 'just' identify the properties / events that have changed. 

This works fine for simple types e.g. int, string, bool and similarly for those where an IEquatable has been defined, but when this is not the case, and unless the properties being compared are reference equal, then by default they will be considered as different. This then ultimately results in the property being updated to the new value.

This may not be a problem for simplistic properties, but for a collection of items this could result in significant updates to the UI when actually nothing has changed.

There are a few approaches I've taken to deal with this:

1. Suggest to the developer to keep these 'expensive' items in a field that isn't transient. This at least means comparison can become a little easier.
2. Write an IEquatable implementation for the type.  For some common types I've already done this.
3. Don't use the 'native' implementation for the property but instead introduce a 'pseudo' property for which the comparisons can be performed and then have a mapper which actually applies it to the actual property of the view.

It should be noted that the source code generator (if used) will output a warning when it hits a type which doesn't have an IEquatable implementation defined on it. **It would be nice if/when Xamarin introduce these types they just add an IEquatable, most of the implementation code now comes from free if you are using a tool like Resharper.**

## How to apply the changes to the UI

Once again, for most simple property types this is relatively straightforward. When however you have something like a collection of something, then just re-assigning a new collection is possibly going to introduce a whole raft of UI updates that are unnecessary.

To help with collections Birch does have inbuilt collection comparers that are pretty quick. They all output sequences of operations to take one instance of a list to another instance of a list. These operations are them just replayed against the actual list property on the view. 

Given that Birch does the majority of its work on a background thread the user doesn't notice what is happening. I've just tried a list with 100 items in it, with a pancake view and a slider and on a 5 year old Nexus it takes 0-1ms to perform all of the work necessary to calculate the changes required to the UI.

## Xamarin Forms Specifics

Environments like iOS and Android have a lower level of abstraction in for views/lists.

They don't have bound properties, they don't have templates and template selectors; all they have are views which you create/manipulate.

This means that when one is trying to implement a coded User Interface for lists you end up having to work with the concepts of templates and template selectors which don't fit at all well with the concept of what is in-essence just a list of controls which should be presented. Whilst this library and others like Fabulous have worked around this, it's probably introducing more work than necessary, with custom classes looking for changes in the binding context and then creating/assigning views at that point. The concept of bindings, when one is creating a complete representation of the User Interface, doesn't really bring anything to the table and at times creates more work.

Having standard Add,Insert,Remove operations conforming to an interface like IList<T> to child views makes Birches life a lot easier. If however custom types are being added each time then you end up with a lot of boilerplate code to do essentially the same operation. In the case of Native Android it was relatively easy to achieve, Xamarin Forms less so.

