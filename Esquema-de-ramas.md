## 1️⃣ Diagrama de flujo de ramas

<img width="772" height="541" alt="image" src="https://github.com/user-attachments/assets/37f1dfb7-d53d-49d1-843d-14e5be1787fe" />


## Como funcionan los comandos:

<img width="1052" height="828" alt="image" src="https://github.com/user-attachments/assets/cbd677a5-fe55-441c-b4ea-7e674b6ae585" />

## 2️⃣ Reglas del flujo (cómo se hacen los updates)

🔹 1. Ramas personales (emilce_robles, federico_mas, etc.)

Cada desarrollador trabaja exclusivamente en su propia rama personal.
Ejemplos de nombres de ramas:
* emilce_robles
* federico_mas
* mariano_rivas
* rocio_martinez

🔹 2. Antes de empezar a trabajar

Siempre debemos asegurarnos de tener el código actualizado.

Paso 1 — Ir a tu rama personal:
* **git checkout emilce_robles**

Paso 2 — Traer lo último del servidor:
* **git pull**

Paso 3 — Actualizar tu rama con los cambios más nuevos de dev-branch

📌 Ejemplo:
* **git pull origin dev-branch**

Esto traerá todo lo nuevo que hay en dev-branch y lo mezclará automáticamente con tu rama personal.

💡 Recomendación: si hay conflictos, pedir ayuda al equipo.
Es normal que pasen.


🔹 3. Mientras trabajás

Hacé commits claros cada vez que completes una parte del trabajo.

Guardar cambios:
* **git add .**
* **git commit -m "Feat: agrego formulario de login con validación"**


Ejemplos de mensajes de commit útiles:
* "Fix: corregido error en el componente product-card"
* "Feat: agrego nueva sección de perfil"
* "Refactor: limpio código duplicado en navbar"
* "Style: mejoro estilos del botón de registro"

📌 Un commit = un avance concreto y entendible.

🔹 4. Cuando terminás tu tarea

Paso 1 — Guardar los cambios
* **git add .**
* **git commit -m "Descripción clara de la tarea completada"**

Paso 2 — Subir tus cambios
* ** git push**

Paso 3 — Crear un Pull Request hacia dev-branch

En GitHub:
1. Entrar al repo.
1. Hacer clic en "Compare & pull request".
1. Seleccionar:
1. From: tu rama personal
1. To: dev-branch
1. Escribir un título claro.
1. Crear el PR.

Paso 4 — Avisar al equipo



🔹 5. Flujo del equipo (dev → release → main)

Estas fusiones se hacen solo en reuniones:

dev-branch → release
Se actualiza cuando todos revisan y aprueban los cambios.

release → main
Es la versión final y estable del proyecto.

Nadie trabaja directo en release ni main.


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


