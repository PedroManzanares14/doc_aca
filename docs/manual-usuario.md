# Manual de Usuario

El uso de **TOPAC IFC Estimator** está diseñado para ser intuitivo y potente a la vez, tanto para administradores que regulan los precios como para los ingenieros y arquitectos que extraen las mediciones.

## 1. Dashboard de Precios (Administración)
Este panel se utiliza para configurar los precios de los materiales según el país de Centroamérica donde se desarrollará el proyecto.

- **Acceso:** Haz clic en el botón `Administrar Precios` desde el panel principal.
- **Agregar Precio:** Llena los campos "País", "Material", "Precio" y haz clic en `Guardar Precio`. Si el material ya existe en esa región, su valor se **actualizará** automáticamente.
- **Eliminar Registro:** Busca el registro en la tabla inferior y presiona el ícono rojo del basurero para eliminarlo.

## 2. Visor y Calculador IFC
Esta es la herramienta principal que procesa el modelo 3D.

### 2.1 Carga del Modelo
1. Presiona el botón `<i class="fa-solid fa-cloud-arrow-up"></i> Seleccionar IFC`.
2. Sube un archivo estándar válido (`.ifc`), como `school_str.ifc`.
3. El sistema procesará las geometrías y centrará la cámara automáticamente en el edificio.

### 2.2 Estimación y Desglose
Una vez cargado el modelo:
1. Elige una **Región / País** del menú desplegable.
2. Presiona **Calcular Costos**. La aplicación computará cuántos elementos hay (muros, vigas, losas) y buscará los precios de cada material asociado (bloque, cemento, acero).
3. Podrás ver el **Costo Estimado Total** en el panel lateral izquierdo.
4. Para ver cómo se calculó ese valor, presiona el botón **Elementos Extraídos**.
   - Se abrirá una ventana emergente ("modal") superpuesta que desglosará cuántos materiales compuestos requirió cada pared y su costo exacto con 2 decimales de precisión.
   - Si haces clic sobre alguna de las filas (por ejemplo en `IFCWALL`), el **Visor 3D resaltará en color verde brillante** todos los muros del modelo, para que compruebes visualmente qué estás presupuestando.

## 3. Exportación de Presupuestos
Puedes llevarte los resultados para presentarlos en reuniones o insertarlos en Excel.
- **Descargar PDF:** Genera un documento estilizado y formal (vectorial, sin borrosidad) con el desglose exacto de los materiales.
- **Descargar CSV:** Exporta los datos estructurados en celdas para importarlo a Google Sheets o Microsoft Excel. Se exporta con codificación `UTF-8 BOM` para asegurar que las tildes y símbolos como `m³` no se deformen en Excel.
