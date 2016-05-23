#The data_def language
`data_def` is a dict named "data" which can contain the following keywords. Unknown keywords will be ignored:
 * "init-path" containing a [[path_def|data_def_language#path_def]] to the `start_node`
 * "iter" containing a list of dicts with a "key-path" and a "values" keyword. Can be omitted if only a single set is needed.
 * "key-path" containing a [[path_def|data_def_language#path_def]] to a set of keynodes
 * "values" containing a list of [[path_def|data_def_language#path_def]]s to the data values to be linked to every keynode. They are numberd from 1 up, with the keynode itself being number 0.
 * [["--remark--"|data_def_language#--remark--text]]

##path_def
A `path_def` is a list of [[node_def|data_def_language#node_def]]s. When walking through this list every [[node_def|data_def_language#node_def]] is evaluated to a list of zero or more nodes relative to the current node. On every node in this list the next [[node_def|data_def_language#node_def]] is applied, until either no node is found or the last [[node_def|data_def_language#node_def]] is reached. In the end this results in a list of zero or more nodes. In special situations this can be the [[NULLnode()|Syntax#datatreegrabnullnode]]. If relevant the final [[node_def|data_def_language#node_def]] can contain data_manipulation functions and a pointer to the kind of data to be fetched. If missing this will be for HTML the `text` property and for JSON the `value` property. This [[final node_def|data_def_language#the-final-node_def]] can be either a separate one without node selection parameters or can be contained in the last [[node_def|data_def_language#node_def]].

##node_def
A `node_def` is a dict defining zero or more nodes relative to the current node. To that effect you can use several keywords, some general, some specific to [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout]] or [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout]]:  

**Generic:**
###"path":
This can have the following values:
 * "all", selecting all child-nodes
 * "parent", selecting the parent-node
 * "root", jumping to the root-node. This can be relevant where in JSON a main-list contains pointers to other data-lists. See [[Example 1|examples#example-1]]

###"index":`<value>|dict`
This can either contain an absolute child_index value or a dict with at least the **"link"** keyword pointing to an earlier saved value. Additional this dict can contain the **"calc"** keyword containing a list of first **"plus"** or **"min"** followed by an integer. This later value being added or subtracted from the stored value. See [[Example 1|examples#example-1]] and [[Example 2|examples#example-2]]
###"link":`<integer>`
Store the value of this node under this number to be referenced later. Use [[final node_def|data_def_language#the-final-node_def]] syntax to define the value. See [[Example 1|examples#example-1]] and [[Example 2|examples#example-2]]
###"name":dict
This is a special keyword. The containing dict follows the syntax for the [[final node_def|data_def_language#the-final-node_def]] and the resulting value is stored. When at the end of the [[path_def|data_def_language#path_def]] the final value is retrieved it will be put in a dict with this stored name as a keyword. This is especially handy where in HTML the name and value are stored in 'independent' tags. See [[Example 3|examples#example-3]]
###"--remark--":`<text>`
While any unknown keyword will be ignored and could be used to add clarification remarks, use this one to avoid it clashing with future keywords. In general any keyword in form of `"--*****--"` will suffice.  

**HTML:**
###"tag":`<name>`
Select the tag(s) with this name. tag-names are always lower-case.
###"attrs":dict
A dict of attribute names and contents. Use None/null to not select on the content of the attribute. Attribute-names are always lower-case.
###"text":`<text>`
Select on tags containing this text. Case-sensitive
###"tail":`<text>`
Select on tags containing this tailing text. Case-sensitive  

**JSON:**
###"key":`<value>`
Select the child with this key value. Be aware that here JSON-dict and JSON-lists are treated the same, list-value having the list index as a key. The only difference being that a dict has an alpha-numerical key and a list an integer key.
###"keys":list
If you want to select multiple children on key value. Use this.
###"keys":dict
Select the child(s) containing these key/value pairs in the dict. Be aware of the difference with the previous two. These are the keys contained in the child dict/list, while the previous two look in the nodes own key-list.

##The final node_def