<script>
	let { title, description } = $props();
</script>

<div class="group flex flex-col p-12 bg-white border-r border-black/5 last:border-r-0 hover:bg-black/[0.01] transition-colors">
	<h3 class="text-2xl font-normal tracking-tight mb-8">/ {title}</h3>
	<p class="text-[14px] leading-relaxed text-black/50 max-w-xs font-light tracking-tight">{description}</p>
	<div class="mt-16 h-px w-6 bg-black/10 group-hover:w-full transition-all duration-1000"></div>
</div>
