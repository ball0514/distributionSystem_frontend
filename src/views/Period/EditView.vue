<template>
  <LoadingLayout :active="isLoading" text="匯入中..." />
  <StatusDialog
    v-model="statusDialog.show"
    :type="statusDialog.type"
    :message="statusDialog.message"
  />

  <div class="d-flex align-center">
    <h2>新增品項&據點</h2>
    <v-spacer> </v-spacer>
    <v-btn color="grey-darken-1" variant="outlined" elevation="1" :to="`/`"> 上一頁 </v-btn>
  </div>

  <h3>目前期別：{{ period.name }}</h3>

  <div class="mb-6">
    <v-row align="center">
      <v-col cols="8">
        <v-file-input
          v-model="excelInput"
          label="xlsx檔"
          type="file"
          accept=".xlsx, .xls"
          @change="handleExcelUpload"
          hide-details
        ></v-file-input>
      </v-col>
      <v-col cols="8">
        <v-file-input
          v-model="fileInput"
          label="json檔"
          type="file"
          accept=".json"
          @change="handleFileUpload"
          hide-details
        ></v-file-input>
      </v-col>
      <v-col cols="4">
        <v-btn @click="periodEdit" :disabled="periodData.length === 0">送出</v-btn>
      </v-col>
    </v-row>
  </div>

  <template v-if="periodData.length > 0">
    <v-row class="ga-1" v-for="(type, index) in typeArray" :key="index">
      <v-col cols="12" class="d-flex align-center font-weight-bold"
        >{{ type.name }}
        <v-checkbox
          label="全選"
          :model-value="isAllSelected(type.value)"
          :indeterminate="isIndeterminate(type.value)"
          @update:model-value="toggleSelectAll(type.value, $event)"
          hide-details
        />
      </v-col>
      <template v-for="(item, index) in periodData" :key="index">
        <v-col cols="2" align-self="center">
          <v-checkbox
            v-model="item.type"
            :label="item.code"
            :true-value="type.value"
            :false-value="null"
            density="compact"
            hide-details
            @change="packSize(item)"
          />
        </v-col>
      </template>
    </v-row>

    <v-data-table
      :headers="headers"
      :items="periodData"
      :items-per-page="-1"
      :row-props="getRowClass"
      v-if="periodData.length > 0"
      hide-default-footer
      class="border"
    >
      <template v-slot:[`item.type`]="{ item }">
        <div class="d-flex align-center">
          <v-chip variant="flat" class="me-4" v-if="item.type" :color="typeClass(item.type)">
            {{ item.type }}
          </v-chip>
          <v-select
            v-model="item.type"
            label="類型"
            :items="typeArray"
            item-title="name"
            hide-details
            @update:model-value="packSize(item)"
          >
          </v-select>
        </div>
      </template>

      <template
        v-for="hd in headers.filter(
          (hd) =>
            hd.value !== 'code' &&
            hd.value !== 'name' &&
            hd.value !== 'unit' &&
            hd.value !== 'type',
        )"
        :key="hd.value"
        v-slot:[`item.${hd.value}`]="{ item }"
      >
        <span> {{ item[hd.value] === 0 ? '' : item[hd.value] }} </span>
      </template>
    </v-data-table>
  </template>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import apiClient from '../../api'

declare global {
  interface XlsxWorkbook {
    SheetNames: string[]
    Sheets: Record<string, XlsxWorksheet>
  }

  interface XlsxWorksheet {
    [key: string]: unknown
  }

  interface XlsxParameter {
    defval: string | number | null
    blankrows: boolean
    raw: boolean
  }

  interface XlsxApi {
    read(data: Uint8Array, options: { type: 'array' }): XlsxWorkbook
    utils: {
      sheet_to_json(worksheet: XlsxWorksheet, parameter: XlsxParameter): unknown[]
    }
  }

  interface Window {
    XLSX: XlsxApi
  }
}

// 引入 SheetJS CDN
const isReady = ref<boolean>(false)

const loadXlsxScript = () => {
  return new Promise((resolve, reject) => {
    // 檢查全域是否已存在 XLSX
    if (window.XLSX) {
      resolve(window.XLSX)
      return
    }

    const script = document.createElement('script')
    script.src = 'https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js'
    script.async = true
    script.onload = () => resolve(window.XLSX)
    script.onerror = () => reject(new Error('無法載入 XLSX 套件'))
    document.head.appendChild(script)
  })
}

onMounted(async () => {
  try {
    await loadXlsxScript()
    isReady.value = true
  } catch (error) {
    console.error(error)
  }
})

const excelInput = ref<File | null>(null)

