<script lang="ts">

  function toggleTheme() {
    document.documentElement.classList.toggle('dark');
  }

  const colorGroups = [
    {
      title: '基础颜色',
      colors: [
        { name: 'background', label: '背景色' },
        { name: 'foreground', label: '前景色' },
        { name: 'border', label: '边框色' },
        { name: 'input', label: '输入框色' },
        { name: 'ring', label: '焦点环色' },
      ]
    },
    {
      title: '组件颜色',
      colors: [
        { name: 'card', label: '卡片背景' },
        { name: 'card-foreground', label: '卡片前景' },
        { name: 'popover', label: '弹出框背景' },
        { name: 'popover-foreground', label: '弹出框前景' },
      ]
    },
    {
      title: '语义颜色',
      colors: [
        { name: 'primary', label: '主色' },
        { name: 'primary-foreground', label: '主色前景' },
        { name: 'secondary', label: '次要色' },
        { name: 'secondary-foreground', label: '次要色前景' },
        { name: 'muted', label: '静音色' },
        { name: 'muted-foreground', label: '静音色前景' },
        { name: 'accent', label: '强调色' },
        { name: 'accent-foreground', label: '强调色前景' },
        { name: 'destructive', label: '破坏性色' },
        { name: 'destructive-foreground', label: '破坏性色前景' },
      ]
    },
    {
      title: '图表颜色',
      colors: [
        { name: 'chart-1', label: '图表 1' },
        { name: 'chart-2', label: '图表 2' },
        { name: 'chart-3', label: '图表 3' },
        { name: 'chart-4', label: '图表 4' },
        { name: 'chart-5', label: '图表 5' },
      ]
    },
    {
      title: '侧边栏颜色',
      colors: [
        { name: 'sidebar', label: '侧边栏背景' },
        { name: 'sidebar-foreground', label: '侧边栏前景' },
        { name: 'sidebar-primary', label: '侧边栏主色' },
        { name: 'sidebar-primary-foreground', label: '侧边栏主色前景' },
        { name: 'sidebar-accent', label: '侧边栏强调色' },
        { name: 'sidebar-accent-foreground', label: '侧边栏强调色前景' },
        { name: 'sidebar-border', label: '侧边栏边框' },
        { name: 'sidebar-ring', label: '侧边栏焦点环' },
      ]
    }
  ];

  // 自适应系统主题
  if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
    document.documentElement.classList.add('dark');
  }
</script>

