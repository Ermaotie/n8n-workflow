# n8n YouTube 作者字幕翻译与发布工作流

该仓库提供一个可导入的 n8n 工作流，用于实现以下流程：

1. 用户维护 YouTube 作者（频道）列表。
2. 批量获取作者视频。
3. 由用户选择需要处理的视频。
4. 从视频音频提取字幕。
5. 根据用户设置翻译字幕。
6. 将字幕写入视频文件。
7. 归档处理后的视频。
8. 发布到目标平台。

## 工作流文件

- `workflows/youtube-subtitle-publish.json`

## 前置依赖

- n8n (>= 1.0)
- YouTube Data API Key（环境变量 `YOUTUBE_API_KEY`）
- `yt-dlp` 与 `ffmpeg`（用于下载音频与字幕写入）
- 归档存储（示例为 S3，环境变量 `ARCHIVE_BUCKET`）
- 翻译与转写服务凭证（示例为 OpenAI/DeepL）

## 使用方式

1. 在 n8n 中创建一个 Data Store，命名为 `youtube-creators`。
2. 向 Data Store 写入作者信息，例如：
   ```json
   { "channelId": "UCxxxx", "name": "作者A" }
   ```
3. 导入 `workflows/youtube-subtitle-publish.json`。
4. 在 `获取作者视频列表` 节点中配置 YouTube API Key。
5. 在 `语音转字幕` 节点中配置 OpenAI 凭证，或替换为自有 ASR 服务。
6. 在 `翻译字幕` 节点中选择 OpenAI 或 DeepL，并配置对应凭证。
7. 在 `归档处理后视频` 节点中配置 S3 或替换为其他存储服务。
8. 调用 `用户选择视频` webhook，传入要处理的视频与翻译参数。

### 用户选择视频请求示例

```
POST /webhook/youtube-video-selection
{
  "videoId": "dQw4w9WgXcQ",
  "sourceLang": "auto",
  "targetLang": "zh",
  "translator": "openai",
  "publishPlatform": "youtube",
  "storagePrefix": "processed"
}
```

### 注意事项

- 该工作流包含多个 Execute Command 节点，部署时请确保运行环境允许执行 `yt-dlp` 与 `ffmpeg`。
- `语音转字幕` 节点默认返回 SRT 文本，可根据需要替换为 VTT 等格式。
- `发布到目标平台` 节点使用占位实现，请按实际平台 API 进行替换或补充鉴权。
