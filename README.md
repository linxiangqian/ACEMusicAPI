# ACE Music API

Create songs from a short description or your own lyrics through Ace Data Cloud.

[API documentation](https://suno4.cn/#/?i=8NCBS8_WXFF) · [Models and pricing](https://suno4.cn/#/?i=8NCBS8_WXFF) · [中文文档](https://suno4.cn/#/?i=8NCBS8_WXFF)

## Get an API key

1. Open [Applications](https://suno4.cn/#/?i=8NCBS8_WXFF) and sign in or register.
2. Find **General Application** and click the copy button marked **1**. If needed, select **Initialize General Application** first.

## Quickstart

### Submit a request

```bash

API_URI : /_open/suno/music/generate

{
	"expectAiModel": "ace",
	 "mvVersion": "acemusic-v1.1",

	"inputType": "10",
	"makeInstrumental": false,
	"gptDescriptionPrompt": "疯狂星期四",
	"callbackUrl": ""
}
```

### Submission response JSON

The following JSON examples illustrate the documented fields. IDs, timestamps and output URLs are placeholders. Use the values returned by your own request.

```json
{
	"code": 200,
	"msg": "您已成功提交创作任务，目前剩余并发任务数为9",
	"data": {
		"taskBatchId": "1067069768483733505",
		"items": [
			{
				"id": "1860190112013385729",
				"inputType": "10",
				"gptDescriptionPrompt": "写一首关于兄弟情义的歌",
				"progress": 0,
				"status": 0,
				"progressMsg": "排队中..."
			},
			{
				"id": "1860190112013385730",
				"inputType": "10",
				"gptDescriptionPrompt": "写一首关于兄弟情义的歌",
				"progress": 0,
				"status": 0,
				"progressMsg": "排队中..."
			}
		]
	}
}
```

Save `taskBatchId` and query that same task.

### Query the task

```bash
api_uri : /_open/suno/music/getState?taskBatchId=1329823962314317824 
```

### Processing response JSON

```json
{
	"code": 200,
	"msg": "操作成功",
	"data": {
		"taskBatchId": "1329823962314317824",
		"taskStatus": "finished",
		"items": [
			{
				"createTime": "2026-11-18T14:45:40.000+08:00",
				"id": "2122944306422489090",
				"inputType": "20",
				"makeInstrumental": false,
				"prompt": "[intro]\n一曲相思泪\n生死两茫茫\n情断山河在\n四海皆无你\n\n[verse]\n在梦中哼唱她曾经最爱的歌谣\n我们的悲伤无处可逃\n那被荒苔覆盖着城外那座拱桥\n你的路途归期遥遥\n相逢已醉抵不过今夜细雨毛毛\n积水埋没泥土痛丝毫\n黑色的飞鸟它掠过了江海滔滔\n这残星在闪烁 严日情天先色\n我把箫在云深摄 哪怕苍生已破\n一曲苍生的情歌 没有要传去说\n乌云避月去复夺 烙印在沿岸壑\n梅花落在了枕头 问这世何缘由\n镜远的人还在愁 藏在井的温柔\n折尽梅花春又署 咳血身迷意赴\n寂灭无缺无人度 江海不渡\n我来渡\n\n[interlude]\n命运不渡你\n天地不渡你\n江海不渡你\n我渡\n\n[verse]\n在梦中哼着他曾经最爱的歌谣\n我们的悲伤无处可逃\n那被花海覆盖着城外那座公桥\n你的路出归期遥遥\n相逢已坠底 不过近的细雨毛毛\n击碎埋没你抚痛丝毫\n黑色的飞鸟它掠过了江海潮潮\n我为你渡过了煎熬",
				"gptDescriptionPrompt": "https://file.dzwlai.com/temp/2026/11/17/20261117232202A650.mp3?v=1.3",
				"title": "江海不渡你（cover）",
				"tags": "A mid-tempo Chinese hip-hop and Mandopop fusion featuring traditional Guofeng elements. The instrumentation blends pensive acoustic piano, delicate guzheng plucks, and expressive dizi bamboo flute over a modern trap beat with tight snares, skittering hi-hats, and deep 808 bass. The male vocal transitions seamlessly from smooth, melancholic melodic singing in the choruses to rapid, articulate rhythmic rap verses, punctuated by emotive spoken-word intros and interludes.",
				"duration": 154.34,
				"progress": 100,
				"waitNum": 0,
				"coverClipId": "so_099b43fc270c4cbca422a143",
				"status": 30,
				"progressMsg": "Production completed",
				"cld2AudioUrl": "https://xxxxx.mp3",
				"cld2ImageUrl": "https://xxxxx.jpg?v=1794984349832",
				"clipId": "so_70bb13fa6bec48609b7028c5"
			},
			{
				"createTime": "2026-11-18T14:45:40.000+08:00",
				"id": "2122944306422489091",
				"inputType": "20",
				"makeInstrumental": false,
				"prompt": "[intro]\n一曲相思泪\n生死两茫茫\n情断山河在\n四海皆无你\n\n[verse]\n在梦中哼唱她曾经最爱的歌谣\n我们的悲伤无处可逃\n那被荒苔覆盖着城外那座拱桥\n你的路途归期遥遥\n相逢已醉抵不过今夜细雨毛毛\n积水埋没泥土痛丝毫\n黑色的飞鸟它掠过了江海滔滔\n这残星在闪烁 严日情天先色\n我把箫在云深摄 哪怕苍生已破\n一曲苍生的情歌 没有要传去说\n乌云避月去复夺 烙印在沿岸壑\n梅花落在了枕头 问这世何缘由\n镜远的人还在愁 藏在井的温柔\n折尽梅花春又署 咳血身迷意赴\n寂灭无缺无人度 江海不渡\n我来渡\n\n[interlude]\n命运不渡你\n天地不渡你\n江海不渡你\n我渡\n\n[verse]\n在梦中哼着他曾经最爱的歌谣\n我们的悲伤无处可逃\n那被花海覆盖着城外那座公桥\n你的路出归期遥遥\n相逢已坠底 不过近的细雨毛毛\n击碎埋没你抚痛丝毫\n黑色的飞鸟它掠过了江海潮潮\n我为你渡过了煎熬",
				"gptDescriptionPrompt": "https://file.dzwlai.com/temp/2026/11/17/20261117232202A650.mp3?v=1.3",
				"title": "江海不渡你（cover）",
				"tags": "A mid-tempo Chinese hip-hop and Mandopop fusion featuring traditional Guofeng elements. The instrumentation blends pensive acoustic piano, delicate guzheng plucks, and expressive dizi bamboo flute over a modern trap beat with tight snares, skittering hi-hats, and deep 808 bass. The male vocal transitions seamlessly from smooth, melancholic melodic singing in the choruses to rapid, articulate rhythmic rap verses, punctuated by emotive spoken-word intros and interludes.",
				"duration": 154.34,
				"progress": 100,
				"waitNum": 0,
				"coverClipId": "so_099b43fc270c4cbca422a143",
				"status": 30,
				"progressMsg": "Production completed",
				"cld2AudioUrl": "https://xxxxxxx.mp3",
				"cld2ImageUrl": "https://xxxxx.jpg?v=1794984349824",
				"clipId": "so_ffed298bca6b4a23b7e0e512"
			}
		]
	}
}
```

Query again after a few seconds while processing continues.


## API reference

- [`/acemusic/audios`](https://suno4.cn/#/?i=8NCBS8_WXFF)
- [`/acemusic/lyrics`](https://suno4.cn/#/?i=8NCBS8_WXFF)
- [`/acemusic/tasks`](https://suno4.cn/#/?i=8NCBS8_WXFF)
