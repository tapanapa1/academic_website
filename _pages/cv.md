---
layout: page
title: CV
permalink: /cv/
description: ""
nav: true
nav_order: 2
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

.cv-page {
  --cv-heading: #17365d;
  --cv-text: #334155;
  --cv-card: #ffffff;
  --cv-soft: #f1f5f9;
  --cv-border: #e2e8f0;
  font-family: Arial, Helvetica, sans-serif;
  line-height: 1.7;
  color: var(--cv-text);
}

html[data-theme="dark"] .cv-page {
  --cv-heading: #bfdbfe;
  --cv-text: #cbd5e1;
  --cv-card: #1e293b;
  --cv-soft: #1e293b;
  --cv-border: #334155;
}

/* ENCABEZADO */

.cv-hero {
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

.cv-label {
  color: #93c5fd;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 12px;
}

.cv-hero h1 {
  color: #ffffff !important;
  font-size: clamp(28px, 4vw, 38px);
  line-height: 1.2;
  font-weight: 700;
  margin: 0 0 15px;
}

.cv-subtitle {
  color: #bfdbfe;
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 14px;
}

.cv-hero p {
  color: #e2e8f0;
  font-size: 14px;
}

.cv-photo img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 12px;
  border: 3px solid #ffffff;
}

.cv-location {
  text-align: center;
  color: #dbeafe;
  font-size: 12px;
  margin-top: 10px;
}

.cv-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 22px;
}

.cv-button {
  display: inline-block;
  padding: 10px 17px;
  border-radius: 7px;
  background: #2563eb;
  color: #ffffff !important;
  font-size: 13px;
  font-weight: 600;
  text-decoration: none !important;
}

.cv-button:hover {
  background: #1d4ed8;
}

.cv-button-outline {
  background: transparent;
  border: 1px solid #93c5fd;
}

/* INDICADORES */

.cv-metrics {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  margin-bottom: 36px;
}

.cv-metric {
  background: var(--cv-soft);
  border: 1px solid var(--cv-border);
  border-radius: 10px;
  padding: 18px 10px;
  text-align: center;
}

.cv-metric strong {
  display: block;
  font-size: 26px;
  font-weight: 700;
  color: var(--cv-heading);
}

.cv-metric span {
  font-size: 12px;
}

/* SECCIONES */

.cv-section {
  margin: 36px 0;
}

.cv-section h2 {
  color: var(--cv-heading);
  font-size: 25px;
  font-weight: 700;
  border-bottom: 2px solid #2563eb;
  padding-bottom: 10px;
  margin-bottom: 22px;
}

/* EXPERIENCIA LABORAL */

.cv-timeline {
  border-left: 3px solid #2563eb;
  margin-left: 8px;
  padding-left: 25px;
}

.cv-job {
  background: var(--cv-card);
  border: 1px solid var(--cv-border);
  border-radius: 12px;
  padding: 22px;
  position: relative;
  margin-bottom: 22px;
}

.cv-job::before {
  content: "";
  position: absolute;
  left: -35px;
  top: 25px;
  width: 16px;
  height: 16px;
  background: #2563eb;
  border: 3px solid var(--cv-card);
  border-radius: 50%;
}

.cv-date {
  display: inline-block;
  color: var(--global-theme-color);
  font-size: 12px;
  font-weight: 700;
  margin-bottom: 8px;
}

.cv-job h3 {
  color: var(--cv-heading);
  font-size: 21px;
  font-weight: 700;
  margin: 0 0 6px;
}

.cv-role {
  font-size: 15px;
  font-weight: 600;
  margin-bottom: 10px;
}

.cv-client {
  font-size: 13px;
  color: var(--global-theme-color);
  margin-bottom: 10px;
}

.cv-job ul {
  margin-bottom: 0;
  padding-left: 20px;
}

.cv-job li {
  font-size: 14px;
  margin-bottom: 5px;
}

/* FORMACION Y COMPETENCIAS */

.cv-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

.cv-card {
  background: var(--cv-card);
  border: 1px solid var(--cv-border);
  border-radius: 12px;
  padding: 22px;
  margin-bottom: 12px;
}

