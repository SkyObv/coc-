---
name: "uniappx-easycom-component"
description: "在 uni-app x (uvue) 项目中按 easycom 约定新建可复用组件并接入页面。当用户要新增组件、把页面片段抽成组件、或组件标签无法识别时调用。"
---

# uni-app x 新建 easycom 组件并接入页面

适用场景：uni-app x（`.uvue`）纯安卓项目，组件需要在页面里直接以标签使用，不手动 import / 注册。

## 1. 命名与目录约定（easycom 默认规则）

路径必须严格满足：

```
components/<组件名>/<组件名>.uvue
```

且三者**完全一致**（kebab-case）：

- 文件夹名 = 文件名 = 页面里使用的标签名

例如 `components/nav-bar/nav-bar.uvue` → 页面里写 `<nav-bar>`。

## 2. 新建步骤

1. 建目录 `components/<name>/`，在其中创建 `<name>.uvue`。
2. 文件结构：
   ```vue
   <template>
     <view class="root">...</view>
   </template>
   <script setup lang="uts">
     // 逻辑
   </script>
   <style>
     .root { ... }
   </style>
   ```
3. 若是「tab 内容区」组件，根节点用 `scroll-view` 并加 `flex: 1`，让它占满导航栏与底部栏之间且可独立滚动。
4. 页面模板里直接写 `<name></name>`，**无需 import、无需在 `components` 注册、无需在 `main.uts` 全局注册**。

## 3. 接入后注意事项

- easycom 是**编译期扫描**，新建组件后通常需要在 HBuilderX 里**重新运行**一次；热更新有时不会触发重扫，表现为「标签不识别」。
- 组件命名不要带中文、不要多层嵌套（如 `components/a/b/b.uvue` 默认扫不到），否则需在 `pages.json` 配 `easycom.custom` 自定义映射。
- 页面根节点 `.page` 显式设 `background-color`，并在 `pages.json` 的 `globalStyle` 配 `backgroundColorContent`，避免空内容 / 切换时露黑底。

## 4. 单页多 tab 的推荐结构（避免切换闪屏）

不要用 `uni.reLaunch` / `uni.navigateTo` 在多个页面间切 tab（会触发窗口转场，易闪黑）。改为：

- 只保留一个页面（如 `pages/index/index.uvue`）作为外壳。
- 每个 tab 的内容抽成 `components/<name>-view/<name>-view.uvue`。
- 外壳用一个 `currentTab` 状态 + `v-show` 切换：
  ```vue
  <nav-bar></nav-bar>
  <home-view v-show="currentTab == 'home'"></home-view>
  <upgrade-view v-show="currentTab == 'upgrade'"></upgrade-view>
  <tab-bar :active="currentTab" @change="onTabChange"></tab-bar>
  ```
- 底部 `tab-bar` 组件不要自己跳路由，只 `emit('change', key)`，由外壳改 `currentTab`。
- 优势：导航栏 / 底部栏只渲染一次，切换只是内容显隐，无转场无闪屏；`v-show` 还能保留各 tab 的滚动位置与内部状态。

## 5. 组件无法识别时的排查顺序

1. 确认 `components/<name>/<name>.uvue` 三者名字完全一致。
2. 确认没有多一层嵌套目录。
3. 重新运行 App（触发 easycom 重扫）。
4. 仍不行则在 `pages.json` 显式声明：
   ```json
   "easycom": { "autoscan": true, "custom": {} }
   ```
   或为特殊命名加 `custom` 正则映射。
5. 页面 `navigationStyle: custom` 下，若顶部内容被状态栏遮挡，在内容区顶部加状态栏高度占位（`uni.getSystemInfoSync().statusBarHeight`）。

## 6. 不要做的事

- 不要把可复用片段放在 `pages/` 下——那里是页面（路由目标），不会被 easycom 自动导入。
- 不要在 easycom 已生效时又去 `main.uts` 手动全局注册同一组件，避免重复与混淆。
- 不要用 `uni.reLaunch` 做 tab 切换（会闪屏、丢失状态）。
