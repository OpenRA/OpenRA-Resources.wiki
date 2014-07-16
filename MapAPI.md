# Map API
## Download map using it's Hash:<br>
<pre>http://resource.openra.net/map/MAPHASH</pre>
_where **MAPHASH** is a hash uid for requested map._<br>
Map will be served with Content-Disposition header and name will look like: **mapname-revisionid.oramap**.<br>
If map with specified hash is not found, 404 error is served.<br>
## Get map info by title:<br>
<pre>http://resource.openra.net/map/title/MAPTITLE</pre>
_where **MAPTITLE** is a part of map's title for requested map._<br>
You must be more exact to find map you need.<br>
As a result of request, you will get a JSON page with basic map information.<br>
If map with specified title is not found, 404 error is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>
## Get map info by hash:<br>
<pre>http://resource.openra.net/map/hash/MAPHASH[,MAPHASH1,MAPHASHn]</pre>
_where **MAPHASH** is a hash uid for requested map._<br>
As a result of request, you will get a JSON page with basic map information.<br>
If map with specified hash is not found, 404 error is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>
## Get map info by ID:<br>
<pre>http://resource.openra.net/map/id/MAP_ID[,MAP_ID1,MAP_IDn]</pre>
_where **MAP_ID** is an ID for requested map._<br>
As a result of request, you will get a JSON page with basic map information.<br>
If map with specified ID is not found, 404 error is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>
## Get map url by hash<br>
<pre>http://resource.openra.net/map/url/MAPHASH</pre>
_where **MAPHASH** is a hash uid for requested map._<br>
AS a result of request, you will get a JSON page containing map's url and some additional info you might need.<br>
If map with specified hash is not found, 404 error is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>
## Get minimap by hash:<br>
<pre>http://resource.openra.net/map/minimap/MAPHASH</pre>
_where **MAPHASH** is a hash uid for requested map._<br>
As a result of request, you will get a JSON page containing bytes of minimap for requested map encoded using base64 encoding; there will be some additional info you might need.<br>
To get a minimap image, you have to decode provided base64 string and dump received bytes into file.<br>
If map with specified hash is not found, 404 error is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>
## Get info of the newest map:<br>
<pre>http://resource.openra.net/map/lastmap/</pre>
As a result of request, you will get a JSON page with basic map information.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>

***

## Get a filtered list of maps:<br>
_note: this list includes basic map information with url and minimap for it._
### Simple list for mod:<br>
<pre>http://resource.openra.net/map/list/MOD</pre>
_where **MOD** is a mod name (ra,d2k,cnc, etc.)._<br>
As a result of request, you will get a JSON page for 1 or more maps.<br>
If mod is invalid, 404 error is served.<br>
### Change order of result items:<br>
<pre>http://resource.openra.net/map/list/MOD/ORDER</pre>
_where **MOD** is a mod name (ra,d2k,cnc, etc.) and **ORDER** is one of: **players**,**-players**,**posted**,**-posted**,**rating**,**-rating**,**downloaded**,**-downloaded**,**title**,**-title**,**author_name**,**-author_name**._<br>
<pre>players: sort by map slots, descending</pre>
<pre>posted: sort by date of publishing, descending</pre>
<pre>rating: sort by rating for map, descending</pre>
<pre>downloaded: sort by amount of downloads, descending</pre>
<pre>title: sort by map name, in alphabetical order</pre>
<pre>author_name: sort by author name, in alphabetical order</pre>
Adding "**-**" char at the beginning of filter name, will reverse order.<br>
If mod is invalid, 404 error is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>
### Show maps made by some author:<br>
<pre>http://resource.openra.net/map/list/MOD/author/AUTHORNAME</pre>
_where **MOD** is a mod name (ra,d2k,cnc, etc.) and **AUTHORNAME** is a name of author for maps._<br>
As a result of request, you will get a JSON page for 1 or more maps made by specified author.<br>
If mod is invalid, 404 error is served; If author is not found, empty JSON list is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>
### Show maps uploaded by some person:<br>
<pre>http://resource.openra.net/map/list/MOD/uploader/UPLOADERNAME</pre>
_where **MOD** is a mod name (ra,d2k,cnc, etc.) and **UPLOADERNAME** is a name of person who uploaded maps you want to see._<br>
As a result of request, you will get a JSON page for 1 or more maps uploaded by specified person.<br>
If mod is invalid, 404 error is served; If uploader is not found, empty JSON list is served.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>

***

## Get a filtered list of maps in simple format for dedicated servers usage:<br>
<pre>http://resource.openra.net/map/sync/MOD</pre>
_where **MOD** is a mod name (ra,d2k,cnc, etc.)._<br>
AS a result of request, you will get a simple page downloaded with filename equal to **MOD** containing a list of map urls separated by new line.<br>
Only 'good' maps appear in that list and only the latest revision of a particular map.<br>
Note that dedicated server admins do not actually need to use this API as there is a trigger on website itself which uses it and dumps symlinks to maps into RSYNC directory, which is more comfortable to manage ([see docs](https://github.com/ihptru/OpenRA-Content-Engine/wiki/Sync-maps-over-RSYNC)).<br>
If list of url's is empty, 404 error is served (unknown mod or no maps allowed for downloading).<br>
## Get a list of ALL maps (including all revisions and maps which are not suitable for playing) in simple format:<br>
<pre>http://resource.openra.net/map/syncall/MOD</pre>
_where **MOD** is a mod name (ra,d2k,cnc, etc.)._<br>
AS a result of request, you will get a simple page downloaded with filename equal to **MOD** containing a list of ALL map urls (even broken and not suitable for playing) separated by new line.<br>
If list of url's is empty, 404 error is served (unknown mod or no maps found).<br>