.cv-card h3 {
  color: var(--cv-heading);
  font-size: 18px;
  font-weight: 700;
  margin: 0 0 10px;
}

.cv-card p,
.cv-card li {
  font-size: 14px;
}

.cv-tag {
  display: inline-block;
  background: var(--cv-soft);
  border: 1px solid var(--cv-border);
  border-radius: 5px;
  font-size: 11px;
  padding: 4px 9px;
  margin: 3px 2px;
}

.cv-institution {
  display: inline-block;
  background: #dbeafe;
  color: #1d4ed8;
  padding: 6px 12px;
  font-size: 12px;
  font-weight: 700;
  border-radius: 6px;
  margin-bottom: 12px;
}

.cv-project-link {
  color: var(--global-theme-color);
  font-size: 14px;
  font-weight: 600;
}

/* CONTACTO */

.cv-contact {
  background: var(--cv-soft);
  border: 1px solid var(--cv-border);
  border-radius: 12px;
  padding: 28px;
  text-align: center;
}

.cv-contact h3 {
  color: var(--cv-heading);
  font-weight: 700;
}

.cv-contact p {
  font-size: 14px;
}

/* ADAPTACION A CELULARES */

@media (max-width: 650px) {

  .cv-hero {
    grid-template-columns: 1fr;
    padding: 25px;
    text-align: center;
  }

  .cv-photo {
    grid-row: 1;
    max-width: 190px;
    margin: auto;
  }

  .cv-buttons {
    justify-content: center;
  }

  .cv-grid {
    grid-template-columns: 1fr;
  }

  .cv-metrics {
    grid-template-columns: 1fr;
  }

  .cv-job {
    padding: 16px;
  }

}

</style>

