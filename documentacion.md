# Documentación de creación de git

## 1. Creación del directorio **prueba_git**

```bash

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~
    $ mkdir prueba_git

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~
    $ cd prueba_git

```

## Creamos los archivos

### Creamos los archivos *texto.txt* y *script.sh* como indica el enunciado

```bash

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git
    $ nano texto.txt

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git
    $ nano script.sh

```

### Para poder ejecutar el script desde consola le damor permisos de ejecuccion con chmod

```bash

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git
    $ chmod a+x script.sh

```

### Y, ahora, ejecutamos el script

```bash

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git
    $ ./script.sh
    Listado completo
    total 14
    drwxr-xr-x 1 ulises 197121  0 Sep 26 13:34 .
    drwxr-xr-x 1 ulises 197121  0 Sep 26 13:26 ..
    -rw-r--r-- 1 ulises 197121 29 Sep 26 13:34 script.sh
    -rw-r--r-- 1 ulises 197121 14 Sep 26 13:34 texto.txt
```

## Iniciamos el repositorio

> Es importante que, si no indicamos la dirección del git, estemos posicionados en el directorio cuando pongamos el comando

```bash

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git
    $ git init
    Initialized empty Git repository in C:/Users/ulises/prueba_git/.git/

```

#### Una vez esta el repositorio inicializado, podemos usar el comando `git status` para comprobar que archivos no forma parte del repositorio

```bash

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master

    No commits yet

    Untracked files:
    (use "git add <file>..." to include in what will be committed)
            script.sh
            texto.txt

    nothing added to commit but untracked files present (use "git add" to track)

```

#### Nos indica que los dos archivos que agregamos no estan registrados en el repositorio. Estan en el directorio, pero el repositorio no los toma en consideración

## Ramas del git

### En la primera linea del `git status` se puede observar que habla de un **"branch master"**. Esta es la rama del proyecto donde se alojara el commit.

Si queremos cambiarla, podemos usar el siguiente comando:

```bash

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git branch -m main

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (main)
```

Como se puede ver, nos indica que la rama actual cambio a **main**. Aunque, por el momento, lo devolvemos a **master**

## 2. Añadimos los archivos

### Usando `git add` podemos añadir uno o varios archivos a un commit

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git add script.sh
```

### Ahora, si volvemos a hacer `git status`:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master

    No commits yet

    Changes to be committed:
      (use "git rm --cached <file>..." to unstage)
            new file:   script.sh

    Untracked files:
      (use "git add <file>..." to include in what will be committed)
            texto.txt
```

#### Podemos observar como, ahora, el script aparece en una lista de cambios para el commit, mientras que el txt sigue sin ser reconocido. Es decir que el scrip esta en estado **tracked**

### Aunque, de momento, si bien ahora toma en cuenta ese archivos y revisa si ha cambiado desde la ultima version, todavia falta establacer la nueva version del archivo en un **commit**

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git commit -m "Confirmación inicial"
    [master (root-commit) 36086da] Confirmación inicial
    1 file changed, 2 insertions(+)
    create mode 100644 script.sh
```

### Y, ahora, si hacemos `git status`:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master
    Untracked files:
    (use "git add <file>..." to include in what will be committed)
        texto.txt

    nothing added to commit but untracked files present (use "git add" to track)
```

#### Veremos que ahora solo menciona que el archivo txt todavia no esta registrado, ya que todo lo demas fue registrado como version

#### Tambien podriamos añadir el informe del commit en un archivo de texto utilizando `git commit -F mensaje.txt`, siendo _mensaje.txt_ el archivo donde se guarda la información

### De momento, añadiremos el archivo texto.txt a un commit

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git add texto.txt
    warning: in the working copy of 'texto.txt', LF will be replaced by CRLF the next time Git touches it

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git commit -m "Añadido archivo texto.txt"
    [master d3e96ce] Añadido archivo texto.txt
    1 file changed, 3 insertions(+)
    create mode 100644 texto.txt

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master
    nothing to commit, working tree clean
```

#### Con esto, nos indica que todos los archivos del repositorio estan confirmados

## 3. Modificando archivos

### Ahora probaremos que sucede si se realiza un cambio a alguno de los archivos

#### Por ejemplo, añadiremos una linea más a _texto.txt_ que diga cuatro y ejecutaremos `git status`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master
    Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git restore <file>..." to discard changes in working directory)
            modified:   texto.txt

    no changes added to commit (use "git add" and/or "git commit -a")
```

