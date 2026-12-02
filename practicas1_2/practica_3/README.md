<div align="center">
  <img src="./img/Logo-TecNM-2017.png" width="200" align="left">
  <img src="./img/logo-itma2.png" width="100" align="right">
  <br><br><br><br>
  
  <h2>Tecnológico Nacional de México</h2>
  <h2>Instituto Tecnológico de Milpa Alta II</h2>
  <br>

  **Ingeniería en Sistemas Computacionales** <br>
  <br>

  **Quinto Semestre**  <br>
  <br>

  **Fundamentos de Ingenieria de Software**  <br>
  <br>

  **Diego Alberto Bollas Paredes**  <br>
  <br>

  <h2 >Practica 3:</h2>
  <h2>Conflictos de fusión, stash y colaboración
</h2> 
  <br>

  **Kevin Castañeda Meza**
  <br>

  <div align="right">
    1-Dic-2026 
  </div>
  <br>
  
  <br><br><br>
</div>

---

<div align="center">
  <h1>Introduccion</h1>
</div>

Esta práctica complementa las dos anteriores. Aquí verás situaciones que aparecen en el trabajo real: guardar cambios a medias con `stash`, resolver un **conflicto de fusión**, simular que **dos personas editan el mismo proyecto** y proponer cambios con **fork + Pull Request**.

**Objetivo:** aprender a manejar los problemas más comunes al colaborar y a no perder trabajo.
**Duración estimada:** 40-50 minutos.
**Requisito:** haber completado las Prácticas 1 y 2 (usaremos el repositorio `practica-git`).
**Comandos que usarás:** `stash`, `merge`, `clone`, `fetch`, `pull`, `push`, `log --graph`, `tag`.

---

<div align="center">
  <h1>Desarrollo</h1>
</div>

## Parte A. Guardar cambios a medias con `stash`

**Escenario:** estás editando algo y te piden corregir un error urgente en otra rama. No quieres hacer commit de algo incompleto.

### Paso 1. Partir de un estado limpio

```bash
cd practica-git
git switch master
git pull
git status
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20120505.png)

**Deberías ver:** `nothing to commit, working tree clean`. ✅

### Paso 2. Empezar un cambio sin terminarlo

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20120751.png)

**Deberías ver:** `pendientes.md` como *modified*. ✅

### Paso 3. Guardar el trabajo en el stash

```bash
git stash push -m "borrador de tareas"
git status
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20120927.png)

**Deberías ver:** el árbol de trabajo limpio otra vez. Tu cambio quedó guardado en un cajón temporal.✅

```bash
git stash list
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20121010.png)

**Deberías ver:** algo como `stash@{0}: On master: borrador de tareas`. ✅

### Paso 4. Atender la urgencia

```bash
git switch -c corrige-readme
echo "Autor: TU NOMBRE" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20121254.png)


### Paso 5. Recuperar tu borrador

```bash
git stash pop
git status
cat pendientes.md
git stash list
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20121710.png)

**Deberías ver:** el cambio de `pendientes.md` de vuelta y `stash list` vacío. ✅

Termina la tarea y guárdala:

```bash
git add .
git commit -m "Agrega tarea pendiente"
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20121825.png)

### Punto de control A
- `git stash list` no muestra nada. ✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20122028.png)

- `git log --oneline` incluye "Agrega autor al README" y "Agrega tarea pendiente". ✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20121948.png)

---

## Parte B. Provocar y resolver un conflicto de fusión

**Escenario:** dos ramas modifican **la misma línea** del mismo archivo. Git no sabe cuál conservar y te pide decidir.

### Paso 1. Crear dos ramas que parten del mismo punto

```bash
git switch master
git switch -c version-a
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20122217.png)

Edita la primera línea de `pendientes.md`:

```bash
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20122930.png)

Ahora la otra rama, también desde `master`:

```bash
git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20123123.png)

> `sed` reemplaza la línea 1 del archivo. Si prefieres, puedes abrir `pendientes.md` en tu editor y cambiar el título a mano en cada rama.

### Paso 2. Fusionar la primera rama (sin problema)

```bash
git switch master
git merge version-a
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20123233.png)

**Deberías ver:** una fusión limpia (*Fast-forward*).✅

### Paso 3. Fusionar la segunda rama (aquí aparece el conflicto)

```bash
git merge version-b
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20123331.png)

**Deberías ver:** ✅

```
CONFLICT (content): Merge conflict in pendientes.md
Automatic merge failed; fix conflicts and then commit the result.
```


### Paso 4. Entender las marcas del conflicto

```bash
git status
cat pendientes.md
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20123449.png)

La primera líneas del archivo se verán así:

