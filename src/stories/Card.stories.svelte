<script context="module" lang="ts">
  import Card from './Card.svelte';
  import Icon from '@iconify/svelte';
  import { defineMeta } from '@storybook/addon-svelte-csf';

  const { Story } = defineMeta({
    title: 'Components/Card',
    component: Card,
    tags: ['autodocs'],
  });
</script>


{#snippet header()}
  API 密钥
{/snippet}
{#snippet extra()}
  <Icon icon="mdi:key" class="text-xl" />
{/snippet}
{#snippet content()}
  <div class="text-5xl font-bold mb-2">1</div>
  <div class="text-sm text-muted-foreground">活跃: 1</div>
{/snippet}
<Story name="基础卡片" args={{header, extra, content}}>
</Story>

<!-- <Story name="可悬浮卡片">
  <div class="bg-background p-8">
    <Card hoverable={true}>
      {#snippet header()}
        API 密钥
      {/snippet}
      {#snippet extra()}
        <Icon icon="mdi:key" class="text-xl" />
      {/snippet}
      {#snippet content()}
        <div class="text-5xl font-bold mb-2">1</div>
        <div class="text-sm text-muted-foreground">活跃: 1</div>
      {/snippet}
    </Card>
  </div>
</Story>

<Story name="带Footer">
  <div class="bg-background p-8">
    <Card hoverable={true}>
      {#snippet header()}
        用户统计
      {/snippet}
      {#snippet extra()}
        <Icon icon="mdi:account-group" class="text-xl" />
      {/snippet}
      {#snippet content()}
        <div class="text-5xl font-bold mb-2">1,234</div>
        <div class="text-sm text-muted-foreground">总用户数</div>
      {/snippet}
      {#snippet footer()}
        <div class="text-xs text-muted-foreground">
          最后更新: 2025年12月31日
        </div>
      {/snippet}
    </Card>
  </div>
</Story>

<Story name="仅内容">
  <div class="bg-background p-8">
    <Card hoverable={true}>
      {#snippet content()}
        <h3 class="text-lg font-semibold mb-2">简单卡片</h3>
        <p class="text-muted-foreground">
          这是一个只有内容区域的简单卡片，没有 header 和 footer。
        </p>
      {/snippet}
    </Card>
  </div>
</Story>

<Story name="完整示例">
  <div class="min-h-screen bg-background p-8">
    <div class="max-w-6xl mx-auto space-y-8">
      <div>
        <h1 class="text-3xl font-bold mb-2">Card 组件</h1>
        <p class="text-muted-foreground">灵活的卡片组件，支持多个插槽</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <!-- API 密钥卡片 -->
        <Card hoverable={true}>
          {#snippet header()}
            API 密钥
          {/snippet}
          {#snippet extra()}
            <Icon icon="mdi:key" class="text-xl" />
          {/snippet}
          {#snippet content()}
            <div class="text-5xl font-bold mb-2">1</div>
            <div class="text-sm text-muted-foreground">活跃: 1</div>
          {/snippet}
        </Card>

        <!-- 用户统计卡片 -->
        <Card hoverable={true}>
          {#snippet header()}
            用户统计
          {/snippet}
          {#snippet extra()}
            <Icon icon="mdi:account-group" class="text-xl" />
          {/snippet}
          {#snippet content()}
            <div class="text-5xl font-bold mb-2">1,234</div>
            <div class="text-sm text-muted-foreground">总用户数</div>
          {/snippet}
        </Card>

        <!-- 订单统计卡片 -->
        <Card hoverable={true}>
          {#snippet header()}
            订单统计
          {/snippet}
          {#snippet extra()}
            <Icon icon="mdi:cart" class="text-xl" />
          {/snippet}
          {#snippet content()}
            <div class="text-5xl font-bold mb-2">567</div>
            <div class="text-sm text-muted-foreground">本月订单</div>
          {/snippet}
        </Card>

        <!-- 收入统计卡片 -->
        <Card hoverable={true}>
          {#snippet header()}
            收入统计
          {/snippet}
          {#snippet extra()}
            <Icon icon="mdi:currency-usd" class="text-xl" />
          {/snippet}
          {#snippet content()}
            <div class="text-5xl font-bold mb-2">¥12,345</div>
            <div class="text-sm text-muted-foreground">本月收入</div>
          {/snippet}
          {#snippet footer()}
            <div class="flex items-center gap-2 text-green-600">
              <Icon icon="mdi:trending-up" />
              <span class="text-sm font-medium">+12.5%</span>
            </div>
          {/snippet}
        </Card>

        <!-- 活动卡片 -->
        <Card hoverable={true}>
          {#snippet header()}
            最新活动
          {/snippet}
          {#snippet extra()}
            <Icon icon="mdi:bell" class="text-xl" />
          {/snippet}
          {#snippet content()}
            <div class="space-y-2">
              <div class="flex items-center gap-2">
                <div class="w-2 h-2 bg-green-500 rounded-full"></div>
                <span class="text-sm">新用户注册</span>
              </div>
              <div class="flex items-center gap-2">
                <div class="w-2 h-2 bg-blue-500 rounded-full"></div>
                <span class="text-sm">订单支付成功</span>
              </div>
              <div class="flex items-center gap-2">
                <div class="w-2 h-2 bg-orange-500 rounded-full"></div>
                <span class="text-sm">系统更新</span>
              </div>
            </div>
          {/snippet}
          {#snippet footer()}
            <button class="text-sm text-primary hover:underline">
              查看全部活动 →
            </button>
          {/snippet}
        </Card>

        <!-- 进度卡片 -->
        <Card hoverable={true}>
          {#snippet header()}
            项目进度
          {/snippet}
          {#snippet extra()}
            <Icon icon="mdi:chart-line" class="text-xl" />
          {/snippet}
          {#snippet content()}
            <div class="space-y-3">
              <div>
                <div class="flex justify-between text-sm mb-1">
                  <span>设计</span>
                  <span class="text-muted-foreground">100%</span>
                </div>
                <div class="h-2 bg-muted rounded-full overflow-hidden">
                  <div class="h-full bg-green-500" style="width: 100%"></div>
                </div>
              </div>
              <div>
                <div class="flex justify-between text-sm mb-1">
                  <span>开发</span>
                  <span class="text-muted-foreground">75%</span>
                </div>
                <div class="h-2 bg-muted rounded-full overflow-hidden">
                  <div class="h-full bg-blue-500" style="width: 75%"></div>
                </div>
              </div>
              <div>
                <div class="flex justify-between text-sm mb-1">
                  <span>测试</span>
                  <span class="text-muted-foreground">30%</span>
                </div>
                <div class="h-2 bg-muted rounded-full overflow-hidden">
                  <div class="h-full bg-orange-500" style="width: 30%"></div>
                </div>
              </div>
            </div>
          {/snippet}
        </Card>
      </div>

      <div class="bg-card border border-border rounded-lg p-6">
        <h2 class="text-xl font-semibold mb-4">功能特点</h2>
        <ul class="space-y-2 text-muted-foreground">
          <li>✓ 灵活的插槽系统：header、extra、content、footer</li>
          <li>✓ 可选的悬浮效果（hoverable）</li>
          <li>✓ 自定义样式支持（class prop）</li>
          <li>✓ 响应式设计</li>
          <li>✓ 支持主题切换</li>
        </ul>
      </div>
    </div>
  </div>
</Story> -->
