# 宠物复古爆浆表情包

把一张宠物照片做成 1:1 的复古聊天表情包。默认保留原宠物的花纹、脸型和标志性特征，用一个拟人动作或欠揍表情配合旧群聊的低清质感。默认无字，也可以指定短句。

| 技能 | 使用条件 |
| --- | --- |
| [`pet-retro-meme`](pet-retro-meme/SKILL.md) | 使用宿主提供的 AI 图像编辑能力 |
| [`pet-retro-meme-seedream`](pet-retro-meme-seedream/SKILL.md) | 用火山方舟的豆包端点策划，再用 Seedream 编辑图像。需要 [Python 和方舟端点配置](pet-retro-meme-seedream/references/model-workflow.md) |

## 安装与使用

下载仓库并解压。将所选技能的整个子目录放进宿主的技能目录。Codex 项目可以放在项目根目录的 `.agents/skills/` 下。使用 Seedream 版时，在技能目录完成上方的方舟配置。

上传宠物照片后，调用 `$pet-retro-meme` 或 `$pet-retro-meme-seedream`。可以只发图，也可以加一句要求，例如「做成趴在电脑前假装很忙的样子，配字『今天先这样』」。

两个版本都能只用宠物照片和文字配方生成。有适合的参考图时，可以另外提供 1–3 张。

## 许可证

仓库内的技能说明、文档和脚本采用 [MIT 许可证](LICENSE)。原包中的第三方参考图未随仓库发布。
