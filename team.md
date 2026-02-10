---
layout: default
title: Our Team
---

<section class="relative bg-white pt-24 pb-20 overflow-hidden">
    <div class="absolute -top-[20%] -right-[10%] w-[600px] h-[600px] bg-[#5f7dcb]/5 rounded-full blur-[120px] pointer-events-none"></div>
    <div class="absolute top-[20%] -left-[10%] w-[400px] h-[400px] bg-[#32397d]/5 rounded-full blur-[100px] pointer-events-none"></div>

    <div class="max-w-7xl mx-auto px-8 relative z-10 text-center">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-50 border border-slate-100 mb-8">
            <span class="text-[#5f7dcb] text-[10px] font-black uppercase tracking-[0.3em]">The Humans of BASS</span>
        </div>
        <h1 class="text-7xl md:text-8xl font-black text-[#32397d] tracking-tight leading-[0.9] mb-8">
            Meet the <span class="text-[#5f7dcb]">Visionaries.</span>
        </h1>
        <p class="text-xl text-slate-500 font-light max-w-2xl mx-auto leading-relaxed">
            A diverse group of actuarial students committed to building a supportive, high-performance community at Baruch College.
        </p>
    </div>
</section>

<section class="max-w-7xl mx-auto px-8 pb-48">
    <div class="grid grid-cols-1 md:grid-cols-3 gap-x-12 gap-y-24">
        
        {% for member in site.data.team %}
        <div class="group relative">
            <div class="aspect-[3/4] rounded-[4rem] overflow-hidden shadow-[0_30px_60px_-15px_rgba(50,57,125,0.1)] transition-all duration-700 group-hover:shadow-[0_40px_80px_-15px_rgba(95,125,203,0.2)] group-hover:-translate-y-2 border-4 border-white">
                <img src="{{ member.image }}" alt="{{ member.name }}" class="w-full h-full object-cover transition-transform duration-1000 group-hover:scale-105">
            </div>

            <div class="absolute -bottom-12 -right-4 -left-4 bg-white/80 backdrop-blur-xl p-8 rounded-[2.5rem] border border-white shadow-xl transition-all duration-500 group-hover:border-[#5f7dcb]/20 group-hover:bg-white">
                <div class="mb-4">
                    <h3 class="text-2xl font-black text-[#32397d] tracking-tight">{{ member.name }}</h3>
                    <p class="text-[#5f7dcb] font-mono text-[10px] uppercase tracking-widest font-bold">{{ member.role }}</p>
                </div>
                
                <p class="text-slate-500 text-sm leading-relaxed mb-6 italic">
                    "{{ member.bio }}"
                </p>

                <div class="flex gap-4">
                    <a href="{{ member.linkedin }}" target="_blank" rel="noopener noreferrer" class="w-8 h-8 rounded-full bg-slate-50 flex items-center justify-center hover:bg-[#32397d] group/link transition-colors">
                        <span class="text-[10px] font-bold group-hover/link:text-white">IN</span>
                    </a>
                    <a href="{{ member.email }}" target="_blank" rel="noopener noreferrer" class="w-8 h-8 rounded-full bg-slate-50 flex items-center justify-center hover:bg-[#5f7dcb] group/link transition-colors">
                        <span class="text-[10px] font-bold group-hover/link:text-white">EM</span>
                    </a>
                </div>
            </div>
        </div>
        {% endfor %}

    </div>
</section>

<section class="max-w-5xl mx-auto px-8 pb-32">
    <div class="bg-slate-50 rounded-[4rem] p-16 text-center border border-slate-100">
        <h2 class="text-3xl font-bold text-[#32397d] mb-4">Interested in Leadership?</h2>
        <p class="text-slate-500 mb-10 max-w-lg mx-auto">We are always looking for passionate students to help scale the BASS infrastructure.</p>
        <p class="text-slate-500 mb-10 max-w-lg mx-auto">Look out for future emails to sign up to become part of the BASS executive board.</p>
    </div>
</section>