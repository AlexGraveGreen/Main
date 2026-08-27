<script setup>
import { cv } from './cv.js'
</script>

<template>
  <div class="page">
    <header class="hero">
      <div class="hero__bar">
        <span class="mono">CV · {{ cv.location }}</span>
        <span class="mono">опыт {{ cv.experienceTotal }}</span>
      </div>
      <p class="eyebrow">{{ cv.age }} · {{ cv.birth }}</p>
      <h1>{{ cv.name }}</h1>
      <p class="hero__title">{{ cv.title }}</p>
      <p class="hero__about">{{ cv.about }}</p>
      <ul class="contacts">
        <li v-for="item in cv.contacts" :key="item.label">
          <span class="contacts__label">{{ item.label }}</span>
          <a v-if="item.href" :href="item.href">{{ item.value }}</a>
          <span v-else>{{ item.value }}</span>
        </li>
      </ul>
      <p class="hero__meta">
        {{ cv.employment }} · {{ cv.relocation }}
      </p>
    </header>

    <nav class="toc" aria-label="Разделы">
      <a href="#experience">Опыт</a>
      <a href="#education">Образование</a>
      <a href="#skills">Навыки</a>
      <a href="#about">О себе</a>
    </nav>

    <section id="experience">
      <h2>Опыт работы</h2>
      <article v-for="job in cv.jobs" :key="job.period + job.role" class="job">
        <div class="job__meta">
          <p class="job__period">{{ job.period }}</p>
          <p class="job__duration">{{ job.duration }}</p>
        </div>
        <div class="job__body">
          <h3>{{ job.role }}</h3>
          <p class="job__company">
            <a :href="job.url" target="_blank" rel="noreferrer">{{ job.company }}</a>
            <span> · {{ job.city }}</span>
          </p>
          <p class="job__industry">{{ job.industry }}</p>
          <ul>
            <li v-for="point in job.points" :key="point">{{ point }}</li>
          </ul>
        </div>
      </article>
    </section>

    <section id="education">
      <h2>Образование и курсы</h2>
      <article class="edu">
        <p class="edu__year">{{ cv.education.year }}</p>
        <div>
          <h3>{{ cv.education.degree }} · {{ cv.education.field }}</h3>
          <p>{{ cv.education.school }}, {{ cv.education.city }}</p>
          <p class="muted">{{ cv.education.profile }}</p>
        </div>
      </article>
      <article v-for="course in cv.courses" :key="course.title" class="edu">
        <p class="edu__year">{{ course.year }}</p>
        <div>
          <h3>{{ course.title }}</h3>
          <p class="muted">{{ course.org }}</p>
        </div>
      </article>
    </section>

    <section id="skills">
      <h2>Навыки</h2>
      <div class="skills-grid">
        <div>
          <h3>Инженерия</h3>
          <ul class="tags">
            <li v-for="skill in cv.energySkills" :key="skill">{{ skill }}</li>
          </ul>
        </div>
        <div>
          <h3>Разработка</h3>
          <ul class="tags tags--dev">
            <li v-for="skill in cv.devSkills" :key="skill">{{ skill }}</li>
          </ul>
          <p class="muted skills-can">Умею: {{ cv.devCan.join(' · ') }}</p>
        </div>
      </div>
      <div class="langs">
        <p v-for="lang in cv.languages" :key="lang.name">
          <strong>{{ lang.name }}</strong> — {{ lang.level }}
        </p>
      </div>
    </section>

    <section id="about">
      <h2>О себе</h2>
      <ul class="tags">
        <li v-for="trait in cv.traits" :key="trait">{{ trait }}</li>
      </ul>
      <p class="about-extra">{{ cv.extra }}</p>
      <p class="muted">{{ cv.commute }} · гражданство {{ cv.citizenship }}</p>
    </section>

    <footer>
      <p>{{ cv.shortName }} · {{ cv.email }}</p>
    </footer>
  </div>
</template>