#### Ahora nos avisa que algunos cambios que fueron hechos en el archivo texto.txt todavia no fueron registrados

### Para registrar la nueva version tendremos que utilizar `git add` de nuevo

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git add texto.txt
    warning: in the working copy of 'texto.txt', LF will be replaced by CRLF the next time Git touches it

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master
    Changes to be committed:
    (use "git restore --staged <file>..." to unstage)
        modified:   texto.txt
```

#### Como se puede comprobar, ahora si tomara cuenta el último cambio

### Pero, antes de hacer el commit, vamos a agregar otro cambio a _texto.txt_ y ver que sucede

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master
    Changes to be committed:
    (use "git restore --staged <file>..." to unstage)
        modified:   texto.txt

    Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git restore <file>..." to discard changes in working directory)
        modified:   texto.txt
```

### Lo que pasaria ahora es que, si hicieramos commit, se registraria solo la versión anterior y no la última. Para añadir la última modificación, habria que añadirla con `git add`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git add texto.txt
    warning: in the working copy of 'texto.txt', LF will be replaced by CRLF the next time Git touches it

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git commit -m "Ampliada la explicación del texto"
    [master 1a9ba53] Ampliada la explicación del texto
    1 file changed, 2 insertions(+)

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git status
    On branch master
    nothing to commit, working tree clean
```

#### Con esto hecho, ya estan todos los cambios más recientes añadidos

## 4 Información (git show y git log)

![Diagrama de flujo](media/diagrama.png "Diagrama de flujo")

### Como indica el diagrama, podemos pasar de un archivo modificado a hacer commit sin tener que usar el comando `git add`:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git commit -a -m "Nueva versión"
    On branch master
    nothing to commit, working tree clean
```
#### Aunque, para esto, hay que tener en cuenta que esto solo registrara los archivos modificados, no los nuevos archivos

### Para ver, en mayor detalle, la ultima versión confirmada, podemos usar `git show`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git show
    commit 45dd4a19db3acb318c0f14b7f8110344281ac359 (HEAD -> master)
    Author: UliB2702 <88601966+UliB2702@users.noreply.github.com>
    Date:   Mon Oct 27 22:20:01 2025 +0100

        Ampliada la explicación del texto

    diff --git a/texto.txt b/texto.txt
    index 15bf608..23c83ff 100644
    --- a/texto.txt
    +++ b/texto.txt
    @@ -1,3 +1,5 @@
     uno
     dos
     tres
    +cuatro
    +cinco
```

### También podemos usar `git log` para ver un historial de todos los cambios hechos

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git log
    commit 45dd4a19db3acb318c0f14b7f8110344281ac359 (HEAD -> master)
    Author: UliB2702 <88601966+UliB2702@users.noreply.github.com>
    Date:   Mon Oct 27 22:20:01 2025 +0100

       Ampliada la explicación del texto

    commit ee9b20d97ce501cdeba5fcc57878cfbabcce9e42
    Author: UliB2702 <88601966+UliB2702@users.noreply.github.com>
    Date:   Mon Oct 27 22:17:56 2025 +0100

        Añadido archivo texto.txt

    commit aa6df277ff600a8e9d3409d519e62b98a4f7d556
    Author: UliB2702 <88601966+UliB2702@users.noreply.github.com>
    Date:   Mon Oct 27 22:16:59 2025 +0100

        Confirmación inicial
```
#### Aquí se muestran datos como
- La información del autor
- La fecha de creación, 
- El mensaje que pusimos en cada commit
- El código unico de cada uno en *hash*

### Por último, podremos mostrar la información detallada de un commit en específico utilizando el siguiente comando especificando el hash del commit:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git cat-file 45dd -p
    tree ed545ddd6e32c946f3dca5de8058e12fe031840b
    parent ee9b20d97ce501cdeba5fcc57878cfbabcce9e42
    author UliB2702 <88601966+UliB2702@users.noreply.github.com> 1761600001 +0100
    committer UliB2702 <88601966+UliB2702@users.noreply.github.com> 1761600001 +0100

    Ampliada la explicación del texto
