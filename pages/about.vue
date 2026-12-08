<script setup>
const colorMode = useColorMode();

useSeoMeta({
  title: "Falestio | About",
  description: "Always curious and excited to take on new challenges while growing along the way!"
})

const email = "falestiowork@gmail.com";
const emailCopied = ref(false);

async function copyEmail() {
  await navigator.clipboard.writeText(email);
  emailCopied.value = true;
  setTimeout(() => (emailCopied.value = false), 2000);
}

// English by default; shared state keeps the choice while navigating
const lang = useState("aboutLang", () => "en");
const t = (en, id) => (lang.value === "en" ? en : id);

const pageToc = useState("pageToc", () => null);

watchEffect(() => {
  pageToc.value = {
  links: [
    { id: "summary", text: "Summary" },
    { id: "skills", text: "Skills" },
    { id: "work-experience", text: "Work Experience", children: [
      { id: "exp-wibicon", text: "PT Wibicon Karya Indonesia" },
      { id: "exp-dibimbing", text: "dibimbing.id" },
    ] },
    { id: "education", text: "Education", children: [
      { id: "edu-binus", text: "Binus University" },
      { id: "edu-telkom", text: "Telkom University" },
    ] },
    { id: "projects", text: "Projects", children: [
      { id: "proyek-sierra", text: t("Sierra Odoo Project", "Proyek Odoo Sierra"), children: [
        { id: "sierra-sales-flutter", text: "Sales: Odoo x Flutter Sales App" },
        { id: "sierra-sales-dashboard", text: "Sales: Dashboarding" },
        { id: "sierra-ekspedisi", text: t("Expedition: Loading Order", "Ekspedisi: Surat Perintah Muat") },
        { id: "sierra-produksi-planning", text: t("Production: Production Planning", "Produksi: Production Planning") },
        { id: "sierra-produksi-oee", text: t("Production: OEE Data Input and Dashboarding", "Produksi: OEE Data Input dan Dashboarding") },
        { id: "sierra-teknik", text: t("Engineering: Maintenance & Downtime", "Teknik: Maintenance & Downtime") },
        { id: "sierra-purchasing", text: t("Purchasing: Dynamic Approval", "Purchasing: Approval Dinamis") },
        { id: "sierra-finance", text: "Finance" },
        { id: "sierra-akunting", text: t("Accounting", "Akunting") },
      ] },
      { id: "proyek-bapelkes", text: t("Bapelkes Krakatau Steel Odoo Project", "Proyek Odoo Bapelkes Krakatau Steel"), children: [
        { id: "bapelkes-eoffice", text: t("E-Office and Covenant", "E-Office dan Covenant") },
        { id: "bapelkes-risk", text: "Risk Management" },
      ] },
      { id: "modul-odoo-store", text: t("Modules on the Odoo Store", "Modul di Odoo Store"), children: [
        { id: "lain-daterange", text: t("Search by Date Range in List View", "Search by Date Range di List View") },
        { id: "lain-hariliburi", text: t("Fetch Indonesian National Holiday Data", "Fetch Data Hari Libur Nasional Indonesia") },
        { id: "lain-exportexcel", text: "Export List View to Excel" },
      ] },
      { id: "opensource", text: t("Open Source Contributions", "Kontribusi Open Source"), children: [
        { id: "lain-opensource", text: "Fix bug: Auto-Generated worker name is not lowercased" },
      ] },
      { id: "proyek-lain", text: t("Other Projects", "Proyek Lain"), children: [
        { id: "lain-pyqt", text: t("Desktop Application: Fabric Inspection Data Input", "Aplikasi Desktop: Input Data Inspeksi Kain") },
        { id: "lain-seafile", text: "Third Party Image Storage (Seafile)" },
        { id: "lain-autoscaling", text: "Server: Autoscaling IDCloudHost" },
        { id: "lain-d3", text: t("Data Visualization: Odoo Module Dependency Graph", "Visualisasi Data: Odoo Module Dependency Graph") },
      ] },
    ] },
  ],
  };
});

onBeforeUnmount(() => {
  pageToc.value = null;
});
</script>

