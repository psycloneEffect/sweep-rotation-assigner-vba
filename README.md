# sweep-rotation-assigner-vba
Randomize and visualize the assignment of office cleaning duties.

## 開発環境のセットアップ (VBA)

このリポジトリは Excel VBA プロジェクトを VS Code で編集し、Git でバージョン管理するための構成です。

### 前提ツール

* **Excel**（マクロ有効ブック `.xlsm` を使用）
* **[Rubberduck](https://rubberduckvba.com/)**（VBE に追加するアドイン） — コードインスペクション、リファクタリング、ユニットテスト、`'@Folder("...")` アノテーションによるモジュールの論理フォルダ分類に使用します。
* **VS Code** + 推奨拡張機能（[.vscode/extensions.json](.vscode/extensions.json)）
  * [Barretta](https://marketplace.visualstudio.com/items?itemName=Mikoshiba-Kyu.vscode-barretta) — Excel ブックと `code_modules` フォルダ間でのプッシュ/プル（インポート/エクスポート）、VBA Lint
  * [VBA (serkonda7)](https://marketplace.visualstudio.com/items?itemName=serkonda7.vscode-vba) — `.bas` / `.cls` / `.frm` のシンタックスハイライト

### 初回セットアップ手順

1. VS Code でこのリポジトリのフォルダを開き、推奨拡張機能をインストールします。
2. コマンドパレット（`Ctrl+Shift+P`）から **`Barretta: Init`** を実行します。
   以下が自動生成されます（未生成のため、このコマンドは一度だけ実行してください）。
   * `excel_file/`（Excel ブック配置用、`.gitignore` に自動追加されコミット対象外）
   * `code_modules/`（エクスポートされた VBA ソース。コミット対象）
   * `barretta-core/`（プッシュ/プル用スクリプト一式。コミット対象）
   * `barretta.code-workspace`, `barretta-launcher.json`
3. `excel_file/` に編集対象の `.xlsm` を配置します。
4. **`Barretta: Pull`** を実行し、ブック内の VBA モジュールを `code_modules/` にエクスポートします。
5. `code_modules/` のファイルを VS Code で編集します。モジュールの論理的な分類は、Rubberduck の `'@Folder("App.Modules")` のようなアノテーションで行います（`code_modules/` 自体はフラット構成が前提のため、物理フォルダ分割はしません）。
6. **`Barretta: Push`** を実行し、更新したモジュールを Excel ブックへ反映します。
7. Rubberduck 側でユニットテスト・コードインスペクションを実行し、品質を確認してからコミットします。

### フォルダ構成（`Barretta: Init` 実行後）

| パス | 内容 | Git管理 |
| --- | --- | --- |
| `excel_file/` | 編集対象の `.xlsm`（作業用ブック） | 対象外（`.gitignore`） |
| `code_modules/` | エクスポートされた `.bas` / `.cls` / `.frm` ソース | 対象 |
| `barretta-core/` | プッシュ/プル実行用スクリプト（Barretta が生成） | 対象 |