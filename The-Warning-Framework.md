#The Warning Framework
[The python Warnings Class](https://docs.python.org/2/library/warnings.html)

As of version 1.1 there is a Warnings Framework in place. With version 1.1.4 we have created our own implementation, leaving out the command-line interface and adding some extra filtering options and making it more thread-proof. It will post a Warning when any non-fatal error occurs while processing a data page. You can set what will be done with the warnings through the **warnaction** option on creating a [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout-warnaction--default-warngoal--sysstderr]], [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout-warnaction--default-warngoal--sysstderr]] or [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]] object. **warnaction** is a string and can have the following values:
 * "error": turn warnings into exceptions  
You probably do not want to use this one.
 * "ignore": never print warnings  
This would probably be a good setting once your application is tested and working
 * "always": always print warnings  
This is a good setting while testing a new [[data_def|Glossary#data_def]]
 * "default": print the first occurrence of a warning for each location where the warning is issued  
This is the default. If you send the output to a logfile this is a good setting.
 * "module": print the first occurrence of a warning for each module where the warning is issued  
 * "once": print only the first occurrence of a warning, regardless of location  

By default warnings are send to sys.stderr. However you can change this to any file or Queue object with the **warngoal** option on creating a [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout-warnaction--default-warngoal--sysstderr]], [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout-warnaction--default-warngoal--sysstderr]] or [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]] object. A Queue object is handy when you are working with multiple threads, with your logger on its own thread at the end of the Queue.  
The Warnings are grouped in an hierarchical structure of UserWarning classes. These are a special case of exceptions:
 * **dtWarning**: All warnings emitted by **DataTreeGrab**
   * **dtDataWarning**: Warnings on reading your data into the tree or when trying to extract data from an invalid tree.
   * **dtdata_defWarning**: All warnings emitted while processing a data page through a [[data_def|Glossary#data_def]]
     * **dtParseWarning**: Warnings while parsing through the [[node_defs|Glossary#node_def]] in a [[data_def|Glossary#data_def]]
     * **dtCalcWarning**: Warnings while processing any of the [[Data Manipulation statements|data_def_language#data-manipulation-statements]]
   * **dtUrlWarning**: Warnings while extracting an url through [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]]
   * **dtLinkWarning**: Warnings while processing the link functions through [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]]

As of version 1.1.4, on starting a [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout-warnaction--default-warngoal--sysstderr]], [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout-warnaction--default-warngoal--sysstderr]] or [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]]
you can also supply a [[caller_id|Glossary#caller_id]] which defaults to `0`. If you have more then one tree in your script it helps identifying the source of a warning. Also all warning filters are added under this number and for every tree only filters with this number or with number 0 are used. The [[caller_id|Glossary#caller_id]] of the tree issuing the warning is named in the warning text.  
Also all warnings now have a severity ID of 1, 2 or 4:
 * 1 meaning probably fatal. These are mostly dtDataWarnings, but also a missing or invalid part of your [[data_def|Glossary#data_def]] will be seen as severity 1
 * 2 meaning the warning probably was caused by an error in your [[data_def|Glossary#data_def]]
 * 4 meaning something occurred, but it very probably was not serious and caused by variations in your data page. 

If you choose to use a queue as your **warngoal** every warning is put there as a three part tuple:
 * the message text
 * the [[caller_id|Glossary#caller_id]]
 * the [[severity|Glossary#severity]]

You can access the active warnings object for detailed handling through `sys.modules['DataTreeGrab']._warnings` and we will in the future add pass-through functions to [[HTMLtree|Syntax#datatreegrabhtmltreedata-autoclose_tags-print_tagsfalse-outputsysstdout-warnaction--default-warngoal--sysstderr]], [[JSONtree|Syntax#datatreegrabjsontreedata-outputsysstdout-warnaction--default-warngoal--sysstderr]] and [[DataTreeShell|Syntax#datatreegrabdatatreeshelldata_def-data--none-warnaction--default-warngoal--sysstderr]]