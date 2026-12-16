# Gestión de Dispositivos de Bombeo (Vue 3 + Node.js)

Aplicación web full-stack para registrar y consultar dispositivos de un sistema de bombeo de agua (ubicación, estado, flujo, nivel de agua, presión y potencia). Proyecto académico de Programación Web (2025).

## Funcionalidades

- Registro e inicio de sesión de usuarios, con contraseñas hasheadas con **bcrypt**
- Listado de dispositivos, alta mediante formulario y eliminación con confirmación
- Rutas protegidas en el frontend con **Vue Router** (navigation guards) y estado de sesión en **Vuex**
- Consultas SQL **parametrizadas** (`?`) en todos los endpoints, para prevenir inyección SQL

## Arquitectura

```mermaid
flowchart LR
    A[SPA Vue 3 + Vite<br/>Bootstrap 5] -- HTTP/JSON con Axios --> B[API REST<br/>Node.js + Express]
    B -- mysql2, pool de conexiones --> C[(MySQL)]
```

| Carpeta | Contenido |
|---|---|
| `Dispositivos_js/` | Frontend: Vue 3, Vite, Vue Router, Vuex, Axios, Bootstrap 5 |
| `backend-nodejs/` | API REST: Express, mysql2, bcryptjs, CORS |

## Endpoints de la API

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/usuarios/register` | Registra un usuario (409 si el nombre de usuario ya existe) |
| POST | `/usuarios/login` | Valida credenciales |
| GET | `/dispositivos` | Lista los dispositivos |
| POST | `/dispositivos` | Crea un dispositivo |
| POST | `/dispositivos/delete` | Elimina un dispositivo por `id` |

## Cómo correrlo

Requisitos: Node.js 18+ y MySQL con una base `sistemas_bombeo` que tenga las tablas `usuarios` y `dispositivos`.

```bash
# API
cd backend-nodejs
cp .env.example .env      # configura las credenciales de tu MySQL
npm install
npm start                 # http://localhost:8080

# Frontend (en otra terminal)
cd Dispositivos_js
npm install
npm run dev               # http://localhost:5173
```

## Limitaciones conocidas y mejoras pendientes

Lo documento a propósito, porque la seguridad en aplicaciones web es mi área de enfoque:

- **La API no exige autenticación en `/dispositivos`.** La sesión solo se valida en el frontend (Vue Router), así que cualquiera que conozca la URL puede consultar la API directamente. Esto es *control de acceso roto* (OWASP A01). **Corrección planeada:** emitir un token (JWT) en el login y validarlo con un middleware de Express en cada ruta protegida.
- La eliminación usa `POST /dispositivos/delete`; lo idiomático en REST sería `DELETE /dispositivos/:id`.
- Falta validar los datos de entrada en el servidor (tipos y rangos de flujo, presión, etc.) y agregar pruebas automatizadas.

Mi proyecto principal, donde aplico estas prácticas de forma completa (autenticación con tokens, autorización por rol, pruebas y CI), es **SecureDesk**.
