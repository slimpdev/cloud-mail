<template>
  <div class="content-box" ref="contentBox">
    <div v-if="uiStore.dark" class="message-theme-toolbar">
      <button type="button" class="message-theme-toggle" :aria-pressed="showOriginal" @click="showOriginal = !showOriginal">
        {{ themeToggleLabel }}
      </button>
    </div>
    <div ref="container" class="content-html"></div>
  </div>
</template>

<script setup>
import { computed, ref, onMounted, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { useUiStore } from '@/store/ui.js'
import { sanitizeEmailHtml } from '@/utils/email-html.js'

const BLOCKED_TAGS = new Set(['SCRIPT', 'IFRAME', 'OBJECT', 'EMBED', 'LINK', 'META', 'BASE', 'FRAME'])

const HOST_CSS = `
  :host {
    all: initial;
    width: 100%;
    height: 100%;
    font-family: Inter, 'Helvetica Neue', Helvetica, 'PingFang SC',
                'Hiragino Sans GB', 'Microsoft YaHei', '微软雅黑', Arial, sans-serif;
    font-size: 14px;
    line-height: 1.5;
    color: #13181D;
    word-break: break-word;
  }

  h1, h2, h3, h4 {
    font-size: 18px;
    font-weight: 700;
  }

  p {
    margin: 0;
  }

  a {
    text-decoration: none;
    color: #0E70DF;
  }

  .shadow-content {
    background: #FFFFFF;
    width: fit-content;
    height: fit-content;
    min-width: 100%;
  }

  img:not(table img) {
    max-width: 100%;
    height: auto !important;
  }
`

const props = defineProps({
  html: {
    type: String,
    required: true
  }
})

const uiStore = useUiStore()
const { locale } = useI18n()
const showOriginal = ref(false)
const themeToggleLabel = computed(() => {
  if (locale.value.startsWith('zh')) return showOriginal.value ? '适配深色模式' : '原始邮件样式'
  if (locale.value.startsWith('ru')) return showOriginal.value ? 'Тёмное оформление' : 'Оригинальное оформление'
  return showOriginal.value ? 'Use dark appearance' : 'Original appearance'
})

// Adapt the sanitized, rendered DOM only; never modify the saved message.
const MEDIA = 'img,picture,svg,video,canvas,object,embed'
const NON_CONTENT = 'style,script,link,meta,head,title'

function parseColor(value) {
  const match = /^rgba?\(\s*([\d.]+)\s*,\s*([\d.]+)\s*,\s*([\d.]+)(?:\s*,\s*([\d.]+))?\s*\)$/i.exec(value)
  if (!match) return null
  return [Number(match[1]), Number(match[2]), Number(match[3]), match[4] === undefined ? 1 : Number(match[4])]
}

function composite(fg, bg) {
  return fg.slice(0, 3).map((v, i) => v * fg[3] + bg[i] * (1 - fg[3]))
}

function luminance(rgb) {
  const linear = rgb.slice(0, 3).map(value => {
    const v = value / 255
    return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4
  })
  return linear[0] * 0.2126 + linear[1] * 0.7152 + linear[2] * 0.0722
}

function contrast(fg, bg) {
  const a = luminance(fg)
  const b = luminance(bg)
  return (Math.max(a, b) + 0.05) / (Math.min(a, b) + 0.05)
}

function neutralLight(rgb) {
  const channels = rgb.slice(0, 3)
  return rgb[3] > 0 && Math.min(...channels) >= 160 && Math.max(...channels) - Math.min(...channels) <= 42
}

function cssColor(rgb) {
  return 'rgba(' + rgb.slice(0, 3).map(Math.round).join(', ') + ', ' + rgb[3] + ')'
}

function readableText(color, background) {
  const channels = color.slice(0, 3)
  if (color[3] > 0.85 && Math.max(...channels) < 120 && Math.max(...channels) - Math.min(...channels) <= 32) {
    return [224, 224, 224, 1]
  }
  if (contrast(composite(color, background), background) >= 4.5) return color
  // Preserve the hue of links and accents while improving their contrast.
  for (let step = 1; step <= 20; step++) {
    const result = [...channels.map(v => v + (255 - v) * step / 20), 1]
    if (contrast(result, background) >= 4.5) return result
  }
  return color
}

function adaptDarkAppearance(content) {
  const themeColor = getComputedStyle(document.documentElement).getPropertyValue('--el-bg-color').trim()
  const hex = /^#([0-9a-f]{6})$/i.exec(themeColor)
  const backdrop = parseColor(themeColor) || (hex
    ? [0, 2, 4].map(i => parseInt(hex[1].slice(i, i + 2), 16)).concat(1)
    : [20, 20, 20, 1])
  const base = luminance(backdrop) < 0.18 ? backdrop.slice(0, 3) : [20, 20, 20]
  const elements = [content, ...content.querySelectorAll('*')]
  const context = new Map()
  const changes = []
  // Snapshot computed styles before writing, so inherited colors remain predictable.
  for (const element of elements) {
    if (element.matches(NON_CONTENT) || element.closest(MEDIA)) continue
    const style = getComputedStyle(element)
    const parent = context.get(element.parentElement) || { background: base, adapted: false, image: false }
    const originalBackground = parseColor(style.backgroundColor)
    const image = style.backgroundImage !== 'none' || (parent.image && (!originalBackground || originalBackground[3] < 1))
    let background = originalBackground
    let adapted = parent.adapted
    if (!image && element === content && originalBackground && originalBackground[3] === 0) {
      background = [...base, 1]
      changes.push([element, 'background-color', cssColor(background)])
      adapted = true
    } else if (originalBackground && originalBackground[3] > 0) {
      if (!image && neutralLight(originalBackground)) {
        const mean = originalBackground.slice(0, 3).reduce((a, b) => a + b, 0) / 3
        background = [...base.map(v => Math.round(v + (255 - mean) * 0.22)), originalBackground[3]]
        changes.push([element, 'background-color', cssColor(background)])
        adapted = true
      } else if (originalBackground[3] >= 0.99) {
        adapted = false
      }
    }
    const effective = background ? composite(background, parent.background) : parent.background
    context.set(element, { background: effective, adapted, image })
    const color = parseColor(style.color)
    if (!color || color[3] === 0) continue
    if (!adapted || image || luminance(effective) > 0.18) {
      // Preserve the original foreground of branded panels and image backgrounds
      // when the surrounding content has changed.
      if (parent.adapted) changes.push([element, 'color', cssColor(color)])
      continue
    }
    changes.push([element, 'color', cssColor(readableText(color, effective))])
  }
  for (const [element, property, value] of changes) {
    if (element.style) element.style.setProperty(property, value, 'important')
  }
}

const container = ref(null)
const contentBox = ref(null)
let shadowRoot = null

function updateContent() {
  if (!shadowRoot) return

  const style = document.createElement('style')
  style.textContent = HOST_CSS

  const content = document.createElement('div')
  content.className = 'shadow-content'

  const root = sanitizeEmailHtml(props.html, { returnDom: true })
  const body = root.querySelector('body')
  // Use only CSSOM-parsed declarations from the sanitized document.
  if (body?.style?.cssText) {
    content.style.cssText = body.style.cssText
  }

  for (const node of root.querySelectorAll('head style')) {
    content.appendChild(document.importNode(node, true))
  }
  for (const node of body?.childNodes ?? []) {
    if (node.nodeType === Node.ELEMENT_NODE && BLOCKED_TAGS.has(node.tagName)) continue
    content.appendChild(document.importNode(node, true))
  }
  content.querySelectorAll('script,iframe,object,embed,link,meta,base,frame').forEach((node) => node.remove())

  shadowRoot.replaceChildren(style, content)
  if (uiStore.dark && !showOriginal.value) adaptDarkAppearance(content)
}

function autoScale() {
  if (!shadowRoot || !contentBox.value) return

  const parent = contentBox.value
  const shadowContent = shadowRoot.querySelector('.shadow-content')

  if (!shadowContent) return

  shadowRoot.host.style.zoom = 1
  const parentWidth = parent.offsetWidth
  const childWidth = shadowContent.scrollWidth

  if (childWidth === 0) return

  const scale = Math.min(1, parentWidth / childWidth)

  const hostElement = shadowRoot.host
  hostElement.style.zoom = scale
}

onMounted(() => {
  shadowRoot = container.value.attachShadow({ mode: 'open' })
  updateContent()
  autoScale()
})

watch(() => props.html, () => {
  showOriginal.value = false
})

watch([() => props.html, () => uiStore.dark, showOriginal], () => {
  updateContent()
  autoScale()
}, { flush: 'post' })
</script>

<style scoped>
.content-box {
  width: 100%;
  height: 100%;
  overflow: hidden;
  font-family: Inter, "Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif;
}

.content-html {
  width: 100%;
  height: 100%;
}

/* Disable the old gray overlay from the message view, including original mode. */
.content-box::after {
  content: none !important;
}

.message-theme-toolbar {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 8px;
}

.message-theme-toggle {
  border: 1px solid var(--el-border-color);
  border-radius: 6px;
  padding: 5px 9px;
  background: var(--el-bg-color);
  color: var(--el-text-color-regular);
  font: inherit;
  font-size: 12px;
  cursor: pointer;
}

.message-theme-toggle:hover,
.message-theme-toggle:focus-visible {
  color: var(--el-color-primary);
  border-color: var(--el-color-primary);
}
</style>
