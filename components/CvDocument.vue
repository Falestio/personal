<script setup>
// Single source for both CV versions: /cv (2 columns) and /cv-ats (1 column).
const props = defineProps({
  ats: { type: Boolean, default: false },
});

function printCv() {
  window.print();
}
</script>

<template>
  <div class="cv-screen">
    <div class="no-print flex flex-wrap justify-center gap-3 py-4">
      <button
        type="button"
        @click="printCv"
        class="px-4 py-2 rounded bg-fruit-salad-500 text-white font-medium hover:bg-fruit-salad-700"
      >
        Print / Save as PDF
      </button>
      <NuxtLink :to="props.ats ? '/cv' : '/cv-ats'" class="!text-gray-800 px-4 py-2 rounded border border-gray-400 font-medium hover:bg-gray-100">
        {{ props.ats ? "CV 2 Columns" : "CV ATS" }}
      </NuxtLink>
      <NuxtLink to="/about" class="!text-gray-800 px-4 py-2 rounded border border-gray-400 font-medium hover:bg-gray-100">
        Back to About
      </NuxtLink>
    </div>

    <div class="cv-page" :class="props.ats ? 'cv-ats' : 'cv-two-col'">
      <header class="cv-header">
        <h1 class="cv-name">Falestio Hanif Al Hakim</h1>
        <p><strong>Odoo Developer</strong></p>
        <p>
          085156955667 | falestiowork@gmail.com |
          <a href="https://www.linkedin.com/in/falestio-hanif-al-hakim-ab4610221">linkedin.com/in/falestio-hanif-al-hakim-ab4610221</a>
          | Martapura, South Sumatra
        </p>
        <p>
          Portfolio: <a href="https://falestio-personal.nuxt.space/about//">https://falestio-personal.nuxt.space/about/</a>
          | Odoo Apps Store: <a href="https://apps.odoo.com/apps/browse?repo_maintainer_id=904289">apps.odoo.com/apps/browse?repo_maintainer_id=904289</a>
        </p>
      </header>

      <section class="cv-section">
        <h2>Introduction</h2>
        <div class="cv-body">
          <p>
            Odoo Developer with experience building and upgrading Odoo 14 and Odoo 18 modules for manufacturing
            companies, including data migration from Odoo 10 to Odoo 18. Skilled in custom module development, API
            integration (Flutter, XML-RPC), operational dashboards, and publishing open-source modules on the Odoo Apps
            Store. Also experienced in infrastructure (Linux, Docker, monitoring) and web development (JavaScript,
            Vue).
          </p>
        </div>
      </section>

      <section class="cv-section">
        <h2>Education</h2>
        <div class="cv-body">
          <div class="cv-entry">
            <p><strong>Binus University</strong> | Aug 2024 - Apr 2027</p>
            <p>Bachelor's Degree (S1) in Information Systems</p>
          </div>
          <div class="cv-entry">
            <p><strong>Telkom University</strong> | 2021 - 2024</p>
            <p>Associate's Degree (D3) in Information Systems</p>
          </div>
        </div>
      </section>

      <section class="cv-section">
        <h2>Work Experience</h2>
        <div class="cv-body">
          <div class="cv-entry">
            <p><strong class="cv-job">PT Wibicon Karya Indonesia</strong></p>

            <p><strong>Odoo Developer</strong> - 2 Years | Jan 2025 - Jan 2026 (Contract) | Feb 2026 - Present (Contract, Remote)</p>          </div>

          <div class="cv-entry">
            <p><strong>Odoo ERP Upgrade: Sierra Bottled Drinking Water Factory (Odoo 18)</strong></p>
            <ul>
              <li><strong>Data Migration:</strong> Migrated the system and production data from Odoo 10 to Odoo 18, including code conversion and module adjustments across departments</li>
              <li><strong>Sales:</strong> Built a Flutter mobile app for sales visits, order entry, and collections, with sales and receivables dashboards</li>
              <li><strong>Expedition:</strong> Added a Loading Order step between Sales Order and Delivery Order, plus a distribution dashboard</li>
              <li><strong>Production:</strong> Developed production planning, OEE dashboards, maintenance requests, and production downtime tracking</li>
              <li><strong>Purchasing:</strong> Implemented dynamic multi-level purchase approval</li>
              <li><strong>Finance &amp; Accounting:</strong> Built a cashflow forecast dashboard, cashflow statement report, and asset management</li>
            </ul>
          </div>

          <div class="cv-entry">
            <p><strong>Odoo ERP: Bapelkes Krakatau Steel (Odoo 18)</strong></p>
            <ul>
              <li><strong>E-Office &amp; Covenant:</strong> Developed management of permit documents, contracts, and letter dispositions</li>
              <li><strong>Risk Management:</strong> Developed risk assessment, risk control, and risk recapitulation</li>
            </ul>
          </div>

          <div class="cv-entry">
            <p><strong>Odoo ERP Maintenance: Textile Factory Clients (Odoo 14)</strong></p>
            <ul>
              <li>Handled feature requests for the Accounting, Inventory, Sales, Purchase, and Manufacturing modules</li>
            </ul>
          </div>

          <div class="cv-entry">
            <p><strong class="cv-job">dibimbing.id</strong> | Feb 2024 - Jun 2024</p>
            <p>Fullstack Engineer Intern, Jakarta</p>
            <ul>
              <li>Maintained the LMS application, landing page, and talent management application using Next.js, Astro, and Tailwind CSS</li>
              <li>Maintained the backend of the LMS and talent management applications using GraphQL and PostgreSQL</li>
            </ul>
          </div>
        </div>
      </section>

      <section class="cv-section">
        <h2>Project Experience</h2>
        <div class="cv-body">
          <div class="cv-entry">
            <p><strong>Published Odoo Apps Store Modules (v18)</strong></p>
            <ul>
              <li><a href="https://apps.odoo.com/apps/modules/18.0/filter_by_date_range"><strong>Filter By Date Range</strong></a>: Filters list views by date range (15+ downloads)</li>
              <li><a href="https://apps.odoo.com/apps/modules/18.0/get_indonesian_public_holiday_data"><strong>Indonesian Public Holiday Data</strong></a>: Fetches national holiday data automatically (50+ downloads)</li>
              <li><a href="https://apps.odoo.com/apps/modules/18.0/export_current_list"><strong>Export Current List View</strong></a>: Exports the current list view to Excel (15+ downloads)</li>
            </ul>
          </div>

          <div class="cv-entry">
            <p><strong>Other Projects</strong></p>
            <ul>
              <li><strong>Fabric Inspection Desktop App:</strong> PyQt6 application integrated with Odoo (XML-RPC) for a textile factory</li>
              <li><strong>Third-Party Image Storage:</strong> Seafile integration for Odoo attachments</li>
              <li><strong>Server Autoscaling (IDCloudHost):</strong> Built with Linux, Traefik, Grafana, and Prometheus</li>
              <li><a href="https://github.com/Falestio/odoo-dependency-network"><strong>Odoo Module Dependency Graph</strong></a>: D3.js visualization of Odoo module dependencies (github.com/Falestio/odoo-dependency-network)</li>
            </ul>
          </div>

          <div class="cv-entry">
            <p><strong>Open Source Contribution</strong></p>
            <ul>
              <li><strong>nitrojs/nitro:</strong> Fixed a bug where the auto-generated Cloudflare worker name was not lowercased (issue #3488, <a href="https://github.com/nitrojs/nitro/pull/3490">PR #3490</a> merged)</li>
            </ul>
          </div>
        </div>
      </section>

      <section class="cv-section">
        <h2>Skills &amp; Tools</h2>
        <div class="cv-body">
          <ul>
            <li><strong>Odoo:</strong> Odoo 14, Odoo 18, ERP customization, data migration, module development</li>
            <li><strong>Programming &amp; Web:</strong> Python, JavaScript, Vue.js, Nuxt 3, Tailwind CSS</li>
            <li><strong>Integration &amp; Apps:</strong> API integration, XML-RPC, Flutter, PyQt6</li>
            <li><strong>Infrastructure:</strong> Linux, Docker, Traefik, Grafana, Prometheus, server monitoring, autoscaling</li>
            <li><strong>Database &amp; Version Control:</strong> PostgreSQL, Git</li>
          </ul>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.cv-screen {
  min-height: 100vh;
  background: #e5e7eb;
  padding-bottom: 2rem;
}

.cv-page {
  width: 210mm;
  min-height: 297mm;
  margin: 0 auto;
  padding: 10mm 12mm;
  background: white;
  color: #1a1a1a;
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.2);
  font-family: Arial, Helvetica, sans-serif;
  font-size: 11px;
  line-height: 1.35;
}

