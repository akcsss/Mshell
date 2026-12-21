<template>
  <div
    ref="screen"
    class="lock-screen"
    :data-appearance="currentAppearance"
    role="dialog"
    aria-modal="true"
    aria-labelledby="lock-title"
    @keydown.tab="containFocus"
  >
    <div class="lock-backdrop" aria-hidden="true">
      <span class="lock-glow lock-glow-a"></span>
      <span class="lock-glow lock-glow-b"></span>
      <span class="lock-glow lock-glow-c"></span>
    </div>

    <header class="lock-header">
      <div class="lock-brand">
        <span class="lock-wordmark">MShell</span><span class="lock-product">SSH Client</span>
      </div>
      <span class="lock-status"
        ><el-icon><Lock /></el-icon>会话已锁定</span
      >
    </header>

    <main class="lock-main">
      <section class="lock-content">
        <div class="lock-clock">
          <p v-if="currentAppearance === 'terminal'" class="lock-prompt" aria-hidden="true">
            $ mshell --locked<span class="lock-caret"></span>
          </p>
          <time class="lock-time" :datetime="now.toISOString()">{{ clockTime }}</time>
          <p class="lock-date">{{ clockDate }}</p>
        </div>

        <div class="lock-card">
          <div class="lock-identity">
            <div class="lock-emblem">
              <img :src="logo" alt="" width="44" height="44" draggable="false" />
              <span class="lock-emblem-badge" aria-hidden="true"
                ><el-icon><Lock /></el-icon
              ></span>
            </div>
            <div>
              <h1 id="lock-title">解锁 MShell</h1>
              <p>继续你的工作会话</p>
            </div>
          </div>

          <form class="unlock-form" :aria-busy="unlocking" @submit.prevent="handleUnlock">
            <label for="unlock-password">解锁密码</label>
            <div
              class="password-field"
              :class="{ 'has-error': errorMessage, 'is-disabled': isLocked || unlocking }"
            >
              <el-icon class="password-key" aria-hidden="true"><Key /></el-icon>
              <input
                id="unlock-password"
                ref="passwordInput"
                v-model="password"
                :type="showPassword ? 'text' : 'password'"
                name="password"
                placeholder="输入密码"
                autocomplete="current-password"
                :disabled="isLocked || unlocking"
                :aria-invalid="Boolean(errorMessage)"
                aria-describedby="unlock-feedback"
                @input="errorMessage = ''"
                @keydown="updateCapsLock"
                @keyup="updateCapsLock"
                @keydown.enter="preventCompositionSubmit"
                @blur="capsLock = false"
              />
              <button
                type="button"
                class="password-visibility"
                :aria-label="showPassword ? '隐藏密码' : '显示密码'"
                :title="showPassword ? '隐藏密码' : '显示密码'"
                :aria-pressed="showPassword"
                :disabled="isLocked || unlocking"
                @pointerdown.prevent
                @click="showPassword = !showPassword"
              >
                <el-icon><Hide v-if="showPassword" /><View v-else /></el-icon>
              </button>
            </div>

            <div id="unlock-feedback" class="unlock-feedback" aria-live="polite" aria-atomic="true">
              <p v-if="isLocked" class="feedback-warning">
                <el-icon aria-hidden="true"><Timer /></el-icon
                ><span>尝试次数过多，{{ lockoutRemaining }} 秒后重试</span>
              </p>
              <p v-else-if="errorMessage" class="feedback-error">
                <el-icon aria-hidden="true"><Warning /></el-icon><span>{{ errorMessage }}</span>
              </p>
              <p v-else-if="capsLock" class="feedback-warning">
                <el-icon aria-hidden="true"><Warning /></el-icon><span>大写锁定已开启</span>
              </p>
            </div>

            <button
              class="unlock-button"
              type="submit"
              :disabled="isLocked || unlocking || !password"
            >
              <el-icon v-if="unlocking" class="unlock-spinner" aria-hidden="true"
                ><Loading
              /></el-icon>
              <span>{{ unlocking ? '正在验证' : isLocked ? '暂时无法解锁' : '解锁会话' }}</span>
              <el-icon v-if="!unlocking && !isLocked" aria-hidden="true"><Right /></el-icon>
            </button>
          </form>
        </div>

        <div class="lock-detail">
          <span
            ><el-icon aria-hidden="true"><Clock /></el-icon><span>锁定于</span>
            <time :datetime="lockedAt.toISOString()">{{ lockTime }}</time></span
          >
          <span class="lock-sessions" :class="{ 'is-live': openSessions > 0 }"
            ><i aria-hidden="true"></i
            >{{ openSessions > 0 ? t('lockScreen.sessionsOpen', { count: openSessions }) : t('lockScreen.noSessions') }}</span
          >
        </div>
      </section>
    </main>

    <footer class="lock-footer">
      <span
        ><el-icon aria-hidden="true"><Monitor /></el-icon>本地会话保护</span
      ><span>MShell</span>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue'
