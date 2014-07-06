There are 4 reasons why map can't be automatically downloaded by OpenRA game:

* Requires Upgrade (Lint check failed)
* There are 3 or more active reports
* Content owner manually clicked "set downloading false"
* Max player slots is 0

If one of above statements is met, map is forbidden for in-game downloading.

_Notice:"downloading" fields in MapAPI includes all 4 checks!_