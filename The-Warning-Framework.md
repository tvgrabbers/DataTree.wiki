#The Warning Framework
[The python Warnings Class](https://docs.python.org/2/library/warnings.html)

As of version 1.1 there is a Warnings Framework in place. It will post a Warning when any non-fatal error occurs while processing a data page. You can set what will be done with the warnings through the **warnaction** option on creating a [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout-warnaction--default-warngoal--sysstderr]], [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout-warnaction--default-warngoal--sysstderr]] or [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]] object. **warnaction** is a string and can have the following values:
 * "error": turn warnings into exceptions  
You probably do not want to use this one.
 * "ignore": never print warnings  
This would probably be a good setting once your application is tested and working
 * "always": always print warnings  
This is a good setting while testing a new **data_def**
 * "default": print the first occurrence of a warning for each location where the warning is issued  
This is the default. If you send the output to a logfile this is a good setting.
 * "module": print the first occurrence of a warning for each module where the warning is issued  
 * "once": print only the first occurrence of a warning, regardless of location  

By default warnings are send to sys.stderr. However you can change this to any file or Queue object with the **warngoal** option on creating a [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout-warnaction--default-warngoal--sysstderr]], [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout-warnaction--default-warngoal--sysstderr]] or [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]] object. A Queue object is handy when you are working with multiple threads, with your logger on its own thread at the end of the Queue.  
The Warnings are grouped in an hierarchical structure of UserWarning classes. These are a special case of exceptions:
 * **dtWarning**: All warnings emitted by **DataTreeGrab**
   * **dtDataWarning**: Warnings on reading your data into the tree or when trying to extract data from an invalid tree.
   * **dtdata_defWarning**: All warnings emitted while processing a data page through a [[data_def|data_def_language#the-data_def-language]]
     * **dtCalcWarning**: Warnings while processing any of the [[Data Manipulation statements|data_def_language#data-manipulation-statements]]
   * **dtUrlWarning**: Warnings while extracting an url through [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]]
   * **dtLinkWarning**: Warnings while processing the link functions through [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]]

You can access the active warnings object for detailed handling through `sys.modules['DataTreeGrab']._warnings`