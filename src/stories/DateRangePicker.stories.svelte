<script context="module" lang="ts">
  import DateRangePicker from './DateRangePicker.svelte';
  import { defineMeta } from '@storybook/addon-svelte-csf';

  function handleDateChange(startDate: Date | null, endDate: Date | null) {
    console.log('Date range changed:', { startDate, endDate });
  }

  const { Story } = defineMeta({
    title: 'Components/DateRangePicker',
    component: DateRangePicker,
    tags: ['autodocs'],
  });
</script>

<Story
  name="默认"
  args={{
    startDate: new Date(),
    endDate: new Date(),
    onDateChange: handleDateChange
  }}
/>
