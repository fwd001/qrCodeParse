<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import QRCode from 'qrcode'
import jsQR from 'jsqr'

type HistoryItem = { content: string; ts: number }

const TAB = {
  GENERATE: 'generate',
  SCAN: 'scan',
} as const
type TabKey = (typeof TAB)[keyof typeof TAB]

const activeTab = ref<TabKey>(TAB.GENERATE)

// --- 生成 ---
const genText = ref('')
const genSize = ref<128 | 256 | 512 | 1024>(512) // 默认512
const genEcl = ref<'L' | 'M' | 'Q' | 'H'>('L')
const genMargin = ref(3) // 默认3
const genError = ref<string | null>(null)

// --- 分块生成 ---
const CHUNK_PRESETS = [200, 300, 400, 500, 600, 700, 800] as const
const chunkSizePreset = ref<number>(500)
const useCustomChunk = ref(false)
const customChunkSize = ref<number | null>(null)
const currentChunkIndex = ref(0)

const effectiveChunkSize = computed(() => {
  if (useCustomChunk.value && customChunkSize.value != null) {
    return Math.max(1, Math.min(800, customChunkSize.value))
  }
  return chunkSizePreset.value
})

const genChunks = computed(() => {
  const text = genText.value
  if (!text) return []
  const size = effectiveChunkSize.value
  const chunks: string[] = []
  for (let i = 0; i < text.length; i += size) {
    chunks.push(text.slice(i, i + size))
  }
  return chunks
})

const totalChunks = computed(() => genChunks.value.length)

watch(genText, () => {
  currentChunkIndex.value = 0
})

watch([chunkSizePreset, useCustomChunk, customChunkSize], () => {
  currentChunkIndex.value = 0
})

// 监听生成文本输入，限制长度为50000字
watch(genText, (newValue) => {
  const maxLength = 50000
  if (newValue.length > maxLength) {
    genText.value = newValue.substring(0, maxLength)
  }
})

const qrCanvasRef = ref<HTMLCanvasElement | null>(null)
const hasQr = ref(false)

// --- 模态框（预览/详情复用） ---
const modalOpen = ref(false)
const modalTitle = ref('预览')
const modalText = ref<string | null>(null)
const modalCanvasRef = ref<HTMLCanvasElement | null>(null)
const modalChunkIndex = ref(0)
const toast = ref<string | null>(null)
let toastTimer: number | null = null

// --- 解析：摄像头 ---
const videoRef = ref<HTMLVideoElement | null>(null)
const scanCanvasRef = ref<HTMLCanvasElement | null>(null) // 隐藏 canvas，用于取帧/图片解析
const isScanning = ref(false)
const scanError = ref<string | null>(null)
const scanResult = ref<string | null>(null)
let mediaStream: MediaStream | null = null
let rafId: number | null = null
let lastScanAt = 0
const scanIntervalMs = 220

// --- 连续扫码 ---
const isContinuousMode = ref(false)
const continuousResults = ref<string[]>([])
const continuousActive = ref(false)
const lastScanContent = ref<string | null>(null)
const continuousPrompt = ref<string | null>(null)
let continuousCooldownUntil = 0

// --- 历史 ---
const GEN_KEY = 'qr_history_generate_v1'
const SCAN_KEY = 'qr_history_scan_v1'
const genHistory = ref<HistoryItem[]>([])
const scanHistory = ref<HistoryItem[]>([])

function nowTs() {
  return Date.now()
}

function pad2(n: number) {
  return String(n).padStart(2, '0')
}

function formatTs(ts: number) {
  const d = new Date(ts)
  return `${d.getFullYear()}-${pad2(d.getMonth() + 1)}-${pad2(d.getDate())} ${pad2(d.getHours())}:${pad2(d.getMinutes())}`
}

function isProbablyUrl(text: string) {
  try {
    const u = new URL(text)
    return u.protocol === 'http:' || u.protocol === 'https:'
  } catch {
    return false
  }
}

function setToast(message: string) {
  toast.value = message
  if (toastTimer != null) window.clearTimeout(toastTimer)
  toastTimer = window.setTimeout(() => {
    toast.value = null
    toastTimer = null
  }, 1800)
}

function readHistory(key: string): HistoryItem[] {
  try {
    const raw = localStorage.getItem(key)
    if (!raw) return []
    const parsed = JSON.parse(raw) as unknown
    if (!Array.isArray(parsed)) return []
    return parsed
      .filter(
        (x): x is HistoryItem =>
          !!x && typeof x === 'object' && typeof (x as any).content === 'string' && typeof (x as any).ts === 'number',
      )
      .slice(0, 20)
  } catch {
    return []
  }
}

