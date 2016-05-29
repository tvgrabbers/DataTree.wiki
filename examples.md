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
The dataset being queried:
```
{
    "schedule": [
        {"abstract_key":"132237",
            "season_key":"351987",
            "episode_key":"352024",
            "station":"RTL4",
            "rerun":false,
            "unixtime":1454800860},
...
    ],
    "library": [{
        "abstracts": [
            {"abstract_key":"132237",
                "name":"RTL Nieuws"},
...
        ],
        "seasons": [
            {"season_key":"351987",
                "season_number":"84",
                "name":"Seizoen 84"},
...
        ]
    }]
}

```
As no further data definition is added, the link will contain the default being the key value. Next in the abstracts and seasons list, the dict containing this value under the abstract_key/season_key is selected.
##Example 2
Retrieve the same value both from the current JSON-list item and the next. Do not use this on JSON dicts as Python does randomize the order of items in a dict. See the dataset in the previous example. Here the index value is selected to be stored in the link, going to the next item in the list.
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
With the following dataset:
```
<div class="program">
	<div class="time">09:00</div>
	<div class="title">
		<a href="http://www.nieuwsblad.be/tv-gids/een/gisteren/zomerbeelden">Zomerbeelden</a>
	</div>
</div>
<div class="program">
	<div class="time">10:00</div>
	<div class="title">
		<a href="http://www.nieuwsblad.be/tv-gids/een/gisteren/radio-2-op-een">Radio 2 op &#233;&#233;n</a>
	</div>
</div>
```
##Example 3
Linking two tags as a name/value pair. The text content of the label tag is stored in lower-case and with the trailing ":" removed. The name definition seems on the wrong place as you would expect it in the `{"tag":"label"}` node_def. On thinking deeper you will realize that you're still in the parent node at that moment.
```
[{"tag":"div", "attrs":{"class":null}},
	{"tag":"label"},
	{"path":"parent", "name":{"select":"text", "rstrip":":", "lower":""}},
	{"tag":"span", "select":"text"}]
```
On the following dataset:
```
    <div class='details'>
        <div class='program-details-title'>
            <label>Programmanaam:</label>
            <span> Vranckx</span>
        </div>
        <div class='program-details-time'>
            <label>Datum en tijd:</label>
            <span> 29-11-2015, 19u30 - 20u00</span>
        </div>
        <div class='program-details-genre'>
            <label>Genre:</label>
            <span> reportage</span>
        </div>
        <div class='program-details-genre'>
            <label>Zender:</label>
            <span> Canvas</span>
        </div>
        <div class='program-details-presentation'>
            <label>Presentatie:</label>
            <span> Rudi Vranckx</span>
        </div>
    </div>
</div>
```
##Example 4
An example of using the "member-off" keyword. Any resulting value of this selection not in the **self.value_filters["channelid"]** list will result in the containing keynode being dumped. As this value is retrieved from a node way up the tree, covering multiple desired keynodes, it can not be used as a keynode. You can of cause filter the resulting data afterwards, but by doing this early, you reduce the amount of data retrieved and probably reduce on needed memory and time. 
```
"key-path":[
	{"tag":"div", "attrs":{"id":"tvprograms"}},
	{"tag":"div", "attrs":{"id":"program-channel-programs"}},
	{"tag":"div", "attrs":{"id":"programs-content"}},
	{"tag":"div", "attrs":{"class":"slider"}},
	{"tag":"div", "attrs":{"class":{"not":["time-elapsed"]}}},
	{"tag":"div"},
	{"tag":"div"},
	{"tag":"h3", "attr":"id"}
	],
"values":[
	[{"path":"parent"},
		{"path":"parent"},
		{"path":"parent","attr":"class","split":[["\\s",0]],"member-off":"channelid"}],
```

##Example 5
In case you have a list of keynodes divided into groups by intermediate nodes, you can select the last occurrence of that intermediate node with the "previous" and "last" keywords. Check this html code:
```
<TABLE cellpadding="0" cellspacing="0" border="0">
	<TR>
		<TD valign="top" class="pgMenuKopSub" style="font-size:0.7em">
			<I><A name="A">Landelijke publieke zenders:</A></I>
		</TD>
  ...
	</TR>
	<TR>
		<TD valign=top class="pgMenuInhoud" style="border-right-color: #BBDDFF">
  ...
			<P class="pnZender" style="margin-right: 30px; width:124px">
				<IMG src="/img/logo/npo-radio-1.png" width=20 height=20/>
				NPO Radio 1
			</P>
		</TD>
  ...
	</TR>
  ...
	<TR>
		<TD valign="top" class="pgMenuKopSub" style="font-size:0.7em">
			<I><A name="B">Landelijke commerci&euml;le zenders:</A></I>
		</TD>
  ...
	</TR>
	<TR>
		<TD valign=top class="pgMenuInhoud" style="border-right-color: #BBDDFF">
 ...
			<P class="pnZender" style="margin-right: 30px; width:124px">
				<IMG src="/img/logo/100procentnl.png" width=20 height=20/>
				100%NL
			</P>
		</TD>
  ...
	</TR>
  ...
</TABLE>
```
And the following `data_def`:
```
{"key-path":[
	{"tag":"tr"},
	{"tag":"td", "attrs":{"class":"pgMenuInhoud"}},
	{"tag":"p", "attrs":{"class":"pnZender"}},
	{"tag":"img", "select":"tail"}
	],
"values":[
	[{"path":"parent"},
		{"path":"parent"},
		{"tag":"a", "attr":"href", "first":"","split":[["/",2]],"type":"lower-ascii"}],
	[{"path":"parent"},
		{"path":"parent"},
		{"path":"parent", "select":"index", "link":1},
		{"path":"parent"},
		{"tag":"tr", "index":{"link":1,"previous":""}},
		{"tag":"td", "attrs":{"class":"pgMenuKopSub"}},
		{"tag":"i"},
		{"tag":"a", "attr":"name", "replace":{"a":11,"b":11,"c":17,"d":17}, "last":""}]
]}
```