# 路線データの仕様

> [!NOTE]
>
> ここでは概略的な説明を行います。データの厳密な型定義は JSON Schema を参照してください

## 対象データ

`${dataset} : "main" | "extra"`  
JSON形式では各路線が`Object`として表現されます 

|format|file|data|JSON Schema|  
|:-:|:--|:--|:--|  
|JSON|`out/${dataset}/line.json`|路線一覧（リスト）|[line.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/line.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/line-路線オブジェクト.md)]|  
|JSON|`out/${dataset}/line/${路線コード}.json`|各路線の詳細|[line_detail.schema.json](/Seo-4d696b75/station_database/blob/main/out/schema/line_detail.schema.json) [[docs](/Seo-4d696b75/station_database/blob/main/docs/line_detail.md)]|  
|CSV|`out/${dataset}/line.csv`|路線一覧|-|  

## 路線の属性   

|名前|型|値|備考|  
|:-:|:-:|:--|:--|  
|code|`int`|各路線の識別子|データセット内で一意 [詳細](#路線コード) [code,idの違い](/Seo-4d696b75/station_database/wiki/ids)|  
|id|`string`|各路線の識別子|データセット内で一意 [code,idの違い](/Seo-4d696b75/station_database/wiki/ids)|  
|name|`string`|路線の名称|駅メモ仕様のため重複なし|  
|name_kana|`string`|路線名称のひらがな表記|括弧など記号も含む [詳細](/Seo-4d696b75/station_database/wiki/stations#名称のかな表記)|  
|name_formal|`string\|undefined`|路線の正式名|nameと一致の場合は省略|  
|closed|`boolean`|廃線であるか|falseの場合は省略|  
|symbol|`string\|undefined`|路線記号||  
|color|`string\|undefined`|路線カラー|RGBチャネルの順に`#[0-9A-F]{6}`|  
|company_code|`int\|undefined`|事業者コード|[事業者コードの詳細](https://ekidata.jp/doc/company.php)|  
|station_size|`int`|路線に登録された駅数|`station_list`のサイズに一致|  
|extra|`boolean\|undefined`|駅メモに実装:false, 追加実装:true|データセット`extra`のみ定義|  

**`line/*.json`のみ**  

|名前|型|値|備考|  
|:-:|:-:|:--|:--|  
|station_list|`object[]`|[登録されている駅情報のリスト](#路線に登録された駅データの詳細)||  

## 路線コード
### 新幹線
`1001`から連番の4桁。現状では以下の9路線のみ  

|code|路線|  
|:-:|:--|  
|1002|東海道新幹線|  
|1003|山陽新幹線|  
|1004|東北新幹線|  
|1005|上越新幹線|  
|1006|上越新幹線(上越線)|  
|1009|北陸新幹線|  
|1010|九州新幹線|  
|1011|北海道新幹線|  
|1012|西九州新幹線|  

### 在来線
「鉄道コード＋エリアコード＋連番(２桁)」から成る5桁の値  

ただし、駅データ.jpに未登録な路線（多くは廃線）は連番を未使用な値から順に適当に振り分けて決定します.  

**鉄道コード**  
|コード|鉄道会社|エリアコードの有無|  
|:-:|:--|:-:|   
|10|旧国鉄|〇|  
|11|JR各社|〇|  
|21|東武鉄道|×|  
|22|西武鉄道|×|  
|23|京成電鉄|×|  
|24|京王電鉄|×|  
|25|小田急電鉄|×|  
|26|東急|×|  
|27|京浜急行電鉄（京急）|×|  
|28|東京地下鉄（東京メトロ）|×|  
|29|相模鉄道（相鉄）|×|  
|30|名古屋鉄道（名鉄）|×|  
|31|近畿日本鉄道（近鉄）|×|  
|32|南海電気鉄道|×|  
|33|京阪電気鉄道|×|  
|34|阪急電鉄|×|  
|35|阪神電気鉄道|×|  
|36|西日本鉄道（西鉄）|×|  
|99|それ以外|〇|  

> [!NOTE]
> エリアコード無しの鉄道会社では、路線コードのエリアコードは常に0です.  

**エリアコード**  

|コード|地域|都道府県コード範囲|都道府県|   
|:-:|:--|:-:|:--|    
|1|北海道|01|北海道|  
|2|東北地方|02-07|青森,岩手,宮城,秋田,山形,福島|    
|3|関東地方|08-14|茨城,栃木,群馬,埼玉,千葉,東京都,神奈川|  
|4|甲信越・北陸地方|15-20|新潟,富山,石川,福井,山梨,長野|  
|5|中部地方|21-24|岐阜,静岡,愛知,三重|
|6|近畿地方|25-26|滋賀,京都府,大阪府,兵庫,奈良,和歌山|  
|7|中国地方|31-35|鳥取,島根,岡山,広島,山口|  
|8|四国地方|36-39|徳島,香川,愛媛,高知|  
|9|九州地方|40-47|福岡,佐賀,長崎,熊本,大分,宮崎,鹿児島,沖縄|  

> [!WARNING] 
> [国鉄・JR線路名称一覧](https://ja.wikipedia.org/wiki/%E5%9B%BD%E9%89%84%E3%83%BBJR%E7%B7%9A%E8%B7%AF%E5%90%8D%E7%A7%B0%E4%B8%80%E8%A6%A7)で使用される区分とは関係なく、都道府県単位による地方区分として扱います.     

## 路線に登録された駅データの詳細
`station_list`の各要素は駅メモの登録と同じ順に並んだ駅を表します.
[駅の基本的な属性に加えて](https://github.com/Seo-4d696b75/station_database/wiki/stations)以下の属性を追加で持ちます.

|名前|型|値|  
|:--|:--|:--|  
|code|`int`|駅コード|  
|name|`string`|駅名称|  
|numbering|`string[] \| undefined`|駅ナンバリング情報|  

> [!WARNING]
> 駅メモ上では単一路線であるが実際は複数の路線区分を含む場合、複数の駅ナンバリングの情報を持つため`numbering`は配列構造です. 駅ナンバリングが未設定の場合は欠損となります. 各ナンバリングの値は`${路線記号}${駅番号}`で構成される文字列です.  

