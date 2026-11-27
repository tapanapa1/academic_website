---
layout: page
title: Proyectos
permalink: /projects/
description: ""
nav: true
nav_order: 1
---

<style>

.post-header {
  display: none !important;
}

:root {
  --global-theme-color: #2563eb;
  --global-hover-color: #17365d;
}

html[data-theme="dark"] {
  --global-theme-color: #60a5fa;
  --global-hover-color: #93c5fd;
}

.jfp-container {
  --jfp-heading: #17365d;
  --jfp-text: #334155;
  --jfp-card: #ffffff;
  --jfp-soft: #f1f5f9;
  --jfp-border: #e2e8f0;
  font-family: Arial, Helvetica, sans-serif;
  line-height: 1.7;
}

html[data-theme="dark"] .jfp-container {
  --jfp-heading: #bfdbfe;
  --jfp-text: #cbd5e1;
  --jfp-card: #1e293b;
  --jfp-soft: #1e293b;
  --jfp-border: #334155;
}

/* ENCABEZADO PRINCIPAL */

.jfp-hero {
  background: linear-gradient(135deg, #10243e, #17365d);
  border-radius: 16px;
  padding: 35px;
  margin-bottom: 30px;
  color: #ffffff;
}

.jfp-eyebrow {
  color: #93c5fd;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 12px;
}

.jfp-hero h1 {
  color: #ffffff !important;
  font-size: clamp(26px, 4vw, 36px);
  font-weight: 700;
  margin: 0 0 14px;
}

.jfp-hero p {
  color: #dbeafe;
  font-size: 15px;
  margin: 0;
}

/* DISTRIBUCION DE PROYECTOS */

.jfp-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
  margin-bottom: 40px;
}

/* TARJETAS */

.jfp-card {
  background: var(--jfp-card);
  border: 1px solid var(--jfp-border);
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  position: relative;
  transition: transform 0.25s, box-shadow 0.25s;
}

.jfp-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.12);
  border-color: #2563eb;
}

/* PORTADAS */