function writeHistory(key: string, items: HistoryItem[]) {
  localStorage.setItem(key, JSON.stringify(items.slice(0, 20)))
}

function addHistory(key: string, itemsRef: { value: HistoryItem[] }, content: string) {
  const item: HistoryItem = { content, ts: nowTs() }
  const next = [item, ...itemsRef.value].slice(0, 20)
  itemsRef.value = next
  writeHistory(key, next)
}

function clearHistory(key: string, itemsRef: { value: HistoryItem[] }) {
  itemsRef.value = []
  localStorage.removeItem(key)
}

function clearGenerateHistory() {
  clearHistory(GEN_KEY, genHistory)
}

function clearScanHistory() {
  clearHistory(SCAN_KEY, scanHistory)
}

async function renderQrToCanvas(
  canvas: HTMLCanvasElement,
  text: string,
  size: number,
  ecl: 'L' | 'M' | 'Q' | 'H',
  margin: number,
) {
  const dpr = Math.max(1, Math.floor(window.devicePixelRatio || 1))
  canvas.style.width = `${size}px`
  canvas.style.height = `${size}px`
  await QRCode.toCanvas(canvas, text, {
    errorCorrectionLevel: ecl,
    margin,
    width: size * dpr,
  })
}

async function generateQr() {
  genError.value = null
  const text = genText.value.trim()
  if (!text) {
    genError.value = '请输入要生成的内容'
    hasQr.value = false
    return
  }
  const canvas = qrCanvasRef.value
  if (!canvas) return
  const chunk = genChunks.value[currentChunkIndex.value] || text
  await renderQrToCanvas(canvas, chunk, genSize.value, genEcl.value, genMargin.value)
  hasQr.value = true
  addHistory(GEN_KEY, genHistory, text)
}

async function openQrPreview() {
  if (!hasQr.value) return
  modalTitle.value = '二维码预览'
  modalChunkIndex.value = currentChunkIndex.value
  modalOpen.value = true
  await nextTick()
  await renderModalChunk()
}

async function renderModalChunk() {
  const chunk = genChunks.value[modalChunkIndex.value]
  modalText.value = chunk || genText.value.trim()
  await nextTick()
  const canvas = modalCanvasRef.value
  const text = modalText.value || ''
  if (canvas && text) {
    const previewSize = Math.min(1024, Math.max(512, genSize.value))
    await renderQrToCanvas(canvas, text, previewSize, genEcl.value, genMargin.value)
  }
}

function modalPrevChunk() {
  if (modalChunkIndex.value > 0) {
    modalChunkIndex.value--
    renderModalChunk()
  }
}

function modalNextChunk() {
  if (modalChunkIndex.value < totalChunks.value - 1) {
    modalChunkIndex.value++
    renderModalChunk()
  }
}

function closeModal() {
  modalOpen.value = false
}

function handleChunkKeydown(e: KeyboardEvent) {
  // 模态框内的分块导航
  if (modalOpen.value && modalTitle.value === '二维码预览' && totalChunks.value > 1) {
    if (e.key === 'ArrowLeft') {
      e.preventDefault()
      modalPrevChunk()
      return
    }
    if (e.key === 'ArrowRight') {
      e.preventDefault()
      modalNextChunk()
      return
    }
    return
  }
  // 主页面的分块导航
  if (activeTab.value === TAB.GENERATE && hasQr.value && totalChunks.value > 1 && !modalOpen.value) {
    if (e.key === 'ArrowLeft' && currentChunkIndex.value > 0) {
      e.preventDefault()
      currentChunkIndex.value--
      generateQr()
    } else if (e.key === 'ArrowRight' && currentChunkIndex.value < totalChunks.value - 1) {
      e.preventDefault()
      currentChunkIndex.value++
      generateQr()
    }
  }
}

onMounted(() => {
  genHistory.value = readHistory(GEN_KEY)
  scanHistory.value = readHistory(SCAN_KEY)
  window.addEventListener('keydown', handleChunkKeydown)
})

onBeforeUnmount(() => {
  stopCamera()
  if (toastTimer != null) window.clearTimeout(toastTimer)
  window.removeEventListener('keydown', handleChunkKeydown)
})

function downloadCanvasPng(canvas: HTMLCanvasElement, filename: string) {
  const url = canvas.toDataURL('image/png')
  const a = document.createElement('a')
  a.href = url
  a.download = filename
  a.click()
}

