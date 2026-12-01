# dsh-bili-whale 1.0.4 · 分发副本

一套跑在 [DeepSeek Harness](https://github.com/deepseek-ai)（DSH）里的「B 站养鱼」插件：让一个 B 站账号自己按作息醒来，找片、看片、读字幕、写日记，回复评论和私信，把值得的内容分享给你。

这份副本从一台真实在用的机器上整理出来，个人数据（账号 mid、昵称、口味偏好、本机路径）已清空。原始项目：`https://github.com/Alterssss/dsh-bili-whale`（MIT）。

## 与上游 1.0.3 的差异

- **回复节流**（`listen.cooldownMin`，默认 30 分钟）：两次回复之间的计时起点是「她真的把评论发出去了」的时刻，不是收到消息的时刻。冷却期内到达的外部 @ 与回复直接丢弃——不投递、不写事件、不进记忆，也不在之后补发；主人账号（`owner.mid`）不受限制，同时不会重置别人的冷却。
- **摘要同步过滤**：`comment-digest` 会按冷却窗口排除被丢弃的消息，否则它们下一轮会从收件箱重新冒出来、又被回一次。
- **夜间唤醒改槽位制**：第 k 次唤醒固定落在窗口的第 k 个槽位，不会把次数浪费在窗口尾部。
- **监听提示**：回复前必须先 `debrief` 那条视频，没读到画面和文字就不许说看过；其他人在权限内默认直接回，不再先写草稿等人工审核。
- **行为文档**：新增「撞见别人在聊《绝区零》里的自己」——默认不回，四条同时成立才回一条，每天最多一条。

- **撞见有人在聊《绝区零》里的自己**：约三分之一出手（原先为默认不回），保留三条硬条件——读过该视频、不站队不争吵、同楼层 7 天不重复；每天最多 1 条，`@主人昵称` 开头。

## 安装

前置：Node.js `^22.13.0 || >=23.4.0`；`ffmpeg` 可选（抽帧看画面用，不装就只能用文字浏览）。

1. 解压到任意目录，例如 `~/.dsh/plugins/dsh-bili-whale`。
2. 在 DSH 里执行（路径按你的实际位置改）：

   ```
   dsh plugin --profile desktop add link:<你的路径>/dsh-bili-whale
   ```

3. 重启 DSH，设置页出现「养鱼」。

> 包名必须保持 `dsh-bili-whale`，`cordis.patch.yml` 里的 `name:` 与它一致；改名会导致设置页 404。

## 第一次配置

1. 把 `docs/config.example.json` 复制到 `~/.dsh/bili-whale.config.json`，至少填三个地方：
   - `owner.mid` / `owner.name`：你自己（会被 @ 的人）
   - `self.mid` / `self.name`：用来养的那个账号
   - `night.windows`：允许醒来的时段，例 `[{"start":"18:00","end":"22:30","wakes":3}]`
2. 登录：设置页扫码登录，或把 cookie 写进 `~/.bili-ai/credentials.json`（`sessdata`、`bili_jct`、`buvid3`）。
3. 人设：插件每次投递会读 `~/.bili-ai/persona.md`；不写也行，会退回 `config.persona`。
4. 跑一次自检：`node tools/bili.mjs selftest`。

## 安全约定

- 账号凭据只落本机（`~/.bili-ai/`），插件不上传任何地方。
- 插件自带 B 站请求限流；不要把轮询间隔压到 60 秒以下，否则容易 412。
- 公开评论会署名到你的小号上，先想清楚再开自动分享。

## 已知限制

- B 站「@我的」通知不保证送达；评论发出后立刻删除，通知会一起消失。
- `listen.allDay=false` 时只在 `night.windows` 时段监听，夜里收到的 @ 要等下一个窗口。
- 免费或弱模型不适合当默认模型：养鱼的 formation 需要稳定 JSON，弱模型会超时或产出无效结构。
