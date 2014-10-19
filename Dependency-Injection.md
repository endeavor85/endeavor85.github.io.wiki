`ServiceLocator.createAndInitialize(...)` vs `ServiceLocator.getService(...)`

* object returned by `createAndInitialize(...)` is NOT managed by HK2 at all and cannot be used for inject in any other object.
* `createAndInitialize(...)` cannot take an interface or an abstract class, only a concrete class
* `createAndInitialize(...)` ignores any scope on the object (e.g., even if the class is in Singleton scope every call to createAndInitialize will create a new instance)
* `createAndInitialize(...)` will never proxy the class
* objects returned by `createAndInitialize(...)` will never be injected into other hk2 services