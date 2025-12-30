<script module>
  import { defineMeta } from '@storybook/addon-svelte-csf';
  import ThemeShowcase from './ThemeShowcase.svelte';

  const { Story } = defineMeta({
    title: 'Example/ThemeShowcase',
    component: ThemeShowcase,
    tags: ['autodocs'],
    parameters: {
      layout: 'fullscreen',
    },
  });
</script>

<!-- Theme Showcase -->
<Story name="Default" />
