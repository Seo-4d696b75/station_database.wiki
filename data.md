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

## データファイル一覧

**各データの厳密な型定義はJSON Schemaを参照してください**

`${dataset}: "main" | "extra" `

|file|data|JSON Schema|    
|:--|:--|:--|  
|`out/${dataset}/line.json`|[路線一覧データ](/Seo-4d696b75/station_database/wiki/lines)|[line.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/line.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/line.md)]|  
|`out/${dataset}/line.csv`||-|    
|`out/${dataset}/station.json`|[駅一覧データ](/Seo-4d696b75/station_database/wiki/stations)|[station.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/station.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/station.md)]|    
|`out/${dataset}/station.csv`||-|    
|`out/${dataset}/register.csv`|路線に登録された駅を定義|-|    
|`out/${dataset}/tree.json`|座標から駅を探索する[Kd-tree構造のデータ](/Seo-4d696b75/station_database/wiki/kdtree)|[tree.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/tree.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/tree.md)]|    
|`out/${dataset}/delaunay.json`|[ドロネー分割の隣接点定義](/Seo-4d696b75/station_database/wiki/station-area#%E9%A7%85%E3%81%AE%E9%9A%A3%E6%8E%A5%E5%AE%9A%E7%BE%A9)|[delaunay.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/delaunay.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/delaunay.md)]|    
|`out/${dataset}/line/*.json`|[路線詳細データ](/Seo-4d696b75/station_database/wiki/lines)|[line_detail.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/line_detail.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/line_detail.md)]|  
|`out/${dataset}/tree/*.json`|[Kd-tree構造の分割データ](/Seo-4d696b75/station_database/wiki/kdtree)|[tree_segment.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/tree_segment.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/tree_segment.md)]|  
|`out/${dataset}/data.json`|[すべてのデータを統合したもの](#data.json-の仕様)|[data.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/data.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/data.md)]|  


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