async function copyText(text: string) {
  try {
    await navigator.clipboard.writeText(text)
    setToast('已复制')
  } catch {
    const ta = document.createElement('textarea')
    ta.value = text
    ta.style.position = 'fixed'
    ta.style.left = '-9999px'
    document.body.appendChild(ta)
    ta.select()
    document.execCommand('copy')
    document.body.removeChild(ta)
    setToast('已复制')
  }
}

const canOpenUrl = computed(() => (modalText.value ? isProbablyUrl(modalText.value) : false))

// --- 扫码：摄像头 ---
function startScan() {
  if (isContinuousMode.value) {
    startContinuousScan()
  } else {
    startCamera()
  }
}

async function startCamera() {
  scanError.value = null
  scanResult.value = null

  if (!navigator.mediaDevices?.getUserMedia) {
    scanError.value = '当前浏览器不支持摄像头能力'
    return
  }

  try {
    mediaStream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: 'environment' },
      audio: false,
    })
  } catch (e: any) {
    scanError.value = e?.name === 'NotAllowedError' ? '已拒绝摄像头权限，请在浏览器设置中允许访问' : '无法打开摄像头'
    return
  }

  const video = videoRef.value
  if (!video) return
  video.srcObject = mediaStream

  try {
    await video.play()
  } catch {
    scanError.value = '视频播放被阻止，请点击页面后重试'
    stopCamera()
    return
  }

  isScanning.value = true
  lastScanAt = 0
  scheduleScan()
}

function stopCamera() {
  isScanning.value = false
  continuousPrompt.value = null
  if (rafId != null) {
    cancelAnimationFrame(rafId)
    rafId = null
  }
  if (mediaStream) {
    for (const t of mediaStream.getTracks()) t.stop()
    mediaStream = null
  }
  const video = videoRef.value
  if (video) {
    video.pause()
    video.srcObject = null
  }
}

function scheduleScan() {
  if (!isScanning.value) return
  rafId = requestAnimationFrame(scanLoop)
}

// --- 连续扫码函数 ---
function startContinuousScan() {
  scanError.value = null
  scanResult.value = null
  continuousResults.value = []
  lastScanContent.value = null
  continuousPrompt.value = null
  continuousActive.value = true
  continuousCooldownUntil = 0
  startCamera()
}

function endContinuousScan() {
  continuousActive.value = false
  stopCamera()
  const merged = continuousResults.value.join('')
  if (merged) {
    scanResult.value = merged
    addHistory(SCAN_KEY, scanHistory, merged)
    setToast(`连续扫码结束，共识别 ${continuousResults.value.length} 个二维码`)
  } else {
    scanError.value = '未识别到任何二维码'
  }
  continuousPrompt.value = null
}

function scanLoop(ts: number) {
  if (!isScanning.value) return
  if (ts - lastScanAt < scanIntervalMs) {
    scheduleScan()
    return
  }
  lastScanAt = ts

  // 连续扫码：冷却期内跳过
  if (continuousActive.value && ts < continuousCooldownUntil) {
    scheduleScan()
    return
  }

  const video = videoRef.value
  const canvas = scanCanvasRef.value
  if (!video || !canvas || video.readyState < 2) {
    scheduleScan()
    return
  }

  const w = video.videoWidth
  const h = video.videoHeight
  if (!w || !h) {
    scheduleScan()
    return
  }

  if (canvas.width !== w || canvas.height !== h) {
    canvas.width = w
    canvas.height = h
  }

  const ctx = canvas.getContext('2d', { willReadFrequently: true })
  if (!ctx) {
    scheduleScan()
    return
  }
  ctx.drawImage(video, 0, 0, w, h)
  const img = ctx.getImageData(0, 0, w, h)
  const code = jsQR(img.data, img.width, img.height)

  if (code?.data) {
    // 连续扫码路径：continuousActive 为 true，或 isContinuousMode 勾选状态兜底
    if (continuousActive.value || isContinuousMode.value) {
      // 确保连续模式状态正确
      if (!continuousActive.value) {
        continuousActive.value = true
        continuousResults.value = []
        continuousCooldownUntil = 0
      }
      // 连续扫码：去重（与上一次结果相同则跳过）
      if (continuousResults.value.includes(code.data)) {
        continuousPrompt.value = '此码已识别，请换下一张'
        scheduleScan()
        return
      }
      lastScanContent.value = code.data
      continuousResults.value = [...continuousResults.value, code.data]
      setToast(`已识别第 ${continuousResults.value.length} 个二维码`)
      continuousPrompt.value = '已识别完成，请切换下一张二维码或点击"结束扫码"'
      // 2 秒冷却期，给用户时间切换二维码
      continuousCooldownUntil = performance.now() + 2000
      scheduleScan()
      return
    }

    // 单次扫码
    scanResult.value = code.data
    addHistory(SCAN_KEY, scanHistory, code.data)
    setToast('扫描成功')
    stopCamera()
    return
  }

  scheduleScan()
}

