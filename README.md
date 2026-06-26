# 坦克大战 · Tank Battle 🎮

一个用纯 HTML5 + Canvas + 原生 JavaScript 实现的经典坦克大战游戏，单文件、无依赖、打开即玩。

![status](https://img.shields.io/badge/play-online-e94560) ![tech](https://img.shields.io/badge/HTML5-Canvas-blue)

## ✨ 特性

- 🎯 经典玩法：消灭所有敌方坦克，同时保护底部基地（★）
- 🧱 三种地形：砖墙（可被子弹打破）、钢墙（不可破坏）、基地
- 🤖 敌方坦克 AI：自动寻路、偏向进攻基地、随机开火
- 💥 爆炸特效、子弹互相抵消、坦克碰撞检测
- 📈 多关卡递进：关卡越高敌人越多、地图越复杂
- ❤️ 生命 / 得分 / 关卡 实时 HUD
- 🪶 单个 `index.html`，零依赖，离线可玩

## 🕹️ 操作

| 操作 | 按键 |
| --- | --- |
| 移动 | `W` `A` `S` `D` 或 方向键 |
| 开火 | `空格` |
| 暂停 / 继续 | `P` |

## 🚀 运行

直接用浏览器打开 `index.html` 即可，无需任何安装或构建。

也可以在本地起一个静态服务器：

```bash
# Python
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 🌐 在线试玩（GitHub Pages）

仓库的 **Settings → Pages** 中将分支设为 `main` / 根目录后，
即可通过 `https://<你的用户名>.github.io/<仓库名>/` 在线游玩。

## 📂 项目结构

```
tank_Battle/
├── index.html   # 全部游戏逻辑（HTML + CSS + JS）
└── README.md
```

## 📜 许可证

MIT License，可自由使用与修改。
