# Yinghua_new
# ⚽ hello SAKURA — Starting XI Generator

試合前のスタメン発表画像を、選ぶだけで自動生成・自動送信するWebアプリ。

---

## 🎯 概要

サッカーチームのSNS用スタメン発表画像を、**その場でサクッと作れる**アプリです。

ミーティングでスタメンが決まったら：
1. アプリを開く
2. 11人を選択する
3. ボタンを押す

それだけで、**スタメン画像の生成 → メール送信**まで自動で完了します。

---

## ✨ 機能

- 📋 **メンバー選択** — Excelで管理した選手リストから最大11人を選択
- ✅ **11人チェック** — 11人ちょうど選ばないと送信できない（誤操作防止）
- 🖼️ **画像自動生成** — 背景テンプレートに背番号・選手名を自動レイアウト
- 📧 **メール自動送信** — 生成した画像を指定アドレスへ即送信
- 👀 **確認画面** — 送信前にスタメンを最終チェックできる

---

## 🛠️ 技術スタック

| 項目 | 内容 |
|---|---|
| フレームワーク | [Streamlit](https://streamlit.io/) |
| 画像生成 | Pillow (PIL) |
| データ管理 | pandas / Excel |
| メール送信 | smtplib + Gmail SMTP |
| フォント | Noto Sans TC SemiBold |
| デプロイ | Streamlit Community Cloud |

---

## 📁 ディレクトリ構成

```
.
├── app.py                  # メインアプリ
├── Starting_XI.png         # 背景テンプレート画像（Canva作成）
├── fonts/
│   └── NotoSansTC-SemiBold.ttf
└── requirements.txt
```

---

## ⚙️ セットアップ

### 1. リポジトリをクローン

```bash
git clone https://github.com/yourname/hello-sakura.git
cd hello-sakura
```

### 2. 依存パッケージのインストール

```bash
pip install -r requirements.txt
```

`requirements.txt` の例：
```
streamlit
pandas
openpyxl
Pillow
```

### 3. Excelファイルの準備

以下の形式で選手データを作成します：

| Name | Player_No |
|---|---|
| 田中　花子 | 10 |
| 山田　太郎 | 7 |
| コーチ名 | staff |

- `Player_No` が数値 → 選手として扱う
- `Player_No` が文字列（例：`staff`）→ スタッフとして扱う

### 4. Streamlit Secrets の設定

`secrets.toml`（ローカル）または Streamlit Cloud の Secrets 画面に以下を設定：

```toml
EXCEL_BASE64 = "base64エンコードしたExcelファイルの文字列"
EMAIL_USER   = "送信元のGmailアドレス"
EMAIL_PASS   = "Gmailアプリパスワード"
EMAIL_TO     = "送信先メールアドレス"
```

> **ExcelをBase64に変換する方法（Python）**
> ```python
> import base64
> with open("members.xlsx", "rb") as f:
>     print(base64.b64encode(f.read()).decode())
> ```

### 5. 背景テンプレート画像の調整

`Starting_XI.png` はCanvaなどで作成した背景画像です。  
`app.py` 内の座標（`x_number`, `x_name`, `y_start`, `line_height`）を自分のテンプレートに合わせて調整してください。

```python
y_start = 408     # 1人目の縦位置
x_number = 253    # 背番号の横位置
x_name = 337      # 名前の横位置
line_height = 67  # 各行の高さ
```

---

## 🚀 ローカル起動

```bash
streamlit run app.py
```

---

## 📝 使い方

1. アプリを開く
2. ドロップダウンから選手を11人選択
3. 「Sent」ボタンをクリック
4. 確認画面でスタメンをチェック
5. 「OK」で画像生成 & メール送信完了 🎉

---

## 🔒 注意事項

- メール送信にはGmailの**アプリパスワード**が必要です（2段階認証を有効にして発行）
- Excelファイルや認証情報は**必ずSecretsで管理**してください。リポジトリに直接含めないこと
- `Starting_XI.png` と `fonts/` フォルダはリポジトリに含めてください

---

## 📄 ライセンス

MIT License

---

*made by me*# starting-lineup-image-generator
