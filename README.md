# 🏅 RPA Challenge - Olympics Data Extractor

Este robot automatiza la extracción, procesamiento y enriquecimiento de datos históricos de los Juegos Olímpicos de Verano, demostrando capacidades avanzadas de integración Web y API.

## 📋 Descripción General

El proceso recorre múltiples ediciones de los Juegos Olímpicos en Wikipedia, identifica al país con mayor número de medallas de **Plata** en cada año, consulta información geográfica adicional vía API y genera un reporte consolidado.

Construido sobre el **Robotic Enterprise Framework (REFramework)** para garantizar robustez, reintentos automáticos y manejo de excepciones.

## ⚙️ Arquitectura de la Solución

La solución sigue el modelo **Dispatcher / Performer**:

### 1. Dispatcher (`CargarCola.xaml`)

* Se encarga de leer la configuración inicial (Rango de años).
* Carga cada año como un ítem de transacción en **UiPath Orchestrator Queue**.
* **Feature:** Utiliza la propiedad `Reference` (Año) para evitar duplicidad de transacciones.

### 2. Performer (REFramework)

Procesa cada año de la cola paso a paso:

1. **Web Scraping:** Navega a Wikipedia y extrae la tabla de medallas.
    * *Técnica:* Selectores dinámicos con Wildcards y atributos `innertext` para resistir cambios en el DOM de Wikipedia entre años (1896-2024).
2. **Lógica de Negocio:**
    * Limpia datos numéricos.
    * Ordena la tabla y filtra para encontrar el "Ganador de Plata".
3. **Integración API (REST):**
    * Consulta la API pública **RestCountries** para obtener la `Subregion` del país ganador.
    * Maneja códigos de estado HTTP (200 vs 404) y codificación de URLs (`Uri.EscapeDataString`).
4. **Generación de Reporte:**
    * Acumula los resultados en memoria (DataTable Global) para maximizar velocidad.
    * Genera un archivo `.csv` final al concluir todas las transacciones.

## 🛠️ Tecnologías Clave

* **UiPath Studio** (Windows - Modern Design Experience).
* **REFramework** (Transaction Based).
* **HTTP Request** & JSON Parsing.
* **Data Manipulation** (LINQ & DataTable).
* **Source Control** (Git).

## 🚀 Cómo Ejecutar

1. **Config.xlsx:** Revisa el archivo en `Data\Config.xlsx`. Asegúrate de que el campo `OrchestratorQueueName` coincida con tu cola en la nube.
2. **Orchestrator:** Crea una cola llamada `OlympicsQueue` (o actualiza el Config).
3. **Carpetas:** Asegúrate de que exista la ruta `Data\Output` para el reporte final.
4. **Dispatcher:** Ejecuta primero `CargarCola.xaml` para poblar las transacciones (Años).
5. **Performer:** Ejecuta `Main.xaml`.
6. **Resultados:** Revisa el resultado en `Data\Output\Reporte_Olimpiadas.csv`.

---
*Desarrollado como parte de un desafío técnico RPA.*
