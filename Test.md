# データの自動テスト

編集・管理するデータが正しい形式になっているか・更新前後で整合性が保たれているかは重要な関心事項です。一方でそれを手作業で確認するのは難しいため、GitHub Actionsを用いてテストを自動化しています。  
  
テストの結果は[リポジトリトップページのREADME](https://github.com/Seo-4d696b75/station_database)上部のバッジでも表示されます。

## [testワークフローフロー](https://github.com/Seo-4d696b75/station_database/blob/main/.github/workflows/test.yml)

![](https://github.com/Seo-4d696b75/station_database/workflows/test/badge.svg)   

複数のジョブから構成されます

- formatジョブ：駅・路線の各フィールドが[データの形式](https://github.com/Seo-4d696b75/station_database/wiki/DataFormat)で定義された通りか形式的に確認します。  
  - 起動タイミング：このリモートリポジトリへのpush  
  - 確認事項  
    - 欠損の有無
    - データ型は正しいか・値の範囲や表現は正しいか
    - `id`,`code`など識別子の重複を確認
    - 駅名・路線名の重複がないことの確認
    - 廃駅属性の整合性の確認（例：廃駅の属性`attr`は`unknown`・現役駅は少なくともひとつの現役路線に登録されている）
    - 都道府県・各路線ごとの登録駅数の確認
- consistencyジョブ：データ整合性のテスト  
  - 起動タイミング：`main`ブランチへのpull-request
  - 確認事項
    - 更新前の`id`と同じ要素が更新後にも存在し、それは同じ駅・路線である
      - ただし`extra`データセットの独自追加した駅は削除を許容する（一時的）
    - 更新後に新たに出現した`id`は新駅・新路線である


## [ekimemoワークフローフロー](https://github.com/Seo-4d696b75/station_database/blob/main/.github/workflows/ekimemo.yml)

![](https://github.com/Seo-4d696b75/station_database/workflows/ekimemo/badge.svg)   

駅メモ！公式のゲームデータとの一致を確認するテストです。[詳細はこちら](https://github.com/Seo-4d696b75/station_database/wiki/test_ekimemo)