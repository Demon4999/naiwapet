# 第三方素材说明

## 奶蛙形象与表情

桌宠使用的奶蛙形象、表情和正面/侧面/背面素材来自 [naiwahub.com](https://naiwahub.com/zh/memes)，由本插件做裁切、去背景和压缩后内嵌。原始形象及相关权利归其权利人所有。

## 笑声音频

- 来源仓库：[jiasjdia/naiwa](https://github.com/jiasjdia/naiwa)（公开的「奶小蛙桌宠」仓库）。
- 原始文件：[media/laugh.wav](https://raw.githubusercontent.com/jiasjdia/naiwa/main/media/laugh.wav)，本目录的 `laugh.wav` 是下载后未经改动的副本；仓库的 `media_map.json` 将该文件用于 `clips.laugh`。
- 内嵌片段：`laugh-meme.wav` 截取原始笑声音轨 1.00–4.00 秒，取左声道，重采样为 24 kHz 单声道 16-bit，并在首尾加了很短的淡入淡出；随后以 data URI 内嵌进 `client.js`。片段由网络原声转码截取而来，没有使用合成音或自行生成的音效。
- 来源仓库中未找到明确针对音频的独立许可声明；素材权利归原作者或原权利人所有。如需公开再分发或商用，请先向原作者确认授权。