```
#### Aquí veremos:
- La información sobre el directorio (tree)
- El commit previo/padre (parent)
- El autor del commit

Entre otros datos

## 5. Diferencias (git diff)

### El `git diff` nos permite ver la diferencias entre un archivo modificado y su ultima versión confirmada

#### Para esto, agregaremos una linea más al texto.txt y le quitaremos otra.

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git diff texto.txt
    warning: in the working copy of 'texto.txt', LF will be replaced by CRLF the next time Git touches it
    diff --git a/texto.txt b/texto.txt
    index 23c83ff..bf98941 100644
    --- a/texto.txt
    +++ b/texto.txt
    @@ -1,5 +1,5 @@
     uno
     dos
    -tres
     cuatro
     cinco
    +seis
```
###### Las primeras cuatro lineas indican infomación de los archivos, siendo *a/texto.txt* el archivo previo y *b/texto.txt* el nuevo, junto con información hash y permisos (644 octal)

#### Lo importante cae a partir del @@ que nos indica las lineas que recorren en cada archivos, el - indicando la version previa y el + indicando la actual. A partir de ahí, nos indica:

- De que linea hasta cual se recorren en ambos. En este caso, ambos recorren desde la linea 1 a la 5
- A partir de ahi, nos indica el contenido de ambos archivos, siendo las que empiezan con -, las que aparecen solo en el archivo original y las que tienen más las filas agregadas en el nuevo

### Ahora probamos el siguiente commit

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git commit -a -m "Probando diff"
    warning: in the working copy of 'texto.txt', LF will be replaced by CRLF the next time Git touches it
    [master 8926cb7] Probando diff
     1 file changed, 1 insertion(+), 1 deletion(-)
```
#### Con esto, nos da información de las cantidad de lineas cambiadas, agregadas y eliminadas entre versiones

### Ahora, agregamos la linea 'siete' al archivo y volvemos a usar `git diff`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git diff texto.txt
    warning: in the working copy of 'texto.txt', LF will be replaced by CRLF the next time Git touches it
    diff --git a/texto.txt b/texto.txt
    index bf98941..430cdae 100644
    --- a/texto.txt
    +++ b/texto.txt
    @@ -3,3 +3,4 @@ dos
     cuatro
     cinco
     seis
    +siete
```
#### Ahora se nos indica el ultimo cambio hecho en la nueva versión y que, esta vez, los archivos muestra difentes cantidad de lineas. El archivo previo muestra 3 líneas a partir de la línea 3 (3,3) y la versión modificada muestra 4 líneas a partir de la línea 3 (3,4)

## 6. Ignorar archivos (.gitignore)

### A veces queremos que no se tomen en cuenta ciertos archivos en la creación de versiones. Para esto, contamos con un archivo llamado **.gitignore** que crearemos en el directorio de trabajo con el siguiente contenido:

```
# ignora los archivos terminados en .class
*.class

# ignora los archivos terminados en ~
*~

# pero no importante~, aun cuando había ignorado los archivos termandos en ~ la linea anterior

!importante~
```
###### Las lineas que empiezan con # son comentarios

### Para poner aprueba lo anterior, creamos los archivos **~temporal**, **~importante** (estos dos pueden estar vacios) y una clase llamada **Hola.java** con el siguiente contenido:

```java
    class Hola {
         public static void main(String[] args){
             System.out.println("Welcome to the Java World");
         }  
    }

```

### Ahora si ejecutamos `ls -a`, tendremos el siguiente listado de archivos:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ ls -a
    ./  ../  .git/  .gitignore  importante~  java/  script.sh  temporal~  texto.txt
```
#### Además, compilaremos el archivo **Hola.java** para que aparesca el archivo **.class**

#### Ahora, al ejecutar `git status`

```bash
    $ git status
    On branch master
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
            modified:   texto.txt

    Untracked files:
      (use "git add <file>..." to include in what will be committed)
            .gitignore
            Hola.java
            importante~

    no changes added to commit (use "git add" and/or "git commit -a")
```

#### Veremos que ignora los archivos de temporal~ como el .class para el commit. Si quitara el archivo .gitignore, en el comando, ahora si aparecerian estos archivos.

```bash
    $ git status
    On branch master
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
            modified:   texto.txt

    Untracked files:
      (use "git add <file>..." to include in what will be committed)
            Hola.class
            Hola.java
            importante~
            temporal~

    no changes added to commit (use "git add" and/or "git commit -a")
