<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// ---- mock data ----
const weatherData = ref({
  temp: 22,
  status: 'sunny', // sunny | rainy | night | cloudy
  statusText: '晴',
  high: 26,
  low: 15,
  aqi: 42,
  sunrise: '06:12',
  sunset: '18:45',
  humidity: 45,
  wind: '东北风 3级',
  feelsLike: 21,
  hourly: [],
})

// generate 24h mock data
function generateHourly() {
  const now = new Date()
  const currentHour = now.getHours()
  const baseTemps = [15,14,13,13,12,12,13,14,16,18,21,23,25,26,27,27,26,25,23,21,19,17,16,15]
  const arr = []
  for (let i = 0; i < 24; i++) {
    const h = (currentHour + i) % 24
    arr.push({
      hour: `${String(h).padStart(2, '0')}:00`,
      temp: baseTemps[h] + Math.round(Math.random() * 3 - 1.5),
      isNow: i === 0,
    })
  }
  weatherData.value.hourly = arr
}
generateHourly()

// ---- reactive state ----
const now = ref(new Date())
let timer = null

onMounted(() => {
  timer = setInterval(() => {
    now.value = new Date()
    // auto-switch weather based on time (demo cycling)
    const h = now.value.getHours()
    if (h >= 6 && h < 12) weatherData.value.status = 'sunny'
    else if (h >= 12 && h < 17) weatherData.value.status = 'sunny'
    else if (h >= 17 && h < 19) weatherData.value.status = 'cloudy'
    else weatherData.value.status = 'night'
    weatherData.value.temp = weatherData.value.hourly.find(x => x.isNow)?.temp || 22
    generateHourly()
  }, 60000)
})

onUnmounted(() => clearInterval(timer))

// ---- weather type ----
const weatherType = computed(() => weatherData.value.status)

// ---- dynamic CSS vars ----
const bgStyle = computed(() => {
  const map = {
    sunny: {
      bg: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)',
      accent: '#fff',
      cardBg: 'rgba(255,255,255,0.2)',
      text: '#fff',
      textDim: 'rgba(255,255,255,0.7)',
      glow: 'rgba(255,255,255,0.3)',
    },
    night: {
      bg: 'linear-gradient(135deg, #0c0f1c 0%, #1a1f3a 50%, #2d1b69 100%)',
      accent: '#c4b5fd',
      cardBg: 'rgba(255,255,255,0.08)',
      text: '#e2e8f0',
      textDim: 'rgba(255,255,255,0.5)',
      glow: 'rgba(139, 92, 246, 0.2)',
    },
    rainy: {
      bg: 'linear-gradient(135deg, #3a4a5a 0%, #4a5d6e 50%, #5a6f7e 100%)',
      accent: '#9cd6ff',
      cardBg: 'rgba(255,255,255,0.1)',
      text: '#e8eef3',
      textDim: 'rgba(255,255,255,0.55)',
      glow: 'rgba(156, 214, 255, 0.2)',
    },
    cloudy: {
      bg: 'linear-gradient(135deg, #8e9eab 0%, #b8c6d4 50%, #eef2f3 100%)',
      accent: '#fff',
      cardBg: 'rgba(255,255,255,0.25)',
      text: '#2d3748',
      textDim: 'rgba(0,0,0,0.45)',
      glow: 'rgba(255,255,255,0.25)',
    },
  }
  return map[weatherType.value] || map.sunny
})

// ---- sunrise/sunset progress ----
const sunProgress = computed(() => {
  const [sh, sm] = weatherData.value.sunrise.split(':').map(Number)
  const [eh, em] = weatherData.value.sunset.split(':').map(Number)
  const sunriseMin = sh * 60 + sm
  const sunsetMin = eh * 60 + em
  const currentMin = now.value.getHours() * 60 + now.value.getMinutes()
  const total = sunsetMin - sunriseMin
  const elapsed = Math.max(0, Math.min(currentMin - sunriseMin, total))
  return total > 0 ? (elapsed / total) * 100 : 0
})

