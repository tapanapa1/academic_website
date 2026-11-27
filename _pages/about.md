---
layout: page
title: Inicio
permalink: /
nav: false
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

.jf-portfolio {
  --jf-primary: #17365d;
  --jf-accent: #2563eb;
  --jf-text: #334155;
  --jf-heading: #17365d;
  --jf-card: #ffffff;
  --jf-soft: #f1f5f9;
  --jf-border: #e2e8f0;
  font-family: Arial, Helvetica, sans-serif;
  line-height: 1.7;
  color: var(--jf-text);
}

html[data-theme="dark"] .jf-portfolio {
  --jf-text: #cbd5e1;
  --jf-heading: #bfdbfe;
  --jf-card: #1e293b;
  --jf-soft: #1e293b;
  --jf-border: #334155;
}

/* PRESENTACION PRINCIPAL */

.jf-hero {
  display: grid;
  grid-template-columns: 1fr 210px;
  align-items: center;
  gap: 30px;
  padding: 38px;
  border-radius: 16px;
  background: linear-gradient(135deg, #10243e, #17365d);
  color: #ffffff;
  margin-bottom: 24px;
}

.jf-eyebrow {
  color: #93c5fd;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 12px;
}

.jf-hero h1 {
  color: #ffffff !important;
  font-size: clamp(28px, 4vw, 38px);
  line-height: 1.2;
  font-weight: 700;
  margin: 0 0 15px;
}

.jf-subtitle {
  color: #bfdbfe;
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 14px;
}

.jf-hero p {
  color: #e2e8f0;
  font-size: 14px;
}

.jf-photo img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 12px;
  border: 3px solid #ffffff;
}

.jf-location {
  text-align: center;
  color: #dbeafe;
  font-size: 12px;
  margin-top: 10px;
}

/* BOTONES */

.jf-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 22px;
}

.jf-button {
  display: inline-block;
  padding: 10px 17px;
  border-radius: 7px;
  background: #2563eb;
  color: #ffffff !important;
  font-size: 13px;
  font-weight: 600;
  text-decoration: none !important;
  transition: background 0.2s;
}

.jf-button:hover {
  background: #1d4ed8;
}

.jf-button-outline {
  background: transparent;
  border: 1px solid #93c5fd;
}

/* INDICADORES PROFESIONALES */

.jf-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  margin-bottom: 36px;
}

.jf-stat {
  background: var(--jf-soft);
  border: 1px solid var(--jf-border);
  border-radius: 10px;
  padding: 18px 10px;
  text-align: center;
}

.jf-stat strong {
  display: block;
  color: var(--jf-heading);
  font-size: 26px;
  font-weight: 700;
}

.jf-stat span {
  font-size: 12px;
  color: var(--jf-text);
}

/* SECCIONES */

.jf-section {
  margin: 36px 0;
}

.jf-section h2 {
  font-size: 25px;
  font-weight: 700;
  color: var(--jf-heading);
  border-bottom: 2px solid #2563eb;
  padding-bottom: 10px;
  margin-bottom: 22px;
}

/* TARJETAS */

.jf-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.jf-card {
  background: var(--jf-card);
  border: 1px solid var(--jf-border);
  border-radius: 12px;
  padding: 22px;
  transition: transform 0.2s, box-shadow 0.2s;
}

.jf-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 18px rgba(0,0,0,0.08);
}

.jf-icon {
  display: inline-block;
  background: #dbeafe;
  color: #1d4ed8;
  font-size: 12px;
  font-weight: 700;
  padding: 8px 12px;
  border-radius: 7px;
  margin-bottom: 12px;
  letter-spacing: 1px;
}

.jf-card h3 {
  color: var(--jf-heading);
  font-size: 18px;
  font-weight: 700;
  margin: 0 0 10px;
}

.jf-card p {
  color: var(--jf-text);
  font-size: 14px;
  margin-bottom: 12px;
}

