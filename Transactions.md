During the compare phase the changes that need to be made to the UI are store as a sequence of actions.

These changes are held within a Transaction. These actions are passed to the code which is responsible for the commit phase and then potentially tries to apply them.

Transactions typically are hidden from the developer unless they are bringing on a new platform or are performing integration with complex views; all of the standard mappers automatically wrap their calls within transactions so calls to Update attributes and Shadows do it transparently.

As has been mentioned previously, no updates to user interface should occur during the layout and compare phases. A read lock is applied during the compare phase and a write lock is applied during the commit phase.

The only exception to transaction construction occurring during the compare phase occurs with virtualised list controls e.g. **RecyclerView**, **CollectionView**.  With the UI being constructed by the virtualised control, transactions are used to create the updates to the user interface, but these are termed isolated transactions, as soon as the transaction is committed, the changes are made there and then.

Transactions have a few different modes of operating. From a single active transaction to one per thread, allowing for multiple layouts occurring at the same time, the 'thread' safe nature of layout and compare phases means these change be adjusted for the developers individual needs.