// --- 图片解析 ---
async function parseImageFile(file: File) {
  scanError.value = null
  scanResult.value = null

  if (!file.type.startsWith('image/')) {
    scanError.value = '请选择 png/jpg 图片'
    return
  }

  const url = URL.createObjectURL(file)
  const img = new Image()
  img.decoding = 'async'
  img.src = url

  await new Promise<void>((resolve, reject) => {
    img.onload = () => resolve()
    img.onerror = () => reject(new Error('load image failed'))
  }).catch(() => {
    URL.revokeObjectURL(url)
    scanError.value = '图片加载失败'
  })

  if (scanError.value) return

  const canvas = scanCanvasRef.value
  if (!canvas) return
  const w = img.naturalWidth
  const h = img.naturalHeight
  canvas.width = w
  canvas.height = h
  const ctx = canvas.getContext('2d', { willReadFrequently: true })
  if (!ctx) return
  ctx.drawImage(img, 0, 0, w, h)
  const imgData = ctx.getImageData(0, 0, w, h)
  const code = jsQR(imgData.data, imgData.width, imgData.height)
  URL.revokeObjectURL(url)

  if (code?.data) {
    scanResult.value = code.data
    addHistory(SCAN_KEY, scanHistory, code.data)
    setToast('识别成功')
  } else {
    scanError.value = '未识别到二维码'
  }
}

function onPickImage(e: Event) {
  const input = e.target as HTMLInputElement
  const file = input.files?.[0]
  if (!file) return
  void parseImageFile(file)
  input.value = ''
}

// --- 历史交互 ---
async function openScanHistory(item: HistoryItem) {
  modalTitle.value = '扫描结果'
  modalText.value = item.content
  modalOpen.value = true
  await nextTick()
  const canvas = modalCanvasRef.value
  if (canvas) {
    const ctx = canvas.getContext('2d')
    ctx?.clearRect(0, 0, canvas.width, canvas.height)
  }
}

function openScanResult() {
  if (!scanResult.value) return
  void openScanHistory({ content: scanResult.value, ts: nowTs() })
}

onMounted(() => {
  genHistory.value = readHistory(GEN_KEY)
  scanHistory.value = readHistory(SCAN_KEY)
})

onBeforeUnmount(() => {
  stopCamera()
  if (toastTimer != null) window.clearTimeout(toastTimer)
})
</script>

