# Kd-tree データの仕様

## Kd-tree
現在地の緯度経度に対し近傍の駅を高速に探索できるデータ構造。ここで言う駅の近い遠いは[緯度経度で模式的に計算したユークリッド距離](/Seo-4d696b75/station_database/wiki/stations#平面への投影方法)であり実際の距離とは異なるので注意。

**データ構造**  
木構造であり各頂点（Node）から成る  

```javascript:tree_node.js
//Node
{
  station: この頂点が表す駅
  depth: 頂点の深さ（根を0とする）
  left: 左側の子頂点
  right: 右側の子頂点
};
```

**データの検索**  
根（root）に対応する頂点から始め`node.depth`によって緯度・経度を比較しながら探索を進める。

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
駅コード`root`が指す駅がこのKd-treeの根である。根も含めすべての頂点（駅）が配列`node_list`に定義される。 
各頂点にある`left,right`が子の頂点の`code`になる。
  
`tree-structure`
```
      (root)station1
       /        \
station2        station3
                /
          station4
``` 
  
`out/tree.json`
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

一方で、`out/tree/*.json, out/data.json`ではデータ節約を目的にKd-treeをいくつかの部分木`segment`に分割して表現している。各`segment`には一意な識別子`name`が与えられ、根に該当する`segment`は`"name":"root"`である。下の例のように、頂点オブジェクトに`segment`が定義されている場合は、その`name`で指定される別の部分木が下に続くことを示す。  
  

`tree-structure`
```
      station1
       /    \
station2    station3
            /      \
      station4    station5
``` 
  
`out/tree/segment_name1.json`
```json
{
  "name":"segment_name1",
  "root":10001,
  "node_list":[
    {"code":10001,"name":"station1","left":10002,"right":10003},
    {"code":10002,"name":"station2"},
    {"code":10003,"segment":"segment_name2"}
  ]
}
```

`out/tree/segment_name2.json`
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
各部分木がJSONObjectとして表現される  
|file|data|  
|:--|:--|  
|`out/tree.json`|ルートオブジェクト|  
|`out/data.json`|配列"tree_segments"の各要素|    
|`out/tree/${segment_name}.json`|ルートオブジェクト|  

### 各頂点の属性  
"node_list"配列の各要素のデータ詳細  
**注意** "segment"が定義されている場合は"code"以外の属性は未定義
|名前|型|値|欠損|備考|tree.json|tree/\*.json|data.json|  
|:--|:--|:--|:-:|:--|:-:|:-:|:-:|  
|code|整数|駅コード|なし||〇|〇|〇|  
|name|文字列|駅名称|なし||〇|〇|×|  
|lat|浮動小数|駅の緯度|なし||〇|〇|〇|  
|lng|浮動小数|駅の経度|なし||〇|〇|〇|  
|left|整数|左側の子頂点の駅コード|あり|子が存在しない場合は欠損|〇|〇|〇|  
|right|整数|右側の子頂点の駅コード|あり|子が存在しない場合は欠損|〇|〇|〇|  
|segment|文字列|この頂点下に続く`segment`の`name`|あり|tree.jsonは部分木に分割されていない|×|〇|〇|  

