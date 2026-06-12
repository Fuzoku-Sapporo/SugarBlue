# 🐟 SugarBlue - 魚の自動給餌コントローラー

micro:bit と Bluetooth で魚に自動給餌できるリモートコントローラーです。

## 📋 必要なもの

- **micro:bit** v1 または v2
- **Chrome、Edge、Opera などの Bluetooth 対応ブラウザ**
- サーボモーター（P16 に接続）
- USB ケーブル（micro:bit の書き込み用）

## 🚀 セットアップ手順

### ステップ 1: micro:bit にプログラムをアップロード

1. [MakeCode for micro:bit](https://makecode.microbit.org/) にアクセス
2. ブロックプログラムを作成・コンパイル
3. USB ケーブルで micro:bit をパソコンに接続
4. `.hex` ファイルを micro:bit にコピー
5. LED が点灯したらアップロード完了

### ステップ 2: Zenith を起動

#### 方法 1: ローカルサーバーで起動（推奨）

```bash
# SugarBlue フォルダに移動
cd path/to/SugarBlue

# Python でローカルサーバーを起動
python -m http.server 8000

# ブラウザで開く
http://localhost:8000/Zenith
```

#### 方法 2: GitHub Pages でホスト

リポジトリ設定で GitHub Pages を有効にすると、以下で アクセス可能：
```
https://Fuzoku-Sapporo.github.io/SugarBlue/Zenith
```

#### 方法 3: ブラウザの設定で HTTPS を有効化

> ⚠️ Bluetooth Web API は **HTTPS 環境でのみ動作**します。  
> `file://` プロトコルでのローカルファイルアクセスは使用できません。

## 💻 使い方

1. **Chrome/Edge で Zenith を開く**
2. **「1️⃣ micro:bit と接続」をクリック**
   - Bluetooth デバイスリストから `BBC micro:bit [xxxxx]` を選択
   - 接続完了まで待機
3. **「2️⃣ エサをあげる」ボタンが有効になったらクリック**
   - micro:bit に給餌信号が送信されます

## 🔧 トラブルシューティング

### 「Bluetooth API がサポートされていません」と表示される

**原因**: Safari、Firefox など非対応ブラウザを使用している

**解決策**:
- ✅ Chrome
- ✅ Edge
- ✅ Opera
- ❌ Safari
- ❌ Firefox

### 「デバイスが見つかりません」と表示される

**原因**: micro:bit が Bluetooth で検出できない

**解決策**:
1. micro:bit の USB ケーブルが正しく接続されているか確認
2. micro:bit の再起動（USB ケーブルを抜き、再度つなぐ）
3. MakeCode で正しいプログラムがアップロードされているか確認

### 接続はできるが「エサやり」が動作しない

**原因**: Bluetooth 通信は成功しているが、micro:bit 側の処理に問題がある

**解決策**:
1. サーボモーターが P16 に正しく接続されているか確認
2. MakeCode のプログラムで "feed" コマンドをシリアル受信したとき、サーボが動作するか確認
3. ブラウザコンソール（F12）でデバッグログを確認

## 📡 Bluetooth 仕様

- **UART Service UUID**: `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
- **TX Characteristic**: `6e400002-b5a3-f393-e0a9-e50e24dcca9e`
- **RX Characteristic**: `6e400003-b5a3-f393-e0a9-e50e24dcca9e`

### 通信プロトコル

Web から micro:bit に送信:
```
"feed\n"  → サーボを駆動してエサやり
```

## 📝 ファイル構成

```
SugarBlue/
├── README.md          # このファイル
└── Zenith             # Bluetooth Web UI（HTML）
```

## 🎨 UI 機能

- 🔌 **接続ステータス表示** - リアルタイムの接続状態表示
- 🐛 **デバッグログ** - 接続プロセスの詳細ログ
- 📱 **レスポンシブデザイン** - スマートフォンでも操作可能

## 🐛 デバッグ方法

ブラウザのコンソール（F12）で以下を確認：

```javascript
// Bluetooth API がサポートされているか確認
navigator.bluetooth ? console.log("✓ Bluetooth 対応") : console.log("✗ 非対応");
```

UI のデバッグログエリアで詳細な接続ログが表示されます。

## 📄 ライセンス

MIT License

## 👨‍💻 作成者

Fuzoku-Sapporo

---

**質問やバグ報告は GitHub Issues でお願いします！**
