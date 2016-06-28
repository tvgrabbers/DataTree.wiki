#Glossary
####data_def
A JSON or JSON oriented data file defining a HTML or JSON site and how to extract the desired data from it.
####init_def
A [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] at [data][init-path] defining the [[root-node|Glossary#root-node]]
 to start any search
####key_def 
A [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] at [data][key-path] defining the relative path against the [[root-node|Glossary#root-node]]
 to find a set of [[key-nodes|Glossary#key-node]] to further extract data from through the [[value_def|Glossary#value_def]]
####link_def
A dict in [values] within the [[data_def|Glossary#data_def]] following the [[Link extension to the data_def language|data_def_language#the-dat_def-language-link-extension]] defining a data value 
####node_def
A dict mostly as part of a [[path_def|Glossary#path_def]] within a [[data_def|Glossary#data_def]] defining a node within a DATAtree
####path_def
A set of [[node_defs|Glossary#node_def]] within a [[data_def|Glossary#data_def]] defining the path to a node
####root-node
The node witin a DATAtree to start any search from.
####URL_def
A dict following the [[URL extension to the data_def language|data_def_language#the-dat_def-language-url-extension]] defining a data value. This is a simple implementation of the [[Link extension to the data_def language|data_def_language#the-dat_def-language-link-extension]] and is used to define an URL.
####value_def
A set of [[path_defs|Glossary#path_def]] at [data][values] defining the data to extract for every key-node.