import {
  Clock,
  Hide,
  Key,
  Loading,
  Lock,
  Monitor,
  Right,
  Timer,
  View,
  Warning
} from '@element-plus/icons-vue'
import { useI18n } from 'vue-i18n'
import logo from '../../assets/logo.png'
import { currentAppearance } from '@/utils/app-appearance'

withDefaults(defineProps<{ openSessions?: number }>(), { openSessions: 0 })
const emit = defineEmits<{ unlock: [] }>()
const { t, locale } = useI18n()
const now = ref(new Date())
const clockTime = computed(() =>
  new Intl.DateTimeFormat(locale.value, { hour: '2-digit', minute: '2-digit', hour12: false }).format(now.value)
)
const clockDate = computed(() =>
  new Intl.DateTimeFormat(locale.value, { month: 'long', day: 'numeric', weekday: 'long' }).format(now.value)
)
let clockTimer: ReturnType<typeof setInterval> | undefined
const screen = ref<HTMLElement>()
const passwordInput = ref<HTMLInputElement>()
const password = ref('')
const showPassword = ref(false)
const capsLock = ref(false)
const unlocking = ref(false)
const errorMessage = ref('')
const lockedAt = new Date()
const lockTime = new Intl.DateTimeFormat('zh-CN', {
  month: '2-digit',
  day: '2-digit',
  hour: '2-digit',
  minute: '2-digit',
  hour12: false
}).format(lockedAt)
const lockoutRemaining = ref(0)
const isLocked = computed(() => lockoutRemaining.value > 0)
let lockoutTimer: ReturnType<typeof setInterval> | undefined
let disposed = false

async function focusPassword() {
  await nextTick()
  if (!disposed && !isLocked.value) passwordInput.value?.focus()
}

function startLockout(seconds: number) {
  if (lockoutTimer) clearInterval(lockoutTimer)
  const deadline = Date.now() + seconds * 1000
  lockoutRemaining.value = seconds
  lockoutTimer = setInterval(() => {
    lockoutRemaining.value = Math.max(0, Math.ceil((deadline - Date.now()) / 1000))
    if (!isLocked.value) {
      clearInterval(lockoutTimer)
      lockoutTimer = undefined
      errorMessage.value = ''
      void focusPassword()
    }
  }, 1000)
}

onMounted(async () => {
  clockTimer = setInterval(() => (now.value = new Date()), 1000)
  void focusPassword()
  try {
    const result = await window.electronAPI?.sessionLock?.getStatus?.()
    if (!disposed && result?.success && result.data?.isLockedOut) {
      startLockout(Math.max(1, result.data.lockoutRemainingMinutes || 1) * 60)
    }
  } catch {
    // Authentication and attempt limits remain enforced by the main process.
  }
})

onUnmounted(() => {
  disposed = true
  password.value = ''
  if (lockoutTimer) clearInterval(lockoutTimer)
  if (clockTimer) clearInterval(clockTimer)
})

function updateCapsLock(event: KeyboardEvent) {
  capsLock.value = event.getModifierState?.('CapsLock') || false
}

function preventCompositionSubmit(event: KeyboardEvent) {
  if (event.isComposing || event.keyCode === 229) event.preventDefault()
}

