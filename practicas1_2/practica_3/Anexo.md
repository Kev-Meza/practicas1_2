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

  <h2 >Anexo :</h2>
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
  <h1>Investigación de términos y herramientas</h1>
</div>

| Comando o termino | Descripción | Ejemplo |
|---|---|---|
| `git stash push -m` | Guarda cambios temporalmente con un nombre. | `git stash push -m "borrador"` |
| `git stash list` | Lista lo guardado en el stash. | `git stash list` |
| `git stash pop` | Recupera lo último guardado y lo quita del stash. | `git stash pop` |
| `git merge --abort` | Cancela una fusión con conflictos. | `git merge --abort` |
| `git log --graph` | Muestra el historial como gráfico de ramas. | `git log --oneline --graph` |
| `git fetch` | Descarga cambios del remoto sin aplicarlos. | `git fetch upstream` |
| `git tag -a` | Crea una etiqueta con mensaje. | `git tag -a v1.0 -m "Versión 1.0"` |
| Fork | Crea una copia de un repositorio en otra cuenta de GitHub. | `Fork → Create fork` |
| Pull Request | Solicita la incorporación de cambios a otra rama o repositorio. | `New pull request` |
| Upstream | Nombre utilizado para identificar el repositorio original. | `git remote add upstream URL` |
| Origin | Nombre asignado normalmente al repositorio remoto al clonarlo. | `git push origin master` |
| Fast-forward | Fusión que avanza el puntero de una rama sin crear un commit de fusión. | `git merge version-a` |
| Merge conflict | Conflicto que requiere intervención manual para integrar cambios. | `git merge version-b` |
| `git reset --hard` | Regresa a un commit determinado y descarta los cambios rastreados pendientes. | `git reset --hard HEAD~2` |