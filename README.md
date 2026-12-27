<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Oli Ahmed Joy | Portfolio</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            brand: {
              50: '#ecfdf5',
              100: '#d1fae5',
              500: '#10b981',
              600: '#059669',
              700: '#047857',
              900: '#064e3b'
            }
          }
        }
      }
    };
  </script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', sans-serif; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300">

  <!-- Navbar -->
  <header class="sticky top-0 z-50 backdrop-blur bg-white/85 dark:bg-slate-950/85 border-b border-slate-200/80 dark:border-slate-800">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
      <a href="#" class="flex items-center gap-2.5 font-bold text-lg tracking-tight">
        <span class="w-9 h-9 rounded-lg bg-slate-900 dark:bg-brand-600 text-white flex items-center justify-center text-sm font-extrabold">OJ</span>
        <span>Oli Ahmed <span class="text-brand-600 dark:text-brand-400">Joy</span></span>
      </a>
      <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600 dark:text-slate-300">
        <a href="#about" class="hover:text-brand-600 dark:hover:text-brand-400">About</a>
        <a href="#skills" class="hover:text-brand-600 dark:hover:text-brand-400">Skills</a>
        <a href="#experience" class="hover:text-brand-600 dark:hover:text-brand-400">Experience</a>
        <a href="#education" class="hover:text-brand-600 dark:hover:text-brand-400">Education</a>
        <a href="#contact" class="hover:text-brand-600 dark:hover:text-brand-400">Contact</a>
      </nav>
      <button id="themeToggle" aria-label="Toggle Dark Mode" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-800 hover:bg-slate-100 dark:hover:bg-slate-900 text-sm">
        🌙
      </button>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative overflow-hidden bg-gradient-to-br from-brand-50/70 via-white to-slate-100 dark:from-slate-900 dark:via-slate-950 dark:to-slate-900 border-b border-slate-200/70 dark:border-slate-800">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-16 md:py-24 grid md:grid-cols-12 gap-10 items-center">
      <div class="md:col-span-7 space-y-5">
        <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-brand-100 text-brand-700 dark:bg-brand-900/50 dark:text-brand-300">
          Customer Service • Operations • Rotaract Leader
        </span>
        <p class="text-sm font-medium text-slate-500 dark:text-slate-400">Hello, I'm</p>
        <h1 class="text-4xl sm:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-white">
          Oli Ahmed Joy
        </h1>
        <p class="text-base sm:text-lg font-semibold text-brand-700 dark:text-brand-400">
          Customer Service Executive &amp; President, Rotaract Club of Dhaka Commerce College
        </p>
        <p class="text-slate-600 dark:text-slate-300 leading-relaxed max-w-2xl">
          Motivated and detail-oriented professional with hands-on customer service, sales, and operations experience. Skilled at resolving inquiries, maintaining accurate records, and leading teams with clear communication.
        </p>
        <div class="flex flex-wrap gap-3 pt-2">
          <a href="#contact" class="px-5 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 dark:bg-brand-600 dark:hover:bg-brand-500 text-white text-sm font-semibold transition">
            Contact Me
          </a>
          <a href="mailto:Oliahmedjoy955@gmail.com" class="px-5 py-3 rounded-xl border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-900 text-sm font-semibold transition">
            Send Email
          </a>
        </div>
      </div>

      <div class="md:col-span-5 flex justify-center">
        <div class="relative w-64 sm:w-72">
          <div class="aspect-square rounded-3xl bg-gradient-to-br from-slate-900 via-slate-800 to-brand-700 p-6 flex flex-col items-center justify-center text-white shadow-2xl">
            <div class="w-24 h-24 rounded-2xl bg-white/15 border border-white/25 flex items-center justify-center text-4xl font-extrabold tracking-wider">
              OJ
            </div>
            <p class="mt-4 text-sm font-semibold tracking-wide text-brand-200">Mirpur-2, Dhaka</p>
            <p class="text-xs text-slate-300 mt-1">BBA (Finance &amp; Banking)</p>
          </div>
          <div class="mt-3 sm:mt-0 sm:absolute sm:-bottom-4 sm:-left-4 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl px-4 py-3 shadow-lg">
            <p class="text-xs font-bold text-brand-700 dark:text-brand-400">President</p>
            <p class="text-xs text-slate-600 dark:text-slate-300">Rotaract Club of DCC</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- About & Personal Info -->
  <section id="about" class="max-w-6xl mx-auto px-4 sm:px-6 py-16">
    <div class="text-center mb-10">
      <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400">About Me</p>
      <h2 class="text-3xl font-extrabold mt-1">Professional Summary</h2>
    </div>

    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-6 sm:p-8 shadow-sm space-y-6">
      <p class="text-slate-600 dark:text-slate-300 leading-relaxed text-center max-w-3xl mx-auto">
        I am <strong>Oli Ahmed Joy</strong>, seeking to leverage communication, coordination, and problem-solving abilities in Customer Care and Operations roles. Fluent in both Bangla and English, with active leadership experience in Rotaract.
      </p>

      <div class="grid sm:grid-cols-3 gap-4 pt-2">
        <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/70 dark:border-slate-700">
          <p class="font-semibold text-sm text-brand-700 dark:text-brand-400">Customer Care</p>
          <p class="text-xs text-slate-600 dark:text-slate-300 mt-1">Phone, email &amp; issue resolution</p>
        </div>
        <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/70 dark:border-slate-700">
          <p class="font-semibold text-sm text-brand-700 dark:text-brand-400">Office &amp; Reporting</p>
          <p class="text-xs text-slate-600 dark:text-slate-300 mt-1">MS Word, Excel, PowerPoint, Outlook</p>
        </div>
        <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200/70 dark:border-slate-700">
          <p class="font-semibold text-sm text-brand-700 dark:text-brand-400">Leadership</p>
          <p class="text-xs text-slate-600 dark:text-slate-300 mt-1">Rotaract Club of Dhaka Commerce College</p>
        </div>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4 pt-4 border-t border-slate-200 dark:border-slate-800 text-sm">
        <div><span class="text-slate-500">Father:</span> <strong>Md. Shahidul Islam</strong></div>
        <div><span class="text-slate-500">Mother:</span> <strong>Mst. Jakiya Sultana</strong></div>
        <div><span class="text-slate-500">Date of Birth:</span> <strong>15-11-2003</strong></div>
        <div><span class="text-slate-500">Blood Group:</span> <strong>A+</strong></div>
        <div><span class="text-slate-500">Nationality:</span> <strong>Bangladeshi</strong></div>
        <div><span class="text-slate-500">Marital Status:</span> <strong>Bachelor</strong></div>
        <div class="sm:col-span-2"><span class="text-slate-500">Present Address:</span> <strong>House 01, Road 1, Block D, Mirpur-2, Dhaka 1216</strong></div>
        <div class="sm:col-span-4"><span class="text-slate-500">Permanent Address:</span> <strong>Dhaperhat, Sadullapur, Gaibandha</strong></div>
      </div>
    </div>
  </section>

  <!-- Skills -->
  <section id="skills" class="max-w-6xl mx-auto px-4 sm:px-6 py-12">
    <div class="text-center mb-10">
      <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400">Core Competencies</p>
      <h2 class="text-3xl font-extrabold mt-1">Skills &amp; Expertise</h2>
    </div>

    <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <div class="flex justify-between text-sm font-semibold mb-2"><span>Customer Service</span><span class="text-brand-600">90%</span></div>
        <div class="h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden"><div class="h-full w-[90%] bg-brand-600 rounded-full"></div></div>
      </div>
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <div class="flex justify-between text-sm font-semibold mb-2"><span>Communication</span><span class="text-brand-600">88%</span></div>
        <div class="h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden"><div class="h-full w-[88%] bg-brand-600 rounded-full"></div></div>
      </div>
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <div class="flex justify-between text-sm font-semibold mb-2"><span>Problem-Solving</span><span class="text-brand-600">86%</span></div>
        <div class="h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden"><div class="h-full w-[86%] bg-brand-600 rounded-full"></div></div>
      </div>
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <div class="flex justify-between text-sm font-semibold mb-2"><span>MS Office &amp; Email Tools</span><span class="text-brand-600">85%</span></div>
        <div class="h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden"><div class="h-full w-[85%] bg-brand-600 rounded-full"></div></div>
      </div>
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <div class="flex justify-between text-sm font-semibold mb-2"><span>Teamwork &amp; Leadership</span><span class="text-brand-600">88%</span></div>
        <div class="h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden"><div class="h-full w-[88%] bg-brand-600 rounded-full"></div></div>
      </div>
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <div class="flex justify-between text-sm font-semibold mb-2"><span>Time Management</span><span class="text-brand-600">85%</span></div>
        <div class="h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden"><div class="h-full w-[85%] bg-brand-600 rounded-full"></div></div>
      </div>
    </div>
  </section>

  <!-- Experience -->
  <section id="experience" class="max-w-6xl mx-auto px-4 sm:px-6 py-12">
    <div class="text-center mb-10">
      <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400">Career Journey</p>
      <h2 class="text-3xl font-extrabold mt-1">Work Experience</h2>
    </div>

    <div class="space-y-6">
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-6 sm:p-7">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div>
            <h3 class="text-lg font-bold">Customer Service Executive</h3>
            <p class="text-sm font-medium text-brand-700 dark:text-brand-400">Steadfast Courier Ltd.</p>
          </div>
          <span class="px-3 py-1 rounded-full text-xs font-semibold bg-brand-100 text-brand-700 dark:bg-brand-900/50 dark:text-brand-300">
            October 2024 – June 2025
          </span>
        </div>
        <ul class="list-disc list-inside text-sm text-slate-600 dark:text-slate-300 space-y-1.5">
          <li>Handled customer inquiries and delivery updates via phone and email.</li>
          <li>Resolved shipment and delivery issues promptly.</li>
          <li>Maintained accurate tracking and client records.</li>
          <li>Ensured professional and efficient customer support.</li>
        </ul>
      </div>

      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-6 sm:p-7">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div>
            <h3 class="text-lg font-bold">Sales Man</h3>
            <p class="text-sm font-medium text-brand-700 dark:text-brand-400">Sis impulse / Sisimpur Book Shop</p>
          </div>
          <span class="px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 dark:bg-slate-800 dark:text-slate-300">
            February 2024 – March 2024
          </span>
        </div>
        <ul class="list-disc list-inside text-sm text-slate-600 dark:text-slate-300 space-y-1.5">
          <li>Assisted customers in locating and selecting books with personalized recommendations.</li>
          <li>Addressed customer inquiries and resolved issues in a welcoming store environment.</li>
          <li>Built strong communication and interpersonal skills through daily customer interaction.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Education & Activities -->
  <section id="education" class="max-w-6xl mx-auto px-4 sm:px-6 py-12">
    <div class="text-center mb-10">
      <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400">Academics &amp; Leadership</p>
      <h2 class="text-3xl font-extrabold mt-1">Education &amp; Activities</h2>
    </div>

    <div class="grid md:grid-cols-3 gap-5">
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <p class="text-xs font-bold text-brand-600">2021–22 (Running)</p>
        <h3 class="font-bold mt-1">BBA (Honours)</h3>
        <p class="text-sm text-slate-600 dark:text-slate-300 mt-1">Dhaka Commerce College, Dhaka</p>
        <p class="text-xs text-slate-500 mt-2">Major: Finance and Banking</p>
      </div>
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <p class="text-xs font-bold text-brand-600">2021 • GPA 4.83</p>
        <h3 class="font-bold mt-1">HSC (Business Studies)</h3>
        <p class="text-sm text-slate-600 dark:text-slate-300 mt-1">Dhaperhat Technical and Business Management College</p>
      </div>
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
        <p class="text-xs font-bold text-brand-600">2019 • GPA 3.67</p>
        <h3 class="font-bold mt-1">SSC (Science)</h3>
        <p class="text-sm text-slate-600 dark:text-slate-300 mt-1">Ambagan High School</p>
      </div>
    </div>

    <div class="mt-6 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5 flex flex-wrap items-center justify-between gap-4">
      <div>
        <p class="text-xs font-bold uppercase text-brand-600">Activity &amp; Languages</p>
        <p class="font-semibold mt-1">President, Rotaract Club of Dhaka Commerce College</p>
      </div>
      <div class="text-sm text-slate-600 dark:text-slate-300">
        Languages: <strong>Bangla (Fluent)</strong>, <strong>English (Fluent)</strong>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="max-w-6xl mx-auto px-4 sm:px-6 py-16">
    <div class="text-center mb-10">
      <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400">Get In Touch</p>
      <h2 class="text-3xl font-extrabold mt-1">Contact Me</h2>
    </div>

    <div class="grid md:grid-cols-12 gap-6">
      <div class="md:col-span-5 space-y-4">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5 flex items-center justify-between">
          <div>
            <p class="text-xs text-slate-500">Email</p>
            <p class="font-semibold text-sm">Oliahmedjoy955@gmail.com</p>
          </div>
          <button onclick="copyText('Oliahmedjoy955@gmail.com', this)" class="px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-semibold">Copy</button>
        </div>

        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5 flex items-center justify-between">
          <div>
            <p class="text-xs text-slate-500">WhatsApp / Phone</p>
            <p class="font-semibold text-sm">01788117753</p>
          </div>
          <button onclick="copyText('01788117753', this)" class="px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 text-xs font-semibold">Copy</button>
        </div>

        <div class="bg-slate-900 text-white rounded-2xl p-5">
          <p class="text-xs text-brand-300 uppercase font-semibold">Leadership</p>
          <p class="font-bold text-base mt-1">Rotaract Club of Dhaka Commerce College</p>
          <p class="text-xs text-slate-300 mt-1">President</p>
        </div>
      </div>

      <form id="contactForm" class="md:col-span-7 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-6 space-y-4">
        <div class="grid sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold mb-1">Your Name</label>
            <input type="text" required placeholder="Enter your full name" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-transparent text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold mb-1">Email or Phone</label>
            <input type="text" required placeholder="How can I reach you?" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-transparent text-sm" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1">Subject</label>
          <input type="text" placeholder="Message subject" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-transparent text-sm" />
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1">Message</label>
          <textarea rows="4" required placeholder="Write your message here..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 bg-transparent text-sm"></textarea>
        </div>
        <button type="submit" class="w-full py-3 rounded-xl bg-slate-900 hover:bg-slate-800 dark:bg-brand-600 dark:hover:bg-brand-500 text-white text-sm font-semibold transition">
          Send Message
        </button>
        <p id="formStatus" class="text-xs text-brand-600 dark:text-brand-400 font-medium hidden"></p>
      </form>
    </div>
  </section>

  <footer class="border-t border-slate-200 dark:border-slate-800 py-6 text-center text-xs text-slate-500">
    © <span id="year"></span> Oli Ahmed Joy. All rights reserved.
  </footer>

  <script>
    const html = document.documentElement;
    const toggle = document.getElementById('themeToggle');
    toggle.addEventListener('click', () => {
      html.classList.toggle('dark');
      toggle.textContent = html.classList.contains('dark') ? '☀️' : '🌙';
    });

    document.getElementById('year').textContent = new Date().getFullYear();

    function copyText(text, btn) {
      navigator.clipboard.writeText(text);
      const old = btn.textContent;
      btn.textContent = 'Copied';
      setTimeout(() => btn.textContent = old, 1500);
    }

    document.getElementById('contactForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const status = document.getElementById('formStatus');
      status.textContent = 'Thanks! Your message preview is ready. You can also email Oliahmedjoy955@gmail.com directly.';
      status.classList.remove('hidden');
      e.target.reset();
    });
  </script>
</body>
</html>
```[cite: 1, 2, 3]
