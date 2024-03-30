# データの仕様
  
データファイルはすべてJSONもしくはCSV形式で記述されます.  

> [!NOTE] 
> 欠損値の表現について
>
> - JSON: `"key":null`もしくはマッピング無し（JavaScriptにおける`undefined`）
> - CSV: 文字列`"NULL"`

## データセット

追加廃駅も含めすべてのデータは`main`ブランチで管理されています.   
出力されたデータセットは以下二種類が用意されています. 

- `main`：駅メモに実装されている駅・路線 [`/out/main/*`](https://github.com/Seo-4d696b75/station_database/tree/main/out/main)
- `extra`：`main`に追加の廃駅・廃路線を合わせたもの [`/out/extra/*`](https://github.com/Seo-4d696b75/station_database/tree/main/out/extra)

> [!IMPORTANT]
>
> `main`は`extra`の完全なサブセット（部分集合）です.  

## データファイル一覧

- JSONファイルの場合はフォーマットを厳格に定めたJSONスキーマとそのドキュメントが用意されています.
- 各形式のファイルをひとつに圧縮したファイルも提供しています
  - `out/${dataset}/json.zip`： JSON形式
  - `out/${dataset}/csv.zip`： CSV形式
  - zipファイルに含まれるデータは表の通りです



`${dataset}: "main" | "extra" `

|file|data|JSON Schema|json.zip|csv.zip|      
|:--|:--|:--|:---:|:---:|    
|`out/${dataset}/line.json`|[路線一覧データ](/Seo-4d696b75/station_database/wiki/lines)|[line.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/line.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/line.md)]|⭕| |  
|`out/${dataset}/line.csv`| JSONと同内容 |-| |⭕|    
|`out/${dataset}/station.json`|[駅一覧データ](/Seo-4d696b75/station_database/wiki/stations)|[station.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/station.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/station.md)]|⭕| |    
|`out/${dataset}/station.csv`| JSONと同内容 |-| |⭕|    
|`out/${dataset}/register.csv`|路線に登録された駅を定義|-| |⭕|    
|`out/${dataset}/tree.json`|近傍駅を高速に探索する[Kd-tree構造のデータ](/Seo-4d696b75/station_database/wiki/kdtree)|[tree.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/tree.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/tree.md)]|⭕| |    
|`out/${dataset}/delaunay.json`|[ドロネー分割の隣接点定義](/Seo-4d696b75/station_database/wiki/station-area#%E9%A7%85%E3%81%AE%E9%9A%A3%E6%8E%A5%E5%AE%9A%E7%BE%A9)|[delaunay.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/delaunay.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/delaunay.md)]| | |    
|`out/${dataset}/line/*.json`|[路線詳細データ](/Seo-4d696b75/station_database/wiki/lines)|[line_detail.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/line_detail.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/line_detail.md)]|⭕| |  
|`out/${dataset}/polyline/*.json`|[路線のポリライン](/Seo-4d696b75/station_database/wiki/geojson)|[polyline.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/polyline.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/polyline.md)]|⭕||  
|`out/${dataset}/tree/*.json`|[Kd-tree構造の分割データ](/Seo-4d696b75/station_database/wiki/kdtree)|[tree_segment.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/tree_segment.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/tree_segment.md)]|||  

## バージョンファイル

データセットのバージョンを定義したファイルです

- mainデータセット： `latest_info.json`
- extraデータセット： `latest_info.extra.json`

| key | 型 | 説明 |  
|:---:|:--:|:---|    
|version| number | データセットのバージョン. <br>データセットが最後に更新された日付に対して`yyyyMMdd`のフォーマットで、[Releaseのバージョンに対応しています](https://github.com/Seo-4d696b75/station_database/releases) |  
|size| number | `out/*/json.zip`のデータサイズ（byte単位）. 大体のデータセット全体の大きさを表します. |  


サンプル
```json
{
  "version": 20240329,
  "size": 5658671
}
```