# AI直排详情页 Skill（菜芽yaya）

用于制作电商详情页和产品介绍长图。提供商品实拍、产品资料和风格参考图，Skill 会先拆解参考图，再规划详情页的板块顺序和文案。确认方案后，默认为首图和第一个板块做三版粗稿。选定一版后，延展为完整长图和可编辑 PSD。也可以从已有稿件开始做局部修改。

## 下载完整安装包

**[下载 AI.SKILL.yaya.zip（约 113 MB）](https://github.com/ignorantsqu/ai-detail-page-yaya/releases/download/original-zip/AI.SKILL.yaya.zip)**

完整 Skill 发布在 [Releases 的 Assets](https://github.com/ignorantsqu/ai-detail-page-yaya/releases/tag/original-zip) 中，请选择 `AI.SKILL.yaya.zip`。其中包含 `SKILL.md`、参考规范、审核清单、字体及其许可证和预览、字体覆盖检查脚本。

## 在 Codex 中安装

1. 下载并解压 ZIP，找到直接包含 `SKILL.md` 的 `ai-detail-page-yaya` 文件夹。
2. 将整个 `ai-detail-page-yaya` 文件夹复制到 `~/.agents/skills/`。Windows 可在文件资源管理器地址栏输入 `%USERPROFILE%\.agents\skills`，目录不存在时先创建。只在当前项目中使用时，可放入项目的 `.agents/skills/`。
3. 在 Codex 中输入 `$ai-detail-page-yaya` 选择这个 Skill。如果列表里没有出现，重启 Codex 后再试。

[Codex Skills 官方文档](https://developers.openai.com/codex/skills)

## 使用示例

上传商品实拍、参考图和商品资料。有尺寸、品牌规范或平台要求时，一起提供。

> 用 `$ai-detail-page-yaya` 根据我上传的商品实拍和参考图做电商详情页。先拆解参考图并给出适配建议，等我确认视觉方向后，再规划全页板块和文案。
