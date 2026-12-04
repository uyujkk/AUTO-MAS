<template>
  <a-card
    :title="t('core.queue.time.cardTitle')"
    class="app-page-section time-set-card"
    :class="{ 'time-set-disabled': props.disabled }"
  >
    <template #extra>
      <a-space>
        <a-button
          type="primary"
          :loading="loading"
          :disabled="props.disabled || !props.queueId || props.queueId.trim() === ''"
          @click="addTimeSet"
        >
          <template #icon>
            <PlusOutlined />
          </template>
          {{ t('core.queue.time.add') }}
        </a-button>
      </a-space>
    </template>

    <DraggableTableShell
      v-model="timeSets"
      group="timeSets"
      item-key="id"
      :disabled="loading || props.disabled"
      :busy="loading"
      @end="onDragEnd"
    >
      <template #header>
        <div class="header-cell drag-cell"></div>
        <div class="header-cell index-cell">{{ t('core.queue.item.colIndex') }}</div>
        <div class="header-cell status-cell">{{ t('core.queue.time.colStatus') }}</div>
        <div class="header-cell days-cell">{{ t('core.queue.time.colDays') }}</div>
        <div class="header-cell time-cell">{{ t('core.queue.time.colTime') }}{{ zoneNote }}</div>
        <div class="header-cell actions-cell">{{ t('core.queue.item.colActions') }}</div>
      </template>

      <template #row="{ element: record, index }">
        <div class="row-cell drag-cell">
          <DragHandle :title="t('core.queue.item.dragSort')" />
        </div>
        <div class="row-cell index-cell">{{ index + 1 }}</div>
        <TimeSetRow
          :record="record"
          :disabled="loading || props.disabled"
          @enabled="
            value => {
              record.enabled = value
              updateTimeSetStatus(record)
            }
          "
          @days="
            value => {
              record.days = value
              updateTimeSetDays(record)
            }
          "
          @time="value => updateTimeSetTime(record, value)"
          @remove="deleteTimeSet(record.id)"
        />
      </template>
    </DraggableTableShell>
  </a-card>
</template>

<script setup lang="ts">
import TimeSetRow from './TimeSetRow.vue'
import DragHandle from '@/components/DragHandle.vue'
import DraggableTableShell from './DraggableTableShell.vue'
import QueueWeekdaySelect from './QueueWeekdaySelect.vue'
import { useI18n } from 'vue-i18n'
import { computed, ref, nextTick, watch } from 'vue'
import { message } from 'ant-design-vue'
import { PlusOutlined } from '@ant-design/icons-vue'
import type { Dayjs } from 'dayjs'
import { displayUtcOffset, hostZoneLabel } from '@/utils/hostTime'
import { isRemoteWeb } from '@/utils/environment'
import { Service } from '@/composables/useTimeSetApi'
import { parseConfigTime, serializeConfigTime } from '@/utils/configDateTime'

const { t } = useI18n()

const logger = window.electronAPI.getLogger('定时项管理')

// Props
interface Props {
  queueId: string
  timeSets: any[]
  disabled?: boolean
}

const props = defineProps<Props>()

// Emits
const emit = defineEmits<{
  refresh: []
}>()

// 响应式数据
const loading = ref(false)
const isDraggingTimeSet = ref(false)

// 时间处理工具函数：每次调用时读取主机偏移，切换语言或重连后偏移变化都会更新
const zoneNote = computed(() =>
  isRemoteWeb ? ` (${t('bootstrap.comp.remoteHostTime', { zone: hostZoneLabel() })})` : ''
)
const parseTimeString = (value: string, offset = displayUtcOffset()) =>
  parseConfigTime(value, offset)
const formatTimeValue = (value: Dayjs | string, original: string, offset: number) =>
  serializeConfigTime(value, original, offset)

// 星期排序工具函数
type DayOfWeek = 'Monday' | 'Tuesday' | 'Wednesday' | 'Thursday' | 'Friday' | 'Saturday' | 'Sunday'

const sortDays = (days: string[]): DayOfWeek[] => {
  const dayOrder: { [key: string]: number } = {
    Monday: 1,
    Tuesday: 2,
    Wednesday: 3,
    Thursday: 4,
    Friday: 5,
    Saturday: 6,
    Sunday: 7,
  }
  return [...days].sort((a, b) => dayOrder[a] - dayOrder[b]) as DayOfWeek[]
}

