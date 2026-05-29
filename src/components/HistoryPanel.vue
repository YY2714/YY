<template>
  <div class="bg-white rounded-2xl shadow-sm overflow-hidden">
    <!-- 顶部筛选 -->
    <div class="p-4 border-b bg-gray-50">
      <div class="flex items-center justify-between">
        <h2 class="text-lg font-bold text-gray-800">交易记录</h2>
        <div class="flex items-center gap-3">
          <div class="flex items-center gap-1 bg-white rounded-lg p-1 shadow-sm">
            <button
              v-for="filter in filters"
              :key="filter.id"
              @click="selectedFilter = filter.id"
              :class="[
                'px-4 py-2 rounded-md text-sm font-medium transition-all duration-200',
                selectedFilter === filter.id
                  ? 'bg-blue-500 text-white'
                  : 'text-gray-600 hover:bg-gray-100'
              ]"
            >
              {{ filter.name }}
            </button>
          </div>
          <div class="relative">
            <select v-model="selectedDateRange" class="appearance-none px-4 py-2 pr-8 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 text-sm">
              <option value="today">今天</option>
              <option value="week">本周</option>
              <option value="month">本月</option>
              <option value="all">全部</option>
            </select>
            <svg class="absolute right-2 top-1/2 transform -translate-y-1/2 w-4 h-4 text-gray-400 pointer-events-none" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
            </svg>
          </div>
        </div>
      </div>
    </div>

    <!-- 统计卡片 -->
    <div class="p-6 grid grid-cols-2 md:grid-cols-4 gap-4">
      <div class="bg-gradient-to-br from-blue-500 to-blue-600 rounded-xl p-4 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-blue-100 text-sm">交易笔数</p>
            <p class="text-2xl font-bold mt-1">{{ stats.totalCount }}</p>
          </div>
          <div class="w-10 h-10 bg-white bg-opacity-20 rounded-lg flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 9V7a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2m2 4h10a2 2 0 002-2v-6a2 2 0 00-2-2H9a2 2 0 00-2 2v6a2 2 0 002 2zm7-5a2 2 0 11-4 0 2 2 0 014 0z"></path>
            </svg>
          </div>
        </div>
      </div>
      <div class="bg-gradient-to-br from-green-500 to-green-600 rounded-xl p-4 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-green-100 text-sm">消费金额</p>
            <p class="text-2xl font-bold mt-1">¥{{ stats.consumeAmount.toFixed(2) }}</p>
          </div>
          <div class="w-10 h-10 bg-white bg-opacity-20 rounded-lg flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path>
            </svg>
          </div>
        </div>
      </div>
      <div class="bg-gradient-to-br from-blue-400 to-blue-500 rounded-xl p-4 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-blue-100 text-sm">充值金额</p>
            <p class="text-2xl font-bold mt-1">¥{{ stats.rechargeAmount.toFixed(2) }}</p>
          </div>
          <div class="w-10 h-10 bg-white bg-opacity-20 rounded-lg flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
        </div>
      </div>
      <div class="bg-gradient-to-br from-orange-500 to-orange-600 rounded-xl p-4 text-white">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-orange-100 text-sm">核销金额</p>
            <p class="text-2xl font-bold mt-1">¥{{ stats.verifyAmount.toFixed(2) }}</p>
          </div>
          <div class="w-10 h-10 bg-white bg-opacity-20 rounded-lg flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
        </div>
      </div>
    </div>

    <!-- 交易列表 -->
    <div class="divide-y divide-gray-100">
      <div v-if="filteredOrders.length === 0" class="flex flex-col items-center justify-center py-16 text-gray-400">
        <svg class="w-16 h-16 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
        </svg>
        <p>暂无交易记录</p>
      </div>
      <div v-else>
        <div
          v-for="order in filteredOrders"
          :key="order.id"
          class="p-4 hover:bg-gray-50 transition-colors"
        >
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-4">
              <div :class="[
                'w-12 h-12 rounded-xl flex items-center justify-center',
                getTypeBg(order.type)
              ]">
                <component :is="getTypeIcon(order.type)" class="w-6 h-6" :class="getTypeColor(order.type)" />
              </div>
              <div>
                <div class="flex items-center gap-2">
                  <span class="font-medium text-gray-800">{{ getTypeName(order.type) }}</span>
                  <span :class="[
                    'px-2 py-0.5 text-xs rounded-full',
                    order.status === 'success' ? 'bg-green-100 text-green-600' : 'bg-gray-100 text-gray-500'
                  ]">
                    {{ order.status === 'success' ? '成功' : '失败' }}
                  </span>
                </div>
                <p class="text-sm text-gray-500 mt-1">{{ order.time }} | {{ order.orderNo }}</p>
              </div>
            </div>
            <div class="text-right">
              <p :class="[
                'text-lg font-bold',
                order.type === 'consume' || order.type === 'verify' ? 'text-red-500' : 'text-green-600'
              ]">
                {{ order.type === 'consume' || order.type === 'verify' ? '-' : '+' }}¥{{ order.amount.toFixed(2) }}
              </p>
              <p v-if="order.paymentMethod" class="text-sm text-gray-400">{{ order.paymentMethod }}</p>
            </div>
          </div>
          <div v-if="order.details" class="mt-3 pl-16">
            <div class="bg-gray-50 rounded-lg p-3">
              <p class="text-sm text-gray-500">{{ order.details }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 分页 -->
    <div v-if="filteredOrders.length > 0" class="p-4 border-t bg-gray-50">
      <div class="flex items-center justify-between">
        <span class="text-sm text-gray-500">共 {{ filteredOrders.length }} 条记录</span>
        <div class="flex items-center gap-2">
          <button
            @click="currentPage > 1 && currentPage--"
            :disabled="currentPage <= 1"
            :class="[
              'px-3 py-1 rounded-lg text-sm transition-colors',
              currentPage <= 1 ? 'bg-gray-200 text-gray-400 cursor-not-allowed' : 'bg-white hover:bg-gray-100 text-gray-700'
            ]"
          >
            上一页
          </button>
          <span class="text-sm text-gray-600">{{ currentPage }} / {{ totalPages }}</span>
          <button
            @click="currentPage < totalPages && currentPage++"
            :disabled="currentPage >= totalPages"
            :class="[
              'px-3 py-1 rounded-lg text-sm transition-colors',
              currentPage >= totalPages ? 'bg-gray-200 text-gray-400 cursor-not-allowed' : 'bg-white hover:bg-gray-100 text-gray-700'
            ]"
          >
            下一页
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const selectedFilter = ref('all')
const selectedDateRange = ref('today')
const currentPage = ref(1)
const pageSize = ref(10)

