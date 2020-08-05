### 初期設定（最低限の推奨設定と機能拡張）
- プルダウンメニューで「ファイル > 自動保存」を選択して自動保存を有効にします
- 機能拡張ボタンから次をインストールします
    - Japanese Language Pack for Visual Studio Code （日本語化されます）
    - PHP Intelephense （PHPのエラーを指摘してくれます）

### 入力補完
- `!` を入力してTabキーを押すとHTMLの雛形が入力されます
- < > を付けずに `table` などのタグ名を直接入力してTabで補完されます
- `tr*5` を入力してTabで `<tr></tr>`が5行入力されます

### HTMLの雛形のlang="en"を"ja"に設定する
1. 左下の歯車ボタンから設定を開く
1. 設定の検索に `emmet variable` と入力する
1. `settings jsonで編集` をクリック
1. `"lang": "ja"` を追加する
