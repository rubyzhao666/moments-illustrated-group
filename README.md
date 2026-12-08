# moments-illustrated-group · 朋友圈插画合照

把**真实合照 / 群像**重绘成「2.5D 插画 / 动漫写实」风格，适合发微信朋友圈。身份保真优先于变好看。

MIT · 开源 Agent Skill（[Agent Skills](https://agentskills.io) / Cursor Skill 格式）

## Demo

下图由本 Skill 从一张真实课堂合照生成。背景投影上的**合作机构 logo/名称**与**助教人名**均已隐去，仅保留活动感谢标题与课堂场景，避免泄露个人信息。

![Demo: illustrated group photo for WeChat Moments (names on slide redacted)](examples/wechat-moments-demo-redacted.jpg)

## 安装

复制到你的 Agent skills 目录，或在支持 Skill 的宿主里导入本仓库的 `SKILL.md`：

```bash
# 示例：放到本地 skills 目录
git clone https://github.com/rubyzhao666/moments-illustrated-group.git
# 再按你的 Agent 宿主方式链接 / 导入 SKILL.md 与 references/
```

在对话里调用：

```text
用 moments-illustrated-group，把这张活动合照做成朋友圈插画风，3:4，保留所有人和背后招牌。
```

```text
Use moments-illustrated-group on this dinner group photo; keep identities and poses; soft cinematic illustration for WeChat Moments.
```

## 风格锁（摘要）

- 高保真数字插画，不是滤镜，不是纯写实精修，不是夸张 Q 版
- 保留人数、站位、服装与可辨身份特征
- 电影感偏暖主光；社交分享向、明亮可发朋友圈
- 默认竖版 `3:4`；横排多人合照可用 `16:9` / `4:3` 以免切脸

完整步骤、验收门禁与发布边界见 [`SKILL.md`](./SKILL.md)。风格参考图在 [`references/`](./references/)。

## 隐私与发布

- 加载本 Skill **不等于**授权发布到朋友圈或任何平台
- 公开示例图请打码或裁掉背景中的人名、工号、联系方式等敏感信息（本仓库 Demo 已隐去名单）
- 未经授权，不要把他人照片做成公开案例

## License

[MIT](./LICENSE)
