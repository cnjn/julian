<script context="module" lang="ts">
  import SidebarGroup from './SidebarGroup.svelte';
  import { defineMeta } from '@storybook/addon-svelte-csf';

  const commonFunctions = [
    {
      icon: 'mdi:home',
      label: '首页',
      href: '/home'
    },
    {
      icon: 'mdi:view-dashboard',
      label: '仪表盘',
      href: '/dashboard'
    },
    {
      icon: 'mdi:credit-card-multiple',
      label: '我的订阅',
      href: '/subscriptions'
    },
    {
      icon: 'mdi:gift',
      label: '获取订阅',
      href: '/get-subscription'
    },
    {
      icon: 'mdi:note',
      label: '使用记录',
      href: '/usage'
    },
    {
      icon: 'mdi:key',
      label: 'API密钥',
      href: '/api-keys'
    }
  ];

  const moreServices = [
    {
      icon: 'mdi:ticket-percent',
      label: '我的兑换码',
      href: '/vouchers'
    },
    {
      icon: 'mdi:chart-line',
      label: '推荐奖励',
      href: '/referral'
    },
    {
      icon: 'mdi:trophy',
      label: '排行榜',
      href: '/leaderboard'
    }
  ];

  const support = [
    {
      icon: 'mdi:message-text',
      label: '工单支持',
      href: '/tickets'
    },
    {
      icon: 'mdi:bell',
      label: '系统公告',
      href: '/announcements'
    },
    {
      icon: 'mdi:email',
      label: '站内信',
      href: '/messages'
    },
    {
      icon: 'mdi:cog',
      label: '个人设置',
      href: '/settings'
    }
  ];

  function handleClick(item: any) {
    console.log('Clicked:', item);
  }

  const { Story } = defineMeta({
    title: 'Components/SidebarGroup',
    component: SidebarGroup,
    tags: ['autodocs'],
  });
</script>


<Story
  name="常用功能"
  args={{
    label: '常用功能',
    items: commonFunctions,
    onclick: handleClick
  }}
/>

<Story
  name="更多服务"
  args={{
    label: '更多服务',
    items: moreServices,
    onclick: handleClick
  }}
/>

<Story
  name="支持与消息"
  args={{
    label: '支持与消息',
    items: support,
    onclick: handleClick
  }}
/>