```

#### De momento lo dejamos como estaba y ejecutamos los siguientes comandos para registrar y hacer el commit

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git add .

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git commit -m "Añadidos fuentes en java y archivos importantes"
    [master 5ba888b] Añadidos fuentes en java y archivos importantes
     4 files changed, 15 insertions(+)
     create mode 100644 .gitignore
     create mode 100644 importante~
     create mode 100644 java/Hola.java
```
###### Con el "add ." indicamos que se registren todos los archivos que todavia no fueron registrados aún, incluyendo los de subdirectorios si los hubiera

### Con esto, tendriamos todo registrado hasta la fecha. Para poder ver los archivos agregados en el último commit en la rama principal podemos usar `git ls-tree --name-only -r HEAD`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git ls-tree --name-only -r HEAD
    .gitignore
    importante~
    java/Hola.java
    script.sh
    texto.txt
```

## 7. Tags y gestión de versiones (git tag y git checkout)

### Cada commit esta indentificado, como vimos antes, con un número muy largo que es único para cada uno. Si queremos ver la información de un commit en específico, podemos utilizarlo junto a `git show`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git show 45dd4a19db3acb318c0f14b7f8110344281ac359
    commit 45dd4a19db3acb318c0f14b7f8110344281ac359
    Author: UliB2702 <88601966+UliB2702@users.noreply.github.com>
    Date:   Mon Oct 27 22:20:01 2025 +0100

        Ampliada la explicación del texto

    diff --git a/texto.txt b/texto.txt
    index 15bf608..23c83ff 100644
    --- a/texto.txt
    +++ b/texto.txt
    @@ -1,3 +1,5 @@
     uno
     dos
     tres
    +cuatro
    +cinco
```
###### Aunque no seria necesario poner el número entero, ya que, con poner los primeros digitos, el comando suele identificar al commit al que te refieres

### Aunque, para tener una forma más clara de identificar a cada versión, podemos utilizar los **tags**. Para utilizarlo es simple: 

- Con la versión actual se hace lo siguiente:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git tag v0.7
```

- Para añadirla a una versión anterior, hay que especificarla con el número identificador de la misma

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git tag v0.3 45dd4a19db3acb318c0f14b7f8110344281ac359
```
### Ahora, sí hacemos `git log`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git log --oneline
    5ba888b (HEAD -> master, tag: v0.7) Añadidos fuentes en java y archivos importantes
    8926cb7 Probando diff
    45dd4a1 (tag: v0.3) Ampliada la explicación del texto
    ee9b20d Añadido archivo texto.txt
    aa6df27 Confirmación inicial
```
#### Veremos que los tags fueron añadidos correctamente a sus respectivas versiones. Tambien se puede utilizar `git show` para preguntar por una versión usando el tag

##### Cada empresa suele definir como llamar a cada versión, pero el concenso general seria el siguiente:

![Versiones](media/version.png "Versiones")

### Para volver a una versión anterior para revisar algo se usa `git checkout`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git checkout v0.3
    Note: switching to 'v0.3'.

    You are in 'detached HEAD' state. You can look around, make experimental
    changes and commit them, and you can discard any commits you make in this
    state without impacting any branches by switching back to a branch.

    If you want to create a new branch to retain commits you create, you may
    do so (now or later) by using -c with the switch command. Example:

    git switch -c <new-branch-name>

    Or undo this operation with:

      git switch -

    Turn off this advice by setting config variable advice.detachedHead to false

    HEAD is now at 45dd4a1 Ampliada la explicación del texto

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git ((v0.3))
    $
```
#### En vez del tag, podemos usar el código hash o volver a la ultima versión indicando el nombre de la rama actual:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git ((v0.3))
    $ git checkout master
    Previous HEAD position was 45dd4a1 Ampliada la explicación del texto
    Switched to branch 'master'
