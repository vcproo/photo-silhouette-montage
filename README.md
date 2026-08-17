# Photo Silhouette Montage

一个可复用的 Codex Skill，用来把照片处理成「高级感剪影蒙版拼贴」风格。

这个风格的核心是：

- 下半部分保留原始照片，作为干净的横向画面条。
- 上半部分是暖白纸感背景。
- 上半部分放置一个动物或物体剪影，剪影内部填充原照片内容。
- 剪影边缘是柔和、水彩、半透明的蒙版效果。
- 整体气质安静、克制、有编辑感，避免图标感、贴纸感和粗糙蒙版。

## 已确认可复用形态

当前 skill 内置 5 个已经调好的形态模板：

- `butterfly`：蝴蝶
- `hummingbird`：蜂鸟
- `fish`：鱼
- `deer_head`：鹿头
- `jellyfish`：水母

狼形态已默认排除，除非后续明确重新启用。

## 目录结构

```text
photo-silhouette-montage/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── templates/
│       ├── butterfly_premium.png
│       ├── deer_head_premium.png
│       ├── fish_tail_refined.png
│       ├── hummingbird_blurred.png
│       └── jellyfish_premium.png
└── references/
    └── shape-recipes.md
```

## 安装

把仓库克隆到 Codex 的 skills 目录：

```bash
git clone https://github.com/vcproo/photo-silhouette-montage.git ~/.codex/skills/photo-silhouette-montage
```

Windows 默认路径通常是：

```powershell
git clone https://github.com/vcproo/photo-silhouette-montage.git "$env:USERPROFILE\.codex\skills\photo-silhouette-montage"
```

安装后重启 Codex，或开启一个新任务，让 skill 列表刷新。

## 使用方式

显式调用：

```text
使用 $photo-silhouette-montage 处理 image 文件夹里的图片
```

指定某个形态：

```text
使用 $photo-silhouette-montage，用鹿头形态处理这张图片
```

让 skill 自动判断形态：

```text
使用 $photo-silhouette-montage 处理 image 文件夹里的所有图片，并根据画面内容选择最合适的形态
```

## 形态选择建议

- 森林、雾气、山、雪山、树木、索道：优先使用 `deer_head`
- 湖泊、河流、瀑布、山谷、倒影：优先使用 `fish`
- 蓝天、云层、薄雾、浅色山脉：优先使用 `jellyfish`
- 灯笼、夜景灯光、暖色光斑、花朵：优先使用 `butterfly`
- 轻盈、飞行感、花枝、留白较多的画面：可使用 `hummingbird`

## 质量标准

好的结果应该满足：

- 下方原图条干净清楚，没有被过度风格化。
- 上方背景有暖白纸感和留白。
- 剪影能一眼识别，但边缘不生硬。
- 蒙版有柔和、水彩、半透明的过渡。
- 画面有高级感和编辑感。
- 没有文字、logo、水印、装饰边框。

需要避免：

- 硬切的矢量边缘。
- 卡通、贴纸、图标感。
- 动物眼睛或头部过于清晰。
- 鱼尾杂乱。
- 水母触须过多过乱。
- 蜂鸟头部、眼睛、喙太明确。

## 模板资产

`assets/templates/` 中的图片是已确认风格的参考模板。后续生成时应把它们作为视觉参考，以保证不同批次的输出仍然保持同一套审美方向。