function containFocus(event: KeyboardEvent) {
  const controls = screen.value?.querySelectorAll<HTMLElement>(
    'input:not(:disabled), button:not(:disabled)'
  )
  if (!controls?.length) {
    event.preventDefault()
    return
  }
  const first = controls[0]
  const last = controls[controls.length - 1]
  if (event.shiftKey && document.activeElement === first) {
    event.preventDefault()
    last.focus()
  } else if (!event.shiftKey && document.activeElement === last) {
    event.preventDefault()
    first.focus()
  }
}

async function handleUnlock() {
  if (!password.value || unlocking.value || isLocked.value) return
  errorMessage.value = ''
  unlocking.value = true
  try {
    const unlock = window.electronAPI?.sessionLock?.unlock
    if (!unlock) throw new Error('解锁服务暂不可用，请重新打开 MShell')
    const result = await unlock(password.value)
    if (disposed) return
    if (result.success) {
      password.value = ''
      emit('unlock')
      return
    }
    const message = result.error || ''
    if (/locked out|try again in/i.test(message)) {
      const minutes = Number(message.match(/(\d+)\s*minute/i)?.[1] || 1)
      startLockout(Math.max(1, minutes) * 60)
    } else {
      const attempts = message.match(/(\d+)\s*attempts?\s*remaining/i)
      errorMessage.value = attempts
        ? `密码不正确，还可尝试 ${attempts[1]} 次`
        : /invalid password|password required/i.test(message) || !message
          ? '密码不正确，请重新输入'
          : message
    }
  } catch (error) {
    if (!disposed) errorMessage.value = error instanceof Error ? error.message : '验证失败，请重试'
  } finally {
    password.value = ''
    showPassword.value = false
    unlocking.value = false
    if (!disposed) void focusPassword()
  }
}
</script>

<style scoped>
.lock-screen {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: grid;
  grid-template-rows: auto minmax(min-content, 1fr) auto;
  overflow-x: hidden;
  overflow-y: auto;
  background: var(--bg-main);
  color: var(--text-primary);
  letter-spacing: 0;
}

/* ---------- 背景氛围层（按外观切换） ---------- */
.lock-backdrop {
  position: fixed;
  inset: 0;
  z-index: 0;
  overflow: hidden;
  pointer-events: none;
}
.lock-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.32;
}
.lock-glow-a {
  top: -180px;
  left: -140px;
  width: 560px;
  height: 560px;
  background: var(--primary-color);
}
.lock-glow-b {
  right: -160px;
  bottom: -200px;
  width: 520px;
  height: 520px;
  background: #8b5cf6;
}
.lock-glow-c {
  top: 38%;
  left: 58%;
  width: 320px;
  height: 320px;
  background: #22d3ee;
  opacity: 0.16;
}
:root.dark .lock-glow {
  opacity: 0.22;
}
:root.dark .lock-glow-c {
  opacity: 0.12;
}
.lock-header,
.lock-main,
.lock-footer {
  position: relative;
  z-index: 1;
}

/* ---------- 头部与底部 ---------- */
.lock-header,
.lock-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  margin: 0 40px;
}
.lock-header {
  min-height: 72px;
  border-bottom: 1px solid color-mix(in srgb, var(--border-color) 70%, transparent);
}
.lock-brand {
  display: flex;
  align-items: baseline;
  gap: 12px;
}
.lock-wordmark {
  font-size: 20px;
  font-weight: 650;
}
.lock-product {
  font-size: 12px;
  color: var(--text-secondary);
}
.lock-status,
.lock-footer span {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: var(--text-secondary);
}
.lock-status .el-icon {
  color: var(--primary-color);
  font-size: 15px;
}
.lock-footer {
  min-height: 52px;
  border-top: 1px solid color-mix(in srgb, var(--border-color) 70%, transparent);
}