// ---- SVG path for temperature curve ----
const tempPath = computed(() => {
  const pts = weatherData.value.hourly
  if (!pts.length) return ''
  const maxT = Math.max(...pts.map(p => p.temp))
  const minT = Math.min(...pts.map(p => p.temp))
  const range = maxT - minT || 1
  const w = 600
  const h = 100
  const pad = 10
  return pts.map((p, i) => {
    const x = (i / (pts.length - 1)) * (w - pad * 2) + pad
    const y = h - pad - ((p.temp - minT) / range) * (h - pad * 2)
    return `${i === 0 ? 'M' : 'L'}${x.toFixed(1)},${y.toFixed(1)}`
  }).join(' ')
})

const tempArea = computed(() => {
  const line = tempPath.value
  if (!line) return ''
  return `${line} L600,100 L10,100 Z`
})

// ---- temp dots positioning ----
const tempDots = computed(() => {
  const pts = weatherData.value.hourly
  if (!pts.length) return []
  const maxT = Math.max(...pts.map(p => p.temp))
  const minT = Math.min(...pts.map(p => p.temp))
  const range = maxT - minT || 1
  const w = 600
  const h = 100
  const pad = 10
  return pts.map((p, i) => ({
    x: (i / (pts.length - 1)) * (w - pad * 2) + pad,
    y: h - pad - ((p.temp - minT) / range) * (h - pad * 2),
    temp: p.temp,
    isNow: p.isNow,
  }))
})

// ---- AQI ring ----
const aqiRingDash = computed(() => {
  const r = 45
  const circumference = 2 * Math.PI * r
  const ratio = Math.min(weatherData.value.aqi / 500, 1)
  const dash = circumference * ratio
  return `${dash} ${circumference - dash}`
})

const aqiLevel = computed(() => {
  const a = weatherData.value.aqi
  if (a <= 50) return { label: '优', color: '#4ade80' }
  if (a <= 100) return { label: '良', color: '#facc15' }
  if (a <= 150) return { label: '轻度', color: '#fb923c' }
  if (a <= 200) return { label: '中度', color: '#f87171' }
  return { label: '重度', color: '#ef4444' }
})

// ---- particles ----
const particles = computed(() => {
  const count = weatherType.value === 'rainy' ? 60 : weatherType.value === 'night' ? 40 : 20
  const arr = []
  for (let i = 0; i < count; i++) {
    arr.push({
      id: i,
      left: Math.random() * 100,
      delay: Math.random() * 5,
      duration: 2 + Math.random() * 4,
      size: 1 + Math.random() * (weatherType.value === 'rainy' ? 3 : 2),
      opacity: 0.3 + Math.random() * 0.5,
    })
  }
  return arr
})

// ---- weather icon ----
const weatherIcon = computed(() => {
  const map = {
    sunny: '☀️',
    night: '🌙',
    rainy: '🌧️',
    cloudy: '☁️',
  }
  return map[weatherType.value] || '☀️'
})

// ---- svg viewBox helpers ----
const hourLabels = computed(() => {
  const pts = weatherData.value.hourly
  return pts.filter((_, i) => i % 3 === 0)
})
</script>

