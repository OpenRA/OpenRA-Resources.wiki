### API is used to post crash logs if OpenRA game occurred an exception.<br>
### Note: officially this API is not used.<br>
Usage:<br>
<pre>http://resource.openra.net/crashlogs/</pre>
Accessing this page it's required to send POST request with:<br>
```gameID: Game's UID```<br>
```desync: False|True```<br>
```description: text```<br>
and FILES (with name="logs") including log files compressed into zip archive (no sub directories inside!)<br>
<br>
Example:<br />
<pre>curl -F gameID=<b>PUTIDHERE</b> -F desync=False -F description=<b>test</b> -F "logs=@<b>PATHTOFILE.zip</b>" http://resource.openra.net/crashlogs/</pre>
<br />
_make sure you have **@** char set before path to zip file_

Reports will be posted at https://github.com/ihptru/OpenRA/issues or appended to existings issues automatically.<br>
Gists and gist diffs will be created for syncreports.