<template>
  <div class="page">
    <header class="header">
      <div class="title">二维码工具</div>
      <div class="subtitle">生成 + 解析（摄像头 / 图片）</div>
    </header>

    <nav class="tabs" aria-label="功能切换">
      <button class="tab" :class="{ active: activeTab === TAB.GENERATE }" type="button" @click="activeTab = TAB.GENERATE">
        生成
      </button>
      <button class="tab" :class="{ active: activeTab === TAB.SCAN }" type="button" @click="activeTab = TAB.SCAN">扫码 / 解析</button>
    </nav>

    <section v-show="activeTab === TAB.GENERATE" class="section">
      <div class="panel">
        <h2>二维码生成</h2>
        <div class="form">
          <label class="field">
            <div class="label">内容（支持中文 / URL / JSON）</div>
            <textarea v-model="genText" class="textarea" rows="4" placeholder="请输入任意字符串…"></textarea>
            <div class="charCount">{{ genText.length }} / 50000 字符</div>
          </label>

          <div class="row">
            <label class="field">
              <div class="label">分块字数</div>
              <div class="chunkSizeRow">
                <select v-model="chunkSizePreset" class="select" :disabled="useCustomChunk">
                  <option v-for="n in CHUNK_PRESETS" :key="n" :value="n">{{ n }}{{ n === 500 ? '（默认）' : '' }}</option>
                </select>
                <label class="customToggle">
                  <input type="checkbox" v-model="useCustomChunk" />
                  <span>自定义</span>
                </label>
                <input
                  v-if="useCustomChunk"
                  v-model.number="customChunkSize"
                  class="input chunkCustomInput"
                  type="number"
                  min="1"
                  max="800"
                  placeholder="1-800"
                />
              </div>
            </label>
          </div>

          <div class="row">
            <label class="field">
              <div class="label">尺寸</div>
              <select v-model="genSize" class="select">
                <option :value="128">128</option>
                <option :value="256">256</option>
                <option :value="512">512（默认）</option>
                <option :value="1024">1024</option>
              </select>
            </label>

            <label class="field">
              <div class="label">容错级别</div>
              <select v-model="genEcl" class="select">
                <option value="L">L（默认）</option>
                <option value="M">M</option>
                <option value="Q">Q</option>
                <option value="H">H</option>
              </select>
            </label>

            <label class="field">
              <div class="label">边距</div>
              <input v-model.number="genMargin" class="input" type="number" min="0" max="20" step="1" />
            </label>
          </div>

          <div class="actions">
            <button class="btn primary" type="button" @click="generateQr">生成二维码</button>
            <button class="btn" type="button" :disabled="!hasQr" @click="openQrPreview">放大预览</button>
            <button class="btn" type="button" :disabled="!hasQr" @click="copyText(genText.trim())">复制内容</button>
          </div>

          <div v-if="genError" class="alert error">{{ genError }}</div>
        </div>

        <div class="result">
          <div class="qrWrap" :class="{ empty: !hasQr }">
            <div v-if="hasQr && totalChunks > 1" class="chunkNav">
              <button class="btn small chunkNavBtn" type="button" :disabled="currentChunkIndex === 0" @click="currentChunkIndex--; generateQr()">上一张</button>
              <span class="chunkIndicator">第 {{ currentChunkIndex + 1 }} / {{ totalChunks }} 张</span>
              <button class="btn small chunkNavBtn" type="button" :disabled="currentChunkIndex >= totalChunks - 1" @click="currentChunkIndex++; generateQr()">下一张</button>
            </div>
            <button class="qrButton" type="button" :disabled="!hasQr" @click="openQrPreview" title="点击放大预览">
              <canvas ref="qrCanvasRef" class="qrCanvas" :class="{ faded: !hasQr }"></canvas>
            </button>
            <div v-if="!hasQr" class="placeholder">生成后会在这里显示二维码</div>
            <div v-if="hasQr && totalChunks > 1" class="chunkHint">
              共 {{ totalChunks }} 个二维码（每 {{ effectiveChunkSize }} 字分割），点击左右按钮切换
            </div>
          </div>

          <div class="history">
            <div class="historyHeader">
              <div class="historyTitle">生成历史</div>
              <button class="btn danger small" type="button" :disabled="genHistory.length === 0" @click="clearGenerateHistory">
                清空
              </button>
            </div>
            <ul class="historyList">
              <li v-for="(item, idx) in genHistory" :key="item.ts + '_' + idx">
                <button class="historyItem" type="button" @click="copyText(item.content)">
                  <div class="historyContent">{{ item.content }}</div>
                  <div class="historyMeta">{{ formatTs(item.ts) }} · {{ item.content.length }} 字符</div>
                </button>
              </li>
              <li v-if="genHistory.length === 0" class="historyEmpty">暂无记录</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section v-show="activeTab === TAB.SCAN" class="section">
      <div class="panel">
        <h2>二维码解析</h2>

        <div class="scanGrid">
          <div class="scanArea">
            <div class="scanHeader">
              <div class="scanTitle">摄像头扫码</div>
              <div class="scanActions">
                <label class="continuousToggle">
                  <input type="checkbox" v-model="isContinuousMode" :disabled="isScanning" />
                  <span>连续扫码</span>
                </label>
                <template v-if="!isScanning">
                  <button class="btn primary" type="button" @click="startScan">开始扫描</button>
                </template>
                <button v-else class="btn danger" type="button" @click="continuousActive ? endContinuousScan() : stopCamera()">
                  {{ continuousActive ? '结束扫码' : '停止' }}
                </button>
              </div>
            </div>

            <div class="videoWrap" :class="{ active: isScanning }">
              <video ref="videoRef" class="video" playsinline muted></video>
              <div class="scanFrame" aria-hidden="true"></div>
              <div v-if="!isScanning" class="videoHint">{{ isContinuousMode ? '点击"开始扫描"以打开摄像头' : '点击"开始扫描"以打开摄像头' }}</div>
            </div>

            <div class="helperRow">
              <label class="btn file">
                <input type="file" accept="image/png,image/jpeg" @change="onPickImage" />
                上传图片解析
              </label>
              <button v-if="!continuousActive" class="btn" type="button" :disabled="!scanResult" @click="openScanResult">查看结果</button>
            </div>

            <!-- 连续扫码进行中的提示和结果 -->
            <div v-if="continuousActive && continuousPrompt" class="alert info">
              {{ continuousPrompt }}
            </div>
            <div v-if="continuousActive && continuousResults.length > 0" class="continuousResults">
              <pre class="continuousMerged">{{ continuousResults.join('') }}</pre>
            </div>

            <div v-if="scanError && !continuousActive" class="alert error">{{ scanError }}</div>
            <div v-else-if="scanResult && !continuousActive" class="alert success">
              <div class="successRow">
                <div class="successText">已识别内容：</div>
                <button class="btn small" type="button" @click="copyText(scanResult)">复制</button>
                <a v-if="isProbablyUrl(scanResult)" class="btn small" :href="scanResult" target="_blank" rel="noreferrer">打开链接</a>
              </div>
              <pre class="resultText">{{ scanResult }}</pre>
            </div>
            <div v-if="scanError && continuousActive && !scanResult" class="alert error">{{ scanError }}</div>

            <canvas ref="scanCanvasRef" class="hiddenCanvas"></canvas>
          </div>

          <div class="history">
            <div class="historyHeader">
              <div class="historyTitle">扫描历史</div>
              <button class="btn danger small" type="button" :disabled="scanHistory.length === 0" @click="clearScanHistory">
                清空
              </button>
            </div>
            <ul class="historyList">
              <li v-for="(item, idx) in scanHistory" :key="item.ts + '_' + idx">
                <button class="historyItem" type="button" @click="copyText(item.content)">
                  <div class="historyContent">{{ item.content }}</div>
                  <div class="historyMeta">{{ formatTs(item.ts) }} · {{ item.content.length }} 字符</div>
                </button>
              </li>
              <li v-if="scanHistory.length === 0" class="historyEmpty">暂无记录</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <div v-if="modalOpen" class="modalOverlay" role="dialog" aria-modal="true" @click.self="closeModal">
      <div class="modal">
        <div class="modalHeader">
          <div class="modalTitle">{{ modalTitle }}</div>
          <button class="btn small" type="button" @click="closeModal">关闭</button>
        </div>

        <div class="modalBody">
          <div v-if="modalTitle === '二维码预览'" class="modalCanvasWrap">
            <div v-if="totalChunks > 1" class="chunkNav">
              <button class="btn small chunkNavBtn" type="button" :disabled="modalChunkIndex === 0" @click="modalPrevChunk">上一张</button>
              <span class="chunkIndicator">第 {{ modalChunkIndex + 1 }} / {{ totalChunks }} 张</span>
              <button class="btn small chunkNavBtn" type="button" :disabled="modalChunkIndex >= totalChunks - 1" @click="modalNextChunk">下一张</button>
            </div>
            <canvas ref="modalCanvasRef" class="modalCanvas"></canvas>
          </div>
          <div v-else class="modalCanvasWrap">
            <canvas ref="modalCanvasRef" class="modalCanvas" style="display: none"></canvas>
          </div>

          <div class="modalTextWrap">
            <div class="modalTextHeader">
              <div class="modalTextTitle">内容</div>
              <div class="modalTextActions">
                <button v-if="modalText" class="btn small" type="button" @click="copyText(modalText)">复制</button>
                <button
                  v-if="modalTitle === '二维码预览'"
                  class="btn small"
                  type="button"
                  @click="modalCanvasRef && downloadCanvasPng(modalCanvasRef, 'qrcode.png')"
                >
                  下载 PNG
                </button>
                <a v-if="modalText && canOpenUrl" class="btn small" :href="modalText" target="_blank" rel="noreferrer">打开链接</a>
              </div>
            </div>
            <pre class="modalText">{{ modalText }}</pre>
          </div>
        </div>
      </div>
    </div>

    <div v-if="toast" class="toast" role="status">{{ toast }}</div>
  </div>