<template>
  <div>
    <div
      class="custom-list-style border p-10 rounded border-l-gray-600 dark:border-gray-200 bg-gray-100 dark:bg-slate-800">
      <div class="flex justify-end gap-1 mb-4">
        <button v-for="code in ['en', 'id']" :key="code" type="button" @click="lang = code" :aria-pressed="lang === code"
          class="px-3 py-1 rounded border border-fruit-salad-500 text-sm font-medium uppercase"
          :class="lang === code ? 'bg-fruit-salad-500 text-white' : ''">
          {{ code }}
        </button>
      </div>

      <div class="flex items-center gap-8">
        <NuxtImg src="/img/pas-foto.jpeg" alt="pas foto" class="w-44 h-44 rounded-full object-cover object-top" />
        <div class="article">
          <h1 class="text-4xl">Falestio Hanif Al Hakim</h1>
          <h4 class="text">Odoo Developer</h4>
          <div class="flex gap-4 items-center">
            <NuxtLink to="https://www.linkedin.com/in/falestio-hanif-al-hakim-ab4610221" target="_blank">
              <PhosphorIconLinkedinLogo class="text-3xl text-fruit-salad-100 hover:bg-[#0A66C2]">
              </PhosphorIconLinkedinLogo>
            </NuxtLink>
            <button
              type="button"
              @click="copyEmail"
              class="flex items-center gap-1 hover:text-fruit-salad-300 focus:outline-none"
              title="Click to copy"
            >
              <PhosphorIconEnvelopeSimple class="text-3xl" />
              <span>{{ emailCopied ? "Copied!" : email }}</span>
            </button>
            <NuxtLink
              to="/cv"
              target="_blank"
              class="flex items-center gap-1 hover:text-fruit-salad-300 focus:outline-none"
            >
              <PhosphorIconDownloadSimple class="text-lg" />
              Download CV
            </NuxtLink>
            <NuxtLink
              to="/cv-ats"
              target="_blank"
              class="flex items-center gap-1 hover:text-fruit-salad-300 focus:outline-none"
            >
              <PhosphorIconDownloadSimple class="text-lg" />
              CV ATS
            </NuxtLink>
          </div>
        </div>
      </div>

      <!-- summary -->
      <h2 id="summary" class="text-2xl font-bold my-4">Summary</h2>
      <p class="text-lg mb-4">
        {{ t(`Odoo Developer with experience building and upgrading Odoo 14 and Odoo 18 modules for manufacturing companies. Experienced in migrating data from Odoo 10 to Odoo 18. Accustomed to developing custom modules, API integration (Flutter, XML-RPC), operational dashboards, and publishing open-source modules on the Odoo Apps Store. Also experienced on the infrastructure side (Linux, Docker, Monitoring) and in Web Development (JavaScript, Vue).`, `Odoo Developer dengan pengalaman membangun dan meng-upgrade modul Odoo 14 dan Odoo 18 untuk perusahaan manufaktur. Berpengalaman melakukan migrasi data dari Odoo 10 ke Odoo 18. Terbiasa mengembangkan modul kustom, integrasi API (Flutter, XML-RPC), dashboard operasional, dan mempublikasikan modul open-source di Odoo Apps Store. Juga berpengalaman di sisi infrastruktur (Linux, Docker, Monitoring) dan pengembangan Web Development (JavaScript, Vue).`) }} 
      </p>

      <!-- skills -->
      <h2 id="skills" class="text-2xl font-bold my-4">Skills</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
        <div>
          <h3 class="text-lg font-semibold mb-1">Odoo</h3>
          <p>{{ t(`Odoo 14, Odoo 18 · ERP customization, data migration, module development, publishing on the Odoo Apps Store`, `Odoo 14, Odoo 18 · ERP customization, data migration, module development, publikasi di Odoo Apps Store`) }}</p>
        </div>
        <div>
          <h3 class="text-lg font-semibold mb-1">Cloud &amp; Infrastructure</h3>
          <p>Linux, Docker, Traefik, Grafana, Prometheus</p>
        </div>
        <div>
          <h3 class="text-lg font-semibold mb-1">JavaScript &amp; Web</h3>
          <p>Vue.js, Nuxt 3, Tailwind CSS</p>
        </div>
        <div>
          <h3 class="text-lg font-semibold mb-1">{{ t(`Others`, `Lainnya`) }}</h3>
          <p>Python, XML-RPC, Flutter, PostgreSQL, PyQt6, Git</p>
        </div>
      </div>

      <!-- work experience -->
      <h2 id="work-experience" class="text-2xl font-bold my-4">Work Experience</h2>

      <div class="mb-4">
        <div class="grid grid-cols-[5rem_2rem_1fr] gap-2 pb-6">
          <div class="flex justify-center">
            <NuxtImg class="w-20 h-16" src="/img/wibicon-logo.png" />
          </div>
          <div class="relative flex justify-center">
            <div class="absolute left-1/2 -translate-x-1/2 top-3 w-px bg-fruit-salad-300" style="height: calc(100% + 1.5rem)"></div>
            <span class="relative z-10 mt-1 w-4 h-4 rounded-full bg-fruit-salad-300 ring-4 ring-gray-100 dark:ring-slate-800"></span>
          </div>
          <div>
            <h2 id="exp-wibicon" class="text-xl">PT Wibicon Karya Indonesia</h2>
            <h3 class="text-lg">Odoo Developer - Remote</h3>
            <p>{{ t(`Feb 2026 - Jan 2027 (1 year)`, `Feb 2026 - Jan 2027 (1 tahun)`) }}</p>
          </div>
        </div>

        <div class="grid grid-cols-[5rem_2rem_1fr] gap-2 pb-6">
          <div></div>
          <div class="relative flex justify-center">
            <div class="absolute left-1/2 -translate-x-1/2 top-3 w-px bg-fruit-salad-300" style="height: calc(100% + 1.5rem)"></div>
            <span class="relative z-10 mt-1 w-4 h-4 rounded-full bg-fruit-salad-300 ring-4 ring-gray-100 dark:ring-slate-800"></span>
          </div>
          <div>
            <h3 class="text-lg">Odoo Developer</h3>
            <p>{{ t(`Jan 2025 - Jan 2026 (1 year)`, `Jan 2025 - Jan 2026 (1 tahun)`) }}</p>
          </div>
        </div>

        <div class="grid grid-cols-[5rem_2rem_1fr] gap-2">
          <div class="flex justify-center">
            <NuxtImg class="w-20 h-20" src="/img/dibimbing.png" />
          </div>
          <div class="flex justify-center">
            <span class="relative z-10 mt-1 w-4 h-4 rounded-full bg-fruit-salad-300 ring-4 ring-gray-100 dark:ring-slate-800"></span>
          </div>
          <div>
            <h2 id="exp-dibimbing" class="text-xl">dibimbing.id</h2>
            <h3 class="text-lg">Fullstack Engineer Intern</h3>
            <p>Feb 2024 - Jun 2024 · 5 Months</p>
            <p class="text-sm">Jakarta · OnSite</p>
          </div>
        </div>
      </div>

      <!-- education -->
      <h2 id="education" class="text-2xl font-bold my-4">Education</h2>

      <div class="mb-4">
        <div class="grid grid-cols-[5rem_2rem_1fr] gap-2 pb-6">
          <div class="flex justify-center">
            <NuxtImg class="w-20 h-18" v-if="colorMode.preference == 'light'" src="/img/logo-binus.png" />
            <NuxtImg class="w-20 h-20" v-if="colorMode.preference == 'dark'" src="/img/logo-binus-dark.png" />
          </div>
          <div class="relative flex justify-center">
            <div class="absolute left-1/2 -translate-x-1/2 top-3 w-px bg-fruit-salad-300" style="height: calc(100% + 1.5rem)"></div>
            <span class="relative z-10 mt-1 w-4 h-4 rounded-full bg-fruit-salad-300 ring-4 ring-gray-100 dark:ring-slate-800"></span>
          </div>
          <div>
            <h3 id="edu-binus" class="text-xl">Binus University</h3>
            <p>S1 Infomation System (Sistem Informasi)</p>
            <p class="text-sm">{{ t(`2025 - Present`, `2025 - Sekarang`) }}</p>
          </div>
        </div>

        <div class="grid grid-cols-[5rem_2rem_1fr] gap-2">
          <div class="flex justify-center">
            <NuxtImg class="w-20 h-20" v-if="colorMode.preference == 'light'" src="/img/logo-telu-light.png" />
            <NuxtImg class="w-20 h-20" v-if="colorMode.preference == 'dark'" src="/img/logo-telu-dark.png" />
          </div>
          <div class="flex justify-center">
            <span class="relative z-10 mt-1 w-4 h-4 rounded-full bg-fruit-salad-300 ring-4 ring-gray-100 dark:ring-slate-800"></span>
          </div>
          <div>
            <h3 id="edu-telkom" class="text-xl">Telkom University</h3>
            <p>D3 Infomation System (Sistem Informasi)</p>
            <p class="text-sm">2021 - 2024</p>
          </div>
        </div>
      </div>

      <h2 id="portfolio" class="text-2xl font-bold my-4">Portfolio</h2>
      
      <div>
        <!-- Sierra -->
        <div id="proyek-sierra" class="mb-10">
          <h3 class="text-2xl text-fruit-salad-300 mb-3">{{ t(`Odoo Project for the Sierra Bottled Drinking Water Factory`, `Proyek Odoo Pabrik Air Minum Dalam Kemasan Sierra`) }}</h3>

          <p class="text-xl mb-4">
            {{ t(`A project to upgrade Odoo 10 to Odoo 18, involving code conversion from Odoo 10 to Odoo 18, data migration, and the improvement and addition of features. The modules developed involve all factory departments.`, `Proyek untuk upgrade Odoo 10 ke Odoo 18, melibatkan konversi kode Odoo 10 ke Odoo 18, migrasi data, dan peningkatan serta penambahan fitur. Modul-modul yang dikembangkan melibatkan seluruh departemen pabrik.`) }}
          </p>
          
          <ImageGallery
            :images="[
              { src: '/about-img/sierra-ekspedisi.jpeg', caption: t('Expedition', 'Ekspedisi') },
              { src: '/about-img/sierra-hr1.png', caption: 'HR' },
              { src: '/about-img/sierra-hr2.png', caption: 'HR' },
              { src: '/about-img/sierra-qc.jpeg', caption: 'QC' },
              { src: '/about-img/sierra-teknik.jpeg', caption: t('Engineering', 'Teknik') },
            ]"
          />

          
          <ProjectSection
            :images="[
              { src: '/about-img/sales1.png', caption: t('Sales mobile app home with a summary of today visits and orders', 'Beranda aplikasi mobile sales dengan ringkasan kunjungan dan order hari ini') },
              { src: '/about-img/sales2.png', caption: t('Customer visit check-in with GPS location tracking', 'Check-in kunjungan customer dengan pelacakan lokasi GPS') },
              { src: '/about-img/sales3.png', caption: t('Shopping cart for product order input', 'Keranjang belanja untuk input pesanan produk') },
              { src: '/about-img/sales4.png', caption: t('List of daily orders created by sales', 'Daftar order harian yang dibuat sales') },
              { src: '/about-img/sales5.png', caption: t('Sales Order detail in Odoo synchronized from the mobile app', 'Detail Sales Order di Odoo hasil sinkronisasi dari aplikasi mobile') },
              { src: '/about-img/sales6.png', caption: t('Location map of all visited customers', 'Peta lokasi seluruh customer yang dikunjungi') },
              { src: '/about-img/sales7.png', caption: t('New customer data input form', 'Form input data pelanggan baru') },
            ]"
            imageAlt="Sales: Odoo x Flutter Sales App"
          >
            <h4 id="sierra-sales-flutter" class="text-xl font-semibold mb-1">Sales: Odoo x Flutter Sales App</h4>
            <p class="mb-2">{{ t(`A mobile application using Flutter, integrated with Odoo to meet the needs of sales, namely:`, `Aplikasi mobile menggunakan Flutter yang terintegrasi dengan Odoo untuk memenuhi kebutuhan sales yaitu:`) }}</p>
            <ul class="mb-2">
              <li>{{ t(`Input new orders`, `Input pesanan baru`) }}</li>
              <li>{{ t(`Input new customers`, `Input pelanggan baru`) }}</li>
              <li>{{ t(`Check in and check out during visits (with photo and coordinate features)`, `Check in dan check out saat kunjungan (ada fitur foto dan koordinat)`) }}</li>
              <li>{{ t(`Collect payments`, `Melakukan penagihan`) }}</li>
            </ul>
            <p>{{ t(`Integration with Odoo is done by creating a dedicated module containing all the endpoints needed by mobile in the form of controllers, while the Flutter application simply calls those endpoints.`, `Integrasi dengan Odoo dilakukan dengan membuat modul khusus yang berisikan semua endpoint yang dibutuhkan mobile dalam bentuk controller, sedangkan aplikasi Flutter cukup memanggil endpoint tersebut.`) }}</p>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/dash_sales1.png', caption: 'Dashboard Sales' },
              { src: '/about-img/dash_sales2.png', caption: 'Dashboard Sales' },
              { src: '/about-img/dash_sales3.png', caption: 'Dashboard Sales' },
              { src: '/about-img/dash_sales4.png', caption: 'Dashboard Sales' },
              { src: '/about-img/dash_sales5.png', caption: 'Dashboard Sales' },
              { src: '/about-img/dash_piutang1.png', caption: t('Receivables Dashboard', 'Dashboard Piutang') },
              { src: '/about-img/dash_piutang2.png', caption: t('Receivables Dashboard', 'Dashboard Piutang') },
              { src: '/about-img/dash_piutang3.png', caption: t('Receivables Dashboard', 'Dashboard Piutang') },
            ]"
            imageAlt="Sales: Dashboarding"
          >
            <h4 id="sierra-sales-dashboard" class="text-xl font-semibold mb-1">Sales: Dashboarding</h4>
            <p class="mb-2">{{ t(`Creation of several sales-related dashboards`, `Pembuatan beberapa dashboard terkait penjualan`) }}</p>
            <ul>
              <li>Dashboard Sales</li>
              <li>{{ t(`Receivables Dashboard`, `Dashboard Piutang`) }}</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/dashspm1.png', caption: t('Loading Order', 'Surat Perintah Muat') },
              { src: '/about-img/dashspm2.png', caption: t('Loading Order', 'Surat Perintah Muat') },
              { src: '/about-img/dashspm3.png', caption: t('Loading Order', 'Surat Perintah Muat') },
              { src: '/about-img/dashspm4_print.png', caption: t('Print Loading Order', 'Print Surat Perintah Muat') },
              { src: '/about-img/dashspm5.png', caption: t('Loading Order', 'Surat Perintah Muat') },
              { src: '/about-img/dashdist1.png', caption: t('Distribution Dashboard', 'Dashboard Distribusi') },
              { src: '/about-img/dashdist2.png', caption: t('Distribution Dashboard', 'Dashboard Distribusi') },
            ]"
            imageAlt="Ekspedisi: Surat Perintah Muat dan Dashboarding"
          >
            <h4 id="sierra-ekspedisi" class="text-xl font-semibold mb-1">{{ t(`Expedition: Loading Order and Dashboarding`, `Ekspedisi: Surat Perintah Muat dan Dashboarding`) }}</h4>
            <p class="mb-2">{{ t(`Addition of a loading order flow between the process of creating a DO from an SO, and displaying DO data on the distribution dashboard`, `Penambahan alur surat perintah muat diantara proses pembuatan DO dari SO dan menampilkan data DO pada dashboard distribusi`) }}</p>
            <p class="italic">{{ t(`Sales Order → Loading Order → Delivery Order → Distribution Dashboard`, `Sales Order → Surat Perintah Muat → Delivery Order → Dashboard Distribusi`) }}</p>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/prodplanning0.png', caption: t('Production planning dashboard per machine as a Gantt chart', 'Dashboard planning produksi per mesin dalam bentuk Gantt chart') },
              { src: '/about-img/prodplanning1.png', caption: t('Production planning detail: warehouse capacity and demand period', 'Detail perencanaan produksi: kapasitas gudang dan demand period') },
              { src: '/about-img/prodplanning2.png', caption: t('List of product demands to be made into Manufacturing Orders', 'Daftar permintaan produk untuk dibuatkan Manufacturing Order') },
              { src: '/about-img/prodplanning3.png', caption: t('Planning lines with schedule, machine, and create MO button', 'Planning lines dengan jadwal, mesin, dan tombol buat MO') },
            ]"
            imageAlt="Produksi: Production Planning"
          >
            <h4 id="sierra-produksi-planning" class="text-xl font-semibold mb-1">Production Planning</h4>
            <p>{{ t(`Creation of a production planning module to schedule the bottled drinking water production process, so that the allocation of lines and production time is more structured.`, `Pembuatan modul perencanaan produksi untuk menjadwalkan proses produksi air minum dalam kemasan, sehingga alokasi lini dan waktu produksi lebih terstruktur.`) }}</p>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/prodoee.png', caption: t('OEE and asset utilization calculation on a Manufacturing Order', 'Perhitungan OEE dan asset utilization pada Manufacturing Order') },
              { src: '/about-img/prodoeedash1.png', caption: t('Daily OEE dashboard per production line', 'Dashboard OEE harian per production line') },
              { src: '/about-img/prodoeedash2.png', caption: t('OEE summary per machine and overall average OEE', 'Ringkasan OEE per mesin dan rata-rata OEE keseluruhan') },
              { src: '/about-img/prodoeedash3.png', caption: t('Monthly downtime and production output recap per item', 'Rekap downtime dan hasil produksi bulanan per item') },
              { src: '/about-img/prodoeedash4.png', caption: t('OEE grand summary per machine/item', 'Grand summary OEE per mesin/item') },
            ]"
            imageAlt="Produksi: OEE Data Input dan Dashboarding"
          >
            <h4 id="sierra-produksi-oee" class="text-xl font-semibold mb-1">{{ t(`OEE Data Input and Dashboarding`, `OEE Data Input dan Dashboarding`) }}</h4>
            <p class="mb-2">{{ t(`Addition of OEE (Overall Equipment Effectiveness), QC, and Scrap data input on each production process, as well as daily and monthly dashboards to monitor production performance.`, `Penambahan input data OEE (Overall Equipment Effectiveness), QC, dan Scrap pada tiap proses produksi, serta dashboard harian dan bulanan untuk memonitor performa produksi.`) }}</p>
            <ul>
              <li>{{ t(`Input OEE information`, `Input informasi OEE`) }}</li>
              <li>Input QC</li>
              <li>Input Scrap</li>
              <li>{{ t(`Daily Dashboard`, `Dashboard Harian`) }}</li>
              <li>{{ t(`Monthly Dashboard`, `Dashboard Bulanan`) }}</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/maintenancerequest.png', caption: 'Maintenance Request' },
              { src: '/about-img/maintenancedashboard.png', caption: 'Maintenance Dashboard' },
              { src: '/about-img/maintenancedowntimedash.png', caption: 'Downtime Dashboard' },
              { src: '/about-img/maintenancedowntimedash2.png', caption: 'Downtime Dashboard' },
            ]"
            imageAlt="Teknik: Maintenance Request dan Production Downtime"
          >
            <h4 id="sierra-teknik" class="text-xl font-semibold mb-1">{{ t(`Engineering: Maintenance Request and Production Downtime`, `Teknik: Maintenance Request dan Production Downtime`) }}</h4>
            <ul>
              <li>Maintenance Request</li>
              <li>Maintenance Dashboard</li>
              <li>Downtime Dashboard</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/approvaltemplate.png', caption: t('Approval level template configuration for Purchase Orders', 'Konfigurasi template approval level untuk Purchase Order') },
              { src: '/about-img/approvaltemplatecost.png', caption: t('Approval rules based on estimated purchase value', 'Aturan approval berdasarkan estimasi nilai pembelian') },
              { src: '/about-img/approvalformview.png', caption: t('Approval status on the Purchase Order form', 'Status approval pada form Purchase Order') },
            ]"
            imageAlt="Purchasing: Approval Dinamis"
          >
            <h4 id="sierra-purchasing" class="text-xl font-semibold mb-1">{{ t(`Purchasing: Dynamic Approval`, `Purchasing: Approval Dinamis`) }}</h4>
            <p>{{ t(`Before a purchase order can be confirmed it must go through approval stages first, and the approval order can be edited and can use several conditions.`, `Sebelum purchase order dapat di-confirm harus melalui tahapan approval dulu, dan urutan approval dapat diedit serta dapat menggunakan beberapa kondisi.`) }}</p>
          </ProjectSection>

          <ProjectSection
            :images="[{ src: '/about-img/dashboardforecast.png', caption: 'Dashboard cashflow forecast' }]"
            imageAlt="Finance"
          >
            <h4 id="sierra-finance" class="text-xl font-semibold mb-1">Finance</h4>
            <ul>
              <li>{{ t(`Cashflow forecast report`, `Laporan cashflow forecast`) }}</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/accountcashflow.png', caption: t('Balance sheet and cash flow comparison report', 'Laporan perbandingan neraca dan arus kas') },
              { src: '/about-img/accountcashflow2.png', caption: t('Cashflow statement report configuration', 'Konfigurasi laporan cashflow statement') },
            ]"
            imageAlt="Akunting"
          >
            <h4 id="sierra-akunting" class="text-xl font-semibold mb-1">{{ t(`Accounting`, `Akunting`) }}</h4>
            <ul>
              <li>{{ t(`Cashflow statement report`, `Laporan cashflow statement`) }}</li>
              <li>Asset management</li>
            </ul>
          </ProjectSection>
        </div>

        <!-- Bapelkes Krakatau Steel -->
        <div id="proyek-bapelkes" class="mb-10">
          <h3 class="text-2xl text-fruit-salad-300 mb-3">{{ t(`Bapelkes Krakatau Steel Odoo Project - Office Module`, `Proyek Odoo Bapelkes Krakatau Steel - Modul Office`) }}</h3>

          <p class="text-xl mb-4">
            {{ t(`Took part in the ERP project for Bapelkes Krakatau Steel. I was assigned to work on the E-Office, Covenant, and Risk Management modules.`, `Ikut serta dalam proyek ERP untuk Bapelkes Krakatau Steel. Saya mendapat bagian mengerjakan modul E-Office, Covenant, dan Risk Management.`) }}
          </p>

          <ProjectSection
            :images="[
              { src: '/about-img/covenant1.png', caption: t('Covenant Dashboard: review status and documents per type', 'Dashboard Covenant: status review dan dokumen per jenis') },
              { src: '/about-img/covenant2.png', caption: t('Early Warning System for document validity periods', 'Early Warning System untuk masa berlaku dokumen') },
              { src: '/about-img/covenant3.png', caption: t('Covenant request document approval flow', 'Alur approval dokumen permohonan Covenant') },
            ]"
            imageAlt="E-Office dan Covenant"
          >
            <h4 id="bapelkes-eoffice" class="text-xl font-semibold mb-1">{{ t(`E-Office and Covenant`, `E-Office dan Covenant`) }}</h4>
            <ul>
              <li>{{ t(`Input of requests for permit documents, deeds, contracts, legal opinions, decrees`, `Input permohonan dokumen perizinan, akta, kontrak, legal opinion, SK`) }}</li>
              <li>{{ t(`Management of requests for permit documents, deeds, contracts`, `Pengelolaan permohonan dokumen perizinan, akta, kontrak`) }}</li>
              <li>{{ t(`Monitoring of validity periods and archives of agreement, contract, and permit documents`, `Monitoring masa berlaku dan arsip dokumen perjanjian, kontrak, perizinan`) }}</li>
              <li>{{ t(`Disposition of incoming and outgoing letters`, `Disposisi surat masuk dan keluar`) }}</li>
              <li>{{ t(`Management of meetings and minutes`, `Pengelolaan rapat dan notulensi`) }}</li>
              <li>{{ t(`Management of board activities`, `Pengelolaan kegiatan pengurus`) }}</li>
            </ul>
            <h4 id="bapelkes-risk" class="text-xl font-semibold mb-1">Risk Management</h4>
            <ul>
              <li>Risk Assessment</li>
              <li>{{ t(`Risk Control`, `Risk Kontrol`) }}</li>
              <li>{{ t(`Risk Recapitulation`, `Rekapitulasi Risk`) }}</li>
            </ul>
          </ProjectSection>

        </div>

        <!-- Modul di Odoo Store -->
        <div id="modul-odoo-store" class="mb-10">
          <h3 class="text-2xl text-fruit-salad-300 mb-3">{{ t(`Modules on the Odoo Store`, `Modul di Odoo Store`) }}</h3>

          <ProjectSection
            :images="[
              { src: '/about-img/daterangethumb.png', caption: t('Filter By Date Range module page on the Odoo Apps Store', 'Halaman modul Filter By Date Range di Odoo Apps Store') },
              { src: '/about-img/daterange1.png', caption: t('Filtering the invoice list by date range and amount', 'Filter list invoice berdasarkan rentang tanggal dan jumlah') },
              { src: '/about-img/daterange2.png', caption: t('Date filter condition in list view', 'Kondisi filter tanggal pada list view') },
            ]"
            imageAlt="Search by Date Range di List View"
          >
            <h4 id="lain-daterange" class="text-xl font-semibold mb-1">{{ t(`Search by Date Range in List View`, `Search by Date Range di List View`) }}</h4>

            <NuxtLink to="https://apps.odoo.com/apps/modules/18.0/filter_by_date_range" target="_blank"
              class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline mb-2">
              <span class="flex items-center gap-1">
                Odoo Store
                <PhosphorIconArrowUpRight />
              </span>
            </NuxtLink>

            <p>{{ t(`Enables filtering a date range in list view through a simple UI`, `Memungkinkan melakukan filter range tanggal di list view melalui UI yang simpel`) }}</p>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/holidaythumb.png', caption: t('Indonesian Public Holiday Data module page on the Odoo Apps Store', 'Halaman modul Indonesian Public Holiday Data di Odoo Apps Store') },
              { src: '/about-img/holiday2.png', caption: t('Module dependency on Time Off (hr_holidays)', 'Dependency modul pada Time Off (hr_holidays)') },
              { src: '/about-img/holiday3.png', caption: t('Public Holidays menu in the Time Off app', 'Menu Public Holidays pada aplikasi Time Off') },
              { src: '/about-img/holiday4.png', caption: t('Button and form to fetch national holiday data', 'Tombol dan form untuk mengambil data hari libur nasional') },
              { src: '/about-img/holiday5.png', caption: t('National holiday data successfully added to Odoo', 'Data hari libur nasional berhasil ditambahkan ke Odoo') },
            ]"
            imageAlt="Fetch Data Hari Libur Nasional Indonesia"
          >
            <h4 id="lain-hariliburi" class="text-xl font-semibold mb-1">
              {{ t(`Fetch Indonesian National Holiday Data`, `Fetch Data Hari Libur Nasional Indonesia`) }}
            </h4>

            <NuxtLink to="https://apps.odoo.com/apps/modules/18.0/get_indonesian_public_holiday_data" target="_blank"
              class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline mb-2">
              <span class="flex items-center gap-1">
                Odoo Store
                <PhosphorIconArrowUpRight />
              </span>
            </NuxtLink>

            <p class="mb-2">{{ t(`Fetches Indonesian national holiday data for the Odoo calendar using an external holiday API.`, `Mengambil data hari libur nasional Indonesia untuk kalender Odoo menggunakan API hari libur external.`) }}</p>
            <ul>
              <li>Odoo 18</li>
              <li>{{ t(`Integration of an external data source into Odoo`, `Integrasi sumber data external ke Odoo`) }}</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/exportlistthumb.png', caption: t('Export Current List View module page on the Odoo Apps Store', 'Halaman modul Export Current List View di Odoo Apps Store') },
              { src: '/about-img/exportlist1.png', caption: t('Button to export the employee list view to Excel', 'Tombol export list view karyawan ke Excel') },
              { src: '/about-img/exportlist2.png', caption: t('Result of exporting data to an Excel file', 'Hasil export data ke file Excel') },
            ]"
            imageAlt="Export List View to Excel"
          >
            <h4 id="lain-exportexcel" class="text-xl font-semibold mb-1">Export List View to Excel</h4>

            <NuxtLink to="https://apps.odoo.com/apps/modules/18.0/export_current_list" target="_blank"
              class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline mb-2">
              <span class="flex items-center gap-1">
                Odoo Store
                <PhosphorIconArrowUpRight />
              </span>
            </NuxtLink>

            <p>{{ t(`Export the data currently shown in list view to Excel`, `Export data yang muncul di list view sekarang ke Excel`) }}</p>
          </ProjectSection>
        </div>

        <!-- Kontribusi Open Source -->
        <div id="opensource" class="mb-10">
          <h3 class="text-2xl text-fruit-salad-300 mb-3">{{ t(`Open Source Contributions`, `Kontribusi Open Source`) }}</h3>

          <ProjectSection
            :images="[
              { src: '/about-img/contributor.png', caption: t('Nitro v2.12.3 release notes listing the contribution by Falestio', 'Release notes Nitro v2.12.3 mencantumkan kontribusi Falestio') },
              { src: '/about-img/opensourceissue1.png', caption: t('Reported issue #3488 regarding the Cloudflare worker name', 'Issue #3488 yang dilaporkan terkait nama worker Cloudflare') },
              { src: '/about-img/opensourceissue2.png', caption: t('Deploy error log caused by the auto-generated worker name not being lowercase', 'Log error deploy akibat auto-generated worker name tidak lowercase') },
              { src: '/about-img/opensourcepr.png', caption: t('Merged pull request #3490 fixing the bug', 'Pull request #3490 perbaikan bug yang telah di-merge') },
            ]"
            imageAlt="Fix bug: Auto-Generated worker name is not lowercased"
          >
            <h4 id="lain-opensource" class="text-xl font-semibold mb-1">
              Fix bug: Auto-Generated worker name is not lowercased
            </h4>
            <p class="mb-2">{{ t(`Contribution to the Nitro open source project (nitrojs/nitro).`, `Kontribusi pada proyek open source Nitro (nitrojs/nitro).`) }}</p>

            <div class="flex flex-col gap-1">
              <NuxtLink to="https://github.com/nitrojs/nitro/issues/3488" target="_blank"
                class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline">
                <span class="flex items-center gap-1">
                  Issue #3488
                  <PhosphorIconArrowUpRight />
                </span>
              </NuxtLink>

              <NuxtLink to="https://github.com/nitrojs/nitro/pull/3490" target="_blank"
                class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline">
                <span class="flex items-center gap-1">
                  PR #3490
                  <PhosphorIconArrowUpRight />
                </span>
              </NuxtLink>
            </div>
          </ProjectSection>
        </div>

        <!-- Proyek Lain -->
        <div id="proyek-lain">
          <h3 class="text-2xl text-fruit-salad-300 mb-3">{{ t(`Other Projects`, `Proyek Lain`) }}</h3>

          <ProjectSection
            :images="[
              { src: '/about-img/inspeksi1.jpeg', caption: t('View of the fabric roll inspection input app', 'Tampilan aplikasi input inspeksi roll kain') },
              { src: '/about-img/inspeksi2.jpeg', caption: t('An operator using the app on the production floor', 'Petugas menggunakan aplikasi di lantai produksi') },
              { src: '/about-img/inspeksi3.jpeg', caption: t('The team testing the app on a fabric inspection machine', 'Tim melakukan uji coba aplikasi pada mesin inspeksi kain') },
            ]"
            imageAlt="Aplikasi Desktop: Input Data Inspeksi Kain Terintegrasi Odoo ERP">
            <h4 id="lain-pyqt" class="text-xl font-semibold mb-1">
              {{ t(`Desktop Application: Fabric Inspection Data Input Integrated with Odoo ERP`, `Aplikasi Desktop: Input Data Inspeksi Kain Terintegrasi Odoo ERP`) }}
            </h4>

            <NuxtLink to="https://drive.google.com/file/d/1ZCmEYt9rGg7JHlrvZdH3EODVxSq8WA7T/view?usp=sharing"
              target="_blank"
              class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline mb-2">
              <span class="flex items-center gap-1">
                {{ t(`Documentation`, `Dokumentasi`) }}
                <PhosphorIconArrowUpRight />
              </span>
            </NuxtLink>

            <p class="mb-2">{{ t(`This application is installed in a textile factory in Bandung. It aims to simplify the process of inputting fabric inspection data before the fabric leaves the factory to be sold. The data entered is the amount of fabric, the list of fabric defects, and fabric defect details. After the fabric has been inspected, the final step is printing a barcode containing information about that fabric.`, `Aplikasi ini dipasang di salah satu pabrik tekstil di Bandung. Bertujuan mempermudah proses input data inspeksi kain sebelum keluar pabrik untuk dijual. Data yang diinput adalah jumlah kain, daftar cacat kain, dan detail cacat kain. Setelah kain selesai diinspeksi langkah akhir adalah melakukan print barcode yang berisikan informasi terkait kain tersebut.`) }}</p>
            <ul>
              <li>PyQT6 (Python)</li>
              <li>Odoo External API (XML-RPC)</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/odooseafile1.png', caption: t('Image attachments stored in Seafile through Odoo chatter', 'Attachment gambar tersimpan di Seafile melalui chatter Odoo') },
              { src: '/about-img/odooseafile2.png', caption: t('File storage folder structure in Seafile', 'Struktur folder penyimpanan file di Seafile') },
              { src: '/about-img/odooseafile3.png', caption: t('Seafile account connection configuration in Odoo Settings', 'Konfigurasi koneksi akun Seafile di Odoo Settings') },
            ]"
            imageAlt="Third Party Image Storage (Seafile)"
          >
            <h4 id="lain-seafile" class="text-xl font-semibold mb-1">Third Party Image Storage (Seafile)</h4>
            <p class="mb-2">{{ t(`Enables storing images in external storage, including images uploaded from`, `Memungkinkan penyimpanan gambar ke storage external, meliputi gambar yang diupload dari`) }}</p>
            <ul>
              <li>{{ t(`Attachments in chatter`, `Attachment di chatter`) }}</li>
              <li>{{ t(`Attachments in HTML fields`, `Attachment di field HTML`) }}</li>
              <li>{{ t(`A custom widget for creating external image fields`, `Widget khusus untuk membuat field gambar external`) }}</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/img/linux-traefik-grafana-prometheus-idcloudhost.png', caption: t('The Linux, Traefik, Grafana, Prometheus, and IDCloudHost stack used', 'Stack Linux, Traefik, Grafana, Prometheus, dan IDCloudHost yang digunakan') },
            ]"
            imageAlt="Server: Implementasi Autoscaling Manual untuk Server IDCloudHost">
            <h4 id="lain-autoscaling" class="text-xl font-semibold mb-1">
              {{ t(`Server: Manual Autoscaling Implementation for IDCloudHost Servers`, `Server: Implementasi Autoscaling Manual untuk Server IDCloudHost`) }}
            </h4>

            <NuxtLink to="/blog/autoscaling-pada-idcloudhost-menggunakan-grafana-traefik"
              class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline mb-2">
              <span class="flex items-center gap-1">
                Article
                <PhosphorIconArrowUpRight />
              </span>
            </NuxtLink>

            <p class="mb-2">
              {{ t(`Developed an autoscaling feature for servers on IDCloudHost. Automatically adds new virtual machines in response to increasing traffic. Automatically removes virtual machines in response to decreasing traffic.`, `Mengembangkan fitur autoscalling untuk server pada IDCloudHost. Menambahkan virtual machine baru secara otomatis sebagai response trafik yang meningkat. Menghapus virtual machine secara otomatis sebagai respon trafik yang menurun.`) }}
            </p>
            <ul>
              <li>{{ t(`Virtual Machine administration using Linux`, `Administrasi Virtual Machine menggunakan Linux`) }}</li>
              <li>{{ t(`Traefik as API Gateway and Load Balancer`, `Traefik sebagai API Gateway dan Load Balancer`) }}</li>
              <li>{{ t(`Prometheus and Grafana for monitoring and Alerting`, `Prometheus dan Grafana untuk monitoring dan Alerting`) }}</li>
              <li>{{ t(`IDCloudHost API to modify virtual machines`, `API IDCloudHost untuk memodifikasi virtual machines`) }}</li>
            </ul>
          </ProjectSection>

          <ProjectSection
            :images="[
              { src: '/about-img/module-highlighting.png', caption: t('Odoo module dependency graph visualization with highlighting', 'Visualisasi graph dependency modul Odoo dengan fitur highlighting') },
            ]"
            imageAlt="Visualisasi Data: Odoo Module Dependency Graph">
            <h4 id="lain-d3" class="text-xl font-semibold mb-1">
              {{ t(`Data Visualization: Odoo Module Dependency Graph`, `Visualisasi Data: Odoo Module Dependency Graph`) }}
            </h4>
            <NuxtLink to="https://github.com/Falestio/odoo-dependency-network" target="_blank"
              class="inline-block text-fruit-salad-300 hover:text-fruit-salad-700 font-medium hover:underline mb-2">
              <span class="flex items-center gap-1">
                Github Repo
                <PhosphorIconArrowUpRight />
              </span>
            </NuxtLink>
            <p class="mb-2">{{ t(`A data visualization application for the dependency relationships between Odoo modules. Useful for simplifying Odoo migration to the latest version and understanding the overall ERP structure.`, `Aplikasi visualisasi data untuk hubungan dependency antar modul Odoo. Berguna untuk memermudah migrasi Odoo ke versi terbaru dan memahami struktur keseluruhan ERP.`) }}</p>
            <ul>
              <li>Node Scripts to get module dependency data</li>
              <li>D3.js for visualization</li>
            </ul>
          </ProjectSection>
        </div>
      </div>
    </div>
  </div>
</template>
