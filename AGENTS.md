# GitHub 偵察機 - OpenCode 開發指南

## 專案基本設定

### 啟動開發伺服器
```sh
npm run dev
```
然後用瀏覽器開啟 http://localhost:5173

### 檢查程式碼有沒有錯
```sh
npm run lint
```

### 打包給別人用
```sh
npm run build
```

---

## 重要約定（請一定要遵守）

### 1. 說話方式
這是一位大二初學者的私人專案，只懂 HTML。**嚴禁使用** Vue 專業術語：

| 禁用的詞 | 用這個代替 |
|---------|-----------|
| ref, reactive, computed | 盒子（放資料的盒子） |
| lifecycle, onMounted, onUnmounted | 生命週期、開始時、結束時 |
| component, props, emit | 小工具、傳話、喊話 |
| composable, hook | 共用的工具箱 |
| template, v-if, v-for | 模板、顯示/隱藏開關、列表製造機 |

### 2. 程式碼寫法
每次實作只寫**一小段**（5-15 行），在旁邊加上**白話文註解**。

範例：
```vue
<script setup lang="ts">
// 用一個盒子存放使用者輸入的名字
const nameBox = ref('')  // 盒子：一開始是空的

// 監視這個盒子，裡面的東西變了就做什麼
watch(nameBox, (newValue) => {
  console.log('名字被改成了：', newValue)
})
</script>

<template>
  <!-- 一個文字框，用兩層繫結連接到那個盒子 -->
  <input v-model="nameBox" placeholder="請輸入名字" />
  <!-- 顯示盒子裡的東西 -->
  <p>你好，{{ nameBox }}！</p>
</template>
```

### 3. 檔案結構說明
```
src/
├── App.vue      ← 主要的頁面（在這裡開始）
├── main.ts      ← 網頁一開始會執行的程式碼（不要動）
├── components/  ← 小工具資料夾（自己新增）
├── composables/ ← 共用工具箱資料夾（自己新增）
└── assets/      ← 放圖片、CSS 等資源（自己新增）
```

---

## 開發流程

每個功能都這樣做：
1. 先在 `App.vue` 的 `<template>` 畫出樣子
2. 再在 `<script setup>` 加上邏輯
3. 寫完一小段就測試
4. 有問題馬上問我
