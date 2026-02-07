<script>
	let { index, title, description } = $props();
</script>

<div class="flex flex-col p-12 bg-white border-r border-black/5 last:border-r-0">
	<span class="mono-font text-[10px] tracking-[0.5em] text-black/30 mb-16 uppercase font-light">Step {index}</span>
	<h3 class="text-2xl font-normal tracking-tight mb-6">{title}</h3>
	<p class="text-[14px] leading-relaxed text-black/50 font-light tracking-tight">{description}</p>
</div>
