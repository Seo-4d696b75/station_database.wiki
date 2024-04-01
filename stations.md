# 駅データの仕様

> [!NOTE]
> ここでは概略的な説明を行います。データの厳密な型定義は JSON Schema を参照してください

## 対象データ

`${dataset}: "main" | "extra"`  
JSON形式の場合は各駅のリスト`Object[]`として表現されます 

|format|file|data|JSON Schema|  
|:-:|:--|:--|:--|  
|JSON|`out/${dataset}/station.json`|駅のリスト|[station.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/station.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/station.md)]|  
|JSON|`out/${dataset}/line/${路線コード}.json`|`.station_list`が駅リストです|[line_detail.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/line_detail.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/line_detail.md)]|  
|JSON|`out/${dataset}/tree/${segment_name}.json`|`.node_list`が駅リストです|[tree_segment.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/tree_segment.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/tree_segment.md)]|  
|CSV|`out/${dataset}/station.csv`| JSONと同様の駅リスト |-|  



## 各駅の属性  

|名前|型|値|備考|  
|:-:|:-:|:--|:--|  
|code|`int`|路線コード+インデックスで表される識別子（[詳細](#駅コード)）|[code,idの違いに注意してください](/Seo-4d696b75/station_database/wiki/ids)|  
|id|`string`|駅の同一性を表す識別子|[code,idの違いに注意してください](/Seo-4d696b75/station_database/wiki/ids)|  
|name|`string`|駅メモにおける駅名称 （[詳細](#駅名称)）|駅メモ仕様のため重複なし|  
|original_name|`string`|本来の駅名称 （[詳細](#駅名称)）|`name`と同一の場合あり|  
|name_kana|`string`|駅の名称のひらがな表記|一部記号を含む [詳細](#名称のかな表記)|  
|closed|`boolean`|廃駅であるか||  
|lng|`float`|[駅の所在経度](#駅の緯度経度の測定)| １０進小数点以下６桁 |  
|lat|`float`|[駅の所在緯度](#駅の緯度経度の測定)| １０進小数点以下６桁 |  
|prefecture|`int`|駅の所在都道府県|[都道府県コード](/Seo-4d696b75/station_database/blob/master/src/prefecture.csv)|  
|postal_code|`string`|[駅住所の郵便番号](#駅住所の決定)|`[0-9]{3}-[0-9]{4}`の形式に従う|  
|address|`string`|[駅の住所](#駅住所の決定)||  
|attr|`string\|undefined`|駅の属性|`'heat','cool','eco','unknown'`のいずれか|  
|lines|`int[]`|駅の登録されている路線コードのリスト|要素の個数は1以上|  
|voronoi|`Object`|[駅のボロノイ分割領域](/Seo-4d696b75/station_database/wiki/station-area)|原則としてPolygonを表すGeoJSON|  
|extra|`boolean\|undefined`|駅メモ実装:false, 追加実装:true|データセット`extra`のみ定義|  

> [!NOTE]
> `extra=false`の駅では`attr`属性は`heat,cool,eco,unknown`のいずれかです. このうち`attr='unknown'`は`closed=true`と必要十分です  
> `extra=true`の場合は`undefined`です

## 駅コード

[駅データ.jpの指定](https://ekidata.jp/doc/station.php)を基に「路線コード＋連番」で決定します. 連番は1始まりとし、原則として駅メモで路線に登録されているのと同じ順です.

> [!WARNING]
> **原則として異なる駅名の場合は異なる駅として扱います**
>
> （例）：京王永山・小田急永山、永田町・赤坂見附など
>
> - ただし、表記ゆれによる無視できる差異、共同使用駅の場合は同一駅名として扱う（[該当駅一覧は次章参照](#駅名称)）
> - ただし、「同一駅名でも極端に距離が離れている乗り換え不能の場合は異なる駅扱い(早稲田前など)」は駅データ.jpと同じ
>
> [駅データ.jpの同一駅の定義](https://ekidata.jp/doc/station_g.php)は駅メモと異なるので注意してください
>

## 駅名称
`name`は駅名称を表し駅メモでは駅名の重複を許しません.  そのため同名の駅（表記が同じであれば読み方が異なっても対象）には`${駅名}(${都道府県・運営者名})`と適宜接尾語を付与して`name`の一意性を担保しています.  一方で`original_name`はこのような重複防止の語尾を含まない値であり、原則として各鉄道会社が提示している駅名のままです.  

> [!WARNING]
>
> 複数会社が乗り入れる駅で駅名の表記ゆれや共同使用の状況を考慮して同一駅として扱う場合は例外です.
> `name`も`original_name`も括弧ありの表記になります.

- 鷹ノ巣(鷹巣)
    - 秋田内陸線：鷹巣
    - JR奥羽本線：鷹ノ巣
- 人吉(人吉温泉)
    - JR肥薩線：人吉
    - くま川鉄道：人吉温泉
- 市ケ谷(市ヶ谷)
    - JR：市ケ谷
    - 東京メトロ：市ケ谷
    - 都営新宿線：市ヶ谷
- 四ツ谷(四ッ谷)  
    路線図上ではJR・東京メトロとも"四ツ谷"になっているが、一部案内で"四ッ谷"表記あり
- 三宮(神戸三宮)
    - 阪神電車：神戸三宮
    - 阪急電鉄：神戸三宮
    - 神戸高速鉄道：神戸三宮
    - 神戸市営地下鉄山手線：三宮
    - 神戸新交通ポートライナー：三宮
- 近鉄四日市（あすなろう四日市）
    - 近畿日本鉄道：近鉄四日市
    - あすなろう鉄道：あすなろう四日市  
      **なぜかこの駅だけ全角括弧**  


上記以外にも末尾に括弧がつく駅名が存在しますが、鉄道会社が名乗っている駅名のままです.

（例） 空港第２ビル（成田第２・第３ターミナル）、成田空港（成田第１ターミナル）

## 名称のかな表記
原則として全角ひらがな文字列. ただし、長音「ー」や括弧などの記号も含むため、Unicode プロパティを用いて、  
`[\p{hiragana}ー・\p{P}]+`  
という正規表現でマッチする文字列として定義しています.  


## 駅の緯度経度の測定
原則として駅データ.jpの値に従うますが、駅メモにより座標修正されている・駅データ.jp未登録の駅・無料データに含まれない新幹線駅の場合は次の方法で測定します.  

> [!NOTE]
> **アプリ内の地図機能がGoogleMapからOpenStreetMapへ移行しました** 
>
> [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Zoom_levels)によればタイル画像による地図の表示方法はGoogleMapと同様であるため、従来通りテンプレートマッチングによる位置推定を行います. ただしゲーム内の地図表示の拡大率がzoom_level=18 → 16.3程度（縮尺では1/3倍程度に相当）に変わっており、推定の精度は下がると予想されます.


<img src="https://user-images.githubusercontent.com/25225028/156789431-4100dbd3-e45c-49bc-bf9f-cc3421bd5304.png" width="400">
    

* 駅メモでは駅の座標を直接確認する方法はない（多分？）
* 地図上では確認はできる
* OpenStreetMap上で`zoom_level`=16.28
  
そこで地図上で表示した画像と緯度経度既知の地図画像をテンプレートマッチして座標を推定します.  

1. アプリ内で地図表示したスクリーンショットを保存
2. Webブラウザで該当駅付近を表示した地図画像のスクリーンショットを保存（`zoom_level`=16~17程度）  
   地図中心の緯度経度はURLのクエリから読み取れる
3. 両画像の`zoom_level`の違いを拡大・縮小で調整
4. テンプレートマッチング
5. 駅座標を計算   


（例）駅情報更新 2024/03/29 における長崎駅の座標修正のテンプレートマッチング結果

- Result: テンプレートマッチングのスコア（各ピクセルが明るいほど高スコア）  
- Template: アプリ内で表示した駅の位置を示す地図画像をClopしたもの  
- Map: Webブラウザで表示した座標既知の地図画像  
- Match: Map画像のうちTemplateとマッチした部分  

![101205](https://github.com/Seo-4d696b75/station_database/assets/25225028/16ed82b2-6dcc-4320-b366-988da4a287b4)


## 駅住所の決定
駅の住所・郵便番号は原則として駅データ.jpに従う。ただし、新幹線駅・未登録駅に関しては[Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/intro)で調べます.   

リクエストのクエリ一覧  
* `latlng` 調査対象の駅の座標値を緯度・経度の順番で繋げた文字列
* `key` API key
* `language` 日本語`ja`を指定

APIの返答結果は配列`results`であるが、初めの結果`results[0]`を選択

