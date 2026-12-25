# 🎄 浪漫雪夜圣诞树 · 微信可分享祝福网页

一个针对手机端、桌面端与微信内置浏览器深度优化的浪漫雪夜圣诞贺卡网页。好友在微信点击链接即可直接打开，欣赏超清雪夜集市圣诞树、动态飘雪与发光流星、聆听经典圣诞纯音乐，并拆开专属圣诞祝福礼盒。

- **在线访问地址（中文版）**：https://henryzhenyu.github.io/merry-christmas/
- **English Version (for Twitter / X)**：https://henryzhenyu.github.io/merry-christmas/en/
- **源码仓库**：https://github.com/HenryZhenYu/merry-christmas

## ✨ 特色功能

- **超清大尺寸雪夜背景（`christmas-card-bg-1080x2340.webp`）**：1080×2340 无文字竖版背景图（约 0.3 MB），`object-fit: cover` 居中适配手机与桌面宽屏（桌面两侧搭配柔和模糊光晕底衬）。
- **独立点树与夜空许愿交互**：
  - 轻触圣诞树主体可自下而上点亮温暖光晕，并触发约 1 秒的扩散光环与星光粒子特效，再次点击可切换「暖金圣诞夜 / 梦幻冰雪夜 / 电影复古暖调」。
  - 点击夜空或底部「🌠 许愿流星」按钮，可触发约 1.5 秒带发光尾迹的许愿流星动画。
- **经典圣诞纯音乐（100% 音量）**：内置 3 首经典圣诞音乐 MP3（《祝你圣诞快乐》《铃儿响叮当》《平安夜》），支持播放/暂停与随时切换曲目（下一首按钮扩大至 `44×44px` 以上防止误触），适配微信内置浏览器。
- **拆礼盒与翻牌抽签**：点击树下呼吸光圈礼盒或底部按钮拆开祝福卡片，支持带 0.5 秒翻牌淡入动画的祝福签抽取。
- **一键定制与系统分享**：点击「💌 定制专属贺卡」填写收件人、署名与祝福语（支持四种带高亮选中态的快捷模板、隐私提示与系统分享 / 复制链接回退），同时支持 `Esc` 关闭弹窗与 `prefers-reduced-motion` 无障碍适配。

## 🔗 URL 参数定制（可选）

你也可以直接在链接后拼接参数来定制内容（支持中文与表情）：

- `?to=小雪` 或 `?t=小雪`：收件人名称
- `?from=Henry` 或 `?f=Henry`：发送人署名
- `?msg=圣诞快乐呀` 或 `?m=圣诞快乐呀`：自定义祝福语

示例：
`https://henryzhenyu.github.io/merry-christmas/?to=测试好友&from=Henry&msg=愿你平安喜乐圣诞快乐`

## 🎵 音乐版权说明

- **经典圣诞纯音乐（Kevin MacLeod · CC BY 4.0）**：
  - `"We Wish you a Merry Christmas"` Kevin MacLeod (incompetech.com) — CC BY 4.0
  - `"Jingle Bells"` Kevin MacLeod (incompetech.com) — CC BY 4.0
  - `"Silent Night"` Kevin MacLeod (incompetech.com) — CC BY 4.0
