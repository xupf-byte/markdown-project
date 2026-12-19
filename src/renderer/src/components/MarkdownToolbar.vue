<script setup lang="ts">
import { ref, watch } from 'vue'
import {
  Finished,
  FolderOpened,
  Grid,
  Link,
  List,
  Picture,
  RefreshLeft,
  RefreshRight
} from '@element-plus/icons-vue'
import { useSettingsStore } from '../stores/settings'

const emit = defineEmits<{ (e: 'cmd', name: string, value?: string): void }>()
const settings = useSettingsStore()

function run(name: string, value?: string) {
  emit('cmd', name, value)
}

const inlines: { cmd: string; label: string; title: string }[] = [
  { cmd: 'bold', label: 'B', title: '加粗 ⌘B' },
  { cmd: 'italic', label: 'I', title: '斜体 ⌘I' },
  { cmd: 'strike', label: 'S', title: '删除线' }
]

const headings = [
  { cmd: 'h1', label: 'H1' },
  { cmd: 'h2', label: 'H2' },
  { cmd: 'h3', label: 'H3' }
]

/* ---------------- 颜色 ---------------- */

/** 字体颜色预设 */
const TEXT_COLORS = [
  '#e53935',
  '#fb8c00',
  '#f9a825',
  '#43a047',
  '#00acc1',
  '#1e88e5',
  '#3949ab',
  '#8e24aa',
  '#ec407a',
  '#6d4c41',
  '#757575',
  '#1f2328'
]

/** 背景色预设（浅色底，保证正文可读） */
const BG_COLORS = [
  '#ffebee',
  '#fff3e0',
  '#fffde7',
  '#e8f5e9',
  '#e0f7fa',
  '#e3f2fd',
  '#e8eaf6',
  '#f3e5f5',
  '#fce4ec',
  '#efebe9',
  '#eceff1',
  '#ffd54f'
]

const colorOpen = ref(false)
const bgOpen = ref(false)
/** 记录最近使用的颜色，用于按钮上的色条/色块 */
const lastColor = ref('#e53935')
const lastBg = ref('#fff3a3')
/** 取色器当前值（自定义颜色入口） */
const customText = ref('#e53935')
const customBg = ref('#fff3a3')

function pickText(c: string | null) {
  colorOpen.value = false
  if (c === null || c === undefined) return
  if (c) lastColor.value = c
  run('color', c)
}

function pickBg(c: string | null) {
  bgOpen.value = false
  if (c === null || c === undefined) return
  if (c) lastBg.value = c
  run('bgcolor', c)
}

/* ---------------- 图片 ---------------- */

const imageOpen = ref(false)
const imageUrl = ref('')

/** 交给编辑器打开系统文件选择框（Electron 与浏览器同一套逻辑） */
function pickLocalImage() {
  imageOpen.value = false
  run('image-local')
}

function confirmImageUrl() {
  const u = imageUrl.value.trim()
  if (!u) return
  imageOpen.value = false
  imageUrl.value = ''
  run('image-url', u)
}

/* ---------------- 表格网格选择 ---------------- */

/** 网格尺寸上限（照截图 10×10） */
const TABLE_GRID = 10
/** 自定义尺寸上下限，防误操作 */
const TABLE_MIN = 1
const TABLE_MAX = 50

const tableOpen = ref(false)
/** 当前悬停的行/列（1 起始，0 表示未悬停） */
const hoverRow = ref(0)
const hoverCol = ref(0)
/** 顶部读数：行 × 列，未悬停时显示 1 × 1 */
const tableReadout = ref('1 × 1')

const customOpen = ref(false)
const customRows = ref(2)
const customCols = ref(3)

function onCellEnter(r: number, c: number) {
  hoverRow.value = r
  hoverCol.value = c
  tableReadout.value = `${r} × ${c}`
}

function resetHover() {
  hoverRow.value = 0
  hoverCol.value = 0
  tableReadout.value = '1 × 1'
}

function pickTable(r: number, c: number) {
  tableOpen.value = false
  run('table', `${r}x${c}`)
}

function clampSize(v: number | null | undefined): number {
  const n = Math.round(Number(v))
  if (!Number.isFinite(n) || n < TABLE_MIN) return TABLE_MIN
  return Math.min(TABLE_MAX, n)
}

