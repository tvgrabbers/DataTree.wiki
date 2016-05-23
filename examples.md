##Example 1
Example of linking to a subdata-list in JSON
```
[{"key":"abstract_key", "link":1},
	{"path":"root"},
	{"key":"library"},
	{"path":"all"},
	{"key":"abstracts"},
	{"keys":{"abstract_key":{"link":1}}},
	{"key":"name","default":""}],
[{"key":"season_key", "link":2},
	{"path":"root"},
	{"key":"library"},
	{"path":"all"},
	{"key":"seasons"},
	{"keys":{"season_key":{"link":2}}},
	{"key":"season_number","default":0, "type":"int"}],

```
##Example 2
Retrieve the same value both from the current JSON-list item and the next. Do not use this on JSON dicts as Python does randomize the order of items in a dict.
```
[{"key":"unixtime", "type":"timestamp"}],
[{"select":"index", "link":1},
	{"path":"parent"}, 
	{"index":{"link":1,"calc":["plus",1]}},
	{"key":"unixtime", "type":"timestamp"}], 
```
And similar on HTML code
```
[{"path":"parent","select":"index", "link":1}, 
	{"path":"parent"}, 
	{"tag":"div", "attrs":{"class":"program"}, "index":{"link":1,"calc":["plus",1]}},
	{"tag":"div", "attrs":{"class":"time"}, "type":"time"}],
```
##Example 3
Linking two tags as a name/value pair
```
[{"tag":"div", "attrs":{"class":null}},
	{"tag":"label"},
	{"path":"parent", "name":{"select":"text", "rstrip":":", "lower":""}},
	{"tag":"span", "select":"text"}]

```