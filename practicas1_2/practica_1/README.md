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

  <h2 >Practica 1:</h2>
  <h2>Tu primer repositorio, de local a GitHub</h2> 
  <br>

  **Kevin Castañeda Meza**
  <br>

  <div align="right">
    30-Nov-2026 
  </div>
  <br>
  
  <br><br><br>
</div>

---

<div align="center">
  <h1>Introduccion</h1>
</div>

Crear un proyecto, guardar varias versiones con commits, revisar el historial y subirlo a GitHub.
**Duración estimada:** 20-25 minutos.
**Comandos que usarás:** `init`, `status`, `add`, `commit`, `log`, `diff`, `remote`, `push`.

**Requisitos previos:**
- Git instalado (`git --version` funciona).
- Identidad configurada (`user.name` y `user.email`).
- Cuenta en GitHub con autenticación lista (token o SSH).

---
## Paso 1. Crear la carpeta e iniciar el repositorio

```bash
mkdir practica-git
cd practica-git
git init
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20213121.png)

**Deberías ver:** un mensaje como `Initialized empty Git repository in .../practica-git/.git/`✅

## Paso 2. Revisar el estado

```bash
git status
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20213307.png)

**Deberías ver:** `On branch master` y `No commits yet`. Git aún no tiene nada que guardar.✅

## Paso 3. Crear tu primer archivo

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20213504.png)

**Deberías ver:** `pendientes.md` aparece en rojo como *Untracked files* (archivo sin seguimiento).✅

## Paso 4. Agregarlo al staging y hacer el primer commit

```bash
git add pendientes.md
git status
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20213608.png)

**Deberías ver:** el archivo ahora en verde como *Changes to be committed*.

```bash
git commit -m "Crea lista de pendientes"
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20213718.png)

## Paso 5. Hacer un segundo cambio

Agrega contenido al archivo:

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
```

Mira qué cambió antes de guardarlo:

```bash
git diff
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20213918.png)

**Deberías ver:** las líneas nuevas marcadas con `+` en verde.

Guarda el cambio:

```bash
git add .
git commit -m "Agrega dos tareas a la lista"
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20214035.png)

## Paso 6. Un tercer commit con un archivo nuevo

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20214205.png)

## Paso 7. Revisar el historial

```bash
git log --oneline
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20214303.png)

**Deberías ver:** tres líneas, una por cada commit, de la más reciente a la más antigua. Por ejemplo:

```
c3a91f2 Agrega README
8be4d07 Agrega dos tareas a la lista
1f6a2cc Crea lista de pendientes
```

*(Los códigos serán distintos en tu equipo.)*

## Paso 8. Crear el repositorio en GitHub

1. Entra a <https://github.com> e inicia sesión.
2. Haz clic en **New** (o el botón **+** → *New repository*).
3. Nombre: `practica-git`.
4. Déjalo **vacío**: no marques "Add a README" ni otros archivos iniciales.
5. Haz clic en **Create repository**.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20214508.png)

## Paso 9. Conectar y subir

Copia la URL que GitHub te muestra y úsala (ejemplo con SSH):

```bash
git remote add origin git@github.com:TU-USUARIO/practica-git.git
git remote -v
git branch -M master
git push -u origin master
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20221027.png)

> Si usas HTTPS, la URL será `https://github.com/TU-USUARIO/practica-git.git`.

## Punto de control

- Recarga la página del repositorio en GitHub: deben aparecer `pendientes.md` y `README.md`.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20221129.png)

- Haz clic en **commits**: deben aparecer tus 3 commits con sus mensajes.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20221400.png)

## Extra

Crea un archivo `.gitignore`. que ignore los archivos `*.log`y la carpeta `secretos/`. Crea un archivo `prueba.log` y verifica con `git status` que Git **no** lo muestra. Luego haz commit y push del `.gitignore`.

1. Crear el archivo `.gitignore`.

```bash
echo "*.log" > .gitignore
echo "secretos/" >> .gitignore
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20221747.png)

2. Verificar el contenido del `.gitignore`

```bash
cat .gitignore
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20222246.png)

3. Crear el archivo prueba.log

```bash
touch prueba.log
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20222313.png)

4. Verificar que Git ignore el archivo

```bash
git status
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20222338.png)

5. Agregar el .gitignore al staging

```bash
git add .gitignore
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20222415.png)

6. Realizar el commit

```bash
git commit -m "Agrega archivo gitignore"
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20222502.png)

7. Subir los cambios a GitHub

```bash
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20222526.png)

8. Verificar el resultado en GitHub

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20222553.png)

---

<div align="center">
  <h1>Conclusión</h1>
</div>

Durante esta práctica aprendí a utilizar Git y GitHub para llevar un control de versiones de un proyecto. Comprendí cómo crear un repositorio local, registrar los cambios mediante commits, consultar el historial y conectar el repositorio local con uno remoto para subir los archivos a GitHub.

También aprendí a solucionar problemas de conexión y autenticación utilizando HTTPS y un token de acceso personal. Además, comprendí la utilidad del archivo `.gitignore`, el cual permite evitar que ciertos archivos y carpetas innecesarios sean incluidos en el repositorio.

Esta práctica me permitió reconocer la importancia del control de versiones en la ingeniería de software, ya que facilita la organización de los proyectos, el seguimiento de los cambios y el trabajo colaborativo entre desarrolladores.