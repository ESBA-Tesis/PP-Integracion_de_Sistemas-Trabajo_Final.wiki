## 1️⃣ Diagrama de flujo de ramas

<img width="772" height="541" alt="image" src="https://github.com/user-attachments/assets/37f1dfb7-d53d-49d1-843d-14e5be1787fe" />


## Como funcionan los comandos:

<img width="1052" height="828" alt="image" src="https://github.com/user-attachments/assets/cbd677a5-fe55-441c-b4ea-7e674b6ae585" />

## 2️⃣ Reglas del flujo (cómo se hacen los updates)

🔹 Ramas personales (emilce_robles, federico_mas, etc.)
* Cada dev trabaja siempre en su rama personal.
* Antes de empezar algo nuevo:
* Hace git pull de dev-branch.
* Actualiza su rama desde dev-branch (merge o rebase).
* Cuando termina una tarea:
* Hace PR / merge de su rama → dev-branch.
* Debe avisar al equipo (por ejemplo en el canal de proyecto o en la daily).

🔹 Rama de integración: dev-branch
* Recibe los cambios de todas las ramas personales.
* Se usa para:
* Integrar cambios.
* Correr tests.
* Detectar conflictos entre desarrolladores.
* Nadie trabaja directo acá salvo para hacer merges desde ramas personales.

🔹 Rama de release
* Se actualiza solo en reunión de equipo desde dev-branch.
* Representa la versión “casi lista” para entregar / demo / preproducción.
* En la reunión:
* Se revisan los cambios en dev-branch.
* Si están OK, se hace merge dev-branch → release.
* Se pueden etiquetar versiones (tags) si hace falta.

🔹 Rama main
* Es la rama estable / oficial / producción.
* También se actualiza solo en reunión, nunca directamente.
* Flujo final en la reunión:
* Primero se valida que release esté bien.
* Luego se hace merge release → main.


