---
layout: page
title: Convertidor Boost 75 W
description: Control digital en doble lazo para un convertidor Boost sincrónico
permalink: /projects/boost-75w/
nav: false
importance: 1
category: ingenieria
img: assets/img/boost_3d.png
---

<style>

.post-header {
  display: none !important;
}

:root {
  --global-theme-color: #2563eb;
  --global-hover-color: #17365d;
}

.boost-page {
  --bp-title: #17365d;
  --bp-text: #334155;
  --bp-card: #ffffff;
  --bp-border: #dbe3ed;
  --bp-soft: #f1f5f9;
  font-family: Arial, Helvetica, sans-serif;
  line-height: 1.7;
  color: var(--bp-text);
}

html[data-theme="dark"] .boost-page {
  --bp-title: #bfdbfe;
  --bp-text: #cbd5e1;
  --bp-card: #1e293b;
  --bp-border: #334155;
  --bp-soft: #0f172a;
}

.bp-back {
  display: inline-block;
  margin-bottom: 22px;
  font-weight: 600;
  text-decoration: none;
}

.bp-hero {
  background: linear-gradient(135deg, #10243e, #17365d);
  padding: 30px;
  border-radius: 16px;
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  align-items: center;
  gap: 24px;
  margin-bottom: 24px;
}

.bp-hero h1 {
  color: #ffffff !important;
  font-size: 30px;
  font-weight: 700;
  line-height: 1.25;
  margin-bottom: 16px;
}

.bp-hero p {
  color: #dbeafe;
  font-size: 14px;
}

.bp-hero img {
  width: 100%;
  border-radius: 12px;
  background: #ffffff;
}

.bp-label {
  font-size: 11px;
  font-weight: 700;
  color: #93c5fd;
  letter-spacing: 2px;
  margin-bottom: 14px;
}

.bp-metrics {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  margin-bottom: 32px;
}

.bp-metric {
  background: var(--bp-soft);
  border: 1px solid var(--bp-border);
  border-radius: 10px;
  padding: 18px 8px;
  text-align: center;
  font-size: 12px;
}

.bp-metric strong {
  display: block;
  color: var(--bp-title);
  font-size: 25px;
  margin-bottom: 6px;
}

.bp-section {
  margin: 34px 0;
}

.bp-section h2 {
  color: var(--bp-title);
  font-size: 25px;
  font-weight: 700;
  border-bottom: 2px solid #2563eb;
  padding-bottom: 10px;
  margin-bottom: 20px;
}

.bp-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.bp-card {
  background: var(--bp-card);
  border: 1px solid var(--bp-border);
  border-radius: 12px;
  padding: 20px;
}

.bp-card h3 {
  color: var(--bp-title);
  font-size: 18px;
  font-weight: 700;
  margin-top: 0;
}

.bp-card p,
.bp-card li {
  color: var(--bp-text);
  font-size: 14px;
}

.bp-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.bp-gallery figure {
  margin: 0;
  border: 1px solid var(--bp-border);
  border-radius: 12px;
  overflow: hidden;
  background: var(--bp-card);
}

.bp-gallery img {
  width: 100%;
  height: 300px;
  object-fit: contain;
  background: #f8fafc;
  display: block;
}

.bp-gallery figcaption {
  padding: 14px;
  font-size: 13px;
}

.bp-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.bp-table th {
  background: #17365d;
  color: #ffffff;
  padding: 12px;
  text-align: left;
}

.bp-table td {
  padding: 12px;
  border-bottom: 1px solid var(--bp-border);
}

.bp-table tr:nth-child(even) {
  background: var(--bp-soft);
}

.bp-doc {
  display: block;
  padding: 20px;
  background: var(--bp-card);
  border: 1px solid var(--bp-border);
  border-radius: 12px;
  text-decoration: none !important;
  transition: transform 0.2s;
}

.bp-doc:hover {
  transform: translateY(-3px);
  border-color: #2563eb;
}

.bp-doc strong {
  display: block;
  color: var(--bp-title);
  margin-bottom: 8px;
}

.bp-doc span {
  color: var(--bp-text);
  font-size: 13px;
}

.bp-download {
  color: #2563eb !important;
  font-weight: 700;
  display: block;
  margin-top: 12px;
}

.bp-note {
  background: var(--bp-soft);
  border-left: 4px solid #2563eb;
  padding: 20px;
  border-radius: 8px;
}

.bp-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 18px;
}

