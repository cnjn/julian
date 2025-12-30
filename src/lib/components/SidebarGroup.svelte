<script lang="ts">
  import Icon from '@iconify/svelte';
  import { page } from '$app/stores';

  interface SidebarItem {
    icon: string;
    label: string;
    href: string;
  }

  interface Props {
    label: string;
    items: SidebarItem[];
    collapsed?: boolean;
    onclick?: (item: SidebarItem) => void;
  }

  let { label, items, collapsed = false, onclick }: Props = $props();
</script>

<div class="w-full px-2">
  <h3
    class="text-xs font-medium text-sidebar-foreground/60 uppercase tracking-wider overflow-hidden transition-all duration-300 ease-in-out"
    style="max-height: {collapsed ? '0' : '40px'}; opacity: {collapsed ? '0' : '1'}; padding: {collapsed ? '0' : '0.5rem 0.75rem'};"
  >
    {label}
  </h3>
  <ul class="space-y-1">
    {#each items as item (item.href)}
      <li>
        <a
          href={item.href}
          onclick={() => onclick?.(item)}
          class="group w-full flex items-center gap-3 px-3 py-2 text-sm font-medium rounded-lg transition-all duration-200
            {$page.url.pathname === item.href
              ? 'bg-sidebar-accent text-sidebar-accent-foreground'
              : 'text-sidebar-foreground hover:bg-sidebar-accent/50 hover:text-sidebar-accent-foreground'
            }"
          title={collapsed ? item.label : undefined}
        >
          <Icon class="text-xl shrink-0" icon={item.icon} />
          <span
            class="flex-1 text-left overflow-hidden whitespace-nowrap transition-all duration-300 ease-in-out"
            style="max-width: {collapsed ? '0' : '200px'}; opacity: {collapsed ? '0' : '1'};"
          >
            {item.label}
          </span>
        </a>
      </li>
    {/each}
  </ul>
</div>
