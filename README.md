# yuki-kageyama-privacy
Official privacy policy website for Yuki Kageyama, a Telegram AI companion bot for the Shadow Shinobi community.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yuki Kageyama • Privacy Policy</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&amp;family=Space+Grotesk:wght@500;600;700&amp;display=swap');
        
        :root {
            --accent: 16 185 129;
        }
        
        body {
            font-family: 'Inter', system-ui, sans-serif;
        }
        
        .heading-font {
            font-family: 'Space Grotesk', sans-serif;
        }

        .hero-bg {
            background: linear-gradient(180deg, #0a0a0a 0%, #111827 100%),
                        radial-gradient(circle at 50% 20%, rgba(16, 185, 129, 0.15) 0%, transparent 70%);
        }

        .glass {
            background: rgba(15, 23, 42, 0.75);
            backdrop-filter: blur(16px);
        }

        .nav-link {
            position: relative;
        }
        
        .nav-link:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -4px;
            left: 0;
            background-color: rgb(134 239 172);
            transition: width 0.3s ease;
        }
        
        .nav-link:hover:after {
            width: 100%;
        }

        .section-card {
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .section-card:hover {
            transform: translateY(-12px);
        }

        .neon-text {
            text-shadow: 0 0 15px rgb(134 239 172),
                        0 0 30px rgb(134 239 172 / 0.5);
        }

        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s cubic-bezier(0.25, 0.1, 0.25, 1);
        }
        
        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body class="bg-zinc-950 text-zinc-200 overflow-x-hidden">
    <!-- NAVBAR -->
    <nav class="fixed top-0 left-0 right-0 z-50 glass border-b border-zinc-800">
        <div class="max-w-6xl mx-auto px-8 py-6 flex items-center justify-between">
            <div class="flex items-center gap-4">
                <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-emerald-500 to-cyan-500 flex items-center justify-center text-3xl shadow-lg shadow-emerald-500/30">
                    🗡️
                </div>
                <div>
                    <span class="heading-font text-3xl font-bold tracking-tighter">YUKI</span>
                    <span class="heading-font text-3xl font-bold tracking-tighter text-emerald-400">KAGEYAMA</span>
                </div>
            </div>
            
            <div class="hidden md:flex items-center gap-8 text-sm font-medium">
                <a href="#hero" class="nav-link text-zinc-400 hover:text-white">Home</a>
                <a href="#policy" class="nav-link text-zinc-400 hover:text-white">Policy</a>
                <a href="#contact" class="nav-link text-zinc-400 hover:text-white">Contact</a>
            </div>

            <a href="https://t.me/" target="_blank"
               class="px-6 py-3 bg-white text-zinc-900 rounded-2xl font-semibold flex items-center gap-2 hover:bg-emerald-400 transition-colors">
                <i class="fa-brands fa-telegram"></i>
                <span>Open Bot</span>
            </a>
        </div>
    </nav>

    <!-- HERO -->
    <header id="hero" class="hero-bg min-h-screen flex items-center pt-20">
        <div class="max-w-6xl mx-auto px-8 grid md:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
                <div class="inline-flex items-center gap-3 bg-zinc-900 border border-emerald-500/30 px-6 py-3 rounded-3xl text-emerald-400 text-sm">
                    <div class="w-2 h-2 bg-emerald-400 rounded-full animate-pulse"></div>
                    LAST UPDATED JULY 08, 2026
                </div>
                
                <h1 class="heading-font text-7xl md:text-8xl font-bold tracking-tighter leading-none neon-text">
                    PRIVACY<br>SHADOW
                </h1>
                
                <p class="text-2xl text-zinc-400 max-w-lg">
                    Transparent. Secure.<br>
                    Built for those who value their digital presence.
                </p>
                
                <div class="flex items-center gap-4">
                    <a href="#policy" 
                       class="px-8 py-5 bg-emerald-500 hover:bg-emerald-600 text-black font-semibold rounded-3xl transition-all flex items-center gap-3">
                        Read Full Policy
                        <i class="fa-solid fa-arrow-down"></i>
                    </a>
                </div>
            </div>
            
            <div class="hidden md:flex justify-center">
                <div class="relative">
                    <div class="w-80 h-80 bg-gradient-to-br from-emerald-500/10 to-cyan-500/10 rounded-[4rem] flex items-center justify-center border border-emerald-500/20">
                        <div class="text-[180px] opacity-10">🗡️</div>
                    </div>
                    <div class="absolute -top-8 -right-8 bg-zinc-900 border border-emerald-400/30 rounded-3xl p-6 max-w-[220px]">
                        <div class="flex items-center gap-3 mb-4">
                            <i class="fa-solid fa-shield-halved text-emerald-400"></i>
                            <span class="font-medium">Zero-Knowledge Design</span>
                        </div>
                        <p class="text-sm text-zinc-400">Your conversations remain private. We process only what is needed to deliver intelligent responses.</p>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- POLICY CONTENT -->
    <main id="policy" class="max-w-6xl mx-auto px-8 py-20">
        <div class="flex justify-between items-end mb-16">
            <div>
                <span class="uppercase tracking-widest text-emerald-400 text-sm font-medium">Yuki Kageyama AI</span>
                <h2 class="heading-font text-5xl font-bold">Privacy Policy</h2>
            </div>
            <a href="#" onclick="window.scrollTo({top: 0, behavior: 'smooth'})" 
               class="text-sm flex items-center gap-2 text-zinc-400 hover:text-white">
                <i class="fa-solid fa-arrow-up"></i> TOP
            </a>
        </div>

        <div class="prose prose-invert max-w-none space-y-20">
            
            <!-- Introduction -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">Introduction</h3>
                <p class="text-zinc-300 text-lg leading-relaxed">
                    Welcome to Yuki Kageyama, an intelligent Telegram AI chatbot. This Privacy Policy explains how we collect, use, protect, and handle your information when you interact with our service. 
                    We are committed to transparency and respecting your privacy.
                </p>
            </section>

            <!-- About the Service -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">About Yuki Kageyama</h3>
                <p class="text-zinc-300 leading-relaxed">
                    Yuki Kageyama is an AI-powered conversational assistant available on Telegram. The Bot uses artificial intelligence to understand your messages and generate helpful, engaging responses.
                </p>
            </section>

            <!-- Information Collected -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">Information We Collect</h3>
                <div class="grid md:grid-cols-2 gap-10">
                    <div>
                        <h4 class="text-emerald-400 font-medium mb-4">From Telegram</h4>
                        <ul class="space-y-3 text-zinc-300">
                            <li>• Your Telegram User ID</li>
                            <li>• Username and profile information you make public</li>
                            <li>• Messages you send to the Bot</li>
                            <li>• Usage metadata (commands, timestamps)</li>
                        </ul>
                    </div>
                    <div>
                        <h4 class="text-emerald-400 font-medium mb-4">During AI Processing</h4>
                        <p class="text-zinc-300">Your messages are temporarily processed by our AI models to generate relevant responses. We do not store full conversation histories beyond what is needed for active sessions.</p>
                    </div>
                </div>
            </section>

            <!-- AI Processing &amp; Message Handling -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">AI Processing &amp; Message Handling</h3>
                <p class="text-zinc-300">
                    Messages you send are processed in real-time to provide intelligent replies. We use state-of-the-art AI models. Input messages are not stored permanently and are used solely for generating responses.
                </p>
            </section>

            <!-- Data Storage &amp; Retention -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">Data Storage and Retention</h3>
                <p class="text-zinc-300">
                    We retain minimal data necessary for the Bot to function. Conversation context is maintained only during active sessions. You can request complete deletion of your data at any time through the Bot.
                </p>
            </section>

            <!-- Third Parties -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">Third-Party Services</h3>
                <div class="space-y-6">
                    <div class="flex gap-6">
                        <div class="text-4xl">📡</div>
                        <div>
                            <strong class="block">Telegram</strong>
                            <p class="text-zinc-400">The Bot operates exclusively through Telegram’s Bot API. Telegram processes your messages before they reach us.</p>
                        </div>
                    </div>
                    <div class="flex gap-6">
                        <div class="text-4xl">🧠</div>
                        <div>
                            <strong class="block">AI Providers</strong>
                            <p class="text-zinc-400">We may use third-party AI inference services to generate responses. These providers process data only for the duration of the request.</p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Security -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">Security Practices</h3>
                <p class="text-zinc-300">
                    We implement industry-standard security measures to protect the data we handle. Access is strictly limited, and all processing occurs through secure channels.
                </p>
            </section>

            <!-- User Rights -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">Your Rights</h3>
                <div class="grid md:grid-cols-3 gap-6">
                    <div class="bg-black/40 rounded-2xl p-6">Access your data</div>
                    <div class="bg-black/40 rounded-2xl p-6">Request deletion</div>
                    <div class="bg-black/40 rounded-2xl p-6">Correct inaccuracies</div>
                </div>
            </section>

            <!-- Children, Cookies, Changes, etc. -->
            <section class="grid md:grid-cols-2 gap-8">
                <div class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                    <h3 class="heading-font text-2xl font-semibold mb-6">Children's Privacy</h3>
                    <p class="text-zinc-300">Yuki Kageyama is not intended for children under 13 years of age. We do not knowingly collect data from children.</p>
                </div>
                <div class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                    <h3 class="heading-font text-2xl font-semibold mb-6">Cookies &amp; Tracking</h3>
                    <p class="text-zinc-300">This privacy policy website does not use cookies. The Bot itself operates through Telegram and does not place tracking cookies on your device.</p>
                </div>
            </section>

            <!-- Final Sections -->
            <section class="section-card bg-zinc-900 border border-zinc-800 rounded-3xl p-12">
                <h3 class="heading-font text-3xl font-semibold mb-8">Changes to This Policy</h3>
                <p class="text-zinc-300">We may update this Privacy Policy occasionally. Significant changes will be communicated through the Bot or this website.</p>
            </section>

            <!-- Contact -->
            <section id="contact" class="section-card bg-gradient-to-br from-zinc-900 to-black border border-emerald-500/30 rounded-3xl p-16 text-center">
                <h3 class="heading-font text-3xl font-semibold mb-6">Contact Us</h3>
                <p class="max-w-md mx-auto text-zinc-300 mb-10">
                    For any questions regarding your privacy or this policy, please reach out directly through the Yuki Kageyama Telegram bot.
                </p>
                <a href="https://t.me/" target="_blank"
                   class="inline-flex items-center gap-4 px-10 py-6 bg-white hover:bg-emerald-100 text-zinc-950 rounded-3xl text-lg font-semibold transition-all">
                    <i class="fa-brands fa-telegram text-2xl"></i>
                    MESSAGE THE DEVELOPER
                </a>
            </section>

            <!-- Disclaimer -->
            <section class="text-center text-zinc-500 text-sm max-w-2xl mx-auto">
                <p class="italic">This Privacy Policy is provided for informational purposes. It does not create any contractual rights. Your use of Yuki Kageyama is governed by Telegram’s terms and this policy.</p>
            </section>
        </div>
    </main>

    <!-- FOOTER -->
    <footer class="bg-black py-16 border-t border-zinc-900">
        <div class="max-w-6xl mx-auto px-8 text-center">
            <div class="flex justify-center gap-8 text-2xl mb-8 opacity-30">
                <i class="fa-brands fa-telegram"></i>
                <i class="fa-solid fa-robot"></i>
            </div>
            <p class="text-zinc-500">© 2026 Yuki Kageyama AI Chatbot</p>
            <p class="text-xs text-zinc-600 mt-2">A privacy-first intelligent assistant on Telegram</p>
        </div>
    </footer>

    <script>
        // Tailwind ready
        function init() {
            // Intersection Observer for fade-in animations
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                    }
                });
            }, { threshold: 0.1 });

            document.querySelectorAll('.section-card').forEach(card => {
                observer.observe(card);
            });

            // Smooth scroll
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    if (this.getAttribute('href') !== '#') {
                        e.preventDefault();
                        const target = document.querySelector(this.getAttribute('href'));
                        if (target) target.scrollIntoView({ behavior: 'smooth' });
                    }
                });
            });
        }

        window.onload = init;
    </script>
</body>
</html>