.cv-header {
  margin-bottom: 8px;
}

.cv-name {
  font-size: 22px;
  font-weight: 700;
}

.cv-section {
  margin-bottom: 6px;
}

/* Same size as body text; headings stand out through bold and uppercase */
.cv-section h2 {
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  margin-bottom: 3px;
  break-after: avoid;
}

.cv-entry {
  margin-bottom: 5px;
  break-inside: avoid;
}

.cv-job {
  text-decoration: underline;
  text-underline-offset: 2px;
}

/* Tailwind preflight removes bullets, so set them explicitly */
.cv-page ul {
  list-style: disc;
  padding-left: 14px;
}

.cv-page li {
  margin-bottom: 0;
}

/* 2 columns: heading on the left, content on the right, so reading order is kept */
.cv-two-col .cv-header {
  border-bottom: 3px solid #689a60;
  padding-bottom: 8px;
}

.cv-two-col .cv-section {
  display: grid;
  grid-template-columns: 38mm 1fr;
  column-gap: 6mm;
  border-top: 1px solid #d2e3cf;
  padding-top: 5px;
}

.cv-two-col .cv-section h2 {
  color: #4c7445;
}

/* ATS: plain single column */
.cv-ats {
  line-height: 1.45;
  color: black;
}

.cv-ats .cv-section h2 {
  border-bottom: 1px solid black;
}

@media print {
  .no-print {
    display: none;
  }

  .cv-screen {
    background: white;
    min-height: 0;
    padding: 0;
  }

  .cv-page {
    box-shadow: none;
    width: 210mm;
    min-height: 0;
    margin: 0;
    padding: 10mm 12mm;
  }
}
</style>

<style>
@media print {
  @page {
    size: A4;
    margin: 0; /* no page margin = browser cannot print its title/date header */
  }

  html,
  body {
    background: white !important; /* dark mode would otherwise print a black area */
  }
}
</style>
