<template>
  <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
    <!-- 左侧商品列表 -->
    <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm overflow-hidden">
      <div class="p-4 border-b bg-gray-50">
        <div class="flex items-center justify-between">
          <h2 class="text-lg font-bold text-gray-800">商品列表</h2>
          <div class="flex items-center gap-2">
            <div class="relative">
              <input
                v-model="searchQuery"
                type="text"
                placeholder="搜索商品..."
                class="pl-10 pr-4 py-2 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 w-64"
              />
              <svg class="absolute left-3 top-1/2 transform -translate-y-1/2 w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
              </svg>
            </div>
            <select v-model="selectedCategory" class="px-4 py-2 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option value="">全部分类</option>
              <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.name }}</option>
            </select>
          </div>
        </div>
      </div>
      <div class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-5 gap-3 p-4 max-h-96 overflow-y-auto">
        <div
          v-for="product in filteredProducts"
          :key="product.id"
          @click="addToCart(product)"
          class="bg-gray-50 rounded-xl p-3 hover:bg-blue-50 hover:shadow-md cursor-pointer transition-all duration-200 group"
        >
          <div class="w-full aspect-square bg-white rounded-lg flex items-center justify-center mb-2 overflow-hidden">
            <div :class="['w-16 h-16 rounded-lg flex items-center justify-center', product.bgColor]">
              <component :is="product.icon" class="w-8 h-8" :class="product.iconColor" />
            </div>
          </div>
          <h3 class="text-sm font-medium text-gray-800 truncate">{{ product.name }}</h3>
          <p class="text-lg font-bold text-orange-500 mt-1">¥{{ product.price.toFixed(2) }}</p>
        </div>
      </div>
    </div>

    <!-- 右侧购物车 -->
    <div class="bg-white rounded-2xl shadow-sm overflow-hidden flex flex-col">
      <div class="p-4 border-b bg-gray-50">
        <div class="flex items-center justify-between">
          <h2 class="text-lg font-bold text-gray-800">购物车</h2>
          <button v-if="cartItems.length > 0" @click="clearCart" class="text-sm text-red-500 hover:text-red-600">清空</button>
        </div>
      </div>
      <div class="flex-1 p-4 overflow-y-auto">
        <div v-if="cartItems.length === 0" class="flex flex-col items-center justify-center h-full text-gray-400">
          <svg class="w-16 h-16 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path>
          </svg>
          <p>购物车为空</p>
          <p class="text-sm">请选择商品</p>
        </div>
        <div v-else class="space-y-3">
          <div
            v-for="item in cartItems"
            :key="item.id"
            class="flex items-center gap-3 p-3 bg-gray-50 rounded-xl"
          >
            <div :class="['w-12 h-12 rounded-lg flex items-center justify-center bg-white', item.bgColor]">
              <component :is="item.icon" class="w-6 h-6" :class="item.iconColor" />
            </div>
            <div class="flex-1 min-w-0">
              <h4 class="text-sm font-medium text-gray-800 truncate">{{ item.name }}</h4>
              <p class="text-orange-500 font-bold">¥{{ item.price.toFixed(2) }}</p>
            </div>
            <div class="flex items-center gap-2">
              <button @click="decreaseQty(item)" class="w-7 h-7 rounded-full bg-white border border-gray-200 flex items-center justify-center hover:bg-gray-100">
                <svg class="w-4 h-4 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 12H4"></path>
                </svg>
              </button>
              <span class="w-8 text-center font-medium">{{ item.quantity }}</span>
              <button @click="increaseQty(item)" class="w-7 h-7 rounded-full bg-blue-500 text-white flex items-center justify-center hover:bg-blue-600">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
      <div class="p-4 border-t bg-gray-50">
        <div class="flex items-center justify-between mb-4">
          <span class="text-gray-600">商品数量</span>
          <span class="font-medium">{{ totalQuantity }} 件</span>
        </div>
        <div class="flex items-center justify-between mb-4">
          <span class="text-gray-600">合计金额</span>
          <span class="text-2xl font-bold text-orange-500">¥{{ totalAmount.toFixed(2) }}</span>
        </div>
        <button
          @click="submitOrder"
          :disabled="cartItems.length === 0"
          :class="[
            'w-full py-4 rounded-xl font-bold text-lg transition-all duration-200',
            cartItems.length > 0
              ? 'bg-orange-500 hover:bg-orange-600 text-white shadow-lg shadow-orange-200'
              : 'bg-gray-200 text-gray-400 cursor-not-allowed'
          ]"
        >
          结算支付
        </button>
      </div>
    </div>
  </div>

  <!-- 支付弹窗 -->
  <div v-if="showPaymentModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-2xl p-6 w-full max-w-md mx-4 slide-up">
      <div class="text-center mb-6">
        <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-8 h-8 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
          </svg>
        </div>
        <h3 class="text-xl font-bold text-gray-800">确认支付</h3>
        <p class="text-gray-500 mt-1">请选择支付方式</p>
      </div>
      <div class="text-center mb-6">
        <span class="text-gray-600">应付金额</span>
        <p class="text-3xl font-bold text-orange-500 mt-1">¥{{ totalAmount.toFixed(2) }}</p>
      </div>
      <div class="space-y-3 mb-6">
        <button
          v-for="method in paymentMethods"
          :key="method.id"
          @click="selectedPayment = method.id"
          :class="[
            'w-full flex items-center gap-4 p-4 rounded-xl border-2 transition-all duration-200',
            selectedPayment === method.id
              ? 'border-blue-500 bg-blue-50'
              : 'border-gray-200 hover:border-gray-300'
          ]"
        >
          <div :class="[
            'w-10 h-10 rounded-lg flex items-center justify-center',
            method.bgColor
          ]">
            <component :is="method.icon" class="w-6 h-6" :class="method.iconColor" />
          </div>
          <span class="font-medium text-gray-800">{{ method.name }}</span>
          <div v-if="selectedPayment === method.id" class="ml-auto">
            <svg class="w-5 h-5 text-blue-500" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
            </svg>
          </div>
        </button>
      </div>
      <div class="flex gap-3">
        <button @click="showPaymentModal = false" class="flex-1 py-3 border border-gray-200 rounded-xl font-medium text-gray-600 hover:bg-gray-50">
          取消
        </button>
        <button @click="processPayment" class="flex-1 py-3 bg-orange-500 rounded-xl font-medium text-white hover:bg-orange-600">
          确认支付
        </button>
      </div>
    </div>
  </div>

  <!-- 支付成功弹窗 -->
  <div v-if="showSuccessModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-2xl p-6 w-full max-w-md mx-4 text-center slide-up">
      <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
        <svg class="w-10 h-10 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
        </svg>
      </div>
      <h3 class="text-xl font-bold text-gray-800 mb-2">支付成功</h3>
      <p class="text-gray-500 mb-4">订单已完成，感谢您的消费</p>
      <div class="bg-gray-50 rounded-xl p-4 mb-6 text-left">
        <div class="flex justify-between text-sm mb-2">
          <span class="text-gray-500">订单号</span>
          <span class="font-medium">{{ orderNo }}</span>
        </div>
        <div class="flex justify-between">
          <span class="text-gray-500">支付金额</span>
          <span class="font-bold text-orange-500">¥{{ totalAmount.toFixed(2) }}</span>
        </div>
      </div>
      <button @click="closeSuccessModal" class="w-full py-3 bg-blue-500 rounded-xl font-medium text-white hover:bg-blue-600">
        完成
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const searchQuery = ref('')
const selectedCategory = ref('')
const showPaymentModal = ref(false)
const showSuccessModal = ref(false)
const selectedPayment = ref('wechat')
const orderNo = ref('')

