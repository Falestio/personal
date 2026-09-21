<script setup>
definePageMeta({ layout: "blank" });

useSeoMeta({
  title: "Falestio | CV",
  description: "Ringkasan CV Falestio Hanif Al Hakim - Odoo Developer",
});

function printCv() {
  window.print();
}
</script>

<template>
  <div class="cv-screen">
    <div class="no-print flex justify-center gap-3 py-4">
      <button
        type="button"
        @click="printCv"
        class="px-4 py-2 rounded bg-fruit-salad-500 text-white font-medium hover:bg-fruit-salad-700"
      >
        Print / Save as PDF
      </button>
      <NuxtLink to="/about" class="text-gray-800 px-4 py-2 rounded border border-gray-400 font-medium hover:bg-gray-100">
        Back to About
      </NuxtLink>
    </div>

    <div class="cv-page">
      <!-- Header -->
      <div class="cv-header">
        <div>
          <h1 class="cv-name">Falestio Hanif Al Hakim</h1>
          <p class="cv-title">Odoo Developer</p>
        </div>
        <div class="cv-contact">
          <div>falestiowork@gmail.com</div>
          <div>linkedin.com/in/falestio-hanif-al-hakim-ab4610221</div>
        </div>
      </div>

      <!-- Summary -->
      <p class="cv-summary">
        Odoo Developer dengan pengalaman membangun dan mengupgrade modul Odoo 14 dan Odoo 18 untuk perusahaan
        manufaktur. Berpengalaman melakukan migrasi data dari Odoo 10 ke Odoo 18. Terbiasa mengembangkan modul kustom, integrasi API (Flutter, XML-RPC), dashboard operasional, dan mempublikasikan modul open-source di Odoo Apps Store. 
        Juga berpengalaman disisi infrastruktur (Linux, Docker, Monitoring) dan pengembangan Web Development (Javascript, Vue). 
      </p>

      <div class="cv-columns">
        <!-- Left column -->
        <div class="cv-col-left">
          <section class="cv-section">
            <h2>Education</h2>
            <div class="cv-entry">
              <div class="cv-entry-title">Binus University</div>
              <div class="cv-entry-sub">S1 Sistem Informasi</div>
              <div class="cv-entry-sub">2025 - Sekarang</div>
            </div>
            <div class="cv-entry">
              <div class="cv-entry-title">Telkom University</div>
              <div class="cv-entry-sub">D3 Sistem Informasi</div>
              <div class="cv-entry-sub">2021 - 2024</div>
            </div>
          </section>

          <section class="cv-section">
            <h2>Skills</h2>
            <div class="cv-skill-group">
              <div class="cv-skill-label">Odoo</div>
              <p class="cv-skills">Odoo 14, Odoo 18 &middot; ERP customization, data migration, module dev, Odoo Apps Store</p>
            </div>
            <div class="cv-skill-group">
              <div class="cv-skill-label">Cloud &amp; Infra</div>
              <p class="cv-skills">Linux, Docker, Traefik, Grafana, Prometheus</p>
            </div>
            <div class="cv-skill-group">
              <div class="cv-skill-label">JavaScript &amp; Web</div>
              <p class="cv-skills">Vue.js, Nuxt 3, Tailwind CSS</p>
            </div>
            <div class="cv-skill-group">
              <div class="cv-skill-label">Lainnya</div>
              <p class="cv-skills">Python, XML-RPC, Flutter, PostgreSQL, PyQt6, Git</p>
            </div>
          </section>
        </div>

        <!-- Right column -->
        <div class="cv-col-right">
          <section class="cv-section">
            <h2>Work Experience</h2>

            <div class="cv-entry">
              <div class="cv-entry-row">
                <span class="cv-entry-title">PT Wibicon Karya Indonesia</span>
              </div>
              <div class="cv-entry-row">
                <span class="cv-entry-sub">Odoo Developer (Remote)</span>
                <span class="cv-entry-date">Feb 2026 - Sekarang</span>
              </div>
              <div class="cv-entry-row">
                <span class="cv-entry-sub">Odoo Developer (Kontrak)</span>
                <span class="cv-entry-date">Jan 2025 - Jan 2026</span>
              </div>

              <div class="cv-proj-group">
                <div class="cv-proj-group-title">
                  Odoo ERP Upgrade &mdash; Pabrik Air Minum Dalam Kemasan (Sierra)
                </div>
                <ul class="cv-list">
                  <li><strong>Data Migration:</strong> Migrasi sistem dan data produksi dari Odoo 10 ke Odoo 18,
                    konversi kode dan penyesuaian modul lintas departemen</li>
                  <li><strong>Sales:</strong> Aplikasi mobile Flutter untuk kunjungan sales, input order, dan
                    penagihan, dilengkapi dashboard sales &amp; piutang</li>
                  <li><strong>Ekspedisi:</strong> Alur Surat Perintah Muat antara SO dan DO, serta dashboard
                    distribusi</li>
                  <li><strong>Produksi:</strong> Production planning, dashboard OEE, maintenance request, dan
                    production downtime</li>
                  <li><strong>Purchasing:</strong> Approval pembelian dinamis multi-level</li>
                  <li><strong>Finance &amp; Akunting:</strong> Dashboard cashflow forecast, laporan cashflow
                    statement, dan asset management</li>
                </ul>
              </div>

              <div class="cv-proj-group">
                <div class="cv-proj-group-title">Odoo ERP &mdash; Bapelkes Krakatau Steel</div>
                <ul class="cv-list">
                  <li><strong>E-Office &amp; Covenant:</strong> Manajemen dokumen perizinan, kontrak, dan disposisi
                    surat</li>
                  <li><strong>Risk Management:</strong> Risk assessment, kontrol, dan rekapitulasi risiko</li>
                </ul>
              </div>
            </div>

            <div class="cv-entry">
              <div class="cv-entry-row">
                <span class="cv-entry-title">dibimbing.id</span>
                <span class="cv-entry-date">Feb 2024 - Jun 2024</span>
              </div>
              <div class="cv-entry-sub">Fullstack Engineer Intern &middot; Jakarta</div>
            </div>
          </section>
        </div>
      </div>

      <!-- Projects (own 2-column layout, full width) -->
      <section class="cv-section cv-projects-section">
        <h2>Projects</h2>
        <div class="cv-projects-grid">
          <div class="cv-proj-group">
            <div class="cv-proj-group-title">Publikasi Modul Odoo Store (v18)</div>
            <ul class="cv-list">
              <li><strong>Filter By Date Range:</strong> Filter list view berdasarkan rentang tanggal</li>
              <li><strong>Indonesian Public Holiday Data:</strong> Data hari libur nasional otomatis</li>
              <li><strong>Export Current List View:</strong> Export list view ke Excel</li>
            </ul>
          </div>

          <div class="cv-proj-group">
            <div class="cv-proj-group-title">Proyek Lain</div>
            <ul class="cv-list">
              <li><strong>Aplikasi Desktop Inspeksi Kain:</strong> PyQt6 terintegrasi Odoo (XML-RPC) untuk pabrik tekstil</li>
              <li><strong>Third Party Image Storage:</strong> Integrasi Seafile untuk attachment Odoo</li>
              <li><strong>Autoscaling Server (IDCloudHost):</strong> Linux, Traefik, Grafana, Prometheus</li>
              <li><strong>Odoo Module Dependency Graph:</strong> Visualisasi dependency modul Odoo dengan D3.js</li>
            </ul>
          </div>

          <div class="cv-proj-group">
            <div class="cv-proj-group-title">Open Source</div>
            <ul class="cv-list">
              <li><strong>nitrojs/nitro:</strong> Memperbaiki bug auto-generated Cloudflare worker name yang tidak
                lowercase (issue #3488, PR #3490 merged)</li>
            </ul>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.cv-screen {
  min-height: 100vh;
  background: #e5e7eb;
}

.cv-page {
  width: 210mm;
  min-height: 297mm;
  height: 297mm;
  margin: 0 auto 2rem;
  padding: 16mm;
  background: white;
  color: #1a1a1a;
  box-shadow: 0 0 12px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 11px;
  line-height: 1.4;
}

.cv-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  border-bottom: 3px solid #689a60;
  padding-bottom: 8px;
  margin-bottom: 10px;
}

