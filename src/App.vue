﻿﻿﻿﻿﻿﻿﻿﻿<template>
  <div class="min-h-screen bg-gray-200 flex items-center justify-center p-4">
    <div class="w-[360px] h-[640px] bg-gray-800 rounded-[32px] p-2 shadow-2xl">
      <div class="w-full h-full bg-gray-100 rounded-[28px] overflow-hidden">
        <!-- 听筒区域 -->
        <div class="w-24 h-3 bg-gray-800 rounded-full mx-auto mt-1"></div>
        
        <!-- 内容区域 -->
        <div class="h-[calc(100%-12px)] flex flex-col relative">
          <!-- 登录页面 -->
          <div v-if="currentPage === 'login'" class="h-full flex flex-col">
            <!-- 手机状态栏 -->
            <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-1">
                  <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
                  </svg>
                  <span class="text-white text-xs font-medium">4G</span>
                </div>
                <span class="text-white text-sm font-medium">{{ currentTime }}</span>
                <div class="flex items-center gap-1">
                  <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
                  </svg>
                  <span class="text-white text-xs font-medium">85%</span>
                </div>
              </div>
            </header>
            
            <!-- 登录内容区域 -->
            <div class="flex-1 flex flex-col bg-gradient-to-br from-blue-600 to-blue-800 px-3">
              <div class="flex-1 flex flex-col justify-start pt-6">
                <div class="text-center mb-3">
                  <div class="w-12 h-12 bg-white rounded-full flex items-center justify-center mx-auto mb-2 shadow-lg">
                    <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"></path>
                    </svg>
                  </div>
                  <h1 class="text-base font-bold text-white">上海公交消费POS登录</h1>
                </div>
                
                <div class="bg-white rounded-xl shadow-lg p-3">
                  <div class="space-y-2.5">
                    <div>
                      <label class="block text-xs font-medium text-gray-600 mb-1">用户名</label>
                      <input
                        v-model="loginForm.username"
                        type="text"
                        placeholder="请输入用户名"
                        class="w-full px-3 py-2 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 text-sm"
                        :class="{ 'ring-2 ring-blue-500': activeInput === 'username' }"
                        @focus="activeInput = 'username'; showKeyboard()"
                      />
                    </div>
                    <div>
                      <label class="block text-xs font-medium text-gray-600 mb-1">密码</label>
                      <input
                        v-model="loginForm.password"
                        type="password"
                        placeholder="请输入密码"
                        class="w-full px-3 py-2 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 text-sm"
                        :class="{ 'ring-2 ring-blue-500': activeInput === 'password' }"
                        @focus="activeInput = 'password'; showKeyboard()"
                      />
                    </div>
                  </div>
                  
                  <button
                    @click="handleLogin"
                    class="w-full mt-3 py-2.5 bg-blue-600 text-white rounded-lg font-bold text-sm hover:bg-blue-700 transition-colors"
                  >
                    登录
                  </button>
                  
                  <div v-if="loginError" class="mt-2 text-center text-red-500 text-xs">
                    {{ loginError }}
                  </div>
                </div>
                
                <!-- 收起键盘时显示占位区域 -->
                <div v-if="!showNumpad" class="flex-1 flex items-end justify-center pb-2">
                  <button 
                    @click="showKeyboard()" 
                    class="text-white/70 text-xs hover:text-white"
                  >
                    点击输入框显示键盘
                  </button>
                </div>
              </div>
            </div>
            
            <!-- 虚拟密码键盘 -->
            <div v-show="showNumpad" class="bg-gray-200 border-t border-gray-300" style="width: 100%;">
              <div class="grid grid-cols-3 border border-gray-300">
                <button
                  v-for="key in numpadKeys"
                  :key="key.value"
                  @click="handleNumpadClick(key)"
                  :class="[
                    'py-2.5 text-sm font-bold transition-all duration-100 active:scale-95 border border-gray-300',
                    key.type === 'number' ? 'bg-white text-gray-800 hover:bg-gray-100' : '',
                    key.type === 'hide' ? 'bg-gray-300 text-gray-600 hover:bg-gray-400' : '',
                    key.type === 'backspace' ? 'bg-gray-300 text-gray-600 hover:bg-gray-400' : ''
                  ]"
                >
                  <template v-if="key.type === 'backspace'">
                      <svg class="w-6 h-5 mx-auto" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg">
                        <path d="M912 272.08a40 40 0 0 0-40-40H366.88A60 60 0 0 0 321.36 253L121.64 485.64a39.92 39.92 0 0 0-0.04 52.04l199.76 233.44c11.4 13.32 28.04 20.96 45.6 20.96H872a40 40 0 0 0 40-40v-480zM592.36 469.2l68.4-68.44a29.96 29.96 0 1 1 42.48 42.48l-68.44 68.4 69.12 69.12a30 30 0 1 1-42.44 42.48l-69.12-69.12-69.12 69.12a30 30 0 0 1-42.44-42.48l69.12-69.12-71.52-71.48a30 30 0 0 1 21.28-51.24c7.68 0 15.36 2.92 21.2 8.76z" fill="currentColor"/>
                      </svg>
                    </template>
                  <template v-else>{{ key.label }}</template>
                </button>
              </div>
            </div>
            
            <!-- 底部虚拟导航栏 -->
            <div class="bg-black px-4 py-2 flex-shrink-0">
              <div class="flex items-center justify-around">
                <button class="w-8 h-8 flex items-center justify-center">
                  <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
                  </svg>
                </button>
                <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
                  <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
                  </svg>
                </button>
                <button class="w-8 h-8 flex items-center justify-center">
                  <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
                  </svg>
                </button>
              </div>
            </div>
          </div>

    <!-- 主界面 -->
    <div v-else-if="currentPage === 'main'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>

      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'login'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <div class="text-center">
            <p class="text-white text-xs">未上传 0 条</p>
            <p class="text-white font-bold text-sm">总金额 ¥0.00</p>
          </div>
          <div class="w-8"></div>
        </div>
      </header>

      <!-- 主功能区域 -->
      <main class="flex-1 p-4 overflow-hidden flex flex-col">
        <!-- 卡片信息区域 -->
        <div v-if="cardInfo" class="bg-gradient-to-r from-blue-500 to-purple-600 rounded-xl p-3 mb-3 text-white flex-shrink-0">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-blue-100 text-xs">会员卡余额</p>
              <p class="text-2xl font-bold mt-0.5">¥{{ cardInfo.balance.toFixed(2) }}</p>
            </div>
            <div class="text-right">
              <p class="text-blue-100 text-xs">卡号</p>
              <p class="font-medium text-sm mt-0.5">{{ cardInfo.cardNumber }}</p>
            </div>
          </div>
        </div>

        <!-- 广告区域 -->
        <div class="bg-gradient-to-r from-blue-600 to-purple-600 rounded-xl mb-3 flex-shrink-0 aspect-video flex items-center justify-center">
          <p class="font-bold text-lg text-white">广告区域</p>
        </div>

        <!-- 功能按钮区域 - 支持左右滑动切换 -->
        <div class="flex-1 flex flex-col">
          <!-- 按钮滑动容器 -->
          <div 
            ref="buttonScrollRef"
            class="flex-1 overflow-x-auto"
            style="scrollbar-width: none; -ms-overflow-style: none; scroll-behavior: smooth; scroll-snap-type: x mandatory;"
            @scroll="handleScroll"
          >
            <div class="flex">
              <!-- 第一页按钮 -->
              <div class="w-full flex-shrink-0 px-1" style="scroll-snap-align: start; scroll-snap-stop: always;">
                <div class="grid grid-cols-3 gap-3">
                  <button
                    @click="currentPage = 'readCard'"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 4a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h14a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v4a1 1 0 001 1h2a1 1 0 001-1v-4a1 1 0 00-1-1h-2z"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">读卡</span>
                  </button>
                  
                  <button
                    @click="currentPage = 'consume'"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-orange-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">消费</span>
                  </button>
                  
                  <button
                    @click="currentPage = 'settlement'"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">消费结算</span>
                  </button>
                  
                  <button
                    @click="currentPage = 'recharge'"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-amber-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-amber-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">充值</span>
                  </button>
                  
                  <button
                    @click="currentPage = 'rechargeSettlement'"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">充值结算</span>
                  </button>
                  
                  <button
                    @click="handleLogout"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-red-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-red-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">签退</span>
                  </button>
                </div>
              </div>
              
              <!-- 第二页按钮 -->
              <div class="w-full flex-shrink-0 px-1" style="scroll-snap-align: start; scroll-snap-stop: always;">
                <div class="grid grid-cols-3 gap-3">
                  <button
                    @click="currentPage = 'settings'"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-gray-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">设置</span>
                  </button>
                  
                  <button
                    @click="openManagerPasswordModal"
                    class="bg-white rounded-lg p-3 shadow-sm flex flex-col items-center justify-center hover:shadow-md transition-shadow"
                    style="min-height: 88px;"
                  >
                    <div class="w-12 h-12 bg-yellow-100 rounded-full flex items-center justify-center mb-1">
                      <svg class="w-6 h-6 text-yellow-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
                      </svg>
                    </div>
                    <span class="font-medium text-gray-700 text-xs">管理</span>
                  </button>
                  
                  <div></div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- 多页指示器 -->
          <div class="flex justify-center items-center py-2 gap-1.5">
            <div 
              v-for="(page, index) in 2" 
              :key="index"
              :class="[
                'w-2 h-2 rounded-full transition-all duration-300',
                currentButtonPage === index ? 'bg-blue-500 w-5' : 'bg-gray-300'
              ]"
              @click="scrollToPage(index)"
            ></div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
      
      <!-- 签退确认弹窗 -->
      <div v-if="showLogoutModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white rounded-2xl p-6 mx-4 w-full max-w-xs">
          <div class="w-16 h-16 bg-gray-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
          <p class="text-center text-gray-800 font-bold text-lg mb-6">是否签退</p>
          <div class="flex gap-3">
            <button @click="cancelLogout" class="flex-1 py-3 bg-gray-200 text-gray-700 rounded-xl font-bold hover:bg-gray-300">
              取消
            </button>
            <button @click="confirmLogout" class="flex-1 py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
              确定
            </button>
          </div>
        </div>
      </div>
      
      <!-- 结算弹窗 -->
      <div v-if="showSettlementModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white rounded-2xl p-6 mx-4 w-full max-w-xs text-center">
          <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-blue-500 animate-spin" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
            </svg>
          </div>
          <p class="text-gray-800 font-bold text-xl">{{ settlementMessage }}</p>
        </div>
      </div>
      
      <!-- 主管密码弹窗 -->
      <div v-if="showManagerPasswordModal" class="absolute inset-0 bg-black bg-opacity-50 flex flex-col justify-end z-50 pb-[56px]">
        <div class="bg-white w-full rounded-t-2xl">
          <!-- 标题和输入区域 -->
          <div class="px-4 py-4">
            <h3 class="text-center text-lg font-bold text-gray-800 mb-4">请输入主管密码</h3>
            <input 
              type="password" 
              v-model="managerPassword"
              class="w-full px-4 py-3 text-center text-xl font-bold border-2 border-gray-200 rounded-lg focus:outline-none focus:border-blue-500"
              placeholder="******"
              readonly
            />
          </div>
          <!-- 键盘区域 -->
          <div class="bg-gray-200 border-t border-gray-300">
            <div class="grid grid-cols-4">
              <button @click="inputManagerPassword('1')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">1</button>
              <button @click="inputManagerPassword('2')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">2</button>
              <button @click="inputManagerPassword('3')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">3</button>
              <button @click="closeManagerPasswordModal" class="py-3 text-lg font-bold bg-gray-300 border-b border-gray-300 hover:bg-gray-400 text-gray-600">取消</button>
              <button @click="inputManagerPassword('4')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">4</button>
              <button @click="inputManagerPassword('5')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">5</button>
              <button @click="inputManagerPassword('6')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">6</button>
              <button @click="clearManagerPassword" class="py-3 text-lg font-bold bg-gray-300 border-b border-gray-300 hover:bg-gray-400 text-gray-600">清除</button>
              <button @click="inputManagerPassword('7')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">7</button>
              <button @click="inputManagerPassword('8')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">8</button>
              <button @click="inputManagerPassword('9')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">9</button>
              <button @click="deleteManagerPasswordChar" class="py-3 text-lg font-bold bg-gray-300 border-b border-gray-300 hover:bg-gray-400">
                <svg class="w-6 h-6 mx-auto" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg">
                  <path d="M912 272.08a40 40 0 0 0-40-40H366.88A60 60 0 0 0 321.36 253L121.64 485.64a39.92 39.92 0 0 0-0.04 52.04l199.76 233.44c11.4 13.32 28.04 20.96 45.6 20.96H872a40 40 0 0 0 40-40v-480zM592.36 469.2l68.4-68.44a29.96 29.96 0 1 1 42.48 42.48l-68.44 68.4 69.12 69.12a30 30 0 1 1-42.44 42.48l-69.12-69.12-69.12 69.12a30 30 0 0 1-42.44-42.48l69.12-69.12-71.52-71.48a30 30 0 0 1 21.28-51.24c7.68 0 15.36 2.92 21.2 8.76z" fill="currentColor"/>
                </svg>
              </button>
              <button @click="inputManagerPassword('000')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">000</button>
              <button @click="inputManagerPassword('00')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">00</button>
              <button @click="inputManagerPassword('0')" class="py-3 text-lg font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">0</button>
              <button @click="confirmManagerPassword" class="py-3 text-lg font-bold bg-green-600 text-white border-b border-gray-300 hover:bg-green-700">确认</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 读卡页面 -->
    <div v-else-if="currentPage === 'readCard'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">请刷卡</h1>
          <div class="w-8"></div>
        </div>
      </header>
      
      <main class="flex-1 p-4 flex items-center justify-center">
        <div @click="goToCardDetail" class="bg-white rounded-2xl p-6 text-center w-full max-w-sm cursor-pointer hover:shadow-lg transition-shadow">
          <div class="w-32 h-32 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4 overflow-hidden">
            <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=smart%20POS%20terminal%20with%20contactless%20card%20reader%2C%20payment%20device%2C%20modern%20design&image_size=square" alt="智能POS刷卡演示" class="w-full h-full object-cover rounded-full" />
          </div>
          <p class="text-xl font-bold text-gray-800 mb-2">请将卡片贴近读卡区</p>
          <p class="text-gray-500">正在等待读卡...</p>
        </div>
      </main>
      
      <div v-if="readCardError" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white rounded-2xl p-6 mx-4 w-full max-w-xs text-center shadow-2xl transform">
          <div class="w-16 h-16 bg-orange-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-orange-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path>
            </svg>
          </div>
          <p class="text-orange-600 font-bold text-xl">{{ readCardError }}</p>
        </div>
      </div>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 消费页面 -->
    <div v-else-if="currentPage === 'consume'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">消费金额</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col">
        <div class="bg-white rounded-xl p-6 mb-3 flex-shrink-0">
          <p class="text-center text-5xl font-bold text-orange-500">¥{{ consumeAmount.toFixed(2) }}</p>
        </div>

        <div class="bg-white rounded-xl p-2 flex-1">
          <div class="grid grid-cols-3 gap-2 h-full">
            <button @click="inputNumber('1')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">1</button>
            <button @click="inputNumber('2')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">2</button>
            <button @click="inputNumber('3')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">3</button>
            <button @click="inputNumber('4')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">4</button>
            <button @click="inputNumber('5')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">5</button>
            <button @click="inputNumber('6')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">6</button>
            <button @click="inputNumber('7')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">7</button>
            <button @click="inputNumber('8')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">8</button>
            <button @click="inputNumber('9')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">9</button>
            <button @click="inputNumber('00')" class="py-3 text-lg font-bold bg-gray-100 rounded-xl hover:bg-gray-200">00</button>
            <button @click="consumeAmount = quickAmount1" class="py-3 text-lg font-bold bg-orange-100 text-orange-600 rounded-xl hover:bg-orange-200">¥{{ quickAmount1.toFixed(2) }}</button>
            <button @click="consumeAmount = quickAmount2" class="py-3 text-lg font-bold bg-orange-100 text-orange-600 rounded-xl hover:bg-orange-200">¥{{ quickAmount2.toFixed(2) }}</button>
            <button @click="clearInput" class="py-3 text-lg font-bold bg-red-100 text-red-600 rounded-xl hover:bg-red-200">取消</button>
            <button @click="inputNumber('0')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">0</button>
            <button @click="goToDeduct" class="py-3 text-lg font-bold bg-green-600 text-white rounded-xl hover:bg-green-700">确定</button>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 扣款页面 -->
    <div v-else-if="currentPage === 'deduct'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'consume'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">扣款</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-6 flex flex-col items-center justify-center">
        <div class="text-center mb-8">
          <p class="text-gray-500 text-sm mb-1">扣款金额</p>
          <p class="text-5xl font-bold text-orange-500">¥{{ consumeAmount.toFixed(2) }}</p>
        </div>
        
        <div @click="handleDeduct" class="bg-white rounded-2xl p-8 text-center w-full max-w-xs cursor-pointer hover:shadow-lg transition-shadow">
          <div class="w-28 h-28 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-5 overflow-hidden">
            <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=smart%20POS%20terminal%20with%20contactless%20card%20reader%2C%20payment%20device%2C%20modern%20design&image_size=square" alt="智能POS刷卡演示" class="w-full h-full object-cover rounded-full" />
          </div>
          <p class="text-lg font-bold text-gray-800 mb-1">请将卡片贴近读卡区</p>
          <p class="text-gray-400 text-sm">正在等待读卡...</p>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 消费成功页面 -->
    <div v-else-if="currentPage === 'consumeSuccess'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">消费</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col">
        <!-- 成功标题 -->
        <div class="flex items-center justify-center mt-4 mb-4">
          <svg class="w-12 h-12 text-green-600 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
          </svg>
          <span class="text-3xl font-bold text-green-600">扣款成功</span>
        </div>

        <!-- 交易信息 -->
        <div class="bg-white rounded-xl p-4 w-full">
          <div class="flex justify-between items-center py-2 border-b border-gray-100">
            <span class="text-gray-500 text-sm">卡号</span>
            <span class="font-medium text-gray-800">{{ consumeCardNumber }}</span>
          </div>
          <div class="flex justify-between items-center py-2 border-b border-gray-100">
            <span class="text-gray-500 text-sm">扣款金额</span>
            <span class="font-bold text-red-500">-¥{{ consumeAmount.toFixed(2) }}</span>
          </div>
          <div class="flex justify-between items-center py-2 border-b border-gray-100">
            <span class="text-gray-500 text-sm">余额</span>
            <span class="font-bold text-green-600">¥{{ currentBalance.toFixed(2) }}</span>
          </div>
          <div class="flex justify-between items-center py-2">
            <span class="text-gray-500 text-sm">消费前余额</span>
            <span class="font-medium text-gray-800">¥{{ previousBalance.toFixed(2) }}</span>
          </div>
        </div>

        <!-- 操作按钮 -->
        <div class="w-full mt-4 grid grid-cols-2 gap-3">
          <button @click="startNewTransaction" class="py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
            下一笔交易
          </button>
          <button @click="reprintReceipt" class="py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
            补打小票
          </button>
        </div>

        <!-- 打印成功提示 -->
        <div v-if="showPrintSuccess" class="w-full mt-3 bg-green-100 text-green-600 text-sm py-2 px-4 rounded-lg text-center">
          <span class="flex items-center justify-center">
            <svg class="w-4 h-4 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
            </svg>
            打印成功
          </span>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 结算页面 -->
    <div v-else-if="currentPage === 'settlement'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">数据传输</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col">
        <div class="bg-white rounded-xl p-4 mb-4 shadow-sm">
          <div class="flex items-center justify-between py-3">
            <span class="text-gray-500 text-sm">操作员编号</span>
            <span class="font-bold text-sm text-gray-800">01</span>
          </div>
        </div>

        <div class="bg-white rounded-xl p-4 mb-4 shadow-sm">
          <div class="flex items-center justify-between py-3 border-b border-gray-100">
            <span class="text-gray-500 text-sm">未上传交易</span>
            <span class="font-bold text-sm text-red-500">3笔</span>
          </div>
          <div class="flex items-center justify-between py-3 border-b border-gray-100">
            <span class="text-gray-500 text-sm">未上传金额</span>
            <span class="font-bold text-sm text-red-500">¥156.00</span>
          </div>
          <div class="flex items-center justify-between py-3">
            <span class="text-gray-500 text-sm">本次已上传交易</span>
            <span class="font-bold text-sm text-green-600">12笔</span>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <button @click="handleUpload" class="py-4 bg-blue-600 text-white rounded-xl font-bold text-sm hover:bg-blue-700 shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path>
            </svg>
            上传
          </button>
          <button @click="goToReprint" class="py-4 bg-blue-600 text-white rounded-xl font-bold text-sm hover:bg-blue-700 shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
            </svg>
            重打印
          </button>
          <button @click="currentPage = 'unuploadedList'" class="py-4 bg-blue-600 text-white rounded-xl font-bold text-sm hover:bg-blue-700 shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
            </svg>
            查看未上传交易
          </button>
          <button @click="currentPage = 'summaryList'" class="py-4 bg-blue-600 text-white rounded-xl font-bold text-sm hover:bg-blue-700 shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            查看结算信息汇总
          </button>
        </div>
      </main>
      
      <div v-if="uploadModalVisible" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white rounded-2xl p-6 mx-4 w-full max-w-xs text-center">
          <div v-if="uploadSuccess" class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
            </svg>
          </div>
          <div v-else class="w-16 h-16 bg-orange-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-orange-500 animate-spin" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
            </svg>
          </div>
          <p class="text-gray-800 font-bold text-xl">{{ uploadMessage }}</p>
        </div>
      </div>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 重打印页面 -->
    <div v-else-if="currentPage === 'reprint'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'settlement'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">重打印</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 flex flex-col">
        <div class="bg-white rounded-lg p-2 mb-2">
          <div class="flex items-center justify-between mb-2">
            <span class="text-gray-600 text-sm font-medium">设置日期</span>
            <input type="date" class="text-sm font-bold text-gray-800 bg-gray-100 rounded-lg px-2 py-1">
          </div>
          <div class="grid grid-cols-2 gap-2">
            <button @click="currentPage = 'receiptList'" class="py-2.5 bg-blue-600 text-white rounded-lg font-bold text-sm hover:bg-blue-700">
              消费单查询
            </button>
            <button @click="currentPage = 'settlementList'" class="py-2.5 bg-blue-600 text-white rounded-lg font-bold text-sm hover:bg-blue-700">
              结算单查询
            </button>
          </div>
        </div>

        <div class="bg-white rounded-lg p-2 mb-2">
          <div class="flex items-center justify-between py-1.5 border-b border-gray-100">
            <span class="text-gray-600 text-sm font-medium">卡号</span>
            <span class="font-bold text-sm text-gray-800">**** **** **** 1234</span>
          </div>
          <div class="flex items-center justify-between py-1.5 border-b border-gray-100">
            <span class="text-gray-600 text-sm font-medium">交易金额</span>
            <span class="font-bold text-sm text-red-500">-¥25.00</span>
          </div>
          <div class="flex items-center justify-between py-1.5">
            <span class="text-gray-600 text-sm font-medium">消费后余额</span>
            <span class="font-bold text-sm text-green-600">¥1233.00</span>
          </div>
          <button class="w-full mt-2 py-2.5 bg-blue-600 text-white rounded-lg font-bold text-sm hover:bg-blue-700">
            最后一笔消费重打印
          </button>
        </div>

        <div class="bg-white rounded-lg p-2">
          <div class="flex items-center justify-between py-1.5 border-b border-gray-100">
            <span class="text-gray-600 text-sm font-medium">消费总笔数</span>
            <span class="font-bold text-sm text-gray-800">12笔</span>
          </div>
          <div class="flex items-center justify-between py-1.5 border-b border-gray-100">
            <span class="text-gray-600 text-sm font-medium">消费总金额</span>
            <span class="font-bold text-sm text-orange-500">¥1,235.00</span>
          </div>
          <div class="flex items-center justify-between py-1.5">
            <span class="text-gray-600 text-sm font-medium">上传时间</span>
            <span class="font-bold text-sm text-gray-800">14:30:25</span>
          </div>
          <button class="w-full mt-2 py-2.5 bg-blue-600 text-white rounded-lg font-bold text-sm hover:bg-blue-700">
            最后一笔结算单重打印
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 记录页面 -->
    <div v-else-if="currentPage === 'history'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">交易记录</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 overflow-hidden">
        <div class="space-y-3 overflow-y-auto max-h-full">
          <div v-for="record in transactionHistory" :key="record.id" class="bg-white rounded-xl p-3">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <div :class="['w-10 h-10 rounded-full flex items-center justify-center', record.type === 'consume' ? 'bg-red-100' : 'bg-green-100']">
                  <component :is="record.type === 'consume' ? consumeIcon : rechargeIcon" :class="['w-5 h-5', record.type === 'consume' ? 'text-red-600' : 'text-green-600']" />
                </div>
                <div>
                  <p class="font-bold text-gray-800 text-sm">{{ record.description }}</p>
                  <p class="text-xs text-gray-500">{{ record.time }}</p>
                </div>
              </div>
              <span :class="['font-bold', record.type === 'consume' ? 'text-red-500' : 'text-green-600']">
                {{ record.type === 'consume' ? '-' : '+' }}¥{{ record.amount.toFixed(2) }}
              </span>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 设置页面 -->
    <div v-else-if="currentPage === 'settings'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">设置</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 flex flex-col overflow-hidden">
        <div class="flex-1 p-4 overflow-auto">
          <div class="bg-white rounded-xl p-4 space-y-6">
            <!-- 交易金额设置 -->
            <div>
              <h4 class="font-bold text-gray-700 mb-3">交易金额设置</h4>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-gray-600 text-sm mb-1">交易金额1</label>
                  <button 
                    @click="openAmountKeyboard('amount1')"
                    class="w-full px-3 py-2 border border-gray-200 rounded-lg text-left focus:outline-none focus:ring-2 focus:ring-blue-500"
                  >
                    ¥{{ quickAmount1.toFixed(2) }}
                  </button>
                </div>
                <div>
                  <label class="block text-gray-600 text-sm mb-1">交易金额2</label>
                  <button 
                    @click="openAmountKeyboard('amount2')"
                    class="w-full px-3 py-2 border border-gray-200 rounded-lg text-left focus:outline-none focus:ring-2 focus:ring-blue-500"
                  >
                    ¥{{ quickAmount2.toFixed(2) }}
                  </button>
                </div>
              </div>
            </div>
            
            <!-- 打印设置 -->
            <div>
              <h4 class="font-bold text-gray-700 mb-3">打印设置</h4>
              
              <div class="mb-3">
                <label class="flex items-center gap-2 cursor-pointer">
                  <input 
                    v-model="printMerchantName" 
                    type="checkbox" 
                    class="w-4 h-4 text-blue-600 rounded focus:ring-blue-500"
                  />
                  <span class="text-gray-700 text-sm">打印商户名称</span>
                </label>
              </div>
              
              <div class="space-y-2">
                <label class="flex items-center gap-2 cursor-pointer">
                  <input 
                    v-model="printOption" 
                    type="radio" 
                    value="both" 
                    class="w-4 h-4 text-blue-600 focus:ring-blue-500"
                  />
                  <span class="text-gray-700 text-sm">打印商户联、持卡人联</span>
                </label>
                <label class="flex items-center gap-2 cursor-pointer">
                  <input 
                    v-model="printOption" 
                    type="radio" 
                    value="merchant" 
                    class="w-4 h-4 text-blue-600 focus:ring-blue-500"
                  />
                  <span class="text-gray-700 text-sm">只打印商户联</span>
                </label>
                <label class="flex items-center gap-2 cursor-pointer">
                  <input 
                    v-model="printOption" 
                    type="radio" 
                    value="cardholder" 
                    class="w-4 h-4 text-blue-600 focus:ring-blue-500"
                  />
                  <span class="text-gray-700 text-sm">只打印持卡人联</span>
                </label>
                <label class="flex items-center gap-2 cursor-pointer">
                  <input 
                    v-model="printOption" 
                    type="radio" 
                    value="none" 
                    class="w-4 h-4 text-blue-600 focus:ring-blue-500"
                  />
                  <span class="text-gray-700 text-sm">不打印</span>
                </label>
              </div>
            </div>
          </div>
          
          <button class="w-full mt-4 py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
            保存
          </button>
        </div>
        
        <!-- 收起键盘时显示占位区域 -->
        <div v-if="!showAmountKeyboard" class="flex items-end justify-center pb-2">
          <button 
            @click="openAmountKeyboard('amount1')" 
            class="text-gray-400 text-xs hover:text-gray-600"
          >
            点击金额框编辑
          </button>
        </div>
        
        <!-- 数字键盘 -->
        <div v-show="showAmountKeyboard" class="bg-gray-200 border-t border-gray-300">
          <!-- 键盘区域 -->
          <div class="grid grid-cols-4">
            <button @click="inputAmountNumber('1')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">1</button>
            <button @click="inputAmountNumber('2')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">2</button>
            <button @click="inputAmountNumber('3')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">3</button>
            <button @click="deleteAmountChar" class="py-2.5 text-sm font-bold bg-gray-300 border-b border-gray-300 hover:bg-gray-400">
              <svg class="w-5 h-5 mx-auto" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg">
                <path d="M912 272.08a40 40 0 0 0-40-40H366.88A60 60 0 0 0 321.36 253L121.64 485.64a39.92 39.92 0 0 0-0.04 52.04l199.76 233.44c11.4 13.32 28.04 20.96 45.6 20.96H872a40 40 0 0 0 40-40v-480zM592.36 469.2l68.4-68.44a29.96 29.96 0 1 1 42.48 42.48l-68.44 68.4 69.12 69.12a30 30 0 1 1-42.44 42.48l-69.12-69.12-69.12 69.12a30 30 0 0 1-42.44-42.48l69.12-69.12-71.52-71.48a30 30 0 0 1 21.28-51.24c7.68 0 15.36 2.92 21.2 8.76z" fill="currentColor"/>
              </svg>
            </button>
            <button @click="inputAmountNumber('4')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">4</button>
            <button @click="inputAmountNumber('5')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">5</button>
            <button @click="inputAmountNumber('6')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">6</button>
            <button @click="closeAmountKeyboard" class="py-2.5 text-sm font-bold bg-gray-300 border-b border-gray-300 hover:bg-gray-400 text-gray-600">取消</button>
            <button @click="inputAmountNumber('7')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">7</button>
            <button @click="inputAmountNumber('8')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">8</button>
            <button @click="inputAmountNumber('9')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">9</button>
            <button @click="confirmAmountInput" class="py-5 text-sm font-bold bg-green-600 text-white border-b border-gray-300 hover:bg-green-700 row-span-2">确认</button>
            <button @click="inputAmountNumber('00')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">00</button>
            <button @click="inputAmountNumber('0')" class="py-2.5 text-sm font-bold bg-white border-r border-b border-gray-300 hover:bg-gray-100">0</button>
            <button @click="inputAmountNumber('.')" class="py-2.5 text-sm font-bold bg-white border-b border-gray-300 hover:bg-gray-100">.</button>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 核销页面 -->
    <div v-else-if="currentPage === 'verify'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">核销</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col items-center justify-center">
        <div class="bg-white rounded-2xl p-6 text-center w-full max-w-sm">
          <div class="w-32 h-32 bg-cyan-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-16 h-16 text-cyan-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
          <p class="text-xl font-bold text-gray-800 mb-2">请扫描优惠券二维码</p>
          <p class="text-gray-500 mb-4">或手动输入券码</p>
          
          <input
            v-model="couponCode"
            type="text"
            placeholder="请输入券码"
            class="w-full px-4 py-3 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-blue-500 mb-4"
          />
          
          <button @click="confirmVerify" class="w-full py-3 bg-cyan-600 text-white rounded-xl font-bold hover:bg-cyan-700">
            确认核销
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 充值页面 -->
    <div v-else-if="currentPage === 'recharge'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">充值金额</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col">
        <div class="bg-white rounded-xl p-6 mb-3 flex-shrink-0">
          <p class="text-center text-5xl font-bold text-orange-500">¥{{ rechargeAmount.toFixed(2) }}</p>
        </div>

        <div class="bg-white rounded-xl p-2 flex-1">
          <div class="grid grid-cols-3 gap-2 h-full">
            <button @click="inputRechargeNumber('1')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">1</button>
            <button @click="inputRechargeNumber('2')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">2</button>
            <button @click="inputRechargeNumber('3')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">3</button>
            <button @click="inputRechargeNumber('4')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">4</button>
            <button @click="inputRechargeNumber('5')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">5</button>
            <button @click="inputRechargeNumber('6')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">6</button>
            <button @click="inputRechargeNumber('7')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">7</button>
            <button @click="inputRechargeNumber('8')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">8</button>
            <button @click="inputRechargeNumber('9')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">9</button>
            <button @click="inputRechargeNumber('00')" class="py-3 text-lg font-bold bg-gray-100 rounded-xl hover:bg-gray-200">00</button>
            <button @click="rechargeAmount = 100" class="py-3 text-lg font-bold bg-orange-100 text-orange-600 rounded-xl hover:bg-orange-200">¥100</button>
            <button @click="rechargeAmount = 200" class="py-3 text-lg font-bold bg-orange-100 text-orange-600 rounded-xl hover:bg-orange-200">¥200</button>
            <button @click="clearRechargeInput" class="py-3 text-lg font-bold bg-red-100 text-red-600 rounded-xl hover:bg-red-200">取消</button>
            <button @click="inputRechargeNumber('0')" class="py-3 text-xl font-bold bg-gray-100 rounded-xl hover:bg-gray-200">0</button>
            <button @click="goToRechargeReadCard" class="py-3 text-lg font-bold bg-green-600 text-white rounded-xl hover:bg-green-700">确定</button>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 充值读卡页面 -->
    <div v-else-if="currentPage === 'rechargeReadCard'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'recharge'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">充值</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-6 flex flex-col items-center justify-center">
        <div class="text-center mb-8">
          <p class="text-gray-500 text-sm mb-1">充值金额</p>
          <p class="text-5xl font-bold text-pink-500">¥{{ rechargeAmount.toFixed(2) }}</p>
        </div>
        
        <div @click="handleRecharge" class="bg-white rounded-2xl p-8 text-center w-full max-w-xs cursor-pointer hover:shadow-lg transition-shadow">
          <div class="w-28 h-28 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-5 overflow-hidden">
            <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=smart%20POS%20terminal%20with%20contactless%20card%20reader%2C%20payment%20device%2C%20modern%20design&image_size=square" alt="智能POS刷卡演示" class="w-full h-full object-cover rounded-full" />
          </div>
          <p class="text-lg font-bold text-gray-800 mb-1">请将卡片贴近读卡区</p>
          <p class="text-gray-400 text-sm">正在等待读卡...</p>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 充值成功页面 -->
    <div v-else-if="currentPage === 'rechargeSuccess'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">充值</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col">
        <!-- 成功标题 -->
        <div class="flex items-center justify-center mt-4 mb-4">
          <svg class="w-12 h-12 text-green-600 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
          </svg>
          <span class="text-3xl font-bold text-green-600">充值成功</span>
        </div>

        <!-- 交易信息 -->
        <div class="bg-white rounded-xl p-4 w-full">
          <div class="flex justify-between items-center py-2 border-b border-gray-100">
            <span class="text-gray-500 text-sm">卡号</span>
            <span class="font-medium text-gray-800">{{ rechargeCardNumber }}</span>
          </div>
          <div class="flex justify-between items-center py-2 border-b border-gray-100">
            <span class="text-gray-500 text-sm">充值金额</span>
            <span class="font-bold text-green-600">+¥{{ rechargeAmount.toFixed(2) }}</span>
          </div>
          <div class="flex justify-between items-center py-2 border-b border-gray-100">
            <span class="text-gray-500 text-sm">余额</span>
            <span class="font-bold text-green-600">¥{{ rechargeCurrentBalance.toFixed(2) }}</span>
          </div>
          <div class="flex justify-between items-center py-2">
            <span class="text-gray-500 text-sm">充值前余额</span>
            <span class="font-medium text-gray-800">¥{{ rechargePreviousBalance.toFixed(2) }}</span>
          </div>
        </div>

        <!-- 操作按钮 -->
        <div class="w-full mt-4 grid grid-cols-2 gap-3">
          <button @click="startNewRecharge" class="py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
            下一笔充值
          </button>
          <button @click="reprintRechargeReceipt" class="py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
            补打小票
          </button>
        </div>

        <!-- 打印成功提示 -->
        <div v-if="showRechargePrintSuccess" class="w-full mt-3 bg-green-100 text-green-600 text-sm py-2 px-4 rounded-lg text-center">
          <span class="flex items-center justify-center">
            <svg class="w-4 h-4 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
            </svg>
            打印成功
          </span>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 充值结算页面 -->
    <div v-else-if="currentPage === 'rechargeSettlement'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">充值结算</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col">
        <div class="bg-white rounded-xl p-4 mb-4 shadow-sm">
          <div class="flex items-center justify-between py-3">
            <span class="text-gray-500 text-sm">操作员编号</span>
            <span class="font-bold text-sm text-gray-800">01</span>
          </div>
        </div>

        <div class="bg-white rounded-xl p-4 mb-4 shadow-sm">
          <div class="flex items-center justify-between py-3 border-b border-gray-100">
            <span class="text-gray-500 text-sm">日期</span>
            <span class="font-bold text-sm text-gray-800">2024-01-15</span>
          </div>
          <div class="flex items-center justify-between py-3 border-b border-gray-100">
            <span class="text-gray-500 text-sm">充值交易总笔数</span>
            <span class="font-bold text-sm text-gray-800">11笔</span>
          </div>
          <div class="flex items-center justify-between py-3">
            <span class="text-gray-500 text-sm">充值交易总金额</span>
            <span class="font-bold text-sm text-green-600">¥2,200.00</span>
          </div>
        </div>

        <button @click="currentPage = 'rechargeReprint'" class="py-4 bg-blue-600 text-white rounded-xl font-bold text-sm hover:bg-blue-700 shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2 w-full">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
          </svg>
          重打印
        </button>
      </main>
      
      <div v-if="rechargeUploadModalVisible" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white rounded-2xl p-6 mx-4 w-full max-w-xs text-center">
          <div v-if="rechargeUploadSuccess" class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
            </svg>
          </div>
          <div v-else class="w-16 h-16 bg-orange-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-orange-500 animate-spin" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
            </svg>
          </div>
          <p class="text-gray-800 font-bold text-xl">{{ rechargeUploadMessage }}</p>
        </div>
      </div>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 充值重打印页面 -->
    <div v-else-if="currentPage === 'rechargeReprint'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'rechargeSettlement'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">重打印</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 flex flex-col">
        <div class="bg-white rounded-lg p-2 mb-2">
          <div class="flex items-center justify-between mb-2">
            <span class="text-gray-600 text-sm font-medium">设置日期</span>
            <input type="date" class="text-sm font-bold text-gray-800 bg-gray-100 rounded-lg px-2 py-1">
          </div>
          <button @click="currentPage = 'rechargeTransactionList'" class="w-full py-2.5 bg-blue-600 text-white rounded-lg font-bold text-sm hover:bg-blue-700">
            充值单查询
          </button>
        </div>

        <div class="bg-white rounded-lg p-2">
          <div class="flex items-center justify-between py-1.5 border-b border-gray-100">
            <span class="text-gray-600 text-sm font-medium">卡号</span>
            <span class="font-bold text-sm text-gray-800">**** **** **** 1234</span>
          </div>
          <div class="flex items-center justify-between py-1.5 border-b border-gray-100">
            <span class="text-gray-600 text-sm font-medium">充值金额</span>
            <span class="font-bold text-sm text-green-600">+¥200.00</span>
          </div>
          <div class="flex items-center justify-between py-1.5">
            <span class="text-gray-600 text-sm font-medium">充值后余额</span>
            <span class="font-bold text-sm text-green-600">¥1,400.00</span>
          </div>
          <button class="w-full mt-2 py-2.5 bg-blue-600 text-white rounded-lg font-bold text-sm hover:bg-blue-700">
            最后一笔充值单重打印
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 充值交易单信息页面 -->
    <div v-else-if="currentPage === 'rechargeTransactionList'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'rechargeReprint'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">充值交易单信息</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 overflow-auto">
        <div class="bg-white rounded-lg overflow-hidden">
          <div class="grid grid-cols-6 bg-gray-100 text-xs font-bold text-gray-600 py-2 px-1">
            <div class="text-center">序号</div>
            <div class="text-center">卡号</div>
            <div class="text-center">交易时间</div>
            <div class="text-center">充值前金额</div>
            <div class="text-center">充值金额</div>
            <div class="text-center">充值后金额</div>
          </div>
          <div class="divide-y divide-gray-100">
            <div class="grid grid-cols-6 text-xs py-2 px-1 items-center">
              <div class="text-center">1</div>
              <div class="text-center">**** **** **** 1234</div>
              <div class="text-center">10:30</div>
              <div class="text-center">¥1,000.00</div>
              <div class="text-center text-green-600">+¥200.00</div>
              <div class="text-center">¥1,200.00</div>
            </div>
            <div class="grid grid-cols-6 text-xs py-2 px-1 items-center">
              <div class="text-center">2</div>
              <div class="text-center">**** **** **** 5678</div>
              <div class="text-center">11:15</div>
              <div class="text-center">¥500.00</div>
              <div class="text-center text-green-600">+¥500.00</div>
              <div class="text-center">¥1,000.00</div>
            </div>
            <div class="grid grid-cols-6 text-xs py-2 px-1 items-center">
              <div class="text-center">3</div>
              <div class="text-center">**** **** **** 1234</div>
              <div class="text-center">14:20</div>
              <div class="text-center">¥1,200.00</div>
              <div class="text-center text-green-600">+¥200.00</div>
              <div class="text-center">¥1,400.00</div>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 统计页面 -->
    <div v-else-if="currentPage === 'statistics'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">统计</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 overflow-auto">
        <div class="space-y-3">
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center">
                  <svg class="w-6 h-6 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800">本月消费</p>
                  <p class="text-sm text-gray-500">共 156 笔</p>
                </div>
              </div>
              <span class="text-xl font-bold text-indigo-600">¥12,580.00</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center">
                  <svg class="w-6 h-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800">本月充值</p>
                  <p class="text-sm text-gray-500">共 32 笔</p>
                </div>
              </div>
              <span class="text-xl font-bold text-green-600">¥8,500.00</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-cyan-100 rounded-full flex items-center justify-center">
                  <svg class="w-6 h-6 text-cyan-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800">本月核销</p>
                  <p class="text-sm text-gray-500">共 18 笔</p>
                </div>
              </div>
              <span class="text-xl font-bold text-cyan-600">¥1,200.00</span>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 消费单信息页面 -->
    <div v-else-if="currentPage === 'receiptList'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'reprint'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">消费单信息</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 overflow-auto">
        <div class="bg-white rounded-lg overflow-hidden">
          <div class="grid grid-cols-5 bg-gray-100 text-xs font-bold text-gray-600 py-2 px-2">
            <div class="text-center">序号</div>
            <div class="text-center">卡号</div>
            <div class="text-center">交易信息</div>
            <div class="text-center">交易金额</div>
            <div class="text-center">余额</div>
          </div>
          <div class="divide-y divide-gray-100">
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">1</div>
              <div class="text-center">****1234</div>
              <div class="text-center text-gray-500">地铁消费</div>
              <div class="text-center text-red-500">-¥3.00</div>
              <div class="text-center text-green-600">¥123.00</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">2</div>
              <div class="text-center">****5678</div>
              <div class="text-center text-gray-500">公交消费</div>
              <div class="text-center text-red-500">-¥2.00</div>
              <div class="text-center text-green-600">¥85.00</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">3</div>
              <div class="text-center">****9012</div>
              <div class="text-center text-gray-500">地铁消费</div>
              <div class="text-center text-red-500">-¥4.50</div>
              <div class="text-center text-green-600">¥256.50</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">4</div>
              <div class="text-center">****3456</div>
              <div class="text-center text-gray-500">公交消费</div>
              <div class="text-center text-red-500">-¥1.50</div>
              <div class="text-center text-green-600">¥68.50</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">5</div>
              <div class="text-center">****7890</div>
              <div class="text-center text-gray-500">地铁消费</div>
              <div class="text-center text-red-500">-¥5.00</div>
              <div class="text-center text-green-600">¥150.00</div>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 结算单信息页面 -->
    <div v-else-if="currentPage === 'settlementList'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'reprint'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">结算单信息</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 overflow-auto">
        <div class="bg-white rounded-lg overflow-hidden">
          <div class="grid grid-cols-5 bg-gray-100 text-xs font-bold text-gray-600 py-2 px-2">
            <div class="text-center">序号</div>
            <div class="text-center">操作员</div>
            <div class="text-center">上传日期</div>
            <div class="text-center">消费总笔数</div>
            <div class="text-center">消费总金额</div>
          </div>
          <div class="divide-y divide-gray-100">
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">1</div>
              <div class="text-center">01</div>
              <div class="text-center text-gray-500">2024-01-15</div>
              <div class="text-center">12</div>
              <div class="text-center text-orange-500">¥356.00</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">2</div>
              <div class="text-center">01</div>
              <div class="text-center text-gray-500">2024-01-14</div>
              <div class="text-center">18</div>
              <div class="text-center text-orange-500">¥485.00</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">3</div>
              <div class="text-center">02</div>
              <div class="text-center text-gray-500">2024-01-13</div>
              <div class="text-center">15</div>
              <div class="text-center text-orange-500">¥420.00</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">4</div>
              <div class="text-center">01</div>
              <div class="text-center text-gray-500">2024-01-12</div>
              <div class="text-center">22</div>
              <div class="text-center text-orange-500">¥568.00</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">5</div>
              <div class="text-center">02</div>
              <div class="text-center text-gray-500">2024-01-11</div>
              <div class="text-center">16</div>
              <div class="text-center text-orange-500">¥398.00</div>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 未上传交易记录页面 -->
    <div v-else-if="currentPage === 'unuploadedList'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'settlement'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">未上传交易记录</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 overflow-auto">
        <div class="bg-white rounded-lg overflow-hidden">
          <div class="grid grid-cols-5 bg-gray-100 text-xs font-bold text-gray-600 py-2 px-2">
            <div class="text-center">序号</div>
            <div class="text-center">工号</div>
            <div class="text-center">卡号</div>
            <div class="text-center">交易金额</div>
            <div class="text-center">交易时间</div>
          </div>
          <div class="divide-y divide-gray-100">
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">1</div>
              <div class="text-center">01</div>
              <div class="text-center">****1234</div>
              <div class="text-center text-red-500">-¥35.00</div>
              <div class="text-center text-gray-500">14:32:18</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">2</div>
              <div class="text-center">01</div>
              <div class="text-center">****5678</div>
              <div class="text-center text-red-500">-¥68.00</div>
              <div class="text-center text-gray-500">14:28:45</div>
            </div>
            <div class="grid grid-cols-5 text-xs py-2 px-2">
              <div class="text-center text-gray-500">3</div>
              <div class="text-center">01</div>
              <div class="text-center">****9012</div>
              <div class="text-center text-red-500">-¥53.00</div>
              <div class="text-center text-gray-500">14:15:30</div>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 信息汇总页面 -->
    <div v-else-if="currentPage === 'summaryList'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'settlement'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">信息汇总</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 overflow-auto">
        <div class="bg-white rounded-lg overflow-hidden">
          <div class="grid grid-cols-4 bg-gray-100 text-xs font-bold text-gray-600 py-2 px-1">
            <div class="text-center">序号</div>
            <div class="text-center">上传总笔数</div>
            <div class="text-center">上传总金额</div>
            <div class="text-center">上传时间</div>
          </div>
          <div class="divide-y divide-gray-100">
            <div class="grid grid-cols-4 text-xs py-2 px-1">
              <div class="text-center text-gray-500">1</div>
              <div class="text-center">15</div>
              <div class="text-center">¥350.00</div>
              <div class="text-center">2024-01-15 09:30</div>
            </div>
            <div class="grid grid-cols-4 text-xs py-2 px-1">
              <div class="text-center text-gray-500">2</div>
              <div class="text-center">23</div>
              <div class="text-center">¥520.00</div>
              <div class="text-center">2024-01-15 10:15</div>
            </div>
            <div class="grid grid-cols-4 text-xs py-2 px-1">
              <div class="text-center text-gray-500">3</div>
              <div class="text-center">8</div>
              <div class="text-center">¥180.00</div>
              <div class="text-center">2024-01-15 11:00</div>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 库存页面 -->
    <div v-else-if="currentPage === 'inventory'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">库存</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 overflow-auto">
        <div class="space-y-3">
          <div class="bg-white rounded-xl p-3">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <div class="w-10 h-10 bg-teal-100 rounded-full flex items-center justify-center">
                  <svg class="w-5 h-5 text-teal-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800 text-sm">可乐 500ml</p>
                  <p class="text-xs text-gray-500">库存不足</p>
                </div>
              </div>
              <span class="text-red-500 font-bold">5</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-3">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <div class="w-10 h-10 bg-teal-100 rounded-full flex items-center justify-center">
                  <svg class="w-5 h-5 text-teal-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800 text-sm">薯片 100g</p>
                  <p class="text-xs text-gray-500">正常库存</p>
                </div>
              </div>
              <span class="font-bold">45</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-3">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <div class="w-10 h-10 bg-teal-100 rounded-full flex items-center justify-center">
                  <svg class="w-5 h-5 text-teal-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800 text-sm">矿泉水 550ml</p>
                  <p class="text-xs text-gray-500">正常库存</p>
                </div>
              </div>
              <span class="font-bold">120</span>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 交通卡详情页面 -->
    <div v-else-if="currentPage === 'cardDetail'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'readCard'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">卡信息</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 overflow-auto">
        <div class="space-y-4">
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between py-3 border-b">
              <span class="text-gray-500 text-sm">卡号</span>
              <span class="font-bold text-gray-800">123456789012</span>
            </div>
            <div class="flex items-center justify-between py-3 border-b">
              <span class="text-gray-500 text-sm">余额</span>
              <span class="font-bold text-green-600">¥125.80</span>
            </div>
            <div class="flex items-center justify-between py-3 border-b">
              <span class="text-gray-500 text-sm">有效期</span>
              <span class="font-bold text-gray-800">2027-06-15</span>
            </div>
            <div class="flex items-center justify-between py-3">
              <span class="text-gray-500 text-sm">押金</span>
              <span class="font-bold text-gray-800">¥20.00</span>
            </div>
          </div>

          <button @click="currentPage = 'main'" class="w-full py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
            确定
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 身份证核销页面 -->
    <div v-else-if="currentPage === 'idVerify'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">身份证核销</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col items-center justify-center">
        <div class="bg-white rounded-2xl p-4 w-full">
          <div class="flex items-center gap-2 mb-4">
            <label class="text-sm font-medium text-gray-700 w-18 flex-shrink-0">证件尾号：</label>
            <input
              v-model="idLastSix"
              type="text"
              inputmode="numeric"
              maxlength="6"
              placeholder="请输入后六位"
              class="flex-1 px-3 py-2 border-b border-gray-300 border-t-0 border-l-0 border-r-0 bg-transparent focus:outline-none focus:border-purple-500 text-left text-base font-bold"
              @focus="showIdNumpad = true"
              @input="idLastSix = idLastSix.replace(/\D/g, '')"
            />
          </div>
          
          <button @click="handleIdVerify" class="w-full py-3 bg-purple-600 text-white rounded-xl font-bold hover:bg-purple-700">
            确定
          </button>
        </div>
      </main>
      
      <!-- 证件尾号键盘 -->
      <div v-show="showIdNumpad" class="bg-gray-200 border-t border-gray-300" style="width: 100%;">
        <div class="grid grid-cols-3 border border-gray-300">
          <button
            v-for="key in idNumpadKeys"
            :key="key.value"
            @click="handleIdNumpadClick(key)"
            :class="[
              'py-3 text-sm font-bold transition-all duration-100 active:scale-95 border border-gray-300',
              key.type === 'number' ? 'bg-white text-gray-800 hover:bg-gray-100' : '',
              key.type === 'hide' ? 'bg-gray-300 text-gray-600 hover:bg-gray-400' : '',
              key.type === 'backspace' ? 'bg-gray-300 text-gray-600 hover:bg-gray-400' : ''
            ]"
          >
            <template v-if="key.type === 'backspace'">
                <svg class="w-6 h-5 mx-auto" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg">
                  <path d="M912 272.08a40 40 0 0 0-40-40H366.88A60 60 0 0 0 321.36 253L121.64 485.64a39.92 39.92 0 0 0-0.04 52.04l199.76 233.44c11.4 13.32 28.04 20.96 45.6 20.96H872a40 40 0 0 0 40-40v-480zM592.36 469.2l68.4-68.44a29.96 29.96 0 1 1 42.48 42.48l-68.44 68.4 69.12 69.12a30 30 0 1 1-42.44 42.48l-69.12-69.12-69.12 69.12a30 30 0 0 1-42.44-42.48l69.12-69.12-71.52-71.48a30 30 0 0 1 21.28-51.24c7.68 0 15.36 2.92 21.2 8.76z" fill="currentColor"/>
                </svg>
              </template>
            <template v-else>{{ key.label }}</template>
          </button>
        </div>
      </div>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 用户信息页面 -->
    <div v-else-if="currentPage === 'userInfo'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">14:35</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'idVerify'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">用户信息</h1>
          <div class="w-8"></div>
        </div>
      </header>
      
      <main class="flex-1 p-4 flex flex-col items-center justify-center">
        <div class="bg-white rounded-2xl p-6 w-full">
          <div class="space-y-4 mb-6">
            <div class="flex items-center justify-between py-3 border-b border-gray-100">
              <span class="text-gray-500">用户姓名</span>
              <span class="font-bold text-gray-800">{{ userInfo.name }}</span>
            </div>
            <div class="flex items-center justify-between py-3 border-b border-gray-100">
              <span class="text-gray-500">证件号</span>
              <span class="font-bold text-gray-800">{{ userInfo.idNumber }}</span>
            </div>
            <div class="flex items-center justify-between py-3">
              <span class="text-gray-500">查询状态</span>
              <span class="font-bold text-green-600">{{ userInfo.status }}</span>
            </div>
          </div>
          
          <button @click="currentPage = 'idVerify'" class="w-full py-3 bg-gray-200 text-gray-700 rounded-xl font-bold hover:bg-gray-300">
            取消
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 扫码页面 -->
    <div v-else-if="currentPage === 'scan'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">扫码</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col items-center justify-center">
        <div class="bg-white rounded-2xl p-6 text-center w-full max-w-sm">
          <div class="w-32 h-32 bg-cyan-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-16 h-16 text-cyan-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 4a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h14a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v4a1 1 0 001 1h2a1 1 0 001-1v-4a1 1 0 00-1-1h-2z"></path>
            </svg>
          </div>
          <p class="text-xl font-bold text-gray-800 mb-2">请扫描二维码</p>
          <p class="text-gray-500 mb-4">将二维码对准扫描框</p>
          
          <button @click="simulateScan" class="w-full py-3 bg-cyan-600 text-white rounded-xl font-bold hover:bg-cyan-700">
            模拟扫码
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 实体卡核销页面 -->
    <div v-else-if="currentPage === 'cardVerify'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">实体卡核销</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col items-center justify-center">
        <div class="bg-white rounded-2xl p-6 text-center w-full max-w-sm">
          <div class="w-32 h-32 bg-pink-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-16 h-16 text-pink-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z"></path>
            </svg>
          </div>
          <p class="text-xl font-bold text-gray-800 mb-2">请将实体卡贴近读卡区</p>
          <p class="text-gray-500 mb-4">正在等待读卡...</p>
          
          <button @click="simulateCardVerify" class="w-full py-3 bg-pink-600 text-white rounded-xl font-bold hover:bg-pink-700">
            模拟读卡
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 其他证件页面 -->
    <div v-else-if="currentPage === 'otherCert'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">其他证件</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4">
        <div class="space-y-3">
          <button @click="selectCert('学生证')" class="w-full bg-white rounded-xl p-4 flex items-center gap-3 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center">
              <svg class="w-6 h-6 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-800">学生证</span>
          </button>
          <button @click="selectCert('工作证')" class="w-full bg-white rounded-xl p-4 flex items-center gap-3 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center">
              <svg class="w-6 h-6 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-800">工作证</span>
          </button>
          <button @click="selectCert('军官证')" class="w-full bg-white rounded-xl p-4 flex items-center gap-3 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center">
              <svg class="w-6 h-6 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-800">军官证</span>
          </button>
          <button @click="selectCert('驾驶证')" class="w-full bg-white rounded-xl p-4 flex items-center gap-3 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center">
              <svg class="w-6 h-6 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-800">驾驶证</span>
          </button>
          <button @click="selectCert('护照')" class="w-full bg-white rounded-xl p-4 flex items-center gap-3 hover:shadow-md transition-shadow">
            <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center">
              <svg class="w-6 h-6 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-800">护照</span>
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 核销统计页面 -->
    <div v-else-if="currentPage === 'verifyStats'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">核销统计</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 overflow-auto">
        <div class="space-y-3">
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-teal-100 rounded-full flex items-center justify-center">
                  <svg class="w-6 h-6 text-teal-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800">本月核销</p>
                  <p class="text-sm text-gray-500">共 45 笔</p>
                </div>
              </div>
              <span class="text-xl font-bold text-teal-600">¥5,800.00</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center">
                  <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800">身份证核销</p>
                  <p class="text-sm text-gray-500">共 28 笔</p>
                </div>
              </div>
              <span class="text-xl font-bold text-purple-600">¥3,200.00</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-pink-100 rounded-full flex items-center justify-center">
                  <svg class="w-6 h-6 text-pink-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800">实体卡核销</p>
                  <p class="text-sm text-gray-500">共 12 笔</p>
                </div>
              </div>
              <span class="text-xl font-bold text-pink-600">¥1,800.00</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-4">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-cyan-100 rounded-full flex items-center justify-center">
                  <svg class="w-6 h-6 text-cyan-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                  </svg>
                </div>
                <div>
                  <p class="font-bold text-gray-800">扫码核销</p>
                  <p class="text-sm text-gray-500">共 5 笔</p>
                </div>
              </div>
              <span class="text-xl font-bold text-cyan-600">¥800.00</span>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 管理页面 -->
    <div v-else-if="currentPage === 'management'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'main'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">管理</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4">
        <div class="grid grid-cols-3 gap-3">
          <button @click="queryOperator" class="bg-white rounded-xl p-3 flex flex-col items-center justify-center hover:shadow-md transition-shadow" style="min-height: 90px;">
            <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center mb-2">
              <svg class="w-5 h-5 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0zM10 7v3m0 0v3m0-3h3m-3 0H7"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-700 text-xs">查询操作员</span>
          </button>
          <button @click="addOperator" class="bg-white rounded-xl p-3 flex flex-col items-center justify-center hover:shadow-md transition-shadow" style="min-height: 90px;">
            <div class="w-10 h-10 bg-green-100 rounded-full flex items-center justify-center mb-2">
              <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-700 text-xs">添加操作员</span>
          </button>
          <button @click="deleteOperator" class="bg-white rounded-xl p-3 flex flex-col items-center justify-center hover:shadow-md transition-shadow" style="min-height: 90px;">
            <div class="w-10 h-10 bg-red-100 rounded-full flex items-center justify-center mb-2">
              <svg class="w-5 h-5 text-red-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-700 text-xs">删除操作员</span>
          </button>
          <button @click="changePassword" class="bg-white rounded-xl p-3 flex flex-col items-center justify-center hover:shadow-md transition-shadow" style="min-height: 90px;">
            <div class="w-10 h-10 bg-purple-100 rounded-full flex items-center justify-center mb-2">
              <svg class="w-5 h-5 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-700 text-xs">修改密码</span>
          </button>
          <button @click="viewVersion" class="bg-white rounded-xl p-3 flex flex-col items-center justify-center hover:shadow-md transition-shadow" style="min-height: 90px;">
            <div class="w-10 h-10 bg-cyan-100 rounded-full flex items-center justify-center mb-2">
              <svg class="w-5 h-5 text-cyan-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-700 text-xs">查看版本</span>
          </button>
          <button @click="handleParamsConfig" class="bg-white rounded-xl p-3 flex flex-col items-center justify-center hover:shadow-md transition-shadow" style="min-height: 90px;">
            <div class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center mb-2">
              <svg class="w-5 h-5 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-700 text-xs">参数配置</span>
          </button>
          <button @click="exitManagement" class="bg-white rounded-xl p-3 flex flex-col items-center justify-center hover:shadow-md transition-shadow" style="min-height: 90px;">
            <div class="w-10 h-10 bg-orange-100 rounded-full flex items-center justify-center mb-2">
              <svg class="w-5 h-5 text-orange-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"></path>
              </svg>
            </div>
            <span class="font-bold text-gray-700 text-xs">退出</span>
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 参数配置页面 -->
    <div v-else-if="currentPage === 'paramsConfig'" class="h-full flex flex-col overflow-hidden">
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'management'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">参数配置</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 overflow-auto">
        <div class="bg-white rounded-xl p-3 space-y-3">
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-gray-600 text-xs mb-1">行业代码</label>
              <input type="text" :value="paramsConfig.industryCode" class="w-full px-3 py-1.5 bg-gray-100 border border-gray-200 rounded-md text-gray-500 text-sm" readonly>
            </div>
            <div>
              <label class="block text-gray-600 text-xs mb-1">消费商户号</label>
              <input v-model="paramsConfig.merchantNo" type="text" placeholder="商户号" class="w-full px-3 py-1.5 border border-gray-200 rounded-md focus:outline-none focus:ring-1 focus:ring-blue-500 text-sm">
            </div>
          </div>
          <div>
            <label class="block text-gray-600 text-xs mb-1">商户名称</label>
            <input v-model="paramsConfig.merchantName" type="text" placeholder="请输入商户名称" class="w-full px-3 py-1.5 border border-gray-200 rounded-md focus:outline-none focus:ring-1 focus:ring-blue-500 text-sm">
          </div>
          <div>
            <label class="block text-gray-600 text-xs mb-1">商户简称</label>
            <input v-model="paramsConfig.merchantShortName" type="text" placeholder="请输入商户简称" class="w-full px-3 py-1.5 border border-gray-200 rounded-md focus:outline-none focus:ring-1 focus:ring-blue-500 text-sm">
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-gray-600 text-xs mb-1">终端号</label>
              <input v-model="paramsConfig.terminalNo" type="text" placeholder="终端号" class="w-full px-3 py-1.5 border border-gray-200 rounded-md focus:outline-none focus:ring-1 focus:ring-blue-500 text-sm">
            </div>
            <div>
              <label class="block text-gray-600 text-xs mb-1">流水号</label>
              <input v-model="paramsConfig.serialNo" type="text" placeholder="流水号" class="w-full px-3 py-1.5 border border-gray-200 rounded-md focus:outline-none focus:ring-1 focus:ring-blue-500 text-sm">
            </div>
            <div>
              <label class="block text-gray-600 text-xs mb-1">端口号</label>
              <input type="text" :value="paramsConfig.port" class="w-full px-3 py-1.5 bg-gray-100 border border-gray-200 rounded-md text-gray-500 text-sm" readonly>
            </div>
            <div>
              <label class="block text-gray-600 text-xs mb-1">批次号</label>
              <input v-model="paramsConfig.batchNo" type="text" placeholder="批次号" class="w-full px-3 py-1.5 border border-gray-200 rounded-md focus:outline-none focus:ring-1 focus:ring-blue-500 text-sm">
            </div>
          </div>
          <button @click="saveParamsConfig" class="w-full py-2 bg-blue-600 text-white rounded-md font-bold text-sm hover:bg-blue-700">
            保存
          </button>
        </div>
      </main>

      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 查询操作员页面 -->
    <div v-else-if="currentPage === 'queryOperatorPage'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'management'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">查询操作员</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 overflow-auto">
        <div class="bg-white rounded-lg overflow-hidden">
          <div class="grid grid-cols-2 bg-gray-100 text-xs font-bold text-gray-600 py-2 px-2">
            <div class="text-center">操作员工号</div>
            <div class="text-center">操作员名称</div>
          </div>
          <div class="divide-y divide-gray-100">
            <div class="grid grid-cols-2 text-xs py-2 px-2">
              <div class="text-center">01</div>
              <div class="text-center">张三</div>
            </div>
            <div class="grid grid-cols-2 text-xs py-2 px-2">
              <div class="text-center">02</div>
              <div class="text-center">李四</div>
            </div>
            <div class="grid grid-cols-2 text-xs py-2 px-2">
              <div class="text-center">03</div>
              <div class="text-center">王五</div>
            </div>
            <div class="grid grid-cols-2 text-xs py-2 px-2">
              <div class="text-center">OP004</div>
              <div class="text-center">赵六</div>
            </div>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 添加操作员页面 -->
    <div v-else-if="currentPage === 'addOperatorPage'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'management'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">添加操作员</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-2 flex flex-col">
        <div class="bg-white rounded-lg p-3 space-y-2">
          <!-- 姓名 -->
          <div>
            <label class="block text-gray-600 text-xs mb-1">姓名</label>
            <div class="relative">
              <input 
                v-model="newOperator.name"
                type="text" 
                placeholder="非必填"
                class="w-full px-3 py-2 text-sm border border-gray-200 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 pr-8"
              />
              <button class="absolute right-2 top-1/2 -translate-y-1/2 text-gray-400">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                </svg>
              </button>
            </div>
          </div>
          
          <!-- 工号 -->
          <div>
            <label class="block text-gray-600 text-xs mb-1">工号</label>
            <input 
              v-model="newOperator.id"
              type="text" 
              placeholder="操作员工号"
              class="w-full px-3 py-2 text-sm border border-gray-200 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              :class="{ 'ring-2 ring-blue-500': activeAddField === 'id' }"
              @focus="activeAddField = 'id'"
            />
          </div>
          
          <!-- 密码 -->
          <div>
            <label class="block text-gray-600 text-xs mb-1">密码</label>
            <input 
              v-model="newOperator.password"
              type="password" 
              placeholder="请输入密码（四位数字）"
              class="w-full px-3 py-2 text-sm border border-gray-200 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
              :class="{ 'ring-2 ring-blue-500': activeAddField === 'password' }"
              @focus="activeAddField = 'password'"
            />
          </div>
          
          <!-- 确认按钮 -->
          <button @click="confirmAddOperator" class="w-full py-2 bg-blue-600 text-white rounded-md font-bold text-sm hover:bg-blue-700" style="margin-top: 25px;">
            确认
          </button>
        </div>
        
        <!-- 数字键盘 -->
        <div class="bg-white rounded-lg p-1 mt-auto">
          <div class="grid grid-cols-3 border border-gray-200">
            <button @click="inputAddNumber('1')" class="py-2 text-base font-bold bg-gray-50 border-r border-b border-gray-200 hover:bg-gray-100">1</button>
            <button @click="inputAddNumber('2')" class="py-2 text-base font-bold bg-gray-50 border-r border-b border-gray-200 hover:bg-gray-100">2</button>
            <button @click="inputAddNumber('3')" class="py-2 text-base font-bold bg-gray-50 border-b border-gray-200 hover:bg-gray-100">3</button>
            <button @click="inputAddNumber('4')" class="py-2 text-base font-bold bg-gray-50 border-r border-b border-gray-200 hover:bg-gray-100">4</button>
            <button @click="inputAddNumber('5')" class="py-2 text-base font-bold bg-gray-50 border-r border-b border-gray-200 hover:bg-gray-100">5</button>
            <button @click="inputAddNumber('6')" class="py-2 text-base font-bold bg-gray-50 border-b border-gray-200 hover:bg-gray-100">6</button>
            <button @click="inputAddNumber('7')" class="py-2 text-base font-bold bg-gray-50 border-r border-b border-gray-200 hover:bg-gray-100">7</button>
            <button @click="inputAddNumber('8')" class="py-2 text-base font-bold bg-gray-50 border-r border-b border-gray-200 hover:bg-gray-100">8</button>
            <button @click="inputAddNumber('9')" class="py-2 text-base font-bold bg-gray-50 border-b border-gray-200 hover:bg-gray-100">9</button>
            <button class="py-2 text-base font-bold bg-gray-200 border-r border-b border-gray-200 hover:bg-gray-300">
              <svg class="w-4 h-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
              </svg>
            </button>
            <button @click="inputAddNumber('0')" class="py-2 text-base font-bold bg-gray-50 border-r border-b border-gray-200 hover:bg-gray-100">0</button>
            <button @click="deleteAddChar" class="py-2 text-base font-bold bg-gray-200 border-b border-gray-200 hover:bg-gray-300">
              <svg class="w-5 h-5 mx-auto" viewBox="0 0 1024 1024" version="1.1" xmlns="http://www.w3.org/2000/svg">
                <path d="M912 272.08a40 40 0 0 0-40-40H366.88A60 60 0 0 0 321.36 253L121.64 485.64a39.92 39.92 0 0 0-0.04 52.04l199.76 233.44c11.4 13.32 28.04 20.96 45.6 20.96H872a40 40 0 0 0 40-40v-480zM592.36 469.2l68.4-68.44a29.96 29.96 0 1 1 42.48 42.48l-68.44 68.4 69.12 69.12a30 30 0 1 1-42.44 42.48l-69.12-69.12-69.12 69.12a30 30 0 0 1-42.44-42.48l69.12-69.12-71.52-71.48a30 30 0 0 1 21.28-51.24c7.68 0 15.36 2.92 21.2 8.76z" fill="currentColor"/>
              </svg>
            </button>
          </div>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 删除操作员页面 -->
    <div v-else-if="currentPage === 'deleteOperatorPage'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'management'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">删除操作员</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-3 overflow-auto">
        <div class="bg-white rounded-lg overflow-hidden">
          <div class="grid grid-cols-12 bg-gray-100 text-xs font-bold text-gray-600 py-2 px-2">
            <div class="col-span-3 text-center">选择</div>
            <div class="col-span-4 text-center">操作员工号</div>
            <div class="col-span-5 text-center">操作员名称</div>
          </div>
          <div class="divide-y divide-gray-100">
            <div 
              v-for="(operator, index) in operators" 
              :key="index"
              class="grid grid-cols-12 text-xs py-2 px-2 items-center"
            >
              <div class="col-span-3 text-center">
                <button 
                  @click="toggleOperatorSelect(index)"
                  class="w-6 h-6 rounded border-2 flex items-center justify-center"
                  :class="selectedOperators.includes(index) ? 'bg-blue-600 border-blue-600' : 'border-gray-300'"
                >
                  <svg v-if="selectedOperators.includes(index)" class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"></path>
                  </svg>
                </button>
              </div>
              <div class="col-span-4 text-center">{{ operator.id }}</div>
              <div class="col-span-5 text-center">{{ operator.name }}</div>
            </div>
          </div>
        </div>
        
        <button 
          @click="showDeleteConfirmModal = true" 
          class="w-full mt-4 py-3 bg-red-600 text-white rounded-lg font-bold hover:bg-red-700"
        >
          确定删除
        </button>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 删除确认弹窗 -->
    <div v-if="showDeleteConfirmModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs">
        <div class="text-center">
          <div class="w-16 h-16 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-red-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path>
            </svg>
          </div>
          <h3 class="text-lg font-bold text-gray-800 mb-2">是否确定删除</h3>
          <p class="text-gray-600 text-sm mb-6">已选择 {{ selectedOperators.length }} 位操作员，删除后无法恢复</p>
          <div class="flex gap-3">
            <button 
              @click="showDeleteConfirmModal = false" 
              class="flex-1 py-2 bg-gray-200 text-gray-700 rounded-lg font-bold hover:bg-gray-300"
            >
              取消
            </button>
            <button 
              @click="confirmDeleteOperator" 
              class="flex-1 py-2 bg-red-600 text-white rounded-lg font-bold hover:bg-red-700"
            >
              确定
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- 修改密码页面 -->
    <div v-else-if="currentPage === 'changePasswordPage'" class="h-full flex flex-col overflow-hidden">
      <!-- 手机状态栏 -->
      <header class="bg-gray-900 px-3 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
            <span class="text-white text-xs font-medium">4G</span>
          </div>
          <span class="text-white text-sm font-medium">{{ currentTime }}</span>
          <div class="flex items-center gap-1">
            <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path>
            </svg>
            <span class="text-white text-xs font-medium">85%</span>
          </div>
        </div>
      </header>
      
      <!-- 顶部导航栏 -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-between">
          <button @click="currentPage = 'management'" class="p-1.5 hover:bg-white hover:bg-opacity-20 rounded-lg">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
            </svg>
          </button>
          <h1 class="text-white font-bold">修改密码</h1>
          <div class="w-8"></div>
        </div>
      </header>

      <main class="flex-1 p-4 flex flex-col">
        <div class="bg-white rounded-xl p-4 space-y-4">
          <!-- 工号 -->
          <div>
            <label class="block text-gray-600 text-sm mb-1">工号</label>
            <div class="relative">
              <div class="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
                </svg>
              </div>
              <input 
                v-model="changePasswordForm.id"
                type="text" 
                placeholder="操作员工号"
                class="w-full px-12 py-3 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>
          </div>
          
          <!-- 新密码 -->
          <div>
            <label class="block text-gray-600 text-sm mb-1">新密码</label>
            <div class="relative">
              <div class="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
                </svg>
              </div>
              <input 
                v-model="changePasswordForm.password"
                type="password" 
                placeholder="请输入新密码"
                class="w-full px-12 py-3 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>
          </div>
          
          <!-- 确认密码 -->
          <div>
            <label class="block text-gray-600 text-sm mb-1">确认密码</label>
            <div class="relative">
              <div class="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
                </svg>
              </div>
              <input 
                v-model="changePasswordForm.confirmPassword"
                type="password" 
                placeholder="请再次输入新密码"
                class="w-full px-12 py-3 border border-gray-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>
          </div>
          
          <!-- 确定按钮 -->
          <button @click="showChangePasswordConfirm = true" class="w-full py-3 bg-blue-600 text-white rounded-xl font-bold hover:bg-blue-700">
            确定
          </button>
        </div>
      </main>
      
      <!-- 底部虚拟导航栏 -->
      <div class="bg-black px-4 py-2 flex-shrink-0">
        <div class="flex items-center justify-around">
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
            </svg>
          </button>
          <button @click="currentPage = 'main'" class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
            </svg>
          </button>
          <button class="w-8 h-8 flex items-center justify-center">
            <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 11.5V14m0-2.5v-6a1.5 1.5 0 113 0m-3 6a1.5 1.5 0 00-3 0v2a7.5 7.5 0 0015 0v-5a1.5 1.5 0 00-3 0m-6-3V11m0-5.5v-1a1.5 1.5 0 013 0v1m0 0V11m0-5.5a1.5 1.5 0 013 0v3m0 0V11"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 修改密码确认弹窗 -->
    <div v-if="showChangePasswordConfirm" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs">
        <div class="text-center">
          <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
          <h3 class="text-lg font-bold text-gray-800 mb-6">请确认是否修改密码</h3>
          <button 
            @click="confirmChangePassword" 
            class="w-full py-2 bg-blue-600 text-white rounded-lg font-bold hover:bg-blue-700"
          >
            确定
          </button>
        </div>
      </div>
    </div>

    <!-- 交易成功弹窗 -->
    <div v-if="showSuccessModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs text-center">
        <div v-if="['请输入工号', '密码必须为四位数字', '请输入新密码', '两次输入的密码不一致'].includes(successMessage)" class="w-20 h-20 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-10 h-10 text-red-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
          </svg>
        </div>
        <div v-else class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-10 h-10 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
          </svg>
        </div>
        <h3 class="text-xl font-bold text-gray-800 mb-4">{{ successMessage }}</h3>
        <button @click="closeSuccessModal" class="w-full py-3 bg-blue-600 rounded-xl font-bold text-white hover:bg-blue-700">
          确定
        </button>
      </div>
    </div>

    <!-- 修改密码成功弹窗 -->
    <div v-if="showChangePasswordSuccess" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs text-center">
        <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-10 h-10 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
          </svg>
        </div>
        <h3 class="text-xl font-bold text-gray-800 mb-4">修改成功</h3>
      </div>
    </div>

    <!-- 添加操作员成功弹窗 -->
    <div v-if="showAddOperatorSuccess" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs text-center">
        <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-10 h-10 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
          </svg>
        </div>
        <h3 class="text-xl font-bold text-gray-800 mb-4">操作员添加成功</h3>
      </div>
    </div>

    <!-- 版本信息弹窗 -->
    <div v-if="showVersionModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs text-center">
        <div class="w-20 h-20 bg-cyan-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-10 h-10 text-cyan-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path>
          </svg>
        </div>
        <h3 class="text-xl font-bold text-gray-800 mb-2">软件版本号</h3>
        <p class="text-gray-600 mb-4">v1.0.0</p>
        <button @click="showVersionModal = false" class="w-full py-3 bg-blue-600 rounded-xl font-bold text-white hover:bg-blue-700">
          确定
        </button>
      </div>
    </div>

    <!-- 退出确认弹窗 -->
    <div v-if="showExitConfirmModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs text-center">
        <div class="w-20 h-20 bg-yellow-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-10 h-10 text-yellow-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path>
          </svg>
        </div>
        <h3 class="text-xl font-bold text-gray-800 mb-4">是否退出应用</h3>
        <div class="flex gap-3">
          <button @click="cancelExit" class="flex-1 py-3 bg-gray-200 rounded-xl font-bold text-gray-700 hover:bg-gray-300">
            取消
          </button>
          <button @click="confirmExit" class="flex-1 py-3 bg-blue-600 rounded-xl font-bold text-white hover:bg-blue-700">
            确定
          </button>
        </div>
      </div>
    </div>

    <!-- 密码错误弹窗 -->
    <div v-if="showPasswordErrorModal" class="absolute inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
      <div class="bg-white rounded-2xl p-6 w-full max-w-xs text-center">
        <div class="w-20 h-20 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-4">
          <svg class="w-10 h-10 text-red-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
          </svg>
        </div>
        <h3 class="text-xl font-bold text-gray-800 mb-2">密码错误</h3>
        <p class="text-gray-500 mb-4">请重新输入</p>
      </div>
    </div>
        </div> <!-- 内容区域结束 -->
      </div> <!-- 手机屏幕结束 -->
    </div> <!-- 手机外形结束 -->
  </div> <!-- 外层容器结束 -->
  </template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const currentPage = ref('login')