<div class="min-h-screen bg-background text-foreground p-8">
  <div class="max-w-7xl mx-auto space-y-8">
    <!-- Header -->
    <div class="flex items-center justify-between">
      <div>
        <h1 class="text-4xl font-bold">主题展示</h1>
        <p class="text-muted-foreground mt-2">查看所有主题颜色和组件样式</p>
      </div>
      <button
        onclick={toggleTheme}
        class="px-4 py-2 rounded-lg bg-primary text-primary-foreground hover:opacity-90 transition-opacity"
      >
        切换主题
      </button>
    </div>

    <!-- Color Palette -->
    <div class="space-y-8">
      {#each colorGroups as group (group.title)}
        <div class="bg-card text-card-foreground rounded-lg border border-border p-6">
          <h2 class="text-2xl font-semibold mb-4">{group.title}</h2>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
            {#each group.colors as color (color.name)}
              <div class="space-y-2">
                <div
                  class="h-20 rounded-md border border-border"
                  style="background-color: var(--{color.name})"
                ></div>
                <div class="text-sm">
                  <div class="font-medium">{color.label}</div>
                  <div class="text-muted-foreground font-mono text-xs">--{color.name}</div>
                </div>
              </div>
            {/each}
          </div>
        </div>
      {/each}
    </div>

    <!-- Component Examples -->
    <div class="bg-card text-card-foreground rounded-lg border border-border p-6">
      <h2 class="text-2xl font-semibold mb-6">组件示例</h2>

      <div class="space-y-6">
        <!-- Buttons -->
        <div class="space-y-3">
          <h3 class="text-lg font-medium">按钮</h3>
          <div class="flex flex-wrap gap-3">
            <button class="px-4 py-2 rounded-md bg-primary text-primary-foreground hover:opacity-90">
              Primary
            </button>
            <button class="px-4 py-2 rounded-md bg-secondary text-secondary-foreground hover:opacity-90">
              Secondary
            </button>
            <button class="px-4 py-2 rounded-md bg-destructive text-destructive-foreground hover:opacity-90">
              Destructive
            </button>
            <button class="px-4 py-2 rounded-md border border-input bg-background hover:bg-accent hover:text-accent-foreground">
              Outline
            </button>
            <button class="px-4 py-2 rounded-md bg-muted text-muted-foreground hover:bg-muted/80">
              Muted
            </button>
          </div>
        </div>

        <!-- Cards -->
        <div class="space-y-3">
          <h3 class="text-lg font-medium">卡片</h3>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="p-4 rounded-lg bg-card border border-border">
              <h4 class="font-semibold mb-2">默认卡片</h4>
              <p class="text-sm text-muted-foreground">这是一个使用 card 背景色的卡片</p>
            </div>
            <div class="p-4 rounded-lg bg-muted">
              <h4 class="font-semibold mb-2">静音卡片</h4>
              <p class="text-sm text-muted-foreground">这是一个使用 muted 背景色的卡片</p>
            </div>
            <div class="p-4 rounded-lg bg-accent text-accent-foreground">
              <h4 class="font-semibold mb-2">强调卡片</h4>
              <p class="text-sm">这是一个使用 accent 背景色的卡片</p>
            </div>
          </div>
        </div>

        <!-- Form Elements -->
        <div class="space-y-3">
          <h3 class="text-lg font-medium">表单元素</h3>
          <div class="space-y-4 max-w-md">
            <div>
              <label for="text-input" class="block text-sm font-medium mb-2">输入框</label>
              <input
                id="text-input"
                type="text"
                placeholder="输入一些文本..."
                class="w-full px-3 py-2 rounded-md border border-input bg-background ring-offset-background focus:outline-none focus:ring-2 focus:ring-ring"
              />
            </div>
            <div>
              <label for="textarea-input" class="block text-sm font-medium mb-2">文本域</label>
              <textarea
                id="textarea-input"
                placeholder="输入一些文本..."
                rows="3"
                class="w-full px-3 py-2 rounded-md border border-input bg-background ring-offset-background focus:outline-none focus:ring-2 focus:ring-ring"
              ></textarea>
            </div>
            <div class="flex items-center gap-2">
              <input
                type="checkbox"
                id="check"
                class="rounded border-input text-primary focus:ring-ring"
              />
              <label for="check" class="text-sm">复选框示例</label>
            </div>
          </div>
        </div>

        <!-- Border Radius -->
        <div class="space-y-3">
          <h3 class="text-lg font-medium">圆角半径</h3>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div class="text-center">
              <div class="h-16 bg-primary rounded-sm mb-2"></div>
              <div class="text-sm text-muted-foreground">sm</div>
            </div>
            <div class="text-center">
              <div class="h-16 bg-primary rounded-md mb-2"></div>
              <div class="text-sm text-muted-foreground">md</div>
            </div>
            <div class="text-center">
              <div class="h-16 bg-primary rounded-lg mb-2"></div>
              <div class="text-sm text-muted-foreground">lg</div>
            </div>
            <div class="text-center">
              <div class="h-16 bg-primary rounded-xl mb-2"></div>
              <div class="text-sm text-muted-foreground">xl</div>
            </div>
          </div>
        </div>

        <!-- Typography -->
        <div class="space-y-3">
          <h3 class="text-lg font-medium">排版</h3>
          <div class="space-y-2">
            <h1 class="text-4xl font-bold">Heading 1</h1>
            <h2 class="text-3xl font-bold">Heading 2</h2>
            <h3 class="text-2xl font-bold">Heading 3</h3>
            <h4 class="text-xl font-bold">Heading 4</h4>
            <p class="text-base">这是正文文本，使用默认的前景色。</p>
            <p class="text-sm text-muted-foreground">这是小号静音文本，常用于辅助说明。</p>
          </div>
        </div>

        <!-- Chart Colors -->
        <div class="space-y-3">
          <h3 class="text-lg font-medium">图表颜色预览</h3>
          <div class="flex gap-2 h-32 items-end">
            <div class="flex-1 bg-chart-1 rounded-t-lg" style="height: 100%"></div>
            <div class="flex-1 bg-chart-2 rounded-t-lg" style="height: 80%"></div>
            <div class="flex-1 bg-chart-3 rounded-t-lg" style="height: 60%"></div>
            <div class="flex-1 bg-chart-4 rounded-t-lg" style="height: 90%"></div>
            <div class="flex-1 bg-chart-5 rounded-t-lg" style="height: 70%"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
