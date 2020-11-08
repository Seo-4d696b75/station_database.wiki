# データの仕様
  
データファイルはすべてJSON形式で記述される。欠損値は`"key":null`もしくはマッピング無しとする。

## データセット
以下の各ブランチで管理・保管する。

- `master`：駅メモに実装されている駅・路線
- `extra`：`master`に追加の廃駅・廃路線を合わせたもの（予定）

**注意**：`master`は`extra`のサブセットとして扱う予定

## データ階層

[out](https://github.com/Seo-4d696b75/station_database/blob/master/out/)  
  ├─ [line.json](https://github.com/Seo-4d696b75/station_database/blob/master/out/line.json)：[路線一覧データ](#路線データの仕様)  
  ├─ [station.json](https://github.com/Seo-4d696b75/station_database/blob/master/out/station.json)：[駅一覧データ](#駅データの仕様)  
  ├─ [tree.json](https://github.com/Seo-4d696b75/station_database/blob/master/out/tree.json) ：座標から駅を探索する[Kd-tree構造のデータ](#Kd-tree-データの仕様)  
  ├─ [line](https://github.com/Seo-4d696b75/station_database/blob/master/out/line/)/\*.json：[路線詳細データ](#路線データの仕様)  
  ├─ [tree](https://github.com/Seo-4d696b75/station_database/blob/master/out/tree/)/\*.json：[Kd-tree構造の分割データ](#Kd-tree-データの仕様)  
  └─ [data.json](https://github.com/Seo-4d696b75/station_database/blob/master/out/data.json) ：[すべてのデータを統合したもの](#out/data.json-の仕様)  


## out/data.json の仕様
全データを1ファイルにまとめたもの

`out/data.json`
```
{
  "stations":[
    駅データのリスト
  ],
  "lines":[
    路線データのリスト
  ],
  "tree_segments":[
    Kd-treeの部分木のリスト
  ]
}
```