```

### Aunque, en este modo, hay que tener en cuenta que, si quieres hacer cambios en una versión antigua, habria que crear una nueva rama para que no se pierdan los cambios

## 8. Ramas

### Una de las herramientas más utiles con las que cuenta git son las **ramas**, que son archivos paralelos a los principales que se pueden utilizar para realizar pruebas sin afectar a los principales. Además, las ramas pueden ser solo locales para cada programador y no tener que subirse al repositorio remoto

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
```
#### El nombre entre parentesis indica la rama en la que estamos posicionados, en este caso, nuestra rama principal, master.

### Para crear una rama nueva, utilizamos `git branch`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git branch Prueba
```
#### Y ahora al utilizar `git log`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git log --oneline
    5ba888b (HEAD -> master, tag: v0.7, Prueba) Añadidos fuentes en java y archivos importantes
    8926cb7 Probando diff
    45dd4a1 (tag: v0.3) Ampliada la explicación del texto
    ee9b20d Añadido archivo texto.txt
    aa6df27 Confirmación inicial
```
#### Ahora nos indica las dos ramas: la principal (master) y la que hemos creado, Prueba

### Si ejecutamos ahora `git branch`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git branch
      Prueba
    * master
```
#### Nos da un listado de todas las ramas locales y marcando cual es en la que estas situado

### Para movernos de rama utilizamos `git switch` (También podemos utilizar `git checkout` indicando el nombre de la rama)

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git switch Prueba
    Switched to branch 'Prueba'

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $
```
#### Como se ve, el cambio de rama fue exitoso y ahora cambia la rama en el prompt

#### Si hacemos `git branch` otra vez:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git branch
    * Prueba
      master
```
#### También nos confirma que la rama actual es 'Prueba'

### Y, con `git log`:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git log --oneline
    5ba888b (HEAD -> Prueba, tag: v0.7, master) Añadidos fuentes en java y archivos importantes
    8926cb7 Probando diff
    45dd4a1 (tag: v0.3) Ampliada la explicación del texto
    ee9b20d Añadido archivo texto.txt
    aa6df27 Confirmación inicial
```

#### Con HEAD, nos indica a cual rama se esta apuntando actualmente y podemos comprobar que es Prueba. Por lo que, ahora, todos los commits y cambios que hagamos se haran en esta sin modificar la principal.

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git commit -a -m "Rama para pruebas de código"
    On branch Prueba
    nothing to commit, working tree clean

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git log --oneline
    5ba888b (HEAD -> Prueba, tag: v0.7, master) Añadidos fuentes en java y archivos importantes
    8926cb7 Probando diff
    45dd4a1 (tag: v0.3) Ampliada la explicación del texto
    ee9b20d Añadido archivo texto.txt
    aa6df27 Confirmación inicial
```

### Ahora, haremos algunos cambios. Agregaremos esto a Hola.java:

```java
    System.out.println("I have no more branches to commit, said the Ent");
```
### Y ahora hacemos el siguiente commit junto con el tag:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git commit -a -m "Llegan los Ents a Java"
    [Prueba 9704155] Llegan los Ents a Java
     1 file changed, 1 insertion(+)

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git tag v0.7-Ent-Release
```

### Y ahora, con el log:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git log --oneline
    9704155 (HEAD -> Prueba, tag: v0.7-Ent-Release) Llegan los Ents a Java
    5ba888b (tag: v0.7, master) Añadidos fuentes en java y archivos importantes
    8926cb7 Probando diff
    45dd4a1 (tag: v0.3) Ampliada la explicación del texto
    ee9b20d Añadido archivo texto.txt
    aa6df27 Confirmación inicial
```
#### Se muestra la versión creada en la rama Prueba y que la rama principal siguen en la anterior

### Ahora, volvemos a master y vemos si sigue la versión previa

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (Prueba)
    $ git switch master
    Switched to branch 'master'

    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ cat java/Hola.java
    class Hola {
         public static void main(String[] args){
             System.out.println("Welcome to the Java World");
         }
    }
```
#### En efecto, los cambios no afectaron a master

### Si las pruebas o el experimento de ideas convence, podemos juntarla con la rama principal u con cualquier otra rama utilizando `git merge`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git merge Prueba
    Updating 5ba888b..9704155
    Fast-forward
     java/Hola.java | 1 +
     1 file changed, 1 insertion(+)
