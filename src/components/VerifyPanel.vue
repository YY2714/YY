<template>
  <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
    <!-- 左侧核销区域 -->
    <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm overflow-hidden">
      <div class="p-6 border-b bg-gradient-to-r from-orange-500 to-orange-600">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 bg-white bg-opacity-20 rounded-xl flex items-center justify-center">
            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
          <div>
            <h2 class="text-xl font-bold text-white">优惠券核销</h2>
            <p class="text-orange-100 text-sm">扫描二维码或输入券码进行核销</p>
          </div>
        </div>
      </div>

      <div class="p-8">
        <!-- 扫码区域 -->
        <div class="relative mx-auto w-80 h-80 bg-gray-100 rounded-2xl border-2 border-dashed border-gray-300 flex flex-col items-center justify-center mb-8">
          <div class="w-24 h-24 bg-white rounded-xl shadow-lg flex items-center justify-center mb-4">
            <svg class="w-12 h-12 text-orange-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0v3m0-3h2m-2 0H9"></path>
            </svg>
          </div>
          <p class="text-gray-600 font-medium">扫码核销</p>
          <p class="text-sm text-gray-400 mt-1">将二维码对准扫描框</p>
          <div v-if="isScanning" class="absolute inset-4 border-4 border-orange-500 rounded-xl animate-pulse"></div>
        </div>

        <!-- 手动输入券码 -->
        <div class="max-w-md mx-auto">
          <label class="text-sm font-medium text-gray-500 mb-2 block">或手动输入券码</label>
          <div class="flex gap-3">
            <input
              v-model="couponCode"
              type="text"
              placeholder="请输入优惠券码"
              class="flex-1 px-4 py-3 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-orange-500 text-lg"
              @keyup.enter="verifyCoupon"
            />
            <button @click="verifyCoupon" class="px-6 py-3 bg-orange-500 text-white rounded-xl font-medium hover:bg-orange-600 transition-colors">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- 右侧优惠券列表 -->
    <div class="bg-white rounded-2xl shadow-sm overflow-hidden flex flex-col">
      <div class="p-4 border-b bg-gray-50">
        <div class="flex items-center justify-between">
          <h3 class="font-bold text-gray-800">可用优惠券</h3>
          <span class="px-3 py-1 bg-orange-100 text-orange-600 text-sm rounded-full">{{ availableCoupons.length }} 张</span>
        </div>
      </div>
      <div class="flex-1 overflow-y-auto p-4 space-y-3">
        <div v-if="availableCoupons.length === 0" class="flex flex-col items-center justify-center h-full text-gray-400">
          <svg class="w-16 h-16 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
          </svg>
          <p>暂无可用优惠券</p>
        </div>
        <div
          v-for="coupon in availableCoupons"
          :key="coupon.id"
          @click="selectCoupon(coupon)"
          :class="[
            'p-4 rounded-xl border-2 cursor-pointer transition-all duration-200',
            selectedCoupon?.id === coupon.id
              ? 'border-orange-500 bg-orange-50'
              : 'border-gray-100 hover:border-gray-200'
          ]"
        >
          <div class="flex items-start gap-3">
            <div class="flex-shrink-0">
              <span class="text-2xl font-bold text-orange-500">¥{{ coupon.value }}</span>
              <span v-if="coupon.minAmount" class="text-xs text-gray-400 block">满{{ coupon.minAmount }}可用</span>
            </div>
            <div class="flex-1 min-w-0">
              <h4 class="font-medium text-gray-800 truncate">{{ coupon.name }}</h4>
              <p class="text-sm text-gray-500 mt-1">{{ coupon.description }}</p>
              <div class="flex items-center gap-2 mt-2">
                <span class="text-xs text-gray-400">{{ coupon.validDate }}</span>
                <span :class="[
                  'px-2 py-0.5 text-xs rounded-full',
                  coupon.status === 'available' ? 'bg-green-100 text-green-600' : 'bg-gray-100 text-gray-500'
                ]">
                  {{ coupon.status === 'available' ? '可使用' : '已使用' }}
                </span>
              </div>
            </div>
          </div>
          <button
            v-if="coupon.status === 'available'"
            @click.stop="verifySelectedCoupon(coupon)"
            class="mt-3 w-full py-2 bg-orange-500 text-white rounded-lg font-medium text-sm hover:bg-orange-600"
          >
            立即核销
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 优惠券详情弹窗 -->
  <div v-if="showCouponDetail" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-2xl p-6 w-full max-w-md mx-4 slide-up">
      <div class="bg-gradient-to-r from-orange-500 to-orange-600 rounded-xl p-6 text-white mb-6">
        <div class="flex items-start justify-between">
          <div>
            <span class="text-4xl font-bold">¥{{ selectedCoupon?.value }}</span>
            <span v-if="selectedCoupon?.minAmount" class="text-orange-200 ml-2">满{{ selectedCoupon.minAmount }}可用</span>
          </div>
          <span :class="[
            'px-3 py-1 rounded-full text-sm',
            selectedCoupon?.status === 'available' ? 'bg-green-400' : 'bg-gray-400'
          ]">
            {{ selectedCoupon?.status === 'available' ? '可使用' : '已使用' }}
          </span>
        </div>
        <h3 class="text-xl font-bold mt-4">{{ selectedCoupon?.name }}</h3>
        <p class="text-orange-100 text-sm mt-1">{{ selectedCoupon?.description }}</p>
      </div>
      <div class="space-y-3 mb-6">
        <div class="flex items-center justify-between py-2 border-b border-gray-100">
          <span class="text-gray-500">优惠券码</span>
          <span class="font-mono font-medium">{{ selectedCoupon?.code }}</span>
        </div>
        <div class="flex items-center justify-between py-2 border-b border-gray-100">
          <span class="text-gray-500">有效期</span>
          <span class="font-medium">{{ selectedCoupon?.validDate }}</span>
        </div>
        <div class="flex items-center justify-between py-2">
          <span class="text-gray-500">适用范围</span>
          <span class="font-medium">{{ selectedCoupon?.scope }}</span>
        </div>
      </div>
      <div class="flex gap-3">
        <button @click="showCouponDetail = false" class="flex-1 py-3 border border-gray-200 rounded-xl font-medium text-gray-600 hover:bg-gray-50">
          关闭
        </button>
        <button
          v-if="selectedCoupon?.status === 'available'"
          @click="verifySelectedCoupon(selectedCoupon)"
          class="flex-1 py-3 bg-orange-500 rounded-xl font-medium text-white hover:bg-orange-600"
        >
          立即核销
        </button>
      </div>
    </div>
  </div>

  <!-- 核销成功弹窗 -->
  <div v-if="showSuccessModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-2xl p-6 w-full max-w-md mx-4 text-center slide-up">
      <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
        <svg class="w-10 h-10 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
        </svg>
      </div>
      <h3 class="text-xl font-bold text-gray-800 mb-2">核销成功</h3>
      <p class="text-gray-500 mb-4">优惠券已成功核销</p>
      <div class="bg-gray-50 rounded-xl p-4 mb-6">
        <div class="flex items-center justify-center gap-2 mb-2">
          <span class="text-gray-500">核销金额</span>
          <span class="text-2xl font-bold text-orange-500">-¥{{ verifiedCoupon?.value }}</span>
        </div>
        <p class="text-sm text-gray-400">{{ verifiedCoupon?.name }}</p>
      </div>
      <button @click="closeSuccessModal" class="w-full py-3 bg-orange-500 rounded-xl font-medium text-white hover:bg-orange-600">
        完成
      </button>
    </div>
  </div>

  <!-- 核销失败弹窗 -->
  <div v-if="showErrorModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-2xl p-6 w-full max-w-md mx-4 text-center slide-up">
      <div class="w-20 h-20 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-4">
        <svg class="w-10 h-10 text-red-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
        </svg>
      </div>
      <h3 class="text-xl font-bold text-gray-800 mb-2">核销失败</h3>
      <p class="text-gray-500 mb-6">{{ errorMessage }}</p>
      <button @click="showErrorModal = false" class="w-full py-3 bg-gray-200 rounded-xl font-medium text-gray-700 hover:bg-gray-300">
        确定
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const couponCode = ref('')
const selectedCoupon = ref(null)
const showCouponDetail = ref(false)
const showSuccessModal = ref(false)
const showErrorModal = ref(false)
const errorMessage = ref('')
const verifiedCoupon = ref(null)
const isScanning = ref(false)

