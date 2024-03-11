# Kd-tree データの仕様

## Kd-tree
現在地の緯度経度に対し近傍の駅を高速に探索できるデータ構造です。ここでの距離の近い・遠いは緯度経度を直交座標系にそのまま置き換えてユークリッド距離で計算しています（駅メモの内部実装に準ずる）。

<!-- 工学界隈では緯度経度でユークリッド距離を計算するのは結構有名なNG例だと思うけど....あの会社の開発陣大丈夫か？ -->


> [!Warning]
>
> 駅座標の緯度・経度から擬似的に計算したユークリッド距離は実際の距離とは異なります！
> 特に高緯度では東西方向の距離が実際の距離よりも大きく評価されます。

（例）東海道線から大門チェックインできない問題

- 赤： 擬似的なユークリッド距離で計算したチェックイン範囲（駅メモ）
- 青： 実際の距離で計算したチェックイン範囲

![image](https://github.com/Seo-4d696b75/station_database/assets/25225028/28e96866-eb03-4e9c-9d3d-09fed5d5ca22)


## データ構造

Kd-treeは木構造であり各頂点（Node）から構成されます。

`node.ts`
```ts
// ここでは頂点がひとつの駅（緯度・経度）に対応しています
interface Node {
  station: string // この頂点が表す駅
  depth: number // 頂点の深さ（ルートを0とする）
  lat: number // 緯度（10進小数・オイラー角）
  lng: number // 経度（10進小数・オイラー角）
  left?: Node // 左側の子頂点
  right?: Node // 右側の子頂点
}
```

このデータセットでは深さ`depth`に応じて以下の条件を満たすような平衡二分探索木です

- 偶数： left以下すべて子頂点（駅）の経度 < 自身の経度 < right以下すべての子頂点（駅）の経度
- 奇数： left以下すべて子頂点（駅）の緯度 < 自身の緯度 < right以下すべての子頂点（駅）の緯度

## Kd-treeによる最近傍探索

ルート頂点（root）から探索を始め深さ`depth`によって緯度・経度を比較しながら探索を進めます。二分探索法の一種であり、平衡木なら駅の総数Nに対して時間計算量 O(N) で探索できることが知られています。（10000程度の駅数なら距離の計算・比較が13~20回程度で済みます）

以下は再帰呼び出しによる実装例

`search.ts`
```ts
// 探索結果
interface Result {
  nearest: Node
  dist: number
}

/**
 * @param lat 現在地の緯度
 * @param lng 現在地の経度
 * @param node 現在探索中の頂点（探索木の末端まで到達した場合はundefined）
 * @param state 探索途中の結果　（rootの呼び出し時のみundefined）
 */
function search(lat: number, lng: number, node: Node | undefined, state?: Result | undefined): Result {
  // 探索の終了条件
  if (!node) {
    return state
  }  

  // 駅との距離を計算
  const dist = Math.sqrt(Math.pow(lat - node.lat, 2) + Math.pow(lng - node.lng, 2))

  // 現在までに見つかった最近傍駅より近い場合は結果を更新する
  let nearest: Result = !state || dist < state.dist
    ? { node: node, dist: dist }
    : state
    
  // 深さに応じて探索を進める方向の軸を決める
  // 偶数：経度方向
  // 奇数：緯度方向
  const value = node.depth % 2 === 0 ? lng : lat
  const th = node.depth % 2 === 0 ? node.lng : node.lat

  // 探索対象の座標値valueに対して、left以下の駅の座表値 < value < right以下の駅の座標値が保証されている（Kd-treeの定義）

  // より近い駅がありそうな方へ最初に探索を進める
  nearest = search(lat, lng, value < th ? node.left : node.right, nearest)

  // 反対側にある任意の駅と対象座標の距離は |value - th| より大きいはず
  // もし最初に進めた探索で見つかった最近傍駅との距離がより小さいならば、反対側の探索は不要となる
  if (Math.abs(value - th) >= nearest.dist) {
    return nearest
  }

  // 必要な場合のみ反対側へも探索を進める
  return search(lat, lng, value < th ? node.right : node.left, nearest)
}

// 探索の呼び出し
const root: Node = your_kd_tree
const result = search(lat, lng, root)
```

## JSON形式による木構造の表現

駅コード`root`が指す駅がこの木構造のルート頂点になります。ルートも含めすべての頂点（駅）が配列`node_list`に存在し、各頂点の`left,right`が子頂点の`code`を指定します。
  

（例）以下のような木構造があったとき、

```
      (root)station1
       /        \
station2        station3
                /
          station4
``` 


次のようなJSONファイルで木構造を表現します。
  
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

一方で、`out/${dataset}/tree/*.json`では主にWebアプリケーション向けにデータ節約を目的として、Kd-treeをいくつかの部分木に分割しています。各部分木には一意な識別子`name`が与えられ、ルートに該当する部分木の`name`は`"root"`です。頂点に`segment`が指定されている場合は、その頂点以下に指定した部分木が続くことを表現します。
  

（例）以下のような木構造があったとき、

```
      station1 ◀━━ "root"部分木のroot頂点
       /    \
station2    station3 ◀━━ "segment1"部分木のroot頂点
            /      \
      station4    station5
``` 

ルート直下が`root.json`に定義されますが、

  
`out/${dataset}/tree/root.json`
```json
{
  "name":"root",
  "root":10001,
  "node_list":[
    {"code":10001,"name":"station1","left":10002,"right":10003},
    {"code":10002,"name":"station2"},
    {"code":10003,"name":"station3","left":10004,"right":10005,"segment":"segment1"}
  ]
}
```

頂点`station3`以下の部分木は別ファイルに定義されます。


`out/${dataset}/tree/segment1.json`
```json
{
  "name":"segment1",
  "root":10003,
  "node_list":[
    {"code":10003,"name":"station3","left":10004,"right":10005},
    {"code":10004,"name":"station4"},
    {"code":10005,"name":"station5"}
  ]
}
```

## データファイルの仕様

前述の通り、平衡二分探索木を表現しています。

### 対象データ

|file|備考|  
|:--|:--|  
|`out/${dataset}/tree.json`|全駅の木構造|  
|`out/${dataset}/tree/${segment_name}.json`|部分木（root.jsonを必ず含む）|  

### 探索木の属性
  
- [tree.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/main/docs/tree.md)
- [tree/\*.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/main/docs/tree_segment.md)

 
|名前|型|値|  
|:--|:--|:--|  
|name|`string`|`tree/*.json`の部分木のみ定義|  
|root|`int`|ルート頂点の駅コード|  
|node_list|`Object[]`|頂点のリスト|  

### 各頂点の属性  

- [tree.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/main/docs/tree-properties-%E9%A0%82%E7%82%B9%E3%83%AA%E3%82%B9%E3%83%88-%E6%8E%A2%E7%B4%A2%E6%9C%A8%E3%81%AE%E9%A0%82%E7%82%B9.md)
- [tree/\*.json での型定義（詳細)](/Seo-4d696b75/station_database/blob/main/docs/tree_segment-properties-%E9%A0%82%E7%82%B9%E3%83%AA%E3%82%B9%E3%83%88-%E6%8E%A2%E7%B4%A2%E9%83%A8%E5%88%86%E6%9C%A8%E3%81%AE%E9%A0%82%E7%82%B9.md)

 
**注意** JSON形式において`undefined`型の場合はkey自体存在しない
|名前|型|値|備考|  
|:--|:--|:--|:--|  
|code|`int`|駅コード|  
|name|`string`|駅名称|  
|lat|`float`|駅の緯度|  
|lng|`float`|駅の経度|  
|left|`int\|undefined`|左側の子頂点の駅コード|子が存在しない場合はundefined|  
|right|`int\|undefined`|右側の子頂点の駅コード|子が存在しない場合はundefined|  
|segment|`string\|undefined`|この頂点下に続く部分木の`name`|tree.jsonは部分木に分割されていない|  