// 计算属性 - 使用props传入的数据
const timeSets = ref([...props.timeSets])

// 处理时间数据，为每个项添加timeValue字段用于时间选择器
// timeOffset 记下这一行按哪个主机偏移显示：选择器里的钟点只在这个偏移下有意义
const processTimeSets = (rawTimeSets: any[]) => {
  const offset = displayUtcOffset()
  return rawTimeSets.map(item => ({
    ...item,
    timeValue: parseTimeString(item.time, offset),
    timeOffset: offset,
    days: sortDays(item.days || []),
  }))
}

const renderTime = (row: { time: string; timeValue?: Dayjs; timeOffset?: number }) => {
  const offset = displayUtcOffset()
  row.timeValue = parseTimeString(row.time, offset)
  row.timeOffset = offset
}

// 监听props变化
watch(
  () => props.timeSets,
  newTimeSets => {
    if (!isDraggingTimeSet.value) {
      timeSets.value = processTimeSets(newTimeSets)
    }
  },
  { deep: true, immediate: true }
)
// 主机偏移晚到（首屏超时后由 WebSocket 补上）或重连后变化时，按新偏移重算各行钟点
watch(displayUtcOffset, offset => {
  if (isDraggingTimeSet.value) return
  for (const row of timeSets.value) if (row.timeOffset !== offset) renderTime(row)
})

// 添加定时项
const addTimeSet = async () => {
  try {
    // 验证queueId是否存在
    if (!props.queueId || props.queueId.trim() === '') {
      message.error(t('core.queue.toast.queueIdEmpty'))
      return
    }

    loading.value = true

    // 创建定时项，使用后端默认值
    const createResponse = await Service.addTimeSetApiQueueTimeAddPost({
      queueId: props.queueId,
    })

    if (createResponse.code === 200 && createResponse.timeSetId) {
      emit('refresh')
    } else {
      message.error(
        t('core.queue.toast.createTimeFailed', {
          error: createResponse.message || t('core.queue.toast.unknownError'),
        })
      )
    }
  } catch (error: any) {
    const errorMsg = error instanceof Error ? error.message : String(error)
    logger.error(`添加定时项失败: ${errorMsg}`)
    message.error(t('core.queue.toast.addTimeFailed', { error: errorMsg }))
  } finally {
    loading.value = false
  }
}

// 更新定时项时间
const updateTimeSetTime = async (
  timeSet: { id: string; time: string; timeValue?: Dayjs; timeOffset?: number },
  value: Dayjs | string | null,
  // 用户改动时这一行所用的显示偏移；之后偏移变了也按改动时看到的钟点保存
  offset = timeSet.timeOffset ?? displayUtcOffset()
) => {
  try {
    // 清空表示显示日期的午夜；控件的 null 不写入页面状态或配置请求。
    const timeValue =
      value === null
        ? parseTimeString(timeSet.time, offset)?.startOf('day')
        : typeof value === 'string'
          ? parseTimeString(value, offset)
          : value
    if (!timeValue?.isValid()) throw new Error(t('core.queue.time.selectTime'))

    // 普通编辑保留原小数秒，清空时归零；提交携带控件的显示偏移。
    const originalTime = value === null ? timeSet.time.replace(/\.\d+/, '') : timeSet.time
    const timeString = formatTimeValue(timeValue, originalTime, offset)
    timeSet.timeValue = timeValue

    const response = await Service.updateTimeSetApiQueueTimeUpdatePost({
      queueId: props.queueId,
      timeSetId: timeSet.id,
      data: {
        Info: {
          Time: timeString,
        },
      },
    })

    if (response.code === 200) {
      // 更新本地显示的时间
      timeSet.time = timeString
      renderTime(timeSet)
    } else {
      message.error(
        t('core.queue.toast.timeUpdateFailed', {
          error: response.message || t('core.queue.toast.unknownError'),
        })
      )
      // 回滚时间值
      renderTime(timeSet)
    }
  } catch (error: any) {
    const errorMsg = error instanceof Error ? error.message : String(error)
    logger.error(`更新时间失败: ${errorMsg}`)
    message.error(t('core.queue.toast.updateTimeFailed', { error: errorMsg }))
    // 回滚时间值
    renderTime(timeSet)
  }
}

