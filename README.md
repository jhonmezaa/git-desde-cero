# Git Desde Cero - Guia de Cero a Experto

La guia mas completa de Git en espanol. Desde tu primer commit hasta dominar los internals de Git.

```
   Principiante -----> Intermedio -----> Avanzado -----> Experto
   (Nivel 0-1)        (Nivel 2-3)       (Nivel 4-5)     (Nivel 6)
```

---

## Tabla de Contenidos

### Principiante
- [Nivel 0: Que es Git y Como Funciona](#nivel-0-que-es-git-y-como-funciona)
- [Nivel 1: Supervivencia - Los Comandos Esenciales](#nivel-1-supervivencia---los-comandos-esenciales)

### Intermedio
- [Nivel 2: Ramas y Fusion](#nivel-2-ramas-y-fusion)
- [Nivel 3: Trabajo en Equipo](#nivel-3-trabajo-en-equipo)

### Avanzado
- [Nivel 4: Viaje en el Tiempo y Rescate](#nivel-4-viaje-en-el-tiempo-y-rescate)
- [Nivel 5: Comandos Avanzados](#nivel-5-comandos-avanzados)

### Experto
- [Nivel 6: Internals de Git](#nivel-6-internals-de-git)

### Apendices
- [Errores Tipicos y Como Evitarlos](#errores-tipicos-y-como-evitarlos)
- [Flujos de Trabajo Profesionales](#flujos-de-trabajo-profesionales)
- [Cheat Sheet - Referencia Rapida](#cheat-sheet---referencia-rapida)
- [Configuracion Power User](#configuracion-power-user)
- [Recursos Adicionales](#recursos-adicionales)

---

# Principiante

---

## Nivel 0: Que es Git y Como Funciona

### Que es Git?

Git es un **sistema de control de versiones distribuido**. En palabras simples: es una herramienta que guarda un historial completo de todos los cambios en tu proyecto, permitiendote volver atras, trabajar en equipo sin pisarte, y experimentar sin miedo a romper nada.

### El Modelo Mental: Las 3 Areas de Git

Este es el concepto mas importante. Si entiendes esto, entiendes Git:

```
  Directorio de Trabajo        Area de Staging          Repositorio (.git)
  (Working Directory)          (Index)                  (History)
 +---------------------+    +-------------------+    +---------------------+
 |                     |    |                   |    |                     |
 |  Tus archivos       |    |  Archivos listos  |    |  Historial de       |
 |  tal como los ves   |    |  para el proximo  |    |  commits guardados  |
 |  y editas           |    |  commit           |    |  permanentemente    |
 |                     |    |                   |    |                     |
 +---------------------+    +-------------------+    +---------------------+
          |                         |                         |
          |--- git add ----------->|                         |
          |                         |--- git commit -------->|
          |                         |                         |
          |<-------- git restore ---|                         |
          |<----------------------- git restore --staged -----|
          |<---------------------------------------- git checkout <commit> --|
```

**Analogia:** Piensa en Git como una camara de fotos:
- **Working Directory** = la escena que estas preparando
- **Staging (git add)** = decides que incluir en la foto
- **Commit** = tomas la foto y queda guardada para siempre

### Instalacion

```bash
# macOS (con Homebrew)
brew install git

# Ubuntu / Debian
sudo apt-get install git

# Windows - Descargar desde:
# https://git-scm.com/download/win

# Verificar instalacion
git --version
```

### Configuracion Inicial

Lo primero que debes hacer despues de instalar Git:

```bash
# Tu identidad (OBLIGATORIO - se usa en cada commit)
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Rama por defecto (usa 'main' en vez de 'master')
git config --global init.defaultBranch main

# Editor por defecto
git config --global core.editor "code --wait"    # VS Code
git config --global core.editor "nano"            # Nano (mas simple)
git config --global core.editor "vim"             # Vim

# Colores en la terminal
git config --global color.ui auto

# Ver toda tu configuracion
git config --list

# Ver donde esta guardada la configuracion
git config --list --show-origin
```

---

## Nivel 1: Supervivencia - Los Comandos Esenciales

Estos son los 8 comandos que usaras el 90% del tiempo:

### Crear un Repositorio

```bash
# Opcion 1: Crear uno nuevo desde cero
git init
git init mi-proyecto    # Crea la carpeta tambien

# Opcion 2: Clonar uno existente
git clone https://github.com/usuario/repositorio.git
git clone https://github.com/usuario/repositorio.git mi-carpeta    # Nombre personalizado
git clone -b develop https://github.com/usuario/repo.git           # Rama especifica
```

### Ver el Estado

```bash
# Ver que archivos cambiaron
git status

# Version corta (mas limpia)
git status -s
#  M archivo-modificado.txt      (M = modificado)
#  A archivo-nuevo.txt           (A = agregado al staging)
# ?? archivo-sin-rastrear.txt   (?? = no rastreado)
```

### Agregar Archivos al Staging

```bash
# Agregar un archivo especifico
git add archivo.txt

# Agregar varios archivos
git add archivo1.txt archivo2.txt

# Agregar todos los archivos modificados y nuevos
git add .

# Agregar por patron
git add *.js
git add src/

# Agregar de forma interactiva (elegir que partes del archivo agregar)
git add -p
```

### Hacer un Commit

```bash
# Commit con mensaje
git commit -m "Agregar validacion al formulario de login"

# Agregar al staging y commit en un solo paso (solo archivos ya rastreados)
git commit -am "Corregir bug en el calculo de impuestos"

# Commit vacio (util para disparar CI/CD)
git commit --allow-empty -m "Trigger deploy"
```

### Ver el Historial

```bash
# Historial completo
git log

# Una linea por commit (mas legible)
git log --oneline

# Con grafico visual de ramas
git log --oneline --graph --all

# Ultimos N commits
git log -5

# Historial de un archivo especifico
git log -- archivo.txt

# Buscar commits por mensaje
git log --grep="login"

# Buscar commits por autor
git log --author="jhon"

# Commits entre dos fechas
git log --since="2024-01-01" --until="2024-12-31"
```

### Ver Diferencias

```bash
# Cambios en archivos no preparados (working directory vs staging)
git diff

# Cambios preparados para commit (staging vs ultimo commit)
git diff --staged

# Diferencia entre dos commits
git diff abc1234 def5678

# Diferencia entre dos ramas
git diff main..develop

# Diferencia resumida (solo nombres de archivos)
git diff --stat

# Diferencia de un archivo especifico
git diff archivo.txt
```

### Subir y Bajar Cambios

```bash
# Subir commits al remoto
git push origin main

# Bajar cambios del remoto y fusionar
git pull origin main

# Bajar cambios sin fusionar (mas seguro)
git fetch origin
```

### El .gitignore

Crea un archivo `.gitignore` en la raiz de tu proyecto para excluir archivos:

```gitignore
# Dependencias
node_modules/
vendor/
__pycache__/
venv/

# Variables de entorno y secretos
.env
.env.local
*.pem
*.key

# Archivos del sistema operativo
.DS_Store
Thumbs.db
desktop.ini

# Archivos de IDE/Editor
.vscode/
.idea/
*.swp
*.swo

# Build y compilados
dist/
build/
*.o
*.class
*.pyc

# Logs
*.log
logs/

# Cobertura de tests
coverage/
.nyc_output/
```

> **Tip:** Visita [gitignore.io](https://www.toptal.com/developers/gitignore) para generar `.gitignore` segun tu tecnologia.

---

# Intermedio

---

## Nivel 2: Ramas y Fusion

### Que son las Ramas?

Las ramas te permiten trabajar en distintas versiones de tu codigo al mismo tiempo, sin afectar el trabajo principal.

```
main:     A --- B --- C
                 \
feature:          D --- E --- F    (tu nueva funcionalidad)
```

### Comandos de Ramas

```bash
# Listar ramas locales
git branch

# Listar todas las ramas (locales + remotas)
git branch -a

# Listar ramas con ultimo commit
git branch -v

# Crear una nueva rama
git branch nombre-rama

# Cambiar de rama
git switch nombre-rama          # Moderno (recomendado)
git checkout nombre-rama        # Clasico

# Crear y cambiar en un paso
git switch -c nombre-rama       # Moderno
git checkout -b nombre-rama     # Clasico

# Renombrar rama actual
git branch -m nuevo-nombre

# Renombrar otra rama
git branch -m nombre-viejo nombre-nuevo

# Eliminar rama (solo si ya fue fusionada)
git branch -d nombre-rama

# Forzar eliminacion (aunque no este fusionada)
git branch -D nombre-rama

# Eliminar rama remota
git push origin --delete nombre-rama
```

### Merge: Fusionar Ramas

```bash
# Paso 1: Ir a la rama que recibira los cambios
git switch main

# Paso 2: Fusionar la otra rama
git merge feature/login
```

**Tipos de merge:**

```
FAST-FORWARD (cuando main no avanzo):

Antes:  main: A --- B
                     \
        feat:         C --- D

Despues: main: A --- B --- C --- D    (lineal, sin commit de merge)

---

MERGE COMMIT (cuando ambas ramas avanzaron):

Antes:  main: A --- B --- E
                     \
        feat:         C --- D

Despues: main: A --- B --- E --- M    (M = commit de merge)
                     \           /
        feat:         C --- D ---
```

```bash
# Forzar merge commit (aunque sea fast-forward)
git merge --no-ff feature/login

# Abortar un merge con conflictos
git merge --abort
```

### Resolver Conflictos

Cuando dos ramas modifican las mismas lineas, Git no sabe cual elegir:

```
<<<<<<< HEAD
codigo de tu rama actual
=======
codigo de la rama que estas fusionando
>>>>>>> feature/login
```

**Pasos para resolver:**

1. Abre el archivo con conflicto
2. Decide que codigo mantener (o combina ambos)
3. Elimina los marcadores `<<<<<<<`, `=======`, `>>>>>>>`
4. Guarda el archivo
5. Agrega y commitea:

```bash
git add .
git commit -m "Resolver conflicto en archivo.txt"
```

> **Tip:** VS Code tiene una interfaz visual para resolver conflictos. Tambien puedes usar `git mergetool`.

### Rebase: Reescribir el Historial

Rebase mueve tus commits al final de otra rama, creando un historial lineal:

```
ANTES del rebase:
main:     A --- B --- C
                \
feature:         D --- E

DESPUES de git rebase main (estando en feature):
main:     A --- B --- C
                       \
feature:                D' --- E'    (commits recreados)
```

```bash
# Rebasar tu rama sobre main
git switch feature/login
git rebase main

# Si hay conflictos:
# 1. Resolver conflictos en los archivos
# 2. git add .
# 3. git rebase --continue

# Abortar un rebase
git rebase --abort
```

> **Regla de oro:** NUNCA hagas rebase de ramas publicas/compartidas. Solo de tus ramas locales.

### Merge vs Rebase: Cuando usar cada uno?

| Situacion | Usar |
|-----------|------|
| Fusionar feature terminado a main | `merge --no-ff` |
| Actualizar tu rama con cambios de main | `rebase` |
| Rama compartida con otros | `merge` |
| Rama personal/local | `rebase` |
| Quieres historial lineal y limpio | `rebase` |
| Quieres preservar el contexto de la fusion | `merge` |

---

## Nivel 3: Trabajo en Equipo

### Remotos

```bash
# Ver remotos configurados
git remote -v

# Agregar un remoto
git remote add origin https://github.com/usuario/repo.git

# Agregar un segundo remoto (ej: fork)
git remote add upstream https://github.com/original/repo.git

# Cambiar la URL de un remoto
git remote set-url origin https://github.com/usuario/nuevo-repo.git

# Renombrar un remoto
git remote rename origin github

# Eliminar un remoto
git remote remove origin
```

### Fetch, Pull y Push

```bash
# FETCH: Descargar cambios sin fusionar (seguro, solo mira)
git fetch origin
git fetch --all                   # De todos los remotos
git fetch --prune                 # Limpiar ramas remotas eliminadas

# PULL: Descargar y fusionar en un paso
git pull origin main
git pull --rebase origin main     # Pull con rebase en vez de merge (mas limpio)

# PUSH: Subir cambios
git push origin main
git push -u origin feature/login  # Primera vez: -u establece tracking
git push                          # Despues de -u, ya no necesitas especificar
git push --tags                   # Subir tags
git push origin --delete rama     # Eliminar rama remota
```

> **Tip:** Configura pull con rebase por defecto:
> ```bash
> git config --global pull.rebase true
> ```

### Flujo de Trabajo con Pull Requests

```bash
# 1. Crear rama desde main actualizado
git switch main
git pull origin main
git switch -c feature/nueva-funcion

# 2. Desarrollar y hacer commits
git add .
git commit -m "feat: agregar nueva funcion"

# 3. Mantener actualizado con main
git fetch origin
git rebase origin/main

# 4. Subir tu rama
git push -u origin feature/nueva-funcion

# 5. Crear Pull Request desde GitHub/GitLab

# 6. Despues de aprobar y fusionar, limpiar
git switch main
git pull origin main
git branch -d feature/nueva-funcion
```

### Fork y Contribuir a Proyectos Open Source

```bash
# 1. Hacer fork en GitHub (boton "Fork")

# 2. Clonar TU fork
git clone https://github.com/TU-USUARIO/proyecto.git
cd proyecto

# 3. Agregar el repo original como "upstream"
git remote add upstream https://github.com/ORIGINAL/proyecto.git

# 4. Crear rama para tu contribucion
git switch -c fix/corregir-typo

# 5. Hacer cambios y commits
git add .
git commit -m "fix: corregir typo en documentacion"

# 6. Sincronizar con el original antes de subir
git fetch upstream
git rebase upstream/main

# 7. Subir a TU fork
git push origin fix/corregir-typo

# 8. Crear Pull Request desde GitHub (tu fork -> repo original)
```

### Trabajo con SSH

```bash
# Generar clave SSH
ssh-keygen -t ed25519 -C "tu@email.com"

# Iniciar el agente SSH
eval "$(ssh-agent -s)"

# Agregar tu clave
ssh-add ~/.ssh/id_ed25519

# Copiar clave publica (agregarla en GitHub > Settings > SSH Keys)
cat ~/.ssh/id_ed25519.pub

# Probar conexion
ssh -T git@github.com

# Cambiar remoto de HTTPS a SSH
git remote set-url origin git@github.com:usuario/repo.git
```

---

# Avanzado

---

## Nivel 4: Viaje en el Tiempo y Rescate

Esta seccion usa el enfoque "flight rules": que hacer cuando algo sale mal.

### "Hice commit en la rama equivocada"

```bash
# Opcion 1: Mover el ultimo commit a otra rama
git switch rama-correcta
git cherry-pick main              # Traer el commit
git switch main
git reset --hard HEAD~1           # Quitar de main

# Opcion 2: Si aun no hiciste commit
git stash
git switch rama-correcta
git stash pop
```

### "Quiero deshacer el ultimo commit"

```bash
# Mantener los cambios (en staging)
git reset --soft HEAD~1

# Mantener los cambios (fuera del staging)
git reset HEAD~1                  # o git reset --mixed HEAD~1

# Eliminar los cambios completamente (PELIGROSO)
git reset --hard HEAD~1
```

### "Quiero modificar el ultimo commit"

```bash
# Cambiar solo el mensaje
git commit --amend -m "Nuevo mensaje"

# Agregar archivos olvidados al ultimo commit
git add archivo-olvidado.txt
git commit --amend --no-edit      # Mantiene el mensaje original
```

### "Quiero deshacer un commit que ya subi (push)"

```bash
# SEGURO: Crea un nuevo commit que revierte los cambios
git revert abc1234

# Revertir multiples commits
git revert abc1234..def5678

# Revertir un merge commit
git revert -m 1 abc1234
```

> **Nunca** uses `git reset --hard` + `git push --force` en ramas compartidas.

### "Perdi un commit y necesito recuperarlo"

```bash
# El reflog guarda TODO lo que hiciste (incluso lo "eliminado")
git reflog

# Ejemplo de salida:
# abc1234 HEAD@{0}: reset: moving to HEAD~1
# def5678 HEAD@{1}: commit: agregar feature importante
# ...

# Recuperar el commit "perdido"
git cherry-pick def5678

# O crear una rama desde el
git branch recuperado def5678
```

### "Quiero descartar cambios en un archivo"

```bash
# Descartar cambios no preparados (working directory)
git restore archivo.txt
git restore .                     # Todos los archivos

# Quitar del staging (pero mantener cambios)
git restore --staged archivo.txt
git restore --staged .            # Quitar todo del staging

# Restaurar un archivo a como estaba en un commit especifico
git restore --source=abc1234 archivo.txt
```

### Stash: Guardar Cambios Temporalmente

```bash
# Guardar cambios actuales
git stash

# Guardar con descripcion
git stash push -m "WIP: refactor del modulo de pagos"

# Incluir archivos no rastreados
git stash -u

# Incluir todo (incluso ignorados)
git stash -a

# Ver lista de stashes
git stash list
# stash@{0}: On main: WIP: refactor del modulo de pagos
# stash@{1}: On develop: experimento con nueva API

# Recuperar el ultimo stash (y eliminarlo)
git stash pop

# Recuperar un stash especifico
git stash pop stash@{2}

# Aplicar sin eliminar (para usarlo en multiples ramas)
git stash apply stash@{0}

# Ver que contiene un stash
git stash show -p stash@{0}

# Crear una rama desde un stash
git stash branch nueva-rama stash@{0}

# Eliminar un stash
git stash drop stash@{0}

# Eliminar todos los stashes
git stash clear
```

### Reset vs Revert vs Restore

| Comando | Que hace | Cuando usarlo |
|---------|----------|---------------|
| `git restore` | Descarta cambios en archivos | Quieres deshacer ediciones locales |
| `git reset` | Mueve HEAD a otro commit | Deshacer commits locales (no pusheados) |
| `git revert` | Crea un commit que deshace otro | Deshacer commits ya pusheados |

```
git reset (reescribe historial):
A --- B --- C (HEAD)   -->   A --- B (HEAD)   [C desaparece]

git revert (agrega historial):
A --- B --- C (HEAD)   -->   A --- B --- C --- C' (HEAD)   [C' deshace C]
```

---

## Nivel 5: Comandos Avanzados

### Rebase Interactivo

Permite reorganizar, combinar, editar o eliminar commits:

```bash
# Reescribir los ultimos 3 commits
git rebase -i HEAD~3
```

Se abre un editor con:
```
pick abc1234 Primer commit
pick def5678 Segundo commit
pick ghi9012 Tercer commit
```

**Opciones disponibles:**
| Comando | Que hace |
|---------|----------|
| `pick` | Mantener el commit tal cual |
| `reword` | Cambiar el mensaje del commit |
| `edit` | Pausar para modificar el commit |
| `squash` | Combinar con el commit anterior (mantiene ambos mensajes) |
| `fixup` | Combinar con el anterior (descarta este mensaje) |
| `drop` | Eliminar el commit |

**Ejemplo: Combinar 3 commits en 1:**
```
pick abc1234 Agregar componente de login
squash def5678 Corregir estilo del componente
squash ghi9012 Agregar tests al componente
```

Resultado: un solo commit con todos los cambios.

### Cherry-pick

Aplica un commit especifico de cualquier rama a tu rama actual:

```bash
# Aplicar un commit
git cherry-pick abc1234

# Aplicar sin hacer commit (para modificar antes)
git cherry-pick --no-commit abc1234

# Aplicar varios commits
git cherry-pick abc1234 def5678 ghi9012

# Si hay conflictos:
# 1. Resolver conflictos
# 2. git add .
# 3. git cherry-pick --continue

# Abortar cherry-pick
git cherry-pick --abort
```

### Tags: Marcar Versiones

```bash
# Tag ligero (solo un nombre)
git tag v1.0.0

# Tag anotado (con mensaje - RECOMENDADO)
git tag -a v1.0.0 -m "Primera version estable"

# Tag en un commit especifico
git tag -a v0.9.0 abc1234 -m "Version beta"

# Listar tags
git tag -l
git tag -l "v1.*"     # Filtrar por patron

# Ver detalles de un tag
git show v1.0.0

# Subir tags al remoto
git push origin v1.0.0        # Un tag especifico
git push origin --tags         # Todos los tags

# Eliminar un tag
git tag -d v1.0.0              # Local
git push origin --delete v1.0.0  # Remoto
```

### Bisect: Encontrar el Commit que Introdujo un Bug

Busqueda binaria automatica entre commits:

```bash
# Iniciar la busqueda
git bisect start

# Marcar el estado actual como "malo" (tiene el bug)
git bisect bad

# Marcar un commit donde todo funcionaba
git bisect good v1.0.0

# Git te lleva a un commit intermedio. Probar y marcar:
git bisect good    # Si este commit NO tiene el bug
git bisect bad     # Si este commit SI tiene el bug

# Repetir hasta que Git encuentre el commit culpable
# Resultado: "abc1234 is the first bad commit"

# Terminar la busqueda
git bisect reset

# VERSION AUTOMATICA (con un script de test):
git bisect start HEAD v1.0.0
git bisect run npm test
```

### Blame: Quien Escribio Cada Linea

```bash
# Ver quien modifico cada linea
git blame archivo.txt

# Rango especifico de lineas
git blame -L 10,20 archivo.txt

# Ignorar cambios de formato/whitespace
git blame -w archivo.txt

# Seguir el historial a traves de renombramientos
git blame -C archivo.txt
```

### Worktrees: Multiples Directorios de Trabajo

Permite tener varias ramas abiertas simultaneamente en carpetas distintas:

```bash
# Crear un worktree para otra rama
git worktree add ../proyecto-hotfix hotfix/urgente

# Crear worktree con nueva rama
git worktree add -b feature/nueva ../proyecto-feature

# Listar worktrees activos
git worktree list

# Eliminar un worktree
git worktree remove ../proyecto-hotfix
```

### Submodules

Para incluir otros repositorios dentro del tuyo:

```bash
# Agregar un submodulo
git submodule add https://github.com/usuario/libreria.git libs/libreria

# Clonar un repo con submodulos
git clone --recurse-submodules https://github.com/usuario/proyecto.git

# Inicializar submodulos en un repo ya clonado
git submodule init
git submodule update

# Actualizar todos los submodulos
git submodule update --remote

# Eliminar un submodulo
git submodule deinit libs/libreria
git rm libs/libreria
```

### Otros Comandos Utiles

```bash
# Limpiar archivos no rastreados
git clean -n               # Dry-run (muestra que se eliminaria)
git clean -fd              # Eliminar archivos y directorios no rastreados

# Buscar texto en el historial de commits
git log -S "funcion_eliminada"    # Buscar cuando se agrego/elimino un texto
git log -G "regex_pattern"        # Buscar con regex

# Ver resumen de contribuciones
git shortlog -sn --all

# Crear un archivo con todo el proyecto (sin .git)
git archive --format=zip HEAD > proyecto.zip

# Ver diferencias con estadisticas
git diff --stat --summary main..feature

# Guardar credenciales temporalmente
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=3600'
```

---

# Experto

---

## Nivel 6: Internals de Git

### Como Funciona Git Por Dentro

Git es fundamentalmente una **base de datos de objetos direccionada por contenido**. Todo se almacena en `.git/objects/`.

### Los 4 Tipos de Objetos

```
1. BLOB (Binary Large Object)
   - Contenido de un archivo (sin nombre ni metadata)
   - Identificado por su hash SHA-1

2. TREE
   - Equivalente a un directorio
   - Contiene referencias a blobs y otros trees
   - Incluye nombres de archivo y permisos

3. COMMIT
   - Apunta a un tree (snapshot del proyecto)
   - Contiene: autor, fecha, mensaje, y referencia al commit padre

4. TAG (anotado)
   - Apunta a un commit con metadata adicional
```

```
ESTRUCTURA DE UN COMMIT:

commit abc1234
|
+-- tree def5678 (raiz del proyecto)
    |
    +-- blob 111aaa  README.md
    +-- blob 222bbb  index.js
    +-- tree 333ccc  src/
        |
        +-- blob 444ddd  app.js
        +-- blob 555eee  utils.js
```

### Explorar los Objetos

```bash
# Ver el tipo de un objeto
git cat-file -t abc1234

# Ver el contenido de un objeto
git cat-file -p abc1234

# Ver el tree de un commit
git cat-file -p HEAD^{tree}

# Calcular el hash de un archivo sin guardarlo
git hash-object archivo.txt

# Guardar un objeto manualmente
echo "hola mundo" | git hash-object -w --stdin
```

### Referencias (refs)

Las ramas y tags son simplemente archivos de texto con un hash:

```bash
# Ver a que commit apunta main
cat .git/refs/heads/main

# Ver a que commit apunta HEAD
cat .git/HEAD
# ref: refs/heads/main   (apunta a una rama)

# HEAD detached: apunta directamente a un commit
# abc1234567890...       (sin rama)
```

```
.git/
  HEAD                  -> ref: refs/heads/main
  refs/
    heads/
      main              -> abc1234 (ultimo commit de main)
      develop           -> def5678
    tags/
      v1.0.0            -> ghi9012
    remotes/
      origin/
        main            -> jkl3456
```

### Reflog: El Registro de Seguridad

El reflog registra **cada movimiento de HEAD**, incluso los que desaparecen del `git log`:

```bash
# Ver el reflog completo
git reflog

# Ver reflog de una rama especifica
git reflog show develop

# Los entries expiran despues de 90 dias (configurable)
git config --global gc.reflogExpire 120.days

# Recuperar trabajo "perdido"
git reflog
# encontrar el hash del estado deseado
git reset --hard HEAD@{5}
```

### Packfiles

Git comprime objetos en packfiles para ahorrar espacio:

```bash
# Forzar empaquetado
git gc

# Ver estadisticas de los objetos
git count-objects -v

# Verificar integridad del repositorio
git fsck
```

### Plumbing vs Porcelain

Git tiene dos niveles de comandos:

| Porcelain (alto nivel) | Plumbing (bajo nivel) |
|------------------------|----------------------|
| `git add` | `git hash-object`, `git update-index` |
| `git commit` | `git write-tree`, `git commit-tree` |
| `git log` | `git rev-list`, `git diff-tree` |
| `git branch` | `git update-ref` |
| `git checkout` | `git read-tree`, `git checkout-index` |

```bash
# Crear un commit manualmente con plumbing:

# 1. Crear un blob
echo "Hola Git" | git hash-object -w --stdin
# -> abc1234...

# 2. Crear un tree
git update-index --add --cacheinfo 100644 abc1234 saludo.txt
git write-tree
# -> def5678...

# 3. Crear un commit
echo "Mi primer commit manual" | git commit-tree def5678
# -> ghi9012...

# 4. Actualizar la referencia
git update-ref refs/heads/main ghi9012
```

### Hooks: Automatizacion con Git

Scripts que se ejecutan automaticamente en eventos de Git:

```bash
# Los hooks viven en .git/hooks/
ls .git/hooks/

# Hooks mas utiles:
# pre-commit       -> Antes de cada commit (linting, tests)
# commit-msg       -> Validar formato del mensaje de commit
# pre-push         -> Antes de cada push (tests completos)
# post-merge       -> Despues de un merge (reinstalar dependencias)
```

Ejemplo de `pre-commit`:

```bash
#!/bin/sh
# .git/hooks/pre-commit

# Ejecutar linter antes de cada commit
npm run lint
if [ $? -ne 0 ]; then
  echo "Error: El linter encontro errores. Corrigelos antes de hacer commit."
  exit 1
fi
```

> **Tip:** Usa [Husky](https://typicode.github.io/husky/) para gestionar hooks en proyectos Node.js.

---

# Apendices

---

## Errores Tipicos y Como Evitarlos

### 1. "Subi un archivo con secretos (.env, passwords)"

```bash
# Eliminar del historial (si NO hiciste push aun)
git reset --soft HEAD~1
# Agregar al .gitignore y hacer commit de nuevo

# Si YA hiciste push, necesitas reescribir el historial:
# Usar git-filter-repo (recomendado sobre filter-branch)
pip install git-filter-repo
git filter-repo --path .env --invert-paths

# IMPORTANTE: Cambiar TODAS las credenciales expuestas inmediatamente
```

### 2. "Hice push --force y borre el trabajo de otros"

```bash
# El otro desarrollador puede recuperar con:
git fetch origin
git reflog
git reset --hard origin/main@{1}    # Estado anterior al force push
```

**Prevencion:** Usa `--force-with-lease` en vez de `--force`:
```bash
git push --force-with-lease origin feature
# Solo fuerza si nadie mas subio cambios mientras tanto
```

### 3. "Tengo un merge conflict gigante"

```bash
# Abortar y empezar de nuevo
git merge --abort

# Ver que archivos tienen conflictos
git diff --name-only --diff-filter=U

# Resolver archivo por archivo
git checkout --ours archivo.txt     # Mantener tu version
git checkout --theirs archivo.txt   # Mantener la version de la otra rama
```

### 4. "Mi repo pesa demasiado"

```bash
# Ver que archivos ocupan mas espacio
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  sort -k3 -n -r | head -20

# Limpiar archivos grandes del historial
git filter-repo --strip-blobs-bigger-than 10M
```

### 5. "Estoy en detached HEAD"

```bash
# Sucede cuando haces checkout a un commit (no una rama)
# Tus cambios se perderan si cambias de rama sin guardarlos

# Opcion 1: Crear una rama aqui
git switch -c mi-nueva-rama

# Opcion 2: Volver a una rama existente
git switch main
```

---

## Flujos de Trabajo Profesionales

### GitHub Flow (Simple - Equipos pequenos)

```
main (siempre deployable)
  |
  +-- feature/login
  |     |-- commit 1
  |     |-- commit 2
  |     +-- PR -> merge a main
  |
  +-- fix/bug-header
        |-- commit 1
        +-- PR -> merge a main
```

**Reglas:**
1. `main` siempre esta deployable
2. Crear rama para cada feature/fix
3. Pull Request para revisiones
4. Merge a main y deploy

### GitFlow (Completo - Equipos grandes)

```
main ─────────────────────────────────── (releases)
  |                                  |
  +── develop ──────────────────────+── (integracion)
       |          |           |
       +── feat/a +── feat/b  +── feat/c
       |
       +── release/1.0 ──> main + tag v1.0
       |
       +── hotfix/urgente ──> main + develop
```

**Ramas:**
| Rama | Proposito |
|------|-----------|
| `main` | Codigo en produccion |
| `develop` | Integracion de features |
| `feature/*` | Nuevas funcionalidades |
| `release/*` | Preparacion de release |
| `hotfix/*` | Fixes urgentes en produccion |

### Trunk-Based Development (Moderno - CI/CD)

```
main ── A ── B ── C ── D ── E ── F
             |              |
             +── short-lived branch (1-2 dias max)
```

**Reglas:**
1. Todos trabajan directo en `main` (o ramas de 1-2 dias)
2. Integracion continua obligatoria
3. Feature flags para funcionalidades incompletas
4. Deploys frecuentes

---

## Cheat Sheet - Referencia Rapida

### Comandos del Dia a Dia

```bash
git status                    # Que cambio?
git add .                     # Preparar todo
git commit -m "mensaje"       # Guardar cambios
git push                      # Subir al remoto
git pull --rebase             # Bajar cambios
git log --oneline -10         # Ver ultimos 10 commits
git diff                      # Ver cambios
git stash                     # Guardar temporalmente
```

### Ramas

```bash
git switch -c nueva-rama      # Crear y cambiar
git switch main               # Cambiar a main
git merge feature             # Fusionar
git branch -d feature         # Eliminar
```

### Deshacer

```bash
git restore archivo.txt       # Descartar cambios locales
git restore --staged .        # Quitar del staging
git reset --soft HEAD~1       # Deshacer ultimo commit (mantener cambios)
git revert abc1234            # Revertir commit (seguro para push)
git reflog                    # Recuperar lo "perdido"
```

### Inspeccion

```bash
git log --oneline --graph --all   # Historial visual
git blame archivo.txt             # Quien cambio que
git diff main..feature            # Diferencia entre ramas
git show abc1234                  # Detalles de un commit
```

---

## Configuracion Power User

### .gitconfig Recomendado

Agrega esto a tu `~/.gitconfig`:

```ini
[user]
    name = Tu Nombre
    email = tu@email.com

[init]
    defaultBranch = main

[core]
    editor = code --wait
    autocrlf = input          # Mac/Linux
    # autocrlf = true         # Windows

[pull]
    rebase = true

[push]
    autoSetupRemote = true    # git push sin -u origin rama
    default = current

[fetch]
    prune = true              # Limpiar ramas remotas eliminadas

[merge]
    conflictstyle = diff3     # Mostrar version ancestro en conflictos

[diff]
    colorMoved = default

[alias]
    s = status -s
    co = checkout
    br = branch
    cm = commit -m
    lg = log --oneline --graph --all --decorate
    last = log -1 HEAD --stat
    undo = reset --soft HEAD~1
    amend = commit --amend --no-edit
    wip = !git add . && git commit -m 'WIP'
    branches = branch -a -v
    stashes = stash list
    aliases = config --get-regexp alias
    contributors = shortlog -sn --all
    today = log --oneline --since='midnight'
    week = log --oneline --since='1 week ago'

[rerere]
    enabled = true            # Recordar como resolviste conflictos
```

### Aliases Avanzados

```bash
# Ver todos tus aliases
git config --get-regexp alias

# Alias para limpiar ramas ya mergeadas
git config --global alias.cleanup '!git branch --merged main | grep -v main | xargs -n 1 git branch -d'

# Alias para ver el log con formato bonito
git config --global alias.pretty 'log --pretty=format:"%C(yellow)%h%C(reset) %C(green)%ad%C(reset) | %s %C(red)%d%C(reset) %C(blue)[%an]%C(reset)" --date=short'
```

---

## Recursos Adicionales

### Documentacion

- [Documentacion oficial de Git](https://git-scm.com/doc)
- [Pro Git Book (gratuito, en espanol)](https://git-scm.com/book/es/v2)
- [GitHub Docs (en espanol)](https://docs.github.com/es)
- [Git Cheat Sheet (PDF)](https://education.github.com/git-cheat-sheet-education.pdf)

### Practica Interactiva

- [Learn Git Branching](https://learngitbranching.js.org/?locale=es_AR) - Visualiza ramas y comandos
- [Oh My Git!](https://ohmygit.org/) - Juego para aprender Git
- [Git Kata](https://github.com/eficode-academy/git-katas) - Ejercicios practicos

### Herramientas

- [gitignore.io](https://www.toptal.com/developers/gitignore) - Generador de .gitignore
- [Conventional Commits](https://www.conventionalcommits.org/es/) - Estandar de mensajes
- [Husky](https://typicode.github.io/husky/) - Git hooks para Node.js
- [git-filter-repo](https://github.com/newren/git-filter-repo) - Reescribir historial de forma segura

---

## Contribuir

Si encuentras errores o quieres agregar contenido, abre un Issue o Pull Request!

---

Hecho con dedicacion para la comunidad hispanohablante.
