
There are two simple and open ways to express this kind of structure,

* a CSV with element labels and "empty cells with commands" like `#command` indicating "span to here the cell left" (`#span-left`), `#span-below`, etc.
* a simple JSON or XML structure mapping directally the structure.

The first mode is good for transform into HTML's `table` representation, the second for "guilhotine cells" (old deprecated HTML frames or modern HTML5+CSS set of `div`) representation. [Cases analysis](#) show that "fluid  `div`s" is the preferible form of HTML implementation, so, the second mode was elected.

![Structure illustration](https://raw.githubusercontent.com/ppKrauss/BMCanvas-openDataStds/master/etc/img/canvasCels.png "Structure illustration")

