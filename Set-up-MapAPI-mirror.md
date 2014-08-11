**_deprecated_**

####There are 2 global steps:
 * setup RSYNC client to fetch maps (you will get only maps which are approved by a primary Map API)
 * configure and run [OpenRA Map API mirror Client](https://github.com/ihptru/openraMapAPImirror)

#### First step, setup RSYNC
Add to your crontab file next command (change destination path):

```
rsync --delete -ap rsync://resource.openra.net/MapAPImirror/ /path/to/where/you/want/maps/to/be/stored/
```

#### Second step, configure client
You have to set up a small Django project: [OpenRA Map API mirror Client](https://github.com/ihptru/openraMapAPImirror)<br />
It does not require any additional dependencies, only Django Web Framework.<br />
It's simple enough so you can use Django embedded web server to run it (just change address:port):

```
python manage.py runserver 127.0.0.1:8000
```

or you can set it up to work with any other webserver.<br /><br />
The only additional thing you have to do is to change ```PATH_TO_MAPS``` setting in ```openraMapAPI/settings.py``` file to point it to a location where you store maps over RSYNC.

**_deprecated_** (_and functionality at OpenRA Resource Center is removed_)