/* ---------- 时钟 ---------- */
.lock-main {
  display: grid;
  place-items: center;
  padding: 40px 24px 56px;
}
.lock-content {
  width: 100%;
  max-width: 400px;
}
.lock-clock {
  margin-bottom: 32px;
  text-align: center;
}
.lock-prompt {
  margin: 0 0 6px;
  color: var(--primary-color);
  font-family: var(--font-mono);
  font-size: 13px;
}
.lock-caret {
  display: inline-block;
  width: 0.6em;
  height: 1.1em;
  margin-left: 4px;
  vertical-align: -0.2em;
  background: currentColor;
  animation: lock-blink 1.1s steps(1) infinite;
}
.lock-time {
  display: block;
  font-size: clamp(56px, 9vw, 84px);
  font-weight: 300;
  line-height: 1.05;
  letter-spacing: -0.02em;
  font-variant-numeric: tabular-nums;
}
.lock-date {
  margin: 10px 0 0;
  color: var(--text-secondary);
  font-size: 15px;
}

/* ---------- 解锁卡片 ---------- */
.lock-card {
  padding: 24px;
  background: color-mix(in srgb, var(--bg-secondary) 80%, transparent);
  border: 1px solid color-mix(in srgb, var(--border-color) 85%, transparent);
  border-radius: min(var(--radius-xl), 16px);
  box-shadow: 0 24px 60px -28px rgba(15, 23, 42, 0.35);
  backdrop-filter: blur(18px) saturate(1.2);
}
.lock-identity {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 22px;
}
.lock-emblem {
  position: relative;
  flex: 0 0 44px;
  width: 44px;
  height: 44px;
}
.lock-emblem img {
  display: block;
  border-radius: 10px;
  object-fit: cover;
}
.lock-emblem-badge {
  position: absolute;
  right: -6px;
  bottom: -4px;
  width: 20px;
  height: 20px;
  display: grid;
  place-items: center;
  border: 2px solid var(--bg-secondary);
  border-radius: 50%;
  background: var(--primary-color);
  color: var(--text-inverse);
  font-size: 10px;
}
.lock-identity h1 {
  margin: 0 0 2px;
  font-size: 18px;
  line-height: 1.35;
  font-weight: 600;
}
.lock-identity p {
  margin: 0;
  color: var(--text-secondary);
  font-size: 13px;
}
.unlock-form label {
  display: block;
  margin-bottom: 8px;
  font-size: 13px;
  font-weight: 500;
}
.password-field {
  display: flex;
  align-items: center;
  gap: 10px;
  height: 46px;
  padding: 0 6px 0 14px;
  background: var(--bg-main);
  border: 1px solid var(--border-color);
  border-radius: min(var(--radius-md), 8px);
  transition:
    border-color 150ms ease,
    box-shadow 150ms ease;
}
.password-field:focus-within {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(var(--primary-color-rgb), 0.14);
}
.password-field.has-error {
  border-color: var(--error-color);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--error-color) 10%, transparent);
}
.password-field.is-disabled {
  opacity: 0.6;
}
.password-key {
  flex: 0 0 16px;
  font-size: 16px;
  color: var(--text-secondary);
}
.password-field input {
  width: 100%;
  min-width: 0;
  height: 100%;
  padding: 0;
  outline: none;
  border: 0;
  background: transparent;
  color: var(--text-primary);
  caret-color: var(--primary-color);
  font-family: inherit;
  font-size: 14px;
  letter-spacing: 0;
}
.password-field input::placeholder {
  color: var(--text-tertiary);
}
.password-field input::-ms-reveal,
.password-field input::-ms-clear {
  display: none;
}
.password-field input:disabled {
  cursor: not-allowed;
}
.password-visibility {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  flex: 0 0 36px;
  padding: 0;
  border: 0;
  border-radius: 4px;
  background: transparent;
  color: var(--text-secondary);
  font-size: 17px;
  cursor: pointer;
}
.password-visibility:focus-visible {
  outline: 2px solid var(--primary-color);
  outline-offset: -2px;
}
.unlock-feedback {
  min-height: 40px;
  padding: 9px 0;
  font-size: 12px;
  line-height: 20px;
}
.unlock-feedback p {
  display: flex;
  align-items: flex-start;
  gap: 7px;
  margin: 0;
  overflow-wrap: anywhere;
}
.unlock-feedback .el-icon {
  flex-shrink: 0;
  margin-top: 3px;
  font-size: 14px;
}
.feedback-error {
  color: var(--error-color);
}
.feedback-warning {
  color: var(--warning-color);
}
.unlock-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  width: 100%;
  height: 44px;
  padding: 0 16px;
  border: 1px solid transparent;
  border-radius: min(var(--radius-md), 8px);
  background: var(--primary-color);
  color: var(--text-inverse);
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition:
    background-color 150ms ease,
    opacity 150ms ease,
    transform 120ms ease;
}
.unlock-button .el-icon {
  font-size: 17px;
}
.unlock-button:active:not(:disabled) {
  transform: scale(0.985);
}
.unlock-button:focus-visible {
  outline: 2px solid var(--primary-color);
  outline-offset: 3px;
}
/* 未输入密码时保持主色但减弱，避免整块发灰 */
.unlock-button:disabled {
  cursor: not-allowed;
  opacity: 0.42;
}
.unlock-spinner {
  animation: unlock-spin 750ms linear infinite;
}