const currentUser = ref('')
const currentTime = ref('')
const loginForm = ref({ username: '', password: '' })
const loginError = ref('')
const cardInfo = ref(null)
const consumeAmount = ref(0)
const showSuccessModal = ref(false)
const successMessage = ref('')
const successAmount = ref(0)
const currentButtonPage = ref(0)
const buttonScrollRef = ref(null)
const activeInput = ref('password')
const showNumpad = ref(true)
const readCardError = ref('')
const uploadModalVisible = ref(false)
const uploadMessage = ref('')
const uploadSuccess = ref(false)
const hasUnuploadedTransactions = ref(true)
const showLogoutModal = ref(false)
const showSettlementModal = ref(false)
const settlementMessage = ref('')
const showConfigModal = ref(false)
const quickAmount1 = ref(200)
const quickAmount2 = ref(200)
const printMerchantName = ref(true)
const printOption = ref('both')
const showAmountKeyboard = ref(false)
const activeAmountField = ref('')
const tempAmountValue = ref('')
const idLastSix = ref('')
const showIdNumpad = ref(false)
const userInfo = ref({
  name: '张三',
  idNumber: '110101199001011234',
  status: '已核销'
})
const showManagerPasswordModal = ref(false)
const managerPassword = ref('')
const showPasswordErrorModal = ref(false)
const newOperator = ref({ name: '', id: '', password: '' })
const activeAddField = ref('id')
const operators = ref([
  { id: '01', name: '张三' },
  { id: '02', name: '李四' },
  { id: '03', name: '王五' },
  { id: '04', name: '赵六' }
])
const selectedOperators = ref([])
const showDeleteConfirmModal = ref(false)
const changePasswordForm = ref({ id: '', password: '', confirmPassword: '' })
const showChangePasswordConfirm = ref(false)
const showChangePasswordSuccess = ref(false)
const showAddOperatorSuccess = ref(false)
const showVersionModal = ref(false)
const showExitConfirmModal = ref(false)
const paramsConfig = ref({
  industryCode: '32',
  merchantNo: '',
  merchantName: '',
  merchantShortName: '',
  terminalNo: '',
  serialNo: '',
  port: '9443',
  batchNo: ''
})

