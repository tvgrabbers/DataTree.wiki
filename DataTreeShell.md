#The DataTreeShell wrapper class
This is a wrapper class around [[DATAtree|Syntax#datatreegrabdatatreeoutputsysstdout-warnaction--default-warngoal--sysstderr]]/[[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout-warnaction--default-warngoal--sysstderr]]/[[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout-warnaction--default-warngoal--sysstderr]]. It offers some pre- and post-processing functionality and auto-selection between JSON and HTML. The DATAtree once initialized can be accessed trough the **.searchtree** attribute. While the DATAtree classes focus on the data to be read into the tree, DataTreeShell focussus on the data_def with data extraction into and out of the tree being one of the functions.  
The following functions in [[DATAtree|Syntax#datatreegrabdatatreeoutputsysstdout-warnaction--default-warngoal--sysstderr]] are also available here. See there for a description:
#####  * .set_timezone([timezone = None])
#####  * .set_current_date([cdate = None])
#####  * .is_data_value(¨searchpath[, dtype = None, empty_is_false = False])
#####  * .data_value(¨searchpath[, dtype = None, default = None])

It takes the following attributes:
 * **data_def** Mandatory
 * **data** Optional. Most of the time the data won't jet be available at initialization.
 * **warnaction** See [[the Warning Framework|The-Warning-Framework]]
 * **warngoal** See [[the Warning Framework|The-Warning-Framework]]

##The Functions
###.init_data_def([data_def = None, init_start_node = True)
This gets called on class initialization. But if you want to apply another **data_def** to the same data, call this function to reinitialize. If no **data_def** is supplied the current one is reinitialized. It sets the timezone, current_date and reads in the **"empty-values"** keyword. This is later used by the [[.link_values()|DataTreeShell#link_valueslinkdata]] function. If the **.searchtree** attribute was already initialized (through the [[.init_data()|DataTreeShell#init_datadata-init_start_node--true]] function) the [[.searchtree.check_data_def()|Syntax#datatreegrabdatatreeoutputsysstdout-warnaction--default-warngoal--sysstderr]] function is called and if **init_start_node** = True also the [[.searchtree.find_start_node()|Syntax#datatreegrabdatatreeoutputsysstdout-warnaction--default-warngoal--sysstderr]] function.

###.get_url([url_data = None])
This function returns a 5 part tuple containg:
 1. An URL extracted from the **"url"** keyword in **data_def**.
If it returns a string, this is literally return. If it is a list every item is evaluated according to the [[The data_def language URL extension|data_def_language#the-data_def-language-url-extension]] and concatenated into a single string.
 1. An encoding string (e.g. "utf-8" or "iso-8859-1") extracted from the **"encoding"** keyword in **data_def**.
 1. 
A dict of header items and values or an Accept header string (e.g. "application/json", "text/html" or whatever that site expects)
 1. A dict with post data items and values
 1. True/False on whether this URL will return JSON

###.url_functions(urlid[, data = None])

###.add_on_url_functions(urlid[, data = None])

###.init_data(data[, init_start_node = True])

###.extract_datalist([init_start_node = False])

###.link_values(linkdata)

###.link_functions(fid[, data = None, default = None])

###.add_on_link_functions(fid[, data = None, default = None])

##The URL functions

##The Link functions
