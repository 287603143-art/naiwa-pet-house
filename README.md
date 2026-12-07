# 奶蛙的小屋 · Milo's Pet House

**▶ 在线试玩 / Live demo: https://287603143-art.github.io/naiwa-pet-house/**

一个装在单个 HTML 文件里的虚拟宠物养成小屋。主角是奶蛙 Milo：一只黄色圆润的青蛙，绿色圆眼睛，奶白色大肚腩。

**零依赖、零联网、一个文件** —— 下载 `index.html`，用浏览器打开就能玩，存档自动保存在浏览器本地。

<p align="center">
  <img src="assets/milo.png" alt="奶蛙 Milo" width="220">
</p>

## 功能

- **六条状态**：饱食、心情、精力、清洁、健康、亲密度，随真实时间自然下降，要定时照顾
- **日常照顾**：喂食（8 款食物）、陪玩（多种玩法）、洗澡、睡觉、摸头（点一下宠物就是摸头）
- **成长系统**：等级与经验、金币、商店、背包
- **每日玩法**：每日签到、每日任务、照顾日记
- **本地存档**：进度保存在 `localStorage`，关掉页面也不会丢；离线可用

## 快速开始

1. 下载本仓库的 `index.html`
2. 用任意现代浏览器打开（手机、平板、电脑都可以）
3. 开始养蛙 🐸

想放到网上分享给朋友？把仓库开启 **GitHub Pages**（Settings → Pages → Source 选 main 分支），就能得到一个公开链接，手机上打开还可以「添加到主屏幕」，像 App 一样用。

## 换成你自己的宠物

这套系统的宠物形象只是一张图。想把主角换成你家猫、你家狗，或者你喜欢的角色：

1. 准备一张透明底或纯色底的宠物图（PNG/WebP）
2. 在 `index.html` 里找到宠物图的 `data:image/png;base64,...`，换成你自己图片的 base64
3. 顺手把名字、台词改一改，就是一只全新的专属宠物

> 本仓库是**开源展示版**：包含完整的养成系统引擎。作者实际接单的「专属宠物定制版」（用客户宠物照片生成形象与表情、专属台词与纪念功能）不在此开源范围内。

## 技术说明

- 纯原生 HTML + CSS + JavaScript，无框架、无构建步骤、无外部请求
- 状态衰减按真实时间计算，存档键 `naiwa-pet-v1`
- 单文件约 400 KB，其中大部分是宠物图片本身

## License

[MIT](LICENSE)

---

## English

**Milo's Pet House** is a virtual pet game that lives in a *single HTML file* — no dependencies, no network requests, no build step. Download `index.html`, open it in any modern browser, and start raising Milo, a round yellow frog with green eyes and a big cream belly.

Features: six needs (satiety, mood, energy, cleanliness, health, affection) that decay in real time; feeding, playing, bathing, sleeping and petting; levels, coins, a shop and an inventory; daily check-ins, daily quests and a care diary. Progress is saved in `localStorage` and works fully offline.

The pet is just one embedded image — swap the base64 PNG in `index.html` and rename the pet to make the house your own. Released under the MIT License.