const numPad = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '.', '0']

const rechargeAmount = ref(0)
const quickAmounts = [50, 100, 200, 500]
const consumeCardNumber = ref('**** **** **** 1234')
const currentBalance = ref(1200.00)
const previousBalance = ref(1250.00)
const showPrintSuccess = ref(false)
const rechargeCardNumber = ref('**** **** **** 1234')
const rechargeCurrentBalance = ref(1400.00)
const rechargePreviousBalance = ref(1200.00)
const showRechargePrintSuccess = ref(false)
const rechargeUploadModalVisible = ref(false)
const rechargeUploadMessage = ref('')
const rechargeUploadSuccess = ref(false)

const numpadKeys = [
  { value: '1', label: '1', type: 'number' },
  { value: '2', label: '2', type: 'number' },
  { value: '3', label: '3', type: 'number' },
  { value: '4', label: '4', type: 'number' },
  { value: '5', label: '5', type: 'number' },
  { value: '6', label: '6', type: 'number' },
  { value: '7', label: '7', type: 'number' },
  { value: '8', label: '8', type: 'number' },
  { value: '9', label: '9', type: 'number' },
  { value: 'hide', label: '▼', type: 'hide' },
  { value: '0', label: '0', type: 'number' },
  { value: 'backspace', label: '', type: 'backspace' }
]

