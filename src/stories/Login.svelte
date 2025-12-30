<script lang="ts">
  interface Props {
    /** Title of the login form */
    title?: string;
    /** Subtitle or description */
    subtitle?: string;
    /** Email input placeholder */
    emailPlaceholder?: string;
    /** Password input placeholder */
    passwordPlaceholder?: string;
    /** Submit button text */
    submitText?: string;
    /** Show remember me checkbox */
    showRememberMe?: boolean;
    /** Show forgot password link */
    showForgotPassword?: boolean;
    /** Show sign up link */
    showSignUp?: boolean;
    /** Submit handler */
    onSubmit?: (email: string, password: string, rememberMe: boolean) => void;
    /** Forgot password handler */
    onForgotPassword?: () => void;
    /** Sign up handler */
    onSignUp?: () => void;
  }

  const {
    title = '登录账户',
    subtitle = '欢迎回来！请输入您的凭据',
    emailPlaceholder = '邮箱地址',
    passwordPlaceholder = '密码',
    submitText = '登录',
    showRememberMe = true,
    showForgotPassword = true,
    showSignUp = true,
    onSubmit,
    onForgotPassword,
    onSignUp,
  }: Props = $props();

  let email = $state('');
  let password = $state('');
  let rememberMe = $state(false);

  function handleSubmit(e: Event) {
    e.preventDefault();
    onSubmit?.(email, password, rememberMe);
  }
</script>

<div class="flex min-h-screen items-center justify-center bg-gray-50 px-4 py-12 sm:px-6 lg:px-8">
  <div class="w-full max-w-md space-y-8">
    <div>
      <h2 class="mt-6 text-center text-3xl font-bold tracking-tight text-gray-900">
        {title}
      </h2>
      {#if subtitle}
        <p class="mt-2 text-center text-sm text-gray-600">
          {subtitle}
        </p>
      {/if}
    </div>

    <form class="mt-8 space-y-6" onsubmit={handleSubmit}>
      <div class="space-y-4 rounded-md shadow-sm">
        <div>
          <label for="email" class="sr-only">{emailPlaceholder}</label>
          <input
            id="email"
            name="email"
            type="email"
            autocomplete="email"
            required
            bind:value={email}
            class="relative block w-full rounded-lg border-0 px-3 py-2 text-gray-900 ring-1 ring-inset ring-gray-300 placeholder:text-gray-400 focus:z-10 focus:ring-2 focus:ring-inset focus:ring-indigo-600 sm:text-sm sm:leading-6"
            placeholder={emailPlaceholder}
          />
        </div>

        <div>
          <label for="password" class="sr-only">{passwordPlaceholder}</label>
          <input
            id="password"
            name="password"
            type="password"
            autocomplete="current-password"
            required
            bind:value={password}
            class="relative block w-full rounded-lg border-0 px-3 py-2 text-gray-900 ring-1 ring-inset ring-gray-300 placeholder:text-gray-400 focus:z-10 focus:ring-2 focus:ring-inset focus:ring-indigo-600 sm:text-sm sm:leading-6"
            placeholder={passwordPlaceholder}
          />
        </div>
      </div>

      {#if showRememberMe || showForgotPassword}
        <div class="flex items-center justify-between">
          {#if showRememberMe}
            <div class="flex items-center">
              <input
                id="remember-me"
                name="remember-me"
                type="checkbox"
                bind:checked={rememberMe}
                class="h-4 w-4 rounded border-gray-300 text-indigo-600 focus:ring-indigo-600"
              />
              <label for="remember-me" class="ml-2 block text-sm text-gray-900">
                记住我
              </label>
            </div>
          {/if}

          {#if showForgotPassword}
            <div class="text-sm">
              <button
                type="button"
                onclick={onForgotPassword}
                class="font-medium text-indigo-600 hover:text-indigo-500"
              >
                忘记密码？
              </button>
            </div>
          {/if}
        </div>
      {/if}

      <div>
        <button
          type="submit"
          class="group relative flex w-full justify-center rounded-lg bg-indigo-600 px-3 py-2 text-sm font-semibold text-white hover:bg-indigo-500 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-600"
        >
          {submitText}
        </button>
      </div>

      {#if showSignUp}
        <div class="text-center text-sm">
          <span class="text-gray-600">还没有账户？</span>
          <button
            type="button"
            onclick={onSignUp}
            class="ml-1 font-medium text-indigo-600 hover:text-indigo-500"
          >
            立即注册
          </button>
        </div>
      {/if}
    </form>
  </div>
</div>