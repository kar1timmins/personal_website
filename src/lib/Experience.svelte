<script>
  const experiences = [
    {
      role: 'Software Engineer',
      company: 'Accenture',
      client: 'Google Trust & Safety',
      description: 'Working within Google Trust and Safety. Contributed directly to the Google codebase on large-scale content integrity and platform safety systems.',
      tags: ['Enterprise', 'Google Codebase', 'Trust & Safety'],
      accent: 'var(--color-accent-blue)',
    },
    {
      role: 'Founder & Open Source Developer',
      company: 'Bold Bitcoin Wallet',
      client: 'Self-founded',
      description: 'Created and shipped Bold Bitcoin Wallet — a seedless MPC Bitcoin wallet deployed on the App Store, Google Play, and F-Droid. Handled design, engineering, and infrastructure end-to-end.',
      tags: ['Startup', 'Mobile', 'Open Source', 'Bitcoin'],
      accent: 'var(--color-accent-amber)',
    },
    {
      role: 'Co-Founder',
      company: 'Liffey Founders Club',
      client: 'Self-founded',
      description: 'Created and shipped Liffey Founders Club — a premier startup community for founders, entrepreneurs, and investors. Handled design, engineering, and infrastructure end-to-end.',
      tags: ['Startup', 'Community', 'Networking', 'Events'],
      accent: 'var(--color-accent-purple)',
    },
  ];
</script>

<section id="experience" class="relative px-6 py-28">
  <!-- Ambient -->
  <div class="pointer-events-none absolute right-0 top-1/2 h-[500px] w-[500px] translate-x-1/2 rounded-full bg-[var(--color-accent-blue)] opacity-[0.04] blur-[120px]" aria-hidden="true"></div>

  <div class="mx-auto max-w-6xl">
    <div class="mb-14 flex flex-col gap-3">
      <span class="section-label">Experience</span>
      <h2 class="font-sans text-4xl font-black tracking-tight text-[var(--color-text-primary)] md:text-5xl">
        Where I've<br /><span class="gradient-text-green">Worked</span>
      </h2>
    </div>

    <div class="flex flex-col gap-6">
      {#each experiences as exp}
        <article
          class="group relative overflow-hidden rounded-2xl border border-[var(--color-border-mid)] bg-[var(--color-surface-1)] p-5 md:p-8 transition-all duration-300 hover:border-[rgba(255,255,255,0.1)] hover:bg-[var(--color-surface-2)]"
        >
          <!-- Left accent line that grows on hover -->
          <div
            class="absolute left-0 top-0 h-full w-0.5 origin-top scale-y-0 transition-transform duration-400 group-hover:scale-y-100"
            style="background: {exp.accent};"
          ></div>

          <div class="grid gap-6 md:grid-cols-12">
            <div class="md:col-span-4">
              <p class="mb-1 font-mono text-xs tracking-widest" style="color: {exp.accent};">{exp.client}</p>
              <h3 class="font-sans text-lg font-bold text-[var(--color-text-primary)]">{exp.role}</h3>
              <p class="font-sans text-sm text-[var(--color-text-muted)]">{exp.company}</p>
            </div>

            <div class="md:col-span-8">
              <p class="mb-5 font-sans text-sm leading-relaxed text-[var(--color-text-secondary)]">
                {exp.description}
              </p>
              <div class="flex flex-wrap gap-2">
                {#each exp.tags as tag}
                  <span class="tech-pill">{tag}</span>
                {/each}
              </div>
            </div>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>
