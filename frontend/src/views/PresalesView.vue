<template>
  <div class="page-stack">
    <section class="stats-grid">
      <StatCard label="活动数量" :value="presales.length" hint="当前预售批次" :icon="CalendarClock" />
      <StatCard label="总名额" :value="totalQuota" hint="可预约库存" :icon="Package" />
      <StatCard label="已预约" :value="totalReserved" hint="会员预订份数" :icon="ShoppingBag" />
      <StatCard label="订单数" :value="orders.length" hint="预售订单" :icon="ClipboardList" />
    </section>

  <div class="content-grid two-columns">
    <section class="panel">
      <div class="panel-header">
        <h2>预售活动</h2>
      </div>
      <div class="member-select-row">
        <label>
          <span>预约会员</span>
          <select v-model="selectedMemberId" class="member-select">
            <option v-for="member in members" :key="member.id" :value="member.id">
              {{ member.name }}
            </option>
          </select>
        </label>
      </div>
      <div class="card-grid">
        <article v-for="presale in presales" :key="presale.id" class="presale-card">
          <div class="presale-title-row">
            <strong>{{ presale.title }}</strong>
            <span v-if="isAlreadyReserved(presale.id)" class="reserved-badge">已预约</span>
          </div>
          <span>{{ presale.start_date }} 至 {{ presale.end_date }}</span>
          <div class="price-row">
            <b>￥{{ presale.price }}</b>
            <span>原价 ￥{{ presale.original_price }}</span>
          </div>
          <div class="progress-track">
            <div :style="{ width: `${(presale.reserved / presale.quota) * 100}%` }"></div>
          </div>
          <small>已预约 {{ presale.reserved }} / {{ presale.quota }}，{{ presale.pickup_date }} 提货</small>
          <div v-if="isAlreadyReserved(presale.id)" class="reserved-hint">该会员已预约此活动</div>
          <div v-else class="reserve-row">
            <input
              v-model.number="reserveQuantities[presale.id]"
              min="1"
              step="1"
              type="number"
              class="quantity-input"
              :class="{ 'input-error': isQuantityInvalid(presale.id) }"
              @input="validateQuantityInput(presale.id, $event)"
              @keypress="preventNonIntegerKey"
            />
            <button class="secondary-button" :disabled="isQuantityInvalid(presale.id)" @click="reserve(presale.id)">预约</button>
          </div>
          <small v-if="!isAlreadyReserved(presale.id) && isQuantityInvalid(presale.id)" class="quantity-error">{{ quantityErrorText(presale.id) }}</small>
        </article>
      </div>
      <div class="order-list">
        <h3>预约订单</h3>
        <article v-for="order in orders" :key="order.id" class="compact-card">
          <div>
            <strong>订单 #{{ order.id }}</strong>
            <span>{{ memberName(order.member_id) }} · {{ presaleName(order.presale_id) }}</span>
            <span :class="['order-status', order.status]">{{ statusLabel(order.status) }}</span>
          </div>
          <div class="order-actions">
            <b>￥{{ order.amount }} / {{ order.quantity }}份</b>
            <button v-if="order.status === 'reserved'" class="cancel-button" @click="cancelOrder(order.id)">取消</button>
          </div>
        </article>
        <EmptyState v-if="!orders.length" text="暂无预约订单" />
      </div>
    </section>

    <section class="panel">
      <div class="panel-header">
        <h2>新增预售</h2>
      </div>
      <MessageBanner :message="message" :type="messageType" />
      <form class="form-stack" @submit.prevent="submit">
        <label>活动标题<input v-model="form.title" required /></label>
        <label>水果名称<input v-model="form.fruit_name" required /></label>
        <div class="form-row">
          <label>预售价<input v-model.number="form.price" min="0" step="0.1" type="number" /></label>
          <label>原价<input v-model.number="form.original_price" min="0" step="0.1" type="number" /></label>
        </div>
        <div class="form-row">
          <label>开始日期<input v-model="form.start_date" type="date" /></label>
          <label>结束日期<input v-model="form.end_date" type="date" /></label>
        </div>
        <label>提货日期<input v-model="form.pickup_date" type="date" /></label>
        <label>名额<input v-model.number="form.quota" min="1" type="number" /></label>
        <button class="primary-button" type="submit">发布活动</button>
      </form>
    </section>
  </div>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import { CalendarClock, ClipboardList, Package, ShoppingBag } from 'lucide-vue-next'

import { fallbackMembers, fallbackPresales } from '../api/fallback'
import { memberApi } from '../api/members'
import { presaleApi } from '../api/presales'
import EmptyState from '../components/EmptyState.vue'
import MessageBanner from '../components/MessageBanner.vue'
import StatCard from '../components/StatCard.vue'
import { keepList } from '../utils/dataState'

const presales = ref([...fallbackPresales])
const members = ref([...fallbackMembers])
const orders = ref([])
const message = ref('')
const messageType = ref('success')
const reserveQuantities = reactive({})
const quantityErrors = reactive({})
const selectedMemberId = ref(null)
const form = reactive({
  title: '',
  fruit_name: '',
  price: 39.9,
  original_price: 49.9,
  start_date: '2026-06-01',
  end_date: '2026-06-15',
  pickup_date: '2026-06-18',
  quota: 100,
  reserved: 0,
})

