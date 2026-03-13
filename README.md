<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rizky | Space Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;700&family=Plus+Jakarta+Sans:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; }
        .space-font { font-family: 'Space Grotesk', sans-serif; }
        .stars {
            background-image: radial-gradient(circle, #ffffff 1px, transparent 1px);
            background-size: 50px 50px;
        }
        .planet-glow {
            box-shadow: 0 0 50px rgba(168, 85, 247, 0.4);
        }
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0px); }
        }
        .floating { animation: float 4s ease-in-out infinite; }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 overflow-x-hidden">

    <!-- Navbar -->
    <nav class="fixed top-0 w-full z-50 bg-white/70 backdrop-blur-md border-b border-purple-100">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <h1 class="space-font font-bold text-2xl text-purple-600 tracking-tighter">RIZKY.SPACE</h1>
            <div class="hidden md:flex space-x-8 font-semibold text-sm">
                <a href="#home" class="hover:text-purple-500 transition">Orbit</a>
                <a href="#skills" class="hover:text-purple-500 transition">Power</a>
                <a href="#blog" class="hover:text-purple-500 transition">Logs</a>
                <a href="#projects" class="hover:text-purple-500 transition">Missions</a>
            </div>
        </div>
    </nav>

    <!-- Section 1: Intro (The Launchpad) -->
    <section id="home" class="min-h-screen flex items-center justify-center pt-20 bg-gradient-to-b from-white to-purple-50 stars">
        <div class="container mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
            <div class="text-center md:text-left">
                <span class="bg-purple-600 text-white text-xs font-bold px-3 py-1 rounded-full uppercase tracking-widest">Astronaut Ready</span>
                <h2 class="text-5xl md:text-7xl font-extrabold mt-4 text-slate-900 leading-tight">
                    Halo, Gue <span class="text-purple-600">Rizky!</span>
                </h2>
                <p class="mt-6 text-lg text-slate-600 max-w-lg leading-relaxed">
                    Fresh grad dari <span class="font-bold text-purple-700 underline underline-offset-4">SMK Cyber Media</span>. Gue bikin portfolio ini buat nunjukin "orbit" perjalanan gue di dunia IT. Siap meluncur buat bantu project-project gokil kalian!
                </p>
                <div class="mt-10 flex flex-wrap gap-4 justify-center md:justify-start">
                    <a href="#projects" class="bg-purple-600 text-white px-8 py-4 rounded-2xl font-bold hover:bg-purple-700 transition-all shadow-lg shadow-purple-200">Lihat Misi Gue</a>
                    <a href="#skills" class="border-2 border-purple-200 text-purple-600 px-8 py-4 rounded-2xl font-bold hover:bg-purple-50 transition-all">Skill Tree</a>
                </div>
            </div>
            <div class="flex justify-center relative">
                <div class="w-64 h-64 md:w-80 md:h-80 bg-purple-600 rounded-full planet-glow floating flex items-center justify-center">
                   <span class="text-white text-6xl">🪐</span>
                </div>
                <!-- Mini Planet Decor -->
                <div class="absolute top-10 right-10 w-12 h-12 bg-indigo-400 rounded-full animate-bounce"></div>
                <div class="absolute bottom-10 left-10 w-8 h-8 bg-pink-400 rounded-full floating" style="animation-delay: 1s"></div>
            </div>
        </div>
    </section>

    <!-- Section 2: Skills (The Power Source) -->
    <section id="skills" class="py-24 bg-white">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="space-font text-3xl font-bold text-purple-600">MY ENGINE POWER</h2>
                <p class="text-slate-500 mt-2 italic">Skill yang udah gue grinding selama di sekolah</p>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
                <div class="p-8 bg-purple-50 rounded-3xl border border-purple-100 hover:scale-105 transition-transform text-center">
                    <div class="text-4xl mb-4">📡</div>
                    <h3 class="font-bold text-xl">CISCO</h3>
                    <p class="text-sm text-purple-400 font-bold mt-2 leading-none">LEVEL: PRO</p>
                </div>
                <div class="p-8 bg-purple-50 rounded-3xl border border-purple-100 hover:scale-105 transition-transform text-center">
                    <div class="text-4xl mb-4">📶</div>
                    <h3 class="font-bold text-xl text-nowrap">MIKROTIK</h3>
                    <p class="text-sm text-purple-400 font-bold mt-2 leading-none">LEVEL: ADVANCED</p>
                </div>
                <div class="p-8 bg-purple-50 rounded-3xl border border-purple-100 hover:scale-105 transition-transform text-center">
                    <div class="text-4xl mb-4">🐧</div>
                    <h3 class="font-bold text-xl">DEBIAN</h3>
                    <p class="text-sm text-purple-400 font-bold mt-2 leading-none">LEVEL: MID</p>
                </div>
                <div class="p-8 bg-purple-50 rounded-3xl border border-purple-100 hover:scale-105 transition-transform text-center">
                    <div class="text-4xl mb-4">🌐</div>
                    <h3 class="font-bold text-xl">HTML</h3>
                    <p class="text-sm text-purple-400 font-bold mt-2 leading-none">LEVEL: MAX</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Section 3: Blog (Adventure Logs) -->
    <section id="blog" class="py-24 bg-purple-50 stars">
        <div class="container mx-auto px-6">
            <h2 class="space-font text-3xl font-bold text-center mb-16">SPACE LOGS (BLOG)</h2>
            <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <div class="group bg-white p-8 rounded-3xl shadow-xl shadow-purple-100 hover:bg-purple-600 hover:text-white transition-all cursor-pointer">
                    <p class="text-xs font-bold text-purple-400 group-hover:text-purple-200">Log #001 - 2026</p>
                    <h3 class="text-2xl font-bold mt-2 mb-4">Duka Belajar Jaringan</h3>
                    <p class="opacity-80 leading-relaxed">Pernah gak sih lo udah config berjam-jam tapi ping tetep RTO? Di sini gue cerita duka gue di lab...</p>
                    <div class="mt-6 flex items-center font-bold">Read Log <span class="ml-2">→</span></div>
                </div>
                <div class="group bg-white p-8 rounded-3xl shadow-xl shadow-purple-100 hover:bg-purple-600 hover:text-white transition-all cursor-pointer">
                    <p class="text-xs font-bold text-purple-400 group-hover:text-purple-200">Log #002 - 2026</p>
                    <h3 class="text-2xl font-bold mt-2 mb-4">Kenapa Cyber Media?</h3>
                    <p class="opacity-80 leading-relaxed">Alasan gue milih SMK Cyber Media dan gimana sekolah ini ngerubah mindset gue soal IT.</p>
                    <div class="mt-6 flex items-center font-bold">Read Log <span class="ml-2">→</span></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Section 4: Projects (Completed Missions) -->
    <section id="projects" class="py-24 bg-white">
        <div class="container mx-auto px-6">
            <h2 class="space-font text-3xl font-bold text-center mb-16">MISSIONS COMPLETED</h2>
            <div class="grid md:grid-cols-3 gap-8">
                <!-- Project 1 -->
                <div class="bg-white border-2 border-purple-50 p-6 rounded-3xl hover:border-purple-600 transition-all group">
                    <div class="bg-purple-100 w-16 h-16 rounded-2xl flex items-center justify-center text-3xl mb-6 group-hover:rotate-12 transition-transform">🛒</div>
                    <h3 class="text-xl font-bold mb-3 uppercase">Web Kasir</h3>
                    <p class="text-slate-500 text-sm leading-relaxed">Gue bikin sistem kasir yang sat-set-sat-set biar itung dagangan nggak pusing lagi.</p>
                </div>
                <!-- Project 2 -->
                <div class="bg-white border-2 border-purple-50 p-6 rounded-3xl hover:border-purple-600 transition-all group">
                    <div class="bg-purple-100 w-16 h-16 rounded-2xl flex items-center justify-center text-3xl mb-6 group-hover:rotate-12 transition-transform">🛠️</div>
                    <h3 class="text-xl font-bold mb-3 uppercase">Net Maintenance</h3>
                    <p class="text-slate-500 text-sm leading-relaxed">Jagain server dan jaringan biar nggak 'tumbang' pas lagi dibutuhin. Anti lag club!</p>
                </div>
                <!-- Project 3 -->
                <div class="bg-white border-2 border-purple-50 p-6 rounded-3xl hover:border-purple-600 transition-all group">
                    <div class="bg-purple-100 w-16 h-16 rounded-2xl flex items-center justify-center text-3xl mb-6 group-hover:rotate-12 transition-transform">💻</div>
                    <h3 class="text-xl font-bold mb-3 uppercase">Config Cisco</h3>
                    <p class="text-slate-500 text-sm leading-relaxed">Ngerakit topologi jaringan pake Cisco. Routing aman, VLAN lancar jaya.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 bg-slate-900 text-white text-center">
        <p class="space-font font-bold text-xl text-purple-400">RIZKY.SPACE</p>
        <p class="mt-2 text-slate-500 text-sm">© 2026 - Meluncur dari SMK Cyber Media</p>
        <div class="mt-6 flex justify-center space-x-6 grayscale hover:grayscale-0 transition">
            <span>🚀</span><span>🛸</span><span>☄️</span>
        </div>
    </footer>

</body>
</html>
