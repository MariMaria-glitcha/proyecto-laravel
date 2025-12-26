# Proyecto Integral Laravel - Sistema de Gestión

Este proyecto incluye tres módulos funcionales independientes desarrollados con Laravel.

## 📋 Módulos Implementados

### 1. Gestión de Productos (CRUD Completo)
- ✅ Migración con campos: nombre, precio, stock, category_id
- ✅ Controlador ProductController con métodos: index, create, store, show, edit, update, destroy
- ✅ Vistas Blade para listado, creación, edición y visualización
- ✅ Rutas RESTful configuradas

### 2. Registro y Listado de Categorías
- ✅ Migración con campos: nombre, descripción
- ✅ Controlador CategoryController con métodos: index, store
- ✅ Vistas para registro y listado
- ✅ Relación con productos (opcional)

### 3. Gestión de Usuarios Internos
- ✅ Migración con campos: nombre, correo, rol
- ✅ Controlador UserAdminController con métodos: index, create, store
- ✅ Vistas Blade para formulario y listado
- ✅ Validaciones básicas implementadas

## 🚀 Instalación y Configuración

### Requisitos Previos
- PHP >= 8.1
- Composer
- XAMPP (MySQL)
- Node.js (opcional, para assets)

### Pasos de Instalación

1. **Configurar la Base de Datos en XAMPP:**
   - Asegúrate de que el servicio MySQL de XAMPP esté corriendo
   - Abre phpMyAdmin: http://localhost/phpmyadmin
   - Crea una nueva base de datos llamada: `desarrollo_laravel`
   - O ejecuta el script `database.sql` en phpMyAdmin

2. **Configurar el archivo .env:**
   - Abre el archivo `.env` en la raíz del proyecto
   - Configura las siguientes variables:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=desarrollo_laravel
   DB_USERNAME=root
   DB_PASSWORD=
   ```
   (Deja DB_PASSWORD vacío si no tienes contraseña configurada en MySQL)

3. **Ejecutar las Migraciones:**
   ```bash
   php artisan migrate
   ```

4. **Iniciar el Servidor:**
   ```bash
   php artisan serve
   ```

5. **Abrir en el Navegador:**
   - Visita: http://localhost:8000

## 📁 Estructura del Proyecto

```
app/
├── Http/Controllers/
│   ├── ProductController.php      # CRUD completo de productos
│   ├── CategoryController.php     # Gestión de categorías
│   └── UserAdminController.php    # Gestión de usuarios internos
├── Models/
│   ├── Product.php                # Modelo con relación a Category
│   ├── Category.php               # Modelo con relación a Products
│   └── UserAdmin.php              # Modelo de usuarios internos

database/migrations/
├── create_products_table.php      # Tabla productos
├── create_categories_table.php    # Tabla categorías
└── create_user_admins_table.php   # Tabla usuarios internos

resources/views/
├── layouts/
│   └── app.blade.php              # Layout principal
├── products/                      # Vistas de productos
├── categories/                    # Vistas de categorías
└── user_admins/                   # Vistas de usuarios internos

routes/
└── web.php                        # Rutas del proyecto
```

## 🎯 Funcionalidades

### Productos
- Listar todos los productos
- Crear nuevo producto
- Ver detalles de producto
- Editar producto existente
- Eliminar producto
- Asignar categoría a producto

### Categorías
- Listar todas las categorías
- Crear nueva categoría
- Ver cantidad de productos por categoría

### Usuarios Internos
- Listar todos los usuarios
- Crear nuevo usuario interno
- Validación de correo único
- Asignación de roles

## 🔗 Rutas Disponibles

- `/` - Página de inicio
- `/products` - Listado de productos
- `/products/create` - Crear producto
- `/products/{id}` - Ver producto
- `/products/{id}/edit` - Editar producto
- `/categories` - Listado y creación de categorías
- `/user-admins` - Listado de usuarios internos
- `/user-admins/create` - Crear usuario interno

## 🛠️ Tecnologías Utilizadas

- Laravel 10
- PHP 8.1+
- MySQL
- Bootstrap 5
- Bootstrap Icons

## 📝 Notas

- Las relaciones entre modelos están configuradas (Category ↔ Products)
- Las validaciones están implementadas en los controladores
- El diseño es responsive usando Bootstrap 5
- Todas las vistas incluyen mensajes de éxito/error

## 👨‍💻 Autor

Proyecto desarrollado como ejercicio integral de Laravel.