function confirmCustomTable() {
  const r = clampSize(customRows.value)
  const c = clampSize(customCols.value)
  customRows.value = r
  customCols.value = c
  tableOpen.value = false
  run('table', `${r}x${c}`)
}

// 浮层收起后复位悬停高亮，下次打开从干净状态开始
watch(tableOpen, (v) => {
  if (!v) resetHover()
})
</script>

<template>
  <div class="toolbar">
    <button
      v-for="h in headings"
      :key="h.cmd"
      class="tb-btn"
      style="font-weight: 600; font-size: 12px"
      :title="h.cmd.toUpperCase()"
      @click="run(h.cmd)"
    >
      {{ h.label }}
    </button>
    <span class="sep" />

    <button
      v-for="b in inlines"
      :key="b.cmd"
      class="tb-btn"
      :title="b.title"
      @click="run(b.cmd)"
    >
      <b v-if="b.cmd === 'bold'">{{ b.label }}</b>
      <i v-else-if="b.cmd === 'italic'">{{ b.label }}</i>
      <s v-else-if="b.cmd === 'strike'">{{ b.label }}</s>
      <span v-else style="font-family: var(--mono); font-size: 11px">{{ b.label }}</span>
    </button>
    <span class="sep" />

    <el-popover
      v-model:visible="colorOpen"
      :width="240"
      trigger="click"
      placement="bottom-start"
      popper-class="color-pop"
    >
      <template #reference>
        <button class="tb-btn" title="字体颜色">
          <span class="tb-color-a" :style="{ color: lastColor }">A</span>
        </button>
      </template>
      <div class="color-panel">
        <div class="color-grid">
          <button
            v-for="c in TEXT_COLORS"
            :key="c"
            class="color-swatch"
            :style="{ background: c }"
            :title="c"
            @click="pickText(c)"
          />
        </div>
        <div class="color-row">
          <el-color-picker v-model="customText" size="small" @change="pickText" />
          <span>自定义字体颜色</span>
        </div>
        <div class="color-actions">
          <span style="font-size: 12px; color: var(--text-3)">选中文字后应用</span>
          <el-button text size="small" @click="pickText('')">清除</el-button>
        </div>
      </div>
    </el-popover>

    <el-popover
      v-model:visible="bgOpen"
      :width="240"
      trigger="click"
      placement="bottom-start"
      popper-class="color-pop"
    >
      <template #reference>
        <button class="tb-btn" title="背景色">
          <span class="tb-color-bg" :style="{ background: lastBg }" />
        </button>
      </template>
      <div class="color-panel">
        <div class="color-grid">
          <button
            v-for="c in BG_COLORS"
            :key="c"
            class="color-swatch"
            :style="{ background: c }"
            :title="c"
            @click="pickBg(c)"
          />
        </div>
        <div class="color-row">
          <el-color-picker v-model="customBg" size="small" @change="pickBg" />
          <span>自定义背景色</span>
        </div>
        <div class="color-actions">
          <span style="font-size: 12px; color: var(--text-3)">选中文字后应用</span>
          <el-button text size="small" @click="pickBg('')">清除</el-button>
        </div>
      </div>
    </el-popover>
    <span class="sep" />

    <button class="tb-btn" title="引用" @click="run('quote')">“”</button>
    <button class="tb-btn" title="无序列表" @click="run('ul')">
      <el-icon :size="15"><List /></el-icon>
    </button>
    <button class="tb-btn" title="有序列表" @click="run('ol')">
      <el-icon :size="15"><Finished /></el-icon>
    </button>
    <button class="tb-btn" title="任务列表" @click="run('task')">☑</button>
    <span class="sep" />

    <button class="tb-btn" title="链接 ⌘K" @click="run('link')">
      <el-icon :size="15"><Link /></el-icon>
    </button>
    <el-popover
      v-model:visible="imageOpen"
      :width="272"
      trigger="click"
      placement="bottom-start"
      popper-class="image-pop"
    >
      <template #reference>
        <button class="tb-btn" title="插入图片">
          <el-icon :size="15"><Picture /></el-icon>
        </button>
      </template>
      <div class="image-panel">
        <button class="image-pick" @click="pickLocalImage">
          <el-icon :size="15"><FolderOpened /></el-icon>
          <span>从本地选择图片</span>
        </button>
        <div class="image-url-row">
          <el-input
            v-model="imageUrl"
            size="small"
            placeholder="粘贴图片链接 https://…"
            clearable
            @keyup.enter="confirmImageUrl"
          />
          <el-button size="small" type="primary" :disabled="!imageUrl.trim()" @click="confirmImageUrl">
            插入
          </el-button>
        </div>
        <div class="image-tip">也可以直接把图片文件拖进编辑器</div>
      </div>
    </el-popover>
    <el-popover
      v-model:visible="tableOpen"
      :width="296"
      trigger="hover"
      placement="bottom-start"
      :show-after="120"
      :hide-after="180"
      popper-class="table-pop"
    >
      <template #reference>
        <button class="tb-btn" title="表格">
          <el-icon :size="15"><Grid /></el-icon>
        </button>
      </template>
      <div class="table-panel">
        <div class="table-readout">{{ tableReadout }}</div>
        <div class="table-grid" @mouseleave="resetHover">
          <template v-for="r in TABLE_GRID" :key="r">
            <button
              v-for="c in TABLE_GRID"
              :key="`${r}-${c}`"
              type="button"
              class="table-cell"
              :class="{ 'is-active': r <= hoverRow && c <= hoverCol }"
              :aria-label="`${r} 行 ${c} 列`"
              @mouseenter="onCellEnter(r, c)"
              @click="pickTable(r, c)"
            />
          </template>
        </div>
        <div class="table-custom" @keyup.enter="confirmCustomTable">
          <button
            v-if="!customOpen"
            type="button"
            class="table-custom-toggle"
            @click="customOpen = true"
          >
            自定义尺寸…
          </button>
          <div v-else class="table-custom-row">
            <el-input-number
              v-model="customRows"
              size="small"
              :min="TABLE_MIN"
              :max="TABLE_MAX"
              :controls="false"
              aria-label="行数"
            />
            <span class="table-custom-x">×</span>
            <el-input-number
              v-model="customCols"
              size="small"
              :min="TABLE_MIN"
              :max="TABLE_MAX"
              :controls="false"
              aria-label="列数"
            />
            <el-button size="small" type="primary" @click="confirmCustomTable">插入</el-button>
          </div>
        </div>
      </div>
    </el-popover>
    <button class="tb-btn" title="代码块（``` 围栏）" @click="run('codefence')">
      <span style="font-family: var(--mono); font-size: 11px">&lt;/&gt;</span>
    </button>
    <button class="tb-btn" title="代码块（带语言标记）" @click="run('codeblock')">
      <span style="font-family: var(--mono); font-size: 11px">{ }</span>
    </button>
    <button class="tb-btn" title="数学公式" @click="run('math')">∑</button>
    <button class="tb-btn" title="Mermaid 图表" @click="run('mermaid')">◈</button>
    <button class="tb-btn" title="分隔线" @click="run('hr')">—</button>
    <span class="sep" />

    <button class="tb-btn" title="撤销 ⌘Z" @click="run('undo')">
      <el-icon :size="15"><RefreshLeft /></el-icon>
    </button>
    <button class="tb-btn" title="重做 ⇧⌘Z" @click="run('redo')">
      <el-icon :size="15"><RefreshRight /></el-icon>
    </button>

    <span class="spacer" />

    <el-radio-group
      :model-value="settings.previewMode"
      size="small"
      @update:model-value="settings.setPreviewMode($event as never)"
    >
      <el-radio-button value="edit">编辑</el-radio-button>
      <el-radio-button value="split">分栏</el-radio-button>
      <el-radio-button value="preview">预览</el-radio-button>
    </el-radio-group>

    <el-tooltip :content="settings.outlineVisible ? '隐藏大纲' : '显示大纲'" placement="bottom">
      <button
        class="tb-btn"
        :class="{ 'is-on': settings.outlineVisible }"
        style="margin-left: 6px"
        @click="settings.toggleOutline()"
      >
        大纲
      </button>
    </el-tooltip>
  </div>
</template>