const idNumpadKeys = [
  { value: '1', label: '1', type: 'number' },
  { value: '2', label: '2', type: 'number' },
  { value: '3', label: '3', type: 'number' },
  { value: '4', label: '4', type: 'number' },
  { value: '5', label: '5', type: 'number' },
  { value: '6', label: '6', type: 'number' },
  { value: '7', label: '7', type: 'number' },
  { value: '8', label: '8', type: 'number' },
  { value: '9', label: '9', type: 'number' },
  { value: 'hide', label: '▼', type: 'hide' },
  { value: '0', label: '0', type: 'number' },
  { value: 'backspace', label: '', type: 'backspace' }
]

const handleNumpadClick = (key) => {
  if (key.type === 'number') {
    if (activeInput.value === 'username') {
      loginForm.value.username += key.value
    } else {
      loginForm.value.password += key.value
    }
  } else if (key.type === 'backspace') {
    if (activeInput.value === 'username') {
      loginForm.value.username = loginForm.value.username.slice(0, -1)
    } else {
      loginForm.value.password = loginForm.value.password.slice(0, -1)
    }
  } else if (key.type === 'hide') {
    showNumpad.value = false
  }
}

const handleIdNumpadClick = (key) => {
  if (key.type === 'number') {
    if (idLastSix.value.length < 6) {
      idLastSix.value += key.value
    }
  } else if (key.type === 'backspace') {
    idLastSix.value = idLastSix.value.slice(0, -1)
  } else if (key.type === 'hide') {
    showIdNumpad.value = false
  }
}

