<script>
  let menuOpen = $state(false);
  let scrolled = $state(false);

  $effect(() => {
    const onScroll = () => { scrolled = window.scrollY > 40; };
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<header
  class="fixed top-0 left-0 right-0 z-50 w-full bg-[rgba(13,13,20,0.95)] backdrop-blur-xl border-b border-[var(--color-border-mid)] shadow-[0_12px_24px_-12px_rgba(0,0,0,0.45)]"
>
  <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4" aria-label="Main navigation">
    <!-- Wordmark -->
    <a href="/" class="flex items-center gap-2 font-mono text-sm font-bold tracking-widest text-[var(--color-text-primary)] transition-colors hover:text-[var(--color-accent-green)]">
      <span class="text-[var(--color-accent-green)]">›</span>
      kt
      <span class="inline-block h-3.5 w-0.5 animate-blink bg-[var(--color-accent-green)] align-middle"></span>
    </a>

    <!-- Desktop links -->
    <div class="hidden items-center gap-8 md:flex">
      {#each [['#projects', 'Projects'], ['#experience', 'Experience'], ['#education', 'Education'], ['#awards', 'Awards']] as [href, label]}
        <a
          {href}
          class="font-sans text-sm text-[var(--color-text-secondary)] transition-colors hover:text-[var(--color-text-primary)]"
        >{label}</a>
      {/each}
      <a
        href="https://github.com/kar1timmins"
        target="_blank"
        rel="noopener noreferrer"
        class="rounded-full border border-[var(--color-border-mid)] bg-[var(--color-surface-2)] px-4 py-1.5 font-mono text-xs font-semibold text-[var(--color-accent-green)] transition-all hover:border-[var(--color-accent-green)] hover:bg-[var(--color-glow-green)]"
      >
        GitHub ↗
      </a>
    </div>

    <!-- Mobile burger -->
    <button
      class="flex h-9 w-9 items-center justify-center rounded-lg border border-[var(--color-border-mid)] md:hidden"
      onclick={() => menuOpen = !menuOpen}
      aria-expanded={menuOpen}
      aria-label="Toggle menu"
    >
      <span class="sr-only">Menu</span>
      <svg width="18" height="14" viewBox="0 0 18 14" fill="none" aria-hidden="true">
        {#if menuOpen}
          <path d="M1 1L17 13M17 1L1 13" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
        {:else}
          <path d="M0 1H18M0 7H18M0 13H18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
        {/if}
      </svg>
    </button>
  </nav>

  <!-- Mobile menu -->
  {#if menuOpen}
    <div class="border-t border-[var(--color-border-mid)] bg-[var(--color-surface-0)] px-6 pb-6 pt-4 md:hidden">
      <div class="flex flex-col gap-5">
        {#each [['#projects', 'Projects'], ['#experience', 'Experience'], ['#education', 'Education'], ['#awards', 'Awards']] as [href, label]}
          <a {href} class="font-sans text-base text-[var(--color-text-secondary)]" onclick={() => menuOpen = false}>{label}</a>
        {/each}
        <a
          href="https://github.com/kar1timmins"
          target="_blank"
          rel="noopener noreferrer"
          class="self-start rounded-full border border-[var(--color-accent-green)] px-5 py-2 font-mono text-sm font-semibold text-[var(--color-accent-green)]"
          onclick={() => menuOpen = false}
        >
          GitHub ↗
        </a>
      </div>
    </div>
  {/if}
</header>