<div class="cv-page" markdown="0">

  <!-- ENCABEZADO PROFESIONAL -->

  <section class="cv-hero">

    <div>

      <div class="cv-label">
        CURRÍCULUM PROFESIONAL
      </div>

      <h1>Jhonnathan Franco Martínez</h1>

      <div class="cv-subtitle">
        Ingeniería Electrónica
      </div>

      <p>
        Tecnólogo en Electrónica y estudiante
        de Ingeniería Electrónica del ITM.
      </p>

      <p>
        Más de 15 años de experiencia en
        telecomunicaciones, infraestructura de fibra
        óptica, supervisión técnica y coordinación
        de proyectos.
      </p>

      <div class="cv-buttons">

        <a class="cv-button"
           href="{{ '/assets/pdf/hoja_de_vida_publica.pdf' | relative_url }}"
           download>
          Descargar hoja de vida PDF
        </a>

        <a class="cv-button cv-button-outline"
           href="{{ '/projects/' | relative_url }}">
          Explorar proyectos
        </a>

      </div>

    </div>

    <div class="cv-photo">

      <img
        src="{{ '/assets/img/prof_pic.jpg' | relative_url }}"
        alt="Fotografía de Jhonnathan Franco Martínez">

      <div class="cv-location">
        Antioquia, Colombia
      </div>

    </div>

  </section>

  <!-- INDICADORES -->

  <div class="cv-metrics">

    <div class="cv-metric">
      <strong>15+</strong>
      <span>Años de experiencia</span>
    </div>

    <div class="cv-metric">
      <strong>FTTH / GPON</strong>
      <span>Experiencia en telecomunicaciones</span>
    </div>

    <div class="cv-metric">
      <strong>ITM</strong>
      <span>Formación en electrónica</span>
    </div>

  </div>

  <!-- PERFIL -->

  <section class="cv-section">

    <h2>Perfil profesional</h2>

    <p>
      Tecnólogo en Electrónica y estudiante de
      noveno semestre de Ingeniería Electrónica,
      con más de 15 años de trayectoria profesional
      en el sector de las telecomunicaciones.
    </p>

    <p>
      Experiencia en gestión, despliegue,
      certificación y mantenimiento de
      infraestructura de red en tecnologías
      FTTH, FTTx, GPON y redes troncales
      de alta capacidad.
    </p>

    <p>
      Competencias en coordinación de proyectos,
      supervisión de cuadrillas técnicas,
      diagnóstico avanzado de fallas ópticas,
      aseguramiento de calidad y optimización
      de actividades operativas.
    </p>

    <p>
      Formación complementaria de ingeniería
      orientada a sistemas embebidos,
      electrónica de potencia, diseño digital,
      modelado de sistemas dinámicos y
      control automático.
    </p>

  </section>

  <!-- EXPERIENCIA LABORAL -->

  <section class="cv-section">

    <h2>Experiencia laboral</h2>

    <div class="cv-timeline">

      <!-- EXPERIENCIA 01 -->

      <article class="cv-job">

        <div class="cv-date">
          Julio 2025 — Marzo 2026
        </div>

        <h3>VC Ingeniería y Construcción</h3>

        <div class="cv-role">
          Coordinador Técnico
        </div>

        <ul>
          <li>
            Coordinación técnica de proyectos
            de cableado estructurado.
          </li>
          <li>
            Instalaciones eléctricas y sistemas
            de videovigilancia.
          </li>
          <li>
            Instalación de redes de fibra óptica
            troncal y última milla.
          </li>
          <li>
            Supervisión de personal técnico.
          </li>
          <li>
            Seguimiento de cronogramas
            y ejecución de proyectos.
          </li>
        </ul>

      </article>

      <!-- EXPERIENCIA 02 -->

      <article class="cv-job">

        <div class="cv-date">
          Enero 2024 — Julio 2025
        </div>

        <h3>DRYMR</h3>

        <div class="cv-role">
          Técnico Empalmador de Fibra Óptica
        </div>

        <div class="cv-client">
          Proyecto ejecutado para UFINET
        </div>

        <ul>
          <li>
            Empalmes de fibra óptica en redes
            troncales y de distribución.
          </li>
          <li>
            Certificación de enlaces ópticos.
          </li>
          <li>
            Instalación de redes troncales
            y de última milla.
          </li>
          <li>
            Manejo de equipos OTDR y Power Meter.
          </li>
        </ul>

      </article>

      <!-- EXPERIENCIA 03 -->

      <article class="cv-job">

        <div class="cv-date">
          Octubre 2022 — Diciembre 2023
        </div>

        <h3>LYTEICA S.A.S.</h3>

        <div class="cv-role">
          Supervisor de Instalaciones de Fibra Óptica
        </div>

        <div class="cv-client">
          Proyectos para UFINET
        </div>

        <ul>
          <li>
            Coordinación y supervisión
            de cuadrillas técnicas.
          </li>
          <li>
            Supervisión de instalaciones
            de infraestructura FTTx.
          </li>
          <li>
            Verificación de calidad
            en instalaciones de red.
          </li>
        </ul>

      </article>

      <!-- EXPERIENCIA 04 -->

      <article class="cv-job">

        <div class="cv-date">
          Enero 2020 — Octubre 2022
        </div>

        <h3>Unión Eléctrica</h3>

        <div class="cv-role">
          Supervisor de Mantenimiento de Fibra Óptica
        </div>

        <ul>
          <li>
            Coordinación de mantenimiento
            preventivo y correctivo.
          </li>
          <li>
            Diagnóstico de fallas
            en enlaces de fibra óptica.
          </li>
          <li>
            Gestión de personal técnico en campo
            en la región de Antioquia.
          </li>
          <li>
            Mantenimiento preventivo
            y correctivo en nodos.
          </li>
        </ul>

      </article>

      <!-- EXPERIENCIA 05 -->

      <article class="cv-job">

        <div class="cv-date">
          Enero 2012 — Agosto 2020
        </div>

        <h3>Línea Comunicaciones S.A.S.</h3>

        <div class="cv-role">
          Supervisor / Coordinador de Telecomunicaciones
        </div>

        <ul>
          <li>
            Empalmería de fibra óptica
            y certificación mediante OTDR.
          </li>
          <li>
            Instalación de routers y switches
            de última milla.
          </li>
          <li>
            Supervisión de instalaciones FTTx
            para CenturyLink, C&amp;W y MediaCommerce.
          </li>
          <li>
            Supervisión de nodos e infraestructura
            para CenturyLink.
          </li>
          <li>
            Coordinación de mantenimiento
            preventivo y correctivo de redes ópticas.
          </li>
          <li>
            Coordinación de instalaciones
            de fibra óptica para C&amp;W.
          </li>
          <li>
            Coordinación de actualización
            de datáfonos para Redeban.
          </li>
        </ul>

      </article>

      <!-- EXPERIENCIA 06 -->

      <article class="cv-job">

        <div class="cv-date">
          Febrero 2009 — Diciembre 2010
        </div>

        <h3>FUREL S.A.S.</h3>

        <div class="cv-role">
          Oficial de Telecomunicaciones
        </div>

        <ul>
          <li>Liderazgo de cuadrilla técnica.</li>
          <li>Empalmería de redes de fibra óptica.</li>
          <li>
            Instalación y mantenimiento
            de infraestructura de telecomunicaciones.
          </li>
        </ul>

      </article>

      <!-- EXPERIENCIA 07 -->

      <article class="cv-job">

        <div class="cv-date">
          Julio 2008 — Febrero 2009
        </div>

        <h3>INGELECTRICA S.A.</h3>

        <div class="cv-role">
          Oficial de Telecomunicaciones
        </div>

        <ul>
          <li>Empalmería de fibra óptica.</li>
          <li>
            Instalación y mantenimiento
            de redes de telecomunicaciones.
          </li>
        </ul>

      </article>

    </div>

  </section>

  <!-- FORMACION ACADEMICA -->

  <section class="cv-section">

    <h2>Formación académica</h2>

    <div class="cv-card">

      <span class="cv-institution">ITM</span>

      <h3>Ingeniería Electrónica</h3>

      <p>
        Instituto Tecnológico Metropolitano
      </p>

      <p>Noveno semestre — En curso</p>

    </div>

    <div class="cv-card">

      <span class="cv-institution">ITM</span>

      <h3>Tecnología en Electrónica</h3>

      <p>
        Instituto Tecnológico Metropolitano
      </p>

      <p>Título obtenido: Tecnólogo en Electrónica.</p>

    </div>

    <div class="cv-card">

      <span class="cv-institution">
        EDUCACIÓN MEDIA
      </span>

      <h3>
        Bachiller Técnico en Electricidad y Electrónica
      </h3>

      <p>Liceo Maestro Pedro Nel Gómez</p>

    </div>

  </section>

  <!-- COMPETENCIAS PROFESIONALES -->

  <section class="cv-section">

    <h2>Competencias profesionales</h2>

    <div class="cv-grid">

      <div class="cv-card">

        <h3>Redes de fibra óptica</h3>

        <ul>
          <li>Redes troncales y de distribución.</li>
          <li>Redes de acceso y última milla.</li>
          <li>Instalación de ODF.</li>
          <li>Instalación de cajas de empalme.</li>
          <li>Empalmería de fibra óptica.</li>
        </ul>

        <span class="cv-tag">FTTH</span>
        <span class="cv-tag">FTTx</span>
        <span class="cv-tag">GPON</span>

      </div>

      <div class="cv-card">

        <h3>Instrumentación y diagnóstico</h3>

        <ul>
          <li>Certificación de enlaces ópticos.</li>
          <li>Manejo de OTDR.</li>
          <li>Manejo de Power Meter.</li>
          <li>Localización de fallas ópticas.</li>
          <li>Mantenimiento de infraestructura.</li>
        </ul>

        <span class="cv-tag">OTDR</span>
        <span class="cv-tag">Power Meter</span>

      </div>

      <div class="cv-card">

        <h3>Supervisión y liderazgo</h3>

        <ul>
          <li>Supervisión de cuadrillas técnicas.</li>
          <li>Coordinación de personal de campo.</li>
          <li>Verificación de calidad.</li>
          <li>Seguimiento de actividades operativas.</li>
        </ul>

      </div>

      <div class="cv-card">

        <h3>Coordinación de proyectos</h3>

        <ul>
          <li>Planificación de actividades técnicas.</li>
          <li>Seguimiento de cronogramas.</li>
          <li>Coordinación de instalaciones.</li>
          <li>Gestión de mantenimiento de redes.</li>
        </ul>

      </div>

    </div>

  </section>

  <!-- COMPETENCIAS DE INGENIERIA -->

  <section class="cv-section">

    <h2>Competencias de ingeniería electrónica</h2>

    <p>
      Conocimientos y habilidades desarrollados
      mediante formación académica y proyectos
      experimentales de ingeniería.
    </p>

    <div class="cv-grid">

      <div class="cv-card">

        <h3>Electrónica de potencia</h3>

        <p>
          Modelado y análisis de convertidores
          DC-DC, regulación digital y
          sistemas de conversión de energía.
        </p>

        <span class="cv-tag">PSIM</span>
        <span class="cv-tag">PCB</span>
        <span class="cv-tag">PWM</span>
        <span class="cv-tag">DC-DC</span>

      </div>

      <div class="cv-card">

        <h3>Sistemas embebidos</h3>

        <p>
          Programación de microcontroladores,
          adquisición de señales, sensores
          e implementación de control digital.
        </p>

        <span class="cv-tag">ESP32</span>
        <span class="cv-tag">Arduino</span>
        <span class="cv-tag">C/C++</span>

      </div>

      <div class="cv-card">

        <h3>Diseño digital</h3>

        <p>
          Diseño de sistemas digitales,
          máquinas de estados y programación
          de plataformas FPGA.
        </p>

        <span class="cv-tag">VHDL</span>
        <span class="cv-tag">Vivado</span>
        <span class="cv-tag">FPGA</span>
        <span class="cv-tag">FSM</span>

      </div>

      <div class="cv-card">

        <h3>Control automático</h3>

        <p>
          Identificación de sistemas,
          modelado matemático, simulación
          y diseño de controladores PI y PID.
        </p>

        <span class="cv-tag">MATLAB</span>
        <span class="cv-tag">Simulink</span>
        <span class="cv-tag">PI</span>
        <span class="cv-tag">PID</span>

      </div>

    </div>

  </section>

  <!-- PROYECTOS DE INGENIERIA -->

  <section class="cv-section">

    <h2>Proyectos de ingeniería</h2>

    <div class="cv-card">

      <h3>Convertidor DC-DC Boost de 75 W</h3>

      <p>
        Control PI en cascada, modelado matemático
        e implementación mediante ESP32.
      </p>

      <a class="cv-project-link"
         href="{{ '/projects/boost-75w/' | relative_url }}">
        Consultar proyecto completo →
      </a>

    </div>

    <div class="cv-card">

      <h3>Juego de memoria en FPGA</h3>

      <p>
        Diseño digital mediante VHDL,
        máquinas de estados, generación
        pseudoaleatoria e interfaz VGA.
      </p>

      <a class="cv-project-link"
         href="{{ '/projects/fpga-concentrese/' | relative_url }}">
        Consultar proyecto completo →
      </a>

    </div>

    <div class="cv-card">

      <h3>Sistema de levitación neumática</h3>

      <p>
        Identificación experimental de sistemas
        dinámicos y control PID con prealimentación.
      </p>

      <a class="cv-project-link"
         href="{{ '/projects/levitacion-neumatica/' | relative_url }}">
        Consultar proyecto completo →
      </a>

    </div>

  </section>

  <!-- CONTACTO PROFESIONAL -->

  <section class="cv-section">

    <h2>Contacto profesional</h2>

    <div class="cv-contact">

      <h3>Disponibilidad profesional</h3>

      <p>
        Disponible para oportunidades laborales
        y colaboración en proyectos de ingeniería,
        electrónica y telecomunicaciones.
      </p>

      <p>Bello, Antioquia — Colombia</p>

      <p>
        Correo:
        <a href="mailto:compbios@gmail.com">
          compbios@gmail.com
        </a>
      </p>

      <p>
        Referencias laborales disponibles
        previa solicitud.
      </p>

      <div class="cv-buttons"
           style="justify-content:center;">

        <a class="cv-button"
           href="{{ '/assets/pdf/hoja_de_vida_publica.pdf' | relative_url }}"
           download>
          Descargar hoja de vida PDF
        </a>

        <a class="cv-button"
           href="https://github.com/tapanapa1"
           target="_blank"
           rel="noopener noreferrer">
          Perfil de GitHub
        </a>

      </div>

    </div>

  </section>

</div>