const filters = [
  { id: 'all', name: '全部' },
  { id: 'consume', name: '消费' },
  { id: 'recharge', name: '充值' },
  { id: 'verify', name: '核销' }
]

const orders = ref([
  { id: 1, type: 'consume', amount: 68.00, orderNo: 'POS20240608001', time: '2024-06-08 14:32:18', status: 'success', paymentMethod: '微信支付', details: '芝士汉堡 x1, 薯条(大) x1, 可乐(中杯) x1' },
  { id: 2, type: 'recharge', amount: 200.00, orderNo: 'POS20240608002', time: '2024-06-08 13:45:22', status: 'success', paymentMethod: '支付宝' },
  { id: 3, type: 'verify', amount: 20.00, orderNo: 'POS20240608003', time: '2024-06-08 12:18:05', status: 'success', details: '满减优惠券 ¥20' },
  { id: 4, type: 'consume', amount: 45.00, orderNo: 'POS20240608004', time: '2024-06-08 11:30:45', status: 'success', paymentMethod: '会员卡', details: '炸鸡套餐 x1' },
  { id: 5, type: 'consume', amount: 32.00, orderNo: 'POS20240607005', time: '2024-06-07 16:22:33', status: 'success', paymentMethod: '微信支付', details: '巧克力蛋糕 x1' },
  { id: 6, type: 'recharge', amount: 500.00, orderNo: 'POS20240607006', time: '2024-06-07 15:10:12', status: 'success', paymentMethod: '银行卡' },
  { id: 7, type: 'verify', amount: 10.00, orderNo: 'POS20240607007', time: '2024-06-07 14:45:55', status: 'success', details: '新人专享券 ¥10' },
  { id: 8, type: 'consume', amount: 28.00, orderNo: 'POS20240607008', time: '2024-06-07 10:20:30', status: 'success', paymentMethod: '支付宝', details: '芝士汉堡 x1' },
  { id: 9, type: 'consume', amount: 18.00, orderNo: 'POS20240606009', time: '2024-06-06 18:55:17', status: 'success', paymentMethod: '微信支付', details: '奶茶(大杯) x1' },
  { id: 10, type: 'verify', amount: 5.00, orderNo: 'POS20240606010', time: '2024-06-06 17:30:40', status: 'success', details: '饮品折扣券 ¥5' },
  { id: 11, type: 'recharge', amount: 100.00, orderNo: 'POS20240606011', time: '2024-06-06 12:00:25', status: 'success', paymentMethod: '微信支付' },
  { id: 12, type: 'consume', amount: 88.00, orderNo: 'POS20240605012', time: '2024-06-05 19:42:10', status: 'success', paymentMethod: '会员卡', details: '精美礼盒 x1' }
])

const filteredOrders = computed(() => {
  let result = orders.value
  
  if (selectedFilter.value !== 'all') {
    result = result.filter(o => o.type === selectedFilter.value)
  }
  
  return result
})

const totalPages = computed(() => {
  return Math.ceil(filteredOrders.value.length / pageSize.value)
})

const stats = computed(() => {
  const consume = orders.value.filter(o => o.type === 'consume').reduce((sum, o) => sum + o.amount, 0)
  const recharge = orders.value.filter(o => o.type === 'recharge').reduce((sum, o) => sum + o.amount, 0)
  const verify = orders.value.filter(o => o.type === 'verify').reduce((sum, o) => sum + o.amount, 0)
  
  return {
    totalCount: orders.value.length,
    consumeAmount: consume,
    rechargeAmount: recharge,
    verifyAmount: verify
  }
})

const getTypeName = (type) => {
  const names = { consume: '消费', recharge: '充值', verify: '核销' }
  return names[type] || type
}

const getTypeBg = (type) => {
  const bg = { consume: 'bg-red-100', recharge: 'bg-green-100', verify: 'bg-orange-100' }
  return bg[type] || 'bg-gray-100'
}

const getTypeColor = (type) => {
  const color = { consume: 'text-red-600', recharge: 'text-green-600', verify: 'text-orange-600' }
  return color[type] || 'text-gray-600'
}

const getTypeIcon = (type) => {
  const icons = {
    consume: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path></svg>' },
    recharge: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>' },
    verify: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>' }
  }
  return icons[type] || icons.consume
}
</script>
