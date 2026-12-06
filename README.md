# LuckyTools

一个简洁、有趣的今日运气小工具。使用纯前端实现，可以快速查看运气值、幸运数字、幸运颜色、今日锦囊和随机行动。

## 功能

- 运气值：随机测算今日运气，并提供整体、事业、心情参考值
- 幸运数字：随机生成 1 到 99 之间的数字
- 幸运颜色：随机推荐一种幸运颜色
- 今日锦囊：随机生成今日生活建议
- 随机行动：随机获得一个轻松可执行的小任务
- 最近记录：本地保存最近 20 次运气测算，并支持滚动查看
- 响应式布局：适配桌面端和移动端
- 动效与无障碍：包含生成动画、面板过渡和减少动态效果支持

## 快速开始

项目不依赖构建工具或第三方包，克隆后直接在浏览器中打开 `index.html` 即可使用。

```powershell
git clone <https://github.com/T-PageCode/LuckyTools>
cd LuckyTools
Start-Process .\index.html
```

也可以使用 VS Code 的 Live Preview 插件启动页面。

## 项目结构

```text
LuckyTools/
├── index.html  # 页面结构、样式与交互脚本
├── README.md   # 项目说明
├── LICENSE     # Apache-2.0 开源协议
└── .gitignore
```

## 技术栈

- HTML5
- CSS3
- 原生 JavaScript
- Web Animations API

## 说明

所有结果均由本地随机算法生成，仅供娱乐，不构成任何实际决策建议。

## 许可证

本项目基于 [Apache License 2.0](LICENSE) 开源。
