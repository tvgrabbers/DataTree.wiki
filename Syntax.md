#The syntax
* **[[node_def|data_def_language#node_def]]**  
A dict containing parameters defining zero or more nodes.
* **[[path_def|data_def_language#path_def]]**  
A list of node_defs to follow to zero or more end points.
* **[[data_def|data_def_language#the-data_def-language]]**  
The full data definition consisting of several path_defs and node_defs under the **"data"** keyword. Next it also can contain keywords to fill the properties in [[DATAtree|Syntax#datatreegrabdatatreeoutputsysstdout]]. These are:
   * **"month-names"**
   * **"weekdays"**
   * **"relative-weekdays"**
   * **"datetimestring"**
   * **"time-splitter"**
   * **"date-sequence"**
   * **"date-splitter"**
   * **"timezone"**
   * **"value-filters"**
* **start_node**
The node to start any search. By default the root-node.

##The classes

###DataTreeGrab.DATAtree([output=sys.stdout])
This is the class [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout]] and [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout]] are derived from. You can use it to create your own tree definition. It contains several settable properties, used on data-extraction:
 * **.print_searchtree** = False  
Debug setting. If set to True the result of every step through the tree is send to .fle
 * **.show_result** = False  
Debug setting. If set to True the end result is send to .fle
 * **.fle** = output  
The output used for the two previous settings and containing the parameter given on creation. This should be a pointer to a file object opened earlier.
 * **.extract_from_parent** = False  
True for JSON and False for HTML. This is to equalize the behaviour of the two tree-types and has to do with JSON data being only present at the end-point, without any children, while in HTML data can be present everywhere. Only potentially relevant on creating your own tree definition.
 * **.result** = []  
The result of a search
 * **.month_names** = []  
A list of the month-names. This can be either short or long names, just what this page uses. As the first month is 1, they first item should be a dummy one.  
See the [["date"|data_def_language#type]] keyword  
 * **.weekdays** = []  
A list of weekday starting with Monday. This can be either short or long names, just what this page uses.  
 * **.relative_weekdays** = {}  
A dict with daynames like "today", "yesterday" as key and their relative position to today as value.  
eg. `{"yesterday":-1,"today":0,:"tomorrow":1}`. This dict will be updated with the weekdays above and their relative position for today up to a week in the future.  
See the [["relative-weekday"|data_def_language#type]] keyword  
 * **.datetimestring** = u"%Y-%m-%d %H:%M:%S"  
See the [["datetimestring"|data_def_language#type]] keyword  
 * **.time_splitter** = u':'  
See the [["time"|data_def_language#type]] keyword  
 * **.date_sequence** = ["y","m","d"]  
See the [["date"|data_def_language#type]] keyword  
 * **.date_splitter** = u'-'  
See the [["date"|data_def_language#type]] keyword  
 * **.utc** = pytz.utc  
See the [["timestamp" and "datetimestring"|data_def_language#type]] keyword  
 * **.timezone** = pytz.utc  
Any datetime will be stored in the result as an utc timezone value. However the time extracted from the page can be given in another timezone. That timezone should be stored in this property.  
See the [["datetimestring"|data_def_language#type]] keyword  
 * **.value_filters** = {}  
See the [["member-off"|data_def_language#member-off]] keyword  

And some functions:
 * **.check_data_def**([[data_def|data_def_language#the-data_def-language]])  
Store a data_def and extract any values to fill the above properties.  
 * **.find_start_node**([[[data_def|data_def_language#the-data_def-language]]=None])  
By default the start_node for any search is the root. This function lets you define another start_node. It looks in `data_def` for an "init-path" keyword containing a [[path_def|data_def_language#path_def]] leading to the new start_node. If [[data_def|data_def_language#the-data_def-language]] is omitted an earlier stored data_def is used.  
 * **.find_data_value**([[path_def|data_def_language#path_def]][, start_node=None, link_values=None])  
This function lets you extract a list of zero or more data-values and is used by the next function. [[path_def|data_def_language#path_def]] is a list of [[node_def|data_def_language#node_def]]s to follow. `start_node` if undefined is either the root or the one set through the above function. If defined it should be one of the DATAnodes in the tree. `link_values` is used to store values during a search as defined by the "link" keyword.
 * **.extract_datalist**([[[data_def|data_def_language#the-data_def-language]]=None])  
This is the main function. It looks in data_def for first the "key-path" keyword to find the keynodes and next the "values" keyword to find the corresponding values. A list of multiple "key-path", "values" sets can be contained within the "iter" keyword. If [[data_def|data_def_language#the-data_def-language]] is omitted an earlier stored data_def is used

###DataTreeGrab.HTMLtree(data[, autoclose_tags=[], print_tags=False, output=sys.stdout])
This is the wrapper around `DATAtree` to read in the HTMLpage and to deal with the specific HTML properties. It contains the following additional properties:
 * **.print_tags** = print_tags  
Debug setting. If set to True the result of parsing through the HTML page is send to .fle
 * **.autoclose_tags** = autoclose_tags  
The page is checked for an unbalance between opening and closing tags. Those will be added to this list. On calling you can already add tags you know having this problem 
 * **.root** = HTMLnode(self, 'root')  
The root node from where to build the tree
 * **.start_node** = self.root  
The node to start any search

###DataTreeGrab.JSONtree(data[, output=sys.stdout])
This is the wrapper around `DATAtree` to read in the JSONpage and to deal with the specific JSON properties. At present it only accepts, trough the jsonparser, converted data.  It contains the following additional properties:
 * **.root** = JSONnode(self, data, key='ROOT')  
The root node from where to build the tree.
 * **.start_node** = self.root  
The node to start any search

###DataTreeGrab.DATAnode(dtree[, parent=None])
The basic node definition, containing the basic properties and several search function. In part these are empty functions defined in the subClasses.
 * **.dtree** = dtree
 * **.parent** = parent
 * **.children** = []
 * **.value** = None
 * **.child_index** = 0
 * **.level** = 0
 * **.is_root** = bool(self.parent==None)
 * **.get_children**([[[path_def|data_def_language#path_def]]=None, link_values=None])  
The first [[node_def|data_def_language#node_def]] in the [[path_def|data_def_language#path_def]] is used and then subtracted on further calls. This is the main function used by the tree-functions.
 * **.print_tree**()  
Used by the print_searchtree property

Functions detailed in the subclasses and used by `get_children`:
 * **.match_node**([[[node_def|data_def_language#node_def]]=None, link_values=None])  
Check if the node matches the node_def returning True or False
 * **.find_name**([[node_def|data_def_language#node_def]])  
Check and retrieve a value for the [["name"|data_def_language#namedict]] keyword
 * **.find_value**([[[node_def|data_def_language#node_def]]=None])  
Retrieve the value for the [[final node_def|data_def_language#the-final-node_def]]
 * **.print_node**([print_all=False])  
Used by the print_tree function and the show_result property

###DataTreeGrab.HTMLnode(dtree[, data=None, parent=None])
 * **.tag** = u''
 * **.text** = u''
 * **.tail** = u''
 * **.attributes** = {}
 * **.match_node**([tag=None, attributes=None, [[node_def|data_def_language#node_def]]=None, link_values=None])
 * **.get_child**(self, tag = None, attributes = None)
 * **.get_attribute**(name)
 * **.is_attribute**(name[, value=None])

###DataTreeGrab.JSONnode(dtree[, data=None, parent=None, key=None])
 * **.type** = "value"
 * **.key** = key
 * **.keys** = []
 * **.key_index** = {}
 * **.value** = None
 * **.get_child**(key)

###DataTreeGrab.NULLnode()
###DataTreeGrab.version()
A function returning a tuple with:
 1. The name
 1. major version number
 1. minor version number
 1. patch number
 1. patch date "yyyymmdd"
 1. boolean on whether it is beta
 1. boolean on whether it is alfa
