<template>
  <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
    <!-- 左侧充值表单 -->
    <div class="bg-white rounded-2xl shadow-sm overflow-hidden">
      <div class="p-6 border-b bg-gradient-to-r from-blue-500 to-blue-600">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 bg-white bg-opacity-20 rounded-xl flex items-center justify-center">
            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
          <div>
            <h2 class="text-xl font-bold text-white">会员充值</h2>
            <p class="text-blue-100 text-sm">为会员账户充值，享受更多优惠</p>
          </div>
        </div>
      </div>
      
      <div class="p-6 space-y-6">
        <!-- 会员信息 -->
        <div class="bg-gray-50 rounded-xl p-4">
          <h3 class="text-sm font-medium text-gray-500 mb-3">会员信息</h3>
          <div class="flex items-center gap-4">
            <div class="w-14 h-14 bg-blue-100 rounded-full flex items-center justify-center">
              <svg class="w-7 h-7 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
              </svg>
            </div>
            <div class="flex-1">
              <div class="flex items-center gap-2">
                <span class="font-bold text-gray-800">{{ memberInfo.name }}</span>
                <span class="px-2 py-0.5 bg-blue-100 text-blue-600 text-xs rounded-full">{{ memberInfo.level }}</span>
              </div>
              <p class="text-sm text-gray-500 mt-1">会员号: {{ memberInfo.id }}</p>
            </div>
            <div class="text-right">
              <p class="text-sm text-gray-500">当前余额</p>
              <p class="text-2xl font-bold text-green-600">¥{{ memberInfo.balance.toFixed(2) }}</p>
            </div>
          </div>
        </div>

        <!-- 充值金额选择 -->
        <div>
          <h3 class="text-sm font-medium text-gray-500 mb-3">选择充值金额</h3>
          <div class="grid grid-cols-4 gap-3">
            <button
              v-for="amount in quickAmounts"
              :key="amount.value"
              @click="rechargeAmount = amount.value"
              :class="[
                'py-3 rounded-xl font-medium transition-all duration-200',
                rechargeAmount === amount.value
                  ? 'bg-blue-500 text-white shadow-lg shadow-blue-200'
                  : 'bg-gray-100 text-gray-700 hover:bg-gray-200'
              ]"
            >
              <span class="text-lg">¥{{ amount.value }}</span>
              <span v-if="amount.bonus" class="block text-xs opacity-75">+{{ amount.bonus }}</span>
            </button>
          </div>
        </div>

        <!-- 自定义金额 -->
        <div>
          <label class="text-sm font-medium text-gray-500 mb-2 block">自定义金额</label>
          <div class="relative">
            <span class="absolute left-4 top-1/2 transform -translate-y-1/2 text-gray-400 text-xl">¥</span>
            <input
              v-model="customAmount"
              type="number"
              placeholder="请输入充值金额"
              class="w-full pl-10 pr-4 py-3 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 text-xl"
              @input="updateRechargeAmount"
            />
          </div>
        </div>

        <!-- 支付方式 -->
        <div>
          <h3 class="text-sm font-medium text-gray-500 mb-3">支付方式</h3>
          <div class="flex gap-3">
            <button
              v-for="method in paymentMethods"
              :key="method.id"
              @click="selectedPayment = method.id"
              :class="[
                'flex-1 flex items-center justify-center gap-2 py-3 rounded-xl border-2 transition-all duration-200',
                selectedPayment === method.id
                  ? 'border-blue-500 bg-blue-50'
                  : 'border-gray-200 hover:border-gray-300'
              ]"
            >
              <component :is="method.icon" class="w-5 h-5" :class="method.iconColor" />
              <span class="font-medium">{{ method.name }}</span>
            </button>
          </div>
        </div>

        <!-- 充值按钮 -->
        <button
          @click="submitRecharge"
          :disabled="rechargeAmount <= 0"
          :class="[
            'w-full py-4 rounded-xl font-bold text-lg transition-all duration-200',
            rechargeAmount > 0
              ? 'bg-gradient-to-r from-blue-500 to-blue-600 hover:from-blue-600 hover:to-blue-700 text-white shadow-lg shadow-blue-200'
              : 'bg-gray-200 text-gray-400 cursor-not-allowed'
          ]"
        >
          确认充值 ¥{{ rechargeAmount.toFixed(2) }}
        </button>
      </div>
    </div>

    <!-- 右侧会员权益 -->
    <div class="space-y-6">
      <!-- 充值优惠 -->
      <div class="bg-white rounded-2xl shadow-sm overflow-hidden">
        <div class="p-4 border-b bg-gradient-to-r from-green-500 to-green-600">
          <h3 class="text-lg font-bold text-white">充值优惠</h3>
        </div>
        <div class="p-4">
          <div class="space-y-3">
            <div v-for="promo in promotions" :key="promo.id" class="flex items-center gap-3 p-3 bg-gray-50 rounded-xl">
              <div class="w-10 h-10 bg-green-100 rounded-lg flex items-center justify-center flex-shrink-0">
                <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                </svg>
              </div>
              <div>
                <p class="font-medium text-gray-800">{{ promo.title }}</p>
                <p class="text-sm text-gray-500">{{ promo.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 会员等级权益 -->
      <div class="bg-white rounded-2xl shadow-sm overflow-hidden">
        <div class="p-4 border-b bg-gradient-to-r from-purple-500 to-purple-600">
          <h3 class="text-lg font-bold text-white">会员等级</h3>
        </div>
        <div class="p-4">
          <div class="space-y-3">
            <div v-for="level in memberLevels" :key="level.id" :class="[
              'p-4 rounded-xl border-2 transition-all duration-200',
              level.id === memberInfo.levelId
                ? 'border-purple-500 bg-purple-50'
                : 'border-gray-100'
            ]">
              <div class="flex items-center justify-between mb-2">
                <span class="font-bold text-gray-800">{{ level.name }}</span>
                <span v-if="level.id === memberInfo.levelId" class="px-2 py-0.5 bg-purple-500 text-white text-xs rounded-full">当前等级</span>
              </div>
              <div class="flex items-center gap-2 text-sm text-gray-500">
                <span>折扣: {{ level.discount }}</span>
                <span class="w-1 h-1 bg-gray-300 rounded-full"></span>
                <span>{{ level.benefits }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- 充值成功弹窗 -->
  <div v-if="showSuccessModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white rounded-2xl p-6 w-full max-w-md mx-4 text-center slide-up">
      <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
        <svg class="w-10 h-10 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
        </svg>
      </div>
      <h3 class="text-xl font-bold text-gray-800 mb-2">充值成功</h3>
      <p class="text-gray-500 mb-4">已成功为您的账户充值</p>
      <div class="bg-gray-50 rounded-xl p-4 mb-6">
        <div class="grid grid-cols-2 gap-4">
          <div>
            <p class="text-sm text-gray-500">充值金额</p>
            <p class="text-xl font-bold text-blue-600">+¥{{ rechargeAmount.toFixed(2) }}</p>
          </div>
          <div>
            <p class="text-sm text-gray-500">当前余额</p>
            <p class="text-xl font-bold text-green-600">¥{{ (memberInfo.balance + rechargeAmount).toFixed(2) }}</p>
          </div>
        </div>
      </div>
      <button @click="closeSuccessModal" class="w-full py-3 bg-blue-500 rounded-xl font-medium text-white hover:bg-blue-600">
        完成
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const rechargeAmount = ref(0)
const customAmount = ref('')
const selectedPayment = ref('wechat')
const showSuccessModal = ref(false)

const memberInfo = ref({
  id: 'VIP2024001',
  name: '张小明',
  level: '黄金会员',
  levelId: 2,
  balance: 1258.00
})

const quickAmounts = [
  { value: 100, bonus: null },
  { value: 200, bonus: '赠20' },
  { value: 500, bonus: '赠60' },
  { value: 1000, bonus: '赠150' }
]

const paymentMethods = [
  { id: 'wechat', name: '微信', bgColor: 'bg-green-100', iconColor: 'text-green-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>' } },
  { id: 'alipay', name: '支付宝', bgColor: 'bg-blue-100', iconColor: 'text-blue-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>' } },
  { id: 'card', name: '银行卡', bgColor: 'bg-purple-100', iconColor: 'text-purple-600', icon: { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 4a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h14a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v4a1 1 0 001 1h2a1 1 0 001-1v-4a1 1 0 00-1-1h-2z"></path></svg>' } }
]

const promotions = [
  { id: 1, title: '充200赠20', description: '充值200元即可获得20元赠送金额' },
  { id: 2, title: '充500赠60', description: '充值500元即可获得60元赠送金额' },
  { id: 3, title: '充1000赠150', description: '充值1000元即可获得150元赠送金额' }
]

const memberLevels = [
  { id: 1, name: '普通会员', discount: '9.5折', benefits: '积分累计' },
  { id: 2, name: '黄金会员', discount: '9折', benefits: '生日礼包 + 专属优惠' },
  { id: 3, name: '铂金会员', discount: '8.5折', benefits: '优先服务 + 专属活动' },
  { id: 4, name: '钻石会员', discount: '8折', benefits: '一对一服务 + 尊享特权' }
]

const updateRechargeAmount = () => {
  const value = parseFloat(customAmount.value) || 0
  rechargeAmount.value = value
}

const submitRecharge = () => {
  if (rechargeAmount.value <= 0) return
  showSuccessModal.value = true
}

const closeSuccessModal = () => {
  showSuccessModal.value = false
  memberInfo.value.balance += rechargeAmount.value
  rechargeAmount.value = 0
  customAmount.value = ''
}
</script>
