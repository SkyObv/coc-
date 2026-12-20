# COC 助手

一个基于 uni-app x 的《部落冲突》（Clash of Clans）村庄升级管理工具，用于查看建筑工人、实验室、宠物小屋的升级进度，并在升级完成前推送通知提醒。

**项目正在开发中，功能与界面都还会持续调整。**

## 功能

- **数据导入**：复制游戏村庄 JSON 后，点击「同步数据」即可导入，支持保存多个村庄
- **升级总览**：按建筑工人 / 实验室 / 宠物小屋三类展示正在进行的升级、剩余时间与预计完成时间
- **帮手加速推算**：支持建筑工人学徒、实验室助手，自动外推「一直指派」时的后续冷却循环，给出真实完成时间
- **魔法物品加速**：研究药水、研究浓汤等按配置自动套用到对应目标，规则集中在 `static/magic-boosts.json`
- **完成提醒**：把升级完成时间登记为系统闹钟，支持提前提醒、闹钟方式等设置
- **自动刷新**：每分钟按当前时间重算剩余时间，到点自动显示「已完成」

## 技术栈

- [uni-app x](https://doc.dcloud.net.cn/uni-app-x/)，Vue 3 语法，UTS 语言
- HBuilderX 5.39+，蒸汽模式（vapor），视图层编译目标为字节码
- 目标平台：Android

## 目录结构

```
components/
  home-view/          首页：升级卡片展示、数据同步
    homedate.uts      入口层：读文件 / 缓存 / 定时刷新
    model/            数据模型（按职责拆分）
      constants.uts   常量（建筑 data id、帮手段时长等）
      format.uts      时间格式化与通用工具
      upgrade-item.uts  单个升级项（含加速推算）
      helper-info.uts   帮手小屋
      builder-info.uts  建筑工人
      lab-info.uts      实验室
      pet-info.uts      宠物屋
      magic-boost.uts   魔法物品规则解析
      home-date.uts     玩家数据对象与组装
  notice-view/        通知列表
  settings-view/      设置
  nav-bar/ tab-bar/ page-container/
utils/
  userdata.uts        数据目录与文件路径
  notify.uts          通知编排（升级完成 → 系统闹钟）
static/
  magic-boosts.json   魔法物品加速配置
uni_modules/
  coc-notify/         本地通知插件（Android）
```

## 开发

1. 用 HBuilderX 打开项目
2. 运行到 Android 真机或模拟器
3. 复制游戏村庄 JSON 到剪切板，在首页点击「同步数据」

命令行编译校验：

```bash
HBuilderX/cli.exe publish app-android --type appResource --project <项目绝对路径>
```

## 待办

- [ ] 补充更多魔法物品的加速规则
- [ ] 完善界面细节与交互
- [ ] 更多平台适配