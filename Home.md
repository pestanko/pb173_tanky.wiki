# Project PB173 - Internet of Tanks

## Contributors
* Wermington (410338)
* pthutta (433395)
* eamileann (379389)
* kejnar (410229)


## Info:
* Coding Style: **Kernel**
* Logging: OWN - Syslog support - as ".so" file
* Build: **CMake** ?


## TODO:
* **World**
 * signály
 * world komunikuje s tanky pomocí nepojmenované roury, více
u tanků
 * 
* **Tank**
* **Tank Client**
* **World Client**
 - All
* **Other**

## In Progress
* **World**
 * /var/run/world.pid - Wermington
 * --round-time N - Wermington
* **Tank**
* **Tank Client**
* **Other**


## Done:
* **World**
 * Fork Tanks
 * Arguments
 * NCurses - Draw map
 * Parse input - check if number ...
 * Restructurize - split definition into multiple files (draw.h/c, tank.h/c)
 * Respawn tanks
* **Tank**
 * Arguments
 * Sleep
* **Tank Client**
  * Arguments
* **Other**
 * File Structure
 * CMakeFiles
 * Logger