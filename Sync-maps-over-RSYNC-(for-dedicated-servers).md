**RSYNC** server: `rsync://resource.openra.net/`<br />
There is a directory with maps in there called `maps`<br />
<br />
Example of a command you can add to your crontab file to sync maps for your dedicated servers:

```rsync --delete -ap rsync://resource.openra.net/maps/ /home/<username>/.openra/maps/```

Why do I use such a destination location? You may notice that rsync directory already has a structure where maps are stored in ```<mod>``` subdirectories. It's the same way OpenRA uses to store maps, so you may find this approach comfortable.