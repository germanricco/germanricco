<div align="center">
  <img src="assets/banner-control-loop.svg" alt="Germán Ricco — Control Systems & Robotics" width="960" />
</div>

<br/>

## 📁 About me

**Final-year Mechatronics Engineering student who models, controls and simulates electromechanical systems, and builds the software that brings them to life.**

```python
class GermanRicco(MechatronicsEngineer):
    based_in  = "Mendoza, AR · UNCuyo, final year"
    toolbox   = ["MATLAB/Simulink", "Python", "C/C++"]
    builds    = ["control systems", "robots",
                 "the software around them"]
    motto     = "simulate before you solder"
    day_job   = "data annotation for AI training"
    now       = ["teleoperated robot arm",
                 "first product: ML + CV + path planning"]
    learning  = ["discrete control", "IoT & Industry 4.0", "virtual reality"]
    vision    = "solarpunk: robotics + green energy"
    speaks    = {"es": "native", "en": "professional"}
```

<sub>🇦🇷 Estudiante de último año de Ingeniería Mecatrónica (UNCuyo): modelo, controlo y simulo sistemas electromecánicos, y construyo el software que los pone en marcha.</sub>

<br/>

## 📦 Featured projects

### [project-pmsm-ac-drive-control](https://github.com/germanricco/project-pmsm-ac-drive-control)

![MATLAB](https://img.shields.io/badge/MATLAB-1f6feb?style=flat-square) ![Simulink](https://img.shields.io/badge/Simulink-1f6feb?style=flat-square) ![Cascade control](https://img.shields.io/badge/Cascade_control-1f6feb?style=flat-square) &nbsp;·&nbsp; ✅ Fully documented

Dynamic modeling and design of a cascade control architecture (FOC + PID + state observer) to position a mechanical load driven by a permanent magnet synchronous motor (PMSM). Fully validated in MATLAB/Simulink, with a technical report covering modeling, stability/observability/controllability analysis and a progressive simulation campaign: reference tracking, disturbance rejection, parametric robustness, non-idealities, thermal behavior and discrete-time implementation.

### [multimodal-industrial-parts-classifier](https://github.com/germanricco/multimodal-industrial-parts-classifier)

![Python](https://img.shields.io/badge/Python-1f6feb?style=flat-square) ![KMeans](https://img.shields.io/badge/KMeans-2ea043?style=flat-square) ![KNN](https://img.shields.io/badge/KNN-2ea043?style=flat-square) ![Bayesian estimator](https://img.shields.io/badge/Bayesian_estimator-2ea043?style=flat-square) &nbsp;·&nbsp; 🚧 Docs in progress

Multimodal classifier for industrial parts (nut, bolt, washer, nail): KMeans on images for computer vision and KNN on audio for voice commands. From a small sample of 10 parts and a database with the expected composition of 100-unit batches, a Bayesian estimator infers which batch the sample most likely comes from.

### [Nodus](https://github.com/germanricco/Nodus)

![Python](https://img.shields.io/badge/Python-1f6feb?style=flat-square) ![PySide6](https://img.shields.io/badge/PySide6_(Qt)-1f6feb?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-1f6feb?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-2ea043?style=flat-square) &nbsp;·&nbsp; 🚀 [Release available](https://github.com/germanricco/Nodus/releases/latest) for Windows and Linux

Local-first personal finance desktop app: no cloud, no accounts, and all data in a single file the user owns. Built for people who handle pesos and US dollars at the same time (multi-currency accounts, the real exchange rate on every purchase, net worth in either currency). My end-to-end software project: layered architecture, database with migrations, tests, packaging and installers, and a bilingual, keyboard-accessible interface.
