<script>
	import MetricCard from '$lib/components/landing/MetricCard.svelte';
	import ProcessStepCard from '$lib/components/landing/ProcessStepCard.svelte';
	import ServiceCard from '$lib/components/landing/ServiceCard.svelte';
	import { Button } from '$lib/components/ui/button';
	import { Input } from '$lib/components/ui/input';
	import { metrics, services, steps } from '$lib/data/landing';
</script>

<svelte:head>
	<title>SOWALL | 소월 인테리어 디자인 스튜디오</title>
	<meta
		name="description"
		content="SOWALL은 주거 및 상업 공간을 위한 디자인, 시공, 스타일링을 연결하는 인테리어 스튜디오입니다."
	/>
</svelte:head>

<div class="min-h-screen bg-white">
	<!-- Navigation -->
	<header class="fixed top-0 z-50 w-full border-b border-black/5 bg-white/80 backdrop-blur-sm">
		<div class="flex h-20 items-center justify-between px-10">
			<a href="/" class="display-font text-2xl tracking-[0.2em] font-light">
				SOWALL
			</a>
			
			<nav class="hidden items-center gap-12 md:flex">
				<a href="#services" class="mono-font text-[10px] tracking-[0.3em] uppercase text-black/40 no-underline hover:text-black">Services</a>
				<a href="#about" class="mono-font text-[10px] tracking-[0.3em] uppercase text-black/40 no-underline hover:text-black">About</a>
				<a href="#process" class="mono-font text-[10px] tracking-[0.3em] uppercase text-black/40 no-underline hover:text-black">Process</a>
				<a href="#contact" class="mono-font text-[10px] tracking-[0.3em] uppercase text-black/40 no-underline hover:text-black">Contact</a>
			</nav>

			<div class="flex items-center gap-8">
				<span class="mono-font text-[10px] tracking-[0.2em] uppercase text-black/30 hidden lg:block">Architecture & Visuals</span>
				<Button href="#contact" variant="outline" class="h-10 border-black px-6 text-[10px] uppercase tracking-widest hover:bg-black hover:text-white transition-all duration-500">
					Inquiry
				</Button>
			</div>
		</div>
	</header>

	<main>
		<!-- Hero Section -->
		<section class="relative flex h-screen flex-col justify-end p-10 lg:p-20 overflow-hidden">
			<!-- Background visual placeholder (Architectural vibe) -->
			<div class="absolute inset-0 -z-10 bg-[#f4f4f4]">
				<div class="absolute inset-0 opacity-20" style="background-image: radial-gradient(#000 0.5px, transparent 0.5px); background-size: 30px 30px;"></div>
				<div class="absolute left-1/2 top-0 h-full w-px bg-black/[0.03]"></div>
				<div class="absolute left-0 top-1/2 h-px w-full bg-black/[0.03]"></div>
			</div>

			<div class="max-w-6xl">
				<span class="animate-in-up mono-font text-[10px] tracking-[0.6em] text-black/40 uppercase block mb-10 font-light">Interior Design Studio</span>
				<h1 class="animate-in-up delay-100 display-font text-7xl leading-[1.05] tracking-tight text-black sm:text-8xl md:text-9xl lg:text-[10rem] font-light">
					공간이 바뀌면,<br />
					일상도 바뀝니다.
				</h1>
				<div class="animate-in-up delay-200 mt-20 flex flex-col md:flex-row md:items-end gap-16 md:gap-32">
					<p class="max-w-sm text-[15px] leading-relaxed text-black/60 font-light tracking-tight">
						우리는 감각적인 디자인과 안정적인 시공 운영을 결합하여
						사람과 브랜드가 오랫동안 기억하는 공간을 만듭니다.
					</p>
					<div class="flex gap-12">
						<a href="#services" class="mono-font text-[10px] tracking-[0.4em] uppercase border-b border-black/10 pb-2 hover:border-black transition-all duration-500 font-light">View Works</a>
						<a href="#contact" class="mono-font text-[10px] tracking-[0.4em] uppercase border-b border-black/10 pb-2 hover:border-black transition-all duration-500 font-light">Start Project</a>
					</div>
				</div>
			</div>
			
			<!-- Bottom decorative lines -->
			<div class="absolute bottom-0 left-0 w-full h-px bg-black/5"></div>
		</section>

		<!-- Metrics Grid -->
		<section class="grid grid-cols-1 md:grid-cols-3 border-b border-black/5">
			{#each metrics as metric}
				<MetricCard value={metric.value} label={metric.label} />
			{/each}
		</section>

		<!-- Services -->
		<section id="services" class="border-b border-black/5">
			<div class="flex flex-col lg:flex-row">
				<div class="w-full lg:w-1/3 p-10 lg:p-20 border-r border-black/5 flex flex-col justify-between">
					<div>
						<span class="mono-font text-[10px] tracking-[0.4em] text-black/30 uppercase mb-6 block">Section 01</span>
						<h2 class="display-font text-5xl tracking-tight">Services</h2>
					</div>
					<p class="mt-20 text-xs tracking-widest text-black/40 leading-loose uppercase">
						Residential<br />Commercial<br />Branding<br />Styling
					</p>
				</div>
				<div class="w-full lg:w-2/3 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
					{#each services as service}
						<ServiceCard title={service.title} description={service.description} />
					{/each}
					<!-- Empty grid filler -->
					<div class="hidden md:block p-10 border-r border-black/5 last:border-r-0 bg-black/[0.01]"></div>
				</div>
			</div>
		</section>

		<!-- About / Approach -->
		<section id="about" class="border-b border-black/5 overflow-hidden">
			<div class="flex flex-col lg:flex-row min-h-[600px]">
				<div class="w-full lg:w-1/2 p-10 lg:p-20 flex flex-col justify-center border-r border-black/5">
					<span class="mono-font text-[10px] tracking-[0.4em] text-black/30 uppercase mb-8 block">Approach</span>
					<h2 class="display-font text-5xl lg:text-7xl leading-[1.1] tracking-tight mb-12">
						기획부터 시공까지,<br />단절 없는 프로세스
					</h2>
					<p class="max-w-md text-sm leading-relaxed text-black/50 font-light mb-16">
						우리는 시각적인 디자인에만 머무르지 않습니다. 원가 관리, 일정 준수, 그리고 현장 실행력을 하나의 워크플로우로 통합하여 프로젝트의 리스크를 최소화합니다.
					</p>
					<div class="h-px w-24 bg-black"></div>
				</div>
				<div class="w-full lg:w-1/2 bg-[#f9f9f9] relative group overflow-hidden">
					<div class="absolute inset-0 bg-gradient-to-br from-black/5 to-transparent"></div>
					<!-- Decorative architectural elements -->
					<div class="absolute inset-20 border border-black/[0.05] flex items-center justify-center">
						<div class="display-font text-[12vw] text-black/[0.03] select-none uppercase tracking-tighter transition-transform duration-1000 group-hover:scale-110">
							SOWALL
						</div>
					</div>
					<div class="absolute bottom-10 left-10 mono-font text-[9px] tracking-[0.5em] text-black/20 uppercase">
						Architectural Integrity & Visual Experience
					</div>
				</div>
			</div>
		</section>

		<!-- Process -->
		<section id="process" class="border-b border-black/5">
			<div class="flex flex-col lg:flex-row">
				<div class="w-full lg:w-1/3 p-10 lg:p-20 border-r border-black/5">
					<span class="mono-font text-[10px] tracking-[0.4em] text-black/30 uppercase mb-6 block">Section 02</span>
					<h2 class="display-font text-5xl tracking-tight">Process</h2>
				</div>
				<div class="w-full lg:w-2/3 grid grid-cols-1 md:grid-cols-3">
					{#each steps as step}
						<ProcessStepCard index={step.index} title={step.title} description={step.description} />
					{/each}
				</div>
			</div>
		</section>

		<!-- Contact Section -->
		<section id="contact" class="flex flex-col lg:flex-row min-h-screen">
			<div class="w-full lg:w-1/2 bg-black p-10 lg:p-20 text-white flex flex-col justify-between">
				<div>
					<span class="mono-font text-[10px] tracking-[0.5em] text-white/30 uppercase mb-12 block">Inquiry</span>
					<h2 class="display-font text-6xl lg:text-8xl leading-[1.1] tracking-tighter">
						새로운 공간에 대한<br />고민을 나눠주세요.
					</h2>
				</div>
				
				<div class="mt-20 space-y-12">
					<div>
						<p class="mono-font text-[10px] tracking-[0.2em] text-white/40 uppercase mb-4">Email Address</p>
						<a href="mailto:hello@sowall.kr" class="text-3xl lg:text-4xl font-light hover:text-white/70 transition-colors border-b border-white/10 pb-2">hello@sowall.kr</a>
					</div>
					<div class="flex gap-20">
						<div>
							<p class="mono-font text-[10px] tracking-[0.2em] text-white/40 uppercase mb-4">Office</p>
							<p class="text-sm font-light leading-relaxed">Seoul, Republic of Korea<br />Gangnam-gu, Sinsa-dong 123-45</p>
						</div>
						<div>
							<p class="mono-font text-[10px] tracking-[0.2em] text-white/40 uppercase mb-4">Phone</p>
							<p class="text-sm font-light leading-relaxed">+82 (0)2 1234 5678</p>
						</div>
					</div>
				</div>
			</div>
			
			<div class="w-full lg:w-1/2 p-10 lg:p-20 flex flex-col justify-center bg-white">
				<form class="space-y-12 max-w-lg">
					<div class="space-y-4">
						<label for="name" class="mono-font text-[10px] tracking-[0.3em] text-black/30 uppercase">Name / Company</label>
						<Input id="name" placeholder="Your name" class="h-12 border-0 border-b border-black/10 bg-transparent px-0 focus-visible:border-black focus-visible:ring-0 transition-all" />
					</div>
					<div class="space-y-4">
						<label for="email" class="mono-font text-[10px] tracking-[0.3em] text-black/30 uppercase">Email</label>
						<Input id="email" type="email" placeholder="example@email.com" class="h-12 border-0 border-b border-black/10 bg-transparent px-0 focus-visible:border-black focus-visible:ring-0 transition-all" />
					</div>
					<div class="space-y-4">
						<label for="message" class="mono-font text-[10px] tracking-[0.3em] text-black/30 uppercase">Message</label>
						<Input id="message" placeholder="Tell us about your project" class="h-12 border-0 border-b border-black/10 bg-transparent px-0 focus-visible:border-black focus-visible:ring-0 transition-all" />
					</div>
					<Button type="button" class="h-16 w-full bg-black text-white text-[11px] uppercase tracking-[0.4em] hover:bg-black/80 transition-all duration-500">
						Send Request
					</Button>
				</form>
			</div>
		</section>
	</main>

	<!-- Footer -->
	<footer class="p-10 lg:p-20 bg-white border-t border-black/5">
		<div class="flex flex-col lg:flex-row justify-between items-start gap-20">
			<div class="space-y-10">
				<p class="display-font text-3xl tracking-[0.2em]">SOWALL</p>
				<p class="max-w-xs text-xs leading-loose text-black/40 font-light tracking-wide uppercase">
					Architectural Integrity<br />Visual Experience<br />Sustainable Design
				</p>
			</div>
			
			<div class="grid grid-cols-2 md:grid-cols-3 gap-20">
				<div class="space-y-6">
					<p class="mono-font text-[10px] tracking-[0.3em] text-black/30 uppercase">Menu</p>
					<ul class="space-y-3 text-[11px] font-medium tracking-widest uppercase">
						<li><a href="#services" class="hover:text-black/50 transition-colors no-underline">Services</a></li>
						<li><a href="#about" class="hover:text-black/50 transition-colors no-underline">About</a></li>
						<li><a href="#process" class="hover:text-black/50 transition-colors no-underline">Process</a></li>
					</ul>
				</div>
				<div class="space-y-6">
					<p class="mono-font text-[10px] tracking-[0.3em] text-black/30 uppercase">Social</p>
					<ul class="space-y-3 text-[11px] font-medium tracking-widest uppercase">
						<li><a href="#" class="hover:text-black/50 transition-colors no-underline">Instagram</a></li>
						<li><a href="#" class="hover:text-black/50 transition-colors no-underline">Naver Blog</a></li>
						<li><a href="#" class="hover:text-black/50 transition-colors no-underline">Pinterest</a></li>
					</ul>
				</div>
				<div class="space-y-6 col-span-2 md:col-span-1">
					<p class="mono-font text-[10px] tracking-[0.3em] text-black/30 uppercase">Contact</p>
					<p class="text-[11px] font-medium tracking-widest leading-loose uppercase">
						T. +82 (0)2 1234 5678<br />
						E. hello@sowall.kr
					</p>
				</div>
			</div>
		</div>
		
		<div class="mt-32 pt-10 border-t border-black/5 flex flex-col md:flex-row justify-between items-center gap-6">
			<p class="mono-font text-[9px] tracking-[0.2em] text-black/30 uppercase">
				&copy; 2026 SOWALL STUDIO. ALL RIGHTS RESERVED.
			</p>
			<div class="flex gap-10 mono-font text-[9px] tracking-[0.2em] text-black/30 uppercase">
				<a href="#" class="hover:text-black transition-colors no-underline">Privacy Policy</a>
				<a href="#" class="hover:text-black transition-colors no-underline">Terms of Use</a>
			</div>
		</div>
	</footer>
</div>