</template>

<style scoped>
.page {
  width: 100%;
  box-sizing: border-box;
  padding: 28px 24px 40px;
  text-align: left;
}

.header {
  margin: 12px 0 18px;
}
.title {
  font-size: 28px;
  line-height: 1.15;
  letter-spacing: -0.2px;
  color: var(--text-h);
}
.subtitle {
  margin-top: 6px;
  font-size: 14px;
  color: var(--text);
}

.tabs {
  display: flex;
  gap: 10px;
  margin: 18px 0 18px;
}
.tab {
  appearance: none;
  border: 1px solid var(--border);
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-h);
  border-radius: 10px;
  padding: 10px 14px;
  cursor: pointer;
  transition: transform 0.06s ease, box-shadow 0.2s ease, border-color 0.2s ease;
}
.tab:hover {
  box-shadow: var(--shadow);
}
.tab:active {
  transform: translateY(1px);
}
.tab.active {
  border-color: var(--accent-border);
  background: var(--accent-bg);
  color: var(--text-h);
}

.section {
  margin-top: 10px;
}
.panel {
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 18px;
  background: rgba(255, 255, 255, 0.03);
}

.form {
  display: grid;
  gap: 12px;
}
.field .label {
  font-size: 13px;
  margin-bottom: 6px;
  color: var(--text);
}
.textarea,
.input,
.select {
  width: 100%;
  box-sizing: border-box;
  border: 1px solid var(--border);
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-h);
  padding: 10px 12px;
  outline: none;
}
.textarea:focus,
.input:focus,
.select:focus {
  border-color: var(--accent-border);
  box-shadow: 0 0 0 3px var(--accent-bg);
}

