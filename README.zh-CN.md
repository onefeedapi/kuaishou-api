# 快手视频搜索 API 与时长分布

[English](README.en.md) · [OneFeedAPI](README.md)

想知道同类教程通常有多长？示例把一页视频按时长分组，4 条里有 2 条落在 60 至 300 秒。比较两个关键词时，要保持排序方式相同。

## 示例与结果核对

在仓库根目录运行。
```sh
python3 report.py
```
以下是 [样例输入](sample.json) 中的第一条记录。
```json
{
  "id": "30",
  "ext": {
    "duration": 30
  }
}
```
脚本计算结果节选
```json
{
  "duration": "under_60s",
  "items": 1
}
```

## 相关接口与参数

- [快手视频搜索](https://onefeedapi.com/zh/apis/kuaishou/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=guide_zh&capability=kuaishou.videos.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=guide_zh)
