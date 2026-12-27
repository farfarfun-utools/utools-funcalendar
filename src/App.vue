<script setup lang="ts">
import logoUrl from '../utools/logo.png'
import { computed, nextTick, onMounted, onUnmounted, ref, watch, watchEffect } from 'vue'
import AppIcon from './components/AppIcon.vue'
import { ACTIVITIES, MAX_YEAR, MIN_YEAR, WEEKDAYS, auspiciousDays, calendarDayInfo, dateKey, daySummary, getDay, localDate, matchesActivity, monthDays, moveMonth, parseDate } from './lib/calendar'

const today = ref(dateKey(new Date()))
const selected = ref(parseDate(today.value) ?? localDate(2026, 1, 1))
const view = ref<'calendar' | 'auspicious'>('calendar')
const activity = ref('')
const searchError = ref('')
const showAll = ref(false)
watch(selected, () => { showAll.value = false })
const grid = ref<HTMLElement>()
const years = Array.from({ length: MAX_YEAR - MIN_YEAR + 1 }, (_, index) => MIN_YEAR + index)
const monthAnchor = computed(() => `${selected.value.getFullYear()}-${selected.value.getMonth()}`)
const days = computed(() => {
  const [year, month] = monthAnchor.value.split('-').map(Number)
  return monthDays(localDate(year, month + 1, 1))
})
const current = computed(() => getDay(selected.value))
const lunar = computed(() => current.value.lunar)
const inMonth = computed(() => days.value.filter(day => day.date.getMonth() === selected.value.getMonth()))
const picking = computed(() => view.value === 'auspicious')
const dayCells = computed(() => {
  const month = selected.value.getMonth()
  return days.value.map(day => {
    const outside = day.date.getMonth() !== month
    const isMatch = picking.value && !outside && matchesActivity(day, activity.value)
    return { day, outside, isMatch }
  })
})
const matching = computed(() => dayCells.value.filter(cell => cell.isMatch))
const currentMatches = computed(() => matchesActivity(current.value, activity.value))
const selectionLabel = computed(() => [
  current.value.key === today.value ? '今日' : '所选日期',
  picking.value ? (currentMatches.value ? '匹配' : '不匹配') : '',
].filter(Boolean).join(' · '))
const detailDialog = ref<HTMLDialogElement>()
const detailOpen = ref(false)
const listDialog = ref<HTMLDialogElement>()
const copyStatus = ref('')
const lists = ref<Record<string, string[]>>({})
const listName = computed(() => picking.value ? activity.value || '黄道吉日' : '月历')
const shortlist = computed(() => lists.value[listName.value] ?? [])
const candidates = computed(() => shortlist.value.map(key => getDay(parseDate(key)!)))
const pinned = computed(() => shortlist.value.includes(current.value.key))
const canAdd = computed(() => shortlist.value.length < 3 && (!picking.value || currentMatches.value))

function toggleDate(key: string) {
  copyStatus.value = ''
  const items = shortlist.value
  if (items.includes(key)) lists.value[listName.value] = items.filter(date => date !== key)
  else if (key === current.value.key && canAdd.value) lists.value[listName.value] = [...items, key].sort()
}

async function copyDates() {
  const text = candidates.value.map(daySummary).join('\n')
  if (!text) return
  try {
    if (window.utools?.copyText) {
      if (!window.utools.copyText(text)) throw new Error()
    } else await navigator.clipboard.writeText(text)
    copyStatus.value = '已复制日期摘要'
  } catch { copyStatus.value = '复制失败，可选中上方文字手动复制' }
}

function moveCandidate(delta: -1 | 1) {
  const matches = matching.value.map(cell => cell.day)
  if (delta < 0) matches.reverse()
  const next = matches.find(day => (day.day - current.value.day) * delta > 0) ?? matches[0]
  if (next) select(next.date)
}

async function openDetails() {
  detailOpen.value = true
  await nextTick()
  detailDialog.value?.showModal()
}

async function closeDetails() {
  detailOpen.value = false
  await nextTick()
  grid.value?.querySelector<HTMLButtonElement>('.selected')?.focus()
}