const categories = [
  { id: 'food', name: '餐饮' },
  { id: 'drink', name: '饮品' },
  { id: 'snack', name: '零食' },
  { id: 'gift', name: '礼品' }
]

const products = [
  { id: 1, name: '芝士汉堡', price: 28.00, category: 'food', bgColor: 'bg-orange-100', iconColor: 'text-orange-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path></svg>' } },
  { id: 2, name: '薯条(大)', price: 18.00, category: 'food', bgColor: 'bg-yellow-100', iconColor: 'text-yellow-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h7"></path></svg>' } },
  { id: 3, name: '可乐(中杯)', price: 12.00, category: 'drink', bgColor: 'bg-red-100', iconColor: 'text-red-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 21l1.65-3.8a9 9 0 113.4 2.9L3 21"></path></svg>' } },
  { id: 4, name: '拿铁咖啡', price: 22.00, category: 'drink', bgColor: 'bg-amber-100', iconColor: 'text-amber-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>' } },
  { id: 5, name: '薯片套餐', price: 15.00, category: 'snack', bgColor: 'bg-yellow-100', iconColor: 'text-yellow-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z"></path></svg>' } },
  { id: 6, name: '巧克力蛋糕', price: 32.00, category: 'food', bgColor: 'bg-gray-100', iconColor: 'text-gray-700', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>' } },
  { id: 7, name: '矿泉水', price: 3.00, category: 'drink', bgColor: 'bg-cyan-100', iconColor: 'text-cyan-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 21l1.65-3.8a9 9 0 113.4 2.9L3 21"></path></svg>' } },
  { id: 8, name: '精美礼盒', price: 88.00, category: 'gift', bgColor: 'bg-purple-100', iconColor: 'text-purple-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"></path></svg>' } },
  { id: 9, name: '炸鸡套餐', price: 45.00, category: 'food', bgColor: 'bg-orange-100', iconColor: 'text-orange-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>' } },
  { id: 10, name: '奶茶(大杯)', price: 18.00, category: 'drink', bgColor: 'bg-pink-100', iconColor: 'text-pink-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 21l1.65-3.8a9 9 0 113.4 2.9L3 21"></path></svg>' } },
  { id: 11, name: '坚果礼盒', price: 68.00, category: 'gift', bgColor: 'bg-amber-100', iconColor: 'text-amber-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"></path></svg>' } },
  { id: 12, name: '冰淇淋甜筒', price: 15.00, category: 'food', bgColor: 'bg-pink-100', iconColor: 'text-pink-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7H5a2 2 0 00-2 2v9a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-3m-1 4l-3 3m0 0l-3-3m3 3V4"></path></svg>' } }
]

