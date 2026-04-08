<script>
  let emailVisible = false;
  const emailAddress = 'karltimmins@proton.me';
</script>

<footer class="relative border-t border-[var(--color-border-mid)] px-6 py-16">
  <!-- Subtle glow -->
  <div class="pointer-events-none absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-[var(--color-accent-green)] to-transparent opacity-30" aria-hidden="true"></div>

  <div class="mx-auto max-w-6xl">
    <div class="grid gap-12 md:grid-cols-12">

      <!-- Identity -->
      <div class="md:col-span-5">
        <p class="mb-1 font-mono text-xs uppercase tracking-widest text-[var(--color-accent-green)]">Karl Timmins</p>
        <h2 class="mb-3 font-sans text-2xl font-black text-[var(--color-text-primary)]">
          Software Engineer<br />&amp; Business Owner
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
              href="https://github.com/kar1timmins/personal_website"
              target="_blank"
              rel="noopener noreferrer"
              class="font-sans text-sm text-[var(--color-text-secondary)] transition-colors hover:text-[var(--color-accent-green)]"
            >
              Website Repo ↗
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