// 更新定时项状态
const updateTimeSetStatus = async (timeSet: any) => {
  try {
    const response = await Service.updateTimeSetApiQueueTimeUpdatePost({
      queueId: props.queueId,
      timeSetId: timeSet.id,
      data: {
        Info: {
          Enabled: timeSet.enabled,
        },
      },
    })

    if (response.code === 200) {
      // 状态更新成功，无需通知
    } else {
      message.error(
        t('core.queue.toast.statusUpdateFailed', {
          error: response.message || t('core.queue.toast.unknownError'),
        })
      )
      // 回滚状态
      timeSet.enabled = !timeSet.enabled
    }
  } catch (error: any) {
    const errorMsg = error instanceof Error ? error.message : String(error)
    logger.error(`更新状态失败: ${errorMsg}`)
    message.error(t('core.queue.toast.updateStatusFailed', { error: errorMsg }))
    // 回滚状态
    timeSet.enabled = !timeSet.enabled
  }
}

// 更新定时项执行周期
const updateTimeSetDays = async (timeSet: any) => {
  try {
    // 对选中的日期按星期顺序排序
    const sortedDays = sortDays(timeSet.days || [])
    timeSet.days = sortedDays

    const response = await Service.updateTimeSetApiQueueTimeUpdatePost({
      queueId: props.queueId,
      timeSetId: timeSet.id,
      data: {
        Info: {
          Days: sortedDays,
        },
      },
    })

    if (response.code === 200) {
      // 周期更新成功，无需通知
    } else {
      message.error(
        t('core.queue.toast.daysUpdateFailed', {
          error: response.message || t('core.queue.toast.unknownError'),
        })
      )
    }
  } catch (error: any) {
    const errorMsg = error instanceof Error ? error.message : String(error)
    logger.error(`更新执行周期失败: ${errorMsg}`)
    message.error(t('core.queue.toast.updateDaysFailed', { error: errorMsg }))
  }
}

// 删除定时项
const deleteTimeSet = async (timeSetId: string) => {
  try {
    const response = await Service.deleteTimeSetApiQueueTimeDeletePost({
      queueId: props.queueId,
      timeSetId,
    })

    if (response.code === 200) {
      // 确保删除后刷新数据
      emit('refresh')
    } else {
      message.error(
        t('core.queue.toast.deleteTimeFailed', {
          error: response.message || t('core.queue.toast.unknownError'),
        })
      )
    }
  } catch (error: any) {
    const errorMsg = error instanceof Error ? error.message : String(error)
    logger.error(`删除定时项失败: ${errorMsg}`)
    message.error(t('core.queue.toast.deleteTimeFailed', { error: errorMsg }))
  }
}

// 拖拽结束处理函数
const onDragEnd = async (evt: any) => {
  // 如果位置没有变化，直接返回
  if (evt.oldIndex === evt.newIndex) {
    return
  }

  isDraggingTimeSet.value = true

  try {
    loading.value = true

    // 构造排序后的ID列表
    const sortedIds = timeSets.value.map(item => item.id)

    // 调用排序API
    const response = await Service.reorderTimeSetApiQueueTimeOrderPost({
      queueId: props.queueId,
      indexList: sortedIds,
    })

    if (response.code === 200) {
      // 刷新数据以确保与服务器同步
      emit('refresh')
    } else {
      message.error(
        t('core.queue.toast.reorderTimeFailed', {
          error: response.message || t('core.queue.toast.unknownError'),
        })
      )
      // 如果失败，刷新数据恢复原状态
      emit('refresh')
    }
  } catch (error: any) {
    const errorMsg = error instanceof Error ? error.message : String(error)
    logger.error(`拖拽排序失败: ${errorMsg}`)
    message.error(t('core.queue.toast.reorderTimeFailed', { error: errorMsg }))
    // 如果失败，刷新数据恢复原状态
    emit('refresh')
  } finally {
    loading.value = false
    nextTick(() => {
      isDraggingTimeSet.value = false
    })
  }
}
</script>

<style scoped src="./queueManager.css"></style>

<style scoped>
.time-set-disabled :deep(.drag-handle) {
  cursor: not-allowed;
  color: var(--ant-color-text-disabled);
}

