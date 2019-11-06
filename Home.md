# Comados utilizados
* Git clone https://github.com/kaaraan99/ExamenKARANPREM.git
* Ls –la
* Cd ExamenKARANPREM
* Nano README.md
* Nano .gitignore
* Git status
* Git add .
* Git status
* Git commit –m “Primer push”
* Git push origin master
* Nano .gitignore
* Git add .
* Git commit –m “Primer commit de archivos y .gitignore” 
* Git branch modheroes
* Git checkout modheroes
* Nano héroes.md
* Git add héroes.md
* Git commit –m “Cambiando algunos heroes”
* Nano ciudades.md
* Git add ciudades.md
* Git commit –m “Añadiendo el fichero ciudades”
* Git checkout master
* Nano héroes.md
* Git add héroes.md
* Git commit –m “Añadiendo a Supergirl y Shazam”
* Git branch modmisiones
* Git checkout modmisiones
* Nano misiones.md
* Git add misiones.md
* Git commit –m “Actualizando misiones”
* Git merge modheroes (entra en modo merging)
* Nano héroes.md
* Git add héroes.md
* Git commit –m “Uniendo ramas modheroes y modmisiones”
* Git push origin modmisiones
* Git checkout master
* Git merge modmisiones
* Git branch –d modheroes
* Git branch –d modmisiones
* Git reset --mixed  6ab3880
# Explicacion sobre el ejercicio propuesto:
>He comenzado creando el README.md y el .gitignore, lo he subido a [Github](www.github.com/kaaraan99/ExamenKARANPREM) y he ido editando los archivos que se pedian desde la misma rama y otras ramas. Cada modificacion que hacia sobre un archivo se tenia que subir al stage de Index y despues hacer el commit para pasarlo a History. Despues de haber realizado varios cambios he tenido que juntar las ramas creadas, es decir **modmisiones** y **modheroes**. Al juntar **modheroes** con **modmisiones** me ha dado error el archivo de _heroes.md_. Lo he solucionado accediendo al archivo, borrando los errores y volviendolo a subir. Finalmente he juntado la rama **modmisiones** con la rama **master**. 
>
>Para acabar el ejercicio hemos tenido que volver a un commit hecho anteriormente, el cual daba igual si se hacia con un _git reset --soft_ o _git reset --mixed_, ya que la cuestion era volver a dicho commit. En mi caso he utilizado _git reset --mixed 6ab3880_, donde 6ab3880 es el nombre del log al que queriamos volver. Antes de realizar dicho reset hemos tenido >
que abrir un issue asignado a nosotros mismos. Tras haber vuelto al log que se nos pedia he cerrado al issue.
>
>Finalmente hemos tenido que redactar un minitexto utilizando [Markdown](https://markdown.es/) para demostrar que somos capaces de utilizar dicho lenguaje correctamente.