const cartItems = ref([])

const paymentMethods = [
  { id: 'wechat', name: '微信支付', bgColor: 'bg-green-100', iconColor: 'text-green-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>' } },
  { id: 'alipay', name: '支付宝', bgColor: 'bg-blue-100', iconColor: 'text-blue-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>' } },
  { id: 'card', name: '会员卡', bgColor: 'bg-purple-100', iconColor: 'text-purple-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 4a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h14a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v4a1 1 0 001 1h2a1 1 0 001-1v-4a1 1 0 00-1-1h-2z"></path></svg>' } }
]

const filteredProducts = computed(() => {
  return products.filter(product => {
    const matchesSearch = product.name.toLowerCase().includes(searchQuery.value.toLowerCase())
    const matchesCategory = !selectedCategory.value || product.category === selectedCategory.value
    return matchesSearch && matchesCategory
  })
})

const totalAmount = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + item.price * item.quantity, 0)
})

const totalQuantity = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + item.quantity, 0)
})

const addToCart = (product) => {
  const existingItem = cartItems.value.find(item => item.id === product.id)
  if (existingItem) {
    existingItem.quantity++
  } else {
    cartItems.value.push({ ...product, quantity: 1 })
  }
}

const increaseQty = (item) => {
  item.quantity++
}

const decreaseQty = (item) => {
  if (item.quantity > 1) {
    item.quantity--
  } else {
    cartItems.value = cartItems.value.filter(i => i.id !== item.id)
  }
}

const clearCart = () => {
  cartItems.value = []
}

const submitOrder = () => {
  if (cartItems.value.length === 0) return
  showPaymentModal.value = true
}

const processPayment = () => {
  showPaymentModal.value = false
  orderNo.value = 'POS' + Date.now().toString().slice(-10)
  showSuccessModal.value = true
}

const closeSuccessModal = () => {
  showSuccessModal.value = false
  cartItems.value = []
}
</script>
