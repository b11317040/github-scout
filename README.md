# homework

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```
1. 我問了 AI 什麼問題來搞懂程式碼？

我請AI幫我解釋網頁如何跟GitHub溝通拿到照片，這讓我了解資料傳輸的流程，還有如果沒有圖片會發生啥事，理解程式碼如何預防無圖或找不到資料的狀況，還有就是程式碼裡各段的功能，讓我可以更清楚把邏輯連結起來。

2. AI給我什麼比喻讓我聽懂了？

AI把很多的Vue術語變成了生活化，盒子ref，reactive等等，AI程式碼裡用來放資料的地方就是盒子，Name盒裝我打的名字，Data盒裝GitHub回傳，連在一起的盒子v-model把v-model成一種連動關係，我在網頁文字框打字，盒子裡的內容會同步變，不用我去手動搬資料。