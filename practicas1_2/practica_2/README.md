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

  <h2 >Practica 2:</h2>
  <h2>Ramas y Pull Request</h2> 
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

Simular el flujo de trabajo real: crear una rama, hacer cambios, subirla a GitHub, abrir un Pull Request y fusionarlo.
**Duración estimada:** 25-30 minutos.
**Requisito:** haber completado la Práctica 1 (usaremos el mismo repositorio).
**Comandos que usarás:** `switch`, `branch`, `push`, `pull`, `merge`, `restore`, `revert`.

## Paso 1. Asegurarte de estar actualizado

```bash
git switch master
git pull
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20223933.png)

**Deberías ver:** `Already up to date.`✅

## Paso 2. Crear una rama nueva

```bash
git switch -c agrega-seccion-metas
git branch
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20224049.png)

**Deberías ver:** una lista con `master` y `* agrega-seccion-metas` (el asterisco indica la rama actual).

## Paso 3. Hacer cambios en la rama

Edita el `README.md` agregando una sección:

```bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20224325.png)

Revisa y guarda:

```bash
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20224456.png)

## Paso 4. Comprobar que `master` no cambió

```bash
git switch master
cat README.md
```
**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20224543.png)

**Deberías ver:** el README **sin** la sección de metas. Tus cambios viven solo en la otra rama.✅

Regresa a tu rama:

```bash
git switch agrega-seccion-metas
cat README.md
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20224918.png)

**Deberías ver:** ahora sí aparece la sección "Metas".✅

## Paso 5. Subir la rama a GitHub

```bash
git push -u origin agrega-seccion-metas
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20225047.png)

## Paso 6. Abrir el Pull Request

1. En GitHub, verás un aviso amarillo **"Compare & pull request"**. Haz clic en él (o ve a la pestaña *Pull requests* → *New pull request*).
2. Base: `master` ← Compare: `agrega-seccion-metas`.
3. Título: `Agrega sección de metas`.
4. Descripción: una o dos líneas explicando el cambio.
5. Haz clic en **Create pull request**.
6. Revisa la pestaña **Files changed**: verás las líneas agregadas en verde.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20225734.png)

## Paso 7. Fusionar (Merge)

1. Haz clic en **Merge pull request** → **Confirm merge**.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20225950.png)

2. Opcional: haz clic en **Delete branch** para limpiar.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20230005.png)

## Paso 8. Actualizar tu copia local

```bash
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20230152.png)

**Deberías ver:** el commit de las metas ya dentro de `master`, y la rama local eliminada.✅

## Paso 9. Practicar cómo deshacer errores

Haz un cambio equivocado a propósito:

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20230257.png)

**Opción A: descartar el cambio (aún sin commit)**

```bash
git restore pendientes.md
git status
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20230356.png)

**Deberías ver:** `nothing to commit, working tree clean`. ✅

**Opción B: revertir un commit ya hecho**

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git add .
git commit -m "Agrega texto por error"
git log --oneline
git revert HEAD
```

(Se abrirá el editor con un mensaje; guarda y cierra.) Revisa de nuevo:

```bash
git log --oneline
cat pendientes.md
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20230632.png)

**Deberías ver:** un nuevo commit "Revert ..." y el archivo sin el texto equivocado. El historial conserva ambos movimientos.

Sube todo a GitHub:

```bash
git push
```

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20230725.png)

## Punto de control

- En GitHub, la pestaña **Pull requests → Closed** muestra tu PR fusionado.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20230957.png)

- `README.md` en `master` incluye la sección de metas.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20231111.png)

- El historial muestra el commit equivocado y su `revert`.

**Resultado:**
![Resultado](./img/Screenshot%202026-11-30%20231225.png)

---

<div align="center">
  <h1>Conclusion</h1>
</div>

Durante esta práctica aprendí a trabajar con ramas en Git, comprendiendo cómo realizar modificaciones en un proyecto sin afectar directamente la rama principal. También aprendí a crear un Pull Request en GitHub, revisar los cambios realizados y fusionarlos con la rama master.

Además, comprendí la diferencia entre los comandos `git restore` y `git revert`, los cuales permiten corregir errores antes y después de realizar un commit, respectivamente.

Esta práctica me permitió comprender mejor el flujo de trabajo colaborativo en el desarrollo de software, así como la importancia de utilizar ramas, revisar los cambios y mantener un historial organizado de las modificaciones realizadas en un proyecto.