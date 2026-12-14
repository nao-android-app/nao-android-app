# Androidアプリエンジニア

Androidアプリエンジニアとして、Kotlin / Javaを用いたAndroidアプリの開発に携わっています。

Jetpack Composeやアーキテクチャ設計、テストに関心があり、業務での開発経験に加えて、個人開発や技術検証を通じて理解を深めています。

## 技術スタック

| カテゴリ       | 技術                                                                               |
|----------------|------------------------------------------------------------------------------------|
| 言語           | Kotlin、Java                                                                       |
| UI             | Jetpack Compose、Material3、Android View、XML                                      |
| アーキテクチャ | MVVM、MVP、Repository                                                              |
| 状態管理       | ViewModel、StateFlow、SharedFlow                                                   |
| 非同期処理     | Kotlin Coroutines、Flow                                                            |
| データベース   | Room、SQLite                                                                       |
| テスト         | JUnit、Coroutine Test、Fake Repository、Compose UI Test、Android Instrumented Test |
| 開発ツール     | Android Studio、Git、GitHub                                                        |

## 個人開発

### FoodLog

訪問した飲食店の情報を記録・検索できるAndroidアプリです。

Jetpack Compose、MVVM、Roomを用いて開発しています。

**主な機能**

- お店の登録・一覧表示
- 店舗名検索
- 店舗カテゴリの設定
- 訪問日・評価・メモの記録

**取り組んだこと**

- MVVMをベースとしたUIとデータアクセスの分離
- StateFlowによるUI状態管理とSharedFlowによるイベントの分離
- Fake Repositoryを利用したViewModelのテスト
- 店舗名の表記揺れに対応した検索機能
- RoomのデータベースマイグレーションとMigrationテスト

[GitHub - food-log-android](https://github.com/nao-android-app/food-log-android)

## 技術記事（Qiita）

Jetpack ComposeやAndroid Viewの仕組み、アーキテクチャ設計、テストなど、Android開発に関する技術記事を投稿しています。

### Jetpack Compose

- [rememberSaveableはどこまで状態を保持できるのか？rememberとの違いを検証](https://qiita.com/nao-android/items/e9efbbc9025e3fc0af52)  
  [サンプルコード](https://github.com/nao-android-app/compose-remember-saveable-sample)
- [Jetpack ComposeのLaunchedEffectはキーによっていつ再実行される？ログで挙動を検証してみた](https://qiita.com/nao-android/items/5fa6f532bb0f626cf273)  
  [サンプルコード](https://github.com/nao-android-app/compose-launchedeffect-key-sample)
- [Jetpack ComposeでUiStateと一度だけ処理したいイベントをどう分けるか](https://qiita.com/nao-android/items/013f81ea878867b09b70)
- [Jetpack ComposeのTextFieldの余白をなくす方法 〜 Material3の内部実装から原因を調査してみた](https://qiita.com/nao-android/items/7cfedbc5f306ac36a37c)
- [Jetpack ComposeのLazyColumnでkeyが必要な理由をrememberの状態保持から理解する](https://qiita.com/nao-android/items/ea02e37f6cdffbb886b8)  
  [サンプルコード](https://github.com/nao-android-app/compose-lazycolumn-key-sample)

### Android View

- [RecyclerViewはViewを使い回す。onBindViewHolder()で状態をリセットしないと起こる問題](https://qiita.com/nao-android/items/4a42d18d2b764f362ef2)  
  [サンプルコード](https://github.com/nao-android-app/android-recyclerview-reuse-sample)

### 設計・テスト

- [ViewModelのテストでMockではなくFake Repositoryを選んだ理由](https://qiita.com/nao-android/items/aa17ccc4bd327d7e9096)

## リンク

- [Qiita](https://qiita.com/nao-android)
- [GitHub](https://github.com/nao-android-app)
