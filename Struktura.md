#Struktura:

### World - demon
* Vytvara subor: /tmp/world.pid
* Vytvara subor: /tmp/world_client.pipe
* Dynamicky loaduje tank kniznicu (dlopen, dlclose ...)
* Spusta tank ako samostatne vlakno



### Tank - kniznica
* Spracovava signaly
* Robi akcie 
* Zapisuje do pipe a odosiela do world