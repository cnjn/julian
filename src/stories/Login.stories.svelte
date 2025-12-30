<script module>
  import { defineMeta } from '@storybook/addon-svelte-csf';
  import Login from './Login.svelte';
  import { fn } from 'storybook/test';

  const { Story } = defineMeta({
    title: 'Example/Login',
    component: Login,
    tags: ['autodocs'],
    args: {
      onSubmit: fn(),
      onForgotPassword: fn(),
      onSignUp: fn(),
    }
  });
</script>

<!-- Default login form -->
<Story name="Default" />

<!-- English version -->
<Story
  name="English"
  args={{
    title: 'Sign in to your account',
    subtitle: 'Welcome back! Please enter your credentials',
    emailPlaceholder: 'Email address',
    passwordPlaceholder: 'Password',
    submitText: 'Sign in',
  }}
/>

<!-- Minimal version without extra links -->
<Story
  name="Minimal"
  args={{
    showRememberMe: false,
    showForgotPassword: false,
    showSignUp: false,
  }}
/>

<!-- Without sign up link -->
<Story
  name="Without Sign Up"
  args={{
    showSignUp: false,
  }}
/>

<!-- Without remember me -->
<Story
  name="Without Remember Me"
  args={{
    showRememberMe: false,
  }}
/>
