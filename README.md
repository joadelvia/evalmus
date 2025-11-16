# **Evalmus — Plataforma de Evaluación de Proyectos Erasmus mediante Rúbricas**

Evalmus es una aplicación web diseñada para centralizar y facilitar la evaluación de proyectos Erasmus mediante el uso de rúbricas digitales.  
El sistema permite gestionar usuarios y roles, crear rúbricas personalizadas, asignar evaluadores a proyectos, registrar valoraciones y generar informes automáticos.

Este proyecto forma parte del **Trabajo Final del Máster en Desarrollo de Sitios y Aplicaciones Web (UOC)**.

---

## 📌 **Tabla de contenidos**

- [Descripción general](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#descripci%C3%B3n-general)
  
- [Características principales](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#caracter%C3%ADsticas-principales)
  
- [Tecnologías utilizadas](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#tecnolog%C3%ADas-utilizadas)
  
- [Arquitectura](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#arquitectura)
  
- [Capturas y prototipo](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#capturas-y-prototipo)
  
- [Instalación y configuración](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#instalaci%C3%B3n-y-configuraci%C3%B3n)
  
- [Despliegue](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#despliegue)
  
- [Estructura del proyecto](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#estructura-del-proyecto)
  
- [Roadmap](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#roadmap)
  
- [Licencia](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#licencia)
  
- [Autor](https://chatgpt.com/c/6919bdd6-d564-8328-b2a4-7878c28d82c9#autor)
  

---

## 📝 **Descripción general**

Evalmus nace con el objetivo de ofrecer una herramienta digital accesible, usable y segura para evaluar proyectos Erasmus mediante rúbricas estructuradas.

Sus principales objetivos son:

- Reducir la dispersión de métodos actuales (Excel, documentos sueltos, correos).
  
- Facilitar la gestión de evaluadores y proyectos.
  
- Establecer una evaluación objetiva, transparente y trazable.
  
- Automatizar la generación de informes (PDF/Excel).
  
- Permitir un flujo de trabajo ágil y multidispositivo (responsive, WCAG 2.1 AA).
  

---

## ⭐ **Características principales**

### 👤 **Gestión de usuarios y roles**

- Autenticación segura (Laravel Breeze).
  
- Roles: **administrador**, **coordinador**, **evaluador**.
  
- Permisos gestionados con **Spatie/Laravel-Permission**.
  

### 📊 **Rúbricas flexibles**

- Creación de rúbricas personalizadas.
  
- Criterios y subcriterios con ponderaciones.
  
- Escalas configurables (numéricas o cualitativas).
  

### 📁 **Gestión de proyectos**

- CRUD completo de proyectos Erasmus.
  
- Adjuntar documentos.
  
- Asignación de evaluadores múltiples.
  

### 📝 **Evaluación**

- Panel de evaluación dinámico y accesible.
  
- Guardado automático.
  
- Comentarios por criterio.
  
- Cierre y auditoría de evaluaciones.
  

### 📄 **Informes automáticos**

- PDF/Excel por proyecto.
  
- Cálculo de medias ponderadas entre evaluadores.
  
- Dashboard con métricas globales.
  

### ♿ **Accesibilidad y usabilidad**

- Diseño responsive (mobile-first).
  
- WCAG 2.1 AA.
  
- Navegación con teclado, contraste adecuado, ARIA, etc.
  

---

## 🧰 **Tecnologías utilizadas**

### Backend

- **Laravel 10**
  
- **FilamentPHP 3**
  
- **PHP 8+**
  
- **MySQL 8**
  
- **Spatie Permissions**
  

### Frontend

- **Filament + Blade / Livewire**
  
- **TailwindCSS**
  
- **Alpine.js**
  

### Herramientas

- Git / GitHub
  
- Railway o Render (deploy)
  
- Composer / NPM
  
- Figma (prototipo UI)
  

---

## 🏗️ **Arquitectura**

El proyecto sigue una arquitectura **MVC**, con:

- **UI**: FilamentPHP
  
- **Lógica de negocio**: Servicios y Actions
  
- **Persistencia**: Eloquent ORM
  
- **Patrones empleados**:
  
  - Resources (Filament)
    
  - Repository (según necesidad)
    
  - Actions para procesos críticos
    

---

## 🎨 **Capturas y prototipo**

El prototipo completo del proyecto está disponible aquí:

👉 **[https://jumbo-send-05125917.figma.site/](https://jumbo-send-05125917.figma.site/)**

Incluye navegación, flujos de evaluación y vistas principales.

---

## 🚀 **Instalación y configuración**

### 1️⃣ Clonar repositorio

```bash
git clone https://github.com/usuario/evalmus.git
cd evalmus
```

### 2️⃣ Instalar dependencias

```bash
composer install
npm install
npm run dev
```

### 3️⃣ Copiar variables de entorno

```bash
cp .env.example .env
php artisan key:generate
```

### 4️⃣ Configurar base de datos en `.env`

Ejemplo:

```
DB_DATABASE=evalmus
DB_USERNAME=root
DB_PASSWORD=
```

### 5️⃣ Ejecutar migraciones y seeders

```bash
php artisan migrate --seed
```

Esto crea:

- Roles base
  
- Usuario administrador inicial
  

### 6️⃣ Acceso

- URL: [http://localhost:8000](http://localhost:8000/)
  
- Usuario admin (por defecto):  
  **[admin@evalmus.test](mailto:admin@evalmus.test)** / **password**
  

---

## ☁️ **Despliegue**

Despliegue recomendado en **Railway** o **Render**.

Pasos generales:

1. Conectar GitHub al servicio.
  
2. Configurar variables de entorno (`APP_KEY`, DB, etc.).
  
3. Migraciones automáticas.
  
4. Configurar storage:
  
  ```
  php artisan storage:link
  ```
  
5. Crear usuario admin:
  
  ```
  php artisan make:filament-user
  ```
  

---

## 📚 **Estructura del proyecto**

```
app/
 ├── Models/
 ├── Http/
 ├── Filament/
 ├── Services/
 ├── Actions/
database/
 ├── migrations/
 ├── seeders/
resources/
 ├── views/
 ├── filament/
public/
routes/
 ├── web.php
 ├── api.php
```

---

## 🛣️ **Roadmap**

### ✔ Fase 1 — Configuración

- Proyecto Laravel
  
- Breeze + Filament
  
- Roles y permisos
  

### ✔ Fase 2 — Base funcional

- CRUD de rúbricas
  
- CRUD de criterios
  
- CRUD de proyectos
  

### 🚧 Fase 3 — Evaluación

- Asignación de evaluadores
  
- Formulario de evaluación
  
- Auto-save
  

### 🚧 Fase 4 — Informes

- Media entre evaluadores
  
- PDF / Excel
  
- Dashboard
  

### 🚧 Fase 5 — Accesibilidad y responsive

- Ajustes WCAG 2.1 AA
  
- Testing en móvil
  

### 🚧 Fase 6 — Despliegue final

- Versión beta pública
  
- Documentación final del TFM
  

---

## 📄 **Licencia**

Este proyecto está bajo licencia  
**Creative Commons Reconocimiento-NoComercial-SinObraDerivada 3.0 España (CC BY-NC-ND 3.0 ES)**.

---

## 👤 **Autor**

**Joaquín Delhom Viana**  
Máster Universitario en Desarrollo de Sitios y Aplicaciones Web — UOC
