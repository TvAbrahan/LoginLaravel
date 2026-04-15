📌 1. Introducción

Este laboratorio tiene como objetivo implementar un sistema básico en Laravel utilizando la arquitectura MVC (Modelo - Vista - Controlador).

Laravel organiza el proyecto de la siguiente manera:

Modelos (Models): Representan la estructura de la base de datos.
Vistas (Views): Manejan la interfaz de usuario (lo que el usuario ve).
Controladores (Controllers): Procesan la lógica y conectan los modelos con las vistas.
Rutas (Routes): Definen las URL y qué controlador las maneja.

🎯 2. Objetivo del laboratorio

Desarrollar una aplicación en Laravel con autenticación de usuarios, manejo de base de datos y uso de migraciones, aplicando buenas prácticas de desarrollo.

⚙️ 3. Prerrequisitos

Antes de ejecutar el proyecto, asegúrese de tener instalado:

PHP 8.0 o superior
Composer (última versión)
Laravel Installer o Composer
Servidor local (XAMPP / WampServer / Laragon)
Servidor web (Apache o Nginx)
MySQL o MariaDB
Visual Studio Code
Node.js y NPM (si aplica)
Sistema Operativo: Windows / Linux / macOS

4. Instalación y Configuración
📥 Crear el proyecto
composer create-project laravel/laravel nombre-proyecto

▶️ Ejecutar servidor
php artisan serve

📦 Instalar dependencias
composer install
npm install
npm run dev
⚙️ Configurar archivo .env
Configurar base de datos:
DB_DATABASE=nombre_db
DB_USERNAME=root
DB_PASSWORD=

🔐 5. Autenticación (Breeze)
composer require laravel/breeze --dev
php artisan breeze:install
npm install && npm run dev

🧱 6. Migraciones
Crear migraciones:
php artisan make:migration create_nombre_tabla
Ejecutar migraciones:
php artisan migrate

🗄️ 7. Base de Datos
Motor utilizado: MySQL
Configuración realizada en .env
Uso de migraciones para crear tablas
📌 Backup

Se generó un respaldo de la base de datos y se incluyó en el repositorio.

🔄 8. Flujo de trabajo utilizado
Instalación de Laravel
Configuración del entorno
Creación de base de datos
Configuración del .env
Instalación de autenticación (Breeze)
Ejecución de migraciones
Pruebas en navegador (http://127.0.0.1:8000/)

🖼️ 9. Resultado del laboratorio
![Resultado del lab de laravel](image.png)


⚠️ 10. Dificultades y soluciones
Problema	Solución
Error en migraciones	Verificar conexión en .env
Composer no funciona	Reinstalar Composer
Error de NPM	Ejecutar npm install nuevamente

📚 11. Referencias
https://laravel.com/docs
https://getcomposer.org
https://www.php.net

12. Información del estudiante

Este laboratorio ha sido desarrollado por el estudiante de la Universidad Tecnológica de Panamá:

Nombre: Abrahan Tuñon
Correo: abrahan.tunon@utp.ac.pa
Curso: Lic. Desarrollo y Gestión de Software
Instructor: Ing. Irina Fong


![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)