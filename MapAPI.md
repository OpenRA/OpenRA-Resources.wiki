# Map API
## Download map using its Hash:<br>
<pre>http://resource.openra.net/map/MAPHASH</pre>
_where **MAPHASH** is a hash uid for requested map._<br>
Map will be served with Content-Disposition header and name will look like: **mapname-revisionid.oramap**.<br>
If map with specified hash is not found, 404 error is served.<br>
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
## Get info of the newest map:<br>
<pre>http://resource.openra.net/map/lastmap/</pre>
As a result of request, you will get a JSON page with basic map information.<br>
If **/yaml/** prefix is added in the end of URL, YAML page will be served.<br>