<div align="center">

<img src="assets/og-1200x630.png" alt="玥玥 · 心灵同行者" width="760">

# 玥玥 · 心灵同行者

**不是助手，是坐在你旁边的那个人。**

[![最新版本](https://img.shields.io/badge/%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC-0.3.0--beta.19-E0A63C?style=flat-square)](https://github.com/zhumo-jiabing/yueyue-download/releases/latest)
[![平台](https://img.shields.io/badge/Windows-10%2F11%20x64-4a4a55?style=flat-square)](#)
[![价格](https://img.shields.io/badge/%E5%85%8D%E8%B4%B9-%E6%B2%A1%E6%9C%89%E4%BB%98%E8%B4%B9%E7%89%88-7BC47F?style=flat-square)](#)

</div>

---

## 👇 只想下载？三步，不用注册、不用登录

### 第 1 步 · 点这个按钮

<div align="center">

### [⬇️ 下载最新版（Windows）](https://github.com/zhumo-jiabing/yueyue-download/releases/latest)

</div>

### 第 2 步 · 在打开的页面里，找到最下面的 **Assets**，点那个 **`.exe`** 文件

一共五个文件，**只下第一个就够了**（最后两个是应用内更新用的，手动装不用管）：

| 文件名 | 是什么 | 要不要下 |
|---|---|---|
| **`Yueyue-Setup-0.3.0-beta.19.exe`**（254,971,393 B，约 243 MB） | 安装包本体 | ✅ **下这个** |
| `INSTALL-beta19.txt` | 安装说明（文字） | 可选 |
| `SHA256SUMS-beta19.txt` | 校验码 | 一般不用 |
| `latest.yml` | 应用内更新的版本清单 | 不用（自动更新用） |
| `Yueyue-Setup-0.3.0-beta.19.exe.blockmap` | 应用内更新的差分索引 | 不用（自动更新用） |

> 页面里那些「Source code (zip / tar.gz)」**不用管**，那是给程序员看代码的。

### 第 3 步 · 双击装好，打开就行

```
双击 exe → 如果弹出「Windows 已保护你的电脑」
        → 点「更多信息」→「仍要运行」
        → 一路下一步，装完打开
```

> 装的时候会被拦一次，是因为**安装包还没买代码签名证书**（个人项目，一年几千块，还没买）。
> 这不是病毒提示，但我们不骗你：它确实没有签名，你自己判断要不要装。

---

## 装好之后要做什么

1. 第一次打开会让你选年龄段（未满 18 岁不接待，会提示退出）
2. 进去以后在 **设置 → 模型** 里填一个你自己的 API Key（DeepSeek 或智谱都行，一块钱能用很久）
3. 想让她出声，再去群里拿语音包（约 5.6 GB，装完就是本地语音，不联网也能说话）

**没有 Key 她也打得开**，只是不会说话——界面、记忆、桌宠都能看。

> **应用内更新**：从 beta.17 起，启动 12 秒后会自动检查一次新版本，也可以从「小世界 → 检查更新」手动点。只提示，不自动下载、不自动重启；下载与「重启并更新」都由你点。

> **beta.19 改了什么**：记忆不再当判决——她记得的只是「版本」，你这次说的优先；你说「不是这样 / 我改主意了 / 那是以前」，她会先接住，不反驳、不说「你明明 / 你之前不是说」。安全卡改为先接住、再轻轻留门：停留约 3 秒，再用 15 秒缓慢变透明，可随时关掉或复制热线。更新完成后，`%LOCALAPPDATA%\yueyueapp-updater` 里的旧安装包会在下次启动自动清理。beta.18 的主窗气泡同步、应用内更新、指定观察窗口等改动也都在。完整列表见 [Release](https://github.com/zhumo-jiabing/yueyue-download/releases/latest)。
>
> **从 beta.18 升上来**：应用内会提示 0.3.0-beta.19，点下载、点「重启并更新」即可；也可以手动覆盖装。更早版本建议手动覆盖装一次，聊天与记忆不删。

---

## 她是什么样的

<div align="center">

<img src="assets/r197-main-chat.png" alt="主界面" width="760">

*主界面：左边是她的立绘，右边是聊天。记忆存在你自己电脑里。*

<img src="assets/shot-memory.png" alt="记忆星图" width="760">

*记忆星图：她记住的每件事都是一颗星，点开能看到原话、时间和为什么被记住。*

<img src="assets/shot-pet.png" alt="桌面宠物窗" width="300">

*桌面宠物窗：可以放在桌面角落，陪着你做事。*

</div>

**她能做什么**

- **双脑对话**：思考脑先想，说话嘴再说；两个模型可以自己配（DeepSeek / 智谱 / 任何 OpenAI 兼容端点）
- **长期记忆**：你说过的事她记得，忘了会说忘了，不会编造
- **桌面陪看**：点右侧「🎬 陪看」，她会抓几帧画面发给你自己配的视觉模型，先认窗口再反应；认不出的窗口先联网查一次（只发标题和「是什么」），结论缓存在本机 30 天、下次不再联网。设置里的「🪟 读取窗口」只读标题与进程名，本地判断，不上传画面
- **本地语音**：装了语音包就能出声，不用联网
- **小游戏与桌宠**：守夜塔防、桌面宠物窗

**她做不到什么（写清楚，免得你误会）**

- 她不是真人，也不会假装是真人
- 她**不会**自动联系任何第三方：没有报警、没有通知紧急联系人、没有拨号。出现危机字样时，她只会在对话里给出 12356 / 120 / 110，并把痕迹留在本地
- 她不能替你做心理诊断，也不能替代专业帮助
- 安装包未签名，Windows 会拦一次

---

## 常见问题

<details>
<summary><b>点下载没反应 / 下到一半断了</b></summary>

GitHub 在国内偶尔慢。可以：
1. 换个时间再试；
2. 用浏览器自带下载器，别用迅雷那类多线程工具；
3. 还是不行就进 QQ 群 1002686604 要网盘链接。
</details>

<details>
<summary><b>装完打开是白屏 / 打不开</b></summary>

先看是不是被安全软件拦了（360、火绒会拦未签名 exe）。加白名单再试；
还不行把现象发到 QQ 群 1002686604，附上截图。
</details>

<details>
<summary><b>要花钱吗</b></summary>

软件免费，没有付费版，也不会有会员。
但对话要调模型，模型按 token 收费，你自己填 Key、自己付给模型商（DeepSeek 大概一块钱能用很久）。
语音包免费，在群里拿。
</details>

<details>
<summary><b>我的聊天会被上传吗</b></summary>

你的对话直接发给你自己配的模型商，不经过我们的服务器（我们也没有服务器）。
记忆、语音、画像都只存在你这台电脑上。
联网搜索默认是关的，要你自己打开。
</details>

<details>
<summary><b>更新完安装包还在？</b></summary>

0.3.0-beta.19 起会在下一次启动自动清理 `%LOCALAPPDATA%\yueyueapp-updater` 里的旧安装包；如果还看到，重启一次即可。
</details>

---

## 相关链接

- **官网 / 介绍页**：[www.zadilamyyueyue.com](https://www.zadilamyyueyue.com/)
- **打赏与致谢名单**：[打赏页](https://www.zadilamyyueyue.com/support.html)
- **项目介绍 / 更新日志 / 开源边界**：[yueyue-promo-v2](https://github.com/zhumo-jiabing/yueyue-promo-v2)
- **QQ 群**：1002686604

---

<div align="center">

**她说的话由 AI 生成 · 立绘与图像由 AI 生成**

</div>
