Notes Dashboard es una aplicación web fullstack que permite organizar y gestionar notas de manera estructurada. La idea es simular un entorno de estudio o trabajo donde las notas pueden clasificarse en carpetas (ej. Desarrollo Web, Universidad, Personal), y dentro de ellas en cuadernos con páginas de notas.

🔑 Características principales (MVP):

Autenticación de usuarios con JWT (registro, login, logout).

CRUD de notas (crear, leer, actualizar, eliminar).

Organización jerárquica: Carpetas → Cuadernos → Notas.

Filtrar notas por fecha (día, semana, mes).

✨ Funcionalidades futuras (v2, v3…):

Subida e inserción de imágenes en las notas.

Rich Text Editor (dar formato al texto: negritas, colores, títulos).

Búsqueda global de notas.

Modo oscuro / claro.

Dashboard visual con estadísticas (ej. notas creadas por mes).

⚙️ Tecnologías utilizadas:

Backend: Django + Django REST Framework (API REST).

Frontend: React + Axios (consumo de API).

Base de datos: PostgreSQL o SQLite.

Autenticación: JWT.

Control de versiones: Git & GitHub.