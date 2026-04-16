# Cuestionario Práctico: Máquinas Virtuales, Docker y GitHub Actions

## Máquinas Virtuales
#### Alumno: Olaf Da Costa Bais
#### Fecha: 16/04/2026



1. ¿Qué es una máquina virtual y para qué se utiliza?

Es una computadora simulada dentro de otra. Se usa para probar sistemas operativos o programas sin afectar la PC real.

2. Nombrá dos diferencias entre una máquina virtual y una computadora física.

- La VM comparte hardware con el host, mientras que la física usa su propio hardware dedicado.
- La VM se ejecuta como software dentro de otro sistema; la física es el sistema base.

3. ¿Qué función cumple un hipervisor?

Es el programa que crea y administra las máquinas virtuales.

4. Mencioná dos programas que permitan crear máquinas virtuales.

VirtualBox y VMware.

5. ¿Qué significa asignar 4 GB de RAM a una máquina virtual?

Significa que le estás dando 4 GB de memoria de tu PC para que la máquina virtual funcione.

6. ¿Qué es una imagen ISO y para qué sirve?

Es un archivo con un sistema operativo que sirve para instalarlo en una máquina virtual o PC.

7. ¿Para qué se utiliza SSH al conectarse a una máquina virtual Linux?

Se utiliza SSH para conectarse de manera remota y controlar la máquina virtual con comandos.

8. Escribí el comando para conectarte por SSH al usuario admin en la IP 192.168.1.50:

> ssh admin@192.168.1.50

9. ¿Qué significa que una máquina virtual sea efímera?

Significa que no guarda cambios al apagarse.

10. ¿Qué ventaja tiene usar snapshots en una VM?

Permite volver a un estado anterior si algo falla.

---

## Docker

11. ¿Cuál es la diferencia entre imagen Docker y contenedor Docker?

La imagen es el archivo que tiene todo lo necesario para ejecutar y el contenedor es la imagen ejecutándose.

12. ¿Qué comando muestra los contenedores en ejecución?

> docker ps

13. ¿Qué comando muestra todos los contenedores, incluso detenidos?

> docker ps -a

14. ¿Qué comando se usa para descargar una imagen de Ubuntu?

> docker pull ubuntu

15. ¿Qué comando crea y ejecuta un contenedor Ubuntu interactivo?

> docker run -it ubuntu

16. ¿Qué significa mapear el puerto 8080:80?

Significa que el puerto 8080 del host se conecta al puerto 80 del contenedor.

17. Nombrá tres estados posibles de un contenedor Docker.

Running (en ejecución), Stopped (detenido) y Paused (pausado).

18. ¿Qué comando detiene un contenedor llamado webapp?

> docker stop webapp

19. ¿Qué comando elimina un contenedor llamado mysql-db?

> docker rm mysql-db

20. Escribí un ejemplo simple de docker run con nginx exponiendo puerto 8080.

> docker run -d -p 8080:80 nginx

---

## GitHub Actions

21. ¿Qué es GitHub Actions?

GitHub Actions es una herramienta para automatizar tareas como tests, builds y deploys.

22. ¿Para qué sirve un archivo YAML en GitHub Actions?

Un archivo YAML sirve para definir los pasos del workflow.

23. ¿En qué carpeta se guardan los workflows?

> .github/workflows/

24. ¿Qué evento ejecuta un workflow cuando se hace push al repositorio?

El evento push.

25. ¿Qué hace la action actions/checkout?

Descarga el código del repositorio en el runner.

26. ¿Qué hace la action actions/setup-node?

Instala y configura Node.js.

27. ¿Para qué sirve automatizar tests en CI/CD?

Sirve para detectar errores automáticamente antes de subir cambios.

28. Escribí una estructura mínima de workflow con push.

on: push

 jobs:
 
   build:
 
     runs-on: ubuntu-latest
 
     steps:
 
       - uses: actions/checkout@v3

29. ¿Qué ventaja tienen las runners efímeras?

Las runners efímeras son seguras y limpias porque se reinician en cada ejecución.

30. ¿Qué pasaría si falla un test en el pipeline?

El workflow falla y no se continúa con los siguientes pasos.

---

## Práctica

31. Escribí el comando para crear una carpeta llamada proyecto_vm.

> mkdir proyecto_vm

32. Escribí el comando Linux para entrar en esa carpeta.

>  cd proyecto_vm

33. Escribí el comando para crear un archivo llamado app.js.

>  touch app.js

34. Escribí un Dockerfile mínimo usando Node.js.

> FROM node:18
> 
> WORKDIR /app
> 
> COPY . .
> 
> RUN npm install
> 
> CMD ["node", "app.js"]

35. Escribí un workflow de GitHub Actions que ejecute npm install y npm test.

name: Node CI

on: [push]

jobs:

  test:
  
    runs-on: ubuntu-latest
    
    steps:
    
      - uses: actions/checkout@v3
      
      - name: Install dependencies
      
        run: npm install
        
      - name: Run tests
      
        run: npm test
