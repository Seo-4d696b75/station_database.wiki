# 駅データの仕様

**ここでは概略的な説明を行います。データの厳密な型定義は JSON Schema を参照してください。**

## 対象データ

`${dataset}: "main" | "extra"`  
JSON形式の場合は各駅のリスト`Object[]`として表現される  

|format|file|JSON Schema|備考|  
|:-:|:--|:--|:--|  
|JSON|`out/${dataset}/station.json`|[station.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/station.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/station-%E9%A7%85%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88.md)]||  
|JSON|`out/${dataset}/data.json`|[data.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/data.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/data-properties-%E9%A7%85%E3%83%AA%E3%82%B9%E3%83%88-items.md)]||  
|JSON|`out/${dataset}/line/${路線コード}.json`|[line_detail.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/line_detail.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/line_detail-properties-%E7%99%BB%E9%8C%B2%E9%A7%85%E3%83%AA%E3%82%B9%E3%83%88-%E9%A7%85%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E8%B7%AF%E7%B7%9A%E7%99%BB%E9%8C%B2.md)]|["numbering"属性も含む場合あり](/Seo-4d696b75/station_database/wiki/lines#%E8%B7%AF%E7%B7%9A%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%95%E3%82%8C%E3%81%9F%E9%A7%85%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0)|  
|JSON|`out/${dataset}/tree/${segment_name}.json`|[tree_segment.schema.json](/Seo-4d696b75/station_database/blob/feature/json-schema/out/schema/tree_segment.schema.json) [[docs](/Seo-4d696b75/station_database/blob/feature/json-schema/docs/tree_segment-properties-%E9%A0%82%E7%82%B9%E3%83%AA%E3%82%B9%E3%83%88-%E6%8E%A2%E7%B4%A2%E9%83%A8%E5%88%86%E6%9C%A8%E3%81%AE%E9%A0%82%E7%82%B9.md)]|（[詳細](/Seo-4d696b75/station_database/wiki/kdtree#%E3%83%87%E3%83%BC%E3%82%BF%E4%BB%95%E6%A7%98)）|     
|CSV|`out/${dataset}/station.csv`|-|下記以外のフィールドあり|  


## 各駅の属性  
**注意** 型`undefined`は値の欠損を表す（JSONではkey自体存在しない、CSVでは"NULL"）

|名前|型|値|備考|  
|:-:|:-:|:--|:--|  
|code|`int`|各駅に固有な値|[詳細](#駅コードの決定), [`code,id`の違い](/Seo-4d696b75/station_database/wiki/ids)|  
|id|`string`|各駅に固有な値|[`code,id`の違い](/Seo-4d696b75/station_database/wiki/ids)|  
|name|`string`|駅の名称 [詳細](#駅名称)|駅メモ仕様のため重複なし|  
|original_name|`string`|駅の名称 [詳細](#駅名称)|`name`と同一の場合あり|  
|name_kana|`string`|駅の名称のひらがな表記|一部記号を含む [詳細](#名称のかな表記)|  
|closed|`boolean`|廃駅であるか||  
|lng|`float`|[駅の所在経度](#駅の緯度経度の測定)||  
|lat|`float`|[駅の所在緯度](#駅の緯度経度の測定)||  
|prefecture|`int`|駅の所在都道府県|[都道府県コード](/Seo-4d696b75/station_database/blob/master/src/prefecture.csv)|  
|postal_code|`string`|[駅住所の郵便番号](#駅住所の決定)|`[0-9]{3}-[0-9]{4}`の形式に従う|  
|address|`string`|[駅の住所](#駅住所の決定)||  
|attr|`string\|undefined`|駅の属性|（注10）`'heat','cool','eco','unknown'`のいずれか|  
|lines|`int[]`|駅の登録されている路線コードのリスト|要素の個数は1以上|  
|voronoi|`Object`|[駅のボロノイ分割領域](/Seo-4d696b75/station_database/wiki/station-area)|Polygonを表すGeoJSON|  
|impl|`boolean\|undefined`|駅メモに実装された駅か|データセット`extra`のみ定義、`master`ではすべて`true`扱い|  

<a name="10">**注10**<a/>: `impl=true`の駅では`heat,cool,eco,unknown`のいずれか. このうち`attr='unknown'`は`closed=true`と必要十分. `impl=false`の場合は`undefined`

## 駅コードの決定
[駅データ.jpの指定](https://ekidata.jp/doc/station.php)を基に、「路線コード＋連番」で決定する。連番は1始まりで駅メモで路線に登録されているのと同じ順で決める。  

### "同一駅"の定義
[駅データ.jpの定義](https://ekidata.jp/doc/station_g.php)は駅メモのそれとは異なるます.   
> 駅グループコードは以下のルールで同一の値を持ちます。  
> (1)同一改札内の駅  
> (2)改札が異なっていても乗換可能な駅(※注意)  
>  
> (※)  
> 乗換可能な駅とは、おおよそ改札間の距離が200m以内の駅ですが、必ずしもこの定義に当てはまるわけではありません。  
> 上記定義に当てはまらない例  
> (1)JR大阪駅、JR東西線 北新地、阪急 梅田、大阪市営地下鉄 梅田、西梅田各駅は最も遠い駅同士では400m以上離れていますが、各駅間で200m以内の乗換可能な駅を含んでいるため 同一グループコードとします。その他にも200m以上離れていても同一グループコードにしている駅があります。  
> (2)広島市電、長崎市電ほか、各駅間の距離が短い場合は200m以内でも同一グループにしていない駅があります。
  
ここでの定義は次の項目が追加.    
**原則として異なる駅名の場合は異なる駅として扱う**(京王永山・小田急永山、永田町・赤坂見附など)  
- ただし、表記ゆれによる無視できる差異、共同使用駅の場合は同一駅名として扱う（[該当駅一覧は次章参照](#駅名称)）
- ただし、「同一駅名でも極端に距離が離れている乗り換え不能の場合は異なる駅扱い(早稲田前など)」は駅データ.jpと同じ

## 駅名称
`name`は駅名称を表し駅メモでは駅名の重複を許しません.  そのため同名の駅（表記が同じであれば読み方が異なっても対象）には`${駅名}(${都道府県・運営者名})`と適宜接尾語を付与して`name`の一意性を担保しています.  一方で`original_name`はこのような重複防止の語尾を含まない値であり、原則として各鉄道会社が提示している駅名のまま.  

**例外**  

複数会社が乗り入れる駅で駅名の表記ゆれや共同使用の状況を考慮して同一駅として扱う場合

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

**注意**：上記以外にも末尾に括弧がつく駅名が存在します（鉄道会社がそう名乗っている）.

## 名称のかな表記
原則として全角ひらがな文字列. ただし、長音「ー」や括弧などの記号も含むため、Unicode プロパティを用いて、  
`[\p{hiragana}ー・\p{P}]+`  
という正規表現でマッチする文字列として定義しています.  


## 駅の緯度経度の測定
原則として駅データ.jpの値に従うが、駅メモにより座標修正されている・駅データ.jp未登録の駅・無料データに含まれない新幹線駅の場合は次の方法で測定します.  

~~**アプリ内の地図機能がGoogleMapからOpenStreetMapへ移行しました**~~  
~~[OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Zoom_levels)によればタイル画像による地図の表示方法はGoogleMapと同様であるため、従来通りテンプレートマッチングによる位置推定を行います.~~  
OpenStreetMapによる測定は精度が低いため、GoogleMapへ戻しました.  
<img src="https://user-images.githubusercontent.com/25225028/156789431-4100dbd3-e45c-49bc-bf9f-cc3421bd5304.png" width="400">
    

* 駅メモでは駅の座標を直接確認する方法はない（多分？）
* 地図上では確認はできる
* GoogleMap上で`zoom_level`=18.00
  
そこで地図上で表示した画像と緯度経度既知のGoogleMap画像をテンプレートマッチして対応する座標を推定.  
1. アプリ内で地図表示（`zoom_level`=18.00）
2. Webブラウザで該当駅付近を表示した地図画像を取得（`zoom_level`=17~18程度）  
   地図中心の緯度経度はURLのクエリから読み取れる
3. 両画像の`zoom_level`の違いを拡大・縮小で調整
4. テンプレートマッチング
5. 駅座標を計算   

以下テンプレートマッチングの一例  
- Result: テンプレートマッチングのスコア（各ピクセルが明るいほど高スコア）  
- Template: アプリ内で表示した駅の位置を示す地図画像をClopしたもの  
- Map: Webブラウザで表示した座標既知の地図画像  
- Match: Map画像のうちTemplateとマッチした部分  
<img src="https://user-images.githubusercontent.com/25225028/156790547-bf834337-2978-46c3-97d5-c9dbb5caef21.png" width="500">



（例）JR東海道本線、東京～小田原16駅で計算した値の平均二乗誤差 （距離にして0.5 m程度）.  
```
lng: 5.28E-06
lat: 4.27E-06		
```

## 駅住所の決定
駅の住所・郵便番号は原則として駅データ.jpに従う。ただし、新幹線駅・未登録駅に関しては[Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/intro)で調べます.   

リクエストのクエリ一覧  
* `latlng` 調査対象の駅の座標値を緯度・経度の順番で繋げた文字列
* `key` API key
* `language` 日本語`ja`を指定

APIの返答結果は配列`results`であるが、初めの結果`results[0]`を選択

