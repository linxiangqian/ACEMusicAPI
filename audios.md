# ACE Music 歌曲与参考音频 API

通过 `POST /suno/music/generate` 从灵感或自定义歌词创作歌曲、导入参考音频、翻唱已有作品，或融合两首参考。歌曲创作、翻唱和融合各以两首候选为一组；音频上传导入一首参考。两类操作分别计费。

## 灵感模式

`action` 默认为 `generate`。可选模型为 `acemusic-v1.1`（默认）和 `acemusic-v1`。

```bash
curl --request POST \
  --url https://xxxx/_open/suno/music/generate \
  --header 'x-token: xxxx' \
  --data '{
	"expectAiModel": "ace",
	 "mvVersion": "acemusic-v1.1",

	"inputType": "10",
	"makeInstrumental": false,
	"gptDescriptionPrompt": "疯狂星期四",
	"callbackUrl": ""
}'
```
