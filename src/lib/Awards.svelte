<script>
  const awards = [
    {
      id: '01',
      title: 'Blockchain Ireland',
      subtitle: 'Winner',
      year: '2023',
      description: 'Recognised for innovation in blockchain technology and its application to real-world business problems in the Irish ecosystem.',
      image: '/images/blockchain_ireland.jpg',
      accent: 'var(--color-accent-purple)',
      glow: 'var(--color-glow-purple)',
      tag: 'Winner',
    },
    {
      id: '02',
      title: 'ETHDublin',
      subtitle: 'Winner & Finalist',
      year: '2023',
      description: 'Multiple podium placements at Ireland\'s premier Ethereum hackathon, including a winning project and additional finalist recognition.',
      image: '/images/eth_dublin.jpg',
      accent: 'var(--color-accent-blue)',
      glow: 'var(--color-glow-blue)',
      tag: 'Winner & Finalist',
    },
    {
      id: '03',
      title: 'ETHLondon',
      subtitle: 'Winner',
      year: '2023',
      description: 'First place at ETHLondon, one of Europe\'s largest Ethereum hackathons, for a project demonstrating advanced smart contract and cryptographic techniques.',
      image: '/images/eth_london.jpg',
      accent: 'var(--color-accent-cyan)',
      glow: 'rgba(34,211,238,0.15)',
      tag: 'Winner',
    },
    {
      id: '04',
      title: 'Microsoft Azure AI Hack',
      subtitle: 'Winner',
      year: '2024',
      description: 'Winning project in Microsoft\'s Azure AI Hackathon, delivering an AI-powered solution leveraging Azure OpenAI and cloud-native services.',
      image: '/images/award-microsoft-azure.jpg',
      accent: 'var(--color-accent-green)',
      glow: 'var(--color-glow-green)',
      tag: 'Winner',
      link: {
        href: 'https://devpost.com/Karlti12',
        label: 'View on Devpost'
      }
    },
    {
      id: '05',
      title: 'Climate KIC',
      subtitle: 'Sustainability Award',
      year: '2023',
      description: 'Awarded by the EU\'s leading climate innovation initiative for a project addressing sustainability challenges through technology.',
      image: '/images/award-climate-kic.jpg',
      accent: 'var(--color-accent-amber)',
      glow: 'rgba(245,158,11,0.15)',
      tag: 'Sustainability',
      link: {
        href: 'https://www.climate-kic.org/',
        label: 'Climate KIC'
      }
    },
        {
      id: '06',
      title: 'Bitcoin Ireland',
      subtitle: 'Speaker',
      year: '2023',
      description: 'Invited as a speaker at Bitcoin Ireland, sharing insights on Bold Bitcoin Wallet\'s development journey and the future of Bitcoin technology.',
      image: '/images/bitcoin_ireland.png',
      objectPosition: 'center 65%',
      accent: 'var(--color-accent-yellow)',
      glow: 'rgba(245,158,11,0.15)',
      tag: 'Speaker',
      link: {
        href: 'https://bitcoinireland.eu/speakers',
        label: 'Bitcoin Ireland'
      }
    },
  ];
</script>

<section id="awards" class="relative px-6 py-28">
  <!-- Ambient blob -->
  <div class="pointer-events-none absolute right-0 top-1/3 h-[500px] w-[500px] translate-x-1/2 rounded-full bg-[var(--color-accent-blue)] opacity-[0.04] blur-[120px]" aria-hidden="true"></div>

  <div class="mx-auto max-w-6xl">
    <!-- Heading row -->
    <div class="mb-16 flex flex-col gap-3">
      <span class="section-label">Recognition</span>
      <h2 class="font-sans text-4xl font-black tracking-tight text-[var(--color-text-primary)] md:text-5xl">
        Awards &amp;<br /><span class="gradient-text-blue">Achievements</span>
      </h2>
      <p class="max-w-xl font-sans text-base text-[var(--color-text-secondary)]">
        Hackathon wins and recognition across blockchain, AI, and sustainability.
      </p>
    </div>

    <!-- Award cards grid -->
    <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      {#each awards as award}
        <article
          class="group relative flex flex-col overflow-hidden rounded-2xl border border-[var(--color-border-mid)] bg-[var(--color-surface-1)] transition-all duration-300 hover:border-[var(--color-border-mid)] hover:-translate-y-1 hover:shadow-2xl"
          aria-label="{award.title} — {award.subtitle}"
        >
          <!-- Glow halo on hover -->
          <div
            class="pointer-events-none absolute -inset-px rounded-2xl opacity-0 blur-xl transition-opacity duration-500 group-hover:opacity-100"
            style="background: {award.glow};"
            aria-hidden="true"
          ></div>

          <!-- Photo area -->
          <div class="relative h-44 w-full overflow-hidden bg-[var(--color-surface-2)]">
            {#if true}
              <img
                src={award.image}
                alt="{award.title} award photo"
                class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
                style="object-position: {award.objectPosition || 'center'}"
                loading="lazy"
                onerror={(e) => {
                  const img = e.currentTarget;
                  if (img instanceof HTMLImageElement) {
                    img.style.display = 'none';
                    const fallback = img.nextElementSibling;
                    if (fallback instanceof HTMLElement) {
                      fallback.style.display = 'flex';
                    }
                  }
                }}
              />
            {/if}
            <!-- Fallback shown if image missing -->
            <div class="absolute inset-0 hidden items-center justify-center" aria-hidden="true">
              <span class="text-5xl opacity-20">🏆</span>
            </div>
            <!-- Tag badge -->
            <span
              class="absolute left-3 top-3 rounded-full px-3 py-1 font-mono text-[0.65rem] font-bold uppercase tracking-widest"
              style="background: {award.glow}; color: {award.accent}; border: 1px solid {award.accent};"
            >
              {award.tag}
            </span>
          </div>

          <!-- Content -->
          <div class="flex flex-1 flex-col gap-3 p-5">
            <div>
              <p class="mb-0.5 font-mono text-xs tracking-widest" style="color: {award.accent};">
                {award.id} · {award.year}
              </p>
              <h3 class="font-sans text-lg font-black text-[var(--color-text-primary)]">{award.title}</h3>
              <p class="font-mono text-xs text-[var(--color-text-muted)]">{award.subtitle}</p>
            </div>
            <p class="flex-1 font-sans text-sm leading-relaxed text-[var(--color-text-secondary)]">
              {award.description}
            </p>
            {#if award.link}
              <a
                href={award.link.href}
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex rounded-full border border-[var(--color-border)] px-4 py-2 text-sm font-semibold text-[var(--color-text-secondary)] transition-colors hover:border-[var(--color-accent-green)] hover:text-[var(--color-accent-green)]"
                style="color: {award.accent};"
              >
                {award.link.label} ↗
              </a>
            {/if}
            <!-- Accent line that grows on hover -->
            <div
              class="h-0.5 w-8 rounded-full transition-all duration-300 group-hover:w-full"
              style="background: linear-gradient(90deg, {award.accent}, transparent);"
            ></div>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>
