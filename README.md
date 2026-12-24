# 快手视频搜索 API 与时长分布 · Kuaishou video search API and duration analysis

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=readme_zh&capability=kuaishou.videos.search) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=readme_en&capability=kuaishou.videos.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=readme_en)

Group video lengths into three duration bands. 统计短视频时长分布，按 60 秒和 300 秒划分。时长只在部分响应中出现，图集与未知时长单列。

[中文接口说明](https://onefeedapi.com/zh/apis/kuaishou/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api) · [API reference](https://onefeedapi.com/apis/kuaishou/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api)

## 本地运行 · Offline demo

Python 3.9+ · No key or installation required. All demo records are synthetic.

```sh
python3 report.py
python3 -m unittest
```

<details><summary>示例输出 · Sample output</summary>

```json
{
  "source": "demo",
  "items_received": 4,
  "report": [
    {
      "duration": "under_60s",
      "items": 1
    },
    {
      "duration": "60_to_300s",
      "items": 2
    },
    {
      "duration": "over_300s",
      "items": 1
    }
  ],
  "has_more": false,
  "billing": null
}
```
</details>

Use `python3 report.py --input private/page.json` to analyze a saved OneFeedAPI page locally. Keep customer data outside version control. Missing values remain unknown.

## 实时查询 · One paid page

`GET /v1/kuaishou/videos/search` · `kuaishou.videos.search`

```json
{
  "query": "乡村美食"
}
```

Install the [Python SDK](https://github.com/onefeedapi/onefeedapi-python) and set ONEFEED_API_KEY in your local secret manager. Check [current pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api) first. Replace the example input with a public search term.

```sh
python3 -m pip install onefeedapi==0.1.0
python3 report.py --live "乡村美食" --max-price 0.02
```

仅显式使用 `--live` 才发起查询。每次运行只取一页，不会自动翻页或重试。上限单位为美元。失败请求不扣费，成功返回空列表可能计费，请核对回执。单页样本不能代表全平台。

Each live run creates a new request. Successful empty pages may use credits. Failed requests are free. Check the receipt before running again. Never share credentials or raw customer records in issues.

**[快手短视频时长分组](https://onefeedapi.com/zh/apis/kuaishou/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=field_note)**

先核对样本中时长未知和图集的条数，再统计短视频占比。时长缺失的作品不应计入 60 秒以内。

Report unknown durations next to the distribution so the denominator is clear.
