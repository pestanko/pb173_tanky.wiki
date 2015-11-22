# Project PB173 - Internet of Tanks

## Struktura:
[TU](https://github.com/wermington/pb173_tanky/wiki/Struktura)

## Contributors
* Wermington (410338)
* pthutta (433395)
* eamileann (379389)
* kejnar (410229)


# TODO:
* ak by ste sa moc nudili prerobte cely projekt tak, aby nevyuzival board - ale pole tankov =>
* bude pole tankov ktore bude obsahvoat ukazatele na strukturu tank_info a bude sa prechadzat len ta
* treba k tomu napisat funkcie:
 * check collision
 * prepisat ostatne
 * funkciu ktorej zadate suradnice a ona vrati: 0 - neni tank, 1 - je tank

## Info:
* Coding Style: **Kernel**
* Logging: OWN - Syslog support - as ".so" file
* Build: **CMake** 


## TODO:
* **World**
 * Logging of destroyed tanks
 * React to destroyed tanks
* **Tank**
 * Output action to pipe -- HMM... -- NOT TESTED
 * Tank is not responding to USR2 signal -- no idea why -- please refactor
* **Tank Client** - nothing to do
* **World Client** - for now done.
* **Other**

## In Progress
* **World**
 * Send / receive signals
 * Read action from pipes
 * Round system
* **World Client**
 * for scanf - use thread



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
 * Format map in pipe
 * fork to thread
  * pass pipe as thread parameter
 * threads - mask signals
 * w_info->board substituted by w_info->tanks
 * inotify a lock PIDu

* **World Client**
 * help
* **Tank**
 * Arguments
 * Sleep
 * Reacting to signals
 * Do action
* **Tank Client**
  * Arguments
* **World Client**
* **Other**
 * File Structure
 * CMakeFiles
 * Logger