# 🌤️ 七日天气预报

一个简洁美观的纯前端天气查询小应用。输入城市名称，一键查看未来 7 天天气预报。

## ✨ 功能

- 🔍 **城市搜索** — 支持中英文城市名（北京、Tokyo、London...）
- 📅 **7 天预报** — 最高温/最低温、天气状况、降水概率
- 🎨 **美观 UI** — 渐变背景 + 天气卡片，支持悬停动画
- 📱 **响应式** — 桌面 / 平板 / 手机 全适配
- 🌐 **免费 API** — 使用 [Open-Meteo](https://open-meteo.com/) 开放接口，无需 API Key

## 🚀 使用方式

### 方法一：直接打开
1. 下载 `index.html`
2. 双击用浏览器打开
3. 输入城市名，点击查询

### 方法二：部署到 GitHub Pages
1. Fork 本仓库
2. Settings → Pages → Source 选择 `main` 分支
3. 保存后即可通过 `https://<你的用户名>.github.io/<仓库名>` 访问

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| HTML5 | 页面结构 |
| CSS3 | 样式 + 响应式布局 + 动画 |
| Vanilla JS | API 调用 + DOM 渲染 |
| Open-Meteo API | 地理编码 + 天气预报数据 |

## 📡 API 说明

- **地理编码**：`https://geocoding-api.open-meteo.com/v1/search` — 城市名 → 经纬度
- **天气预报**：`https://api.open-meteo.com/v1/forecast` — 经纬度 → 7 天预报

两个 API 均免费开放，无需注册或 API Key。

## 📂 项目结构

```
weather-app/
├── index.html   # 应用主文件
└── README.md    # 本文件
```

## 📄 许可

MIT License
