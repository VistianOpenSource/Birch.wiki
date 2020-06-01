User Interface

* **Element** - An abstraction that forms part of the user interface definition.
* **Primitive** - an element which maps directly to a user interface control/view.
* **Composite** - an element which comprises a part of the user interface but isn't a native user interface control/view.
* **Stateful Container** - a composite which has persistent state that is retained between consecutive layouts.
* **Shadow** - a shadow representation of an actual user interface control view. Allows for custom state to be stored against actual user interface elements.
* **Shadow Mapper** - given a **Primitive**, maps the primitive attributes to the actual user interface. Each primitive must have an associated Shadow mapper.
* **Attribute Mapper** - given an attribute and a shadow, applies an attributes value to the underlying user interface. Many attribute mappers are setup automatically, but the user can specify their own code for custom solutions.