/* ETIQUETAS TECNOLOGICAS */

.jf-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.jf-tag {
  background: var(--jf-soft);
  border: 1px solid var(--jf-border);
  color: var(--jf-text);
  font-size: 11px;
  padding: 3px 9px;
  border-radius: 5px;
}

/* PROYECTOS DESTACADOS */

.jf-project {
  border-top: 4px solid #2563eb;
}

.jf-project-number {
  color: #2563eb;
  font-size: 11px;
  letter-spacing: 1px;
  font-weight: 700;
  margin-bottom: 10px;
}

/* CONTACTO */

.jf-contact {
  background: var(--jf-soft);
  border: 1px solid var(--jf-border);
  border-radius: 12px;
  text-align: center;
  padding: 28px;
}

.jf-contact h3 {
  color: var(--jf-heading);
  font-weight: 700;
}

.jf-contact a {
  color: var(--global-theme-color);
  font-weight: 600;
}

.navbar a.active {
  color: var(--global-theme-color) !important;
}

/* ADAPTACION A CELULARES */

@media (max-width: 650px) {

  .jf-hero {
    grid-template-columns: 1fr;
    padding: 25px;
    text-align: center;
  }

  .jf-photo {
    max-width: 190px;
    margin: auto;
    grid-row: 1;
  }

  .jf-buttons {
    justify-content: center;
  }

  .jf-stats {
    grid-template-columns: 1fr;
  }

  .jf-grid {
    grid-template-columns: 1fr;
  }

}

</style>

