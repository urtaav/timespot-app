# 🕒 TimeSpot - Tipo Wallpaper

![Licencia](https://img.shields.io/badge/license-MIT-blue.svg)
![Estado](https://img.shields.io/badge/status-operativo-green.svg)
![Tech](https://img.shields.io/badge/tech-Vanilla_JS_--_Tailwind_CSS-orange.svg)

TimeSpot es una aplicación web minimalista diseñada para funcionar como un **reloj mundial de precisión** y un **wallpaper interactivo** (fondo de pantalla en vivo). El diseño está optimizado para su visualización en un segundo monitor o en una pestaña siempre abierta, con un enfoque en la estética limpia y la jerarquía de información.

El proyecto destaca por su funcionalidad de **Cortina de Tema Dinámico (Splitter)**, que permite al usuario alternar suavemente entre un tema **Gris Grafito (#3a3b3f)** y un tema **Oscuro Profundo** simplemente arrastrando un control deslizante vertical en tiempo real.

---

## 🌟 Características Principales

1.  **Reloj de Precisión Gigante:** El protagonista de la interfaz es un gran reloj digital que muestra la hora de tu zona local (ej. Mexico City, UTC-6) con una fuente extra-bold optimizada para lecturas de ancho fijo (`tnum`).
2.  **Panel de Datos de Zona:** El panel izquierdo muestra la ubicación, el offset GMT, la fecha completa en español y datos de amanecer/atardecer.
3.  **Cards de Referencia Operativa:** Incluye tres tarjetas pequeñas en la parte inferior para referencias rápidas de otras ciudades (Kyiv, Kyoto, Seattle), mostrando su hora (HH:MM), fecha y clima (simulado).
4.  **Cortina de Tema Dinámico (Splitter):** Un control deslizante vertical en el centro permite arrastrar y revelar el tema claro u oscuro en tiempo real, transformando toda la interfaz de forma suave y precisa mediante la técnica de `clip-path`.
5.  **Diseño Responsive Profundo:** La interfaz se adapta perfectamente a PC (Escritorio), Tablets (Vertical) y Móviles, ajustando el tamaño del reloj gigante proporcionalmente (`vw` units) y reordenando los paneles.
6.  **Look Wallpaper:** El diseño minimalista, los colores suaves (`#3a3b3f`) y la tipografía geométrica (Inter) hacen que la web sea perfecta para dejarse abierta de fondo.

---

## 🛠️ Tecnologías Utilizadas

Este proyecto se ha desarrollado utilizando tecnologías web *vanilla* para maximizar la compatibilidad y la facilidad de uso, sin necesidad de compiladores complejos.

* **HTML5:** Estructura semántica duplicada para soportar el efecto cortina.
* **CSS3 & Tailwind CSS:** Estilización y diseño responsive. Se usa la directiva de Tailwind para ancho fijo de números (`font-variant-numeric: tabular-nums`).
* **Vanilla JavaScript (ES6+):** Lógica del reloj de precisión, cálculo de offsets horarios y manejo del evento de arrastre (drag) para el Splitter.

---

## 📂 Estructura del Código

```text
/
├── readme.md                <- Este archivo.
└── index.html               <- Archivo único que contiene HTML, CSS (CDN) y JS.
```

## Screen shots
## #1
<img width="1345" height="624" alt="image" src="https://github.com/user-attachments/assets/73b9ab99-6d0a-4096-9c6a-7605efe72d36" />

## #2
<img width="1356" height="631" alt="image" src="https://github.com/user-attachments/assets/ffa59bc4-b542-477e-a914-bb2cd51c449d" />

## #3
<img width="1346" height="626" alt="image" src="https://github.com/user-attachments/assets/6fe41976-4272-42ff-a89c-bdc35e32af92" />

## #4
<img width="490" height="627" alt="image" src="https://github.com/user-attachments/assets/ed9b49ff-55e3-4ba6-a2d1-8e54a25e86a1" />
