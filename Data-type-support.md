Current implementation supports the following data types:

- all Java primitives
  (`boolean`, `byte`, `short`, `int`, `long`, `float`, `double`)
- auto un-/boxing of Java primitives
  (`Boolean`, `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`)
- `char` and `Character` get mapped into `short` 
- `String`
- arrays of Java primitives
  (`boolean[]`, `byte[]`, `short[]`, `int[]`, `long[]`, `float[]`, `double[]`)
- `char[]` gets mapped into `short[]` 
- `String[]`
- arrays of classes

Not (yet) supported (w.r.t. pvData support)
- unsigned integer types
- unions
- fixed and bounded arrays

Notes/Miscellaneous:
- by pvData design (C++ limitations): `null` is not supported, use "empty unions" if `null` behaviour is needed
- inheritance not yet implemented
- generics are supported and get serialised as a non-generic class (i.e. not into unions)
    - due to type erasure, a programmer needs to provide a class instance into what data will be deserialised where
      generic type(s) needs to be instantiated (i.e. not `null`)
    - see [test code](https://github.com/msekoranja/pvDataNativeJava/blob/master/src/test/java/org/epics/pvdata/test/PVDataTest.java), method #testGenerics