<script setup lang="ts">
import { computed, nextTick, onMounted, ref, watch } from 'vue'
import { ElMessage } from 'element-plus'
import { useVaultStore } from '../stores/vault'
import { useSettingsStore } from '../stores/settings'
import { extOf } from '../storage/paths'
import * as ops from '../services/editor-ops'

const vault = useVaultStore()
const settings = useSettingsStore()

const ta = ref<HTMLTextAreaElement | null>(null)
const fileInput = ref<HTMLInputElement | null>(null)
const emit = defineEmits<{ (e: 'scroll', ratio: number): void }>()

const content = computed({
  get: () => vault.content,
  set: (v: string) => vault.setContent(v)
})

const fontStyle = computed(() => ({ fontSize: `${settings.fontSize}px` }))

/* ---------------- 格式化 ---------------- */

function applyEdit(fn: (t: string, s: number, e: number) => ops.EditResult) {
  const el = ta.value
  if (!el) return
  /* 记录滚动位置：v-model 赋值后 textarea 的光标会被移到文本末尾，
     此时若先 focus()，浏览器会为了露出「末尾光标」把视口滚到文档底部。 */
  const prevTop = el.scrollTop
  const res = fn(vault.content, el.selectionStart, el.selectionEnd)
  vault.setContent(res.text)
  const start = res.selStart
  const end = res.selEnd
  nextTick(() => {
    // 顺序不能反：先设选区再 focus，focus 时视口跟的是正确光标而不是末尾
    el.setSelectionRange(start, end)
    el.focus()
    el.scrollTop = prevTop
  })
}

function handleCmd(name: string, value?: string) {
  const el = ta.value
  switch (name) {
    case 'bold':
      applyEdit((t, s, e) => ops.wrapInline(t, s, e, '**', '**', '粗体'))
      break
    case 'italic':
      applyEdit((t, s, e) => ops.wrapInline(t, s, e, '*', '*', '斜体'))
      break
    case 'strike':
      applyEdit((t, s, e) => ops.wrapInline(t, s, e, '~~', '~~', '删除线'))
      break
    case 'code':
      applyEdit((t, s, e) => ops.wrapInline(t, s, e, '`', '`', 'code'))
      break
    case 'color':
      applyEdit((t, s, e) => ops.applyInlineStyle(t, s, e, 'color', value ?? ''))
      break
    case 'bgcolor':
      applyEdit((t, s, e) => ops.applyInlineStyle(t, s, e, 'background-color', value ?? ''))
      break
    case 'h1':
    case 'h2':
    case 'h3':
      applyEdit((t, s, e) => ops.setHeading(t, s, e, Number(name[1])))
      break
    case 'quote':
      applyEdit((t, s, e) => ops.prefixLines(t, s, e, '> '))
      break
    case 'ul':
      applyEdit((t, s, e) => ops.prefixLines(t, s, e, '- '))
      break
    case 'ol':
      applyEdit((t, s, e) => ops.prefixLines(t, s, e, '', true))
      break
    case 'task':
      applyEdit((t, s, e) => ops.prefixLines(t, s, e, '- [ ] '))
      break
    case 'link':
      applyEdit(ops.insertLink)
      break
    case 'image':
      applyEdit(ops.insertImage)
      break
    case 'image-local':
      pickLocalImage()
      break
    case 'image-url':
      insertImageUrl(value ?? '')
      break
    case 'table':
      applyEdit((t, s, e) => {
        const m = /^(\d+)\s*x\s*(\d+)$/i.exec((value ?? '').trim())
        // 未传尺寸时回退：1 行内容 × 3 列
        const rows = m ? Number(m[1]) : 1
        const cols = m ? Number(m[2]) : 3
        // [2, 2]：光标落在第一行第一个表头单元格内（`| ` 之后），可直接输入
        return ops.insertBlock(t, s, e, ops.buildTable(rows, cols), [2, 2])
      })
      break
    case 'math':
      applyEdit((t, s, e) => ops.insertBlock(t, s, e, ops.MATH_SNIPPET))
      break
    case 'mermaid':
      applyEdit((t, s, e) => ops.insertBlock(t, s, e, ops.MERMAID_SNIPPET))
      break
    case 'codeblock':
      applyEdit((t, s, e) => ops.wrapFence(t, s, e, 'js'))
      break
    case 'codefence':
      applyEdit((t, s, e) => ops.wrapFence(t, s, e))
      break
    case 'hr':
      applyEdit((t, s, e) => ops.insertBlock(t, s, e, '---'))
      break
    case 'undo':
      el?.focus()
      document.execCommand('undo')
      break
    case 'redo':
      el?.focus()
      document.execCommand('redo')
      break
  }
}

