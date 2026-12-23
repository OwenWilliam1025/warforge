# 战争工坊 | WAR FORGE

纯前端二战 3D 浏览器战术战棋 / RTS 游戏，支持电脑键鼠与手机触屏双端分流部署。

## 目录结构

```text
war_forge/
├── index.html                  # 设备自动路由入口（PC / 手机）
├── pc.html                     # PC 端主程序
├── mobile.html                 # 手机端主程序
├── manifest.json               # PWA 清单
├── README.md                   # 项目目录说明
├── docs/
│   └── DEV_SYNC.md.docx        # 开发协作与交接文档（不参与网页运行）
└── assets/
    ├── audio/                  # 背景音乐与音频资源
    │   └── The_High_Ground.mp3
    ├── fonts/                  # 本地字体文件
    │   ├── wf_serif_zh.woff2
    │   └── wf_typewriter.woff2
    ├── js/                     # 本地第三方脚本
    │   └── three.min.js
    ├── ui/                     # 菜单背景、档案风纸张、印章、打赏码等界面图
    └── textures/               # 独立 PBR 贴图包（WebP + manifest.json）
        ├── manifest.json
        ├── armor/
        │   ├── ger_dunkelgelb/
        │   └── ussr_4bo/
        └── terrain/
            ├── steppe_meadow/
            ├── plowed_field/
            ├── dirt_track/
            └── scorched_crater/
```

## 部署说明

将本目录下的全部内容（`index.html`、`pc.html`、`mobile.html`、`manifest.json` 与 `assets/`）按原层级上传至 GitHub Pages 或任意静态 Web 服务器即可运行。
