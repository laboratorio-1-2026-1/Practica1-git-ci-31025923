Práctica de Evaluación: Gestión de Ramas y Flujo Colaborativo 10 pts 
Objetivo: Validar la capacidad del estudiante para gestionar el ciclo de vida de un proyecto en Git, 
incluyendo la creación de ramas, integración de cambios (merge) y sincronización con repositorios 
remotos. 
1. Preparación del Entorno 
Crea una carpeta local para tu proyecto y genera los siguientes archivos: 
• index.html: Debe contener una estructura básica de HTML5 con un h1 que diga "Hola 
Mundo", un párrafo explicativo y una lista con tus datos personales (Nombre, Carrera y 
Sede). 
• README.md: Una breve descripción del propósito de esta práctica. 
2. Fase 1: Control de Versiones Inicial (Rama Principal) 
Realiza las siguientes acciones en tu terminal, asegurándote de estar dentro de la carpeta del 
proyecto: 
1. Inicializa el repositorio de Git de forma local. 
2. Vincula todos los archivos creados para que Git comience a rastrearlos (Staging Area). 
3. Crea un punto de control (commit) inicial con un mensaje descriptivo. 
4. Crea un repositorio vacío en GitHub y conecta tu repositorio local con el remoto que tenga 
de nombre Practica1-git-ci-xxxxx. 
5. Sube tus cambios a la rama principal (main o master) en la nube. 
3. Fase 2: Trabajo en Ramas y Desarrollo (Rama Develop) 
Para simular un entorno de desarrollo real, no trabajaremos directamente en la rama principal. 
Sigue estos pasos: 
1. Crea una nueva rama local llamada develop. 
2. Cámbiate a la rama develop. 
3. Modifica el archivo index.html: Agrega una nueva sección (por ejemplo, una tabla con 3 
herramientas de Git que hayas aprendido). 
4. Registra estos cambios mediante un nuevo commit dentro de la rama develop. 
5. Publica esta nueva rama en tu repositorio de GitHub (debe aparecer la rama develop en la 
interfaz web). 
4. Fase 3: Integración y Sincronización Final 
Una vez que el "desarrollo" en la rama secundaria es exitoso, es hora de llevar esos cambios a la 
versión de producción: 
1. Regresa a la rama principal (main o master). 
2. Realiza una fusión (merge) de la rama develop hacia tu rama principal. 
3. Ahora que tu rama principal local tiene los cambios nuevos, sincronízala con el repositorio 
remoto en GitHub. 
4. Verifica en GitHub que la rama principal ahora muestre el contenido actualizado (la tabla 
que agregaste). 
Resumen de Tareas a Evaluar 
Acción Requerida 
Estado 
Creación de archivos index.html y README.md [ ] 
Configuración de repositorio local y remoto 
[ ] 
Primer Push a la rama principal 
Creación y publicación de la rama develop 
[ ] 
[ ] 
Merge exitoso de develop a main sin conflictos [ ] 
Actualización final del repositorio remoto 
[ ] 
ejemplo de html 
<!DOCTYPE html> 
<html lang="es"> 
<head> 
<meta charset="UTF-8"> 
<title>Práctica de Git - Hola Mundo</title> 
</head> 
<body> 
<h1>¡Hola Mundo desde Git!</h1> 
<p>Este es un ejemplo de mi primera práctica controlando versiones.</p> 
<ul> 
<li><strong>Nombre:</strong> [Tu Nombre Aquí]</li> 
<li><strong>Carrera/Curso:</strong> [Tu Carrera]</li> 
<li><strong>Fecha:</strong> 24 de marzo de 2026</li> 
</ul> 
</body> 
</html>
