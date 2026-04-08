<script>
  const featured = [
    {
      id: '01',
      title: 'Liffey Founders Club',
      tagline: 'Practice What You Pitch',
      description: "Dublin's premier startup community for founders, entrepreneurs, and investors. Built to help founders capture attention, showcase their vision, and connect with the right people.",
      url: 'https://www.liffeyfoundersclub.com/',
      displayUrl: 'liffeyfoundersclub.com',
      screenshot: '/images/screenshot-lfc.png',
      tech: ['Svelte', 'TypeScript', 'Tailwind'],
      links: [{ label: 'Visit Site', href: 'https://www.liffeyfoundersclub.com/' }],
      accent: 'var(--color-accent-purple)',
      glow: 'var(--color-glow-purple)',
    },
    {
      id: '02',
      title: 'Bold Bitcoin Wallet',
      tagline: 'Seedless. Hardware-Free. Limitless.',
      description: 'Cross-platform MPC Bitcoin wallet with 2-of-3 multi-device security, Nostr relay coordination, and full PSBT interoperability. Deployed on App Store, Google Play, and F-Droid.',
      url: 'https://boldbitcoinwallet.com',
      displayUrl: 'boldbitcoinwallet.com',
      screenshot: '/images/screenshot-bold.png',
      tech: ['React Native', 'TypeScript', 'Rust', 'Bitcoin'],
      links: [
        { label: 'App Store', href: 'https://apps.apple.com/ie/app/bold-bitcoin-wallet/id6748949478' },
        { label: 'Play Store', href: 'https://play.google.com/store/apps/details?id=com.boldwallet' },
        { label: 'F-Droid', href: 'https://f-droid.org/en/packages/com.boldwallet/' },
        { label: 'Website', href: 'https://boldbitcoinwallet.com' },
      ],
      accent: 'var(--color-accent-amber)',
      glow: 'rgba(245, 158, 11, 0.15)',
    },
    {
      id: '03',
      title: 'Buildrex',
      tagline: 'Construction & Property Development',
      description: 'Full-stack web platform for a construction company operating across Ireland. Showcases social housing refurbishments, emergency accommodation contracts, and 24/7 property maintenance services.',
      url: 'https://buildrex.ie/',
      displayUrl: 'buildrex.ie',
      screenshot: '/images/screenshot-buildrex.png',
      tech: ['Next.js', 'TypeScript', 'Tailwind'],
      links: [{ label: 'Visit Site', href: 'https://buildrex.ie/' }],
      accent: 'var(--color-accent-green)',
      glow: 'var(--color-glow-green)',
    },
    {
      id: '04',
      title: 'ZKP Medical System',
      tagline: 'Zero Knowledge Proof for Healthcare',
      description: 'A working ZKP implementation for medical data in the Irish healthcare system. Patients prove eligibility without revealing sensitive records. Built with NestJS, NextJS, and a Rust Groth16 circuit.',
      url: null,
      displayUrl: 'github.com / zkp-medical',
      tech: ['NestJS', 'NextJS', 'Rust', 'Groth16'],
      links: [{ label: 'GitHub Repo', href: 'https://github.com/kar1timmins/dissertation_hospital_data/tree/withEthContracts' }],
      accent: 'var(--color-accent-blue)',
      glow: 'var(--color-glow-blue)',
    },
    {
      id: '05',
      title: 'The Lab — Hardware & Infra',
      tagline: 'Local AI & Custom Silicon',
      description: 'Local AI deployment (Qwen3.5-instruct 9b on Nvidia GTX 1070 + 1660), Proxmox/Jellyfin home servers, and custom PCB designs using KiCad on Arduino microcontrollers.',
      url: null,
      displayUrl: 'github.com / the-lab',
      tech: ['Proxmox', 'CUDA', 'KiCad', 'Arduino'],
      accent: 'var(--color-accent-cyan)',
      glow: 'rgba(34,211,238,0.15)',
    },
  ];

  // Featured (with browser preview) vs standard cards
  const showcased = featured.slice(0, 3);
  const standard  = featured.slice(3);
</script>

