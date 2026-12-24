# Mahahual: uso de suelo, vialidad y vegetación

Tablero geoespacial interactivo de Mahahual, Quintana Roo, con información de INEGI y Sentinel-2.

## Contenido
- Aprovechamiento de suelo y vegetación (259.49 ha clasificadas)
- Estructura vial: longitud por tipo y sentido
- Manzanas y límite de la localidad
- Condición de vigor de la vegetación (NDVI, Sentinel-2)
- Filtro por sub-área (Norte, Centro, Sur)
- Tabla de atributos con búsqueda

## Uso
Abre `index.html` en un navegador. Requiere conexión a internet para cargar los mapas de fondo, las tipografías y las librerías.

En el mapa, las casillas encienden y apagan capas y los botones cambian el fondo. Un clic en una barra de las gráficas resalta esa cobertura o ese tipo de vialidad en el mapa. Un clic en un renglón de la tabla lleva al elemento.

## Publicación
Es un sitio estático de un solo archivo, sin paso de compilación.

- Vercel: importa el repositorio, deja *Framework Preset* en "Other" y los campos de *Build* vacíos.
- GitHub Pages: *Settings*, *Pages*, rama `main`, carpeta raíz.

## Tecnologías
HTML, JavaScript, Leaflet 1.9.4 y Chart.js 4.4.3. Tipografías Sofia Sans y Sofia Sans Condensed, de Google Fonts.

## Fuentes
- INEGI, Marco Geoestadístico: localidad, manzanas, ejes viales y cobertura de suelo y vegetación
- Copernicus Sentinel-2: imagen satelital e insumo del NDVI
- Mapas de fondo: Esri

## Nota metodológica
El NDVI que se muestra es la estadística preprocesada disponible en el visualizador. No es una recuperación radiométrica a partir de un ráster de punto flotante.

## Autor
Sergio Lemus Rincón, biólogo con especialidad en geoinformática. BioGeo.
