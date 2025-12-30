<script lang="ts">
	import Icon from '@iconify/svelte';
	import { browser } from '$app/environment';


	// Theme state
	let theme = $state<'light' | 'dark'>('dark');

	// Initialize theme from localStorage
	if (browser) {
		const savedTheme = localStorage.getItem('theme') as 'light' | 'dark' | null;
		if (savedTheme) {
			theme = savedTheme;
		} else {
			const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
			theme = prefersDark ? 'dark' : 'light';
		}
	}

	// Apply theme to document
	$effect(() => {
		if (browser) {
			document.documentElement.classList.toggle('dark', theme === 'dark');
			localStorage.setItem('theme', theme);
		}
	});

	function toggleTheme() {
		theme = theme === 'light' ? 'dark' : 'light';
	}
</script>


<!-- Main Content Area -->
<div class="flex-1 flex flex-col h-screen overflow-hidden">
	<!-- Main Content -->
	<main class="flex-1 overflow-y-auto">
		
		<section class="relative flex min-h-[90vh] items-center overflow-hidden">
			<div
				class="transition-bg pointer-events-none absolute -top-32 left-0 z-[40] flex h-[120vh] w-full !max-w-full flex-col items-center justify-center overflow-hidden bg-transparent opacity-[.35] dark:opacity-60"
			>
				<div class="ray -animate absolute opacity-60"></div>
			</div>
			<div
				class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_top,_rgba(209,117,86,0.32),transparent_60%)]"
			></div>
			<div
				class="from-background/0 via-background/70 to-background pointer-events-none absolute inset-x-0 bottom-0 z-[40] h-[50vh] bg-gradient-to-b"
			></div>
			<div class="relative z-50 container mx-auto px-6 md:px-8">
				<header class="fixed top-0 right-0 left-0 z-50 bg-transparent backdrop-blur-sm">
					<div class="container mx-auto flex items-center justify-between px-6 py-4 md:px-8">
						<div class="flex items-center gap-2">
							<img
								src="data:image/svg+xml,%3c?xml%20version='1.0'%20encoding='UTF-8'%20standalone='no'?%3e%3csvg%20width='24'%20viewBox='0%200%2024%2024'%20fill='none'%20class='u-svg'%20version='1.1'%20id='svg2'%20sodipodi:docname='claude.svg'%20height='24'%20inkscape:version='1.4.2%20(f4327f4,%202025-05-13)'%20xmlns:inkscape='http://www.inkscape.org/namespaces/inkscape'%20xmlns:sodipodi='http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd'%20xmlns='http://www.w3.org/2000/svg'%20xmlns:svg='http://www.w3.org/2000/svg'%3e%3cdefs%20id='defs2'%20/%3e%3csodipodi:namedview%20id='namedview2'%20pagecolor='%23ffffff'%20bordercolor='%23000000'%20borderopacity='0.25'%20inkscape:showpageshadow='2'%20inkscape:pageopacity='0.0'%20inkscape:pagecheckerboard='0'%20inkscape:deskcolor='%23d1d1d1'%20inkscape:zoom='11.212693'%20inkscape:cx='55.695807'%20inkscape:cy='4.1470857'%20inkscape:window-width='1920'%20inkscape:window-height='1009'%20inkscape:window-x='-8'%20inkscape:window-y='-8'%20inkscape:window-maximized='1'%20inkscape:current-layer='svg2'%20/%3e%3cpath%20d='m%2011.376,24%20-0.6,-0.456%20-0.336,-0.744%200.336,-1.488%200.384,-1.92%200.312,-1.536%200.288,-1.896%200.168,-0.624%20-0.024,-0.048%20-0.12,0.024%20-1.44,1.968%20-2.184,2.952%20-1.728,1.824%20-0.408,0.168%20-0.72,-0.36%200.072,-0.672%200.408,-0.576%202.376,-3.048%201.44,-1.896%200.936,-1.08%20-0.024,-0.144%20H%2010.464%20L%204.128,18.576%203,18.72%202.496,18.264%202.568,17.52%202.808,17.28%204.704,15.96%209.432,13.32%209.504,13.08%209.432,12.96%20H%209.192%20L%208.4,12.912%205.712,12.84%203.384,12.744%201.104,12.624%200.528,12.504%200,11.784%20l%200.048,-0.36%200.48,-0.312%200.696,0.048%201.512,0.12%202.28,0.144%201.656,0.096%202.448,0.264%20H%209.504%20L%209.552,11.616%209.432,11.52%209.336,11.424%206.96,9.84%204.416,8.16%203.072,7.176%202.352,6.672%201.992,6.216%201.848,5.208%202.496,4.488%203.384,4.56%203.6,4.608%204.488,5.304%206.384,6.768%208.88,8.616%209.24,8.904%209.408,8.808%20V%208.736%20L%209.24,8.472%207.896,6.024%206.456,3.528%205.808,2.496%205.64,1.872%20C%205.576,1.656%205.544,1.416%205.544,1.152%20L%206.288,0.144001%206.696,0%207.704,0.144001%208.112,0.504001%208.736,1.92%209.72,4.152%20l%201.56,3.024%200.456,0.912%200.24,0.816%200.096,0.264%20H%2012.24%20V%209.024%20l%200.12,-1.728%200.24,-2.088%200.24,-2.688%200.072,-0.768%200.384,-0.911999%200.744,-0.48%200.576,0.264%20L%2015.096,1.32%2015.024,1.752%2014.76,3.6%2014.184,6.504%2013.824,8.472%20H%2014.04%20L%2014.28,8.208%2015.264,6.912%2016.92,4.848%2017.64,4.032%2018.504,3.12%2019.056,2.688%20h%201.032%20l%200.744,1.128%20-0.336,1.176%20-1.056,1.344%20-0.888,1.128%20-1.272,1.704%20-0.768,1.368%200.072,0.096%20h%200.168%20l%202.856,-0.624%201.56,-0.264%201.824,-0.312%200.84,0.384%200.096,0.384%20-0.336,0.816%20-1.968,0.48%20-2.304,0.456%20-3.432,0.816%20-0.048,0.024%200.048,0.072%201.536,0.144%200.672,0.048%20h%201.632%20l%203.024,0.216%200.792,0.528%200.456,0.624%20-0.072,0.504%20-1.224,0.6%20-1.632,-0.384%20-3.84,-0.912%20-1.296,-0.312%20h%20-0.192%20v%200.096%20l%201.104,1.08%201.992,1.8%202.52,2.328%200.12,0.576%20-0.312,0.48%20-0.336,-0.048%20-2.208,-1.68%20L%2017.76,17.808%2015.84,16.2%20h%20-0.12%20v%200.168%20l%200.432,0.648%202.352,3.528%200.12,1.08%20-0.168,0.336%20-0.624,0.216%20-0.648,-0.12%20-1.392,-1.92%20-1.416,-2.184%20-1.152,-1.944%20-0.12,0.096%20-0.696,7.248%20-0.312,0.36%20z'%20fill='%23d97757'%20id='path1'%20/%3e%3c/svg%3e"
								alt="Logo"
								class="size-8"
							/><span class="text-lg font-bold tracking-tight">88code</span>
						</div>
						<nav class="hidden items-center gap-4 md:flex">
							<a
								class="text-muted-foreground hover:text-foreground inline-flex cursor-pointer items-center rounded-md px-3 py-2 text-sm font-medium transition-colors"
								>首页</a
							><a
								class="text-muted-foreground hover:text-foreground inline-flex cursor-pointer items-center rounded-md px-3 py-2 text-sm font-medium transition-colors"
								>定价</a
							><a
								target="_blank"
								class="text-muted-foreground hover:text-foreground inline-flex cursor-pointer items-center rounded-md px-3 py-2 text-sm font-medium transition-colors"
								>文档</a
							>
						</nav>
						<div class="flex items-center gap-4">
							<button
								data-slot="button"
								class="[&amp;_svg]:pointer-events-none [&amp;_svg:not([class*='size-'])]:size-4 [&amp;_svg]:shrink-0 ring-offset-background focus-visible:ring-ring aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive hover:bg-accent/40 hover:text-accent-foreground dark:hover:bg-accent/30 hover:border-primary/50 inline-flex size-9 shrink-0 touch-manipulation items-center justify-center gap-2 rounded-full border border-transparent bg-transparent text-sm font-medium whitespace-nowrap shadow-none transition-[color,background-color,border-color,box-shadow,transform] duration-200 outline-none select-none focus-visible:ring-2 focus-visible:ring-offset-2 active:translate-y-[0.5px] active:shadow-none disabled:pointer-events-none disabled:opacity-60"
								aria-label="查看系统公告"
								><svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="lucide lucide-megaphone-icon lucide-megaphone size-4"
									><path
										d="M11 6a13 13 0 0 0 8.4-2.8A1 1 0 0 1 21 4v12a1 1 0 0 1-1.6.8A13 13 0 0 0 11 14H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2z"
									></path><path d="M6 14a12 12 0 0 0 2.4 7.2 2 2 0 0 0 3.2-2.4A8 8 0 0 1 10 14"
									></path><path d="M8 6v8"></path></svg
								></button
							><button
								data-slot="dropdown-menu-trigger"
								class="[&amp;_svg]:pointer-events-none [&amp;_svg:not([class*='size-'])]:size-4 [&amp;_svg]:shrink-0 ring-offset-background focus-visible:ring-ring aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive hover:bg-accent/40 hover:text-accent-foreground dark:hover:bg-accent/30 inline-flex size-9 shrink-0 touch-manipulation items-center justify-center gap-2 rounded-full border border-transparent bg-transparent text-sm font-medium whitespace-nowrap shadow-none transition-[color,background-color,border-color,box-shadow,transform] duration-200 outline-none select-none focus-visible:ring-2 focus-visible:ring-offset-2 active:translate-y-[0.5px] active:shadow-none disabled:pointer-events-none disabled:opacity-60"
								id="reka-dropdown-menu-trigger-v-198"
								type="button"
								aria-haspopup="menu"
								aria-expanded="false"
								data-state="closed"
								><svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="lucide lucide-globe-icon lucide-globe size-5"
									><circle cx="12" cy="12" r="10"></circle><path
										d="M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20"
									></path><path d="M2 12h20"></path></svg
								><span class="sr-only">切换语言</span></button
							><button
								data-slot="tooltip-trigger"
								class="[&amp;_svg]:pointer-events-none [&amp;_svg:not([class*='size-'])]:size-4 [&amp;_svg]:shrink-0 ring-offset-background focus-visible:ring-ring aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive hover:bg-accent/40 hover:text-accent-foreground dark:hover:bg-accent/30 inline-flex size-9 shrink-0 touch-manipulation items-center justify-center gap-2 rounded-full border border-transparent bg-transparent text-sm font-medium whitespace-nowrap shadow-none transition-[color,background-color,border-color,box-shadow,transform] duration-200 outline-none select-none focus-visible:ring-2 focus-visible:ring-offset-2 active:translate-y-[0.5px] active:shadow-none disabled:pointer-events-none disabled:opacity-60"
								data-state="closed"
								data-grace-area-trigger=""
								onclick={toggleTheme}
								><svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="lucide lucide-sun-icon lucide-sun size-5"
									><circle cx="12" cy="12" r="4"></circle><path d="M12 2v2"></path><path d="M12 20v2"
									></path><path d="m4.93 4.93 1.41 1.41"></path><path d="m17.66 17.66 1.41 1.41"
									></path><path d="M2 12h2"></path><path d="M20 12h2"></path><path
										d="m6.34 17.66-1.41 1.41"
									></path><path d="m19.07 4.93-1.41 1.41"></path></svg
								><span class="sr-only">切换主题</span></button
							><button
								data-slot="button"
								onclick={()=>location.href="/home"}
								class="[&amp;_svg]:pointer-events-none [&amp;_svg:not([class*='size-'])]:size-4 [&amp;_svg]:shrink-0 ring-offset-background focus-visible:ring-ring aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive bg-primary text-primary-foreground hover:bg-primary/90 has-[&gt;svg]:px-3 inline-flex h-9 shrink-0 touch-manipulation items-center justify-center gap-2 rounded-full border border-transparent px-6 py-2 text-sm font-medium whitespace-nowrap shadow-[0_3px_2px_-2px_color-mix(in_oklab,var(--primary)_30%,transparent),0_4px_3px_-2px_color-mix(in_oklab,var(--primary)_45%,transparent)] transition-[color,background-color,border-color,box-shadow,transform] duration-200 outline-none select-none focus-visible:ring-2 focus-visible:ring-offset-2 active:translate-y-[0.5px] active:shadow-none disabled:pointer-events-none disabled:opacity-60"
								>控制台</button
							>
						</div>
					</div>
				</header>
				<div class="flex flex-col items-center pt-28 pb-20 text-center md:pt-32 md:pb-28">
					<div class="max-w-3xl space-y-6">
						<div class="space-y-4">
							<h1 class="text-4xl leading-tight font-semibold tracking-tight md:text-5xl lg:text-6xl">
								<span class="block text-5xl md:text-6xl lg:text-7xl">88code</span><span
									class="block bg-gradient-to-r from-[#b45309] to-[#d17556] bg-clip-text text-transparent dark:from-[#fed7aa] dark:to-[#d17556]"
									>平价 AI 编码中转站</span
								>
							</h1>
							<p class="text-muted-foreground mx-auto max-w-2xl text-base md:text-lg">
								释放创意潜能,提升开发效率。为开发者打造的下一代智能编程体验,让代码编写从未如此简单。
							</p>
						</div>
						<div class="flex flex-wrap items-center justify-center gap-4 pt-2">
							<button
								data-slot="button"
								class="[&amp;_svg]:pointer-events-none [&amp;_svg:not([class*='size-'])]:size-4 [&amp;_svg]:shrink-0 ring-offset-background focus-visible:ring-ring aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive bg-primary text-primary-foreground hover:bg-primary/90 has-[&gt;svg]:px-4 inline-flex h-10 shrink-0 touch-manipulation items-center justify-center gap-2 rounded-full border border-transparent px-7 text-sm font-medium whitespace-nowrap shadow-[0_3px_2px_-2px_color-mix(in_oklab,var(--primary)_30%,transparent),0_4px_3px_-2px_color-mix(in_oklab,var(--primary)_45%,transparent)] transition-[color,background-color,border-color,box-shadow,transform] duration-200 outline-none select-none focus-visible:ring-2 focus-visible:ring-offset-2 active:translate-y-[0.5px] active:shadow-none disabled:pointer-events-none disabled:opacity-60"
								onclick={() => {window.location.href = '/home'}}
								>进入控制台 <svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="lucide lucide-arrow-right-icon lucide-arrow-right ml-2 size-4"
									><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg
								></button
							>
						</div>
						<div
							class="text-muted-foreground/90 flex flex-wrap justify-center gap-3 pt-6 text-xs md:text-sm"
						>
							<span class="bg-background/60 rounded-full border border-white/10 px-4 py-1.5"
								>灵感代码生成</span
							><span class="bg-background/60 rounded-full border border-white/10 px-4 py-1.5"
								>深度代码理解</span
							><span class="bg-background/60 rounded-full border border-white/10 px-4 py-1.5"
								>动态文档生成</span
							>
						</div>
					</div>
				</div>
			</div>
			<div
				class="text-muted-foreground/80 pointer-events-none absolute bottom-12 left-1/2 z-[50] flex -translate-x-1/2 flex-col items-center gap-2"
			>
				<span class="text-sm">了解开发者为何选择 88code</span><svg
					xmlns="http://www.w3.org/2000/svg"
					width="24"
					height="24"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="lucide lucide-chevron-down-icon lucide-chevron-down size-5 animate-bounce"
					><path d="m6 9 6 6 6-6"></path></svg
				>
			</div>
		</section>
		<section class="bg-background pt-16 md:pt-20">
			<div
				class="container mx-auto grid items-start gap-10 px-6 py-16 md:grid-cols-[minmax(0,1.1fr)_minmax(0,1fr)] md:px-8 md:py-20"
			>
				<div class="max-w-xl space-y-4" style="opacity: 1; transform: translateY(0rem);">
					<p class="text-sm font-medium text-[#d17556]">我们的原则</p>
					<h2 class="text-3xl font-semibold tracking-tight md:text-4xl">
						专为日常编码而设计的 <span class="text-[#d17556]">中转体验</span>
					</h2>
					<p class="text-muted-foreground">
						88code 为您提供实惠的价格,让每一个用户都能享受到 AI 编码的便利。
					</p>
					<p class="text-muted-foreground">
						一条 88code 中转线路,统一承载 Claude Code 和 CodeX,拉平不同平台的 API
						配额和网络环境,把时间还给你的代码,而不是配置面板。
					</p>
					<div class="grid gap-4 pt-4 md:grid-cols-2">
						<div class="space-y-1">
							<h3 class="text-sm font-semibold">减少配置复杂度</h3>
							<p class="text-muted-foreground text-xs">
								统一的域名与密钥格式,覆盖常见 IDE 插件与 CLI 工具。一键配置环境。
							</p>
						</div>
						<div class="space-y-1">
							<h3 class="text-sm font-semibold">计费策略准确</h3>
							<p class="text-muted-foreground text-xs">
								与官方计价方式一致*,真实反映模型实际使用情况。
							</p>
						</div>
						<div class="space-y-1">
							<h3 class="text-sm font-semibold">费用透明</h3>
							<p class="text-muted-foreground text-xs">
								每一次调用都可追溯,轻松掌握模型的真实使用情况。
							</p>
						</div>
						<div class="space-y-1">
							<h3 class="text-sm font-semibold">只做对开发者有用的功能</h3>
							<p class="text-muted-foreground text-xs">
								集中资源在编码相关模型与链路优化上,把预算花在刀刃上。
							</p>
						</div>
					</div>
					<p class="text-muted-foreground text-xs">
						*指Token计数和缓存计费等计费策略,部分模型可能有额外倍率。
					</p>
				</div>
				<div
					class="from-background/60 via-background/40 to-background/80 space-y-4 rounded-2xl border border-dashed border-white/10 bg-gradient-to-br p-6 md:p-7"
					style="opacity: 1; transform: translateY(0rem);"
				>
					<p class="text-muted-foreground text-xs font-medium tracking-[0.25em] uppercase">
						CODING METRICS
					</p>
					<div class="space-y-3 text-sm">
						<div>
							<div class="text-muted-foreground mb-1 flex items-center justify-between text-xs">
								<span>平均首 token 延迟*</span><span>&lt; 2000 ms</span>
							</div>
							<div class="bg-muted/40 h-2 overflow-hidden rounded-full">
								<div class="h-full w-2/5 rounded-full bg-[#d17556]"></div>
							</div>
						</div>
						<div>
							<div class="text-muted-foreground mb-1 flex items-center justify-between text-xs">
								<span>缓存节省成本*</span><span>&gt; 60.0%</span>
							</div>
							<div class="bg-muted/40 h-2 overflow-hidden rounded-full">
								<div class="h-full w-[60%] rounded-full bg-[#f0b39a]"></div>
							</div>
						</div>
						<div>
							<div class="text-muted-foreground mb-1 flex items-center justify-between text-xs">
								<span>真实使用费率</span><span>低至 ￥0.15/USD</span>
							</div>
							<div class="bg-muted/40 h-2 overflow-hidden rounded-full">
								<div class="h-full w-[30%] rounded-full bg-[#f7d0bd]"></div>
							</div>
						</div>
					</div>
					<p class="text-muted-foreground pt-1 text-[0.7rem]">
						* 指在典型国内网络环境、官方 CLI
						场景下测得的经验数据,具体表现会随地区、运营商与模型不同而略有差异。<br /> * 在典型长会话编码场景中,相较完全不使用缓存,缓存机制可为用户节省超过
						60% 的模型调用成本。
					</p>
				</div>
			</div>
		</section>
		<section class="container mx-auto px-6 py-16 md:px-8 md:py-20">
			<div class="mb-10 space-y-3 text-center" style="opacity: 1;">
				<h2 class="text-3xl font-semibold tracking-tight">为什么开发者选择用 88code 中转</h2>
				<p class="text-muted-foreground">
					不是简单的「API 代理」,而是围绕日常编码工作流打磨的一整套中转体验。
				</p>
			</div>
			<div class="grid gap-6 md:grid-cols-3">
				<article style="opacity: 1; transform: translateY(0rem);">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 flex h-full flex-col gap-2 rounded-xl border border-white/10 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-4 flex size-12 items-center justify-center rounded-lg bg-[#d17556]/10">
								<svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="lucide lucide-zap-icon lucide-zap size-6 text-[#d17556]"
									><path
										d="M4 14a1 1 0 0 1-.78-1.63l9.9-10.2a.5.5 0 0 1 .86.46l-1.92 6.02A1 1 0 0 0 13 10h7a1 1 0 0 1 .78 1.63l-9.9 10.2a.5.5 0 0 1-.86-.46l1.92-6.02A1 1 0 0 0 11 14z"
									></path></svg
								>
							</div>
							<h3 data-slot="card-title" class="leading-none font-semibold">
								一键适配主流 IDE / CLI
							</h3>
						</div>
						<div data-slot="card-content" class="px-6">
							<p data-slot="card-description" class="text-muted-foreground text-sm">
								原生适配 Claude Code、CodeX,定制的一键配置工具助您轻松上手。
							</p>
						</div>
					</div>
				</article>
				<article style="opacity: 1; transform: translateY(0rem);">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 flex h-full flex-col gap-2 rounded-xl border border-white/10 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-4 flex size-12 items-center justify-center rounded-lg bg-[#d17556]/10">
								<svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="lucide lucide-shield-icon lucide-shield size-6 text-[#d17556]"
									><path
										d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"
									></path></svg
								>
							</div>
							<h3 data-slot="card-title" class="leading-none font-semibold">稳定守护海外模型访问</h3>
						</div>
						<div data-slot="card-content" class="px-6">
							<p data-slot="card-description" class="text-muted-foreground text-sm">
								企业级后端集群统一对接海外供应商,优化线路 + 多节点容灾 +
								自动重试,为长时间编码会话保驾护航
							</p>
						</div>
					</div>
				</article>
				<article style="opacity: 1; transform: translateY(0rem);">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 flex h-full flex-col gap-2 rounded-xl border border-white/10 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-4 flex size-12 items-center justify-center rounded-lg bg-[#d17556]/10">
								<svg
									xmlns="http://www.w3.org/2000/svg"
									width="24"
									height="24"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="lucide lucide-globe-icon lucide-globe size-6 text-[#d17556]"
									><circle cx="12" cy="12" r="10"></circle><path
										d="M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20"
									></path><path d="M2 12h20"></path></svg
								>
							</div>
							<h3 data-slot="card-title" class="leading-none font-semibold">倍率规则透明可查</h3>
						</div>
						<div data-slot="card-content" class="px-6">
							<p data-slot="card-description" class="text-muted-foreground text-sm">
								拒绝不透明积分制,使用和调整记录全部可追溯,让每一份账单都算得清。
							</p>
						</div>
					</div>
				</article>
			</div>
		</section>
		<section class="container mx-auto px-6 py-16 md:px-8 md:py-20">
			<div class="mb-10 space-y-3 text-center" style="opacity: 1;">
				<h2 class="text-3xl font-semibold tracking-tight">透明公开的模型定价</h2>
				<p class="text-muted-foreground mx-auto max-w-2xl text-sm md:text-base">
					全站额度与美元一致*,模型定价与官方 API 定价一致。所有价格以每百万 Token (MTok)
					计算,缓存计费让连续多轮对话更省钱。
				</p>
			</div>
			<div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
				<div style="opacity: 1; transform: translateY(0rem);">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 flex h-full max-w-md flex-col gap-2 rounded-xl border border-white/10 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 pb-3 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-2 flex items-center justify-between">
								<span class="text-muted-foreground text-xs">Anthropic</span>
								<div
									data-slot="badge"
									class="[&amp;&gt;svg]:size-3 [&amp;&gt;svg]:pointer-events-none focus-visible:border-ring focus-visible:ring-ring/50 aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive [a&amp;]:hover:bg-primary/90 inline-flex w-fit shrink-0 items-center justify-center gap-1 overflow-hidden rounded-full border border-[#d17556]/40 bg-[#d17556]/15 px-2 py-0.5 text-[0.65rem] font-medium whitespace-nowrap text-[#92400e] transition-[color,box-shadow] focus-visible:ring-[3px] dark:text-[#ffd7c6]"
								>
									高效智能
								</div>
							</div>
							<h3 data-slot="card-title" class="text-lg font-semibold">Claude Opus 4.5</h3>
							<p data-slot="card-description" class="text-muted-foreground mt-1 text-xs">
								强大的智能模型,专为构建 Agent 和编码任务设计
							</p>
						</div>
						<div data-slot="card-content" class="space-y-3 px-6">
							<div class="grid grid-cols-2 gap-3">
								<div class="space-y-1">
									<p class="text-muted-foreground text-[0.65rem] tracking-wider uppercase">输入</p>
									<p class="text-foreground text-base font-semibold">$5</p>
									<p class="text-muted-foreground/70 text-[0.6rem]">/ MTok</p>
								</div>
								<div class="space-y-1">
									<p class="text-muted-foreground text-[0.65rem] tracking-wider uppercase">输出</p>
									<p class="text-base font-semibold text-[#d17556]">$25</p>
									<p class="text-muted-foreground/70 text-[0.6rem]">/ MTok</p>
								</div>
							</div>
							<div class="border-t border-white/5 pt-2">
								<p class="text-muted-foreground mb-2 text-[0.65rem] tracking-wider uppercase">
									缓存价格
								</p>
								<div class="grid grid-cols-2 gap-3">
									<div class="space-y-0.5">
										<p class="text-muted-foreground/70 text-[0.6rem]">写入</p>
										<p class="text-sm font-medium">$6.25</p>
									</div>
									<div class="space-y-0.5">
										<p class="text-muted-foreground/70 text-[0.6rem]">读取</p>
										<p class="text-sm font-medium">$0.50</p>
									</div>
								</div>
							</div>
						</div>
					</div>
				</div>
				<div style="opacity: 1; transform: translateY(0rem);">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 flex h-full max-w-md flex-col gap-2 rounded-xl border border-white/10 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 pb-3 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-2 flex items-center justify-between">
								<span class="text-muted-foreground text-xs">Anthropic</span>
								<div
									data-slot="badge"
									class="[&amp;&gt;svg]:size-3 [&amp;&gt;svg]:pointer-events-none focus-visible:border-ring focus-visible:ring-ring/50 aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive [a&amp;]:hover:bg-primary/90 inline-flex w-fit shrink-0 items-center justify-center gap-1 overflow-hidden rounded-full border border-[#d17556]/40 bg-[#d17556]/15 px-2 py-0.5 text-[0.65rem] font-medium whitespace-nowrap text-[#92400e] transition-[color,box-shadow] focus-visible:ring-[3px] dark:text-[#ffd7c6]"
								>
									性价比之选
								</div>
							</div>
							<h3 data-slot="card-title" class="text-lg font-semibold">Claude Sonnet 4.5</h3>
							<p data-slot="card-description" class="text-muted-foreground mt-1 text-xs">
								智能、成本与速度的最佳平衡
							</p>
						</div>
						<div data-slot="card-content" class="space-y-3 px-6">
							<div class="grid grid-cols-2 gap-3">
								<div class="space-y-1">
									<p class="text-muted-foreground text-[0.65rem] tracking-wider uppercase">输入</p>
									<p class="text-foreground text-base font-semibold">$3</p>
									<p class="text-muted-foreground/70 text-[0.6rem]">/ MTok</p>
								</div>
								<div class="space-y-1">
									<p class="text-muted-foreground text-[0.65rem] tracking-wider uppercase">输出</p>
									<p class="text-base font-semibold text-[#d17556]">$15</p>
									<p class="text-muted-foreground/70 text-[0.6rem]">/ MTok</p>
								</div>
							</div>
							<div class="border-t border-white/5 pt-2">
								<p class="text-muted-foreground mb-2 text-[0.65rem] tracking-wider uppercase">
									缓存价格
								</p>
								<div class="grid grid-cols-2 gap-3">
									<div class="space-y-0.5">
										<p class="text-muted-foreground/70 text-[0.6rem]">写入</p>
										<p class="text-sm font-medium">$3.75</p>
									</div>
									<div class="space-y-0.5">
										<p class="text-muted-foreground/70 text-[0.6rem]">读取</p>
										<p class="text-sm font-medium">$0.30</p>
									</div>
								</div>
							</div>
						</div>
					</div>
				</div>
				<div style="opacity: 1; transform: translateY(0rem);">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 flex h-full max-w-md flex-col gap-2 rounded-xl border border-white/10 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 pb-3 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-2 flex items-center justify-between">
								<span class="text-muted-foreground text-xs">OpenAI</span>
								<div
									data-slot="badge"
									class="[&amp;&gt;svg]:size-3 [&amp;&gt;svg]:pointer-events-none focus-visible:border-ring focus-visible:ring-ring/50 aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive [a&amp;]:hover:bg-primary/90 inline-flex w-fit shrink-0 items-center justify-center gap-1 overflow-hidden rounded-full border border-[#d17556]/40 bg-[#d17556]/15 px-2 py-0.5 text-[0.65rem] font-medium whitespace-nowrap text-[#92400e] transition-[color,box-shadow] focus-visible:ring-[3px] dark:text-[#ffd7c6]"
								>
									深入分析
								</div>
							</div>
							<h3 data-slot="card-title" class="text-lg font-semibold">GPT-5</h3>
							<p data-slot="card-description" class="text-muted-foreground mt-1 text-xs">
								先进的跨行业编码与智能体任务模型,性价比之选
							</p>
						</div>
						<div data-slot="card-content" class="space-y-3 px-6">
							<div class="grid grid-cols-2 gap-3">
								<div class="space-y-1">
									<p class="text-muted-foreground text-[0.65rem] tracking-wider uppercase">输入</p>
									<p class="text-foreground text-base font-semibold">$1.25</p>
									<p class="text-muted-foreground/70 text-[0.6rem]">/ MTok</p>
								</div>
								<div class="space-y-1">
									<p class="text-muted-foreground text-[0.65rem] tracking-wider uppercase">输出</p>
									<p class="text-base font-semibold text-[#d17556]">$10</p>
									<p class="text-muted-foreground/70 text-[0.6rem]">/ MTok</p>
								</div>
							</div>
							<div class="border-t border-white/5 pt-2">
								<p class="text-muted-foreground mb-2 text-[0.65rem] tracking-wider uppercase">
									缓存价格
								</p>
								<div class="grid grid-cols-2 gap-3">
									<div class="space-y-0.5">
										<p class="text-muted-foreground/70 text-[0.6rem]">写入</p>
										<p class="text-sm font-medium">-</p>
									</div>
									<div class="space-y-0.5">
										<p class="text-muted-foreground/70 text-[0.6rem]">读取</p>
										<p class="text-sm font-medium">$0.125</p>
									</div>
								</div>
							</div>
						</div>
					</div>
				</div>
			</div>
			<p class="text-muted-foreground mt-8 text-center text-xs" style="opacity: 1;">
				* 以上为官方基础定价,实际费用可能因倍率调整而有所不同,详见控制台倍率说明。
			</p>
		</section>
		<section id="planPricing" class="container mx-auto px-6 pt-20 pb-20 md:px-8 md:pt-24 md:pb-24">
			<div class="mx-auto mb-10 max-w-2xl space-y-3 text-center" style="opacity: 1;">
				<p class="text-muted-foreground text-xs font-semibold tracking-[0.25em] uppercase">
					PLAN BUNDLES
				</p>
				<h2 class="text-3xl font-semibold tracking-tight md:text-4xl">
					适合不同阶段开发者的 <span class="text-[#d17556]">套餐定价</span>
				</h2>
				<p class="text-muted-foreground text-sm md:text-base">
					我们为常驻开发者准备了更实惠的订阅套餐。
				</p>
			</div>
			<div class="grid gap-6 md:grid-cols-3">
				<div style="opacity: 1; transform: none;">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 relative flex h-full flex-col gap-2 rounded-xl border border-white/10 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 pb-4 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-2 flex items-center justify-between">
								<span class="text-muted-foreground text-xs font-medium">按量付费</span>
								<div
									data-slot="badge"
									class="[&amp;&gt;svg]:size-3 [&amp;&gt;svg]:pointer-events-none focus-visible:border-ring focus-visible:ring-ring/50 aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive [a&amp;]:hover:bg-primary/90 inline-flex w-fit shrink-0 items-center justify-center gap-1 overflow-hidden rounded-full border border-[#d17556]/40 bg-[#d17556]/15 px-2 py-0.5 text-[0.65rem] font-medium whitespace-nowrap text-[#92400e] transition-[color,box-shadow] focus-visible:ring-[3px] dark:text-[#ffd7c6]"
								>
									自由使用
								</div>
							</div>
							<h3 data-slot="card-title" class="text-xl font-semibold">PAYGO套餐</h3>
							<p data-slot="card-description" class="text-muted-foreground mt-2 text-xs">
								按量付费,一次性获取额度,额度不过期。
							</p>
						</div>
						<div data-slot="card-content" class="space-y-4 px-6">
							<div class="flex items-baseline gap-2">
								<span class="text-foreground text-3xl font-semibold">¥66.00</span><span
									class="text-muted-foreground text-xs">/ 165美元 起</span
								>
							</div>
							<ul class="text-muted-foreground space-y-2 text-sm">
								<li>• 覆盖主流 Claude / Codex 编码模型调用</li>
								<li>• 适合少量使用,随用随停</li>
								<li>• 共可用 165美元 Claude 或 330美元 Codex</li>
							</ul>
						</div>
					</div>
				</div>
				<div style="opacity: 1; transform: none;">
					<div
						data-slot="card"
						class="text-card-foreground relative flex h-full flex-col gap-2 rounded-xl border border-[#f97316]/40 bg-[#fff7ed] pb-6 shadow-[0_0_40px_rgba(248,113,40,0.35)] dark:bg-[#1f1411]/80"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 pb-4 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-2 flex items-center justify-between">
								<span class="text-xs font-medium text-[#7c2d12] dark:text-[#fed7aa]">包月付费</span>
								<div
									data-slot="badge"
									class="[&amp;&gt;svg]:size-3 [&amp;&gt;svg]:pointer-events-none focus-visible:border-ring focus-visible:ring-ring/50 aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive [a&amp;]:hover:bg-primary/90 inline-flex w-fit shrink-0 items-center justify-center gap-1 overflow-hidden rounded-full border border-transparent bg-[#f97316] px-2 py-0.5 text-[0.65rem] font-medium whitespace-nowrap text-white transition-[color,box-shadow] focus-visible:ring-[3px]"
								>
									最受欢迎
								</div>
							</div>
							<h3 data-slot="card-title" class="text-xl font-semibold text-[#7c2d12] dark:text-white">
								包月付费套餐
							</h3>
							<p
								data-slot="card-description"
								class="mt-2 text-xs text-orange-900/80 dark:text-orange-100/80"
							>
								包月付费,每天固定可用额度,额度不结转。
							</p>
						</div>
						<div data-slot="card-content" class="space-y-4 px-6">
							<div class="flex items-baseline gap-2">
								<span class="text-3xl font-semibold text-[#7c2d12] dark:text-white">¥198.00</span
								><span class="text-xs text-orange-900/80 dark:text-orange-100/80">/ 月 起</span>
							</div>
							<ul class="space-y-2 text-sm text-orange-900/90 dark:text-orange-100/90">
								<li>• 覆盖主流 Claude / Codex 编码模型调用</li>
								<li>• 每天可用 40美元 Claude 或 80美元 Codex</li>
								<li>• 可与PAYGO套餐同时使用</li>
							</ul>
						</div>
					</div>
				</div>
				<div style="opacity: 1; transform: none;">
					<div
						data-slot="card"
						class="text-card-foreground bg-background/60 relative flex h-full flex-col gap-2 rounded-xl border border-dashed border-white/15 pb-6 shadow-sm"
					>
						<div
							data-slot="card-header"
							class="@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-1.5 px-6 pt-6 pb-4 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6"
						>
							<div class="mb-2 flex items-center justify-between">
								<span class="text-muted-foreground text-xs font-medium">企业 / 部门</span>
								<div
									data-slot="badge"
									class="[&amp;&gt;svg]:size-3 [&amp;&gt;svg]:pointer-events-none focus-visible:border-ring focus-visible:ring-ring/50 aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive text-foreground [a&amp;]:hover:bg-accent [a&amp;]:hover:text-accent-foreground inline-flex w-fit shrink-0 items-center justify-center gap-1 overflow-hidden rounded-full border border-white/40 px-2 py-0.5 text-[0.65rem] font-medium whitespace-nowrap transition-[color,box-shadow] focus-visible:ring-[3px]"
								>
									按需定制
								</div>
							</div>
							<h3 data-slot="card-title" class="text-xl font-semibold">定制套餐</h3>
							<p data-slot="card-description" class="text-muted-foreground mt-2 text-xs">
								适合有并发率要求、预算管控和集中管理需求的团队。
							</p>
						</div>
						<div data-slot="card-content" class="space-y-4 px-6">
							<div class="flex items-baseline gap-2">
								<span class="text-foreground text-lg font-semibold">按需定价</span>
							</div>
							<ul class="text-muted-foreground space-y-2 text-sm">
								<li>• 支持高级审计,团队使用</li>
								<li>• 专享高吞吐量通道,保障业务零延迟</li>
								<li>• 专属技术支持与接入咨询</li>
							</ul>
							<div class="pt-2">
								<a
									href="/contact-service"
									class="inline-flex items-center text-xs text-[#d17556] transition-colors hover:text-[#f97316]"
									>联系客服获取定制报价 <svg
										xmlns="http://www.w3.org/2000/svg"
										width="24"
										height="24"
										viewBox="0 0 24 24"
										fill="none"
										stroke="currentColor"
										stroke-width="2"
										stroke-linecap="round"
										stroke-linejoin="round"
										class="lucide lucide-arrow-right-icon lucide-arrow-right ml-1 size-3"
										><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg
									></a
								>
							</div>
						</div>
					</div>
				</div>
			</div>
			<p class="text-muted-foreground mt-8 text-center text-xs" style="opacity: 1;">
				* 上述套餐为示意性展示,实际价格与权益请以控制台「订阅」页面与官方公告为准。
			</p>
			<div class="mt-10 flex justify-center" style="opacity: 1;">
				<button
					data-slot="button"
					class="[&amp;_svg]:pointer-events-none [&amp;_svg:not([class*='size-'])]:size-4 [&amp;_svg]:shrink-0 ring-offset-background focus-visible:ring-ring aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive bg-primary text-primary-foreground hover:bg-primary/90 has-[&gt;svg]:px-4 inline-flex h-10 shrink-0 touch-manipulation items-center justify-center gap-2 rounded-full border border-transparent px-7 text-sm font-medium whitespace-nowrap shadow-[0_3px_2px_-2px_color-mix(in_oklab,var(--primary)_30%,transparent),0_4px_3px_-2px_color-mix(in_oklab,var(--primary)_45%,transparent)] transition-[color,background-color,border-color,box-shadow,transform] duration-200 outline-none select-none focus-visible:ring-2 focus-visible:ring-offset-2 active:translate-y-[0.5px] active:shadow-none disabled:pointer-events-none disabled:opacity-60"
					>立即订阅 <svg
						xmlns="http://www.w3.org/2000/svg"
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="lucide lucide-arrow-right-icon lucide-arrow-right ml-2 size-4"
						><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg
					></button
				>
			</div>
		</section>
		<footer class="border-t py-8">
			<div
				class="text-muted-foreground container mx-auto flex flex-col items-center gap-2 px-4 text-center text-sm"
			>
				<p>© 2025 88code.org. All rights reserved.</p>
				<p class="text-muted-foreground/80 flex items-center gap-1 text-xs">
					<svg
						xmlns="http://www.w3.org/2000/svg"
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="lucide lucide-git-branch-icon lucide-git-branch size-3"
						><line x1="6" x2="6" y1="3" y2="15"></line><circle cx="18" cy="6" r="3"></circle><circle
							cx="6"
							cy="18"
							r="3"
						></circle><path d="M18 9a9 9 0 0 1-9 9"></path></svg
					><span class="tracking-tight">5234eef6</span>
				</p>
			</div>
		</footer>
	</main>
</div>

<style>
@keyframes ray {
    0% {
        background-position: 50% 50%,50% 50%
    }

    to {
        background-position: 350% 50%,350% 50%
    }
}

.ray {
    --stripes: repeating-linear-gradient( 100deg, #fff 0%, #fff 7%, transparent 10%, transparent 12%, #fff 16% );
    --stripesDark: repeating-linear-gradient( 100deg, #000 0%, #000 7%, transparent 10%, transparent 12%, #000 16% );
    --rainbow: repeating-linear-gradient( 100deg, #60a5fa 10%, #e879f9 16%, #5eead4 22%, #60a5fa 30% );
    contain: strict;
    contain-intrinsic-size: 100vw 40vh;
    background-image: var(--stripes),var(--rainbow);
    background-size: 300%,200%;
    background-position: 50% 50%,50% 50%;
    height: inherit;
    -webkit-transform: translateZ(0);
    -webkit-perspective: 1000;
    -webkit-backface-visibility: hidden;
    filter: invert(100%);
    -webkit-mask-image: radial-gradient(ellipse at 100% 0%,black 40%,transparent 70%);
    mask-image: radial-gradient(ellipse at 100% 0%,black 40%,transparent 70%);
    pointer-events: none
}

.ray:after {
    content: "";
    position: absolute;
    inset: 0;
    background-image: var(--stripes),var(--rainbow);
    background-size: 200%,100%;
    mix-blend-mode: difference
}

.-animate.ray:after {
    animation: ray 90s linear infinite
}

.-static.ray:after {
    animation: unset!important
}

.dark .ray {
    background-image: var(--stripesDark),var(--rainbow);
    filter: opacity(50%) saturate(200%)
}

.dark .ray:after {
    background-image: var(--stripesDark),var(--rainbow)
}

</style>