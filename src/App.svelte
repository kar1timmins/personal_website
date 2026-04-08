<script>
  import Nav from './lib/Nav.svelte';
  import Hero from './lib/Hero.svelte';
  import Projects from './lib/Projects.svelte';
  import Experience from './lib/Experience.svelte';
  import Education from './lib/Education.svelte';
  import Awards from './lib/Awards.svelte';
  import Footer from './lib/Footer.svelte';
</script>

<!-- Subtle grain overlay -->
<div class="noise-overlay" aria-hidden="true">
  <svg width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
    <filter id="noise">
      <feTurbulence type="fractalNoise" baseFrequency="0.70" numOctaves="4" stitchTiles="stitch" />
      <feColorMatrix type="saturate" values="0" />
    </filter>
    <rect width="100%" height="100%" filter="url(#noise)" />
  </svg>
</div>

<Nav />

<main>
  <Hero />

  <!-- Slim tech marquee -->
  <div class="w-full overflow-hidden border-y border-[var(--color-border-mid)] py-3" aria-hidden="true">
    <div class="animate-marquee flex whitespace-nowrap">
      {#each Array(2) as _}
        {#each ['TypeScript', 'Python', 'Golang', 'Rust', 'React Native', 'NestJS', 'NextJS', 'CUDA', 'Bitcoin', 'ZKP', 'KiCad', 'Proxmox', 'Solidity', 'Arduino', 'RPC', 'REST API'] as tech}
          <span class="mx-6 font-mono text-xs uppercase tracking-[0.25em] text-[var(--color-text-muted)]">{tech}</span>
          <span class="mx-3 text-[var(--color-text-muted)] opacity-30">·</span>
        {/each}
      {/each}
    </div>
  </div>

  <Projects />
  <Experience />
  <Education />
  <Awards />
</main>

<Footer />
