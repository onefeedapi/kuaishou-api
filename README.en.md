# Kuaishou video search API and duration analysis

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

For a tutorial brief, count videos in each duration band. Two of the four examples run between 60 and 300 seconds. Use the same ordering when comparing two queries.

## Try the example and check the result

Run from the repository root.
```sh
python3 report.py
```
First record from the [input fixture](sample.json).
```json
{
  "id": "30",
  "ext": {
    "duration": 30
  }
}
```
Computed report excerpt
```json
{
  "duration": "under_60s",
  "items": 1
}
```

## Endpoint reference

- [Kuaishou video search](https://onefeedapi.com/apis/kuaishou/videos/search/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=guide_en&capability=kuaishou.videos.search) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=kuaishou-api&utm_content=guide_en)