defineExpose({ handleCmd, scrollToRatio, focus: () => ta.value?.focus(), pickLocalImage })

/* ---------------- 键盘快捷键 ---------------- */

function onKeydown(e: KeyboardEvent) {
  const mod = e.metaKey || e.ctrlKey
  if (mod && !e.shiftKey && e.key.toLowerCase() === 'b') {
    e.preventDefault()
    handleCmd('bold')
    return
  }
  if (mod && !e.shiftKey && e.key.toLowerCase() === 'i') {
    e.preventDefault()
    handleCmd('italic')
    return
  }
  if (mod && !e.shiftKey && e.key.toLowerCase() === 'k') {
    e.preventDefault()
    handleCmd('link')
    return
  }
  if (mod && e.key === '`') {
    e.preventDefault()
    handleCmd('code')
    return
  }
  if (mod && e.shiftKey && e.key.toLowerCase() === 'x') {
    e.preventDefault()
    handleCmd('strike')
    return
  }
  if (e.key === 'Tab') {
    e.preventDefault()
    const el = ta.value!
    const s = el.selectionStart
    const next = `${vault.content.slice(0, s)}  ${vault.content.slice(el.selectionEnd)}`
    vault.setContent(next)
    nextTick(() => {
      el.setSelectionRange(s + 2, s + 2)
    })
    return
  }
  if (e.key === 'Enter' && !e.shiftKey) {
    if (continueList()) e.preventDefault()
  }
}

/** 回车自动续写列表标记；空项则退出列表 */
function continueList(): boolean {
  const el = ta.value
  if (!el) return false
  const pos = el.selectionStart
  if (pos !== el.selectionEnd) return false
  const text = vault.content
  const lineStart = text.lastIndexOf('\n', pos - 1) + 1
  const line = text.slice(lineStart, pos)
  const m = line.match(/^(\s*)(?:([-*+])\s+\[([ xX])\]\s+|([-*+])\s+|(\d+)\.\s+)(.*)$/)
  if (!m) return false

  const indent = m[1]
  const body = m[6] ?? ''

  // 空列表项 -> 清掉标记，退出列表
  if (!body.trim()) {
    const newText = text.slice(0, lineStart) + indent + text.slice(pos)
    vault.setContent(newText)
    nextTick(() => el.setSelectionRange(lineStart + indent.length, lineStart + indent.length))
    return true
  }

  let marker: string
  if (m[2]) marker = `${m[2]} [ ] `
  else if (m[4]) marker = `${m[4]} `
  else marker = `${Number(m[5]) + 1}. `

  const prevTop = el.scrollTop
  const insert = `\n${indent}${marker}`
  vault.setContent(text.slice(0, pos) + insert + text.slice(el.selectionEnd))
  const caret = pos + insert.length
  nextTick(() => {
    el.setSelectionRange(caret, caret)
    /* 原来这里写死 scrollTop = scrollHeight，长文档里续写列表会整篇跳到底部；
       保持原滚动位置即可，后续输入时浏览器会自行把光标带进视口。 */
    el.scrollTop = prevTop
  })
  return true
}

/* ---------------- 插入图片 ---------------- */

/** 单张图片体积上限：超过只提示不插入，避免 base64 走 IPC 时把内存顶爆 */
const MAX_IMAGE_BYTES = 20 * 1024 * 1024
const IMAGE_EXT_RE = /\.(png|jpe?g|gif|webp|svg|bmp|avif|ico)$/i

/**
 * 缓存最后一次光标位置。
 * 拖拽、点工具栏、走系统文件对话框都会让 textarea 失焦，
 * 此时再读 selectionStart 不一定还是用户离开时的位置。
 */
let lastCaret = 0

function rememberCaret() {
  const el = ta.value
  if (el) lastCaret = el.selectionStart
}

/** 取「用户以为的光标」：有焦点用实时选区，否则用缓存的 */
function caretPos(): number {
  const el = ta.value
  if (!el) return vault.content.length
  if (document.activeElement === el) return el.selectionStart
  return Math.min(lastCaret, vault.content.length)
}

