# cutjs

**[**jQuery（v4.1.0）**](https://jquery.com/)を内蔵**し、よく使う JavaScript の処理を短いコードで書けるようにした軽量ライブラリです。

## できること

* **jQuery がそのまま使える**: 別途 jQuery を読み込む手間がありません。
* **面倒な処理を一発で書ける**: アラート、データ保存（localStorage）、URLパラメータ取得、ページ移動などが数文字で書けます。

### 1. アラート・確認ダイアログ

```javascript
// アラートを出す
alt('保存しました！');

// 「OK」「キャンセル」の確認ダイアログ
conf(
  '本当に削除しますか？',
  () => { console.log('OKが押されたときの処理'); },
  () => { console.log('キャンセルが押されたときの処理'); }
);
```

### 2. データの保存（localStorage）

```javascript
// 文字を保存・取得・削除する
strg.set('name', 'Taro');
const name = strg.get('name'); // 'Taro'
strg.remove('name');

// オブジェクト（配列や連想配列）をそのまま保存・取得する
strg.setObj('user', { id: 1, age: 20 });
const user = strg.getObj('user'); // { id: 1, age: 20 }

// 保存データをすべて消す
MyUtils.strg.clear();
```

### 3. URLパラメータの取得

```javascript
// URLが https://example.com/?id=123 の場合
const id = param('id'); // '123'（なければ null）
```

### 4. ページ移動・再読み込み

```javascript
// 別のページへ移動する
MyUtils.jump('https://example.com');

// 新しいタブで開く
jump('https://example.com', true);

// 今のページを再読み込み（リロード）する
rload();
```

### 5. jQuery の利用

jQuery v4.1.0 が入っているので、`$` もそのまま使えます。

```javascript
$('#btn').on('click', () => {
  MyUtils.alt('クリックされました');
});
```

## コマンド早見表

| 書くコード | 何をするか |
| :--- | :--- |
| `alt('文字')` | アラートを表示する |
| `conf('文字', OK関数, キャンセル関数)` | 確認ダイアログを表示する |
| `strg.set('キー', '値')` | データを保存する |
| `strg.get('キー')` | 保存したデータを取得する |
| `strg.remove('キー')` | 保存したデータを1つ消す |
| `strg.clear()` | 保存したデータを全部消す |
| `strg.setObj('キー', オブジェクト)` | オブジェクトをそのまま保存する |
| `strg.getObj('キー')` | 保存したオブジェクトを取得する |
| `param('名前')` | URLの `?名前=値` から値を取得する |
| `jump('URL')` | 指定したURLに移動する |
| `jump('URL', true)` | 指定したURLを新しいタブで開く |
| `rload()` | ページを再読み込みする |

[チートシートのpdf](https://cdn.jsdelivr.net/gh/static-166/cut-js@main/cut-js_command_cheatsheet.pdf)

## 導入
npmの場合
```bash 
npm i cut-project
```
pnpmの場合
```bash 
pnpm add cut-project
```
CDNを利用する場合
```html 
<script src="https://cdn.jsdelivr.net/npm/cut-project@1/dist/cut.min.js" integrity= "sha512-9Tk9QxHfxpOjSCwXLpZOmZRdcIcs83nDkZ4gEOy10J12w/mzYIZzSrymagOyMa2mttIKKCMe+FlnsTN4UePxpg==" crossorigin= "anonymous" refretter-policy="strict-origin-when-cross-origin">
```

## ライセンス

* **cut-js**: [MIT License](LICENSE) (© 2026 static-166@github)
* **内蔵ライブラリ**: [jQuery v4.1.0](https://jquery.com/)
* [MIT License](LICENSE)
