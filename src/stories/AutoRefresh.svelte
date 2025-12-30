<script lang="ts">
  import Icon from '@iconify/svelte';

  interface Props {
    interval?: number;
    onRefresh?: () => void;
    enabled?: boolean;
  }

  let { interval = 30, onRefresh, enabled = false }: Props = $props();

  let isEnabled = $state(enabled);
  let timeLeft = $state(interval);
  let intervalId: number | null = null;

  $effect(() => {
    if (isEnabled) {
      timeLeft = interval;
      startTimer();
    } else {
      stopTimer();
    }

    return () => {
      stopTimer();
    };
  });

  function startTimer() {
    stopTimer();
    intervalId = window.setInterval(() => {
      timeLeft--;
      if (timeLeft <= 0) {
        timeLeft = interval;
        onRefresh?.();
      }
    }, 1000);
  }

  function stopTimer() {
    if (intervalId !== null) {
      clearInterval(intervalId);
      intervalId = null;
    }
  }

  function toggle() {
    isEnabled = !isEnabled;
  }

  function handleRefreshClick() {
    if (isEnabled) {
      timeLeft = interval;
      onRefresh?.();
    }
  }
</script>

<div class="inline-flex items-center gap-3 px-4 py-2 bg-background border border-border rounded-lg">
  <!-- Toggle Switch -->
  <button
    onclick={toggle}
    class="relative inline-flex h-6 w-11 items-center rounded-full transition-colors focus:outline-none focus:ring-2 focus:ring-ring focus:ring-offset-2
      {isEnabled ? 'bg-primary' : 'bg-muted'}"
    role="switch"
    aria-checked={isEnabled}
    aria-label="切换自动刷新"
  >
    <span
      class="inline-block h-5 w-5 transform rounded-full bg-background transition-transform shadow-sm
        {isEnabled ? 'translate-x-6' : 'translate-x-0.5'}"
    ></span>
  </button>

  <!-- Refresh Icon -->
  <button
    onclick={handleRefreshClick}
    class="flex items-center gap-2 text-foreground hover:text-primary transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
    disabled={!isEnabled}
  >
    <Icon
      icon="mdi:refresh"
      class="text-xl"
      style={isEnabled ? 'animation: spin-slow 2s linear infinite;' : ''}
    />
    <span class="text-sm font-medium">自动刷新</span>
  </button>

  <!-- Timer -->
  {#if isEnabled}
    <span class="text-sm font-semibold text-primary tabular-nums min-w-[3ch]">
      {timeLeft}s
    </span>
  {/if}
</div>

<style>
  @keyframes spin-slow {
    from {
      transform: rotate(0deg);
    }
    to {
      transform: rotate(360deg);
    }
  }
</style>
