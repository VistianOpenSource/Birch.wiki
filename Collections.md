Most user interfaces are comprised of collections of controls, e.g StackLayout, LinearLayout and typically change as the interaction occurs with the user e.g. showing validation labels.

So whilst it is relatively easy to see when a user interface has changed, what one doesn't want to do is be continually tearing down and rebuilding a complete user interface at every interaction. This would result in a very poor user experience. The logical consequence of this is that in comparing collections of controls, having a minimal set of changes is highly desirable.

To this end, Birch provides three different collection comparers, along with some additional code to further improve the user experience. 

The three implementations are:

* Myers
* Heckel
* Simple

Myers & Heckel are well known algorithms to performing differences between lists. They can create movements and insertions of objects and generate the relevant sequence of operations. 

Simple is a custom implementation designed specifically for lists which only typically seen objects being appended to collections. In this case it should be quicker than Myers.

By default Myers is the comparer used, but it can be overridden on both a per primitive basis and globally.

These implementation can similarly be used when other collections are being used as attributes e.g. pin points on a map.
