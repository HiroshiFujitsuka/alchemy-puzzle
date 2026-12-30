# AlchemyPuzzle 開発ルール

Unity 6000.3（URP）で開発中の2Dパズルゲーム本体リポジトリ。

## リポジトリ構成

- `AlchemyPuzzle/` — Unity プロジェクト本体（`Assets/`、`Packages/`、`ProjectSettings/`）
- `docs/` — 公開用の技術仕様・設計判断メモ

詳細仕様はここに詰め込まず、`docs/` 配下のファイルへ分割して必要なときに参照する。

## 公開リポジトリの境界

- PC固有の絶対パス、ユーザー名、ワークスペース全体の階層構造を記述しない。
- APIキー、トークン、認証情報を含めない。Google サービスアカウントの鍵は絶対に含めない（リポジトリ外で管理する）。
  - 例外: マスターデータ・ユーザーデータの暗号化用の鍵は、ポートフォリオ用としてコミットしてよい（商用化時は非公開リポジトリで再発行する）。
- `docs/private/`、`docs/drafts/`、`*.local.md`、`CLAUDE.local.md` はローカル専用のため参照・引用・追記しない。

## サブモジュール

- サブモジュールの内容を変更した場合は、サブモジュール側のリポジトリにコミット・プッシュする。
- サブモジュール側のプッシュが済んでから、本リポジトリでサブモジュールの参照コミットを更新する。
- サブモジュールにはゲーム固有の処理を入れない。

## C# コーディング規約

Microsoft標準の C# Coding Conventions に、Unity 6000.3 で利用可能な C# 9 の範囲で従う（C# 10 以降の file-scoped namespace、global using、required メンバー、primary constructor 等は使用しない）。C# 9 の機能でも `record` と `init` は使用しない（Unity では標準のままだとコンパイルエラーになるため）。

- レイアウト: Allman スタイルの波括弧、4スペースインデント。
- 命名規則:
  - クラス・構造体・メソッド・プロパティ・定数: `PascalCase`
  - インターフェース: `IPascalCase`
  - 引数・ローカル変数: `camelCase`
  - private インスタンスフィールド: `_camelCase`
  - private static フィールド: `s_camelCase`
- 型と修飾子:
  - 右辺から型が明らかな場合は `var` を使用する。
  - アクセス修飾子は省略せず明示する。
  - Inspector に公開するフィールドは `[SerializeField] private` を基本とする。
- コメント: 公開型・公開メンバーには日本語の XML ドキュメントコメント（`/// <summary>`）を記述する。
- Unity パフォーマンス・非同期:
  - `Update` などの毎フレーム処理で `GetComponent` の繰り返し呼び出しや不要な GC アロケーションを避ける。
  - 非同期処理は UniTask を使用する。`async void` は使用せず、イベントの入口は `UniTaskVoid` とし、内部で例外を処理する。`CancellationToken` を受け取り、キャンセル可能な設計にする。

## Unity 固有の運用ルール

- スクリプトやアセットを移動・リネーム・削除する場合は、対応する `.meta` ファイルも必ずセットで整合させる。
- `.unity` シーンや `.prefab` を直接テキスト生成・大規模書き換えしない（必要な変更手順を提示して Unity エディタ側で反映する）。
- `AlchemyPuzzle/Packages/` と `AlchemyPuzzle/ProjectSettings/` を変更した場合は、変更理由と影響範囲を明示する。
- `AlchemyPuzzle/` 直下の `Library/`、`Temp/`、`Obj/`、`Logs/`、`UserSettings/` などの自動生成物は編集・追跡しない。

## 完了条件

1. コンパイルエラーが無いことを確認し、エディターで再生して該当箇所のデバッグを行う。
2. 正常に動作しなければ不具合を修正し、再度確認する。
3. 正常に動作した場合は、PR を作成する前に報告する。

ドキュメントのみの変更では、エディターでの確認は不要とする。

## 参照ドキュメント・更新ルール

- `docs/README.md` — ドキュメント目次と更新方針
- `docs/architecture.md` — ディレクトリ責務・盤面データ構造・状態遷移・パッケージ方針
- フォルダ責務・データ構造・状態遷移・外部パッケージを変更した際は、`docs/architecture.md` も同じ作業内で更新する。
