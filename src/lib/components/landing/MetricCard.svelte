<script>
	let { value, label } = $props();
</script>

<div class="flex flex-col p-12 bg-white group border-r border-black/5 last:border-r-0">
	<span class="mono-font text-[10px] tracking-[0.4em] text-black/30 mb-12 uppercase font-light">{label}</span>
	<span class="display-font text-7xl font-light tracking-tighter group-hover:translate-x-3 transition-transform duration-700">{value}</span>
</div>