```
<<<<<<< HEAD
# Lista de pendientes (versión A)
=======
# Pendientes del proyecto (versión B)
>>>>>>> version-b
```

| Marca | Significado |
|---|---|
| `<<<<<<< HEAD` | Inicio de **tu versión actual** (la de `master`). |
| `=======` | Separador entre ambas versiones. |
| `>>>>>>> version-b` | Fin de la versión que intentas fusionar. |

### Paso 5. Resolver el conflicto

1. Abre `pendientes.md` en tu editor.

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20123922.png)

2. Decide qué dejar: una de las versiones, o una combinación. Por ejemplo, dejar solo:
   ```
   # Lista de pendientes del proyecto
   ```
3. **Borra las tres marcas** (`<<<<<<<`, `=======`, `>>>>>>>`). Si se quedan en el archivo, el conflicto no está resuelto.

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20124052.png)

### Paso 6. Finalizar la fusión

```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20124213.png)

**Deberías ver:** un gráfico donde las ramas `version-a` y `version-b` se unen en un commit de fusión. ✅

Limpia las ramas y sube el resultado:

```bash
git branch -d version-a version-b
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20124410.png)

> **Si te asustas a mitad del conflicto:** `git merge --abort` cancela la fusión y regresa todo al estado anterior.

### Punto de control B
- `git status` indica `nothing to commit, working tree clean`. ✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20124812.png)

- `grep -r "<<<<<<<" .` no devuelve resultados (no quedaron marcas).

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20124915.png)

- El historial muestra el commit "Resuelve conflicto de título en pendientes".

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20125601.png)

---

## Parte C. Simular colaboración: dos copias del mismo repositorio

**Escenario:** tú y una compañera trabajan en el mismo proyecto. Simularemos a la compañera clonando el repositorio en otra carpeta.

### Paso 1. Clonar una segunda copia

Sal de la carpeta actual y clona:

```bash
cd ..
git clone git@github.com:TU-USUARIO/practica-git.git practica-git-companera
cd practica-git-companera
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20170601.png)

### Paso 2. La "compañera" hace un cambio y lo sube

```bash
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20170819.png)

### Paso 3. Tú todavía no tienes ese cambio

Regresa a tu carpeta original:

```bash
cd ../practica-git
git log --oneline -3
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20170942.png)

**Deberías ver:** que el commit de la compañera **no** aparece aún.✅

### Paso 4. Ver qué hay en el remoto antes de traerlo

```bash
git fetch
git log --oneline master..origin/master
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20171050.png)

**Deberías ver:** el commit "Compañera: agrega tarea de documentación". `fetch` descarga la información pero **no modifica** tus archivos.✅

### Paso 5. Traer los cambios

```bash
git pull
cat pendientes.md
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20171203.png)

**Deberías ver:** la tarea de tu compañera ya en tu archivo.✅

### Paso 6. Un `push` rechazado (muy común)

Ahora tú haces un cambio **sin hacer pull antes**, mientras la compañera sube otro.

En `practica-git-companera`:

```bash
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20171548.png)

En `practica-git` (tu copia, sin haber hecho pull):

```bash
cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20171718.png)

**Deberías ver:** un error `rejected ... fetch first`. Git te protege de pisar el trabajo de otra persona.✅

Solución:

```bash
git pull --no-rebase
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20171804.png)

Como ambos agregaron líneas al final del mismo archivo, es probable que haya un **conflicto**. Resuélvelo como en la Parte B (conserva ambas tareas, borra las marcas).

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20171936.png)

Y luego:

```bash
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20172153.png)

### Punto de control C
- En GitHub, el historial muestra los commits de ambas copias.✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20172320.png)

- `pendientes.md` contiene la tarea de la compañera y la tuya.✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20172412.png)

---

## Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

**Escenario:** quieres proponer un cambio a un proyecto que no es tuyo. No tienes permiso de escritura, así que haces un **fork** (tu propia copia en GitHub).

> Para practicar sin molestar a nadie, usa el repositorio de pruebas oficial de GitHub: <https://github.com/octocat/Spoon-Knife>. Está hecho para que la gente practique.

### Paso 1. Hacer el fork
1. Abre el repositorio en GitHub.
2. Haz clic en **Fork** (arriba a la derecha) → **Create fork**.

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20172649.png)

### Paso 2. Clonar *tu* fork

```bash
cd ..
git clone git@github.com:TU-USUARIO/Spoon-Knife.git
cd Spoon-Knife
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20173201.png)

### Paso 3. Conectar el repositorio original como `upstream`

```bash
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20173337.png)

**Deberías ver:** `origin` (tu fork) y `upstream` (el original).✅

### Paso 4. Crear una rama y hacer tu aporte

```bash
git switch -c mi-primera-contribucion
echo "Hola, soy TU NOMBRE y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20173746.png)

