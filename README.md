<div align="center">
  <img src="assets/banner-control-loop.svg" alt="Germán Ricco — Control Systems & Robotics" width="960" />
</div>

<br/>

## 📁 Sobre mí

<div align="center">

![Mecatrónica](https://img.shields.io/badge/Mecatr%C3%B3nica-UNCuyo-1f6feb?style=flat-square)
![Control](https://img.shields.io/badge/Control-Automatizaci%C3%B3n-1f6feb?style=flat-square)
![IoT](https://img.shields.io/badge/IoT-Industria_4.0-1f6feb?style=flat-square)
![Simulink](https://img.shields.io/badge/Simulink-Modelado_de_Sistemas-1f6feb?style=flat-square)
![Robótica](https://img.shields.io/badge/Rob%C3%B3tica-Computer_Vision-2ea043?style=flat-square)
![ML](https://img.shields.io/badge/Machine_Learning-Path_Planning-2ea043?style=flat-square)
![Data Annotation](https://img.shields.io/badge/Data_Annotation-IA-2ea043?style=flat-square)

</div>

```
sobre-mi/
├── fundamentos/
│   ├── mecatronica.md            → Último año, Ingeniería en Mecatrónica — Universidad Nacional de Cuyo
│   ├── lenguajes.md              → Python, C, C++, MATLAB — la lógica importa más que la sintaxis
│   ├── simulink.md               → Modelado de sistemas dinámicos y simulaciones realistas antes del hardware
│   └── arquitectura.md           → POO: capas de abstracción entre el hardware y la experiencia de usuario
├── areas-de-interes/
│   ├── control-y-electronica.md  → Sistemas realimentados, anti-aliasing, electrónica de control
│   ├── robotica-y-vision.md      → Path planning, computer vision, ML/DL — forward y backpropagation
│   ├── cinematica-y-dinamica.md  → Cinemática de robots consolidada; profundizando en dinámica
│   └── iot-y-redes.md            → IoT, Industria 4.0, redes de comunicación — foco de crecimiento actual
├── trabajo-actual/
│   └── data-annotation.md        → Data annotation para entrenamiento de modelos de IA
├── ahora-mismo/
│   ├── brazo-teleoperado.md 🔒   → Control por teleoperación de un brazo robótico didáctico
│   ├── primer-producto.md 🔒     → De proyectos académicos a un producto real: primera vez con ML, CV y path-planning
│   ├── control-discreto.md       → Aprendiendo
│   └── realidad-virtual.md       → Aprendiendo
└── vision/
    └── solarpunk.md              → Robótica + energías verdes al servicio de soluciones reales.
```

<p align="center"><sub>🇦🇷 Español (nativo) · 🇺🇸 English (professional working proficiency)</sub></p>

<br/>

## 📦 Proyectos destacados

### [project-pmsm-ac-drive-control](https://github.com/germanricco/project-pmsm-ac-drive-control)

![MATLAB](https://img.shields.io/badge/MATLAB-1f6feb?style=flat-square) ![Simulink](https://img.shields.io/badge/Simulink-1f6feb?style=flat-square) ![Control en cascada](https://img.shields.io/badge/Control_en_cascada-1f6feb?style=flat-square) &nbsp;·&nbsp; ✅ Documentación completa

Modelado dinámico y diseño de una arquitectura de control en cascada (FOC + PID + observador de estado) para el posicionamiento de una carga mecánica accionada por un motor síncrono de imanes permanentes (PMSM). Validado íntegramente por simulación en MATLAB/Simulink, con informe técnico cubriendo modelado, análisis de estabilidad/observabilidad/controlabilidad y una campaña de simulación progresiva (seguimiento, rechazo de perturbaciones, robustez paramétrica, no idealidades, comportamiento térmico e implementación discreta).

### [multimodal-industrial-parts-classifier](https://github.com/germanricco/multimodal-industrial-parts-classifier)

![Python](https://img.shields.io/badge/Python-1f6feb?style=flat-square) ![KMeans](https://img.shields.io/badge/KMeans-2ea043?style=flat-square) ![KNN](https://img.shields.io/badge/KNN-2ea043?style=flat-square) ![Bayesiano](https://img.shields.io/badge/Estimador_Bayesiano-2ea043?style=flat-square) &nbsp;·&nbsp; 🚧 Documentación en progreso

Clasificador multimodal de piezas industriales (tuerca, tornillo, arandela, clavo): KMeans sobre imágenes para visión por computadora y KNN sobre audio para reconocimiento por sonido. A partir de una muestra reducida (10 piezas) y una base de datos con la composición esperada de lotes de 100 unidades, un estimador bayesiano infiere de qué lote es más probable que provenga la muestra.

### [Nodus](https://github.com/germanricco/Nodus)

![Python](https://img.shields.io/badge/Python-1f6feb?style=flat-square) ![PySide6](https://img.shields.io/badge/PySide6_(Qt)-1f6feb?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-1f6feb?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-2ea043?style=flat-square) &nbsp;·&nbsp; 🚀 [Release disponible](https://github.com/germanricco/Nodus/releases/latest) para Windows y Linux

App de escritorio de finanzas personales, local-first: sin nube, sin cuentas y con todos los datos en un único archivo del usuario. Pensada para quienes manejan pesos y dólares a la vez (cuentas multimoneda, tipo de cambio real en cada compra, patrimonio en cualquiera de las dos monedas). Es mi proyecto de software de punta a punta: arquitectura en capas, base de datos con migraciones, tests, empaquetado e instaladores, interfaz bilingüe y accesible por teclado.
