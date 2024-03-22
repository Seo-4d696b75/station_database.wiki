# 図形データの表現方法

各駅のボロノイ分割範囲や路線のポリラインなどの図形は`GeoJSON`で表現します。  

- [GeoJSON - The GeoJSON Specification](https://geojson.org/)  
- [GeoJSON - Docs](https://geojson.org/geojson-spec.html)

## 各駅のボロノイ範囲
原則として以下のような`"type":"Polygon"`の`geometry`をもつ`Feature`として表現する。
なお、このポリゴン図形は内側に入れ子の形状（multiple rings）は持たないため、`coordinates`は大きさ１の配列となる。

緯度・軽度の値は次のような矩形範囲の内側（境界線上含む）

- 112 <= 緯度 <= 160
- 20 <= 緯度 <= 60

```json:voronoi.json
{
  "type": "Feature",
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
        [
          130.333566,
          31.830809
        ],
        [
          130.336683,
          31.837318
        ],
        [
          130.389373,
          31.892926
        ],
        [
          130.395632,
          31.88006
        ],
        [
          130.385515,
          31.846497
        ],
        [
          130.347784,
          31.802838
        ],
        [
          130.333566,
          31.830809
        ]
      ]
    ]
  },
  "properties": {}
}
```

> [!WARNING]
>
> 一部の駅ではボロノイ分割範囲が閉じていない（全体の分割範囲の端に位置する）ため、`LineString`で表現されます

## 路線ポリライン

実際の配線や線路1本1本を再現したものではなく、線路が敷かれている様子を大まかに表現したものです. ただし、上下線で経路が大幅に異なる・支線を有するなどの場合は別々のポリラインとして表現するため、路線全体では1本ではなく複数のポリラインから成るグラフ構造を持ちます. `GeoJSON`ではグラフの各辺を`LineString`として表現し、その集合として全体の路線は`FeatureCollection`となります.

```json:polyline/*.json
{
  "type":"FeatureCollection",
  "features":[
    {
      "type":"Feature",
      "geometry":{
        "type":"LineString",
        "coordinates":[[140.99419,43.19616],[140.99317,43.19808],[140.99291,43.19868],"..中略..",[140.37508,42.51245]]
      },
      "properties":{
        "start":"小樽",
        "end":"長万部"
      }
    }
  ],
  "properties":{
    "name":"JR函館本線(長万部～小樽)",
    "north":43.21936,
    "south":42.51245,
    "east":140.99419,
    "west":140.30149
  }
}
```
**各プロパティの値**  

|type|key|value|   
|:-:|:-:|:--|  
|FeatureCollection|name|路線名|  
||north,south,east,west|ポリライン全体の矩形バウンディングボックス|  
|Feature|start|辺の始点タグ|    
||end|辺の終点タグ|  

> [!NOTE]
>
> `LineString`の各辺の端点にはタグが設定され、同じタグの端点で他の辺に接続しています（グラフの頂点に相当）

> [!TIP]
> 
> GitHubのWebページ上でGeoJSONをプレビューできます  
> （例） JR函館本線(函館～長万部) `/out/main/polyline/11101.json`  
> ![image](https://github.com/Seo-4d696b75/station_database/assets/25225028/ddac50e8-8d5f-4330-a97b-790a7e956e07)
