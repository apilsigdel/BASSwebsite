---
layout: default
title: Upcoming Events
---

{% assign current_date = "now" | date: "%Y-%m-%d" %}
{% assign current_month_name = "now" | date: "%B" %}

<section class="relative bg-white pt-16 pb-12 overflow-hidden border-b border-slate-100">
    <div class="absolute inset-0 z-0 opacity-[0.05] pointer-events-none" style="background-image: linear-gradient(#32397d 1px, transparent 1px), linear-gradient(90deg, #32397d 1px, transparent 1px); background-size: 50px 50px;"></div>
    
    <div class="max-w-7xl mx-auto px-8 relative z-10">
        <div class="flex flex-col gap-4">
            <div class="flex items-center gap-4 text-[#5f7dcb] font-mono text-[10px] tracking-[0.4em] uppercase font-bold">
                <span>Operational Control // Spring 2026</span>
            </div>
            <h1 class="text-8xl font-black text-[#32397d] tracking-tighter">
                SESSIONS<span class="text-slate-200">.</span>
            </h1>
        </div>
    </div>
</section>

<section class="max-w-7xl mx-auto px-8 py-24">
    <div class="grid grid-cols-1 md:grid-cols-12 gap-16">
        
        <div class="md:col-span-3 sticky top-32 h-fit space-y-12">
            <div>
                <h2 class="text-[10px] font-black text-[#5f7dcb] uppercase tracking-[0.3em] mb-8">Select Session</h2>
                <nav class="flex flex-col gap-6">
                    {% assign months_present = "" %}
                    {% for event in site.data.events %}
                        {% if event.date >= current_date %}
                            {% assign m = event.date | date: "%B" %}
                            {% unless months_present contains m %}
                                <button onclick="filterMonth('{{ m | downcase }}')" 
                                        id="btn-{{ m | downcase }}"
                                        class="month-btn text-left text-3xl font-black tracking-tighter transition-all duration-300
                                               {% if m == current_month_name %} text-[#32397d] translate-x-2 {% else %} text-slate-200 hover:text-slate-400 {% endif %}">
                                    {{ m }}
                                </button>
                                {% capture months_present %}{{ months_present }} {{ m }}{% endcapture %}
                            {% endunless %}
                        {% endif %}
                    {% endfor %}
                </nav>
            </div>
            <div class="h-[1px] w-full bg-slate-100"></div>
            <p class="text-[10px] text-slate-400 uppercase tracking-widest leading-relaxed italic">
                * Sessions update dynamically based on the academic calendar.
            </p>
        </div>

        <div class="md:col-span-9">
            
            {% assign last_month = "" %}
            {% for event in site.data.events %}
                {% if event.date >= current_date %}
                    {% assign event_month = event.date | date: "%B" %}
                    
                    {% if event_month != last_month %}
                        {% if last_month != "" %} </div> {% endif %} <div id="month-{{ event_month | downcase }}" 
                             class="month-container space-y-12 {% if event_month != current_month_name %} hidden {% endif %} animate-in fade-in duration-500">
                        {% assign last_month = event_month %}
                    {% endif %}

                    <div class="group relative grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
                        
                        <div class="hidden md:flex col-span-1 flex-col items-center h-full">
                            <div class="w-12 h-12 rounded-2xl bg-slate-50 border border-slate-100 flex flex-col items-center justify-center transition-all duration-500 group-hover:bg-[#32397d] group-hover:border-[#32397d]">
                                <span class="text-xs font-black text-[#32397d] group-hover:text-white leading-none">{{ event.date | date: "%d" }}</span>
                                <span class="text-[8px] font-bold text-[#5f7dcb] group-hover:text-white/60 uppercase tracking-tighter mt-1">{{ event.date | date: "%b" }}</span>
                            </div>
                            <div class="w-[1px] h-full bg-slate-100 mt-4 group-hover:bg-[#32397d]/20 transition-colors"></div>
                        </div>

                        <div class="md:col-span-11 bg-white border border-slate-100 p-8 md:p-10 rounded-[3rem] shadow-sm hover:shadow-2xl hover:shadow-[#32397d]/5 hover:-translate-y-1 transition-all duration-500">
                            <div class="flex flex-col md:flex-row justify-between gap-10">
                                
                                <div class="flex-1 space-y-4">
                                    <div class="flex items-center gap-3">
                                        {% if event.type == "online" %}
                                            <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-600 text-[9px] font-black uppercase tracking-widest border border-blue-100 flex items-center gap-2">
                                                <span class="w-1.5 h-1.5 rounded-full bg-blue-600 animate-pulse"></span> Zoom Room
                                            </span>
                                        {% else %}
                                            <span class="px-3 py-1 rounded-full bg-slate-50 text-[#32397d] text-[9px] font-black uppercase tracking-widest border border-slate-200">Campus Meeting</span>
                                        {% endif %}
                                        <span class="text-slate-400 font-mono text-[10px] uppercase tracking-widest">{{ event.time }}</span>
                                    </div>
                                    <h3 class="text-3xl font-black text-[#32397d] tracking-tight leading-tight group-hover:text-[#5f7dcb] transition-colors">{{ event.title }}</h3>
                                    <p class="text-slate-500 text-base leading-relaxed max-w-xl">{{ event.description }}</p>
                                </div>

                                <div class="md:w-52 flex flex-col justify-between items-end text-right border-l border-slate-50 pl-8">
                                    <div>
                                        <p class="text-[10px] font-black text-[#5f7dcb] uppercase tracking-widest mb-1">Location</p>
                                        <p class="text-sm font-bold text-slate-700 leading-tight">{{ event.location }}</p>
                                    </div>

                                    {% if event.type == "online" and event.link %}
                                    <a href="{{ event.link }}" target="_blank" rel="noopener noreferrer" 
                                       class="w-full mt-8 bg-blue-600 text-white px-6 py-4 rounded-xl font-bold text-[10px] uppercase tracking-widest hover:bg-blue-700 transition-all text-center shadow-lg shadow-blue-600/20">
                                        Join Session
                                    </a>
                                    {% endif %}
                                </div>
                            </div>
                        </div>
                    </div>

                {% endif %}
            {% endfor %}
            </div> </div>
    </div>
</section>

<script>
    function filterMonth(monthId) {
        // Hide all month containers
        const containers = document.querySelectorAll('.month-container');
        containers.forEach(c => c.classList.add('hidden'));

        // Show the selected month container
        const activeContainer = document.getElementById('month-' + monthId);
        if(activeContainer) {
            activeContainer.classList.remove('hidden');
        }

        // Update sidebar button styles
        const buttons = document.querySelectorAll('.month-btn');
        buttons.forEach(b => {
            b.classList.remove('text-[#32397d]', 'translate-x-2');
            b.classList.add('text-slate-200');
        });

        const activeBtn = document.getElementById('btn-' + monthId);
        activeBtn.classList.remove('text-slate-200');
        activeBtn.classList.add('text-[#32397d]', 'translate-x-2');
        
        // Removed window.scrollTo logic to ensure the page remains steady.
    }
</script>