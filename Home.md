**A description of [the classes](https://github.com/tvgrabbers/DataTree/wiki/Syntax) and its functions**  
**[The language](https://github.com/tvgrabbers/DataTree/wiki/data_def_language) used to describe what to extract and how**  
**[The DataTreeShell class](https://github.com/tvgrabbers/DataTree/wiki/DataTreeShell) or pre and post processing**  
**[Some examples](https://github.com/tvgrabbers/DataTree/wiki/examples)**  
**[Multi-threading](https://github.com/tvgrabbers/DataTree/wiki/multithreading)**  
**[Warnings, Errors and other messages](https://github.com/tvgrabbers/DataTree/wiki/The-Warning-Framework)**  
**[Testing](https://github.com/tvgrabbers/DataTree/wiki/testing) your data_defs**  
**[Glossary](https://github.com/tvgrabbers/DataTree/wiki/Glossary)**  

The DataTreeGrab module consists of two main classes: the [[DataTreeGrab.HTMLtree|Syntax#datatreegrabhtmltree]] class and the 
[[DataTreeGrab.JSONtree|Syntax#datatreegrabjsontree]] class. They read a given HTML or JSON page into a tree of nodes with properties and both derive from the [[DataTreeGrab.DATAtree|Syntax#datatreegrabdatatree]] class.  
Similar there are the [[DataTreeGrab.HTMLnode|Syntax#datatreegrabhtmlnode]], [[DataTreeGrab.JSONnode|Syntax#datatreegrabjsonnode]] and [[DataTreeGrab.DATAnode|Syntax#datatreegrabdatanode]] classes, but they normally will only get called internally. The [[DataTreeGrab.NULLnode|Syntax#datatreegrabnullnode]] class is used to indicate a Null search result.  
With [version 1.1](https://github.com/tvgrabbers/DataTree/releases/tag/beta-1.1.0-p20160626) there is a warnings framework. Also with this version there is a new [[DataTreeGrab.DataTreeShell|DataTreeShell]] class.  

Every node has the following properties:
 * parent: the parent node
 * children[]: a list of child-nodes
 * dtree: the tree and through it its root
 * level: its level, with the root being 0
 * child_index: an index among its siblings. This is the index in children[], keys[] and key_index[]

For HTML every tag represents a node with the following additional properties:
 * tag: the tag-name: always lower-case
 * text: any containing text
 * tail: any tailing text
 * attributes[`<name>`]: the attributes with their content. The attribute-name is converted to lower-case.

For JSON every list, dict and value represents a node with as additional properties:
 * type: [list|dict|value]
 * key: either the numeric list-index or the dict key
 * keys[]: a list of the child keys
 * key_index[]: The reverse of the previous
 * value

Through these properties you can parse through the tree and select the desired data. At present in the JSONtree class the index for dicts has no meaning except as internal reference. To use it against the original JSON data, we first have to add our own parser that bypasses the Python randomizing of the order within a dict structure.
