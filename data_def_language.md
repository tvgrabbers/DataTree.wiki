#The data_def language
`data_def` is a dict named "data" which can contain the following keywords. Unknown keywords will be ignored:
 * "init-path" containing a `path_def` to the `start_node`
 * "iter" containing a list of dicts with a "key-path" and a "values" keyword. Can be omitted if only a single set is needed.
 * "key-path" containing a `path_def` to a set of keynodes
 * "values" containing a list of `path_def`s to the data values to be linked to every keynode. They are numberd from 1 up, with the keynode itself being number 0.

##path_def
A `path_def` is a list of `node_def`s. When walking through this list every node_def is evaluated to a list of zero or more nodes relative to the current node. On every node in this list the next node_def is applied, until either no node is found or the last node_def is reached. In the end this results in a list of zero or more nodes. In special situations this can be the `NULLnode()`. If relevant the final `node_def` can contain data_manipulation functions and a pointer to the kind of data to be fetched. If missing this will be for HTML the `text` property and for JSON the `value` property. This final `node_def` can be either a separate one without node selection parameters or can be contained in the last `node_def`.

##node_def

##the final node_def