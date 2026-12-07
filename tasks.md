# ACE Music 任务与历史 API

通过 `GET /_open/suno/music/getState` 查询歌曲、参考上传和歌词任务。查询免费，余额为零仍可读取自己的结果。客户端不能通过传入其他用户 ID 访问他人作品。

## 单个任务

```bash
api_uri : /_open/suno/music/getState?taskBatchId=1329823962314317824 
```

`id` 使用生成、参考上传、翻唱、融合或歌词生成返回的平台 `taskBatchId`。查询返回任务记录，包含状态、公开创作参数、时间信息与 `response`；最终歌曲结果位于 `response.data`。HTTP 成功仅表示查询成功，须检查任务和每首歌曲的状态。