<template>
  <div class="dashboard" :style="{
    background: bgStyle.bg,
    color: bgStyle.text,
    '--accent': bgStyle.accent,
    '--card-bg': bgStyle.cardBg,
    '--text-dim': bgStyle.textDim,
    '--glow': bgStyle.glow,
  }">

    <!-- animated background particles -->
    <div class="particles" v-if="weatherType === 'rainy' || weatherType === 'night' || weatherType === 'sunny'">
      <span
        v-for="p in particles"
        :key="p.id"
        class="particle"
        :class="weatherType"
        :style="{
          left: p.left + '%',
          animationDelay: p.delay + 's',
          animationDuration: p.duration + 's',
          width: p.size + 'px',
          height: (weatherType === 'rainy' ? p.size * 14 : p.size) + 'px',
          opacity: p.opacity,
        }"
      ></span>
    </div>

    <!-- main layout -->
    <div class="container">

      <!-- header: location & time -->
      <div class="header">
        <div class="location">📍 深圳 · 南山</div>
        <div class="time">{{ now.toLocaleTimeString('zh-CN', { hour12: false }) }}</div>
      </div>

      <!-- row 1: current temp + status -->
      <div class="row-top">
        <div class="temp-block">
          <div class="weather-icon">{{ weatherIcon }}</div>
          <div class="temp-value">{{ weatherData.temp }}°</div>
          <div class="temp-desc">{{ weatherData.statusText }} · 体感 {{ weatherData.feelsLike }}°</div>
          <div class="temp-range">
            <span>↑ {{ weatherData.high }}°</span>
            <span>↓ {{ weatherData.low }}°</span>
          </div>
        </div>

        <div class="meta-block">
          <div class="meta-item">
            <span class="meta-label">湿度</span>
            <span class="meta-value">{{ weatherData.humidity }}%</span>
          </div>
          <div class="meta-item">
            <span class="meta-label">风力</span>
            <span class="meta-value">{{ weatherData.wind }}</span>
          </div>
          <div class="meta-item">
            <span class="meta-label">日出</span>
            <span class="meta-value">{{ weatherData.sunrise }}</span>
          </div>
          <div class="meta-item">
            <span class="meta-label">日落</span>
            <span class="meta-value">{{ weatherData.sunset }}</span>
          </div>
        </div>
      </div>

      <!-- row 2: 24h temp curve -->
      <div class="card chart-card">
        <div class="card-title">24小时温度趋势</div>
        <div class="chart-wrap">
          <svg viewBox="0 0 600 100" class="temp-chart">
            <defs>
              <linearGradient id="tempGrad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="var(--accent)" stop-opacity="0.3" />
                <stop offset="100%" stop-color="var(--accent)" stop-opacity="0.02" />
              </linearGradient>
            </defs>
            <path :d="tempArea" fill="url(#tempGrad)" />
            <path :d="tempPath" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
            <circle
              v-for="(d, i) in tempDots"
              :key="i"
              :cx="d.x"
              :cy="d.y"
              :r="d.isNow ? 5 : 3"
              :fill="d.isNow ? 'var(--accent)' : 'transparent'"
              :stroke="d.isNow ? '#fff' : 'var(--accent)'"
              :stroke-width="d.isNow ? 2 : 1.5"
            />
          </svg>
          <div class="hour-labels">
            <span
              v-for="(h, i) in hourLabels"
              :key="i"
              :style="{ left: ((i * 3) / 23) * 100 + '%' }"
            >
              {{ h.hour }}
            </span>
          </div>
        </div>
      </div>

      <!-- row 3: AQI ring + sunrise/sunset progress -->
      <div class="row-bottom">
        <!-- AQI ring -->
        <div class="card aqi-card">
          <div class="card-title">空气质量</div>
          <div class="aqi-ring-wrap">
            <svg viewBox="0 0 120 120" class="aqi-svg">
              <circle cx="60" cy="60" r="45" fill="none" stroke="rgba(255,255,255,0.1)" stroke-width="8" />
              <circle
                cx="60" cy="60" r="45"
                fill="none"
                :stroke="aqiLevel.color"
                stroke-width="8"
                stroke-linecap="round"
                :stroke-dasharray="aqiRingDash"
                transform="rotate(-90 60 60)"
                class="aqi-ring"
              />
              <text x="60" y="56" text-anchor="middle" :fill="aqiLevel.color" font-size="22" font-weight="700">{{ weatherData.aqi }}</text>
              <text x="60" y="74" text-anchor="middle" :fill="aqiLevel.color" font-size="12" font-weight="500">AQI {{ aqiLevel.label }}</text>
            </svg>
          </div>
        </div>

        <!-- sunrise / sunset progress -->
        <div class="card sun-card">
          <div class="card-title">日出日落</div>
          <div class="sun-progress-wrap">
            <div class="sun-track">
              <div class="sun-track-bg">
                <div
                  class="sun-track-fill"
                  :style="{ width: sunProgress + '%' }"
                ></div>
                <div
                  class="sun-dot"
                  :style="{ left: sunProgress + '%' }"
                >
                  <span class="sun-icon">{{ sunProgress > 50 ? '🌙' : '☀️' }}</span>
                </div>
              </div>
              <div class="sun-labels">
                <span>{{ weatherData.sunrise }}</span>
                <span>{{ weatherData.sunset }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
.dashboard {
  width: 100%;
  min-height: 100vh;
  position: relative;
  overflow: hidden;
  transition: background 1.5s ease, color 1.5s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* ---- particles ---- */
.particles {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}
.particle {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.4);
  animation: fall linear infinite;
}
.particle.rainy {
  width: 2px;
  background: rgba(180, 210, 255, 0.5);
  animation-name: rainFall;
}
.particle.night {
  background: rgba(255, 255, 255, 0.6);
  animation-name: twinkle;
}
.particle.sunny {
  background: rgba(255, 255, 255, 0.35);
  border-radius: 50%;
  animation-name: floatUp;
}

@keyframes rainFall {
  0% { transform: translateY(-20px); opacity: 0; }
  10% { opacity: 1; }
  100% { transform: translateY(105vh); opacity: 0; }
}
@keyframes twinkle {
  0%, 100% { opacity: 0; transform: scale(0.5); }
  50% { opacity: 1; transform: scale(1); }
}
@keyframes floatUp {
  0% { transform: translateY(0) scale(1); opacity: 0.5; }
  50% { opacity: 0.8; }
  100% { transform: translateY(-100vh) scale(0.3); opacity: 0; }
}

/* ---- container ---- */
.container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 640px;
  padding: 24px 20px 40px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* ---- header ---- */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 4px;
}
.location {
  font-size: 16px;
  opacity: 0.85;
  font-weight: 500;
}
.time {
  font-size: 28px;
  font-weight: 300;
  letter-spacing: 1px;
  font-variant-numeric: tabular-nums;
}

