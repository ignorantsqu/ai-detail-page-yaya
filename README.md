# AI直排详情页 Skill（菜芽yaya）

用于制作电商详情页和产品介绍长图。提供商品实拍、产品资料和风格参考图，Skill 会先拆解参考图，再规划详情页的板块顺序和文案。确认方案后，默认为首图和第一个板块做三版粗稿。选定一版后，延展为完整长图和可编辑 PSD。也可以从已有稿件开始做局部修改。

## 下载与字体说明

**首次安装推荐 [下载轻量版（约 1.2 MB）](https://github.com/ignorantsqu/ai-detail-page-yaya/releases/download/original-zip/ai-detail-page-yaya-lite.zip)。** 轻量版包含完整工作流、审核清单和字体预览，参考图拆解、板块规划和文案可以直接开始。

**[下载配套字体包（约 112 MB，可选）](https://github.com/ignorantsqu/ai-detail-page-yaya/releases/download/original-zip/ai-detail-page-yaya-fonts.zip)。** 这 18 个字体文件是我自己整理的一些可商用字体，随包附有 OFL 许可文本，主要用于标题和正文排版，以及打开 PSD 时还原原稿字形。

**有常用字体的话，建议直接用自己的。** 排版时把实际要用的 `.otf` 或 `.ttf` 文件随任务上传给 Skill，并注明各自用于标题还是正文。按字体的具体许可确认商用、嵌入和再分发范围。只在本次项目中使用时，按需提供所用字体即可。

如果你想用我整理的字体，本地可将字体包解压后的 `ai-detail-page-yaya/assets/fonts/open/` 复制到已安装 Skill 的 `assets/fonts/` 下。云端任务可按需上传本次使用的字体文件。若 Photoshop 打开 PSD 时提示缺字，可在操作系统安装所需字体后重新打开。

[下载原始完整包（含配套字体，约 113 MB）](https://github.com/ignorantsqu/ai-detail-page-yaya/releases/download/original-zip/AI.SKILL.yaya.zip)

## 在 Codex 中安装

1. 下载并解压 ZIP，找到直接包含 `SKILL.md` 的 `ai-detail-page-yaya` 文件夹。
2. 将整个 `ai-detail-page-yaya` 文件夹复制到 `~/.agents/skills/`。Windows 可在文件资源管理器地址栏输入 `%USERPROFILE%\.agents\skills`，目录不存在时先创建。只在当前项目中使用时，可放入项目的 `.agents/skills/`。
3. 在 Codex 中输入 `$ai-detail-page-yaya` 选择这个 Skill。如果列表里没有出现，重启 Codex 后再试。

[Codex Skills 官方文档](https://developers.openai.com/codex/skills)

## 使用示例

上传商品实拍、参考图和商品资料。有尺寸、品牌规范或平台要求时，一起提供。

> 用 `$ai-detail-page-yaya` 根据我上传的商品实拍和参考图做电商详情页。先拆解参考图并给出适配建议，等我确认视觉方向后，再规划全页板块和文案。
