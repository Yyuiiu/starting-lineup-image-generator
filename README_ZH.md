# ⚽ hello SAKURA — 先發陣容圖片生成器

只需選擇球員，即可自動生成並發送球隊先發陣容公告圖片的 Web 應用程式。

---

## 🎯 概述

這個應用程式讓你可以即時製作足球隊的 SNS 用**先發陣容發表圖片**。

賽前會議確定先發陣容後：
1. 開啟應用程式
2. 選擇 11 名球員
3. 按下按鈕

就這樣——**圖片生成 → 發送郵件**全部自動完成。

---

## ✨ 功能

- 📋 **球員選擇** — 從 Excel 管理的名單中選取最多 11 名球員
- ✅ **11 人驗證** — 未滿或超過 11 人無法送出（防止操作失誤）
- 🖼️ **自動生成圖片** — 背號與球員姓名自動排版於背景模板上
- 📧 **自動發送郵件** — 生成的圖片即時寄送至指定信箱
- 👀 **確認畫面** — 送出前可再次確認先發名單

---

## 🛠️ 技術架構

| 項目 | 內容 |
|---|---|
| 框架 | [Streamlit](https://streamlit.io/) |
| 圖片生成 | Pillow (PIL) |
| 資料管理 | pandas / Excel |
| 郵件發送 | smtplib + Gmail SMTP |
| 字型 | Noto Sans TC SemiBold |
| 部署 | Streamlit Community Cloud |

---

## 📁 目錄結構

```
.
├── app.py                  # 主程式
├── Starting_XI.png         # 背景模板圖片（使用 Canva 製作）
├── fonts/
│   └── NotoSansTC-SemiBold.ttf
└── requirements.txt
```

---

## ⚙️ 環境設定

### 1. Clone 專案

```bash
git clone https://github.com/yourname/hello-sakura.git
cd hello-sakura
```

### 2. 安裝相依套件

```bash
pip install -r requirements.txt
```

`requirements.txt` 範例：
```
streamlit
pandas
openpyxl
Pillow
```

### 3. 準備 Excel 檔案

依照以下格式建立球員名單：

| Name | Player_No |
|---|---|
| 田中花子 | 10 |
| 山田太郎 | 7 |
| 教練姓名 | staff |

- `Player_No` 為數字 → 視為球員
- `Player_No` 為字串（例如 `staff`）→ 視為工作人員

### 4. 設定 Streamlit Secrets

在本地的 `secrets.toml` 或 Streamlit Cloud 的 Secrets 設定畫面中加入以下內容：

```toml
EXCEL_BASE64 = "base64 編碼後的 Excel 檔案字串"
EMAIL_USER   = "Gmail 寄件地址"
EMAIL_PASS   = "Gmail 應用程式密碼"
EMAIL_TO     = "收件地址"
```

> **將 Excel 轉換為 Base64 的方法（Python）**
> ```python
> import base64
> with open("members.xlsx", "rb") as f:
>     print(base64.b64encode(f.read()).decode())
> ```

### 5. 調整背景模板座標

`Starting_XI.png` 是使用 Canva 等工具製作的背景圖片。  
請依照你的模板，調整 `app.py` 內的座標數值：

```python
y_start = 408     # 第一位球員的垂直位置
x_number = 253    # 背號的水平位置
x_name = 337      # 姓名的水平位置
line_height = 67  # 每行的間距高度
```

---

## 🚀 本地啟動

```bash
streamlit run app.py
```

---

## 📝 使用方法

1. 開啟應用程式
2. 從下拉選單選擇 11 名球員
3. 點擊 **「Sent」** 按鈕
4. 在確認畫面核對先發名單
5. 點擊 **「OK」**——圖片生成完畢 & 郵件發送成功！🎉

---

## 🔒 注意事項

- 發送郵件需要 Gmail 的**應用程式密碼**（請先開啟兩步驟驗證後再產生）
- Excel 檔案與帳號資訊請務必透過 Secrets 管理，**切勿直接寫入程式碼或上傳至 Repository**
- `Starting_XI.png` 與 `fonts/` 資料夾請一併包含在 Repository 中

---

## 📄 授權

MIT License

---

*made by me*