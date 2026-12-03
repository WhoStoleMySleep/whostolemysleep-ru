<script setup lang="ts">
import type { AboutMe, Experience, Education, SkillGroup } from '~/types'

/**
 * The printable version of the resume: one column, plain headings, no tables and
 * no icons. The browser's "Save as PDF" produces a file with real text — the kind
 * applicant tracking systems can parse, unlike an image or a two-column layout.
 */
definePageMeta({ layout: false })

const { t } = useLocale()
const localePath = useLocalePath()
const { formatPeriod } = useFormatDate()

await usePageCopy().load()

const [
  { data: about },
  { data: experience },
  { data: education },
  { data: skillGroups },
  { data: settings },
] = await Promise.all([
  useLocaleData<AboutMe>('/api/about'),
  useLocaleData<Experience[]>('/api/resume/experience'),
  useLocaleData<Education[]>('/api/resume/education'),
  useLocaleData<SkillGroup[]>('/api/skills'),
  useSettings(),
])

// The document name is the filename "Save as PDF" will suggest.
const docTitle = computed(() => `${t('cv.name')} — CV`)

useHead(() => ({
  title: docTitle.value,
  meta: [{ name: 'robots', content: 'noindex' }],
}))

function printPage() {
  window.print()
}

/** A link without its protocol: in print "https://" only eats up the line. */
function short(url: string) {
  return url.replace(/^https?:\/\//, '').replace(/\/$/, '')
}

const contacts = computed(() =>
  [settings.value?.email, short(settings.value?.github_url ?? ''), short(settings.value?.telegram_url ?? '')]
    .filter(Boolean),
)
const { total, duration } = useExperience(experience)
</script>

<template>
  <div class="page">
    <div class="toolbar">
      <NuxtLink :to="localePath('/resume')" class="toolbar__link">← {{ t('cv.back') }}</NuxtLink>
      <p class="toolbar__hint">{{ t('cv.hint') }}</p>
      <button class="toolbar__btn" type="button" @click="printPage">{{ t('cv.print') }}</button>
    </div>

    <article class="sheet">
      <header class="head">
        <h1 class="head__name">{{ t('cv.name') }}</h1>
        <p class="head__role">{{ t('cv.role') }}</p>
        <p v-if="contacts.length" class="head__contacts">{{ contacts.join(' · ') }}</p>
      </header>

      <section v-if="about?.text" class="sect">
        <h2 class="sect__title">{{ t('cv.about') }}</h2>
        <div class="sect__body text" v-html="about.text" />
      </section>

      <section v-if="experience?.length" class="sect">
        <h2 class="sect__title">{{ t('cv.experience') }} · {{ total }}</h2>
        <div v-for="item in experience" :key="item.id" class="entry">
          <h3 class="entry__title">{{ item.position }} — {{ item.company }}</h3>
          <p class="entry__period">{{ formatPeriod(item.date_from, item.date_to) }} · {{ duration(item) }}</p>
          <ul v-if="item.bullets.length" class="entry__list">
            <li v-for="bullet in item.bullets" :key="bullet.id">{{ bullet.text }}</li>
          </ul>
        </div>
      </section>

      <section v-if="education?.length" class="sect">
        <h2 class="sect__title">{{ t('cv.education') }}</h2>
        <div v-for="item in education" :key="item.id" class="entry">
          <h3 class="entry__title">{{ item.specialization }} — {{ item.institution }}</h3>
          <p class="entry__period">{{ formatPeriod(item.date_from, item.date_to) }}</p>
        </div>
      </section>

      <section v-if="skillGroups?.length" class="sect">
        <h2 class="sect__title">{{ t('cv.skills') }}</h2>
        <p v-for="group in skillGroups" :key="group.id" class="skills">
          <span class="skills__name">{{ group.name }}:</span>
          {{ group.skills.map((s) => s.name).join(', ') }}
        </p>
      </section>
    </article>
  </div>
</template>

<style scoped>
/* The sheet prints black on white regardless of the site theme: a printer and an
   ATS parser dislike light text on dark in equal measure. */
.page {
  min-height: 100dvh;
  padding: 24px 16px 64px;
  background: #e9e9e9;
  color: #111;
}

.toolbar {
  max-width: 760px;
  margin: 0 auto 20px;
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
  font-family: var(--font-mono);
  font-size: 12px;
  color: #444;
}

.toolbar__link { color: #444; text-decoration: none; }
.toolbar__link:hover { color: #000; }

.toolbar__hint { flex: 1; min-width: 200px; font-size: 11px; line-height: 1.5; color: #666; }

.toolbar__btn {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding: 9px 18px;
  color: #fff;
  background: #111;
  border: 1px solid #111;
  border-radius: 999px;
  cursor: pointer;
}

.toolbar__btn:hover { background: #333; }

.sheet {
  max-width: 760px;
  margin: 0 auto;
  padding: 48px 56px;
  background: #fff;
  box-shadow: 0 2px 20px rgb(0 0 0 / 0.12);
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 13.5px;
  line-height: 1.6;
  color: #111;
}

.head { margin-bottom: 26px; }

.head__name { font-size: 27px; font-weight: 700; letter-spacing: -0.01em; margin-bottom: 4px; }
.head__role { font-size: 15px; color: #333; margin-bottom: 8px; }
.head__contacts { font-size: 12.5px; color: #444; }

.sect { margin-bottom: 24px; }

.sect__title {
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  padding-bottom: 5px;
  margin-bottom: 12px;
  border-bottom: 1px solid #ccc;
}

.text :deep(p) { margin-bottom: 8px; }
.text :deep(p:last-child) { margin-bottom: 0; }
.text :deep(a) { color: #111; }

.entry { margin-bottom: 16px; break-inside: avoid; }
.entry:last-child { margin-bottom: 0; }

.entry__title { font-size: 14px; font-weight: 700; }
.entry__period { font-size: 12px; color: #555; margin-bottom: 5px; }

.entry__list { margin: 0; padding-left: 18px; }
.entry__list li { margin-bottom: 3px; }

.skills { margin-bottom: 6px; }
.skills:last-child { margin-bottom: 0; }
.skills__name { font-weight: 700; }

@media print {
  /* The theme paints inline backgrounds after hydration; print must override them. */
  :global(html:root) { background: #fff !important; color-scheme: light; transition: none; }
  :global(html body) { background: #fff !important; transition: none; }
  .page { padding: 0; background: #fff; }
  .toolbar { display: none; }
  .sheet {
    max-width: none;
    padding: 0;
    box-shadow: none;
    font-size: 10.5pt;
    line-height: 1.45;
  }

  /* Long jobs must flow between pages; only headings and individual bullets stay
     together so a growing experience list cannot leave half a sheet empty. */
  .sect { break-inside: auto; margin-bottom: 18px; }
  .sect__title { break-after: avoid; }
  .entry { break-inside: auto; margin-bottom: 12px; }
  .entry__title, .entry__period { break-after: avoid; }
  .entry__list li { break-inside: avoid; }
  .text :deep(p) { orphans: 2; widows: 2; }
}

@page { margin: 16mm 14mm; }
</style>