const monthTerms = computed(() => inMonth.value.filter(day => day.term))
const nextTerm = computed(() => lunar.value.getNextJieQi(true))
const nextTermInfo = computed(() => {
  const term = nextTerm.value
  const solar = term.getSolar()
  const year = solar.getYear()
  const month = solar.getMonth()
  const day = solar.getDay()
  const available = year >= MIN_YEAR && year <= MAX_YEAR
  const crossYear = year !== selected.value.getFullYear()
  return {
    name: term.getName(),
    date: localDate(year, month, day),
    available,
    label: crossYear ? `${year} 年 ${month} 月 ${day} 日` : `${month} 月 ${day} 日`,
  }
})
const minMonth = computed(() => selected.value.getFullYear() === MIN_YEAR && selected.value.getMonth() === 0)
const maxMonth = computed(() => selected.value.getFullYear() === MAX_YEAR && selected.value.getMonth() === 11)

type Theme = 'system' | 'light' | 'dark'
function loadTheme(): Theme {
  try {
    const value = localStorage.getItem('funcalendar-theme')
    if (value === 'light' || value === 'dark') return value
  } catch { /* 禁用存储时仍可切换当前会话的主题。 */ }
  return 'system'
}
const theme = ref<Theme>(loadTheme())
const media = window.matchMedia('(prefers-color-scheme: dark)')
const systemDark = ref(window.utools?.isDarkColors?.() ?? media.matches)
const themeNames = { system: '跟随系统', light: '浅色', dark: '深色' }
const themeIcons = { system: 'monitor', light: 'sun', dark: 'moon' } as const
watchEffect(() => {
  document.documentElement.dataset.theme = theme.value === 'system' ? (systemDark.value ? 'dark' : 'light') : theme.value
})
function toggleTheme() {
  theme.value = theme.value === 'system' ? 'light' : theme.value === 'light' ? 'dark' : 'system'
  try { localStorage.setItem('funcalendar-theme', theme.value) } catch { /* 主题在当前会话继续生效。 */ }
}
function select(date: Date) {
  if (date.getFullYear() < MIN_YEAR || date.getFullYear() > MAX_YEAR) return
  selected.value = date
  searchError.value = ''
}
function goToday() {
  today.value = dateKey(new Date())
  const date = parseDate(today.value)
  if (date) select(date)
}
function jump(text: string): boolean {
  if (!text.trim()) { searchError.value = ''; return false }
  const date = parseDate(text)
  if (date) { select(date); return true }
  searchError.value = `请输入 ${MIN_YEAR}–${MAX_YEAR} 年的有效日期，如 2026-10-23`
  return false
}
function onDateJump(event: Event) {
  const input = event.target as HTMLInputElement
  if (!jump(input.value)) input.value = current.value.key
}
function changeMonth(event: Event, part: 'year' | 'month') {
  const value = Number((event.target as HTMLSelectElement).value)
  const year = part === 'year' ? value : selected.value.getFullYear()
  const month = part === 'month' ? value : selected.value.getMonth() + 1
  select(localDate(year, month, Math.min(selected.value.getDate(), localDate(year, month + 1, 0).getDate())))
}
async function onGridKey(event: KeyboardEvent) {
  if (event.altKey || event.ctrlKey || event.metaKey) return
  if (event.key === 't' || event.key === 'T') {
    event.preventDefault()
    goToday()
    await nextTick()
    grid.value?.querySelector<HTMLButtonElement>('[aria-pressed="true"]')?.focus()
    return
  }
  const offsets: Record<string, number> = { ArrowLeft: -1, ArrowRight: 1, ArrowUp: -7, ArrowDown: 7 }
  const offset = offsets[event.key]
  if (offset === undefined && !['Home', 'End', 'PageUp', 'PageDown'].includes(event.key)) return
  event.preventDefault()
  let date = selected.value
  if (offset !== undefined) date = localDate(date.getFullYear(), date.getMonth() + 1, date.getDate() + offset)
  else if (event.key === 'Home') date = localDate(date.getFullYear(), date.getMonth() + 1, 1)
  else if (event.key === 'End') date = localDate(date.getFullYear(), date.getMonth() + 2, 0)
  else {
    const step = (event.shiftKey ? 12 : 1) * (event.key === 'PageUp' ? -1 : 1)
    date = moveMonth(date, step)
  }
  select(date)
  await nextTick()
  grid.value?.querySelector<HTMLButtonElement>('[aria-pressed="true"]')?.focus()
}
function syncClock() {
  const next = dateKey(new Date())
  if (next !== today.value) {
    const followingToday = current.value.key === today.value
    today.value = next
    if (followingToday) goToday()
  }
}
function syncTheme() { systemDark.value = window.utools?.isDarkColors?.() ?? media.matches }
let timer: ReturnType<typeof setInterval>
let active = false
onMounted(() => {
  active = true
  window.utools?.registerTool?.('get_calendar_day', params => calendarDayInfo(params?.date))
  window.utools?.registerTool?.('find_auspicious_days', params => auspiciousDays(params?.month, params?.activity))
  timer = setInterval(syncClock, 30_000)
  media.addEventListener('change', syncTheme)
  window.utools?.onPluginEnter(({ code }) => {
    if (!active) return
    syncTheme()
    if (detailDialog.value?.open) detailDialog.value.close()
    if (listDialog.value?.open) listDialog.value.close()
    goToday()
    view.value = code === 'auspicious' ? 'auspicious' : 'calendar'
    window.utools?.setSubInput(({ text }) => { if (active) jump(text) }, '输入日期跳转，如 2026-10-23', false)
  })
})
onUnmounted(() => {
  active = false
  clearInterval(timer)
  media.removeEventListener('change', syncTheme)
})
</script>