const handleIdVerify = () => {
  if (idLastSix.value.length !== 6) {
    successMessage.value = '请输入完整的证件后六位'
    successAmount.value = 0
    showSuccessModal.value = true
    return
  }
  currentPage.value = 'userInfo'
  idLastSix.value = ''
  showIdNumpad.value = false
}

const showKeyboard = () => {
  showNumpad.value = true
}

const consumeIcon = { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path></svg>' }
const rechargeIcon = { template: '<svg fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>' }

const transactionHistory = ref([
  { id: 1, type: 'consume', description: '消费', amount: 28.00, time: '14:32:18' },
  { id: 2, type: 'recharge', description: '充值', amount: 200.00, time: '13:45:22' },
  { id: 3, type: 'consume', description: '消费', amount: 45.00, time: '11:30:45' },
  { id: 4, type: 'consume', description: '消费', amount: 32.00, time: '10:20:30' }
])

const updateTime = () => {
  const now = new Date()
  currentTime.value = now.toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' })
}

let timer = null
onMounted(() => {
  updateTime()
  timer = setInterval(updateTime, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})

const handleLogin = () => {
  if (!loginForm.value.username || !loginForm.value.password) {
    loginError.value = '请输入用户名和密码'
    return
  }
  currentUser.value = loginForm.value.username
  currentPage.value = 'main'
  loginError.value = ''
}

const openAmountKeyboard = (field) => {
  activeAmountField.value = field
  tempAmountValue.value = field === 'amount1' ? quickAmount1.value.toString() : quickAmount2.value.toString()
  showAmountKeyboard.value = true
}

const closeAmountKeyboard = () => {
  showAmountKeyboard.value = false
  activeAmountField.value = ''
  tempAmountValue.value = ''
}

const inputAmountNumber = (num) => {
  if (tempAmountValue.value.length >= 4) return
  
  if (num === '00') {
    if (tempAmountValue.value.length + 2 <= 4) {
      tempAmountValue.value += '00'
    }
  } else if (num === '.') {
    if (!tempAmountValue.value.includes('.')) {
      tempAmountValue.value += '.'
    }
  } else {
    tempAmountValue.value += num
  }
}

const deleteAmountChar = () => {
  tempAmountValue.value = tempAmountValue.value.slice(0, -1)
}

const confirmAmountInput = () => {
  const value = parseFloat(tempAmountValue.value) || 0
  if (activeAmountField.value === 'amount1') {
    quickAmount1.value = value
  } else {
    quickAmount2.value = value
  }
  closeAmountKeyboard()
}

const openManagerPasswordModal = () => {
  managerPassword.value = ''
  showManagerPasswordModal.value = true
}

const closeManagerPasswordModal = () => {
  showManagerPasswordModal.value = false
  managerPassword.value = ''
}

const inputManagerPassword = (num) => {
  if (managerPassword.value.length >= 6) return
  
  if (num === '00') {
    if (managerPassword.value.length + 2 <= 6) {
      managerPassword.value += '00'
    }
  } else if (num === '000') {
    if (managerPassword.value.length + 3 <= 6) {
      managerPassword.value += '000'
    }
  } else {
    managerPassword.value += num
  }
}

const clearManagerPassword = () => {
  managerPassword.value = ''
}

const deleteManagerPasswordChar = () => {
  managerPassword.value = managerPassword.value.slice(0, -1)
}

const confirmManagerPassword = () => {
  if (managerPassword.value === '123456') {
    closeManagerPasswordModal()
    currentPage.value = 'management'
  } else {
    // 关闭密码键盘弹窗
    showManagerPasswordModal.value = false
    // 显示错误提示
    showPasswordErrorModal.value = true
    // 清空密码
    managerPassword.value = ''
    // 2秒后自动关闭错误提示
    setTimeout(() => {
      showPasswordErrorModal.value = false
      // 重新打开密码输入框
      showManagerPasswordModal.value = true
    }, 2000)
  }
}

const handleLogout = () => {
  showLogoutModal.value = true
}

const confirmLogout = () => {
  showLogoutModal.value = false
  showSettlementModal.value = true
  settlementMessage.value = '正在进行结算...'
  
  setTimeout(() => {
    settlementMessage.value = '结算完成'
    setTimeout(() => {
      showSettlementModal.value = false
      currentPage.value = 'login'
      loginForm.value = { username: '', password: '' }
      cardInfo.value = null
    }, 1500)
  }, 2000)
}

const cancelLogout = () => {
  showLogoutModal.value = false
}

const handleScroll = (event) => {
  const target = event.target
  const scrollLeft = target.scrollLeft
  const pageWidth = target.offsetWidth
  currentButtonPage.value = Math.round(scrollLeft / pageWidth)
}

const scrollToPage = (pageIndex) => {
  if (buttonScrollRef.value) {
    buttonScrollRef.value.scrollTo({
      left: pageIndex * buttonScrollRef.value.offsetWidth,
      behavior: 'smooth'
    })
  }
}

const simulateReadCard = () => {
  cardInfo.value = {
    cardNumber: '**** **** **** 1234',
    balance: 1258.00
  }
  currentPage.value = 'main'
}

let lastSuccess = true
const goToCardDetail = () => {
  lastSuccess = !lastSuccess
  if (lastSuccess) {
    currentPage.value = 'cardDetail'
    readCardError.value = ''
  } else {
    readCardError.value = '读卡失败，请重试'
    setTimeout(() => {
      readCardError.value = ''
    }, 3000)
  }
}

const goToDeduct = () => {
  currentPage.value = 'deduct'
}

const handleDeduct = () => {
  consumeCardNumber.value = '6222 8888 1234 5678'
  previousBalance.value = 1250.00
  currentBalance.value = previousBalance.value - consumeAmount.value
  transactionHistory.value.unshift({
    id: Date.now(),
    type: 'consume',
    description: '消费',
    amount: consumeAmount.value,
    time: new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit', second: '2-digit' })
  })
  currentPage.value = 'consumeSuccess'
  showPrintSuccess.value = true
  setTimeout(() => {
    showPrintSuccess.value = false
  }, 3000)
}

const startNewTransaction = () => {
  consumeAmount.value = 0
  currentPage.value = 'consume'
}

const reprintReceipt = () => {
  showPrintSuccess.value = true
  setTimeout(() => {
    showPrintSuccess.value = false
  }, 3000)
}

const goToRechargeReadCard = () => {
  currentPage.value = 'rechargeReadCard'
}

const handleRecharge = () => {
  rechargeCardNumber.value = '6222 8888 1234 5678'
  rechargePreviousBalance.value = 1200.00
  rechargeCurrentBalance.value = rechargePreviousBalance.value + rechargeAmount.value
  transactionHistory.value.unshift({
    id: Date.now(),
    type: 'recharge',
    description: '充值',
    amount: rechargeAmount.value,
    time: new Date().toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit', second: '2-digit' })
  })
  currentPage.value = 'rechargeSuccess'
  showRechargePrintSuccess.value = true
  setTimeout(() => {
    showRechargePrintSuccess.value = false
  }, 3000)
}

const startNewRecharge = () => {
  rechargeAmount.value = 0
  currentPage.value = 'recharge'
}

const reprintRechargeReceipt = () => {
  showRechargePrintSuccess.value = true
  setTimeout(() => {
    showRechargePrintSuccess.value = false
  }, 3000)
}

const handleRechargeUpload = () => {
  rechargeUploadMessage.value = '上传交易中...'
  rechargeUploadSuccess.value = false
  rechargeUploadModalVisible.value = true
  setTimeout(() => {
    rechargeUploadMessage.value = '上传完成'
    rechargeUploadSuccess.value = true
    setTimeout(() => {
      rechargeUploadModalVisible.value = false
    }, 2000)
  }, 2000)
}

const goToRechargeReprint = () => {
  currentPage.value = 'reprint'
}

const inputRechargeNumber = (num) => {
  if (num === '.') {
    if (!rechargeAmount.value.toString().includes('.')) {
      rechargeAmount.value = parseFloat(rechargeAmount.value + '.')
    }
  } else if (num === '00') {
    const newValue = rechargeAmount.value * 100
    if (newValue <= 9999.99) {
      rechargeAmount.value = newValue
    }
  } else {
    const current = rechargeAmount.value.toString()
    if (current.includes('.') && current.split('.')[1].length >= 2) {
      return
    }
    const newValue = parseFloat(current + num)
    if (newValue <= 9999.99) {
      rechargeAmount.value = newValue
    }
  }
}

const clearRechargeInput = () => {
  rechargeAmount.value = 0
}

const deleteRechargeChar = () => {
  const current = rechargeAmount.value.toString()
  if (current.length > 1) {
    rechargeAmount.value = parseFloat(current.slice(0, -1))
  } else {
    rechargeAmount.value = 0
  }
}

const handleUpload = () => {
  if (!hasUnuploadedTransactions.value) {
    uploadMessage.value = '无上传交易记录'
    uploadSuccess.value = false
    uploadModalVisible.value = true
    setTimeout(() => {
      uploadModalVisible.value = false
    }, 2000)
  } else {
    uploadMessage.value = '上传交易中...'
    uploadSuccess.value = false
    uploadModalVisible.value = true
    setTimeout(() => {
      uploadMessage.value = '上传完成'
      uploadSuccess.value = true
      hasUnuploadedTransactions.value = false
      setTimeout(() => {
        uploadModalVisible.value = false
      }, 2000)
    }, 2000)
  }
}

const goToReprint = () => {
  currentPage.value = 'reprint'
}

const inputNumber = (num) => {
  if (num === '.') {
    if (!consumeAmount.value.toString().includes('.')) {
      consumeAmount.value = parseFloat(consumeAmount.value + '.')
    }
  } else {
    const current = consumeAmount.value.toString()
    if (current.includes('.') && current.split('.')[1].length >= 2) {
      return
    }
    const newValue = parseFloat(current + num)
    if (newValue <= 9999.99) {
      consumeAmount.value = newValue
    }
  }
}

const clearInput = () => {
  consumeAmount.value = 0
}

const deleteChar = () => {
  const current = consumeAmount.value.toString()
  if (current.length > 1) {
    consumeAmount.value = parseFloat(current.slice(0, -1))
  } else {
    consumeAmount.value = 0
  }
}

const confirmConsume = () => {
  if (consumeAmount.value <= 0) return
  successMessage.value = '消费成功'
  successAmount.value = consumeAmount.value
  showSuccessModal.value = true
  consumeAmount.value = 0
}

const closeSuccessModal = () => {
  showSuccessModal.value = false
}

const simulateIdVerify = () => {
  successMessage.value = '身份证核销成功'
  successAmount.value = 100.00
  showSuccessModal.value = true
}

const simulateScan = () => {
  successMessage.value = '扫码成功'
  successAmount.value = 50.00
  showSuccessModal.value = true
}

const simulateCardVerify = () => {
  successMessage.value = '实体卡核销成功'
  successAmount.value = 80.00
  showSuccessModal.value = true
}

const selectCert = (certType) => {
  successMessage.value = `${certType}核销成功`
  successAmount.value = 60.00
  showSuccessModal.value = true
}

const queryOperator = () => {
  currentPage.value = 'queryOperatorPage'
}

const addOperator = () => {
  newOperator.value = { name: '', id: '', password: '' }
  activeAddField.value = 'id'
  currentPage.value = 'addOperatorPage'
}

const inputAddNumber = (num) => {
  if (activeAddField.value === 'id') {
    if (newOperator.value.id.length < 10) {
      newOperator.value.id += num
    }
  } else if (activeAddField.value === 'password') {
    if (newOperator.value.password.length < 4) {
      newOperator.value.password += num
    }
  }
}

const deleteAddChar = () => {
  if (activeAddField.value === 'id') {
    newOperator.value.id = newOperator.value.id.slice(0, -1)
  } else if (activeAddField.value === 'password') {
    newOperator.value.password = newOperator.value.password.slice(0, -1)
  }
}

const confirmAddOperator = () => {
  if (!newOperator.value.id) {
    successMessage.value = '请输入工号'
    successAmount.value = 0
    showSuccessModal.value = true
  } else if (newOperator.value.password.length < 4) {
    successMessage.value = '密码必须为四位数字'
    successAmount.value = 0
    showSuccessModal.value = true
  } else {
    newOperator.value = { name: '', id: '', password: '' }
    showAddOperatorSuccess.value = true
    setTimeout(() => {
      showAddOperatorSuccess.value = false
      currentPage.value = 'management'
    }, 2000)
  }
}

const deleteOperator = () => {
  selectedOperators.value = []
  currentPage.value = 'deleteOperatorPage'
}

const toggleOperatorSelect = (index) => {
  const idx = selectedOperators.value.indexOf(index)
  if (idx > -1) {
    selectedOperators.value.splice(idx, 1)
  } else {
    selectedOperators.value.push(index)
  }
}

const confirmDeleteOperator = () => {
  showDeleteConfirmModal.value = false
  const count = selectedOperators.value.length
  operators.value = operators.value.filter((_, index) => !selectedOperators.value.includes(index))
  selectedOperators.value = []
  successMessage.value = `成功删除 ${count} 位操作员`
  successAmount.value = 0
  showSuccessModal.value = true
}

const changePassword = () => {
  changePasswordForm.value = { id: '', password: '', confirmPassword: '' }
  currentPage.value = 'changePasswordPage'
}

const confirmChangePassword = () => {
  showChangePasswordConfirm.value = false
  if (!changePasswordForm.value.id) {
    successMessage.value = '请输入工号'
    successAmount.value = 0
    showSuccessModal.value = true
  } else if (!changePasswordForm.value.password) {
    successMessage.value = '请输入新密码'
    successAmount.value = 0
    showSuccessModal.value = true
  } else if (changePasswordForm.value.password !== changePasswordForm.value.confirmPassword) {
    successMessage.value = '两次输入的密码不一致'
    successAmount.value = 0
    showSuccessModal.value = true
  } else {
    changePasswordForm.value = { id: '', password: '', confirmPassword: '' }
    showChangePasswordSuccess.value = true
    setTimeout(() => {
      showChangePasswordSuccess.value = false
      currentPage.value = 'management'
    }, 2000)
  }
}

const viewVersion = () => {
  showVersionModal.value = true
}

const exitManagement = () => {
  showExitConfirmModal.value = true
}

const confirmExit = () => {
  showExitConfirmModal.value = false
  currentPage.value = 'main'
}

const cancelExit = () => {
  showExitConfirmModal.value = false
}

const handleParamsConfig = () => {
  currentPage.value = 'paramsConfig'
}

const saveParamsConfig = () => {
  successMessage.value = '参数配置保存成功'
  successAmount.value = 0
  showSuccessModal.value = true
}
</script>
