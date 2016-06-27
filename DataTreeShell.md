#The DataTreeShell wrapper class
This is a wrapper class around [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]]/[[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags---print_tags--false-output--sysstdout-warnaction--default-warngoal--sysstderr]]/[[JSONtree|Syntax#datatreegrabjsontreedata-output--sysstdout-warnaction--default-warngoal--sysstderr]]. It offers some pre- and post-processing functionality and auto-selection between JSON and HTML. The DATAtree once initialized can be accessed trough the **.searchtree** attribute. While the DATAtree classes focus on the data to be read into the tree, DataTreeShell focussus on the data_def with data extraction into and out of the tree being one of the functions.  
The following functions in [[DATAtree|Syntax#datatreegrabdatatreeoutput-sysstdout-warnaction--default-warngoal--sysstderr]] are also available here. See there for a description:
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
####.init_data_def([data_def = None, init_start_node = True)
This gets called on class initialization. But if you want to apply another **data_def** to the same data, call this function to reinitialize. If no **data_def** is supplied the current one is reinitialized. It sets the timezone, current_date and reads in the **"empty-values"** keyword. This is later used by the [[.link_values()|DataTreeShell#link_valueslinkdata]] function. If the **.searchtree** attribute was already initialized (through the [[.init_data()|DataTreeShell#init_datadata-init_start_node--true]] function) the [[.searchtree.check_data_def()|Syntax#datatreegrabdatatreeoutputsysstdout-warnaction--default-warngoal--sysstderr]] function is called and if **init_start_node** = True also the [[.searchtree.find_start_node()|Syntax#datatreegrabdatatreeoutputsysstdout-warnaction--default-warngoal--sysstderr]] function.

####.get_url([url_data = None])
This function returns a 5 part tuple containg:
 1. An URL extracted from the **"url"** keyword in **data_def**.
If it contains a string, this is literally return. If it is a list every item is evaluated according to the [[The data_def language URL extension|data_def_language#the-data_def-language-url-extension]] and concatenated into a single string.
 1. An encoding string (e.g. "utf-8" or "iso-8859-1") extracted from the **"encoding"** keyword in **data_def**.
 1. 
   * A dict of header items and values extracted from the **"url-header"** keyword in **data_def**.  
Each value in the dict is evaluated according to the [[The data_def language URL extension|data_def_language#the-data_def-language-url-extension]]
   * or an Accept header string (e.g. "application/json", "text/html" or whatever that site expects) extracted from the **"accept-header"** keyword in **data_def**.
 1. A dict with post data items and values extracted from the **"url-data"** keyword in **data_def**.  
Each value in the dict is evaluated according to the [[The data_def language URL extension|data_def_language#the-data_def-language-url-extension]]
 1. True/False on whether this URL will return JSON. It looks in **"data-format"** in **data_def** and if it finds 'json' in there it returns True, else False.

####.init_data(data[, init_start_node = True])
If you call the class with a value for **data**, this gets called on class initialization. Else you call it once you have retrieved your data or if you want to use the same **data_def** on another data-set.  
It initializes a new [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]] object and places it in the **.searchtree** attribute. If the data is a list or dict it call [[JSONtree()|Syntax#datatreegrabjsontreedata-output--sysstdout-warnaction--default-warngoal--sysstderr]]. If it is a string starting wit **`"<"`** it calls [[HTMLtree()|Syntax#datatreegrabhtmltreedata-autoclose_tags---print_tags--false-output--sysstdout-warnaction--default-warngoal--sysstderr]]. In the later case you can use the **"autoclose-tags"** keyword in your **data_def** to supply a list of tags to autoclose. If your HTML data consists out of more than one HTML tree, you need to encapsulate it into a single root tag. Set the **"enclose-with-html-tag"** keyword value in **data_def** to True to add a leading **`"<html>"`** and a trailing **`"</html>"`** to the datastring. If neither HTML nor JSON data is recognized, nothing is done.  
Next it copies its own values for the debug settings of **.show_result** and **.print_searchtree** to the new [[DATAtree|Syntax#datatreegrabdatatreeoutput--sysstdout-warnaction--default-warngoal--sysstderr]] object and runs the [[.searchtree.check_data_def(data_def)|Syntax#check_data_defdata_def]] function. Last if **init_start_node** is set to True it runs [[.searchtree.find_start_node()|Syntax#find_start_nodedata_def--none]].

####.extract_datalist([init_start_node = False])

####.link_values(linkdata)

