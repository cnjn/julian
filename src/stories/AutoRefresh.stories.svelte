<script context="module" lang="ts">
  import AutoRefresh from './AutoRefresh.svelte';
  import { defineMeta } from '@storybook/addon-svelte-csf';

  let refreshCount = 0;

  function handleRefresh() {
    refreshCount++;
    console.log('刷新次数:', refreshCount);
  }

  const { Story } = defineMeta({
    title: 'Components/AutoRefresh',
    component: AutoRefresh,
    tags: ['autodocs'],
  });
</script>

<Story
  name="默认(30秒)"
  args={{
    interval: 30,
    onRefresh: handleRefresh,
    enabled: false
  }}
/>

<Story
  name="已启用"
  args={{
    interval: 30,
    onRefresh: handleRefresh,
    enabled: true
  }}
/>

<Story
  name="间隔10秒"
  args={{
    interval: 10,
    onRefresh: handleRefresh,
    enabled: true
  }}
/>

<Story
  name="间隔5秒"
  args={{
    interval: 5,
    onRefresh: handleRefresh,
    enabled: true
  }}
/>

