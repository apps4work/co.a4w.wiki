Commits made in **mohit-xml-vdy** branch contain the following files:

### `com.smarttechpack.io.PartFromXml.java`

* Can create a `Part` object by calling constructor with the path of a XML file (and optionally a name) as parameters.
* Builds Part object by traversing XML node recursively
* For each Node, a `SimpleObjectPart` is created. All attributes are appended to it as an appropriate `ValuePart` (int, double or String). For each of its child nodes, if node represents just a single value, then it is appended as a `ValuePart` otherwise, a recursive call is made to create a new `Part` and added.

***

### `com.smarttechpack.io.PartFromVdy.java`

* Can create a `Part` object by calling constructor with the path of a VDY/3D file (and optionally a name) as parameters.
* Builds a `Part` object by traversing directory structure recursively
* all files/folders are extracted into a new folder, iteratively all these files/folders are parsed to create `Part` and then deleted.
* if directory then a recursive call to create Part for all its children otherwise `PartFactory.from()` is called to get an appropriate Part for the file. If Part cannot be created then its appended as a `StringValuePart` holding the filename.

***

### `com.smarttechpack.wrappers.TransparentWrapper.java`

* simply pass all method calls to instance variable of type `Part`
* can be used for other fixes as well.

### `com.smarttechpack.wrappers.Point2DFixer.java`

* recognizes any anomalous parts named _"point2d"_ and of type `StringValuePart` within its `Part` instance variable and represents as a corresponding `Position2DPart`.
* `recognizeAnomaly()` returns true if current value is anomalous and `point2DPart()` returns the corresponding `Position2DPart`
* `asIterable()` wraps each subpart individually before returning.

***



















































































***
[Prev: Changing-Style-Size](Changing-Style-Size) \| VDY-3D-file-parsing \| [Next: Converting-Measurements](Converting-Measurements)  
Referenced by  [_book](_book) | [Changing-Style-Size](Changing-Style-Size) | [Contents](Contents) | [implementation-notes](implementation-notes) | [index](index)  