<div class="jf-portfolio" markdown="0">

  <!-- PRESENTACION PRINCIPAL -->

  <section class="jf-hero">

    <div>

      <div class="jf-eyebrow">
        PORTAFOLIO PROFESIONAL
      </div>

      <h1>Jhonnathan Franco Martínez</h1>

      <div class="jf-subtitle">
        Ingeniería Electrónica
      </div>

      <p>
        Más de 15 años de experiencia en telecomunicaciones
        e infraestructura de fibra óptica.
      </p>

      <p>
        Sistemas embebidos, electrónica de potencia,
        control automático y desarrollo de soluciones
        tecnológicas.
      </p>

      <div class="jf-buttons">

        <a class="jf-button"
           href="{{ '/projects/' | relative_url }}">
          Explorar proyectos
        </a>

        <a class="jf-button jf-button-outline"
           href="{{ '/cv/' | relative_url }}">
          Currículum
        </a>

      </div>

    </div>

    <div class="jf-photo">

      <img
        src="{{ '/assets/img/prof_pic.jpg' | relative_url }}"
        alt="Fotografía de Jhonnathan Franco Martínez">

      <div class="jf-location">
        Medellín, Antioquia, Colombia
      </div>

    </div>

  </section>

  <!-- INDICADORES PROFESIONALES -->

  <div class="jf-stats">

    <div class="jf-stat">
      <strong>15+</strong>
      <span>Años de experiencia</span>
    </div>

    <div class="jf-stat">
      <strong>ITM</strong>
      <span>Ingeniería Electrónica</span>
    </div>

    <div class="jf-stat">
      <strong>FTTH / GPON</strong>
      <span>Telecomunicaciones</span>
    </div>

  </div>

  <!-- SOBRE MI -->

  <section class="jf-section">

    <h2>Sobre mí</h2>

    <p>
      Soy estudiante de Ingeniería Electrónica del
      Instituto Tecnológico Metropolitano (ITM),
      con más de 15 años de experiencia profesional
      en el sector de las telecomunicaciones.
    </p>

    <p>
      Mi trayectoria comprende actividades técnicas,
      supervisión y coordinación de infraestructura
      de fibra óptica y redes de telecomunicaciones.
    </p>

    <p>
      Complemento mi experiencia profesional con
      conocimientos en diseño electrónico, sistemas
      embebidos, electrónica de potencia, automatización,
      control automático y diseño digital.
    </p>

    <p>
      Mi objetivo es integrar la experiencia de campo
      con el desarrollo de soluciones tecnológicas
      confiables y eficientes, mediante el diseño,
      modelado, simulación e implementación
      de sistemas de ingeniería.
    </p>

  </section>

  <!-- COMPETENCIAS -->

  <section class="jf-section">

    <h2>Competencias técnicas</h2>

    <div class="jf-grid">

      <div class="jf-card">

        <span class="jf-icon">TEL</span>

        <h3>Telecomunicaciones</h3>

        <p>
          Infraestructura de fibra óptica,
          diagnóstico de redes y coordinación
          de actividades técnicas.
        </p>

        <div class="jf-tags">

          <span class="jf-tag">FTTH</span>
          <span class="jf-tag">GPON</span>
          <span class="jf-tag">Fibra óptica</span>

        </div>

      </div>

      <div class="jf-card">

        <span class="jf-icon">PWR</span>

        <h3>Electrónica de potencia</h3>

        <p>
          Diseño y análisis de convertidores,
          circuitos electrónicos y sistemas
          de conversión de energía.
        </p>

        <div class="jf-tags">

          <span class="jf-tag">DC-DC</span>
          <span class="jf-tag">PCB</span>
          <span class="jf-tag">PSIM</span>
          <span class="jf-tag">Inversores</span>

        </div>

      </div>

      <div class="jf-card">

        <span class="jf-icon">EMB</span>

        <h3>Sistemas embebidos</h3>

        <p>
          Programación de microcontroladores,
          adquisición de señales, sensores
          y diseño de sistemas digitales.
        </p>

        <div class="jf-tags">

          <span class="jf-tag">ESP32</span>
          <span class="jf-tag">Arduino</span>
          <span class="jf-tag">C/C++</span>
          <span class="jf-tag">FPGA</span>
          <span class="jf-tag">VHDL</span>

        </div>

      </div>

      <div class="jf-card">

        <span class="jf-icon">CTRL</span>

        <h3>Control automático</h3>

        <p>
          Modelado matemático, identificación
          de sistemas dinámicos y diseño
          de controladores.
        </p>

        <div class="jf-tags">

          <span class="jf-tag">MATLAB</span>
          <span class="jf-tag">Simulink</span>
          <span class="jf-tag">PI</span>
          <span class="jf-tag">PID</span>

        </div>

      </div>

    </div>

  </section>

  <!-- PROYECTOS DESTACADOS -->

  <section class="jf-section">

    <h2>Proyectos destacados</h2>

    <div class="jf-grid">

      <!-- PROYECTO 01: BOOST -->

      <div class="jf-card jf-project">

        <div class="jf-project-number">
          PROYECTO 01
        </div>

        <a href="{{ '/projects/boost-75w/' | relative_url }}">

          <img
            src="{{ '/assets/img/boost_3d.png' | relative_url }}"
            alt="Convertidor Boost 75 W"
            style="width:100%;
                   height:180px;
                   object-fit:contain;
                   background:#ffffff;
                   border-radius:8px;
                   margin-bottom:15px;">

        </a>

        <h3>

          <a href="{{ '/projects/boost-75w/' | relative_url }}"
             style="color:inherit; text-decoration:none;">
            Convertidor DC-DC Boost de 75 W
          </a>

        </h3>

        <a class="jf-button"
           href="{{ '/projects/boost-75w/' | relative_url }}"
           style="margin-bottom:15px;">
          Ver proyecto completo →
        </a>

        <p>
          Diseño e implementación de un convertidor
          elevador de 12 V a 36 V, con control
          PI en cascada y regulación digital mediante ESP32.
        </p>

        <div class="jf-tags">

          <span class="jf-tag">ESP32</span>
          <span class="jf-tag">Control PI</span>
          <span class="jf-tag">75 W</span>
          <span class="jf-tag">MATLAB</span>

        </div>

      </div>

      <!-- PROYECTO 02: FPGA -->

      <div class="jf-card jf-project">

        <div class="jf-project-number">
          PROYECTO 02
        </div>

        <a href="{{ '/projects/fpga-concentrese/' | relative_url }}">

          <img
            src="{{ '/assets/img/fpga_memorizacion.jpg' | relative_url }}"
            alt="Juego de memoria en FPGA"
            style="width:100%;
                   height:180px;
                   object-fit:contain;
                   background:#10243e;
                   border-radius:8px;
                   margin-bottom:15px;">

        </a>

        <h3>

          <a href="{{ '/projects/fpga-concentrese/' | relative_url }}"
             style="color:inherit; text-decoration:none;">
            Juego de memoria en FPGA
          </a>

        </h3>

        <a class="jf-button"
           href="{{ '/projects/fpga-concentrese/' | relative_url }}"
           style="margin-bottom:15px;">
          Ver proyecto completo →
        </a>

        <p>
          Implementación de un sistema digital interactivo
          con salida VGA, máquinas de estados y generación
          pseudoaleatoria de parejas.
        </p>

        <div class="jf-tags">

          <span class="jf-tag">VHDL</span>
          <span class="jf-tag">Vivado</span>
          <span class="jf-tag">FSM</span>
          <span class="jf-tag">LFSR</span>

        </div>

      </div>

      <!-- PROYECTO 03: LEVITACION NEUMATICA -->

      <div class="jf-card jf-project">

        <div class="jf-project-number">
          PROYECTO 03
        </div>

        <a href="{{ '/projects/levitacion-neumatica/' | relative_url }}">

          <img
            src="{{ '/assets/img/levitacion_montaje.jpg' | relative_url }}"
            alt="Sistema de levitación neumática"
            style="width:100%;
                   height:180px;
                   object-fit:contain;
                   background:#10243e;
                   border-radius:8px;
                   margin-bottom:15px;">

        </a>

        <h3>

          <a href="{{ '/projects/levitacion-neumatica/' | relative_url }}"
             style="color:inherit; text-decoration:none;">
            Sistema de levitación neumática
          </a>

        </h3>

        <a class="jf-button"
           href="{{ '/projects/levitacion-neumatica/' | relative_url }}"
           style="margin-bottom:15px;">
          Ver proyecto completo →
        </a>

        <p>
          Identificación experimental, modelado matemático
          y control PID con prealimentación para regular
          la posición de una esfera mediante flujo de aire.
        </p>

        <div class="jf-tags">

          <span class="jf-tag">Arduino</span>
          <span class="jf-tag">PID</span>
          <span class="jf-tag">MATLAB</span>
          <span class="jf-tag">VL53L0X</span>

        </div>

      </div>

    </div>

    <div class="jf-buttons">

      <a class="jf-button"
         href="{{ '/projects/' | relative_url }}">
        Ver todos los proyectos
      </a>

    </div>

  </section>

  <!-- FORMACION -->

  <section class="jf-section">

    <h2>Formación académica</h2>

    <div class="jf-card">

      <span class="jf-icon">ITM</span>

      <h3>Ingeniería Electrónica</h3>

      <p>
        Instituto Tecnológico Metropolitano — ITM
      </p>

      <p>
        Medellín, Colombia | En curso
      </p>

    </div>

  </section>

  <!-- CONTACTO -->

  <section class="jf-section">

    <h2>Contacto profesional</h2>

    <div class="jf-contact">

      <h3>Conectemos</h3>

      <p>
        Disponible para oportunidades profesionales
        y colaboración en proyectos de ingeniería
        y desarrollo tecnológico.
      </p>

      <p>
        Medellín, Antioquia, Colombia
      </p>

      <a href="https://github.com/tapanapa1"
         target="_blank"
         rel="noopener noreferrer">
        Mi perfil de GitHub
      </a>

    </div>

  </section>

</div>
