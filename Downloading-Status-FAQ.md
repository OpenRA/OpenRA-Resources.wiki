There are 4 reasons why map can't be automatically downloaded by OpenRA game:

* Requires Upgrade (Lint check failed)
* There are 3 or more active reports
* Content owner manually clicked "set downloading false"
* Max player slots is 0

If any of above statements is met, map is forbidden for in-game downloading.

_Notice:"downloading" field in MapAPI includes all 4 checks!_

As about "Synchronization with Dedicated servers" state, it's forbidden if any of above statements is met or if it was set manually to that value over User Interface.