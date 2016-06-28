#Glossary
####data_def
A JSON or JSON oriented data file defining a HTML or JSON site and how to extract the desired data from it through a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]]. It consists of several [[path_defs|Glossary#path_def]] and [[node_def|Glossary#node_def]]. It also can contain several [[URL_defs|Glossary#link_def]] and [[link_defs|Glossary#link_def]]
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
####path_def
A set of [[node_defs|Glossary#node_def]] within a [[data_def|Glossary#data_def]] defining the path to a node
####root-node
The node at the root of a [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]].
####start_node
The node from where all searches start and defined in the [[init_def|Glossary#init_def]] in a [[data_def|Glossary#data_def]]
####URL_def
A dict following the [[URL extension to the data_def language|data_def_language#the-dat_def-language-url-extension]] defining a data value. This is a simple implementation of the [[Link extension to the data_def language|data_def_language#the-dat_def-language-link-extension]] and is used to define part of an URL, an url Header or url post-data.
####value_def
A [[path_def|Glossary#path_def]] at **["data"]["values"]** or **["data"]["iter"]["values"]** defining the data to extract for every [[key-node|Glossary#key-node]].