/* ---------- 底部状态 ---------- */
.lock-detail {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 8px 20px;
  margin-top: 20px;
  font-size: 12px;
  color: var(--text-secondary);
}
.lock-detail > span {
  display: inline-flex;
  align-items: center;
  gap: 7px;
}
.lock-detail time {
  font-variant-numeric: tabular-nums;
}
.lock-sessions i {
  position: relative;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--text-tertiary);
}
.lock-sessions.is-live i {
  background: var(--success-color);
}
.lock-sessions.is-live i::after {
  content: '';
  position: absolute;
  inset: -3px;
  border-radius: 50%;
  border: 1px solid var(--success-color);
  animation: lock-pulse 2.4s ease-out infinite;
}

/* ---------- 极光：流动的极光带 ---------- */
:root.app-appearance-aurora .lock-glow {
  border-radius: 50%;
  filter: blur(70px);
}
:root.app-appearance-aurora .lock-glow-a {
  top: 6%;
  left: -20%;
  width: 140%;
  height: 260px;
  background: linear-gradient(90deg, #22d3ee, #34d399 40%, #a78bfa 75%, transparent);
  opacity: 0.4;
  transform: rotate(-8deg);
  animation: lock-aurora 18s ease-in-out infinite alternate;
}
:root.app-appearance-aurora .lock-glow-b {
  top: 30%;
  right: -25%;
  bottom: auto;
  width: 130%;
  height: 220px;
  background: linear-gradient(90deg, transparent, #a78bfa 30%, #f472b6 60%, #22d3ee);
  opacity: 0.3;
  transform: rotate(7deg);
  animation: lock-aurora 24s ease-in-out infinite alternate-reverse;
}
:root.app-appearance-aurora .lock-glow-c {
  top: auto;
  bottom: -160px;
  left: 20%;
  width: 60%;
  height: 260px;
  background: #34d399;
  opacity: 0.14;
}
:root.light-theme.app-appearance-aurora .lock-glow-a {
  opacity: 0.28;
}
:root.light-theme.app-appearance-aurora .lock-glow-b {
  opacity: 0.2;
}

/* ---------- 星舰：星点网格与轨道环 ---------- */
:root.app-appearance-orbit .lock-backdrop {
  background:
    radial-gradient(circle, color-mix(in srgb, var(--text-primary) 38%, transparent) 1px, transparent 1.6px) 0 0 / 32px 32px,
    radial-gradient(circle, color-mix(in srgb, var(--primary-color) 45%, transparent) 1px, transparent 1.6px) 16px 11px / 76px 76px;
  mask-image: radial-gradient(ellipse at 50% 45%, #000 20%, transparent 75%);
}
:root.app-appearance-orbit .lock-glow {
  filter: none;
  background: transparent;
}
:root.app-appearance-orbit .lock-glow-a,
:root.app-appearance-orbit .lock-glow-b {
  top: 50%;
  left: 50%;
  right: auto;
  bottom: auto;
  border: 1px solid rgba(var(--primary-color-rgb), 0.32);
  opacity: 1;
  transform: translate(-50%, -50%) rotateX(68deg);
}
:root.app-appearance-orbit .lock-glow-a {
  width: 900px;
  height: 900px;
}
:root.app-appearance-orbit .lock-glow-b {
  width: 620px;
  height: 620px;
  border-style: dashed;
  border-color: rgba(var(--primary-color-rgb), 0.22);
}
:root.app-appearance-orbit .lock-glow-c {
  top: 50%;
  left: 50%;
  width: 360px;
  height: 360px;
  background: var(--primary-color);
  filter: blur(110px);
  opacity: 0.16;
  transform: translate(-50%, -60%);
}
:root.app-appearance-orbit .lock-time {
  font-family: var(--font-mono);
  font-weight: 400;
  letter-spacing: 0.04em;
}

/* ---------- 简洁：终端扫描线 ---------- */
:root.app-appearance-terminal .lock-backdrop {
  background: repeating-linear-gradient(
    0deg,
    color-mix(in srgb, var(--text-primary) 4%, transparent) 0 1px,
    transparent 1px 4px
  );
}
:root.app-appearance-terminal .lock-glow {
  display: none;
}
:root.app-appearance-terminal .lock-time {
  font-family: var(--font-mono);
  font-weight: 500;
  letter-spacing: 0;
}
:root.app-appearance-terminal .lock-card {
  backdrop-filter: none;
  box-shadow: none;
}

/* ---------- 复古：像素点阵与硬阴影 ---------- */
:root.app-appearance-minimal .lock-backdrop {
  background: radial-gradient(circle, color-mix(in srgb, var(--text-primary) 14%, transparent) 1px, transparent 1.4px) 0 0 / 10px 10px;
}
:root.app-appearance-minimal .lock-glow {
  display: none;
}
:root.app-appearance-minimal .lock-card {
  border: 2px solid var(--text-primary);
  border-radius: 0;
  background: var(--bg-secondary);
  backdrop-filter: none;
  box-shadow: 6px 6px 0 color-mix(in srgb, var(--text-primary) 85%, transparent);
}
:root.app-appearance-minimal .lock-time {
  font-family: var(--font-mono);
  font-weight: 700;
  letter-spacing: 0.02em;
}
:root.app-appearance-minimal .lock-emblem img,
:root.app-appearance-minimal .password-field,
:root.app-appearance-minimal .unlock-button {
  border-radius: 0;
}

/* ---------- 纯粹：只留时钟与输入 ---------- */
:root.app-appearance-zen .lock-backdrop {
  display: none;
}
:root.app-appearance-zen .lock-card {
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
  backdrop-filter: none;
}
:root.app-appearance-zen .lock-time {
  font-weight: 200;
}
:root.app-appearance-zen .lock-identity {
  display: none;
}

@keyframes unlock-spin {
  to {
    transform: rotate(360deg);
  }
}
@keyframes lock-blink {
  50% {
    opacity: 0;
  }
}
@keyframes lock-pulse {
  from {
    opacity: 0.8;
    transform: scale(0.6);
  }
  to {
    opacity: 0;
    transform: scale(1.8);
  }
}
@keyframes lock-aurora {
  from {
    translate: -6% 0;
  }
  to {
    translate: 6% 4%;
  }
}

@media (hover: hover) {
  .password-visibility:hover:not(:disabled) {
    color: var(--text-primary);
    background: var(--bg-hover);
  }
  .unlock-button:hover:not(:disabled) {
    background: var(--primary-hover);
  }
}
@media (max-width: 540px) {
  .lock-header,
  .lock-footer {
    margin: 0 24px;
  }
  .lock-header {
    min-height: 60px;
  }
  .lock-product {
    display: none;
  }
  .lock-main {
    padding: 28px 20px;
  }
  .lock-card {
    padding: 20px;
  }
}
@media (max-height: 640px) {
  .lock-header {
    min-height: 52px;
  }
  .lock-main {
    padding-top: 20px;
    padding-bottom: 20px;
  }
  .lock-clock {
    margin-bottom: 18px;
  }
  .lock-time {
    font-size: 48px;
  }
  .lock-date {
    margin-top: 4px;
    font-size: 13px;
  }
}
@media (prefers-reduced-motion: reduce) {
  .lock-screen *,
  .lock-screen *::before,
  .lock-screen *::after {
    animation: none !important;
    transition: none;
  }
  .unlock-button:active:not(:disabled) {
    transform: none;
  }
}
</style>
