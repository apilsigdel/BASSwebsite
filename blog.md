---
layout: default
title: News & Insights
---

<section class="relative bg-white pt-32 pb-12 overflow-hidden border-b border-slate-100">
    <div class="absolute inset-0 z-0 opacity-[0.03] pointer-events-none" style="background-image: radial-gradient(#32397d 1px, transparent 1px); background-size: 30px 30px;"></div>
    <div class="max-w-7xl mx-auto px-8 relative z-10">
        <div class="flex flex-col gap-4">
            <div class="flex items-center gap-4 text-[#5f7dcb] font-mono text-[10px] tracking-[0.4em] uppercase font-bold">
                <span>Editorial Infrastructure // BASS Journal</span>
            </div>
            <h1 class="text-8xl font-black text-[#32397d] tracking-tighter uppercase">
                INSIGHTS<span class="text-slate-200">.</span>
            </h1>
        </div>
    </div>
</section>

<section class="max-w-7xl mx-auto px-8 py-24">
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-12">
        
        {% for post in site.posts %}
        <article onclick="openBlogOverlay('post-{{ forloop.index }}')" class="group flex flex-col items-start gap-6 cursor-pointer">
            <div class="relative w-full aspect-[16/10] rounded-[2.5rem] overflow-hidden bg-slate-100 border border-slate-100 shadow-sm transition-all duration-500 group-hover:shadow-2xl group-hover:shadow-[#32397d]/10 group-hover:-translate-y-2">
                <img src="{{ post.image | default: '/assets/images/blog-placeholder.jpg' }}" 
                     class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110" 
                     alt="{{ post.title }}">
                <div class="absolute top-6 left-6">
                    <span class="bg-white/90 backdrop-blur-md px-4 py-2 rounded-full text-[9px] font-black uppercase tracking-widest text-[#32397d] shadow-sm">
                        {{ post.category | default: 'General' }}
                    </span>
                </div>
            </div>

            <div class="flex flex-col gap-3 px-4">
                <div class="flex items-center gap-3 text-[10px] font-bold text-[#5f7dcb] uppercase tracking-widest">
                    <span>{{ post.date | date: "%B %d, %Y" }}</span>
                </div>
                
                <h2 class="text-2xl font-black text-[#32397d] tracking-tight leading-tight group-hover:text-[#5f7dcb] transition-colors">
                    {{ post.title }}
                </h2>
                
                <p class="text-slate-500 text-sm leading-relaxed line-clamp-2">
                    {{ post.excerpt | strip_html | truncatewords: 20 }}
                </p>

                <div class="pt-4">
                    <span class="text-[10px] font-black uppercase tracking-[0.2em] border-b-2 border-[#32397d]/10 pb-1 group-hover:border-[#32397d] transition-all">
                        Read Analysis +
                    </span>
                </div>
            </div>
        </article>
        {% endfor %}

    </div>
</section>

<div id="blogOverlay" class="fixed inset-0 z-[200] hidden flex items-center justify-center p-6">
    <div onclick="closeBlogOverlay()" class="absolute inset-0 bg-[#32397d]/40 backdrop-blur-md"></div>
    
    <div class="relative bg-white w-full max-w-4xl max-h-[90vh] overflow-y-auto rounded-[3.5rem] shadow-2xl animate-in zoom-in duration-300">
        
        <button onclick="closeBlogOverlay()" class="sticky top-8 float-right mr-8 z-50 w-12 h-12 rounded-full bg-slate-50 flex items-center justify-center text-slate-400 hover:text-[#32397d] hover:bg-white shadow-sm transition-all">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
        </button>

        <div id="blog-overlay-content" class="p-12 md:p-20">
            </div>
    </div>
</div>

<div class="hidden">
    {% for post in site.posts %}
    <div id="data-post-{{ forloop.index }}">
        <div class="flex flex-col gap-8">
            <div class="space-y-4">
                <span class="text-[#5f7dcb] font-mono text-[10px] tracking-[0.4em] uppercase font-bold">{{ post.category }} // {{ post.date | date: "%B %d, %Y" }}</span>
                <h2 class="text-5xl md:text-6xl font-black text-[#32397d] tracking-tighter leading-none">{{ post.title }}</h2>
                <p class="text-slate-400 font-bold uppercase tracking-widest text-[10px]">Author: {{ post.author | default: "BASS Team" }}</p>
            </div>

            <div class="w-full aspect-video rounded-[3rem] overflow-hidden shadow-lg">
                <img src="{{ post.image }}" class="w-full h-full object-cover">
            </div>

            <div class="prose prose-slate max-w-none text-slate-600 leading-relaxed space-y-6">
                {{ post.content }}
            </div>
            
            <div class="pt-12 border-t border-slate-100 mt-12">
                <button onclick="closeBlogOverlay()" class="bg-[#32397d] text-white px-10 py-4 rounded-2xl font-bold text-xs uppercase tracking-widest hover:bg-[#5f7dcb] transition-all">Close Reading</button>
            </div>
        </div>
    </div>
    {% endfor %}
</div>

<script>
    function openBlogOverlay(postId) {
        const sourceData = document.getElementById('data-' + postId).innerHTML;
        const targetContainer = document.getElementById('blog-overlay-content');
        
        targetContainer.innerHTML = sourceData;
        document.getElementById('blogOverlay').classList.remove('hidden');
        document.body.classList.add('overflow-hidden');
    }

    function closeBlogOverlay() {
        document.getElementById('blogOverlay').classList.add('hidden');
        document.body.classList.remove('overflow-hidden');
    }
</script>

<style>
    /* Styling for the content inside the overlay */
    .prose h3 { font-weight: 900; color: #32397d; font-size: 1.5rem; margin-top: 2rem; }
    .prose p { margin-bottom: 1.5rem; }
    .prose blockquote { border-left: 4px solid #5f7dcb; padding-left: 1.5rem; font-style: italic; color: #5f7dcb; }
    .prose ul { list-style-type: disc; padding-left: 1.5rem; margin-bottom: 1.5rem; }
</style>