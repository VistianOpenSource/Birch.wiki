Birch is in essence a library that does nothing more than comparing the state between two objects, finds differences and then applies changes to transition an object from one state to another.

For a user interface, Birch has three phases:

* **Layout** - the users code creates the **Primitive** instances which specify what the user interface is.
* **Compare** - the primitive instances from the Layout phase are compared against the layout this is currently presented to the user. Any differences observed are calculated and added to a sequence of transactions.
* **Commit** - The sequence of transactions are applied against the actual user interface.

## Layout

During this phase, the users code is responsible for creating all of the Primitive instances. This is typically performed on a background thread.

Any composite components should create their associated Primitives.

For the same input, the same output should be generated i.e. if the model of a stateful container doesn't change it shouldn't generate a different user interface.

## Compare

Each primitive is compared against its prior 'version'. This can take a few different routes depending upon whether the 'type' of the primitive has changed, BUT the approach is approximately as follows:

1. The types of the primitives are compared, if there are different then we can just stop there.
1. If the types are the same, then the attributes are compared. Each attribute has a comparer associated with it, to facilitate the comparison. These are them compared to determine any differences that exist.
For any attribute that is different, code then needs to be executed to perform the relevant updates. This code is either pulled in automatically from an attribute mapping store, OR, has been specified in an associated Shadow Mapper.

The compare phase is also performed on a background thread. During this phase NO attempts should be made to directly update any user interface elements. Read only access is guaranteed to be present and consistent, allowing for child shadow views to be correctly resolved.

## Commit

All the transactions from the commit phase are now applied to the user interface. During this phase updating of the UI is locked, as is read only access to the underlying shadows.

Upon successful commit, the current state is now changed to the primitives created by the layout phase.

The process is now ready to be repeated.




 