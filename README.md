# 鲸鱼娘余额伙伴 · Whale Companion

> 跑长任务的中途，你想知道这轮花了多少。切面板、找数字、切回来——思路断在那一下。
>
> 右下角有个数字，你不用点开它。

[English](README.en.md) · [更新日志](CHANGELOG.md) · [参与贡献](CONTRIBUTING.md)

![version](https://img.shields.io/badge/version-1.5.0-4FD1C5)
![license](https://img.shields.io/badge/license-MIT-blue)
![platform](https://img.shields.io/badge/platform-DeepSeek%20Harness-1E3A5F)
![art](https://img.shields.io/badge/art-fan--made%20%C2%B7%20non--commercial-FFB3C3)

<img width="1202" height="564" alt="image" src="https://github.com/user-attachments/assets/4a9a1b92-854d-47c5-88b2-a57623b7475b" />


## 它做什么

挂在右下角，一行余额、四行用量。眼睛扫一下就有数，不用点任何东西。

| 显示 | 来源 |
| --- | --- |
| 余额 / 赠送额度 | Harness 账户通道，每 30 秒 |
| Token 总量、常用模型 | 装了 `dsh-usage-panel` 时读取 |
| 今日费用、累计费用 | 装了 `dsh-cost-meter` 时读取 |

后两项**可选**。没装这两个插件，挂件只显示余额，不会报错，也不会空一块出来。

## 为什么是这个形状

- **竖向窄条，只占右边 234px**：把空间往上用，不挤输入框。
- **标签在左、数字在右**：四组数字对齐成一列，比一块一块往下堆更省眼睛。
- **明细默认收起**：鼠标移上去才展开「入 / 出」「调用次数」。不展开时，四行就是四行。
- **一切跟随主题**：颜色、字号、圆角、阴影全部用 Harness 自己的设计变量，深色模式自动跟着变，不硬编码任何颜色。

## 界面

```
        ┌──────────────────┐
        │                  │   234 × 234 方图
        │     鲸鱼娘        │   左键换一张 · Shift 随机
        └──────────────────┘
        ┌──────────────────┐
        │ 余额              │
        │ ¥0.00            │   24px
        │ + 赠送 ¥4.65      │   有赠送时出现
        │ ─────────────    │
        │ Token 总量  3.84亿 │
        │ 常用模型  v4.1-fl…│   等宽字形，悬停看全名
        │ 今日费用  ¥14.73  │
        │ 累计费用  ¥14.73  │
        │ ─────────────    │
        │ ‹  自动·顺序   ›  │
        └──────────────────┘
```

四种状态都有单独设计：加载中显示进度且不跳动；未登录写明「登录后可见」；读取失败保留上次数字并提示重试；金额过长自动降字号，不溢出。

## 安装

需要已安装 DeepSeek Harness，且账户功能可用（桌面端或浏览器里的 Web 界面均可）。

**方式一：图形界面（推荐）**

1. 下载 [Releases](../../releases) 里的 `whale-companion-1.5.0.zip`，解压到固定目录；
2. 侧边栏 **插件 → 添加插件**；
3. 粘贴解压后目录的**绝对路径**，或本仓库的 Git 地址，确认信任提示；
4. 页面没变化就刷新一次。

**方式二：让 Agent 装**

> 帮我安装本地插件包 `C:\Users\你\Documents\whale-companion`

Agent 会调用 `plugin_manager` 的 `install_bundle`；返回 `application: applied` 即已生效。

**方式三：npm / tarball**

```bash
pnpm add /path/to/whale-companion-1.5.0.tgz
```

**卸载**：设置 → 插件 → 停用或移除「鲸鱼娘余额伙伴」，或让 Agent 执行 `remove_bundle`（目标 `@local/whale-companion`）。

## 使用

| 操作 | 效果 |
| --- | --- |
| 左键点图 | 下一张表情（重置轮换计时） |
| `Shift` + 左键 | 随机换一张 |
| 悬停卡片 | 展开明细（入 / 出、调用次数），自动轮换暂停 |
| 点模式按钮 | 自动·顺序（60 秒）→ 自动·随机 → 手动 |
| 点余额数字 | 立即刷新 |

## 口径说明

**余额**来自已登录的 DeepSeek 账户，含两个钱包：充值余额（主显示行）与赠送额度（绿色 `+ 赠送` 行，仅正数时出现）。两者都不代表本次会话花费。

**Token 总量**为计费口径：未缓存输入 + 缓存读 + 缓存写 + 输出。数字比「实际进出的文本量」大很多，因为缓存命中的部分也计入。

**费用**取自 `dsh-cost-meter` 的账本，与它自己的界面同源同口径。若在那里改过汇率或价格，这里跟着变。

## 图片与版权

十六张图全部来自公开的粉丝表情档案馆 [蓝色大肥鱼档案馆](https://fisharchive.cc/#wall)（fisharchive.cc，作者 EDMOK）：

- 采集规则：以站点公开清单 [`stickers/index.json`](https://fisharchive.cc/stickers/index.json) 为准，**长边 : 短边 ≤ 1.2** 的图才入选；当前清单 289 张，符合条件 208 张（165 张方图 + 43 张近方图）。
- 再从这 208 张里挑出 16 张，覆盖委屈、震惊、开心、卖萌、加油、得意、疑惑、生气等表情。
- 每张居中裁剪成方形 420px WebP 后内嵌；两张近方图（`008` 0.91、`084` 0.89）裁剪幅度最大。
- 入选：`004 008 009 033 056 071 073 080 084 089 099 104 107 184 185 187`。

站点素材以 CC BY-NC-SA 4.0 发布，单张作品权利归各自创作者；角色「蓝色大肥鱼 / 鲸鱼娘 / DeepSeek娘」原作属上善无形，DeepSeek 元素二次设计属 ZipZipPipe。本插件仅作个人、非商业用途，不主张任何美术权利；商业使用请先取得原作者许可。完整声明与下架渠道见 [NOTICE.md](NOTICE.md)。

## 常见问题

**为什么只显示 ¥0.00 和赠送额度？**
充值余额确实是 0，赠送额度是独立钱包；官方账户页也是分两行展示的。

**为什么没有费用那两行？**
需要装 `dsh-cost-meter`。用量面板本身不提供金额，所以只有它能在挂件上显示费用。

**为什么看不到鲸鱼娘？**
确认插件已启用、页面已刷新。没有登录账户时挂件仍会显示，只是把数字换成登录提示。

**会不会把我的余额或凭证上传到别处？**
不会。余额请求走 Harness 的账户服务，插件只拿到金额与币种；不读取 token，没有任何第三方上报。

**能换成自己的图吗？**
可以，编辑 `client.js` 顶部 `ARTS` 数组的 data URI。图片建议 1:1、≥420px、WebP 压缩。

**会不会挡住界面？**
只占右下角 234px 宽的一列，层级低于弹窗。打开右侧边栏时可能覆盖它底部一小块。

## 开发

```text
whale-companion/
├─ index.js            # Host 半：空 apply（渲染全在客户端）
├─ client.js           # Client 半：UI、轮换、余额与用量读取（16 张图内嵌）
├─ cordis.patch.yml    # bundle 插入的插件行
├─ assets/             # 插件图标 + 16 张一览图
├─ locale/             # 插件管理页的标题与描述
├─ docs/               # 发布文案、仓库设置（不随插件安装）
└─ package.json        # dsh.bundle / dsh.client 声明
```

- 没有构建步骤：改完 `client.js` 重新安装一次（`remove_bundle` → `install_bundle`）再刷新页面即可。
- 只用主题变量（`--dsw-*`）与原生 React，不依赖 Harness 的 Client 包；没有一处硬编码颜色。
- 详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。最近：**1.5.0** — 界面按宿主设计系统重做；新增 Token 总量、常用模型、今日费用、累计费用四行。

## 许可

- 代码：[MIT](LICENSE)
- 美术素材：版权归原作者，非商业粉丝使用，**不包含在 MIT 授权内**（见 [NOTICE.md](NOTICE.md)）

---

<sub>本项目是社区插件，与 DeepSeek 官方无隶属关系。DeepSeek Harness 的插件机制见其官方文档。</sub>
