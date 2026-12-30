<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import { featuredProjects } from '../data/featuredProjects'
import ProjectShowcase from './ProjectShowcase.vue'

const projects = ['pro-m3', 'codex', '3dcs', 'myblue'].map(id => featuredProjects.find(p => p.id === id))
const interval = 4000
const heading = ref(null)
const selector = ref(null)
const track = ref(null)
const active = ref(0)
const paused = ref(false)
const inView = ref(false)
const hidden = ref(document.hidden)
const playing = computed(() => inView.value && !paused.value && !hidden.value)
const wrap = i => (i + projects.length) % projects.length
const narrow = window.matchMedia('(max-width: 800px)')
const visibleCount = ref(narrow.matches ? 2 : projects.length)
const resize = () => { visibleCount.value = narrow.matches ? 2 : projects.length }

// Extra tiles outside the visible row allow a smooth transition across either end.
const tiles = computed(() => Array.from({ length: visibleCount.value + 3 }, (_, position) => {
  const offset = position - 2
  const index = wrap(active.value + offset)
  return { project: projects[index], index, offset, copy: offset < 0 || offset >= visibleCount.value }
}))

watch([active, playing], ([, running], _, onCleanup) => {
  if (!running) return
  const timer = setTimeout(() => select(active.value + 1, true), interval)
  onCleanup(() => clearTimeout(timer))
})

async function select(index, automatic = false) {
  const delta = wrap(index - active.value)
  if (!delta) return
  const steps = delta === projects.length - 1 ? -1 : delta
  active.value = wrap(index)
  if (!automatic || projects.some(p => location.hash === '#project-' + p.id)) {
    history.replaceState(history.state, '', '#project-' + projects[active.value].id)
  }
  await nextTick()
  const row = track.value
  if (!row || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  const distance = row.children[1].offsetLeft - row.children[0].offsetLeft
  row.getAnimations().forEach(animation => animation.cancel())
  row.animate([{ transform: 'translateX(' + steps * distance + 'px)' }, { transform: 'translateX(0)' }],
    { duration: 560, easing: 'cubic-bezier(.22,.68,.25,1)' })
}

function syncHash() {
  const index = projects.findIndex(p => location.hash === '#project-' + p.id)
  if (index < 0) return
  active.value = index
  requestAnimationFrame(() => heading.value?.scrollIntoView())
}
const observer = new IntersectionObserver(([entry]) => { inView.value = entry.isIntersecting })
const syncVisibility = () => { hidden.value = document.hidden }
let touchStart
function swipe(event) {
  if (!touchStart) return
  const end = event.changedTouches[0]
  const dx = end.clientX - touchStart.clientX
  const dy = end.clientY - touchStart.clientY
  if (Math.abs(dx) > Math.max(40, Math.abs(dy))) select(active.value - Math.sign(dx))
  touchStart = null
}
onMounted(() => {
  observer.observe(selector.value)
  narrow.addEventListener('change', resize)
  document.addEventListener('visibilitychange', syncVisibility)
  window.addEventListener('hashchange', syncHash)
  syncHash()
})
onUnmounted(() => {
  observer.disconnect()
  narrow.removeEventListener('change', resize)
  document.removeEventListener('visibilitychange', syncVisibility)
  window.removeEventListener('hashchange', syncHash)
})
</script>

<template>
  <section id="ai-projects" class="featured-section" aria-label="代表作品" aria-roledescription="轮播">
    <div class="page-width">
      <header ref="heading" class="featured-section-heading">
        <div>
          <p class="kicker">Selected Products</p>
          <h2>用作品，说明实现能力。</h2>
          <p>从机器人系统到 AI 工具与工业软件，选择一个项目查看。</p>
        </div>
        <div class="carousel-controls">
          <span aria-hidden="true">{{ projects[active].number }} / {{ String(projects.length).padStart(2, '0') }}</span>
          <button type="button" aria-label="上一个作品" @click="select(active - 1)"><v-icon icon="mdi-chevron-left" /></button>
          <button type="button" :aria-label="paused ? '播放轮播' : '暂停轮播'" :title="paused ? '播放轮播' : '暂停轮播'" @click="paused = !paused">
            <v-icon :icon="paused ? 'mdi-play' : 'mdi-pause'" />
          </button>
          <button type="button" aria-label="下一个作品" @click="select(active + 1)"><v-icon icon="mdi-chevron-right" /></button>
        </div>
      </header>
      <nav ref="selector" class="product-selector" aria-label="代表作品切换"
        @touchstart.passive="touchStart = $event.touches[0]" @touchend.passive="swipe"
        @focusin="$event.target.matches(':focus-visible') && (paused = true)">
        <div ref="track" class="carousel-track">
          <button v-for="{project, index, offset, copy} in tiles" :key="copy ? offset : project.id"
            type="button" :inert="copy" :aria-hidden="copy || undefined" :aria-pressed="index === active"
            :aria-controls="'project-' + project.id" :class="{ selected: !copy && index === active }" @click="select(index)">
            <strong>{{ project.displayName || project.name }}</strong><span>{{ project.category }}</span>
            <i v-if="playing && offset === 0" class="carousel-progress" aria-hidden="true" :style="{ animationDuration: interval + 'ms' }" />
          </button>
        </div>
      </nav>
      <div :aria-live="paused ? 'polite' : 'off'" @focusin="paused = true" @click="$event.target.closest('button,summary') && (paused = true)">
        <ProjectShowcase v-for="(project, index) in projects" v-show="active === index" :key="project.id" :project="project" />
      </div>
    </div>
  </section>
</template>
