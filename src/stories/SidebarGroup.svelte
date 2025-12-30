<script lang="ts">
  import type { IconifyIcon } from '@iconify/svelte';
  import Icon from '@iconify/svelte';

  interface SidebarItem {
    icon: string;
    label: string;
    href: string;
  }

  interface Props {
    label: string;
    items: SidebarItem[];
    onclick?: (item: SidebarItem) => void;
  }

  let { label, items, onclick }: Props = $props();
  let activeHref = $state<string>('');

  function handleItemClick(item: SidebarItem) {
    activeHref = item.href;
    onclick?.(item);
  }
  
</script>

<nav class="w-full">
  <h3 class="px-3 py-2 text-xs font-medium text-sidebar-foreground/60 uppercase tracking-wider">
    {label}
  </h3>
  <ul class="space-y-1">
    {#each items as item (item.href)}
      <li>
        <button
          onclick={() => handleItemClick(item)}
          class="group w-full flex items-center gap-3 px-3 py-2.5 text-sm font-medium rounded-lg transition-all duration-200
            {activeHref === item.href
              ? 'bg-sidebar-accent text-sidebar-accent-foreground shadow-[0_3px_2px_-2px_rgba(15,23,42,0.18),0_4px_3px_-2px_rgba(15,23,42,0.12)]'
              : 'text-sidebar-foreground hover:bg-sidebar-accent hover:text-sidebar-accent-foreground'
            }"
        >
          <!-- <span class="text-xl shrink-0">{item.icon}</span> -->
          <Icon class="text-xl shrink-0" icon={item.icon} />
          <span class="flex-1 text-left">{item.label}</span>
        </button>
      </li>
    {/each}
  </ul>
</nav>