<template>
  <div class="app-shell">
    <header class="app-header">
      <div class="brand">
        <img class="brand-icon" :src="logoUrl" alt="" />
        <div><h1>时光常伴 <span>FunCalendar</span></h1><p>日有所见，岁有所期</p></div>
      </div>
      <nav class="view-switch" aria-label="日历模式">
        <button :class="{ active: view === 'calendar' }" :aria-pressed="view === 'calendar'" @click="view = 'calendar'">月历</button>
        <button :class="{ active: view === 'auspicious' }" :aria-pressed="view === 'auspicious'" @click="view = 'auspicious'"><AppIcon name="sparkle" />择吉</button>
      </nav>
      <button class="icon-button theme-button" :aria-label="`主题：${themeNames[theme]}，点击切换`" :title="`主题：${themeNames[theme]}，点击切换`" @click="toggleTheme"><AppIcon :name="themeIcons[theme]" /></button>
    </header>

    <main>
      <div v-if="searchError" class="search-error" role="alert">{{ searchError }}</div>
      <div class="workspace">
        <section class="calendar-panel" aria-label="月历">
          <div class="month-toolbar">
            <div class="month-title">
              <span class="eyebrow">{{ view === 'calendar' ? '每一个日子，都值得好好度过' : '为重要的事，选一个好日子' }}</span>
              <div class="month-selects">
                <span class="select-pill">
                  <select aria-label="年份" :value="selected.getFullYear()" @change="changeMonth($event, 'year')"><option v-for="year in years" :key="year" :value="year">{{ year }} 年</option></select>
                  <AppIcon name="chevron-down" class="select-chevron" />
                </span>
                <span class="select-pill">
                  <select aria-label="月份" :value="selected.getMonth() + 1" @change="changeMonth($event, 'month')"><option v-for="month in 12" :key="month" :value="month">{{ String(month).padStart(2, '0') }} 月</option></select>
                  <AppIcon name="chevron-down" class="select-chevron" />
                </span>
              </div>
            </div>
            <div class="month-actions">
              <button class="icon-button" aria-label="上个月" :disabled="minMonth" @click="select(moveMonth(selected, -1))"><AppIcon name="chevron-left" /></button>
              <button class="today-button" title="回到今天 (T)" @click="goToday">今天</button>
              <button class="icon-button" aria-label="下个月" :disabled="maxMonth" @click="select(moveMonth(selected, 1))"><AppIcon name="chevron-right" /></button>
            </div>
          </div>

          <div v-if="view === 'auspicious'" class="activity-picker" aria-label="择吉事项">
            <button v-for="item in ACTIVITIES" :key="item.value" :class="{ active: activity === item.value }" :aria-pressed="activity === item.value" @click="activity = item.value">{{ item.label }}</button>
          </div>

          <button class="compact-summary" aria-haspopup="dialog" @click="openDetails">
            <span aria-live="polite">
              <b>{{ current.key }} · {{ current.weekday }}</b> {{ selectionLabel }}
              <span>{{ [current.lunarDate, ...current.events].join(' · ') }}</span>
            </span>
            <strong>详情 <AppIcon name="chevron-right" /></strong>
          </button>

          <div class="weekdays" aria-hidden="true"><span v-for="(day, index) in WEEKDAYS" :key="day" :class="{ weekend: index > 4 }">{{ day }}</span></div>
          <div ref="grid" class="calendar-grid" :class="{ 'picking-days': view === 'auspicious' }" @keydown="onGridKey">
            <button
              v-for="{ day, outside, isMatch } in dayCells"
              :key="day.key"
              class="day-cell"
              :class="{ outside, selected: day.key === current.key, 'is-today': day.key === today, weekend: day.date.getDay() === 0 || day.date.getDay() === 6, 'has-festival': !!day.events.length, suitable: isMatch, pinned: shortlist.includes(day.key) }"
              :disabled="!day.available"
              :aria-pressed="day.key === current.key"
              :aria-current="day.key === today ? 'date' : undefined"
              :aria-label="`${daySummary(day)}${isMatch ? '，' + (activity ? '宜' + activity : '黄道吉日') : ''}${shortlist.includes(day.key) ? '，已加入对比' : ''}`"
              :tabindex="day.key === current.key ? 0 : -1"
              :title="daySummary(day)"
              @click="select(day.date)"
            >
              <span class="day-number">{{ day.day }}</span>
              <span v-if="day.key === today" class="today-mark">今</span>
              <span class="lunar-label"><span>{{ day.label }}</span><b v-if="day.events.length > 1">+{{ day.events.length - 1 }}</b></span>
              <span v-if="isMatch" class="good-mark">宜</span>
            </button>
          </div>

          <div v-if="view === 'calendar'" class="month-bottom">
            <div class="solar-terms"><AppIcon name="leaf" /><button v-for="day in monthTerms" :key="day.key" @click="select(day.date)"><strong>{{ day.term }}</strong><span>{{ day.date.getMonth() + 1 }}.{{ String(day.day).padStart(2, '0') }}</span></button></div>
            <span class="calendar-caption">阳历 · 农历 · 节气</span>
          </div>
          <div v-else class="matching-summary" aria-live="polite">
            <AppIcon name="sparkle" /><span>本月 <strong>{{ matching.length }}</strong> 天{{ activity ? '宜' + activity : '为黄道吉日' }}</span>
            <button :disabled="!matching.length" aria-label="上一个匹配日" @click="moveCandidate(-1)"><AppIcon name="chevron-left" />上个匹配</button>
            <button :disabled="!matching.length" aria-label="下一个匹配日" @click="moveCandidate(1)">下个匹配<AppIcon name="chevron-right" /></button>
          </div>

          <div class="calendar-note">
            <button class="pin-date" :aria-pressed="pinned" :disabled="!pinned && !canAdd" @click="toggleDate(current.key)">
              {{ pinned ? '移出对比' : picking && !currentMatches ? '所选日不匹配' : !canAdd ? '已选满 3 天' : '加入对比' }}
            </button>
            <button class="compare-dates" aria-haspopup="dialog" :disabled="!shortlist.length" @click="copyStatus = ''; listDialog?.showModal()">对比与复制 {{ shortlist.length }}/3</button>
            <label class="date-jump"><AppIcon name="calendar" /><span>跳转日期</span><input aria-label="跳转日期" type="date" :min="`${MIN_YEAR}-01-01`" :max="`${MAX_YEAR}-12-31`" :value="current.key" @change="onDateJump" /></label>
          </div>
        </section>

        <dialog ref="detailDialog" class="day-dialog" aria-label="所选日期详情" @close="closeDetails">
          <div class="dialog-heading"><strong>{{ current.key }}</strong><button @click="detailDialog?.close()">收起详情</button></div>
        </dialog>
        <Teleport :to="detailDialog || 'body'" :disabled="!detailOpen">
          <aside class="detail-panel" aria-label="所选日期详情">
            <section class="date-card">
              <div class="date-card-top"><span>{{ selected.getFullYear() }} 年 {{ selected.getMonth() + 1 }} 月</span><span class="date-tag">{{ selectionLabel }}</span></div>
              <div class="hero-date">{{ String(current.day).padStart(2, '0') }}</div>
              <div class="hero-lunar">{{ current.lunarDate }}<span>{{ current.weekday }}</span></div>
              <div class="ganzhi">{{ lunar.getYearInGanZhi() }}{{ lunar.getYearShengXiao() }}年 · {{ lunar.getMonthInGanZhi() }}月 · {{ lunar.getDayInGanZhi() }}日</div>
              <div class="date-card-bottom">
                <span v-if="current.events.length">
                  <span v-if="current.term">节气 · {{ current.term }}</span>
                  <span v-if="current.festivals.length">节日 · {{ current.festivals.join('、') }}</span>
                </span>
                <span v-else>岁时有序，日子常新</span>
                <AppIcon name="leaf" />
              </div>
            </section>

            <section class="almanac">
              <div class="almanac-heading"><h2>当日黄历</h2><span :class="{ lucky: current.auspicious }">{{ lunar.getDayTianShen() }} · {{ lunar.getDayTianShenType() }}日</span></div>
              <div class="fortune-row favorable"><span class="fortune-label">宜</span><p><span v-for="item in (showAll ? current.yi : current.yi.slice(0, 6))" :key="item">{{ item }}</span><span v-if="!current.yi.length">暂无记载</span><button v-if="!showAll && current.yi.length > 6" aria-label="展开全部宜忌" @click="showAll = true">+{{ current.yi.length - 6 }} 项</button></p></div>
              <div class="fortune-row avoid"><span class="fortune-label">忌</span><p><span v-for="item in (showAll ? current.ji : current.ji.slice(0, 6))" :key="item">{{ item }}</span><span v-if="!current.ji.length">暂无记载</span><button v-if="!showAll && current.ji.length > 6" aria-label="展开全部宜忌" @click="showAll = true">+{{ current.ji.length - 6 }} 项</button></p></div>
              <button v-if="showAll" class="collapse-fortune" @click="showAll = false">收起宜忌</button>
              <dl class="almanac-facts"><div><dt>冲煞</dt><dd>冲{{ lunar.getChongDesc() }} · 煞{{ lunar.getSha() }}</dd></div><div><dt>财神</dt><dd>{{ lunar.getDayPositionCaiDesc() }}</dd></div><div><dt>值日</dt><dd>{{ lunar.getZhiXing() }}日</dd></div></dl>
            </section>
            <button type="button" class="next-term" :disabled="!nextTermInfo.available" :title="nextTermInfo.available ? `跳转到${nextTermInfo.name}` : undefined" @click="select(nextTermInfo.date)"><AppIcon name="leaf" /><span>下个节气 <strong>{{ nextTermInfo.name }}</strong></span><span>{{ nextTermInfo.label }}</span></button>
          </aside>
        </Teleport>
        <dialog ref="listDialog" class="date-list" aria-labelledby="list-title">
          <div class="dialog-heading">
            <h2 id="list-title">{{ listName }} · 日期对比</h2>
            <button @click="listDialog?.close()">关闭</button>
          </div>
          <p>可跨月选 3 天，每种事项独立保存到本次会话。</p>
          <p v-if="picking">{{ activity ? '当日宜' + activity + '，且忌中不含此项' : '按十二值神的黄道日筛选' }}。民俗仅供参考。</p>
          <div v-for="day in candidates" :key="day.key" class="summary-row">
            <span><b>{{ day.key }} · {{ day.weekday }}</b>{{ ['农历' + day.lunarDate, ...day.events].join(' · ') }}</span>
            <button :aria-label="`移除 ${day.key}`" @click="toggleDate(day.key)">移除</button>
          </div>
          <p v-if="!shortlist.length">选择日期后点击「加入对比」</p>
          <div class="copy-row">
            <span role="status">{{ copyStatus }}</span>
            <button :disabled="!shortlist.length" @click="copyDates">复制日期摘要</button>
          </div>
        </dialog>
      </div>
    </main>
    <footer class="app-footer"><span><i></i>离线可用 · 时光常伴</span><span title="宜忌来源：6tail/lunar-typescript 1.8.6 内置数据表，按月干支、日干支查询">民俗宜忌仅供参考 · 放假调休以官方通知为准</span></footer>
  </div>
</template>
