Módulo VI - API de Estudiantes - luis mario solis

API REST construida con Node.js y Express para gestionar un listado de estudiantes (CRUD).

🚀 Tecnologías


Node.js
Express
dotenv


📁 Estructura del proyecto

MODULO VI LM/
├── index.js          # Punto de entrada de la aplicación
├── package.json
├── .env               # Variables de entorno (no se sube al repo)
├── .env.example       # Plantilla de variables de entorno
└── .gitignore

⚙️ Instalación


Clona el repositorio o descarga el proyecto.
Instala las dependencias:


bashnpm install


Crea un archivo .env basado en .env.example:


PORT=3000

▶️ Ejecución

Modo desarrollo (con recarga automática):

bashnpm run dev

El servidor estará disponible en:

http://localhost:3000

📌 Endpoints disponibles

MétodoRutaDescripciónGET/api/estudiantesObtener todos los estudiantesGET/api/estudiantes/:idObtener un estudiante por su IDPOST/api/estudiantesAgregar un nuevo estudiantePUT/api/estudiantes/:idActualizar un estudiante existenteDELETE/api/estudiantes/:idEliminar un estudiante

📊 Modelo de datos

Cada estudiante tiene la siguiente estructura:

json{
  "nombre": "Alejandro García",
  "correo": "alejandro.garcia@email.com",
  "nota": 8.5
}