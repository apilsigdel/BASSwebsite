---
layout: default
title: Home
---

<section class="relative bg-white pt-40 pb-32 overflow-hidden border-b border-slate-100">
    <div class="absolute inset-0 z-0 opacity-[0.05] pointer-events-none" style="background-image: linear-gradient(#32397d 1px, transparent 1px), linear-gradient(90deg, #32397d 1px, transparent 1px); background-size: 50px 50px;"></div>
    
    <div class="max-w-7xl mx-auto px-8 relative z-10">
        <div class="flex flex-col lg:flex-row justify-between items-center gap-16">
            
            <div class="flex flex-col gap-9 max-w-4xl order-2 lg:order-1">
                <div class="flex items-center gap-4 text-[#5f7dcb] font-mono text-[10px] tracking-[0.4em] uppercase font-bold">
                    <span>Since 2009 // Baruch Actuarial Science Society</span>
                    <div class="h-[1px] w-20 bg-[#5f7dcb]/30"></div>
                </div>
                
                <h1 class="text-[70px] md:text-[100px] lg:text-[120px] font-black leading-[0.85] text-[#32397d] tracking-[-0.05em]">
                    SUPPORTING <br><span class="text-slate-200 uppercase">ACTUARIES.</span>
                </h1>

                <p class="text-2xl text-slate-500 font-light leading-snug max-w-xl border-l-2 border-[#5f7dcb] pl-8">
                    We’re a student community supporting future actuaries. Join us to connect, grow, and prepare for success.
                </p>

                <div class="flex flex-wrap gap-4 pt-4">
                    <a href="https://wix.us16.list-manage.com/track/click?u=3c2b3f1f3918138e0ee804bc4&id=62219df0f2&e=f0447cf86b" 
                       target="_blank" rel="noopener noreferrer"
                       class="inline-block bg-[#32397d] text-white px-10 py-5 rounded-2xl font-bold text-sm uppercase tracking-widest hover:bg-[#5f7dcb] hover:-translate-y-1 transition-all duration-300 shadow-xl shadow-[#32397d]/20">
                        JOIN MEETING
                    </a>
                    <button onclick="toggleModal()" class="inline-block border-2 border-[#32397d] text-[#32397d] px-10 py-5 rounded-2xl font-bold text-sm uppercase tracking-widest hover:bg-slate-50 hover:-translate-y-1 transition-all duration-300">
                        SUBSCRIBE
                    </button>
                </div>
            </div>

            <div class="relative w-full lg:w-[450px] h-[550px] order-1 lg:order-2">
                <div class="absolute inset-0 bg-slate-100 rounded-[3.5rem] rotate-3 scale-95 opacity-50"></div>
                
                <div class="relative w-full h-full bg-slate-50 rounded-[3.5rem] overflow-hidden border border-slate-100 shadow-2xl group">
                    <div id="hero-slider" class="flex h-full transition-transform duration-700 ease-in-out translate-x-0">
                        <img src="/assets/images/photo1.jpg" class="w-full h-full object-cover flex-shrink-0" alt="BASS 1">
                        <img src="/assets/images/photo2.jpg" class="w-full h-full object-cover flex-shrink-0" alt="BASS 2">
                        <img src="/assets/images/photo3.jpg" class="w-full h-full object-cover flex-shrink-0" alt="BASS 3">
                        <img src="/assets/images/photo4.jpg" class="w-full h-full object-cover flex-shrink-0" alt="BASS 4">
                    </div>

                    <div class="absolute inset-0 flex items-center justify-between px-6 opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                        <button onclick="manualMove(-1)" class="w-12 h-12 rounded-full bg-white/90 shadow-lg flex items-center justify-center text-[#32397d] hover:bg-[#32397d] hover:text-white transition-all">←</button>
                        <button onclick="manualMove(1)" class="w-12 h-12 rounded-full bg-white/90 shadow-lg flex items-center justify-center text-[#32397d] hover:bg-[#32397d] hover:text-white transition-all">→</button>
                    </div>

                    <div class="absolute bottom-8 right-10 bg-[#32397d]/90 text-white text-[10px] font-black px-5 py-2.5 rounded-full backdrop-blur-sm border border-white/10">
                        <span id="slide-num">1</span> // 04
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section class="max-w-7xl mx-auto px-8 py-24">
    <div class="grid grid-cols-1 md:grid-cols-12 gap-12 items-start">
        <div class="md:col-span-8">
            <h2 class="text-xs font-black text-[#5f7dcb] uppercase tracking-widest mb-8">Foundation // Who We Are</h2>
            <p class="text-3xl font-light text-slate-600 leading-[1.2] mb-12">
                The Baruch Actuarial Science Society (BASS), founded by group of actuarial student, is a student club that <span class="text-[#32397d] font-bold">supports and connects future actuaries at Baruch College.</span>
            </p>
            <p class="text-lg text-slate-500 leading-relaxed mb-10">
                We help members prepare for exams, explore career opportunities, and build industry connections through workshops, networking events, and company partnerships.
            </p>
            <a href="/about" target="_blank" rel="noopener noreferrer" 
               class="text-[#32397d] font-bold text-xs uppercase tracking-[0.3em] border-b-2 border-[#32397d]/10 pb-2 hover:text-[#5f7dcb] hover:border-[#5f7dcb] transition-all">About Us →</a>
        </div>

        <div class="md:col-span-4">
            <div class="bg-slate-50 border border-slate-200 p-10 rounded-[3rem] shadow-sm">
                <h3 class="text-xs font-black text-[#32397d] uppercase tracking-widest mb-6">Operations</h3>
                <h4 class="text-2xl font-bold text-[#32397d] mb-4">Meeting Hours</h4>
                <p class="text-slate-600 mb-1">Tuesdays & Thursdays</p>
                <p class="text-slate-600 font-bold mb-6">12:50 PM – 2:05 PM</p>
                <p class="text-[10px] text-slate-400 uppercase tracking-tighter leading-relaxed italic mb-8">
                    * Schedule subject to college holidays and academic calendar hours.
                </p>
                <a href="/events" class="w-full inline-block text-center bg-[#32397d] text-white py-4 rounded-xl font-bold text-[10px] uppercase tracking-widest hover:bg-[#5f7dcb] transition-colors shadow-lg">
                    Upcoming Meetings
                </a>
            </div>
        </div>
    </div>
</section>

<section id="join" class="bg-slate-50 py-32 border-y border-slate-100">
    <div class="max-w-7xl mx-auto px-8">
        <h2 class="text-5xl font-black text-[#32397d] tracking-tight mb-20">Join Us.</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="bg-white p-12 rounded-[2.5rem] border border-slate-200 hover:border-[#5f7dcb] transition-all duration-500 hover:-translate-y-2 group shadow-sm">
                <h4 class="text-xl font-bold text-[#32397d] mb-4">Professional Industry Experts</h4>
                <p class="text-slate-500 text-sm">Direct engagement with veterans leading the actuarial field.</p>
            </div>
            <div class="bg-white p-12 rounded-[2.5rem] border border-slate-200 hover:border-[#5f7dcb] transition-all duration-500 hover:-translate-y-2 group shadow-sm">
                <h4 class="text-xl font-bold text-[#32397d] mb-4">Career Development Resources</h4>
                <p class="text-slate-500 text-sm">Essential toolkits for navigating the actuarial job market.</p>
            </div>
            <div class="bg-white p-12 rounded-[2.5rem] border border-slate-200 hover:border-[#5f7dcb] transition-all duration-500 hover:-translate-y-2 group shadow-sm">
                <h4 class="text-xl font-bold text-[#32397d] mb-4">Industry Insights</h4>
                <p class="text-slate-500 text-sm">Real-world data and trends from the quantitative insurance sector.</p>
            </div>
            <div class="bg-white p-12 rounded-[2.5rem] border border-slate-200 hover:border-[#5f7dcb] transition-all duration-500 hover:-translate-y-2 group shadow-sm">
                <h4 class="text-xl font-bold text-[#32397d] mb-4">Actuarial Science Workshops</h4>
                <p class="text-slate-500 text-sm">Hands-on technical training for P, FM, and industry tools.</p>
            </div>
            <div class="bg-white p-12 rounded-[2.5rem] border border-slate-200 hover:border-[#5f7dcb] transition-all duration-500 hover:-translate-y-2 group shadow-sm">
                <h4 class="text-xl font-bold text-[#32397d] mb-4">Networking Events</h4>
                <p class="text-slate-500 text-sm">Connect with recruiters and peers in high-fidelity professional settings.</p>
            </div>
            <div class="bg-white p-12 rounded-[2.5rem] border border-slate-200 hover:border-[#5f7dcb] transition-all duration-500 hover:-translate-y-2 group shadow-sm">
                <h4 class="text-xl font-bold text-[#32397d] mb-4">Leadership Opportunities</h4>
                <p class="text-slate-500 text-sm">Scale your professional impact within the Baruch BASS infrastructure.</p>
            </div>
        </div>
    </div>
</section>

<section id="contact" class="max-w-7xl mx-auto px-8 py-32">
    <div class="grid md:grid-cols-12 gap-16">
        <div class="md:col-span-8">
            <h2 class="text-5xl font-black text-[#32397d] tracking-tight mb-8">Contact Us.</h2>
            <form action="#" class="grid gap-6">
                <div class="grid md:grid-cols-2 gap-6">
                    <input type="text" placeholder="Full Name" class="bg-slate-50 border border-slate-200 p-4 rounded-xl outline-none focus:border-[#5f7dcb]">
                    <input type="email" placeholder="Email Address" class="bg-slate-50 border border-slate-200 p-4 rounded-xl outline-none focus:border-[#5f7dcb]">
                </div>
                <textarea rows="5" placeholder="Message" class="bg-slate-50 border border-slate-200 p-4 rounded-xl outline-none focus:border-[#5f7dcb]"></textarea>
                <button class="bg-[#32397d] text-white px-8 py-4 rounded-xl font-bold text-sm uppercase tracking-widest hover:bg-[#5f7dcb] transition shadow-lg">Send Message</button>
            </form>
        </div>

        <div class="md:col-span-4">
            <div class="bg-[#32397d] p-12 rounded-[3rem] text-white h-full flex flex-col justify-between shadow-2xl">
                <div class="space-y-8">
                    <h3 class="text-2xl font-bold">Connect.</h3>
                    <div class="flex flex-col gap-6">
                        
                        <a href="https://www.instagram.com/bassbaruch/" target="_blank" rel="noopener noreferrer" 
                           class="flex items-center gap-4 hover:text-[#5f7dcb] transition group">
                            <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center transition-all duration-300 group-hover:scale-110">
                                <img src="/assets/images/insta-logo.jpg" class="w-6 h-6 object-contain" alt="Instagram">
                            </div>
                            <span class="font-bold tracking-tight">Instagram</span>
                        </a>

                        <a href="https://chat.whatsapp.com/JUIftOAByW8HkFBIxkZ5Ey" target="_blank" rel="noopener noreferrer" 
                           class="flex items-center gap-4 hover:text-[#5f7dcb] transition group">
                            <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center transition-all duration-300 group-hover:scale-110">
                                <img src="/assets/images/wa-logo.jpg" class="w-6 h-6 object-contain" alt="WhatsApp">
                            </div>
                            <span class="font-bold tracking-tight">WhatsApp</span>
                        </a>

                        <a href="mailto:baruchactuarialsociety@gmail.com" target="_blank" rel="noopener noreferrer" 
                           class="flex items-center gap-4 hover:text-[#5f7dcb] transition group">
                            <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center transition-all duration-300 group-hover:scale-110">
                                <img src="/assets/images/mail-logo.png" class="w-6 h-6 object-contain" alt="Email">
                            </div>
                            <span class="font-bold tracking-tight">Email</span>
                        </a>
                        
                    </div>
                </div>
                <div class="mt-12 opacity-40 text-[10px] uppercase tracking-[0.4em] font-black">Baruch Actuarial Science Society</div>
            </div>
        </div>
    </div>
</section>

<div id="subscribeModal" class="fixed inset-0 z-[100] hidden flex items-center justify-center p-6">
    <div onclick="toggleModal()" class="absolute inset-0 bg-[#32397d]/40 backdrop-blur-sm"></div>
    <div class="relative bg-white w-full max-w-lg rounded-[2.5rem] p-12 shadow-2xl border border-slate-100">
        <button onclick="toggleModal()" class="absolute top-8 right-8 text-slate-400 hover:text-[#32397d] transition-colors">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
        </button>
        <div class="mb-10">
            <h3 class="text-3xl font-black text-[#32397d] tracking-tight mb-2">Subscribe.</h3>
            <p class="text-slate-500 text-sm">Stay updated on workshops, exam prep, and BASS events.</p>
        </div>
        <form action="#" method="POST" class="space-y-4">
            <div class="grid grid-cols-2 gap-4">
                <input type="text" required placeholder="First Name" class="w-full bg-slate-50 border border-slate-200 p-4 rounded-xl outline-none focus:border-[#5f7dcb] transition">
                <input type="text" required placeholder="Last Name" class="w-full bg-slate-50 border border-slate-200 p-4 rounded-xl outline-none focus:border-[#5f7dcb] transition">
            </div>
            <input type="email" required placeholder="Email Address" class="w-full bg-slate-50 border border-slate-200 p-4 rounded-xl outline-none focus:border-[#5f7dcb] transition">
            <button type="submit" class="w-full mt-6 bg-[#32397d] text-white py-5 rounded-2xl font-bold text-sm uppercase tracking-widest hover:bg-[#5f7dcb] transition-all shadow-xl">
                Confirm Subscription
            </button>
        </form>
    </div>
</div>

<script>
    let activeIdx = 0;
    const slider = document.getElementById('hero-slider');
    const label = document.getElementById('slide-num');
    const totalPhotos = 4;

    function updateCarousel() {
        slider.style.transform = `translateX(-${activeIdx * 100}%)`;
        label.innerText = activeIdx + 1;
    }

    let autoCycle = setInterval(() => {
        activeIdx = (activeIdx + 1) % totalPhotos;
        updateCarousel();
    }, 5000);

    function manualMove(direction) {
        clearInterval(autoCycle); 
        activeIdx = (activeIdx + direction + totalPhotos) % totalPhotos;
        updateCarousel();
        autoCycle = setInterval(() => {
            activeIdx = (activeIdx + 1) % totalPhotos;
            updateCarousel();
        }, 5000);
    }

    function toggleModal() {
        const modal = document.getElementById('subscribeModal');
        modal.classList.toggle('hidden');
        document.body.classList.toggle('overflow-hidden');
    }
</script>