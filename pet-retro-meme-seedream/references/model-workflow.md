# 火山方舟配置

豆包端点负责看图和策划，Seedream 端点负责编辑。准备一个支持图片输入的豆包端点和一个能将编辑结果以 `b64_json` 返回的 Seedream 端点。端点与调用权限由各自的火山方舟账号管理。

在技能目录运行以下命令，随后编辑 `config/models.local.json`，填入两个端点的实际 ID。

```bash
python3 -m pip install -r requirements.txt
cp config/models.example.json config/models.local.json
```

在运行环境中设置 `ARK_TEXT_API_KEY` 和 `ARK_IMAGE_API_KEY`，分别用于分析和图像生成。如果使用独立密钥文件，可在本地配置为每个角色设置 `api_key_file`，并将 `api_key_file_format` 设为 `raw_key_text` 或 `dotenv`。环境变量优先于密钥文件。

## 执行

运行示例前，将 `SKILL` 设为技能目录的绝对路径。先创建计划文件和输出文件所在的目录，并使用新的文件名。如果有适合的视觉参考，先查看，再为每张图传入一个 `--reference`，最多三张。

```bash
python3 "$SKILL/scripts/ark_meme.py" check-keys
python3 "$SKILL/scripts/ark_meme.py" run \
  --input "/absolute/path/pet.jpeg" \
  --brief "拟人、欠揍，有明确动作。不要只是裁切和模糊。" \
  --caption none \
  --plan-file "/absolute/work/plan-01.json" \
  --output "/absolute/outputs/meme-01.png"
```

默认新系列无字用 `--caption none`；已在当前系列开启配文案或用户明确要求时用 `--caption auto`。准确指定文案可写入 brief，检查计划中的 caption 是否逐字符合；必要时先用 `plan` 子命令并检查/编辑计划，再用 `generate`。`generate` 使用保存的 plan，不会再次调用豆包。输出不覆盖已有文件。

看图策划通过 `/chat/completions` 发出原图与所选参考；图像编辑通过 `/images/generations` 发出相同图像角色及完整提示词。默认一次生成一张，请求 `2048x2048`，视觉上仍是低清旧图。Pillow 仅用于输入预览编码、解码保存和尺寸检查，风格转换全部由 Seedream 完成。

脚本只发送显式传入的图片，不扫描用户文件夹。它不自动重试付费请求、不换模型、不盲目下载响应中的任意链接。当前图像解析要求 `b64_json`；若端点不支持，报告具体限制并检查官方接口，不通过重试探测参数。超时可能已计费，先确认状态再考虑新调用。

## 检查与交付

实际打开输出核对身份、动作、mean 表情、文案与 1:1；API 成功不等于好笑。若脚本失败，不声称已出图。图片存在但被非方形检查拦下时，将其当待修稿。只有明确质量问题才做至多两次有针对性的修订，不自动循环。需要多张时每张独立的动作/文案计划，逐张调用，不能只复制同一姿势改字。

接口核对入口：[方舟图像生成](https://www.volcengine.com/docs/82379/1541523)、[方舟对话](https://www.volcengine.com/docs/82379/1494384)。不同端点可用参数以账号实际响应为准。
