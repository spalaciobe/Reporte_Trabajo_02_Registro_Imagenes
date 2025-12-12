# Trabajo 02: Registro y Fusión de Imágenes

## Descripción del Proyecto

Este proyecto implementa técnicas avanzadas de registro y fusión de imágenes utilizando algoritmos de visión por computador. El trabajo abarca desde la detección de características hasta la alineación geométrica mediante homografías, con validación rigurosa en datos sintéticos y reales.

## Objetivos

- Implementar y comparar algoritmos de detección de características (SIFT y ORB)
- Aplicar RANSAC para estimación robusta de homografías
- Realizar fusión de imágenes multi-vista
- Validar resultados con datos sintéticos controlados
- Medir métricas de precisión en escenas calibradas

## Metodología

### 1. Detección de Características

- **SIFT (Scale-Invariant Feature Transform)**: Detector robusto a cambios de escala y rotación
- **ORB (Oriented FAST and Rotated BRIEF)**: Alternativa eficiente y de código abierto

### 2. Correspondencia de Características

- Matching basado en descriptores
- Filtrado mediante ratio test de Lowe
- Validación cruzada de correspondencias

### 3. Estimación de Homografía

- Algoritmo RANSAC para eliminación de outliers
- Cálculo de matriz de transformación proyectiva 3x3
- Refinamiento iterativo de parámetros

### 4. Fusión de Imágenes

- Warping de imágenes mediante homografía estimada
- Blending para transiciones suaves
- Composición de panoramas multi-imagen

### 5. Validación

- Generación de datos sintéticos con transformaciones conocidas
- Cálculo de error de reproyección
- Medición de métricas en escenas calibradas

## Estructura del Proyecto

```
Reporte_Trabajo_02_Registro_Imagenes/
├── index.html              # Página principal del reporte
├── css/                    # Estilos y diseño
├── js/                     # Scripts y funcionalidades
├── images/                 # Imágenes de ejemplo y resultados
│   ├── slides/            # Imágenes para presentación
│   └── work/              # Resultados experimentales
├── font/                   # Fuentes tipográficas
└── README.md              # Este archivo
```

## Tecnologías Utilizadas

- **HTML5/CSS3**: Presentación y estructura del reporte
- **JavaScript**: Interactividad y visualización
- **Bootstrap**: Framework responsive
- **jQuery**: Manipulación DOM y animaciones
- **Font Awesome**: Iconografía
- **Owl Carousel**: Visualización de imágenes

## Visualización del Reporte

Para visualizar el reporte completo, abrir el archivo `index.html` en un navegador web moderno.

## Resultados Esperados

- Registro preciso de imágenes con diferentes transformaciones geométricas
- Panoramas y fusiones de alta calidad
- Métricas cuantitativas de rendimiento:
  - Error de reproyección (píxeles)
  - Tasa de inliers en RANSAC
  - Tiempo de procesamiento
  - Número de correspondencias correctas

## Referencias

- Lowe, D. G. (2004). "Distinctive Image Features from Scale-Invariant Keypoints"
- Rublee, E. et al. (2011). "ORB: An efficient alternative to SIFT or SURF"
- Fischler, M. A. & Bolles, R. C. (1981). "Random Sample Consensus: A Paradigm for Model Fitting"

## Autores

Maestría en Visión por Computador

## Licencia

Este proyecto es material académico para fines educativos.