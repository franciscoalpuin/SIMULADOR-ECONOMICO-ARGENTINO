# Flujo circular del ingreso · Argentina

Simulador macroeconómico 3D interactivo diseñado para explorar y comprender cómo distintas decisiones microeconómicas, instrumentos de política económica y shocks externos repercuten sobre el funcionamiento integral de la economía argentina.

Inspirado en una adaptación del modelo clásico del **flujo circular de la renta**, el proyecto traslada la teoría a la estructura económica real del país, incorporando el **federalismo fiscal en tres niveles** (Nación, provincias, municipios y coparticipación) y la **economía informal** (empleo no registrado, evasión fiscal y dinámica del mercado cambiario paralelo) como variables endógenas que condicionan la recaudación, la actividad y el bienestar social.

## Características principales

* **Mapa bicontinental 3D en relieve:** visualización interactiva desarrollada con Three.js (con recuadro ampliado del AMBA, sector antártico e islas del Atlántico Sur según Ley 26.651), donde circulan flujos reales (bienes por rutas, ríos y puertos) y flujos monetarios, fiscales y de evasión.
* **14 actores económicos y puente micro–macro:** permite modificar variables de Gobierno nacional, ARCA, Provincias, Municipios, BCRA, Bancos y mercado de capitales, Agro, Energía y minería, Industria y PyMEs, Sindicatos, Familias, Resto del mundo, Economía informal y Política e instituciones. Conecta decisiones sectoriales y microeconómicas (productividad, márgenes, costos laborales, propensión a consumir) con el desempeño agregado.
* **Simulación dinámica a 6, 12 y 24 meses:** corre el modelo mes a mes y compara el punto de partida con el escenario proyectado en la identidad del PBI (`PBI = C + I + G + X − M`), inflación, reservas, tipo de cambio y brecha, recaudación por jurisdicción, balanza energética, empleo formal/informal y pobreza (representada sobre una muestra de 100 habitantes).
* **Escenarios y herramientas didácticas:**
  * 14 escenarios preconfigurados (ajuste fiscal, financiamiento monetario del déficit, sequía, devaluación, cepo, boom energético, rebaja del costo laboral, cambios en coparticipación, crisis externa, entre otros).
  * Gráficos interactivos de teoría económica (Oferta y Demanda Agregadas, Curva de Phillips, Curva de Laffer, mercado de fondos prestables y mercado de trabajo) y multiplicadores.
  * Debates de política económica con enfoques contrapuestos, laboratorio de oferta y demanda con elasticidades ajustables y modo estudio con ejercicios prácticos.
* **Datos calibrados y actualización en línea:** calibrado con estadísticas de INDEC, BCRA, IARAF, ENARGAS y organismos sectoriales, con opción de actualización directa desde las APIs de `datos.gob.ar` y el BCRA.

## Uso y ejecución

La aplicación está compilada en un **único archivo HTML autocontenido**, por lo que no requiere servidor, instalación de dependencias ni compilación previa:

1. Descargá el repositorio o el archivo `index.html`.
2. Abrilo directamente en cualquier navegador moderno (funciona de forma 100% *offline*; la conexión a internet solo se utiliza para el botón **Actualizar**).
3. **Controles de cámara 3D:** `W A S D` para desplazarse, `Q / E` para rotar, `R / F` para acercar o alejar (o mediante mouse/pantalla táctil).

## Alcance metodológico

Se trata de un **modelo macroeconómico didáctico y simplificado** orientado a ilustrar mecanismos de transmisión, direcciones de cambio y órdenes de magnitud. No constituye una herramienta de pronóstico econométrico. Todas las fuentes estadísticas, supuestos de elasticidad y variables sin dato oficial se encuentran documentados dentro del botón **Fuentes** de la aplicación.

## Créditos técnicos y licencia
<img width="1917" height="1078" alt="Captura de pantalla 2026-12-19 184412" src="https://github.com/user-attachments/assets/8ce132ee-9309-4d52-b538-39abe23047a0" />

* **Motor 3D:** Three.js (Licencia MIT).
* **Cartografía y relieve:** Natural Earth (dominio público) y NOAA ETOPO.
* **Activos 3D:** modelos institucionales e industriales propios en Blender y elementos complementarios de Kenney Starter Kits (Licencia MIT).
* **Marco conceptual y ejercicios:** basados en N. Gregory Mankiw (*Principios de Economía*) y prácticas de Economía y Medición Económica (FCE-UNLP).

Distribuido bajo licencia **MIT**.
