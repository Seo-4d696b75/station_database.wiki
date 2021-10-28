# データの仕様
  
データファイルはすべてJSONもしくはCSV形式で記述されます.  

**欠損値の表現について**  
- JSON: `"key":null`もしくはマッピング無し
- CSV: 文字列`"NULL"`

## データセット

追加廃駅も含めすべてのデータは`main`ブランチで管理されています.   
出力されたデータセットは以下二種類が用意されています. 

- `main`：駅メモに実装されている駅・路線 [`./out/main/*`](https://github.com/Seo-4d696b75/station_database/tree/main/out/main)
- `extra`：`main`に追加の廃駅・廃路線を合わせたもの [`./out/extra/*`](https://github.com/Seo-4d696b75/station_database/tree/main/out/extra)

**注意**：`main`は`extra`の完全なサブセット（部分集合）です.  

## データ階層

`${dataset}: main | extra `

[`out/${dataset}`](https://github.com/Seo-4d696b75/station_database/tree/main/out/main)  
  ├─ [`line.json`](https://github.com/Seo-4d696b75/station_database/blob/main/out/main/line.json) [`line.csv`](https://github.com/Seo-4d696b75/station_database/blob/main/out/main/line.csv)：[路線一覧データ](#路線データの仕様)  
  ├─ [`station.json`](https://github.com/Seo-4d696b75/station_database/blob/main/out/main/station.json)  [`station.csv`](https://github.com/Seo-4d696b75/station_database/blob/main/out/main/station.csv)：[駅一覧データ](#駅データの仕様)  
  ├─ [`tree.json`](https://github.com/Seo-4d696b75/station_database/tree/blob/out/main/tree.json) ：座標から駅を探索する[Kd-tree構造のデータ](#Kd-tree-データの仕様)  
  ├─ [`line/*.json`](https://github.com/Seo-4d696b75/station_database/tree/main/out/mian/line)：[路線詳細データ](#路線データの仕様)  
  ├─ [`tree/*.json`](https://github.com/Seo-4d696b75/station_database/tree/main/out/main/tree)：[Kd-tree構造の分割データ](#Kd-tree-データの仕様)  
  └─ [`data.json`](https://github.com/Seo-4d696b75/station_database/blob/main/out/main/data.json) ：[すべてのデータを統合したもの](#data.json-の仕様)  


## data.json の仕様
全データを1ファイルにまとめたもの

`data.json`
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