.bp-tags span {
  background: var(--bp-soft);
  border: 1px solid var(--bp-border);
  color: var(--bp-text);
  padding: 5px 12px;
  border-radius: 6px;
  font-size: 12px;
}

@media (max-width: 650px) {
  .bp-hero,
  .bp-grid,
  .bp-gallery {
    grid-template-columns: 1fr;
  }

  .bp-metrics {
    grid-template-columns: repeat(2, 1fr);
  }

  .bp-hero {
    padding: 22px;
  }
}

</style>

<div class="boost-page" markdown="0">

  <a class="bp-back"
     href="{{ '/projects/' | relative_url }}">
    ← Volver a proyectos
  </a>

  <!-- ENCABEZADO -->

  <section class="bp-hero">

    <div>

      <div class="bp-label">
        PROYECTO 01 · ELECTRÓNICA DE POTENCIA
      </div>

      <h1>
        Convertidor DC-DC Boost sincrónico de 75 W
      </h1>

      <p>
        Diseño e implementación de un sistema de
        control digital en doble lazo para el
        acoplamiento de un bus DC de 12 V a 36 V.
      </p>

      <p>
        Instituto Tecnológico Metropolitano — ITM
        <br>
        Ingeniería Electrónica · 2026
      </p>

    </div>

    <img
      src="{{ '/assets/img/boost_3d.png' | relative_url }}"
      alt="Modelo tridimensional del convertidor Boost">

  </section>

  <!-- INDICADORES -->

  <div class="bp-metrics">

    <div class="bp-metric">
      <strong>12 V</strong>
      Entrada nominal
    </div>

    <div class="bp-metric">
      <strong>36 V</strong>
      Salida de diseño
    </div>

    <div class="bp-metric">
      <strong>75 W</strong>
      Potencia de diseño
    </div>

    <div class="bp-metric">
      <strong>30 kHz</strong>
      Frecuencia PWM
    </div>

  </div>

  <!-- RESUMEN -->

  <section class="bp-section">

    <h2>Descripción del proyecto</h2>

    <p>
      Desarrollo de un sistema de control digital
      en cascada para un convertidor DC-DC Boost
      de topología sincrónica, utilizando una
      plataforma PCB estandarizada.
    </p>

    <p>
      El proyecto integra modelado matemático,
      análisis de estabilidad, dimensionamiento
      de componentes, simulación y pruebas
      experimentales mediante un microcontrolador
      ESP32.
    </p>

    <p>
      La estrategia de control utiliza un lazo
      interno de corriente y un lazo externo
      de tensión, con el objetivo de regular
      un bus DC de 36 V.
    </p>

  </section>

  <!-- PARTICIPACION -->

  <section class="bp-section">

    <h2>Equipo de trabajo y participación</h2>

    <div class="bp-grid">

      <div class="bp-card">

        <h3>Jhonnathan Franco Martínez</h3>

        <p>
          Control automático y sistemas embebidos.
        </p>

        <ul>
          <li>Modelado en espacio de estados.</li>
          <li>Funciones de transferencia.</li>
          <li>Diseño de controladores PI.</li>
          <li>Simulación MATLAB y PSIM.</li>
          <li>Programación del firmware ESP32.</li>
        </ul>

      </div>

      <div class="bp-card">

        <h3>Edwin González Bolívar</h3>

        <p>
          Electrónica de potencia y hardware.
        </p>

        <ul>
          <li>Auditoría del circuito de potencia.</li>
          <li>Dimensionamiento de componentes.</li>
          <li>Montaje y ensamble del PCB.</li>
          <li>Pruebas físicas de laboratorio.</li>
        </ul>

      </div>

    </div>

  </section>

  <!-- GALERIA -->

  <section class="bp-section">

    <h2>Galería del proyecto</h2>

    <div class="bp-gallery">

      <figure>

        <a href="{{ '/assets/img/boost_real.jpg' | relative_url }}"
           target="_blank"
           rel="noopener">

          <img
            src="{{ '/assets/img/boost_real.jpg' | relative_url }}"
            alt="Prototipo físico del convertidor"
            loading="lazy">

        </a>

        <figcaption>
          Prototipo físico del convertidor Boost.
        </figcaption>

      </figure>

      <figure>

        <a href="{{ '/assets/img/boost_3d.png' | relative_url }}"
           target="_blank"
           rel="noopener">

          <img
            src="{{ '/assets/img/boost_3d.png' | relative_url }}"
            alt="Modelo 3D del PCB"
            loading="lazy">

        </a>

        <figcaption>
          Modelo tridimensional de la plataforma PCB.
        </figcaption>

      </figure>

      <figure>

        <a href="{{ '/assets/img/boost_top.png' | relative_url }}"
           target="_blank"
           rel="noopener">

          <img
            src="{{ '/assets/img/boost_top.png' | relative_url }}"
            alt="Vista superior del PCB"
            loading="lazy">

        </a>

        <figcaption>
          Vista superior y distribución de componentes.
        </figcaption>

      </figure>

    </div>

  </section>

  <!-- ESPECIFICACIONES -->

  <section class="bp-section">

    <h2>Especificaciones técnicas</h2>

    <table class="bp-table">

      <thead>
        <tr>
          <th>Parámetro</th>
          <th>Valor</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>Tensión nominal de entrada</td>
          <td>12 V DC</td>
        </tr>

        <tr>
          <td>Tensión nominal de salida</td>
          <td>36 V DC</td>
        </tr>

        <tr>
          <td>Potencia nominal de diseño</td>
          <td>75 W</td>
        </tr>

        <tr>
          <td>Carga nominal equivalente</td>
          <td>17.28 Ω</td>
        </tr>

        <tr>
          <td>Corriente nominal de salida</td>
          <td>2.08 A</td>
        </tr>

        <tr>
          <td>Frecuencia de conmutación</td>
          <td>30 kHz</td>
        </tr>

        <tr>
          <td>Ciclo útil ideal nominal</td>
          <td>66.67 %</td>
        </tr>

        <tr>
          <td>Inductancia sin polarización DC</td>
          <td>350 µH</td>
        </tr>

        <tr>
          <td>Capacitancia del modelo</td>
          <td>220 µF</td>
        </tr>

        <tr>
          <td>Microcontrolador</td>
          <td>ESP32</td>
        </tr>

        <tr>
          <td>Driver de compuerta</td>
          <td>IR2110</td>
        </tr>

        <tr>
          <td>MOSFETs de potencia</td>
          <td>IRFZ44N</td>
        </tr>

        <tr>
          <td>Sensor de corriente</td>
          <td>ACS712-30A</td>
        </tr>

        <tr>
          <td>Núcleo toroidal</td>
          <td>Micrometals T157-52</td>
        </tr>

      </tbody>

    </table>

  </section>

  <!-- CONTROL -->

  <section class="bp-section">

    <h2>Arquitectura de control digital</h2>

    <p>
      El sistema implementa dos controladores PI
      organizados en cascada. El controlador externo
      de tensión genera la referencia de corriente,
      mientras que el controlador interno determina
      el ciclo útil de la señal PWM.
    </p>

    <div class="bp-grid">

      <div class="bp-card">

        <h3>Lazo interno de corriente</h3>

        <ul>
          <li>Kp = 0.020</li>
          <li>Ki = 10.5</li>
          <li>Muestreo: 150 µs</li>
          <li>Frecuencia de cruce: ≈ 420 Hz</li>
        </ul>

      </div>

      <div class="bp-card">

        <h3>Lazo externo de tensión</h3>

        <ul>
          <li>Kp = 0.276</li>
          <li>Ki = 72.5</li>
          <li>Muestreo: 600 µs</li>
          <li>Frecuencia de cruce: ≈ 30 Hz</li>
        </ul>

      </div>

    </div>

    <div class="bp-tags">

      <span>Control PI</span>
      <span>Anti-windup</span>
      <span>Control multirrata</span>
      <span>PWM</span>
      <span>Realimentación</span>
      <span>ESP32</span>

    </div>

  </section>

  <!-- RESULTADOS -->

  <section class="bp-section">

    <h2>Resultados y validación</h2>

    <div class="bp-card">

      <ul>

        <li>
          Obtención del modelo matemático promediado
          y de pequeña señal del convertidor.
        </li>

        <li>
          Diseño y análisis de estabilidad de los
          controladores PI mediante MATLAB.
        </li>

        <li>
          Simulación del comportamiento dinámico
          y rechazo de perturbaciones mediante PSIM.
        </li>

        <li>
          Implementación del control digital
          multirrata mediante ESP32.
        </li>

        <li>
          Pruebas funcionales de laboratorio
          con cargas resistivas.
        </li>

        <li>
          Incorporación de límites de corriente,
          tensión y ciclo útil en el firmware.
        </li>

      </ul>

    </div>

    <div class="bp-note">

      <strong>Alcance experimental:</strong>

      Los 75 W corresponden a la potencia nominal
      de diseño. Las pruebas experimentales
      documentadas se realizaron a carga parcial.
      El desempeño transitorio fue evaluado mediante
      modelado y simulación. No se presenta la
      eficiencia calculada como una medición real.

    </div>

  </section>
