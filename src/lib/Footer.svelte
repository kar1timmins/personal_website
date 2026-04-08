<script>
  let emailVisible = false;
  const emailAddress = 'karltimmins@proton.me';
</script>

<footer class="relative border-t border-[var(--color-border-mid)] px-6 py-16">
  <!-- Subtle glow -->
  <div class="pointer-events-none absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-[var(--color-accent-green)] to-transparent opacity-30" aria-hidden="true"></div>

  <div class="mx-auto max-w-6xl">
    <div class="grid gap-8 md:gap-12 md:grid-cols-12">

      <!-- Identity -->
      <div class="md:col-span-5">
        <p class="mb-1 font-mono text-xs uppercase tracking-widest text-[var(--color-accent-green)]">Karl Timmins</p>
        <h2 class="mb-3 font-sans text-2xl font-black text-[var(--color-text-primary)]">
          Software Engineer<br />&amp; Founder
        </h2>
        <p class="font-sans text-sm text-[var(--color-text-muted)]">Dublin, Ireland</p>
      </div>

      <!-- Links -->
      <div class="md:col-span-4">
        <p class="mb-4 font-mono text-xs uppercase tracking-widest text-[var(--color-text-muted)]">Links</p>
        <ul class="flex flex-col gap-3">
          <li>
            <a
              href="https://github.com/kar1timmins"
              target="_blank"
              rel="noopener noreferrer"
              class="font-sans text-sm text-[var(--color-text-secondary)] transition-colors hover:text-[var(--color-accent-green)]"
            >
              GitHub ↗
            </a>
          </li>
          <li>
            <a
              href="https://buildrex.ie/"
              target="_blank"
              rel="noopener noreferrer"
              class="font-sans text-sm text-[var(--color-text-secondary)] transition-colors hover:text-[var(--color-accent-green)]"
            >
              Buildrex.ie ↗
            </a>
          </li>
          <li>
            <a
              href="https://www.liffeyfoundersclub.com/"
              target="_blank"
              rel="noopener noreferrer"
              class="font-sans text-sm text-[var(--color-text-secondary)] transition-colors hover:text-[var(--color-accent-green)]"
            >
              Liffey Founders Club ↗
            </a>
          </li>
          <li>
            <a
              href="https://boldbitcoinwallet.com"
              target="_blank"
              rel="noopener noreferrer"
              class="font-sans text-sm text-[var(--color-text-secondary)] transition-colors hover:text-[var(--color-accent-green)]"
            >
              Bold Bitcoin Wallet ↗
            </a>
          </li>
        </ul>
      </div>

      <!-- Contact -->
      <div class="md:col-span-3">
        <p class="mb-4 font-mono text-xs uppercase tracking-widest text-[var(--color-text-muted)]">Contact</p>
        <ul class="flex flex-col gap-3">
          <li>
            {#if emailVisible}
              <a
                href="mailto:{emailAddress}"
                class="inline-flex rounded-xl border border-[var(--color-border-mid)] bg-[var(--color-surface-2)] px-4 py-3 font-sans text-sm font-semibold text-[var(--color-text-secondary)] transition-all hover:border-[var(--color-accent-green)] hover:text-[var(--color-accent-green)]"
              >
                {emailAddress} ↗
              </a>
            {:else}
              <button
                type="button"
                on:click={() => (emailVisible = true)}
                class="inline-flex rounded-xl border border-[var(--color-border-mid)] bg-[var(--color-surface-2)] px-4 py-3 font-sans text-sm font-semibold text-[var(--color-text-secondary)] transition-all hover:border-[var(--color-accent-green)] hover:text-[var(--color-accent-green)]"
              >
                Reveal email
              </button>
            {/if}
          </li>
          <li>
            <p class="font-sans text-sm text-[var(--color-text-muted)]">Dublin, Ireland</p>
          </li>
        </ul>

        <div class="mt-6">
          <p class="mb-3 font-mono text-xs uppercase tracking-widest text-[var(--color-text-muted)]">Social</p>
          <div class="flex items-center gap-3">
            <a
              href="https://github.com/kar1timmins"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="Karl Timmins GitHub"
              class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[var(--color-border-mid)] bg-[var(--color-surface-2)] text-[var(--color-text-secondary)] transition-colors hover:border-[var(--color-accent-green)] hover:text-[var(--color-accent-green)]"
            >
              <svg viewBox="0 0 24 24" class="h-5 w-5" fill="currentColor" aria-hidden="true">
                <path d="M12 0C5.37 0 0 5.373 0 12c0 5.303 3.438 9.8 8.205 11.387.6.113.82-.26.82-.577 0-.285-.01-1.04-.015-2.04-3.338.726-4.042-1.61-4.042-1.61-.546-1.387-1.333-1.757-1.333-1.757-1.09-.745.083-.73.083-.73 1.205.084 1.84 1.236 1.84 1.236 1.07 1.835 2.807 1.305 3.492.998.108-.775.418-1.305.76-1.605-2.665-.304-5.467-1.334-5.467-5.93 0-1.31.468-2.38 1.235-3.22-.124-.303-.535-1.524.117-3.176 0 0 1.008-.323 3.301 1.23.96-.267 1.98-.4 3-.405 1.02.005 2.04.138 3 .405 2.291-1.553 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.233 1.91 1.233 3.22 0 4.61-2.807 5.625-5.48 5.92.43.37.823 1.103.823 2.222 0 1.606-.015 2.898-.015 3.293 0 .32.216.694.825.576C20.565 21.796 24 17.302 24 12c0-6.627-5.373-12-12-12Z" />
              </svg>
            </a>
            <a
              href="https://www.linkedin.com/in/karl-timmins/"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="Karl Timmins LinkedIn"
              class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[var(--color-border-mid)] bg-[var(--color-surface-2)] text-[var(--color-text-secondary)] transition-colors hover:border-[var(--color-accent-green)] hover:text-[var(--color-accent-green)]"
            >
              <svg viewBox="0 0 24 24" class="h-5 w-5" fill="currentColor" aria-hidden="true">
                <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z" />
              </svg>
            </a>
            <a
              href="https://x.com/karltimmins"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="Karl Timmins X"
              class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[var(--color-border-mid)] bg-[var(--color-surface-2)] text-[var(--color-text-secondary)] transition-colors hover:border-[var(--color-accent-green)] hover:text-[var(--color-accent-green)]"
            >
              <svg viewBox="0 0 24 24" class="h-5 w-5" fill="currentColor" aria-hidden="true">
                <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.744l7.736-8.833L1.254 2.25H8.08l4.253 5.622 5.91-5.622zm-1.161 17.52h1.833L7.084 4.126H5.117z" />
              </svg>
            </a>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom bar -->
    <div class="mt-14 flex flex-col items-start justify-between gap-4 border-t border-[var(--color-border)] pt-6 md:flex-row md:items-center">
      <p class="font-mono text-xs text-[var(--color-text-muted)]">
        © {new Date().getFullYear()} Karl Timmins
      </p>
      <div class="flex gap-6">
        <span class="font-mono text-xs text-[var(--color-text-muted)]">Svelte 5</span>
        <span class="font-mono text-xs text-[var(--color-text-muted)]">Tailwind v4</span>
        <span class="font-mono text-xs text-[var(--color-text-muted)]">Vite</span>
      </div>
    </div>
  </div>
</footer>
