#Glossary
####DATAnode
A class object containing the associated data from a point in a [[DATAtree|Glossary#datatree]] class object. It is aware of its parents, children and siblings. It represents either a HTML-tag, A JSON-dict, a JSON-list or a JSON-value. See [[DATAnode|Syntax#datatreegrabdatanodedtree-parent--none]], [[HTMLnode|Syntax#datatreegrabhtmlnodedtree-data--none-parent--none]], [[JSONnode|Syntax#datatreegrabjsonnodedtree-data--none-parent--none-key--none]] and [[NULLnode|Syntax#datatreegrabnullnode]] for a class description.
####DATAtree 
A class object containing either a HTML or a JSON datapage in the form of a tree of [[DATAnodes|Glossary#datanode]] where every node is aware of its surrounding nodes making it possible to walk the tree in search of desired data. This allows for a unified way to extract data without any need for the receiving application to be aware of where or how the data is extracted. Any changes in de source data only need adaptation of the [[data_def|Glossary#data_def]] which could at need be retrieved in its latest version from for instance a web-location. See [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]], [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags---print_tags--false-output--sysstdout-warnaction--default-warngoal--sysstderr]] and [[JSONtree|Syntax#datatreegrabjsontreedata-output--sysstdout-warnaction--default-warngoal--sysstderr]] for a class description.
####data_def
A JSON or JSON oriented data file defining a HTML or JSON site and how to extract the desired data from it through a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]]. It consists of several [[path_defs|Glossary#path_def]] and [[node_def|Glossary#node_def]] defining how and where to locate the data. It also can contain several [[URL_defs|Glossary#link_def]] to define the URL and [[link_defs|Glossary#link_def]] for post-processing the found data .
####init_def.
A [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] at **["data"]["init-path"]** defining how to locate the [[start-node|Glossary#start-node]] to start any search
####key_def 
A [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] at **["data"]["key-path"]** or **["data"]["iter"]["key-path"]** defining the relative path against the [[start-node|Glossary#start-node]]
 to find a set of [[key-nodes|Glossary#key-node]] to further extract data from through the associated [[value_defs|Glossary#value_def]]
####key_node
A node within a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]] found through a [[key_def|Glossary#key_def]]. It is the ancher-point to a data-set as defined by a set of [[value_defs|Glossary#value_def]]
####link_def
A dict in **["values"]** within the [[data_def|Glossary#data_def]] following the [[Link extension to the data_def language|data_def_language#the-dat_def-language-link-extension]] defining a data value 
####node_def
A dict mostly as part of a [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] defining a node within a DATAtree
####NULLnode
A special return value on a [[DATAnode|Glossary#datanode]] search request. While a return value of None can mean that the node was found but returned None on the final value request. NULLnode means there is no Node to request a value from or to reference to for further searches. It only contains a value attribute with a value of None. It is used as a special return value, when looking for further data values in reference to a [[key-node|Glossary#key-node]] does invalidate that [[key-node|Glossary#key-node]]. At present only possible through a [["member-off"|data_def_language#"member-offvalue_filters-key-value]] statement
####path_def
A set of [[node_defs|Glossary#node_def]] within a [[data_def|Glossary#data_def]] defining the path to a node. The last [[node_def|Glossary#node_def]] normally will also contain details on what data to extract from that node
####root-node
The node at the root of a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]].
####start_node
The node from where all searches start and defined in the [[init_def|Glossary#init_def]] in a [[data_def|Glossary#data_def]]
####URL_def
A dict following the [[URL extension to the data_def language|data_def_language#the-dat_def-language-url-extension]] defining a data value. This is a simple implementation of the [[Link extension to the data_def language|data_def_language#the-dat_def-language-link-extension]] and is used to define part of an URL, an url Header or url post-data.
####value_def
A [[path_def|Glossary#path_def]] at **["data"]["values"]** or **["data"]["iter"]["values"]** defining the data to extract for every [[key-node|Glossary#key-node]].
