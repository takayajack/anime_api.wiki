# API作成手順
### 1. model作成
 1. コマンドでモデル作成
 2. 作成されたマイグレーションファイルの中身編集(項目の追加, null制約の追加など)
 3. モデル内にアソシエーション追記(belongs_to, has_manyなどの追記)
 4. モデル内にバリデーションの追加
### 2. controller作成
 1. コマンドでコントローラ作成
 2. アクションの追加(index, create...)
 3. route.rbにルーティングを追加
# コマンド
## controller
rails g controller <コントローラ名> <アクション名（任意）>
* 例： rails g controller User index
## model
rails g model <モデル名> [ 項目名：型, ... ]
* 例： rails g model User name:string age:integer ...
## serializer
rails g serializer <モデル・シリアライザ名>
* 例： rails g serializer User