const handleExcelUpload = async (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]

  if (!file) return

  // 確保 CDN 已載入完成
  const XLSX = (window as Window & { XLSX: XlsxApi }).XLSX
  if (!XLSX) {
    alert('Excel 解析模組尚未載入完成，請稍後再試！')
    return
  }

  try {
    // 1. 直接將檔案轉為 ArrayBuffer（取代 FileReader）
    const arrayBuffer = await file.arrayBuffer()

    // 2. 讀取 Excel 活頁簿
    const workbook = XLSX.read(new Uint8Array(arrayBuffer), { type: 'array' })

    // 3. 取得第一個工作表
    const firstSheetName = workbook.SheetNames[0]
    if (!firstSheetName) {
      throw new Error('找不到有效的工作表')
    }

    const worksheet = workbook.Sheets[firstSheetName]
    if (!worksheet) {
      throw new Error('工作表內容為空')
    }

    // 4. 將空格轉換成0
    const cleanData = (data: Record<string, unknown>[]) => {
      return data.map((row) => {
        const newRow: Record<string, unknown> = {}
        for (const [key, value] of Object.entries(row)) {
          if (typeof value === 'string') {
            // \s 能匹配半形空白、全形空白 (\u3000) 以及換行符
            const trimmed = value.trim()
            newRow[key] = trimmed === '' ? 0 : trimmed // 或 trimmed === '' ? '' : trimmed
          } else {
            newRow[key] = value
          }
        }
        return newRow
      })
    }

    // 5. 轉換為 JSON 格式
    const rawJson = XLSX.utils.sheet_to_json(worksheet, {
      // 1. 指定空白儲存格的預設值（通常設為 null 或 ''）
      defval: 0,

      // 2. 是否保留完全空白的列（預設為 false，改為 true 會保留空列）
      blankrows: true,

      // 3. 原樣讀取內容，不自動格式化
      raw: true,
    })
    const finalJson = cleanData(rawJson as Record<string, unknown>[])

    const originalNameWithoutExt = file.name.substring(0, file.name.lastIndexOf('.')) || 'data'
    const outputFileName = `${originalNameWithoutExt}.json`

    // 6. 觸發下載
    downloadJsonFile(finalJson, outputFileName)
  } catch (error) {
    console.error('Excel 解析失敗：', error)
    alert('Excel 檔案解析失敗，請確認檔案格式是否正確！')
  } finally {
    // 5. 無論成功或失敗都清空 input，讓同一檔案重新選擇時仍能觸發 change 事件
    target.value = ''
  }
}

// 獨立的下載 JSON 工具函式
const downloadJsonFile = (data: unknown, fileName: string = 'export.json') => {
  // 1. 將物件轉為格式化後的 JSON 字串（第二個參數 null, 第三個 2 代表縮排 2 格，方便閱讀）
  const jsonString = JSON.stringify(data, null, 2)

  // 2. 建立 Blob 物件，指定 MIME 類型為 application/json
  const blob = new Blob([jsonString], { type: 'application/json;charset=utf-8;' })

  // 3. 建立暫時的物件 URL
  const url = URL.createObjectURL(blob)

  // 4. 建立虛擬 <a> 標籤觸發下載
  const link = document.createElement('a')
  link.href = url
  link.download = fileName
  document.body.appendChild(link)
  link.click()

  // 5. 下載後清理 DOM 與釋放記憶體
  document.body.removeChild(link)
  URL.revokeObjectURL(url)
}

// 狀態彈窗
const statusDialog = ref({
  show: false,
  type: 'success', // 'success' 或 'error',
  message: '',
})

import { usePeriodStore } from '@/stores/usePeriodStore'

const periodStore = usePeriodStore()

const period = ref<Periods>({
  id: 0,
  name: '',
  created_at: '',
})

onMounted(() => {
  period.value = periodStore.currentPeriod
})

const periodData = ref<DistributionList[]>([])
const typeArray = ref([
  { name: '信封', value: '信' },
  { name: '封箱', value: '箱' },
  { name: '單張', value: '單' },
  { name: '釘裝', value: '釘' },
  { name: '對摺', value: '摺' },
  { name: '糊頭', value: '糊' },
  { name: '地圖', value: '圖' },
])

const isAllSelected = (typeValue: string) => {
  return periodData.value.length > 0 && periodData.value.every((item) => item.type === typeValue)
}

// (選用) 判斷是否為「部分選取」，讓全選框顯示橫線 [-] 狀態
const isIndeterminate = (typeValue: string) => {
  const selectedCount = periodData.value.filter((item) => item.type === typeValue).length
  return selectedCount > 0 && selectedCount < periodData.value.length
}

// 切換全選 / 取消全選
const toggleSelectAll = (typeValue: string, isChecked: boolean | null) => {
  periodData.value.forEach((element) => {
    if (isChecked) {
      // 全選：將所有項目設為該 type.value
      element.type = typeValue
    } else if (element.type === typeValue) {
      // 取消全選：只將原本屬於該 type.value 的項目清空為 null（避免誤清其他分類）
      element.type = null
    }
    packSize(element)
  })
}

