<script>
  const education = [
    {
      degree: 'MBA',
      school: 'Trinity College Dublin',
      focus: 'Business Administration',
      icon: '△',
      accent: 'var(--color-accent-purple)',
    },
    {
      degree: 'MSc in Computing',
      school: 'Atlantic Technological University',
      focus: 'Cloud Technologies',
      icon: '◇',
      accent: 'var(--color-accent-blue)',
    },
    {
      degree: 'BSc in Business & Management',
      school: 'IADT',
      focus: 'Business & Management',
      icon: '□',
      accent: 'var(--color-accent-green)',
    },
  ];
</script>

<section id="education" class="relative px-6 py-28">
  <div class="mx-auto max-w-6xl">
    <div class="mb-14 flex flex-col gap-3">
      <span class="section-label">Education</span>
      <h2 class="font-sans text-4xl font-black tracking-tight text-[var(--color-text-primary)] md:text-5xl">
        Academic<br /><span class="gradient-text-blue">Background</span>
      </h2>
    </div>

    <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
      {#each education as edu}
        <article
          class="group relative flex flex-col gap-4 overflow-hidden rounded-2xl border border-[var(--color-border-mid)] bg-[var(--color-surface-1)] p-6 transition-all duration-300 hover:bg-[var(--color-surface-2)]"
        >
          <!-- Top gradient line -->
          <div class="absolute inset-x-0 top-0 h-px" style="background: linear-gradient(90deg, transparent, {edu.accent}, transparent);"></div>

          <!-- Icon -->
          <div class="font-mono text-3xl opacity-40" style="color: {edu.accent};" aria-hidden="true">
            {edu.icon}
          </div>

          <div>
            <h3 class="font-sans text-base font-bold text-[var(--color-text-primary)]">{edu.degree}</h3>
            <p class="mt-0.5 font-mono text-xs" style="color: {edu.accent};">{edu.focus}</p>
          </div>

          <p class="font-sans text-sm text-[var(--color-text-secondary)]">{edu.school}</p>
        </article>
      {/each}
    </div>
  </div>
</section>
