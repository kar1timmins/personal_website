<script>
  const langs = ['TypeScript', 'Python', 'Golang', 'Rust'];
</script>

<section class="relative flex min-h-screen flex-col items-center justify-center overflow-hidden px-6 pb-24 pt-32">

  <!-- Radial ambient glow backdrops -->
  <div class="pointer-events-none absolute -top-32 left-1/4 h-[500px] w-[500px] -translate-x-1/2 rounded-full bg-[var(--color-accent-green)] opacity-[0.06] blur-[120px]" aria-hidden="true"></div>
  <div class="pointer-events-none absolute bottom-0 right-1/4 h-[400px] w-[400px] translate-x-1/2 rounded-full bg-[var(--color-accent-blue)] opacity-[0.06] blur-[100px]" aria-hidden="true"></div>

  <div class="relative mx-auto grid max-w-6xl items-center gap-10 md:gap-16 md:grid-cols-2">

    <!-- Left: text -->
    <div class="flex flex-col gap-6">
      <!-- Status pill -->
      <div class="flex items-center gap-3">
        <span class="flex h-2 w-2 rounded-full bg-[var(--color-accent-green)] animate-pulse-glow"></span>
        <span class="font-mono text-xs tracking-widest text-[var(--color-text-secondary)] uppercase">Dublin, Ireland</span>
      </div>

      <h1 class="font-sans text-5xl font-black leading-[1.05] tracking-tight text-[var(--color-text-primary)] md:text-6xl lg:text-7xl">
        Software<br />
        <span class="gradient-text-green">Engineer</span><br />
        <span class="text-[var(--color-text-secondary)]">&amp; Business</span><br />
        <span class="gradient-text-blue">Owner</span>
      </h1>

      <p class="max-w-md font-sans text-base leading-relaxed text-[var(--color-text-secondary)]">
        Building production software at scale — from wallets to ZK proofs to home infrastructure. Based in Dublin, working globally.
      </p>

      <!-- Lang tags -->
      <div class="flex flex-wrap gap-2">
        {#each langs as lang}
          <span class="tech-pill">{lang}</span>
        {/each}
      </div>

      <!-- CTA row -->
      <div class="flex flex-wrap items-center gap-4 pt-2">
        <a
          href="#projects"
          class="rounded-full bg-[var(--color-accent-green)] px-6 py-2.5 font-sans text-sm font-semibold text-[var(--color-surface-0)] transition-all hover:opacity-90 hover:shadow-[0_0_24px_var(--color-glow-green)]"
        >
          View Work
        </a>
        <a
          href="https://github.com/kar1timmins"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center gap-2 font-mono text-sm text-[var(--color-text-secondary)] transition-colors hover:text-[var(--color-text-primary)]"
        >
          GitHub ↗
        </a>
      </div>
    </div>

    <!-- Right: profile image + terminal card -->
    <div class="flex flex-col items-center gap-6 md:items-end">
      <!-- Profile image block -->
      <div class="relative w-56 sm:w-64 md:w-72">
        <div class="absolute -inset-px rounded-2xl bg-gradient-to-br from-[var(--color-accent-green)] via-[var(--color-accent-blue)] to-[var(--color-accent-purple)] opacity-30 blur-sm"></div>
        <div class="relative overflow-hidden rounded-3xl border border-[var(--color-border-mid)] bg-[var(--color-surface-2)] shadow-[0_24px_60px_-40px_rgba(0,0,0,0.45)]">
          <img
            src="/images/karl_timmins.jpg"
            alt="Karl Timmins portrait"
            class="w-full rounded-3xl object-cover"
            style="filter: grayscale(30%) contrast(1.1) brightness(0.98);"
          />
          <div class="pointer-events-none absolute inset-x-0 top-0 h-16 bg-gradient-to-b from-[rgba(13,13,20,0.75)] to-transparent"></div>
        </div>
        <!-- Floating badge -->
        <div
          class="absolute -bottom-4 -right-4 rounded-xl border border-[var(--color-border-mid)] bg-[var(--color-surface-1)] px-4 py-2 shadow-xl"
          style="backdrop-filter: blur(12px);"
        >
          <p class="font-mono text-[10px] uppercase tracking-widest text-[var(--color-text-muted)]">Open to</p>
          <p class="font-sans text-sm font-bold text-[var(--color-accent-green)]">New Projects</p>
        </div>
      </div>

      <!-- Minimal terminal block -->
      <div class="w-full max-w-xs rounded-xl border border-[var(--color-border-mid)] bg-[var(--color-surface-1)] p-4 font-mono text-xs leading-6">
        <div class="mb-3 flex gap-1.5">
          <span class="h-3 w-3 rounded-full bg-red-500 opacity-70"></span>
          <span class="h-3 w-3 rounded-full bg-yellow-400 opacity-70"></span>
          <span class="h-3 w-3 rounded-full bg-green-500 opacity-70"></span>
        </div>
        <p class="text-[var(--color-text-muted)]"><span class="text-[var(--color-accent-green)]">$</span> whoami</p>
        <p class="text-[var(--color-text-secondary)]">Karl Timmins</p>
        <p class="text-[var(--color-text-muted)]"><span class="text-[var(--color-accent-green)]">$</span> role</p>
        <p class="text-[var(--color-text-secondary)]">SWE @ Accenture / Google T&S</p>
        <p class="text-[var(--color-text-muted)]"><span class="text-[var(--color-accent-green)]">$</span> business</p>
        <p class="text-[var(--color-accent-blue)]">boldbitcoinwallet.com, liffeyfoundersclub.com<span class="inline-block h-3.5 w-0.5 animate-blink bg-[var(--color-accent-green)] align-middle ml-0.5"></span></p>
      </div>
    </div>

  </div>

  <!-- Scroll indicator -->
  <a href="#projects" class="absolute bottom-10 left-1/2 flex -translate-x-1/2 flex-col items-center gap-2 opacity-90 transition-opacity duration-300 hover:opacity-100 animate-float">
    <span class="font-mono text-[10px] uppercase tracking-widest text-[var(--color-text-muted)]">Scroll</span>
    <svg width="16" height="24" viewBox="0 0 16 24" fill="none" aria-hidden="true">
      <rect x="0.5" y="0.5" width="15" height="23" rx="7.5" stroke="currentColor" stroke-opacity="0.4"/>
      <rect x="7" y="6" width="2" height="6" rx="1" fill="currentColor" class="animate-blink"/>
    </svg>
  </a>
</section>