function packSize(item: DistributionList) {
  item.pack = {
    box: 0,
    size: 1,
  }

  switch (item.type) {
    case '信':
      item.pack.box = 1000
      item.pack.size = 50
      break
    case '箱':
      item.pack.box = 0
      item.pack.size = 1
      break
    case '單':
      item.pack.box = 0
      const numbers = Object.values(item).filter(
        (val): val is number => typeof val === 'number' && !Number.isNaN(val),
      )
      const maxVal = numbers.length > 0 ? Math.max(...numbers) : 1
      item.pack.size = maxVal || 1
      break
    case '釘':
      item.pack.box = 0
      item.pack.size = 50
      break
    case '摺':
      item.pack.box = 0
      item.pack.size = 100
      break
    case '糊':
      item.pack.box = 0
      item.pack.size = 1
      break
    case '圖':
      item.pack.box = 0
      item.pack.size = 1
      break
    default:
      item.pack.box = 0
      item.pack.size = 1
      break
  }
}

type PeriodHeader = {
  title: string
  value: string
  sortable: boolean
  headerProps: {
    class: string
    style?: string
  }
  cellProps?: {
    class: string
  }
}

const headers: PeriodHeader[] = [
  {
    title: '編號',
    value: 'code',
    sortable: false,
    headerProps: {
      class: 'bg-surface-variant text-white font-weight-bold',
      style: 'width: 100px;',
    },
  },
  {
    title: '名稱',
    value: 'name',
    sortable: false,
    headerProps: {
      class: 'bg-surface-variant text-white font-weight-bold',
      style: 'width: 300px;',
    },
  },
  {
    title: '單位',
    value: 'unit',
    sortable: false,
    headerProps: {
      class: 'bg-surface-variant text-white font-weight-bold',
    },
  },
  {
    title: '類型',
    value: 'type',
    sortable: true,
    headerProps: {
      class: 'bg-surface-variant text-white font-weight-bold',
      style: 'min-width: 200px;width: 200px;',
    },
  },
]

const getRowClass = ({ index, item }: { index: number; item: Items }) => {
  if (!item.type) {
    return { class: 'bg-red-lighten-4' }
  } else if (index % 2 === 0) {
    return { class: 'bg-grey-lighten-3' }
  }

  return {}
}

const typeClass = (type: string) => {
  switch (type) {
    case '信':
      return 'brown'
    case '箱':
      return 'amber'
    case '單':
      return 'teal'
    case '釘':
      return 'grey'
    case '摺':
      return 'indigo'
    case '糊':
      return 'pink'
    case '圖':
      return 'blue'
    default:
      return ''
  }
}

const handleFileUpload = (event: Event) => {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]

  if (!file) return

  // 使用網頁標準的 FileReader 來讀取檔案內容
  const reader = new FileReader()

  reader.onload = (e) => {
    try {
      const rawText = e.target?.result as string
      // 將文字解析為 JavaScript 陣列並存入 ref
      periodData.value = JSON.parse(rawText)

      Object.keys(periodData.value[0] ?? {}).forEach((key) => {
        if (key !== 'code' && key !== 'name' && key !== 'unit' && key !== 'type') {
          headers.push({
            title: key,
            value: key,
            sortable: false,
            headerProps: {
              class: 'border border-t-0 border-e-0 bg-surface-variant text-white font-weight-bold',
            },
            cellProps: {
              class: 'border border-t-0 border-e-0',
            },
          })
        }
      })
    } catch (error) {
      alert('JSON 格式解析失敗，請檢查檔案內容是否正確！')
      console.log(error)
      target.value = '' // 清空選擇的檔案
      periodData.value = []
    }
  }

  // 以文字格式讀取檔案
  reader.readAsText(file)
}

const fileInput = ref<File | null>(null)
const isLoading = ref(false)

const periodEdit = async () => {
  try {
    isLoading.value = true
    const formattedData = periodData.value.map((data) => ({
      ...data,
      pack: JSON.stringify(data.pack),
    }))
    await apiClient.post('/api/periods/edit', {
      periodId: period.value.id,
      data: formattedData, // 剛剛讀取出來的大陣列
    })
    statusDialog.value.type = 'success'
    statusDialog.value.message = '上傳成功'
    fileInput.value = null
    periodData.value = []
  } catch (error: unknown) {
    const msg = error instanceof Error ? error.message : String(error)
    console.error('新增期別失敗:', msg)

    statusDialog.value.type = 'error'
    statusDialog.value.message = '上傳失敗'
  } finally {
    isLoading.value = false
    statusDialog.value.show = true
  }
}
</script>

<style scoped></style>
