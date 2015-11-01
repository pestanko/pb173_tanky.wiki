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
 * Logging of destroyed tanks
 * Format map in pipe
* **Tank**
 * Output action to pipe
* **Tank Client**
* **World Client**
 - All
* **Other**

## In Progress
* **World**
 * Send / receive signals
 * Read action from pipes
 * Round system
* **Tank**
 * Do action (kejnar)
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
 * /var/run/world.pid
 * --round-time N
 * Pipes for tanks
* **Tank**
 * Arguments
 * Sleep
 * Reacting to signals
 * Do action
* **Tank Client**
  * Arguments
* **Other**
 * File Structure
 * CMakeFiles
 * Logger