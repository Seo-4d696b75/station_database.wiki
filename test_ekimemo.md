# 駅メモ公式との差分確認

当データベースの情報が本当に「駅メモ！」のゲームデータと一致しているかを確認する方法を説明します.

## 確認方法

[公式のWebサイト 駅の思い出](https://ekimemo.com/database/) から取得できるデータと比較して差分を確認します. 

- （例） 品川駅： https://ekimemo.com/database/station/1260/activity
- （例） JR東海道本線(東京～熱海)： https://ekimemo.com/database/line/51

## 対象のデータ

以下の項目において駅メモと差分が無いか確認しています.
- 駅の名前
- 駅の緯度・経度
- 駅の所在都道府県
- 駅のよみがな
- 路線の登録駅・順序

## テストの実施

全部の路線・駅（総数10000程度）のページをダウンロードする必要がありますが、Webサーバーに負荷をかけないように十分な配慮が必要です. 

- [downloadワークフロー](https://github.com/Seo-4d696b75/station_database/actions/workflows/download.yml)が定期的・低頻度（月1回）にHTMLファイルをダウンロードしてキャッシュ保存
- [ekimemoワークフロー（テスト本体）](https://github.com/Seo-4d696b75/station_database/actions/workflows/ekimemo.yml)はキャッシュされたデータを利用して実行
  - データ更新時
  - 定期的（毎月1日）
