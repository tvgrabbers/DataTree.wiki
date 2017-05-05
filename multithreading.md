## Multi-threading

This API should be thread-save. Both the [[DATAtrees|Syntax#datatreegrabdatatree]] and the [[DATAnodes|Syntax#datatreegrabdatanode]] contain an [RLock()](https://docs.python.org/2/library/threading.html#threading.RLock) that is called before any potential data-changing action.
