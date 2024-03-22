# 駅領域

## ボロノイ分割
平面上の各点から最も"距離"が近い駅がどれかという基準で平面全体を分割する方法、もしくはその分割における境界線の集合とここでは定義します.  `voronoi`で指定されたオブジェクトは各駅のボロノイ領域のポリライン（境界線）を`GeoJSON`として表します. 原則として`Polygon`型で表現されます.  
[GeoJSON　フォーマットの詳細](/Seo-4d696b75/station_database/wiki/geojson)


### 平面への投影方法  
ボロノイ分割の計算に際して地球表面という曲面上の各点を平面へ投影してから分割を計算しています. 緯度経度で指定された各駅の座標(lat/lng)を次の変換でxy直交座標平面に写すと    
`x = lng, y = lat`  
  
> [!WARNING] 
> 投影された平面上での距離と実際の地表面上での距離は大小関係が保存されません.  高緯度では東西方向の距離が実際よりも過大評価されます.  
> ただし駅メモでは緯度経度でユークリッド距離を計算して近い遠いの比較をする実装らしいので合わせておきます.  

## 駅の隣接定義
ボロノイ分割を計算する過程で得られるドロネー三角分割において、駅に対応する頂点で互いに結ばれた駅を隣接すると定義します. 

### 対象データ

`${dataset}: "main" | "extra"`  

|file|data|JSON Schema|   
|:--|:-:|:--|    
|`out/${dataset}/delaunay.json`|隣接情報を含む駅のリスト|[delaunay.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/delaunay.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/delaunay.md)]|    

### 各駅の属性  

|名前|型|値|  
|:-:|:-:|:--|  
|code|`int`|各駅に固有な値|  
|name|`string`|駅の名称|  
|lng|`float`|駅の所在経度|   
|lat|`float`|駅の所在緯度|   
|next|`int[]`|隣接点の駅コードのリスト|   
