<script lang="ts">
	import '../layout.css';
	import { browser } from '$app/environment';
	import { page } from '$app/stores';
	import Icon from '@iconify/svelte';

	import SidebarGroup from '$lib/components/SidebarGroup.svelte';

	let { children } = $props();

	// Sidebar collapsed state
	let sidebarCollapsed = $state(false);

	// Theme state using Svelte 5 runes
	let theme = $state<'light' | 'dark'>('dark');

	// Initialize theme from localStorage
	if (browser) {
		const savedTheme = localStorage.getItem('theme') as 'light' | 'dark' | null;
		if (savedTheme) {
			theme = savedTheme;
		} else {
			// Check system preference
			const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
			theme = prefersDark ? 'dark' : 'light';
		}

		// Load sidebar state
		const savedSidebarState = localStorage.getItem('sidebarCollapsed');
		if (savedSidebarState !== null) {
			sidebarCollapsed = savedSidebarState === 'true';
		}
	}

	// Apply theme to document
	$effect(() => {
		if (browser) {
			document.documentElement.classList.toggle('dark', theme === 'dark');
			localStorage.setItem('theme', theme);
		}
	});

	// Save sidebar state
	$effect(() => {
		if (browser) {
			localStorage.setItem('sidebarCollapsed', String(sidebarCollapsed));
		}
	});

	function toggleTheme() {
		theme = theme === 'light' ? 'dark' : 'light';
	}

	function toggleSidebar() {
		sidebarCollapsed = !sidebarCollapsed;
	}

	function handleLogout() {
		// TODO: Implement logout logic
		console.log('Logout clicked');
	}

	// Sidebar navigation items
	const commonFeatures = [
		{ icon: 'mdi:view-dashboard', label: '仪表盘', href: '/home/dashboard' },
		{ icon: 'mdi:notebook', label: '我的订阅', href: '/home/subscriptions' },
		{ icon: 'mdi:file-document', label: '获取订阅', href: '/home/get-subscription' },
		{ icon: 'mdi:history', label: '使用记录', href: '/home/usage' },
		{ icon: 'mdi:key', label: 'API密钥', href: '/home/api-keys' }
	];

	const moreServices = [
		{ icon: 'mdi:gift', label: '我的兑换码', href: '/home/redeem' },
		{ icon: 'mdi:trending-up', label: '推荐奖励', href: '/home/referral' },
		{ icon: 'mdi:trophy', label: '排行榜', href: '/home/leaderboard' }
	];

	const supportAndMessages = [
		{ icon: 'mdi:lifebuoy', label: '工单支持', href: '/home/support' },
		{ icon: 'mdi:bell', label: '系统公告', href: '/home/announcements' },
		{ icon: 'mdi:email', label: '站内信', href: '/home/messages' },
		{ icon: 'mdi:cog', label: '个人设置', href: '/home/settings' }
	];
</script>

