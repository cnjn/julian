<script lang="ts">
	const stats = [
		{ id: 1, icon: '🔑', title: 'API 密钥', value: '1', subtitle: '活跃: 1' },
		{ id: 2, icon: '📋', title: '订阅状态', value: '1', subtitle: '活跃订阅' },
		{ id: 3, icon: '📈', title: '今日 Token', value: '8.27M', subtitle: '今日费用: $8.8677', color: 'text-green-500' },
		{ id: 4, icon: '💎', title: '总 Token', value: '19.47M', subtitle: '总费用: $40.3172', color: 'text-green-500' }
	];

	const quickActions = [
		{ id: 1, icon: '📖', title: 'Claude C...' },
		{ id: 2, icon: '📚', title: 'Codex 教程' },
		{ id: 3, icon: '💻', title: '小白一键...' },
		{ id: 4, icon: '⚙️', title: 'VSCode ...' },
		{ id: 5, icon: '📊', title: 'CC Statu...' }
	];

	const announcements = [
		{
			id: 1,
			title: '渠道变更通知 1229',
			date: '2025/12/29',
			content: '88code大幅涨价通知\n\n众所周知，过去两周的88code稳定的吓人，但是今天又挂了，为时呢。因为我们的兜底渠道从0.35元涨到0.45元了。\n\n同时呢，众所周知，我们0.27C的均售价是0.27元，这个0.45的价格我看点就受不了了，所以今天一直在找新的兜底渠道来来。'
		}
	];

	const contacts = [
		{ id: 1, icon: '🎧', title: '在线客服' },
		{ id: 2, icon: '📝', title: '提交工单' }
	];
</script>

<div class="p-8 space-y-6">
	<!-- Welcome Section -->
	<div>
		<h1 class="text-3xl font-bold mb-2">欢迎回来</h1>
		<p class="text-muted-foreground">1779895255@qq.com</p>
	</div>

	<!-- Stats Grid -->
	<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
		{#each stats as stat (stat.id)}
			<div class="bg-card border border-border rounded-xl p-6 hover:border-primary/30 transition-all">
				<div class="flex items-center justify-between mb-4">
					<h3 class="text-sm font-medium text-muted-foreground">{stat.title}</h3>
					<span class="text-2xl">{stat.icon}</span>
				</div>
				<div class="space-y-1">
					<div class="text-3xl font-bold">{stat.value}</div>
					<div class="text-sm {stat.color || 'text-muted-foreground'}">{stat.subtitle}</div>
				</div>
			</div>
		{/each}
	</div>

	<div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
		<!-- Quick Actions -->
		<div class="bg-card border border-border rounded-xl p-6">
			<div class="flex items-center justify-between mb-6">
				<h2 class="text-xl font-semibold">快速开始</h2>
				<span class="text-2xl">🚀</span>
			</div>
			<div class="grid grid-cols-2 gap-3">
				{#each quickActions as action (action.id)}
					<button
						class="flex items-center gap-3 p-4 bg-accent/50 hover:bg-accent rounded-lg border border-border transition-all text-left"
					>
						<span class="text-xl">{action.icon}</span>
						<span class="text-sm font-medium">{action.title}</span>
					</button>
				{/each}
			</div>
		</div>

		<!-- Latest Announcements -->
		<div class="bg-card border border-border rounded-xl p-6">
			<div class="flex items-center justify-between mb-6">
				<div class="flex items-center gap-2">
					<span class="text-xl">📢</span>
					<h2 class="text-xl font-semibold">最新公告</h2>
				</div>
				<button class="text-sm text-primary hover:underline flex items-center gap-1">
					查看全部 →
				</button>
			</div>
			<div class="space-y-4">
				{#each announcements as announcement (announcement.id)}
					<div class="space-y-2">
						<div class="flex items-start justify-between">
							<h3 class="font-semibold flex items-center gap-2">
								<span class="text-red-500">🔔</span>
								{announcement.title}
							</h3>
						</div>
						<p class="text-xs text-muted-foreground">{announcement.date}</p>
						<p class="text-sm text-muted-foreground leading-relaxed whitespace-pre-line line-clamp-6">
							{announcement.content}
						</p>
					</div>
				{/each}
			</div>
		</div>
	</div>

	<!-- Contact Us -->
	<div class="bg-card border border-border rounded-xl p-6">
		<div class="flex items-center gap-2 mb-6">
			<span class="text-xl">🎧</span>
			<h2 class="text-xl font-semibold">联系我们</h2>
		</div>
		<div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
			{#each contacts as contact (contact.id)}
				<button
					class="flex items-center gap-3 p-4 bg-accent/50 hover:bg-accent rounded-lg border border-border transition-all text-left"
				>
					<span class="text-xl">{contact.icon}</span>
					<span class="font-medium">{contact.title}</span>
				</button>
			{/each}
		</div>
	</div>
</div>
