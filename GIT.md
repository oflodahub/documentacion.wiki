# Algunos comandos de GIT
## Versión de GIT
git --version

## Para obtener ayuda
git help
git help commit

## Configurando nombre y correo
git config --global user.name "Adolfo Bravo Hernández"
git config --global user.email "ofloda@gmail.com"

## Lista los parámetros globales
git config --global -e

## inicia repositorio
git init

## comando para ver el estado
gis status

## Agrega archivos al stage
git add

## para sacarlo del stage
git reset <archivo>

## Para hacer commits
git commit -m "nota"

## Si marca erroo o warning del CRLF
git config core.autocrlf true

## Para regresar al último commit
git checkout -- .


## cambiar nombre a la rama master
git branch -m master main

## dice en que rama estoy
git branch

## borrar una rama
git branch -d <rama>
## borrarla en github
git push origin :<rama>

## Para poner main de manera global
git config --global init.defaultBranch main

## Para ver el log
git log

## Para ver los cambios en el staged
git diff --staged

## Corregir mensaje del último commit
git commit --amend -m "Notas añadidas a las instalaciones"

## Se coloco en el penúltimo commit
git reset --soft HEAD^
## Alternativa usar el HASH
git reset --soft 100c107

## Log con todo lo que hemos hecho incluyendo los reset hard
git reflog

## Renombrar
git mv nombre nombrenuevo

## Eliminar archivos
git rm archivo

## Cuando se una rama, se puede generar:
a) fast-forward
b) uniones automáticas
c) unión manual

# STASH (es una bobeda y es una pila)
## Boveda donde colocar cambios sin hacer un commit
git stash

## Lista stash
git stash list

## sacar el último stash
git stash pop

## Borrar un stash
git stash clear

## Para aplicar un stash particular
git stash apply 'stash@{numero}'

## para borrar un stash
git stash drop 'stash@{numero}'

## informacion de un stash
git stash show 'stash@{numero}'

## Para hacer un stash con mensaje
git stash save "Mensaje"

## Listado con detalle
git stash list --stat

## Mas info del stash: https://git-scm.com/docs/git-stash

# REBASE
## Usualmente se usa para
a) Ordenar commits
b) Corregir mensajes de los commits
c) Unir commits
d) Separar commits

# Para empatar los commits de otra rama de donde nacio otra
git rebase ramadedondenacio

## REBASE ITERATIVO para unir commits por ejemplo con squash
git rebase -i HEAD~Numero de commits

# Parti un commit
git rebase -i HEAD~3
use un e de edit para el commit qu equise partir
luego ejecute un comando para hacer reset del último commit
git reset HEAD^

hice los commits separados y luego ejecute
git rebase --continue

# Puedes usar servicios como BitBucket o GitHub, o implementar el propio con Gitosis
## ¿Qué es gitosis?
https://wiki.archlinux.org/title/Gitosis#:~:text=Gitosis%20is%20a%20tool%20which,system%20accounts%20on%20the%20server.
https://github.com/res0nat0r/gitosis

## Guardar su contraseña de GitHub en la máquina WINDOWS

https://docs.github.com/es/get-started/git-basics/caching-your-github-credentials-in-git#platform-windows


## Guardar su usuario y contraseña en la máquina LINUX

https://docs.github.com/es/get-started/git-basics/caching-your-github-credentials-in-git#platform-linux

# GitHub
git remote add origin [URL_del_repositorio]
git push -u origin main

## Crear tag
git tag -a v1.4 -m 'my version 1.4'

## Para subir los tags
 git push --tags

## repositorios remotos
git remote -v

## Para dar el modo cuando se haga un pull, hay opciones como usar rebase
git config --global pull.ff only

## Para poner modo de rebase
git config --global pull.rebase true

## Para ver nuevas ramas
git pull --all
git branch -a
git checkout <rama nueva>

## Limpia referencias locales
git remote prune origin

# Checkout a un tag
git checkout <tag>

## Para cerrar directamente un issue
git commit -am "Fixes #<número de issue> comentarios"
