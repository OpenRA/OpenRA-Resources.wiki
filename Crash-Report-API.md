### API is used to post crash logs if OpenRA game occurred an exception.<br>
Usage:<br>
<pre>http://resource.open-ra.org/crashlogs/</pre>
Accessing this page it's required to send POST request with:<br>
```gameID: Game's UID```<br>
```desync: False|True```<br>
and FILES including exception.log and (if it's desync) syncreport.log<br>