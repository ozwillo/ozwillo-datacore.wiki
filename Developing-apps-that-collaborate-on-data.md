## Levels of Datacore adoption
There are several increasing levels of adoption of the Datacore by an application, as said in the Sept. 2013 workshop slides.

1. merely replacing lists of values, especially in the case of (almost) constant data types, such as cities. This is very easy to do, typically by using a very heavily cached HTTP client instead of a properties file reading library, but not yet true Datacore adoption since local data is not **linked** i.e. reconciled to Datacore data.

2. referring to existing Datacore data Resources, in the case of some data types outside the application's core business. This case differs from the previous one in that the application's database contains, in addition to said value and next to it, the URI of the corresponding Datacore data Resource. This notably allows to analyze local data according to any other Datacore data that is now indirectly linked to it.

3. replacing application data by Datacore data Resources, at least in the case of some core business data types. Or more truthfully **merging both**, so that application data becomes a cache of the Datacore's data Resource or a draft of its next version waiting to be synchronized. This allows to share and **collaborate** on data, which is typically the application's core business data.

Obviously, an application never fully adopts the Datacore, in that there are always some fields, such as technical ones, or even some data types that are not shared.


## 