.select option {
  background: var(--bg);
  color: var(--text-h);
}

.charCount {
  margin-top: 4px;
  font-size: 12px;
  color: var(--text);
  text-align: right;
}

.chunkSizeRow {
  display: flex;
  align-items: center;
  gap: 8px;
}

.chunkCustomInput {
  width: 80px;
}

.customToggle {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  font-size: 13px;
  color: var(--text-h);
  user-select: none;
  white-space: nowrap;
}
.customToggle input[type='checkbox'] {
  accent-color: var(--accent);
  cursor: pointer;
}

.row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 10px;
}
@media (max-width: 860px) {
  .row {
    grid-template-columns: 1fr;
  }
}

.actions {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  align-items: center;
}

.btn {
  appearance: none;
  border: 1px solid var(--border);
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-h);
  border-radius: 10px;
  padding: 9px 12px;
  cursor: pointer;
  transition: transform 0.06s ease, box-shadow 0.2s ease, border-color 0.2s ease, background 0.2s ease;
  user-select: none;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}
.btn:hover {
  box-shadow: var(--shadow);
}
.btn:active {
  transform: translateY(1px);
}
.btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
  box-shadow: none;
}
.btn.primary {
  border-color: var(--accent-border);
  background: var(--accent-bg);
}
.btn.danger {
  border-color: rgba(248, 113, 113, 0.55);
  background: rgba(248, 113, 113, 0.12);
}
.btn.small {
  padding: 6px 10px;
  border-radius: 9px;
  font-size: 13px;
}
.btn.file {
  position: relative;
  overflow: hidden;
}
.btn.file input[type='file'] {
  position: absolute;
  inset: 0;
  opacity: 0;
  cursor: pointer;
}

.alert {
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 10px 12px;
  font-size: 14px;
}
.alert.error {
  border-color: rgba(248, 113, 113, 0.55);
  background: rgba(248, 113, 113, 0.12);
  color: var(--text-h);
}
.alert.success {
  border-color: rgba(34, 197, 94, 0.45);
  background: rgba(34, 197, 94, 0.12);
  color: var(--text-h);
}

.result {
  margin-top: 16px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  align-items: center;
}

.qrWrap {
  border: 1px dashed var(--border);
  border-radius: 14px;
  min-height: 340px;
  display: grid;
  place-items: center;
  padding: 18px;
  background: rgba(255, 255, 255, 0.02);
}
.qrWrap.empty {
  opacity: 0.85;
}
.placeholder {
  font-size: 14px;
  color: var(--text);
}
.qrButton {
  border: none;
  background: transparent;
  padding: 0;
  cursor: pointer;
  display: grid;
  place-items: center;
}
.qrButton:disabled {
  cursor: not-allowed;
}
.qrCanvas {
  border-radius: 12px;
  box-shadow: var(--shadow);
  background: #fff;
  max-width: 300px;
  max-height: 300px;
  width: 100%;
  height: auto;
  aspect-ratio: 1 / 1;
  object-fit: contain;
}
.qrCanvas.faded {
  opacity: 0;
}

.chunkNav {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  margin-bottom: 10px;
}
.chunkNavBtn {
  min-width: 70px;
}
.chunkIndicator {
  font-size: 13px;
  color: var(--text-h);
  white-space: nowrap;
}
.chunkHint {
  margin-top: 8px;
  font-size: 12px;
  color: var(--text);
}

.history {
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 12px;
  background: rgba(255, 255, 255, 0.02);
}
.historyHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}
.historyTitle {
  font-size: 14px;
  color: var(--text-h);
}
.historyList {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 8px;
}
.historyItem {
  width: 100%;
  text-align: left;
  border: 1px solid var(--border);
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  padding: 10px 10px;
  cursor: pointer;
  transition: box-shadow 0.2s ease, border-color 0.2s ease, transform 0.06s ease;
}
.historyItem:hover {
  box-shadow: var(--shadow);
  border-color: var(--accent-border);
}
.historyItem:active {
  transform: translateY(1px);
}
.historyContent {
  color: var(--text-h);
  font-size: 13px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  word-break: break-all;
}
.historyMeta {
  margin-top: 6px;
  font-size: 12px;
  color: var(--text);
}
.historyEmpty {
  font-size: 13px;
  color: var(--text);
  padding: 6px 2px;
}

