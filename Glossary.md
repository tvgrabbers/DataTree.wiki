#Glossary
####child_index
Within a [[DATAtree|Glossary#datatree]] every [[DATAnode|Glossary#datanode]] can have zero or more child-nodes. They are indexed from zero up. This is called the child_index and can be used to select a child-node. In a JSON dict this value has no real meaning as in the intermediate Python dict stage the order is randomized. In the future we will add an adapted JSON-decoder that will bypass this stage decoding strait into a [[DATAtree|Glossary#datatree]].
####data_def
A JSON or JSON oriented data file defining a HTML or JSON site and how to extract the desired data from it through a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]]. It consists of several [[path_defs|Glossary#path_def]] and [[node_def|Glossary#node_def]] defining how and where to locate the data. It also can contain several [[URL_defs|Glossary#link_def]] to define the URL and [[link_defs|Glossary#link_def]] for post-processing the found data.
####DATAnode
A class object containing the associated data from a point in a [[DATAtree|Glossary#datatree]] class object. It is aware of its parents, children and siblings. It represents either a HTML-tag, A JSON-dict, a JSON-list or a JSON-value. See [[DATAnode|Syntax#datatreegrabdatanodedtree-parent--none]], [[HTMLnode|Syntax#datatreegrabhtmlnodedtree-data--none-parent--none]], [[JSONnode|Syntax#datatreegrabjsonnodedtree-data--none-parent--none-key--none]] and [[NULLnode|Syntax#datatreegrabnullnode]] for a class description.
####DATAtree 
A class object containing either a HTML or a JSON datapage in the form of a tree of [[DATAnodes|Glossary#datanode]] where every node is aware of its surrounding nodes making it possible to walk the tree in search of desired data. This allows for a unified way to extract data without any need for the receiving application to be aware of where or how the data is extracted. Any changes in de source data only need adaptation of the [[data_def|Glossary#data_def]] which could at need be retrieved in its latest version from for instance a web-location. See [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]], [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags---print_tags--false-output--sysstdout-warnaction--default-warngoal--sysstderr]] and [[JSONtree|Syntax#datatreegrabjsontreedata-output--sysstdout-warnaction--default-warngoal--sysstderr]] for a class description.
####date-sequence
An optional list of characters in the root of the [[data_def|Glossary#data_def]] extracted into the date_sequence parameter of the [[DATAtree|Glossary#datatree]]. It represent the order of items after splitting a date value on the [[date-splitter|Glossary#date-splitter]] character. Only "m", "d", "y" are used. Any other value means to ignore this part of the date value. For instance a weekday. It defaults to `["y","m","d"]`. It also can be added to a [[node_def|Glossary#node_def]] to ad-hoc overrule the default.
####date-splitter
An optional string value in the root of the [[data_def|Glossary#data_def]] extracted into the date_splitter parameter of the [[DATAtree|Glossary#datatree]]. It represent the character to use for splitting a date value into its components. It defaults to `"-"`. It also can be added to a [[node_def|Glossary#node_def]] to ad-hoc overrule the default.
####datetimestring
An optional string value in the root of the [[data_def|Glossary#data_def]] extracted into the datetimestring parameter of the [[DATAtree|Glossary#datatree]]. It can be used to recognize a datetime value using the datetime.datetime.strptime() function. It defaults to u"%Y-%m-%d %H:%M:%S". It also can be added to a [[node_def|Glossary#node_def]] to ad-hoc overrule the default.
####init_def.
A [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] at **["data"]["init-path"]** defining how to locate the [[start-node|Glossary#start-node]] to start any search.
####key_def 
A [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] at **["data"]["key-path"]** or **["data"]["iter"]["key-path"]** defining the relative path against the [[start-node|Glossary#start-node]]
 to find a set of [[key-nodes|Glossary#key-node]] to further extract data from through the associated [[value_defs|Glossary#value_def]].
####key_node
A node within a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]] found through a [[key_def|Glossary#key_def]]. It is the ancher-point to a data-set as defined by a set of [[value_defs|Glossary#value_def]].
####link_def
A dict in **["values"]** within the [[data_def|Glossary#data_def]] following the [[Link extension to the data_def language|data_def_language#the-dat_def-language-link-extension]] defining a data value.
####link-value
A value extracted and saved during a [[DATAtree|Glossary#datatree]] search using the **"[[link|data_def_language#linkinteger]]"** keyword to be used further down the search to identify the next [[DATAnode|Glossary#datanode]].
####month-names
An optional list of 13 string values in the root of the [[data_def|Glossary#data_def]] extracted into the month_names parameter of the [[DATAtree|Glossary#datatree]]. It represent the names of the months with the first being a dummy value as month 0 does not exist. It is used to recognize not numerical month values in a date value and has no default.
####name-value
A value extracted and saved during a [[DATAtree|Glossary#datatree]] search using the **"[[name|data_def_language#namedict]]"** keyword. The final value then will be return in a dict with this as the key.
####node_def
A dict mostly as part of a [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] defining a node within a DATAtree.
####NULLnode
A class object used as a special return value on a [[DATAnode|Glossary#datanode]] search request. While a return value of None can mean that the node was found but returned None on the final value request. NULLnode means there is no Node to request a value from or to reference to for further searches. It only contains a value attribute with a value of None. It is used as a special return value, when looking for further data values in reference to a [[key-node|Glossary#key-node]] does invalidate that [[key-node|Glossary#key-node]]. At present only possible through a [["member-off"|data_def_language#member-offvalue_filters-key-value]] statement.
####path_def
A set of [[node_defs|Glossary#node_def]] within a [[data_def|Glossary#data_def]] defining the path to a node. The last [[node_def|Glossary#node_def]] normally will also contain details on what data to extract from that node.
####relative-weekdays
An optional dict in the root of the [[data_def|Glossary#data_def]]. For instance: "relative-weekdays":{"yesterday":-1,"today":0,"tomorrow":1}. The numbers are replaced with ordinals pointing to the right date and the values in [[weekdays|Glossary#weekdays]] are added pointing to today up to a week in the future. The resulting dict is placed in the relative-weekdays parameter of the [[DATAtree|Glossary#datatree]]. It can be used to translate a day to a date value. It has no default.
####root-node
The node at the root of a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]].
####start_node
The node from where all searches start and defined in the [[init_def|Glossary#init_def]] in a [[data_def|Glossary#data_def]].
####str-list-splitter
An optional dict in the root of the [[data_def|Glossary#data_def]] extracted into the datetimestring parameter of the [[DATAtree|Glossary#datatree]]. It can be used to recognize a datetime value using the datetime.datetime.strptime() function. It defaults to u"%Y-%m-%d %H:%M:%S". It also can be added to a [[node_def|Glossary#node_def]] to ad-hoc overrule the default.
####time-splitter
An optional string value in the root of the [[data_def|Glossary#data_def]] extracted into the time_splitter parameter of the [[DATAtree|Glossary#datatree]]. It represent the character to use for splitting a time value into its components. It defaults to `":"`. It also can be added to a [[node_def|Glossary#node_def]] to ad-hoc overrule the default.
####time-type
An optional list in the root of the [[data_def|Glossary#data_def]] extracted into the time-type parameter of the [[DATAtree|Glossary#datatree]]. The first item should be either 24 or 12 indicating a 24 hour or a 12 hour time system. If 12 is specified it can be followed by the string values indicating "am" and "pm" defaulting to those. It defaults to [24]. It also can be added to a [[node_def|Glossary#node_def]] to ad-hoc overrule the default.
####timezone
An optional string in the root of the [[data_def|Glossary#data_def]] like "Europe/Amsterdam" indicating a timezone. The coresponding datetime.tzinfo object is extracted into the timezone parameter of the [[DATAtree|Glossary#datatree]]. It defaults to "UTC".
####URL_def
A dict following the [[URL extension to the data_def language|data_def_language#the-dat_def-language-url-extension]] defining a data value. This is a simple implementation of the [[Link extension to the data_def language|data_def_language#the-dat_def-language-link-extension]] and is used to define part of an URL, an url Header or url post-data.
####value_def
A [[path_def|Glossary#path_def]] at **["data"]["values"]** or **["data"]["iter"]["values"]** defining the data to extract for every [[key-node|Glossary#key-node]].  
If you want to select independent data-values from the [[DATAtree|Glossary#datatree]] through the [[.find_data_value()|Syntax#find_data_valuepath_def-start_node--none-link--values--none]] function, the same syntax is used.
####value-filters
An optional dict in the root of the [[data_def|Glossary#data_def]] extracted into the value_filters parameter of the [[DATAtree|Glossary#datatree]]. It can be used to through a [["member-off"|data_def_language#member-offvalue_filters-key-value]] statement to filter out invalid [[key-nodes|Glossary#key-node]]. It has no default.
####weekdays
An optional list of 7 integer or string values in the root of the [[data_def|Glossary#data_def]] extracted into the weekdays parameter of the [[DATAtree|Glossary#datatree]]. It represent the names of the days of the week starting with Monday. It is used in constructing the relative_weekdays attribute.