```

#### Se nos informa de los cambios hechos entre archivos. Aunque tambien puede informar de conflictos o problemas generados si los hubiera

## 9. Eliminar y quitar de seguimiento

### Para eliminar archivos, la mejor opción es utilizar `git rm`

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git rm importante~
    rm 'importante~'
```

### Y luego un commit

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git commit -m "Quitando archivo importante~"
    [master 0e21860] Quitando archivo importante~
     1 file changed, 0 insertions(+), 0 deletions(-)
     delete mode 100644 importante~
```

#### Nota: si se quitan archivos con el comando `rm` común, luego tendrias que utilizar `git rm` o `git rm -f` si ya se confirmo el archivo

### Para quitar archivos que ya esten en seguimiento, es decir, en HEAD (por ejemplo, los .class), utilizaremos el siguiente comando

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git reset HEAD *.class
```
### Para entender mejor el ciclo de vida de los archivos de un repositorio, aquí hay un diagrama que asocia los diferentes comandos a los diferentes moviemientos:

![Comandos](media/diagrama-comandos.png "Comandos")

## 10. Repositorios remotos: GitHub

### Por último, git nos brinda la posibilidad de tener repositorios remotos, los cuales les permite el acceso al código a cualquier persona o desarrollador asociado al mismo y permitirles a estos últimos trabajar desde sus repositorios locales sin problema. Para esto, existen varios servicios, pero el más utilizado es Github

### Por ejemplo, sí lo que quieres es **clonar** un repositorio, no es necesario tener una cuenta, solo debes utilizar lo siguiente:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git clone https://github.com/ColegioVivasCurro/HolaED
    Cloning into 'HolaED'...
    remote: Enumerating objects: 20, done.
    remote: Total 20 (delta 0), reused 0 (delta 0), pack-reused 20 (from 1)
    Receiving objects: 100% (20/20), 4.26 KiB | 435.00 KiB/s, done.
    Resolving deltas: 100% (8/8), done.
```

##### Nos aparece el siguiente mensaje y se creara el repositorio en la carpeta actual

#### Lo anterior sirve para coger proyectos ajenos y probarlos, pero los repositorios no estara sincronizados. Esto implica que, a menos de que el repositorio te pertenezca, los cambios que hagas en tu repositorio local no se podran subir.

### Para gestionar tus proyectos o colaborar en los de otros, vas a necesitar crearte una cuenta de Github

### Una vez creada la cuenta, tenemos que crear el proyecto en la cuenta para luego poder sincronizar los archivos locales con los remotos. Aquí hay un ejemplo:

![Proyecto](media/proyecto.png "Proyecto")

#### Aquí mi ejemplo:

![Proyecto2](media/proyecto2.png "Proyecto2")

### Suponiendo que tiene ya un repositorio remoto que quieres enlazar con el directorio actual haz:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git clone https://github.com/UliB2702/MiPrueba.git
    Cloning into 'MiPrueba'...
    remote: Enumerating objects: 4, done.
    remote: Counting objects: 100% (4/4), done.
    remote: Compressing objects: 100% (3/3), done.
    remote: Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
    Receiving objects: 100% (4/4), done.
```
#### Como vimos antes, esto solo copia repositorio remoto

### Cuando hayas hecho todo los commits, adds y cambios que quieras, y estes listo para sincronizarlos, hay que enlazar la rama local que desees (en nuestro caso, master) con la del remoto que suele llamarse **origin**. Para eso, se usa el siguiente comando:

```bash
    git push -u origin master
```
#### Lo que hace este comando es colocar tu rama principal local en el repositorio remoto. El parametro *-u* sirve para que se recuerde este vinculo haciendo que, a partir del siguiente push utilizando:

```bash
    git push
```
#### Ya reconocera los nombre de *master* y *origin* automaticamente

### Aunque, si te diste cuenta, en nuestro caso aparticular ya tenemos un repositorio local creado, así que, lo que debemos hacer indicar el remoto usando:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git remote add origin https://github.com/UliB2702/MiPrueba.git
```
### Y, a continuación, se sincroniza, primero, descargando los archivos que ya pueda haber en el repositorio remoto usando `pull`:

```bash
    uliba@LAPTOP-5VRIRG9Q MINGW64 ~/prueba_git (master)
    $ git pull origin master --allow-unrelated-histories
```
#### IMPORTANTE: usar el nombre de la rama que uses, en caso de no ser master