<section id="projects" class="relative px-6 py-28">
  <!-- Ambient blob -->
  <div class="pointer-events-none absolute left-0 top-1/4 h-[600px] w-[600px] -translate-x-1/2 rounded-full bg-[var(--color-accent-purple)] opacity-[0.04] blur-[120px]" aria-hidden="true"></div>

  <div class="mx-auto max-w-6xl">
    <!-- Heading row -->
    <div class="mb-16 flex flex-col gap-3">
      <span class="section-label">Selected Work</span>
      <h2 class="font-sans text-4xl font-black tracking-tight text-[var(--color-text-primary)] md:text-5xl">
        Things I've<br /><span class="gradient-text-blue">Shipped</span>
      </h2>
      <p class="max-w-xl font-sans text-base text-[var(--color-text-secondary)]">
        A selection of live products and research prototypes — from consumer apps to cryptographic systems.
      </p>
    </div>

    <!-- ── SHOWCASED PROJECTS (with browser mockup) ── -->
    <div class="mb-12 flex flex-col gap-14 md:gap-24">
      {#each showcased as project, i}
        <article class="group relative grid items-center gap-6 md:gap-10 md:grid-cols-12" aria-label={project.title}>

          <!-- Browser mockup — alternates left/right -->
          <div
            class="relative md:col-span-7 {i % 2 === 1 ? 'md:order-2' : ''}"
          >
            <!-- Glow halo -->
            <div
              class="pointer-events-none absolute -inset-6 rounded-2xl opacity-0 blur-2xl transition-opacity duration-500 group-hover:opacity-100"
              style="background: {project.glow};"
              aria-hidden="true"
            ></div>

            <!-- Browser chrome + viewport -->
            <div class="relative overflow-hidden rounded-xl border border-[var(--color-border-mid)] shadow-2xl transition-transform duration-500 group-hover:-translate-y-1">
              <!-- Chrome bar -->
              <div class="browser-chrome">
                <span class="browser-dot bg-red-400 opacity-80"></span>
                <span class="browser-dot bg-yellow-400 opacity-80"></span>
                <span class="browser-dot bg-green-400 opacity-80"></span>
                <div class="browser-address">{project.displayUrl}</div>
              </div>
              <!-- Iframe viewport -->
              <div class="browser-viewport bg-[var(--color-surface-1)] h-[220px] sm:h-[280px] md:h-[340px]">
                {#if project.screenshot}
                  <img
                    src={project.screenshot}
                    alt="Screenshot of {project.title}"
                    class="h-full w-full object-cover"
                    loading="lazy"
                  />
                {:else}
                  <div class="flex h-full items-center justify-center font-mono text-sm text-[var(--color-text-muted)]">
                    <div class="text-center">
                      <div class="mb-3 text-4xl opacity-30">⌨</div>
                      <p>Source code available</p>
                      <p class="text-xs opacity-60">No live demo deployed</p>
                    </div>
                  </div>
                {/if}
              </div>
            </div>
          </div>

          <!-- Project info -->
          <div class="flex flex-col gap-5 md:col-span-5 {i % 2 === 1 ? 'md:order-1' : ''}">
            <div>
              <p class="mb-1 font-mono text-xs tracking-widest" style="color: {project.accent};">
                {project.id} / {project.tagline}
              </p>
              <h3 class="font-sans text-2xl font-black text-[var(--color-text-primary)] md:text-3xl">
                {project.title}
              </h3>
            </div>

            <p class="font-sans text-sm leading-relaxed text-[var(--color-text-secondary)]">
              {project.description}
            </p>

            <!-- Tech pills -->
            <div class="flex flex-wrap gap-2">
              {#each project.tech as t}
                <span class="tech-pill">{t}</span>
              {/each}
            </div>

            <!-- Links -->
            <div class="flex flex-wrap gap-3">
              {#each project.links as link}
                <a
                  href={link.href}
                  target={link.href.startsWith('http') ? '_blank' : undefined}
                  rel={link.href.startsWith('http') ? 'noopener noreferrer' : undefined}
                  class="inline-flex items-center gap-1.5 rounded-full border px-4 py-1.5 font-mono text-xs font-semibold transition-all"
                  style="border-color: {project.accent}; color: {project.accent};"
                  onmouseenter={(e) => { e.currentTarget.style.background = project.glow; }}
                  onmouseleave={(e) => { e.currentTarget.style.background = 'transparent'; }}
                >
                  {link.label} →
                </a>
              {/each}
            </div>
          </div>
        </article>
      {/each}
    </div>

    <!-- ── STANDARD PROJECT CARDS ── -->
    <div class="grid gap-6 sm:grid-cols-2">
      {#each standard as project}
        <article
          class="grad-border group relative flex flex-col gap-5 rounded-xl bg-[var(--color-surface-1)] p-6 transition-all duration-300 hover:bg-[var(--color-surface-2)]"
          aria-label={project.title}
        >
          <!-- Accent indicator -->
          <div class="h-0.5 w-10 rounded-full transition-all duration-300 group-hover:w-16" style="background: {project.accent};"></div>

          <div>
            <p class="mb-1 font-mono text-xs tracking-widest" style="color: {project.accent};">{project.id}</p>
            <h3 class="font-sans text-xl font-bold text-[var(--color-text-primary)]">{project.title}</h3>
            <p class="mt-0.5 font-mono text-xs text-[var(--color-text-muted)]">{project.tagline}</p>
          </div>

          <p class="flex-1 font-sans text-sm leading-relaxed text-[var(--color-text-secondary)]">
            {project.description}
          </p>

          <div class="flex flex-wrap gap-2">
            {#each project.tech as t}
              <span class="tech-pill">{t}</span>
            {/each}
          </div>

          <div class="flex flex-wrap gap-3 border-t border-[var(--color-border)] pt-4">
            {#each project.links as link}
              <a
                href={link.href}
                target={link.href.startsWith('http') ? '_blank' : undefined}
                rel={link.href.startsWith('http') ? 'noopener noreferrer' : undefined}
                class="font-mono text-xs font-semibold transition-colors hover:opacity-80"
                style="color: {project.accent};"
              >
                {link.label} →
              </a>
            {/each}
          </div>
        </article>
      {/each}
    </div>

  </div>
</section>