.cv-name {
  font-size: 28px;
  font-weight: 700;
  margin: 0;
}

.cv-title {
  font-size: 14px;
  color: #4c7445;
  margin: 3px 0 0;
}

.cv-contact {
  text-align: right;
  font-size: 10.5px;
  color: #333;
}

.cv-summary {
  font-size: 11px;
  color: #333;
  text-align: justify;
  margin: 0 0 14px;
}

.cv-columns {
  display: flex;
  gap: 10mm;
}

.cv-col-left {
  width: 36%;
}

.cv-col-right {
  width: 64%;
}

.cv-section {
  margin-bottom: 14px;
}

.cv-section h2 {
  font-size: 12.5px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  color: #4c7445;
  border-bottom: 1px solid #d2e3cf;
  padding-bottom: 3px;
  margin: 0 0 7px;
}

.cv-entry {
  margin-bottom: 10px;
}

.cv-entry-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 6px;
}

.cv-entry-title {
  font-weight: 700;
}

.cv-entry-sub {
  color: #444;
}

.cv-entry-date {
  white-space: nowrap;
  color: #666;
  font-size: 10px;
}

.cv-skill-group {
  margin-bottom: 6px;
}

.cv-skill-label {
  font-weight: 700;
  font-size: 10.5px;
  color: #354a31;
}

.cv-skills {
  margin: 1px 0 0;
}

.cv-proj-group {
  margin: 7px 0 8px;
}

.cv-proj-group-title {
  font-weight: 700;
  font-size: 11px;
  color: #354a31;
  margin-bottom: 3px;
}

.cv-list {
  margin: 0;
  padding-left: 14px;
}

.cv-list li {
  margin-bottom: 3px;
  text-align: justify;
  text-justify: inter-word;
}

.cv-projects-section {
  margin-top: 4px;
}

.cv-projects-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  column-gap: 10mm;
}

@media print {
  @page {
    size: A4;
    margin: 0;
  }

  .no-print {
    display: none;
  }

  .cv-screen {
    background: white;
  }

  .cv-page {
    box-shadow: none;
    margin: 0;
    width: 210mm;
    height: 297mm;
  }
}
</style>