function fileToBase64(file: File): Promise<string> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()
    reader.onload = () => resolve(String(reader.result).split(',')[1] ?? '')
    reader.onerror = reject
    reader.readAsDataURL(file)
  })
}

function altFromFileName(file: File): string {
  return file.name.replace(/\.[^.]+$/, '') || '图片'
}

/** 解析落盘扩展名：优先文件名，其次 MIME 子类型；`image/svg+xml` 这类要剥掉 `+xml` */
function extOfFile(file: File): string {
  const fromName = extOf(file.name)
  if (fromName) return fromName
  const sub = (file.type.split('/')[1] ?? '').split('+')[0].toLowerCase()
  if (sub === 'jpeg') return 'jpg'
  return /^[a-z0-9]{1,5}$/.test(sub) ? sub : 'png'
}

async function insertImageUrl(url: string) {
  const u = url.trim()
  if (!u) return
  const pos = caretPos()
  const alt = u.split(/[?#]/)[0].split('/').pop()?.replace(/\.[^.]+$/, '') || '图片'
  const res = ops.insertImageAt(vault.content, pos, alt, u)
  const el = ta.value
  const prevTop = el?.scrollTop ?? 0
  vault.setContent(res.text)
  lastCaret = res.selEnd
  nextTick(() => {
    if (!el) return
    el.setSelectionRange(res.selEnd, res.selEnd)
    el.focus()
    el.scrollTop = prevTop
  })
}

/**
 * 把本地图片文件落盘并插入当前文档。
 *
 * 图片一律复制进文档库（工作区 assets/ 或外部文档旁的 `<文件名>.assets/`），
 * Markdown 里写相对路径 —— 这样文档换机器、发给别人都不会丢图。
 * 粘贴、选择本地文件、拖拽三条路径最终都走这里。
 */
async function insertLocalImages(files: FileList | File[] | null): Promise<void> {
  const list = Array.from(files ?? [])
  if (!list.length) return

  let pos = caretPos()
  let inserted = 0
  let skipped = 0

  for (const file of list) {
    const imageish = file.type.startsWith('image/') || IMAGE_EXT_RE.test(file.name)
    if (!imageish) {
      ElMessage.warning(`已跳过非图片文件：${file.name || '未命名'}`)
      skipped++
      continue
    }
    if (file.size > MAX_IMAGE_BYTES) {
      ElMessage.warning(`${file.name || '该图片'} 超过 20MB，已跳过`)
      skipped++
      continue
    }
    try {
      const base64 = await fileToBase64(file)
      const rel = await vault.saveImage(base64, extOfFile(file))
      /* 一次插入多张时，第 2 张起先补一个换行，否则 img 语法连在一起会并排挤在同一行 */
      if (inserted > 0) {
        const t = vault.content
        vault.setContent(t.slice(0, pos) + '\n' + t.slice(pos))
        pos += 1
      }
      const res = ops.insertImageAt(vault.content, pos, altFromFileName(file), rel)
      vault.setContent(res.text)
      pos = res.selEnd
      inserted++
    } catch (err: any) {
      ElMessage.error(`图片保存失败：${err?.message ?? err}`)
      skipped++
    }
  }

  if (!inserted) return

  lastCaret = pos
  const el = ta.value
  nextTick(() => {
    if (!el) return
    el.setSelectionRange(pos, pos)
    el.focus()
  })
  ElMessage.success(
    inserted > 1 ? `${inserted} 张图片已保存到文档库` : '图片已保存到文档库'
  )
  if (skipped) ElMessage.info(`另有 ${skipped} 张未能插入`)
}

/* 工具栏「从本地选择」→ 系统文件选择框（Electron 与浏览器行为一致） */
function pickLocalImage() {
  rememberCaret()
  fileInput.value?.click()
}

function onFilePicked(e: Event) {
  const input = e.target as HTMLInputElement
  const files = input.files
  // insertLocalImages 开头就同步把 FileList 转成数组，这里可以立刻清空以便重复选同一张
  void insertLocalImages(files)
  input.value = ''
}

/* ---------------- 拖拽插入 ---------------- */

const dropActive = ref(false)
let dragDepth = 0

function isFileDrag(e: DragEvent): boolean {
  const types = e.dataTransfer?.types
  return !!types && Array.from(types).includes('Files')
}

function onDragEnter(e: DragEvent) {
  if (!isFileDrag(e)) return
  e.preventDefault()
  dragDepth++
  dropActive.value = true
}

function onDragOver(e: DragEvent) {
  if (!isFileDrag(e)) return
  e.preventDefault()
  if (e.dataTransfer) e.dataTransfer.dropEffect = 'copy'
}

function onDragLeave(e: DragEvent) {
  if (!isFileDrag(e)) return
  e.preventDefault()
  dragDepth = Math.max(0, dragDepth - 1)
  if (dragDepth === 0) dropActive.value = false
}

function onDrop(e: DragEvent) {
  if (!isFileDrag(e)) return
  /* 必须阻止默认行为：否则 Chromium 会把被拖入的文件当作导航目标直接打开 */
  e.preventDefault()
  dragDepth = 0
  dropActive.value = false
  rememberCaret()
  void insertLocalImages(e.dataTransfer?.files ?? null)
}

/* ---------------- 粘贴图片 ---------------- */

async function onPaste(e: ClipboardEvent) {
  const items = Array.from(e.clipboardData?.items ?? []).filter((i) => i.type.startsWith('image/'))
  if (!items.length) return
  e.preventDefault()
  const files = items
    .map((i) => i.getAsFile())
    .filter((f): f is File => !!f)
  await insertLocalImages(files)
}

/* ---------------- 滚动同步 ---------------- */

function onScroll() {
  const el = ta.value
  if (!el) return
  const max = el.scrollHeight - el.clientHeight
  emit('scroll', max > 0 ? el.scrollTop / max : 0)
}

function scrollToRatio(ratio: number) {
  const el = ta.value
  if (!el) return
  const max = el.scrollHeight - el.clientHeight
  el.scrollTop = max * ratio
}

/* ---------------- 跳转到指定行 ---------------- */

watch(
  () => vault.jumpLine,
  (line) => {
    if (!line) return
    nextTick(() => {
      const el = ta.value
      if (!el) return
      const lines = vault.content.split('\n')
      let pos = 0
      const target = Math.min(line - 1, lines.length)
      for (let i = 0; i < target; i++) pos += lines[i].length + 1
      el.focus()
      el.setSelectionRange(pos, pos)
      el.scrollTop = Math.max(0, (pos / (vault.content.length || 1)) * el.scrollHeight - el.clientHeight / 3)
    })
    vault.jumpLine = 0
  }
)

/* ---------------- 换文档归零 ---------------- */

/**
 * 切换文档时必须显式回到顶部。
 *
 * 原因：给 textarea.value 赋值会把光标移到文本末尾（HTML 规范行为），
 * 滚动位置又沿用上一篇文档的 scrollTop，于是打开新文档常常直接落在底部；
 * 分栏模式下预览区被 clamp 后还会通过滚动比例把编辑区再往底部带一次。
 *
 * 监听 contentEpoch 而不是 currentId：重命名只换 id、内容没变，
 * 不应该把正在看的长文档弹回开头。
 */
watch(
  () => vault.contentEpoch,
  () => {
    nextTick(() => {
      const el = ta.value
      if (!el) return
      el.setSelectionRange(0, 0)
      el.scrollTop = 0
    })
  }
)

onMounted(() => {
  nextTick(() => {
    const el = ta.value
    if (!el) return
    el.setSelectionRange(0, 0)
    el.scrollTop = 0
    el.focus()
  })
})
</script>

<template>
  <div
    class="editor-wrap"
    :class="{ 'drop-active': dropActive }"
    @dragenter="onDragEnter"
    @dragover="onDragOver"
    @dragleave="onDragLeave"
    @drop="onDrop"
  >
    <textarea
      ref="ta"
      v-model="content"
      class="editor-textarea"
      :style="fontStyle"
      spellcheck="false"
      placeholder="开始书写 Markdown…&#10;&#10;支持 GFM、数学公式（$…$）、Mermaid 图表、代码高亮"
      @keydown="onKeydown"
      @keyup="rememberCaret"
      @click="rememberCaret"
      @mouseup="rememberCaret"
      @select="rememberCaret"
      @blur="rememberCaret"
      @paste="onPaste"
      @scroll="onScroll"
    />
    <input
      ref="fileInput"
      class="image-file-input"
      type="file"
      accept="image/*"
      multiple
      @change="onFilePicked"
    />
  </div>
</template>
