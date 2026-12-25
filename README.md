# LibreTV 精选订阅

在支持 LibreTV 综合订阅的播放器中，添加以下地址并刷新订阅，即可同时获取点播和直播列表。

```text
https://raw.githubusercontent.com/ZJUCao/LibreTV-Sources/main/auto.json
```

已经使用这个地址的用户无需更改设置。综合订阅已引用直播清单，重复添加可能导致频道重复。

## 单独订阅

- [点播 JSON](https://raw.githubusercontent.com/ZJUCao/LibreTV-Sources/main/vod-best.json)
- [直播 M3U](https://raw.githubusercontent.com/ZJUCao/LibreTV-Sources/main/live-best.m3u)

## 如何查看检测结果

[最新检测统计](reports/health.json) 中，每组数字依次表示点播和直播数量。

| 字段 | 含义 |
| --- | --- |
| checked | 本轮检测数量 |
| valid | 本轮接口或清单有效的数量 |
| selected | 本次发布的精选数量 |

自动筛选时，通过一次即可入选，连续三次失败后暂停。手动保留和屏蔽也会影响结果，因此精选数量可能与本轮有效数量不同。

检测结果取决于检测时的网络环境。接口或清单有效不保证实际播放成功。请仅访问你有权使用的内容。