### Paso 5. Abrir el Pull Request
1. En tu fork, haz clic en **Compare & pull request**.
2. Verifica que el destino sea el repositorio original (`octocat/Spoon-Knife`).
3. Escribe título y descripción, y haz clic en **Create pull request**.

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20173902.png)

> En este repositorio de práctica el PR normalmente no se fusiona, pero el proceso es idéntico al de un proyecto real. Puedes cerrarlo tú mismo cuando termines.

### Paso 6. Mantener tu fork actualizado

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20174344.png)

### Punto de control D
- Tu fork aparece en tu perfil de GitHub.✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20174451.png)

- `git remote -v` muestra `origin` y `upstream`.✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20174558.png)

- Tu Pull Request aparece en la pestaña *Pull requests* del repositorio original.✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20175002.png)

---

## Parte E. Etiquetas (tags) para marcar versiones

Las etiquetas señalan un commit importante, por ejemplo una versión publicada.

```bash
cd ../practica-git
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20181413.png)

**Deberías ver:** `v1.0` en la lista y, en GitHub, dentro de *Releases / Tags*.✅

**Resultado:**
![Resultado](./img/Screenshot%202026-12-01%20181649.png)

---

## Resumen de lo practicado

| Parte | Habilidades |
|---|---|
| **A** | Guardar y recuperar trabajo incompleto con `stash`. |
| **B** | Entender, resolver y finalizar un conflicto de fusión; `merge --abort`. |
| **C** | Trabajo entre dos copias: `fetch`, `pull`, `push` rechazado y su solución. |
| **D** | Fork, `upstream`, Pull Request a un proyecto ajeno. |
| **E** | Versionar con `tag`. |

---

<div align="center">
  <h1>Final</h1>
</div>

1. Crea una rama `final` y edita **tres archivos distintos** con un commit cada uno.
2. Provoca un conflicto con otra rama y resuélvelo.
3. Usa `git stash` en mitad del proceso para atender un cambio urgente en `master`.
4. Abre un Pull Request con todo el trabajo y fusiónalo.
5. Etiqueta el resultado como `v1.1` y súbelo a GitHub.

<div align="center">
  <h1>Desarrollo de la practica final</h1>
</div>



### 1. Crea una rama `final` y edita **tres archivos distintos** con un commit cada uno.

Ingresamos al repositorio y creamos la rama `final`.

```bash
git switch -c final
git branch
```

**Resultado:** 
![Creación de la rama final](./img/Screenshot%202026-12-01%20183537.png)\

Listamos todos los archivos (tambien los ocultos).

```bash
ls -a
```
**Resultado:** 
![Creación de la rama final](./img/Screenshot%202026-12-01%20185728.png)

Modificamos el primer archivo `README.md` y realizamos su commit.

```bash
echo "## Practica final de Git" >> README.md
git add README.md
git commit -m "Actualiza README"
```

**Resultado:**
![Primer commit](./img/Screenshot%202026-12-01%20185056.png)

Modificamos el segundo archivo `pendientes.md` y realizamos su commit.

```bash
echo "- Completar practica final de Git" >> pendientes.md
git add pendientes.md
git commit -m "Actualiza pendientes"
```

**Resultado:**

![Segundo commit](./img/Screenshot%202026-12-01%20185226.png)

Modificamos el tercer archivo `prueba.log` y realizamos su commit.

```bash
echo "# Archivos ignorados del proyecto" >> .gitignore
git add .gitignore
git commit -m "Actualiza gitignore"
```

**Resultado:**

![Tercer commit](./img/Screenshot%202026-12-01%20190043.png)

Verificamos los tres commits realizados.

```bash
git log --oneline -3
```

**Resultado:**

![Historial de commits](./img/Screenshot%202026-12-01%20190145.png)

### 2. Provoca un conflicto con otra rama y resuélvelo.

Cambiamos a la rama `master` y modificamos el archivo README.md.

```bash
git switch master
echo "## Cambios desde master" >> README.md
git add README.md
git commit -m "Modifica README desde master"
```

**Resultado:**

![Modificacion desde master](./img/Screenshot%202026-12-01%20190455.png)

Regresamos a la rama `final` e intentamos fusionarla con `master`.

```bash
git switch final
git merge master
```
**Resultado:**

![Conflicto generado](./img/Screenshot%202026-12-01%20190526.png)

Verificamos el conflicto.

```bash
git status
cat README.md
```

**Resultado:**

![Conflicto generado](./img/Screenshot%202026-12-01%20190611.png)

Abrimos el archivo README.md para resolver el conflicto.

```bash
nano README.md
```

Eliminamos los marcadores del conflicto y conservamos
la información que necesitamos de ambas ramas.

**Resultado:**

![Conflicto generado](./img/Screenshot%202026-12-01%20190805.png)

Guardamos el archivo y confirmamos la resolución.

```bash
git add README.md
git commit -m "Resuelve conflicto en README"
git status
```

**Resultado:**

![Conflicto resuelto](./img/Screenshot%202026-12-01%20191100.png)

### 3. Usa `git stash` en mitad del proceso para atender un cambio urgente en `master`.

Modificamos el archivo pendientes.md sin realizar un commit.

```bash
echo "- Revisar practica final" >> pendientes.md
git status
```

![Cambios guardados en stash](./img/Screenshot%202026-12-01%20191304.png)

Guardamos temporalmente los cambios.

```bash
git stash
git stash list
git status
```

**Resultado:**

![Cambios guardados en stash](./img/Screenshot%202026-12-01%20191345.png)

Cambiamos a la rama master y realizamos un cambio urgente
en el archivo README.md.

```bash
git switch master
echo "## Aviso urgente" >> README.md
git add README.md
git commit -m "Atiende cambio urgente"
git push origin master
```

**Resultado:**

![Cambio urgente en master](./img/Screenshot%202026-12-01%20191501.png)

Regresamos a la rama final y recuperamos los cambios
almacenados temporalmente.

```bash
git switch final
git stash pop
git status
```

**Resultado:**

![Cambio urgente en master](./img/Screenshot%202026-12-01%20191537.png)

Agregamos los cambios recuperados y realizamos su commit.

```bash
git add pendientes.md
git commit -m "Completa cambio pendiente"
```

**Resultado:**

![Cambios recuperados](./img/Screenshot%202026-12-01%20191623.png)

### 4. Abre un Pull Request con todo el trabajo y fusiónalo.

Integramos los cambios realizados en la rama master.

```bash
git merge master
```

Se genero otro conflicto, lo resolvemos de la misma
manera que en el punto 2.

**Resultado:**
![Integracion de cambios](./img/Screenshot%202026-12-01%20192739.png)


Subimos la rama final al repositorio de GitHub.

```bash
git push -u origin final
```

**Resultado:**

![Rama final publicada](./img/Screenshot%202026-12-01%20192915.png)

Ingresamos al repositorio `practica-git` en GitHub
y seleccionamos la pestaña **Pull requests**.

Presionamos **New pull request** y seleccionamos:

- Base: `master`.
- Compare: `final`.

Presionamos **Create pull request** y colocamos
como título "Practica final de Git".

**Resultado:**

![Pull Request creado](./img/Screenshot%202026-12-01%20193121.png)

Presionamos **Merge pull request** y después
**Confirm merge** para fusionar las ramas.

**Resultado:**

![Pull Request fusionado](./img/Screenshot%202026-12-01%20193245.png)

### 5. Etiqueta el resultado como `v1.1` y súbelo a GitHub.

Regresamos a la rama master y actualizamos
nuestro repositorio local.

```bash
git switch master
git pull origin master
```

**Resultado:**

![Repositorio actualizado](./img/Screenshot%202026-12-01%20193328.png)

Creamos la etiqueta v1.1 y verificamos que se haya
creado correctamente.

```bash
git tag -a v1.1 -m "Segunda version estable"
git tag
```

**Resultado:**

![Creacion y publicacion de etiqueta](./img/Screenshot%202026-12-01%20193410.png)

Subimos la etiqueta a GitHub.

```bash
git push origin v1.1
```

**Resultado:**

![Creacion y publicacion de etiqueta](./img/Screenshot%202026-12-01%20193500.png)

Ingresamos al repositorio de GitHub y seleccionamos
la sección **Tags** para verificar que aparezcan
las etiquetas `v1.0` y `v1.1`.

**Resultado:**

![Etiquetas en GitHub](./img/Screenshot%202026-12-01%20193535.png)

---

<div align="center">
  <h1>Conclusion</h1>
</div>

En esta práctica aprendí a utilizar herramientas de Git y GitHub que facilitan el trabajo colaborativo y el control de versiones de un proyecto. Comprendí cómo guardar temporalmente cambios mediante `git stash`, resolver conflictos de fusión y sincronizar diferentes copias de un repositorio.

También aprendí a realizar contribuciones mediante forks y Pull Requests, así como a utilizar etiquetas para identificar versiones importantes de un proyecto. Durante el desarrollo se presentaron algunos errores que me permitieron comprender mejor el funcionamiento de los comandos y cómo solucionar problemas sin perder los cambios realizados.

Finalmente, pude integrar los conocimientos adquiridos en las prácticas anteriores y comprender la importancia de Git y GitHub en el desarrollo colaborativo de software.