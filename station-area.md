# 駅領域

## ボロノイ分割
平面上の各点から最も"距離"が近い駅がどれかという基準で平面全体を分割する方法、もしくはその分割における境界線の集合とここでは定義します.  `voronoi`で指定されたオブジェクトは各駅のボロノイ領域のポリライン（境界線）を`GeoJSON`として表します. 原則として`Polygon`型で表現されます.  
`GeoJSON`[フォーマットの詳細](/Seo-4d696b75/station_database/wiki/geojson)


### 平面への投影方法  
ボロノイ分割の計算に際して地球表面という曲面上の各点を平面へ投影してから分割を計算しています. 緯度経度で指定された各駅の座標(lat/lng)を次の変換でxy直交座標平面に写すと    
`x = lng, y = lat`  
  
**注意**  
投影された平面上での距離と実際の地表面上での距離は大小関係が保存されません.  高緯度では東西方向の距離が実際よりも過大評価されます.  しかし、駅メモでは緯度経度でユークリッド距離を計算して近い遠いの比較をする実装らしいので合わせておきます.  

## 駅の隣接定義
ボロノイ分割を計算する過程で得られるドロネー三角分割において、駅に対応する頂点で互いに結ばれた駅を隣接すると定義します. 

### 対象データ

`${dataset}: "main" | "extra"`  
各駅が`Object`として表現される  

|file|data| 
|:--|:-:|  
|`out/${dataset}/delaunay.json`|`root: Object[]`|  
|`out/${dataset}/data.json`|`root.stations: Object[]`| 

### 各駅の属性  

- [delaunay.json での型定義（詳細）](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/delaunay-%E9%A7%85%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E9%9A%A3%E6%8E%A5%E7%82%B9.md)
- [data.json での型定義（詳細）](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/data-properties-%E9%A7%85%E3%83%AA%E3%82%B9%E3%83%88-items.md)

**注意** 型`undefined`は値の欠損を表す（JSONではkey自体存在しない、CSVでは"NULL"）

|名前|型|値|  
|:-:|:-:|:--|  
|code|`int`|各駅に固有な値|  
|name|`string`|駅の名称|  
|lng|`float`|駅の所在経度|   
|lat|`float`|駅の所在緯度|   
|next|`int[]`|隣接点の駅コードのリスト|   
