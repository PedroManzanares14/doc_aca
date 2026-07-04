# Proyecto TOPAC: Sistema de Estimación de Costos IFC BIM

¡Bienvenido a la documentación oficial del módulo **TOPAC** (That Open Platform - BIM Cost Simulation)!

Este proyecto es una herramienta avanzada para el navegador web que permite extraer cantidades directamente de modelos **IFC (BIM 3D)** y calcular presupuestos consumiendo una **API REST** apoyada por una base de datos PostgreSQL.

## 📌 Objetivos del Sistema
- **Interacción BIM sin dependencias pesadas:** Permite subir archivos `.ifc` directamente en un visualizador 3D web avanzado.
- **Automatización de Presupuestos:** Extrae volumetrías y cantidades, y las relaciona automáticamente con un listado de materiales por región.
- **Transparencia y Exportación:** Detalla exactamente de qué materiales está compuesto cada elemento estructural y permite la descarga corporativa de reportes (CSV, PDF).

## Arquitectura General (Fase 1, 2 y 3)
La aplicación sigue una arquitectura SPA (Single Page Application) + REST API con soporte offline:

1. **Frontend:** Construido en Vite y TypeScript. Usa `@thatopen/components` para procesar archivos IFC usando WebAssembly y fragmentación inteligente.
2. **Backend (API):** Servidor Express que se conecta a PostgreSQL para servir los precios actualizados en Centroamérica.
3. **Respaldo Offline (Fallback):** Almacenamiento local mediante `localStorage` para garantizar el acceso en zonas de obra sin internet.

---

Para más detalles, visita el **[Manual de Usuario](manual-usuario.md)** para instrucciones de manejo, o el **[Manual Técnico](manual-tecnico.md)** para detalles de configuración, versionamiento y API.
