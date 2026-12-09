PharmAudit ERP / QMS - Pharmor
1. Descripción General
PharmAudit es una aplicación web (SPA) desarrollada para la gestión de calidad (QMS) y metrología de Pharmor. Cumple con los lineamientos de FDA 21 CFR Part 11, EU GMP Annex 11 e ISPE GAMP 5. El sistema ha sido diseñado bajo una arquitectura relacional, priorizando la integridad de los datos (ALCOA+) y la seguridad a nivel de base de datos.

2. Arquitectura Tecnológica
Frontend: HTML5, TailwindCSS (vía CDN), JavaScript Vanilla. Desplegado en Vercel.

Backend & Base de Datos: Supabase (PostgreSQL) con API RESTful (PostgREST).

Autenticación (Auth): Login personalizado validado mediante función RPC (SECURITY DEFINER) y contraseñas encriptadas con SHA-256 (Web Crypto API). El frontend nunca descarga los hashes de las contraseñas.

Gestión de Roles (Backend-Driven): La traducción y normalización de roles se realiza en el backend (función RPC en PostgreSQL). El frontend recibe IDs estandarizados (rol_admin, rol_autor, etc.), eliminando la lógica de negocio en el cliente y evitando regresiones si se crean nuevos roles.

Seguridad (RLS): Row Level Security (RLS) activo en todas las tablas de Supabase. El rol anon solo tiene permitido SELECT, INSERT y UPDATE. Las operaciones DELETE y TRUNCATE están bloqueadas en toda la base de datos, y la tabla audit_trail es inmutable (solo INSERT).

3. Infraestructura y Despliegue
Repositorio: [Enlace al GitHub de Pharmor]

URL de Producción: https://pharmaudit-qms.vercel.app (pendiente dominio corporativo)

CI/CD: Vercel detecta automáticamente los cambios en la rama main y despliega.

Entorno Backend: Proyecto en Supabase transferido a la organización de Pharmor.

4. Módulos Implementados
Dashboard e Indicadores.

Gestión Documental (Versionado, Copias Controladas con QR).

Desviaciones & No Conformidades (Flujo de aprobación GxP).

Planes CAPA (Análisis de causa raíz, evaluación de efectividad y firma QA).

Metrología (Equipos, Calibraciones, Mantenimiento).

Tickets de Servicio.

Audit Trail Inalterable (ALCOA+) y Firma Electrónica (21 CFR Part 11).

5. Pasos para el Traspaso y Mantenimiento (Acciones de TI)
Clonar el repositorio en la organización de GitHub de Pharmor.

Transferir la propiedad del proyecto de Vercel y Supabase a la cuenta de Pharmor.

Configurar Backups automáticos diarios en Supabase (Plan Pro).

Configurar dominio personalizado en Vercel (qms.pharmor.com.co).

Ejecutar protocolo de validación (GAMP 5: IQ/OQ/PQ).

Mantenimiento de Roles: Si en el futuro la empresa requiere un nuevo rol (ej. "Director_Tecnico"), NO se debe modificar el código HTML. Se debe actualizar la función SQL autenticar_usuario_gxp en Supabase agregando el nuevo mapeo en la estructura CASE.