const totalQuota = computed(() => presales.value.reduce((sum, item) => sum + item.quota, 0))
const totalReserved = computed(() => presales.value.reduce((sum, item) => sum + item.reserved, 0))

async function loadData() {
  const [presaleList, memberList, orderList] = await Promise.all([
    presaleApi.list().catch(() => fallbackPresales),
    memberApi.list().catch(() => fallbackMembers),
    presaleApi.orders().catch(() => []),
  ])
  presales.value = keepList(presaleList, presales.value)
  members.value = keepList(memberList, members.value)
  orders.value = Array.isArray(orderList) ? orderList : orders.value
  if (!selectedMemberId.value && members.value.length > 0) {
    selectedMemberId.value = members.value[0].id
  }
}

async function submit() {
  try {
    await presaleApi.create({ ...form })
    Object.assign(form, {
      title: '',
      fruit_name: '',
      price: 39.9,
      original_price: 49.9,
      start_date: '2026-06-01',
      end_date: '2026-06-15',
      pickup_date: '2026-06-18',
      quota: 100,
      reserved: 0,
    })
    message.value = '预售活动已发布'
    messageType.value = 'success'
    await loadData()
  } catch (error) {
    message.value = error.message
    messageType.value = 'error'
  }
}

function isAlreadyReserved(presaleId) {
  if (!selectedMemberId.value) return false
  return orders.value.some(
    (o) => o.member_id === selectedMemberId.value && o.presale_id === presaleId && o.status === 'reserved'
  )
}

function ensureQuantityInit(presaleId) {
  if (reserveQuantities[presaleId] === undefined || reserveQuantities[presaleId] === null) {
    reserveQuantities[presaleId] = 1
  }
}

function isPositiveInteger(val) {
  if (val === undefined || val === null || val === '') return false
  const n = Number(val)
  return Number.isInteger(n) && n > 0
}

function isQuantityInvalid(presaleId) {
  ensureQuantityInit(presaleId)
  return !isPositiveInteger(reserveQuantities[presaleId])
}

function quantityErrorText(presaleId) {
  ensureQuantityInit(presaleId)
  const val = reserveQuantities[presaleId]
  if (val === undefined || val === null || val === '') return '请输入数量'
  const n = Number(val)
  if (isNaN(n)) return '请输入有效数字'
  if (!Number.isInteger(n)) return '数量必须是整数'
  if (n <= 0) return '预售下单数量必须大于零'
  return '数量无效'
}

function preventNonIntegerKey(e) {
  const allowedKeys = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
  if (e.key && !allowedKeys.includes(e.key) && !['Backspace', 'Delete', 'ArrowLeft', 'ArrowRight', 'Tab'].includes(e.key)) {
    e.preventDefault()
  }
}

function validateQuantityInput(presaleId, e) {
  ensureQuantityInit(presaleId)
  const val = e.target.value
  if (val === '' || val === null || val === undefined) {
    quantityErrors[presaleId] = true
    return
  }
  const n = Number(val)
  if (isNaN(n) || !Number.isInteger(n) || n <= 0) {
    quantityErrors[presaleId] = true
  } else {
    quantityErrors[presaleId] = false
  }
}

async function reserve(presaleId) {
  ensureQuantityInit(presaleId)
  const raw = reserveQuantities[presaleId]
  const quantity = Number(raw)
  if (!isPositiveInteger(raw)) {
    message.value = isPositiveInteger(quantity) ? '预售下单数量必须大于零' : '请输入有效的正整数数量'
    if (!isPositiveInteger(quantity)) {
      if (isNaN(quantity)) message.value = '请输入有效数字'
      else if (!Number.isInteger(quantity)) message.value = '数量必须是整数，不能输入小数'
      else if (quantity <= 0) message.value = '预售下单数量必须大于零'
    }
    messageType.value = 'error'
    return
  }
  if (!selectedMemberId.value) {
    message.value = '请先选择预约会员'
    messageType.value = 'error'
    return
  }
  try {
    await presaleApi.reserve({ member_id: selectedMemberId.value, presale_id: presaleId, quantity })
    reserveQuantities[presaleId] = 1
    message.value = '预约成功'
    messageType.value = 'success'
    await loadData()
  } catch (error) {
    message.value = error.message
    if (error.status === 409) {
      messageType.value = 'info'
    } else if (error.status === 500) {
      messageType.value = 'warning'
    } else {
      messageType.value = 'error'
    }
  }
}

async function cancelOrder(orderId) {
  try {
    await presaleApi.cancel(orderId)
    message.value = '订单已取消，名额已释放'
    messageType.value = 'success'
    await loadData()
  } catch (error) {
    message.value = error.message
    if (error.status === 500) {
      messageType.value = 'warning'
    } else {
      messageType.value = 'error'
    }
  }
}

function statusLabel(status) {
  const map = { reserved: '已预约', cancelled: '已取消' }
  return map[status] || status
}

function memberName(memberId) {
  return members.value.find((member) => member.id === memberId)?.name || `会员${memberId}`
}

function presaleName(presaleId) {
  return presales.value.find((presale) => presale.id === presaleId)?.title || `活动${presaleId}`
}

onMounted(loadData)
</script>