const availableCoupons = ref([
  { id: 1, name: '新人专享券', value: 10, minAmount: 50, description: '新用户首次消费专享', code: 'NEW2024001', validDate: '2024-01-01 ~ 2024-12-31', scope: '全场通用', status: 'available' },
  { id: 2, name: '满减优惠券', value: 20, minAmount: 100, description: '满100减20', code: 'SAVE2024002', validDate: '2024-06-01 ~ 2024-06-30', scope: '餐饮类', status: 'available' },
  { id: 3, name: '饮品折扣券', value: 5, minAmount: 20, description: '指定饮品立减5元', code: 'DRINK2024003', validDate: '2024-06-01 ~ 2024-06-30', scope: '饮品区', status: 'available' },
  { id: 4, name: '会员生日券', value: 50, minAmount: null, description: '生日当月专享', code: 'BDAY2024004', validDate: '2024-06-01 ~ 2024-06-30', scope: '全场通用', status: 'used' },
  { id: 5, name: '限时特惠券', value: 15, minAmount: 80, description: '限时抢购专享', code: 'FLASH2024005', validDate: '2024-06-05 ~ 2024-06-05', scope: '零食区', status: 'available' }
])

const selectCoupon = (coupon) => {
  selectedCoupon.value = coupon
  showCouponDetail.value = true
}

const verifyCoupon = () => {
  if (!couponCode.value.trim()) {
    errorMessage.value = '请输入优惠券码'
    showErrorModal.value = true
    return
  }
  
  const coupon = availableCoupons.value.find(c => c.code === couponCode.value.toUpperCase())
  
  if (!coupon) {
    errorMessage.value = '未找到该优惠券'
    showErrorModal.value = true
    return
  }
  
  if (coupon.status !== 'available') {
    errorMessage.value = '该优惠券已使用或已过期'
    showErrorModal.value = true
    return
  }
  
  verifiedCoupon.value = coupon
  coupon.status = 'used'
  showSuccessModal.value = true
  couponCode.value = ''
}

const verifySelectedCoupon = (coupon) => {
  showCouponDetail.value = false
  verifiedCoupon.value = coupon
  coupon.status = 'used'
  showSuccessModal.value = true
}

const closeSuccessModal = () => {
  showSuccessModal.value = false
  selectedCoupon.value = null
  verifiedCoupon.value = null
}
</script>
