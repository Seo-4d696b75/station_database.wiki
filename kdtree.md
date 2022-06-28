# Kd-tree データの仕様

## Kd-tree
現在地の緯度経度に対し近傍の駅を高速に探索できるデータ構造。ここでのKd-treeは緯度経度を直交座標系にそのまま置き換えて矩形範囲で構築している点に注意。[緯度経度から計算したユークリッド距離](/Seo-4d696b75/station_database/wiki/stations#平面への投影方法)は実際の距離とは異なるので注意。

**データ構造**  
木構造であり各頂点（Node）から成る  

```javascript:tree_node.js
//Node
{
  station: この頂点が表す駅
  depth: 頂点の深さ（ルートを0とする）
  left: 左側の子頂点
  right: 右側の子頂点
};
```

**データの検索**  
ルート（root）に対応する頂点から始め`node.depth`によって緯度・経度を比較しながら探索を進める。

```javascript:search.js
/**
 * @param lat {number} 現在地の緯度
 * @param lng {number} 現在地の経度
 * @param node {any} 現在探索中の頂点
 */
function search(lat, lng, node) {
    // 中略
    if ( node.depth % 2 == 0 ){
        search(lat, lng, lng < node.lng ? node.left : node.right)
    } else {
        search(lat, lng, lat < node.lat ? node.left : node.right)
    }
}
```

## データ表現
駅コード`root`が指す駅がこのKd-treeのルートである。ルートも含めすべての頂点（駅）が配列`node_list`に定義される。 
各頂点にある`left,right`が子の頂点の`code`になる。
  
`tree-structure`
```
      (root)station1
       /        \
station2        station3
                /
          station4
``` 
  
`out/${dataset}/tree.json`
```json
{
  "root":10001,
  "node_list":[
    {"code":10001,"name":"station1","left":10002,"right":10003},
    {"code":10002,"name":"station2"},
    {"code":10003,"name":"station3","left":10004},
    {"code":10004,"name":"station4"}
  ]
}
```

一方で、`out/${dataset}/tree/*.json, out/${dataset}/data.json`ではデータ節約を目的にKd-treeをいくつかの部分木`segment`に分割して表現している。各`segment`には一意な識別子`name`が与えられ、ルートに該当する`segment`は`"name":"root"`である。下の例のように、頂点オブジェクトに`segment`が定義されている場合は、その`name`で指定される別の部分木が下に続くことを示す。  
  

`tree-structure`
```
      station1
       /    \
station2    station3
            /      \
      station4    station5
``` 
  
`out/${dataset}/tree/segment_name1.json`
```json
{
  "name":"segment_name1",
  "root":10001,
  "node_list":[
    {"code":10001,"name":"station1","left":10002,"right":10003},
    {"code":10002,"name":"station2"},
    {"code":10003,"name":"station3","left":10004,"right":10005,"segment":"segment_name2"}
  ]
}
```

`out/${dataset}/tree/segment_name2.json`
```json
{
  "name":"segment_name2",
  "root":10003,
  "node_list":[
    {"code":10003,"name":"station3","left":10004,"right":10005},
    {"code":10004,"name":"station4"},
    {"code":10005,"name":"station5"}
  ]
}
```

## データ仕様

### 対象データ
各部分木（もしくは全体の木構造）が`Object`として表現される  
|file|data|備考|  
|:--|:--|:--|  
|`out/${dataset}/tree.json`|`root: Object`|全駅の木構造|  
|`out/${dataset}/data.json`|`root.tree_segments: Object[]`|部分木の配列|    
|`out/${dataset}/tree/${segment_name}.json`|`root: Object`|部分木|  

### 探索木（全体）のデータ構造  
- [tree.json での型定義（詳細)](Seo-4d696b75/station_database/blob/feature/json-schema/docs/tree.md)


### 部分木のデータ構造

- [tree/\*.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/tree_segment.md)
- [data.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/data-properties-%E6%8E%A2%E7%B4%A2%E9%83%A8%E5%88%86%E6%9C%A8%E3%83%AA%E3%82%B9%E3%83%88-items.md)
 
|名前|型|値|  
|:--|:--|:--|  
|name|`string`|全体木構造の場合は`"root"`|  
|root|`int`|この部分木の根の`code`|  
|node_list|`Object[]`|頂点のリスト|  

### 各頂点の属性  

- [tree.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/tree-properties-%E9%A0%82%E7%82%B9%E3%83%AA%E3%82%B9%E3%83%88-%E6%8E%A2%E7%B4%A2%E6%9C%A8%E3%81%AE%E9%A0%82%E7%82%B9.md)
- [tree/\*.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/tree_segment-properties-%E9%A0%82%E7%82%B9%E3%83%AA%E3%82%B9%E3%83%88-%E6%8E%A2%E7%B4%A2%E9%83%A8%E5%88%86%E6%9C%A8%E3%81%AE%E9%A0%82%E7%82%B9.md)
- [data.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/data-properties-%E6%8E%A2%E7%B4%A2%E9%83%A8%E5%88%86%E6%9C%A8%E3%83%AA%E3%82%B9%E3%83%88-items-properties-node_list-items.md)
 
**注意** JSON形式において`undefined`型の場合はkey自体存在しない
|名前|型|値|備考|  
|:--|:--|:--|:--|  
|code|`int`|駅コード|  
|name|`string`|駅名称|  
|lat|`float`|駅の緯度|  
|lng|`float`|駅の経度|  
|left|`int\|undefined`|左側の子頂点の駅コード|子が存在しない場合はundefined|  
|right|`int\|undefined`|右側の子頂点の駅コード|子が存在しない場合はundefined|  
|segment|`string\|undefined`|この頂点下に続く`segment`の`name`|tree.jsonは部分木に分割されていない|  