/* ---- row top ---- */
.row-top {
  display: flex;
  gap: 16px;
  align-items: stretch;
}
.temp-block {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 16px;
  border-radius: 20px;
  background: var(--card-bg);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.12);
}
.weather-icon {
  font-size: 48px;
  line-height: 1;
}
.temp-value {
  font-size: 64px;
  font-weight: 200;
  line-height: 1.1;
  letter-spacing: -2px;
}
.temp-desc {
  font-size: 14px;
  opacity: 0.7;
  margin-top: 4px;
}
.temp-range {
  display: flex;
  gap: 16px;
  margin-top: 8px;
  font-size: 14px;
  font-weight: 500;
  opacity: 0.8;
}

.meta-block {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 10px;
}
.meta-item {
  background: var(--card-bg);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 14px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 10px 8px;
}
.meta-label {
  font-size: 12px;
  opacity: 0.6;
  margin-bottom: 2px;
}
.meta-value {
  font-size: 15px;
  font-weight: 600;
}

/* ---- cards ---- */
.card {
  border-radius: 20px;
  background: var(--card-bg);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  padding: 20px;
}
.card-title {
  font-size: 14px;
  font-weight: 500;
  opacity: 0.7;
  margin-bottom: 16px;
}

/* ---- chart ---- */
.chart-card {
  padding-bottom: 12px;
}
.chart-wrap {
  position: relative;
}
.temp-chart {
  width: 100%;
  height: auto;
}
.hour-labels {
  position: relative;
  height: 20px;
  margin-top: 4px;
}
.hour-labels span {
  position: absolute;
  transform: translateX(-50%);
  font-size: 11px;
  opacity: 0.5;
}

/* ---- row bottom ---- */
.row-bottom {
  display: flex;
  gap: 16px;
}
.aqi-card,
.sun-card {
  flex: 1;
}

/* ---- AQI ring ---- */
.aqi-ring-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
}
.aqi-svg {
  width: 120px;
  height: 120px;
}
.aqi-ring {
  transition: stroke-dasharray 1s ease;
}

/* ---- sun progress ---- */
.sun-progress-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
}
.sun-track {
  width: 100%;
}
.sun-track-bg {
  position: relative;
  height: 6px;
  background: rgba(255, 255, 255, 0.12);
  border-radius: 3px;
  margin: 12px 0 8px;
}
.sun-track-fill {
  height: 100%;
  border-radius: 3px;
  background: linear-gradient(90deg, #fb923c, #facc15, #fb923c);
  transition: width 1s ease;
}
.sun-dot {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
  transition: left 1s ease;
}
.sun-icon {
  font-size: 22px;
  line-height: 1;
  display: block;
  filter: drop-shadow(0 0 4px var(--glow));
}
.sun-labels {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  font-weight: 500;
  opacity: 0.7;
}

/* ---- responsive ---- */
@media (max-width: 480px) {
  .container {
    padding: 16px 12px 30px;
    gap: 12px;
  }
  .row-top {
    flex-direction: column;
    gap: 12px;
  }
  .temp-value {
    font-size: 52px;
  }
  .row-bottom {
    flex-direction: column;
    gap: 12px;
  }
}
</style>
