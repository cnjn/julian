<script lang="ts">
  import type { Snippet } from 'svelte';

  interface Props {
    hoverable?: boolean;
    class?: string;
    header?: Snippet;
    extra?: Snippet;
    content?: Snippet;
    footer?: Snippet;
  }

  let {
    hoverable = false,
    class: className = '',
    header,
    extra,
    content,
    footer
  }: Props = $props();
</script>

<div
  class="bg-card border border-border rounded-xl overflow-hidden transition-all duration-300
    {hoverable ? 'hover:shadow-xl hover:-translate-y-1' : ''}
    {className}"
>
  {#if header || extra}
    <div class="px-6 py-4 border-b border-border flex items-center justify-between">
      {#if header}
        <div class="text-lg font-semibold text-card-foreground">
          {@render header()}
        </div>
      {/if}
      {#if extra}
        <div class="text-muted-foreground">
          {@render extra()}
        </div>
      {/if}
    </div>
  {/if}

  {#if content}
    <div class="px-6 py-5 text-card-foreground">
      {@render content()}
    </div>
  {/if}

  {#if footer}
    <div class="px-6 py-4 border-t border-border bg-muted/20">
      {@render footer()}
    </div>
  {/if}
</div>
