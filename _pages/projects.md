---
layout: page
title: Proyectos
permalink: /projects/
description: ""
nav: true
nav_order: 1
---

<style>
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

/* ENCABEZADO */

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

/* CUADRICULA DE PROYECTOS */

.jfp-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  margin-bottom: 40px;
}

.jfp-card {
  background: var(--jfp-card);
  border: 1px solid var(--jfp-border);
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: transform 0.25s, box-shadow 0.25s;
}

.jfp-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.12);
}

/* PORTADA DE CADA PROYECTO */

.jfp-cover {
  height: 160px;
  background: linear-gradient(135deg, #10243e, #245388);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.jfp-cover span {
  color: #bfdbfe;
  font-size: 36px;
  font-weight: 700;
  letter-spacing: 4px;
}

.jfp-cover img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* CONTENIDO DE LAS TARJETAS */

.jfp-body {
  padding: 22px;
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
  font-size: 21px;
  font-weight: 700;
  line-height: 1.4;
  margin: 0 0 10px;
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
  padding: 4px 10px;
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

.jfp-development {
  background: #fef3c7;
  color: #92400e;
}

/* DISENO PARA CELULARES */

@media (max-width: 650px) {
  .jfp-grid {
    grid-template-columns: 1fr;
  }

  .jfp-hero {
    padding: 25px;
  }

  .jfp-cover {
    height: 140px;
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
      Diseño, modelado matemático, simulación,
      implementación y validación de soluciones
      tecnológicas en electrónica, telecomunicaciones,
      sistemas embebidos y control automático.
    </p>

  </section>

  <div class="jfp-grid">

    <!-- PROYECTO 01 -->

    <article class="jfp-card">

     <a class="jfp-cover"
   href="{{ '/projects/boost-75w/' | relative_url }}"
   style="background: #ffffff;">

  <img
    src="{{ '/assets/img/boost_3d.png' | relative_url }}"
    alt="Convertidor Boost 75 W"
    style="object-fit: contain;">

</a>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 01</div>

      <h2>
  <a href="{{ '/projects/boost-75w/' | relative_url }}"
     style="color: inherit; text-decoration: none;">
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

<a href="{{ '/projects/boost-75w/' | relative_url }}"
   style="display: block;
          background: #2563eb;
          color: #ffffff !important;
          padding: 12px;
          margin-top: 15px;
          border-radius: 7px;
          text-align: center;
          font-weight: 600;
          text-decoration: none;">
  Ver proyecto completo →
</a>

      </div>

    </article>

    <!-- PROYECTO 02 -->

<article class="jfp-card">

  <a class="jfp-cover"
     href="{{ '/projects/fpga-concentrese/' | relative_url }}"
     style="background: #10243e;">

    <img
      src="{{ '/assets/img/fpga_memorizacion.jpg' | relative_url }}"
      alt="Juego de memoria en FPGA"
      style="object-fit: contain;">

  </a>

  <div class="jfp-body">

    <div class="jfp-number">PROYECTO 02</div>

    <h2>
      <a href="{{ '/projects/fpga-concentrese/' | relative_url }}"
         style="color: inherit; text-decoration: none;">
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

    <a href="{{ '/projects/fpga-concentrese/' | relative_url }}"
       style="display: block;
              background: #2563eb;
              color: #ffffff !important;
              padding: 12px;
              margin-top: 15px;
              border-radius: 7px;
              text-align: center;
              font-weight: 600;
              text-decoration: none;">

      Ver proyecto completo →

    </a>

  </div>

</article>

    <!-- PROYECTO 03 -->

    <article class="jfp-card">

      <div class="jfp-cover">
        <span>PID</span>
      </div>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 03</div>

        <h2>Sistema de levitación neumática</h2>

        <div class="jfp-category">
          Control automático
        </div>

        <p class="jfp-description">
          Identificación y control de un sistema
          dinámico de levitación de una esfera
          mediante flujo de aire, medición de
          posición y controladores PI y PID.
        </p>

        <div class="jfp-tags">
          <span class="jfp-tag">Arduino</span>
          <span class="jfp-tag">MATLAB</span>
          <span class="jfp-tag">PID</span>
          <span class="jfp-tag">VL53L0X</span>
        </div>

        <span class="jfp-status">
          Proyecto experimental
        </span>

      </div>

    </article>

    <!-- PROYECTO 04 -->

    <article class="jfp-card">

      <div class="jfp-cover">
        <span>FTTH</span>
      </div>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 04</div>

        <h2>Infraestructura de fibra óptica</h2>

        <div class="jfp-category">
          Telecomunicaciones
        </div>

        <p class="jfp-description">
          Diagnóstico, recuperación y documentación
          de infraestructura de fibra óptica
          en un entorno institucional, aplicando
          conocimientos de redes y experiencia
          técnica de campo.
        </p>

        <div class="jfp-tags">
          <span class="jfp-tag">Fibra óptica</span>
          <span class="jfp-tag">Redes</span>
          <span class="jfp-tag">Infraestructura</span>
        </div>

        <span class="jfp-status">
          En documentación
        </span>

      </div>

    </article>

    <!-- PROYECTO 05 -->

    <article class="jfp-card">

      <div class="jfp-cover">
        <span>B &amp; B</span>
      </div>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 05</div>

        <h2>Sistema barra-bola</h2>

        <div class="jfp-category">
          Control automático
        </div>

        <p class="jfp-description">
          Desarrollo de un sistema experimental
          para estudiar el control de posición
          de una esfera sobre una barra,
          utilizando sensores y un servomotor.
        </p>

        <div class="jfp-tags">
          <span class="jfp-tag">Control</span>
          <span class="jfp-tag">Sensores</span>
          <span class="jfp-tag">Servomotor</span>
          <span class="jfp-tag">VL53L0X</span>
        </div>

        <span class="jfp-status">
          Proyecto experimental
        </span>

      </div>

    </article>

    <!-- PROYECTO 06 -->

    <article class="jfp-card">

      <div class="jfp-cover">
        <span>CC/CV</span>
      </div>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 06</div>

        <h2>Cargador de baterías de 12, 24 y 36 V</h2>

        <div class="jfp-category">
          Electrónica de potencia
        </div>

        <p class="jfp-description">
          Desarrollo de un sistema de carga de
          baterías de plomo mediante convertidor
          Boost, regulación de corriente y tensión,
          perfiles de carga y protecciones eléctricas.
        </p>

        <div class="jfp-tags">
          <span class="jfp-tag">ESP32</span>
          <span class="jfp-tag">Boost</span>
          <span class="jfp-tag">CC/CV</span>
          <span class="jfp-tag">ACS712</span>
        </div>

        <span class="jfp-status jfp-development">
          En desarrollo
        </span>

      </div>

    </article>

    <!-- PROYECTO 07 -->

    <article class="jfp-card">

      <div class="jfp-cover">
        <span>DC/AC</span>
      </div>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 07</div>

        <h2>Inversor On-Grid</h2>

        <div class="jfp-category">
          Electrónica de potencia
        </div>

        <p class="jfp-description">
          Estudio y simulación de sistemas de
          conversión de corriente continua a
          corriente alterna, orientados a la
          conexión con la red eléctrica.
        </p>

        <div class="jfp-tags">
          <span class="jfp-tag">PSIM</span>
          <span class="jfp-tag">Inversores</span>
          <span class="jfp-tag">Simulación</span>
          <span class="jfp-tag">DC/AC</span>
        </div>

        <span class="jfp-status">
          Estudio y simulación
        </span>

      </div>

    </article>

    <!-- PROYECTO 08 -->

    <article class="jfp-card">

      <div class="jfp-cover">
        <span>kVA</span>
      </div>

      <div class="jfp-body">

        <div class="jfp-number">PROYECTO 08</div>

        <h2>Estudio de eficiencia energética</h2>

        <div class="jfp-category">
          Máquinas eléctricas
        </div>

        <p class="jfp-description">
          Análisis técnico y económico de alternativas
          para mejorar la eficiencia energética de
          una instalación industrial, considerando
          transformadores, motores y compensación
          del factor de potencia.
        </p>

        <div class="jfp-tags">
          <span class="jfp-tag">Transformadores</span>
          <span class="jfp-tag">Factor de potencia</span>
          <span class="jfp-tag">Motores</span>
          <span class="jfp-tag">Energía</span>
        </div>

        <span class="jfp-status">
          Estudio académico
        </span>

      </div>

    </article>

  </div>

</div>
