# Manual Técnico y de Reproducibilidad

Este documento está dirigido a desarrolladores, profesores e ingenieros de software que deseen compilar, modificar o reproducir el ecosistema **TOPAC**.

## 1. Configuración de Desarrollo y Requisitos
Para levantar el proyecto de forma local, el entorno debe cumplir con las siguientes herramientas:

- **Node.js:** v18 o superior.
- **Yarn:** v3 (Berry) - Gestor de paquetes usado en el monorepo.
- **PostgreSQL:** v14 o superior.
- **Python y Pip:** Para correr la documentación de `mkdocs` (opcional si solo se prueba el frontend).

### Archivo de Entorno (`.env`)
En la raíz del proyecto debe existir un archivo `.env` para la API con el siguiente esquema:
```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=tu_contrasena_de_postgres
DB_NAME=top_aca_db
PORT=4000
```

### Script SQL para la Base de Datos
Antes de arrancar la API, asegúrate de crear la tabla y restricciones de unicidad en Postgres:
```sql
CREATE TABLE IF NOT EXISTS prices (
  id SERIAL PRIMARY KEY,
  region VARCHAR(100) NOT NULL,
  material_type VARCHAR(100) NOT NULL,
  unit_cost NUMERIC(12, 2) NOT NULL,
  currency VARCHAR(10) DEFAULT 'USD',
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT unique_region_material UNIQUE (region, material_type)
);
```

## 2. Versiones de Librerías Principales
El ecosistema hace uso intensivo de dependencias modernas en el stack. Las versiones críticas que aseguran la compatibilidad son:

| Dependencia | Versión | Rol Principal |
| :--- | :--- | :--- |
| `three` | `^0.160.0` | Gráficos y renderizado 3D básico |
| `@thatopen/components` | `latest` | Core Engine para parseo de archivos BIM y fragmentos |
| `@thatopen/components-front` | `latest` | Highlighting, Outlines y efectos postproducción 3D |
| `vite` | `5.1.6` | Empaquetador extremadamente rápido de módulos ES |
| `express` | `^4.19.2` | Servidor backend de Node.js |
| `pg` | `^8.11.5` | Pooler y conector SASL SCRAM-SHA-256 hacia Postgres |
| `jspdf` | `^2.5.1` | Motor de generación de reportes vectoriales en PDF |

*(Puedes ver el listado completo consultando el archivo `package.json` en la raíz).*

## 3. Comandos de Reproducibilidad
Para ejecutar todo desde cero, debes correr estas instrucciones de consola en el orden indicado:

1. **Instalar dependencias:** `yarn install`
2. **Construir librerías de ThatOpen:** `yarn build-libraries`
3. **Levantar la API (Backend):** `yarn dev:api` (levantará en el puerto 4000)
4. **Levantar el Visualizador (Frontend):** En otra pestaña corre `yarn dev` y navega a la URL que entregue Vite (por lo general `localhost:5173`).
5. **Correr Pruebas Unitarias:** `yarn jest` o `npx jest topac.test.ts` (verifica la lógica matemática y de prioridades de precios).

## 4. API REST (Endpoints)
La interfaz Backend-Frontend se realiza a través de HTTP estándar exponiendo estas rutas en `/api/prices`:

| Método | Ruta | Body (JSON) | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/prices` | Ninguno | Retorna un Array con la matriz de precios completa |
| `POST` | `/api/prices` | `{ region, material_type, unit_cost, currency }` | Registra o actualiza (Upsert) el precio en base a un conflicto de región y material |
| `PUT` | `/api/prices/:id`| `{ region, material_type, unit_cost, currency }` | Modifica por ID |
| `DELETE`| `/api/prices/:id`| Ninguno | Elimina un registro |

## 5. Lógica de Estimación (Mapeo IFC a Costos)
El sistema extrae los modelos con `OBC.Classifier` y luego asocia multiplicadores teóricos de obra a familias de materiales.
La fórmula usada es:
`Costo Total Categoría = Sumatoria(CantidadElementos * MultiplicadorRequerimiento * PrecioUnitario)`

### Fallbacks Offline
El front está diseñado para obras remotas. Cuando el bloque Try/Catch detecta un fallo al consultar `/api/prices` (servidor apagado o sin internet), utiliza variables por defecto hardcodeadas en TypeScript (fallback) o lee una última caché validada almacenada en `localStorage` (Offline First Mode).