.jfp-cover {
  height: 220px;
  background: #10243e;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.jfp-cover img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

/* CONTENIDO */

.jfp-body {
  padding: 20px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.jfp-number {
  color: var(--global-theme-color);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.5px;
  margin-bottom: 8px;
}

.jfp-card h2 {
  color: var(--jfp-heading);
  font-size: 20px;
  font-weight: 700;
  line-height: 1.4;
  margin: 0 0 10px;
}

.jfp-card h2 a {
  color: inherit;
  text-decoration: none;
}

.jfp-category {
  color: var(--global-theme-color);
  font-size: 12px;
  font-weight: 600;
  margin-bottom: 12px;
}

.jfp-description {
  color: var(--jfp-text);
  font-size: 14px;
  margin-bottom: 18px;
}

/* ETIQUETAS TECNOLOGICAS */

.jfp-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: auto;
  padding-top: 12px;
  border-top: 1px solid var(--jfp-border);
}

.jfp-tag {
  background: var(--jfp-soft);
  border: 1px solid var(--jfp-border);
  color: var(--jfp-text);
  font-size: 11px;
  padding: 4px 9px;
  border-radius: 5px;
}

/* ESTADO DEL PROYECTO */

.jfp-status {
  display: inline-block;
  align-self: flex-start;
  margin-top: 16px;
  background: #dbeafe;
  color: #1e40af;
  font-size: 11px;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 5px;
}

/* BOTONES DE NAVEGACION */

.jfp-button {
  display: block;
  background: #2563eb;
  color: #ffffff !important;
  padding: 12px;
  margin-top: 16px;
  border-radius: 7px;
  text-align: center;
  font-size: 13px;
  font-weight: 600;
  text-decoration: none !important;
}

.jfp-button:hover {
  background: #1d4ed8;
}

/* PERMITIR CLIC EN TODA LA TARJETA */

.jfp-button::after {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 1;
}

.jfp-card a:focus-visible {
  outline: 3px solid #60a5fa;
  outline-offset: -3px;
}

/* ADAPTACION A TABLETAS Y CELULARES */

@media (max-width: 850px) {

  .jfp-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

}

@media (max-width: 600px) {

  .jfp-grid {
    grid-template-columns: 1fr;
  }

  .jfp-hero {
    padding: 25px;
  }

  .jfp-cover {
    height: 240px;
  }

}

</style>

<div class="jfp-container" markdown="0">

  <!-- ENCABEZADO PRINCIPAL -->

  <section class="jfp-hero">

    <div class="jfp-eyebrow">
      PORTAFOLIO DE INGENIERÍA
    </div>

    <h1>Proyectos de ingeniería</h1>

    <p>
      Selección de proyectos académicos y experimentales
      en electrónica de potencia, sistemas embebidos,
      diseño digital y control automático.
    </p>

  </section>

  <div class="jfp-grid">

    <!-- PROYECTO 01: BOOST -->

    <article class="jfp-card">

      <a class="jfp-cover"
         href="{{ '/projects/boost-75w/' | relative_url }}"
         style="background:#ffffff;">

        <img
          src="{{ '/assets/img/boost_3d.png' | relative_url }}"
          alt="Convertidor Boost de 75 W">

      </a>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 01</div>

        <h2>
          <a href="{{ '/projects/boost-75w/' | relative_url }}">
            Convertidor DC-DC Boost de 75 W
          </a>
        </h2>

        <div class="jfp-category">
          Electrónica de potencia
        </div>

        <p class="jfp-description">
          Diseño e implementación de un convertidor
          elevador de 12 V a 36 V con control PI
          en cascada, regulación digital de tensión
          y corriente mediante ESP32.
        </p>

        <div class="jfp-tags">

          <span class="jfp-tag">ESP32</span>
          <span class="jfp-tag">MATLAB</span>
          <span class="jfp-tag">PSIM</span>
          <span class="jfp-tag">Control PI</span>
          <span class="jfp-tag">PCB</span>

        </div>

        <span class="jfp-status">
          Prototipo implementado
        </span>

        <a class="jfp-button"
           href="{{ '/projects/boost-75w/' | relative_url }}">
          Ver proyecto completo →
        </a>

      </div>

    </article>

    <!-- PROYECTO 02: FPGA -->

    <article class="jfp-card">

      <a class="jfp-cover"
         href="{{ '/projects/fpga-concentrese/' | relative_url }}">

        <img
          src="{{ '/assets/img/fpga_memorizacion.jpg' | relative_url }}"
          alt="Juego de memoria en FPGA">

      </a>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 02</div>

        <h2>
          <a href="{{ '/projects/fpga-concentrese/' | relative_url }}">
            Juego de memoria en FPGA
          </a>
        </h2>

        <div class="jfp-category">
          Diseño digital
        </div>

        <p class="jfp-description">
          Desarrollo de un juego interactivo de memoria
          mediante FPGA, salida VGA, máquinas de estados,
          temporizadores y generación pseudoaleatoria
          de parejas mediante LFSR.
        </p>

        <div class="jfp-tags">

          <span class="jfp-tag">VHDL</span>
          <span class="jfp-tag">Vivado</span>
          <span class="jfp-tag">VGA</span>
          <span class="jfp-tag">FSM</span>
          <span class="jfp-tag">LFSR</span>

        </div>

        <span class="jfp-status">
          Implementado
        </span>

        <a class="jfp-button"
           href="{{ '/projects/fpga-concentrese/' | relative_url }}">
          Ver proyecto completo →
        </a>

      </div>

    </article>

    <!-- PROYECTO 03: LEVITACION NEUMATICA -->

    <article class="jfp-card">

      <a class="jfp-cover"
         href="{{ '/projects/levitacion-neumatica/' | relative_url }}">

        <img
          src="{{ '/assets/img/levitacion_montaje.jpg' | relative_url }}"
          alt="Montaje del sistema de levitación neumática">

      </a>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 03</div>

        <h2>
          <a href="{{ '/projects/levitacion-neumatica/' | relative_url }}">
            Sistema de levitación neumática
          </a>
        </h2>

        <div class="jfp-category">
          Control automático
        </div>

        <p class="jfp-description">
          Identificación experimental, modelado matemático
          y control PID con prealimentación para regular
          la posición de una esfera mediante flujo de aire.
        </p>

        <div class="jfp-tags">

          <span class="jfp-tag">Arduino</span>
          <span class="jfp-tag">MATLAB</span>
          <span class="jfp-tag">PID</span>
          <span class="jfp-tag">VL53L0X</span>
          <span class="jfp-tag">Feedforward</span>

        </div>

        <span class="jfp-status">
          Proyecto experimental
        </span>

        <a class="jfp-button"
           href="{{ '/projects/levitacion-neumatica/' | relative_url }}">
          Ver proyecto completo →
        </a>

      </div>

    </article>

  </div>

</div>
