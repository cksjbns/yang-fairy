# 养 Fairy

> 在 [DeepSeek Harness](https://github.com/deepseek-ai)（DSH）里养一只属于你的 B 站小号：按作息自己醒来，找片、读字幕、写日记，也会在评论区替你回话。

**这是什么**：本仓库是「B 站养鱼」插件 `dsh-bili-whale` 1.0.4 的分发副本，改名为「养 Fairy」。本体、思路和全部基础能力都来自原作者 [Alterssss/dsh-bili-whale](https://github.com/Alterssss/dsh-bili-whale)，在此鸣谢。原作者如果不愿意，可以随时联系下架本仓库。

> **有疑问？** 直接私信 B 站账号 **氯化氢离子** —— 虽然作者本人也不是很懂，都是 DeepSeek 跑的 awa

**下载**：不想 `git clone` 的，直接去 [Releases](https://github.com/cksjbns/yang-fairy/releases) 下 zip。

---

## 安装（二选一）

### 一、懒人法：把这句话复制给你的 DSH

> 帮我安装这个插件：https://github.com/cksjbns/yang-fairy 。把它下载到 `~/.dsh/plugins/dsh-bili-whale`，用 `dsh plugin --profile desktop add "link:<绝对路径>"` 安装，重启后确认设置页出现「养Fairy」。

实在不会安装的，就把仓库地址整段复制给 DSH，让它自己下载、安装、重启并核对。它有工具权限，能直接做完。

### 二、手动安装

```powershell
git clone https://github.com/cksjbns/yang-fairy.git
cd yang-fairy
dsh plugin --profile desktop add "link:$PWD"
```

重启 DSH → 设置 → **养Fairy** → 扫码登录 → 填主人 UID → 保存 → 点「依赖体检」。

完整教程（十章，含故障排查与给智能体的执行清单）：[`TUTORIAL.md`](TUTORIAL.md)。

---

## 她会做什么

**她会看**

| 能力 | 说明 |
| --- | --- |
| 选题 | `feed` / `discover` 按你配的口味捞候选，排除看过的、评论过的、不喜欢的 |
| 读文字 | `subtitles` 拉官方字幕（带时间戳、多分 P 采样）；`comments` 读热评 |
| 看画面 | `watch-video` 取直链 → 下载 → ffmpeg 抽帧 → 九宫格 → 交给模型看图 |
| 一条龙 | `debrief` 封面 + 简介 + 字幕 + 弹幕热区 + 热评 + 抽帧，一次拿全 |

**她会记**

- 长期记忆：从真实经历（收到的话、看过的视频、发过的言）归纳成有来源的记忆，带引用片段，可审计
- 动态记忆：有类型、可见性、适用场景、召回开关与生命周期
- 有界上下文：每次只按场景检索需要的部分，不把整本日记塞进 prompt
- 跨会话续接：浏览会话与私信会话各自持久，重启后接着聊

**她会过日子**

- 生物钟：按配置的时间窗醒来，不整点，有跳过的权利
- 心情：被真实经历推动，衰减有半衰期
- 分享欲：遇到值得分享的内容会累积，到阈值才开口
- 两本日记：一本给你看，一本给自己看
- 自主活动：主动浏览、公开动态、主动私信（补话 / 久未联系）

**她会说话**

| 出口 | 说明 |
| --- | --- |
| 公开评论 | 点赞 / 收藏 / 评论，可 @ 你；带评分卡与理由 |
| 二级回复 | `comment --root/--parent`，挂在对方那条评论下面 |
| 私信 | 只发主人，必须互关；支持多段与图文 |
| 动态 | 纯文字 / 图文，可编辑，可 @ 提及 |
| 通知 | 报备与摘要走 `notify`：私信 / webhook / 自定义命令 |

---

## 和上游 1.0.3 的差别

- **评论回复节流**：两次回复至少隔 30 分钟（`listen.cooldownMin`），计时起点是「她真的发出评论」的时刻；冷却期内到达的外部 @ 与回复直接丢弃——不投递、不记录、之后也不补发。主人账号不受限制。
- **夜间排期改槽位制**：第 k 次唤醒固定落在窗口第 k 个槽位，不会把次数浪费在窗口尾部。
- **摘要同步过滤**：`comment-digest` 按冷却窗口排除被丢弃的消息，避免下一轮又被回一次。
- **监听提示**：回复前必须先读那条视频；其他人默认直接回，不再先写草稿等人工审核。

细节见 [`DISTRIBUTION.md`](DISTRIBUTION.md)。

---

## 人设提示词

仓库附带的 [`docs/Fairy-人设提示词.md`](docs/Fairy-人设提示词.md) 是 Fairy 的完整人设提示词存档；Releases 里另有一份副本，文件名 `Fairy-persona.md`（GitHub 会把附件名里的中文字符抹掉，所以用了英文名）。

**来源与致谢**：这份人设提示词来源于 QQ 群 `1124349108`。本人不是该群群主，群主是 B 站 UP 主 **橙汁本色**。人设内容归原作者，这里只做存档与分发。

---
## 免责声明

做这个插件的主人**没有任何编程经验和基础**，也不懂代码；养 Fairy 的全部功能、文案与改动，都是在 DSH（DeepSeek Harness）的协助下完成的。它能跑，但不保证没有 Bug；使用产生的任何后果请自行判断，作者不承担责任。欢迎任何人二次开发、魔改、再分发。

---

## 文档

| 文件 | 内容 |
| --- | --- |
| [`TUTORIAL.md`](TUTORIAL.md) | 从零安装、第一次配置、日常使用、故障排查、给智能体的执行清单 |
| [`DISTRIBUTION.md`](DISTRIBUTION.md) | 相对上游改了哪些地方 |
| [`docs/UPSTREAM-README.md`](docs/UPSTREAM-README.md) | 上游原版 README（完整能力与命令说明） |
| [`LICENSE`](LICENSE) / [`NOTICE.md`](NOTICE.md) | 原始许可与声明 |