<!-- VIDEO EXPERIMENTAL -->

<section class="bp-section">

  <h2>Demostración experimental</h2>

  <div class="bp-card">

    <p>
      Registro audiovisual del proyecto
      convertidor DC-DC Boost sincrónico de 75 W.
    </p>

    <video
      controls
      playsinline
      preload="metadata"
      poster="{{ '/assets/img/boost_3d.png' | relative_url }}"
      style="display: block;
             width: 100%;
             max-width: 480px;
             max-height: 650px;
             margin: 20px auto;
             background: #10243e;
             border-radius: 12px;">

      <source
        src="{{ '/assets/video/boost_demo.mp4' | relative_url }}"
        type="video/mp4">

      Tu navegador no admite la reproducción de video.

    </video>

    <p style="text-align: center; font-size: 13px;">
      Registro experimental del proyecto — ITM, 2026.
    </p>

  </div>

</section>
  <!-- DOCUMENTOS -->

  <section class="bp-section">

    <h2>Documentación técnica</h2>

    <div class="bp-grid">

      <a class="bp-doc"
         href="{{ '/assets/pdf/informe_boost_itm.docx' | relative_url }}"
         download>

        <strong>Informe técnico completo</strong>

        <span>
          Modelado matemático, cálculos,
          metodología, simulación y resultados.
        </span>

        <span class="bp-download">
          Descargar documento Word ↓
        </span>

      </a>

      <a class="bp-doc"
         href="{{ '/assets/pdf/boost_pcb.pdf' | relative_url }}"
         target="_blank"
         rel="noopener">

        <strong>Plano del circuito impreso</strong>

        <span>
          Ruteo y distribución de la PCB
          utilizada en el proyecto.
        </span>

        <span class="bp-download">
          Abrir PDF →
        </span>

      </a>

      <a class="bp-doc"
         href="{{ '/assets/pdf/boost_schematic.pdf' | relative_url }}"
         target="_blank"
         rel="noopener">

        <strong>Esquemático electrónico</strong>

        <span>
          Etapa de potencia, alimentación,
          disparo y acondicionamiento.
        </span>

        <span class="bp-download">
          Abrir PDF →
        </span>

      </a>

      <a class="bp-doc"
         href="{{ '/assets/pdf/t157-52.pdf' | relative_url }}"
         target="_blank"
         rel="noopener">

        <strong>Datasheet T157-52</strong>

        <span>
          Características eléctricas y magnéticas
          del núcleo toroidal.
        </span>

        <span class="bp-download">
          Abrir PDF →
        </span>

      </a>

    </div>

  </section>

  <!-- HERRAMIENTAS -->

  <section class="bp-section">

    <h2>Tecnologías utilizadas</h2>

    <div class="bp-tags">

      <span>MATLAB</span>
      <span>PSIM</span>
      <span>ESP32</span>
      <span>Arduino IDE</span>
      <span>C/C++</span>
      <span>Electrónica de potencia</span>
      <span>PCB</span>
      <span>Control automático</span>

    </div>

  </section>

  <a class="bp-back"
     href="{{ '/projects/' | relative_url }}">
    ← Volver al catálogo de proyectos
  </a>

</div>
