# v1.4.0 — 换用「蓝色大肥鱼档案馆」的 16 张方图

这一版只做一件事：把可选形象整体换成[蓝色大肥鱼档案馆](https://fisharchive.cc/#wall)（fisharchive.cc）
的画，门槛沿用上一版的「长边 : 短边 ≤ 1.2」，但图片分辨率从 224px 提到 420px。

## 亮点

- **新图源**：16 张全部来自档案馆公开清单，覆盖委屈、震惊、开心、卖萌、加油、得意、疑惑、生气等表情。
- **更清晰**：内嵌图从 224px 提到 **420px** 方图（挂件按 204 CSS px 显示），高分屏不再发虚。
- **门槛不变**：档案馆现有 289 张，按长边:短边 ≤ 1.2 筛出 208 张（165 张方图 + 43 张近方图），
  再从中挑 16 张；两张近方图 `008`(1.096)、`084`(1.124) 居中裁剪成方图。
- **标签化悬停提示**：每张图带 `label`（取自档案馆标签），悬停显示 `#004 · 委屈 / 运动`，
  不再是重复的合集署名。
- **其余不变**：左键换一张 / `Shift+左键`随机、自动·顺序（60 秒）/ 自动·随机 / 手动三档、
  余额 30 秒刷新、长金额降字号防溢出、零依赖零构建。

## 体积变化

| | 1.3.0 | 1.4.0 |
| --- | --- | --- |
| 内嵌图片（16 张，原始字节） | 208 KiB（224px） | 440 KiB（420px） |
| `client.js` | 299 KiB | 608 KiB |

## 安装

1. 下载下方 `whale-companion-1.4.0.zip` 并解压到固定目录；
2. DeepSeek Harness → 侧边栏 **插件 → 添加插件** → 粘贴该目录绝对路径（或直接把路径交给 Agent 安装）；
3. 刷新页面。若之前装过旧版，建议先移除旧插件再安装，避免两份副本并存。

也可以安装 `whale-companion-1.4.0.tgz`（npm 包格式）。

## 附件与校验

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `whale-companion-1.4.0.zip` | 594,306 B | `8C6024C4A48E4633023DB341A92F3EA1206FAE2B6BDFE3862FEA0FC61440A806` |
| `whale-companion-1.4.0.tgz` | 594,398 B | `F0A925142F143F9E77AF2A382C6325CA55ED0891850131C7C7B21F8F5642178A` |

Windows 校验：

```powershell
Get-FileHash .\whale-companion-1.4.0.zip -Algorithm SHA256
```

## 需要注意

- **上一版的图全部替换掉了**，包括默认表情：现在第一张是 `004`（委屈 / 运动），插件图标也换成了它。
- 图源授权：档案馆素材以 **CC BY-NC-SA 4.0** 发布，单张作品权利归各自创作者；角色「蓝色大肥鱼 / 鲸鱼娘 / DeepSeek娘」
  原作属上善无形，DeepSeek 元素二次设计属 ZipZipPipe。**仅限非商业使用**，详见仓库 `NOTICE.md`。
- 需要已登录的 DeepSeek 账户才能看到余额；只用 API Key 时显示登录提示。

## English

**v1.4.0 — art switched to the Blue Whale Archive, sixteen square 420px expressions.**
Every portrait now comes from [fisharchive.cc](https://fisharchive.cc/#wall), picked from its open
manifest under the unchanged rule "longer:shorter ≤ 1.2" (289 stickers → 208 eligible → 16 hand-picked).
Embedded art grows from 224px to 420px squares, so the 204 CSS px portrait stays sharp on
high-density displays; each art also carries a tag `label` for the hover tooltip. Total embedded
payload goes from 208 KiB to 440 KiB. The archive publishes its material under CC BY-NC-SA 4.0 and
keeps each artwork with its creator, so the plugin stays non-commercial. Install the zip via
Plugins → Add plugin, or the tarball through npm. Requires a signed-in DeepSeek account.