.time-set-disabled :deep(.ant-picker-input > input) {
  color: var(--ant-color-text-disabled) !important;
}
.time-set-card :deep(.ant-btn) {
  padding: 0 12px;
}

.time-set-card :deep(.ant-space-item) {
  margin-right: 8px !important;
}

/* 时间选择器样式 */
:deep(.ant-picker) {
  width: 100%;
}

/* 开关样式 */
:deep(.ant-switch) {
  margin: 0;
}

/* 状态下拉框样式 - 使用与Plans.vue相同的config-select样式 */
.status-select :deep(.ant-select-selector) {
  background: transparent !important;
  border: none !important;
  padding: 0 6px !important;
  min-height: 28px !important;
  line-height: 26px !important;
  box-shadow: none !important;
  text-align: center;
}

.status-select :deep(.ant-select-selection-item) {
  line-height: 26px !important;
  color: var(--ant-color-text) !important;
  font-weight: 500;
  padding: 0;
  margin: 0;
}

.status-select :deep(.ant-select-selection-placeholder) {
  line-height: 26px !important;
  color: var(--ant-color-text-placeholder) !important;
  padding: 0;
  margin: 0;
}

.status-select :deep(.ant-select-clear) {
  display: none !important;
}

.status-select :deep(.ant-select-selection-search) {
  margin: 0 !important;
  padding: 0;
}

.status-select :deep(.ant-select-selection-search-input) {
  padding: 0 !important;
  margin: 0 !important;
  height: 26px !important;
}

.status-select:hover :deep(.ant-select-selector) {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
}

.status-select:focus-within :deep(.ant-select-selector),
.status-select.ant-select-focused :deep(.ant-select-selector) {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
  outline: none !important;
}

.status-select :deep(.ant-select-selector):focus,
.status-select :deep(.ant-select-selector):focus-within {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
  outline: none !important;
  cursor: default !important;
}

/* 隐藏下拉箭头或调整样式 */
.status-select :deep(.ant-select-arrow) {
  right: 4px;
  color: var(--ant-color-text-tertiary);
  font-size: 10px;
}

.status-select :deep(.ant-select-arrow:hover) {
  color: var(--ant-color-primary);
}

/* 自定义下拉框样式 - 增加下拉菜单宽度 */
.status-select :deep(.ant-select-dropdown) {
  min-width: 100px !important;
  max-width: 150px !important;
}

.status-select :deep(.ant-select-item) {
  padding: 8px 12px !important;
}

/* 时间显示样式 */
.time-display {
  font-weight: 600;
  color: var(--ant-color-text);
  padding: 4px 8px;
  border-radius: 4px;
  display: inline-block;
  min-width: 60px;
  text-align: center;
}

/* 时间选择器样式 - 与状态下拉框保持一致 */
:deep(.ant-picker) {
  background: transparent !important;
  border: none !important;
  padding: 0 6px !important;
  min-height: 28px !important;
  line-height: 26px !important;
  box-shadow: none !important;
  text-align: center;
  width: 80px !important;
}

:deep(.ant-picker-input > input) {
  text-align: center !important;
  font-weight: 600 !important;
  color: var(--ant-color-text) !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  line-height: 26px !important;
}

:deep(.ant-picker:hover) {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
}

:deep(.ant-picker:focus-within),
:deep(.ant-picker.ant-picker-focused) {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
  outline: none !important;
}

:deep(.ant-picker-clear) {
  display: none !important;
}

:deep(.ant-picker-suffix) {
  right: 4px;
  color: var(--ant-color-text-tertiary);
  font-size: 10px;
}

:deep(.ant-picker-suffix:hover) {
  color: var(--ant-color-primary);
}

/* 时间选择器弹出面板滚动条样式优化 */
:deep(.ant-picker-time-panel) {
  border-radius: 8px;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.12);
}

/* 时间选择器面板项目样式优化 */
:deep(.ant-picker-time-panel-cell) {
  transition: all 0.2s ease;
}

:deep(.ant-picker-time-panel-cell:hover) {
  background: var(--ant-color-fill-tertiary);
}

/* 拖拽表格业务列样式 */
.status-cell {
  width: 120px;
  min-width: 120px;
  max-width: 120px;
}

.days-cell {
  flex: 4;
  min-width: 0;
}

.time-cell {
  flex: 1;
  min-width: 120px;
  max-width: 200px;
}
</style>