<div class="h-screen flex w-full overflow-hidden transition-colors duration-300">
	<!-- Left Sidebar -->
	<aside
		class="h-full overflow-y-auto border-r border-border flex flex-col transition-all duration-300 shrink-0"
		class:w-64={!sidebarCollapsed}
		class:w-16={sidebarCollapsed}
	>
		<!-- Logo and Brand -->
		<div class="px-4 pt-4 border-border">
			<div class="flex items-center gap-3">
				<div class="w-8 h-8 rounded-lg bg-primary flex items-center justify-center shrink-0">
					<Icon icon="mdi:code-braces" class="text-primary-foreground text-xl" />
				</div>
				<div
					class="overflow-hidden transition-all duration-300 ease-in-out"
					style="max-width: {sidebarCollapsed ? '0' : '200px'}; opacity: {sidebarCollapsed ? '0' : '1'};"
				>
					<h1 class="text-lg font-bold whitespace-nowrap">88code</h1>
					<p class="text-xs text-muted-foreground whitespace-nowrap">平价 AI 编码中转站</p>
				</div>
			</div>
		</div>

		<!-- Navigation Groups -->
		<div class="flex-1 py-4 space-y-6 overflow-y-auto">
			<SidebarGroup label="常用功能" items={commonFeatures} collapsed={sidebarCollapsed} />
			<SidebarGroup label="更多服务" items={moreServices} collapsed={sidebarCollapsed} />
			<SidebarGroup label="支持与消息" items={supportAndMessages} collapsed={sidebarCollapsed} />
		</div>

		<!-- User Profile at Bottom -->
		<div class="border-t border-border relative user-menu-container transition-all duration-300 ease-in-out " style="padding: 0.4rem;" >
			<div class="w-full flex items-center gap-3 rounded-lg transition-all duration-300 ease-in-out relative overflow-hidden"
				style="padding: {sidebarCollapsed ? '0.5rem' : '0.75rem'}; background-color: {sidebarCollapsed ? 'transparent' : 'oklch(var(--color-sidebar-accent) / 0.5)'};"
			>
				<div class="w-8 h-8 rounded-full bg-primary flex items-center justify-center shrink-0">
					<span class="text-primary-foreground text-sm font-medium">1</span>
				</div>
				<div
					class="min-w-0 overflow-hidden transition-all duration-300 ease-in-out"
					style="max-width: {sidebarCollapsed ? '0' : '120px'}; opacity: {sidebarCollapsed ? '0' : '1'};"
				>
					<div class="text-sm font-medium truncate whitespace-nowrap text-left">1779895255@...</div>
					<div class="flex items-center gap-1 text-xs">
						<span class="px-2 py-0.5 bg-accent text-accent-foreground rounded font-medium whitespace-nowrap">VIP3</span>
					</div>
				</div>
				<div class="flex-1"></div>
				<button
					type="button"
					onclick={handleLogout}
					class="text-muted-foreground hover:text-destructive transition-all duration-300 ease-in-out shrink-0 overflow-hidden"
					style="max-width: {sidebarCollapsed ? '0' : '24px'}; opacity: {sidebarCollapsed ? '0' : '1'};"
					title="退出登录"
				>
					<Icon icon="mdi:logout" class="text-xl" />
				</button>
			</div>
		</div>
	</aside>

	<!-- Main Content Area -->
	<div class="flex-1 flex flex-col h-full w-full overflow-hidden">
		<!-- Top Navigation Bar - Fixed -->
		<header class="h-16 w-full border-b border-border flex items-center px-6 gap-4 shrink-0">
			<button
				type="button"
				onclick={toggleSidebar}
				class="p-2 rounded-lg hover:bg-muted text-muted-foreground hover:text-foreground transition-colors"
				aria-label="Toggle sidebar"
			>
				<Icon icon="mdi:menu" class="text-xl" />
			</button>

			<div class="flex-1"></div>

			<div class="flex items-center gap-2">
				<button
					type="button"
					class="p-2 rounded-lg hover:bg-muted text-muted-foreground hover:text-foreground transition-colors"
					aria-label="Announcements"
				>
					<Icon icon="mdi:bullhorn" class="text-xl" />
				</button>

				<button
					type="button"
					class="p-2 rounded-lg hover:bg-muted text-muted-foreground hover:text-foreground transition-colors relative"
					aria-label="Notifications"
				>
					<Icon icon="mdi:bell" class="text-xl" />
				</button>

				<button
					type="button"
					class="p-2 rounded-lg hover:bg-muted text-muted-foreground hover:text-foreground transition-colors"
					aria-label="Language"
				>
					<Icon icon="mdi:web" class="text-xl" />
				</button>

				<button
					type="button"
					onclick={toggleTheme}
					class="p-2 rounded-lg hover:bg-muted text-muted-foreground hover:text-foreground transition-colors"
					aria-label="Toggle theme"
				>
					<Icon icon={theme === 'dark' ? 'mdi:weather-night' : 'mdi:weather-sunny'} class="text-xl" />
				</button>
			</div>
		</header>

		<!-- Page Content - Scrollable -->
		<main class="flex-1 w-full overflow-y-auto">
			{@render children()}
		</main>
	</div>
</div>