.scanGrid {
  margin-top: 12px;
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 14px;
  align-items: start;
}
@media (max-width: 980px) {
  .scanGrid {
    grid-template-columns: 1fr;
  }
}
.scanArea {
  display: grid;
  gap: 12px;
}
.scanHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}
.scanTitle {
  font-size: 14px;
  color: var(--text-h);
}
.videoWrap {
  position: relative;
  border-radius: 14px;
  overflow: hidden;
  border: 1px solid var(--border);
  background: rgba(255, 255, 255, 0.02);
  min-height: 320px;
  display: grid;
  place-items: center;
}
.videoWrap.active {
  border-color: var(--accent-border);
  box-shadow: 0 0 0 3px var(--accent-bg);
}
.video {
  width: 100%;
  height: 320px;
  object-fit: cover;
  display: block;
}
.scanFrame {
  position: absolute;
  width: min(260px, 70%);
  aspect-ratio: 1 / 1;
  border-radius: 18px;
  border: 2px solid rgba(255, 255, 255, 0.7);
  box-shadow: 0 0 0 9999px rgba(0, 0, 0, 0.18) inset;
  pointer-events: none;
}
.videoHint {
  position: absolute;
  bottom: 10px;
  left: 10px;
  right: 10px;
  padding: 10px 12px;
  border-radius: 12px;
  font-size: 13px;
  color: var(--text-h);
  background: rgba(0, 0, 0, 0.35);
  backdrop-filter: blur(6px);
}
.helperRow {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}
.resultText {
  margin: 10px 0 0;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 10px 12px;
  font-family: var(--mono);
  font-size: 13px;
  white-space: pre-wrap;
  word-break: break-all;
  color: var(--text-h);
}
.successRow {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}
.successText {
  font-size: 13px;
}

.hiddenCanvas {
  display: none;
}

.modalOverlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(6px);
  display: grid;
  place-items: center;
  padding: 18px;
  z-index: 50;
}
.modal {
  width: min(980px, 96vw);
  max-height: 90vh;
  border-radius: 16px;
  border: 1px solid var(--border);
  background: var(--bg);
  color: var(--text-h);
  box-shadow: var(--shadow);
  overflow-y: auto;
}
.modalHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 14px 10px;
  border-bottom: 1px solid var(--border);
}
.modalTitle {
  font-size: 14px;
  color: var(--text-h);
}
.modalBody {
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  align-items: center;
}
.modalCanvasWrap {
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 14px;
  background: rgba(255, 255, 255, 0.02);
  display: grid;
  place-items: center;
}
.modalCanvas {
  background: #fff;
  border-radius: 12px;
  box-shadow: var(--shadow);
  max-width: 100%;
  max-height: 80vh;
  width: auto;
  height: auto;
  aspect-ratio: 1 / 1;
  object-fit: contain;
}
.modalTextWrap {
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 12px;
  background: rgba(255, 255, 255, 0.02);
}
.modalTextHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}
.modalTextTitle {
  font-size: 14px;
  color: var(--text-h);
}
.modalTextActions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}
.modalText {
  margin: 0;
  font-family: var(--mono);
  font-size: 13px;
  white-space: pre-wrap;
  word-break: break-all;
  color: var(--text-h);
}

.toast {
  position: fixed;
  left: 50%;
  bottom: 18px;
  transform: translateX(-50%);
  padding: 10px 14px;
  border-radius: 999px;
  border: 1px solid var(--border);
  background: rgba(0, 0, 0, 0.6);
  color: #fff;
  font-size: 13px;
  z-index: 60;
}

/* 连续扫码 */
.continuousToggle {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
  font-size: 13px;
  color: var(--text-h);
  user-select: none;
  padding: 6px 10px;
  border: 1px solid var(--border);
  border-radius: 9px;
  background: rgba(255, 255, 255, 0.04);
  margin-right: 12px;
}
.continuousToggle input[type='checkbox'] {
  accent-color: var(--accent);
  cursor: pointer;
}
.continuousToggle:has(input:disabled) {
  opacity: 0.55;
  cursor: not-allowed;
}

.alert.info {
  border-color: rgba(96, 165, 250, 0.45);
  background: rgba(96, 165, 250, 0.12);
  color: var(--text-h);
}

.continuousResults {
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 12px;
  background: rgba(255, 255, 255, 0.02);
}
.continuousMerged {
  margin: 0;
  font-size: 13px;
  color: var(--text-h);
  white-space: pre-wrap;
  word-break: break-all;
  overflow-wrap: break-word;
}
</style>
