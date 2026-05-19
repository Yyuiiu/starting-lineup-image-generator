# ⚽ hello SAKURA — Starting XI Generator

A web app that automatically generates and sends your team's starting lineup image — just pick the players.

---

## 🎯 Overview

This app lets you instantly create SNS-ready **Starting XI announcement images** for your soccer team.

Once the lineup is decided in the pre-match meeting:
1. Open the app
2. Select 11 players
3. Hit the button

That's it — **image generation → email delivery** all happens automatically.

---

## ✨ Features

- 📋 **Player Selection** — Pick up to 11 players from an Excel-managed roster
- ✅ **11-Player Validation** — Can't submit unless exactly 11 are selected (prevents mistakes)
- 🖼️ **Auto Image Generation** — Jersey numbers and names are automatically laid out on a background template
- 📧 **Auto Email Delivery** — The generated image is sent instantly to a specified address
- 👀 **Confirmation Screen** — Review the lineup one last time before sending

---

## 🛠️ Tech Stack

| Item | Details |
|---|---|
| Framework | [Streamlit](https://streamlit.io/) |
| Image Generation | Pillow (PIL) |
| Data Management | pandas / Excel |
| Email Delivery | smtplib + Gmail SMTP |
| Font | Noto Sans TC SemiBold |
| Deployment | Streamlit Community Cloud |

---

## 📁 Directory Structure

```
.
├── app.py                  # Main application
├── Starting_XI.png         # Background template image (made with Canva)
├── fonts/
│   └── NotoSansTC-SemiBold.ttf
└── requirements.txt
```

---

## ⚙️ Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourname/hello-sakura.git
cd hello-sakura
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Example `requirements.txt`:
```
streamlit
pandas
openpyxl
Pillow
```

### 3. Prepare the Excel File

Create your roster in the following format:

| Name | Player_No |
|---|---|
| Hanako Tanaka | 10 |
| Taro Yamada | 7 |
| Coach Name | staff |

- `Player_No` is a number → treated as a player
- `Player_No` is a string (e.g. `staff`) → treated as staff

### 4. Configure Streamlit Secrets

Add the following to `secrets.toml` (local) or the Streamlit Cloud Secrets panel:

```toml
EXCEL_BASE64 = "base64-encoded Excel file string"
EMAIL_USER   = "your Gmail address (sender)"
EMAIL_PASS   = "Gmail App Password"
EMAIL_TO     = "recipient email address"
```

> **How to convert Excel to Base64 (Python)**
> ```python
> import base64
> with open("members.xlsx", "rb") as f:
>     print(base64.b64encode(f.read()).decode())
> ```

### 5. Adjust the Background Template Coordinates

`Starting_XI.png` is a background image created in Canva or similar.  
Adjust the coordinates in `app.py` to match your own template:

```python
y_start = 408     # Vertical position of the first player
x_number = 253    # Horizontal position of jersey numbers
x_name = 337      # Horizontal position of player names
line_height = 67  # Height between each row
```

---

## 🚀 Run Locally

```bash
streamlit run app.py
```

---

## 📝 How to Use

1. Open the app
2. Select exactly 11 players from the dropdown
3. Click the **"Sent"** button
4. Check the lineup on the confirmation screen
5. Click **"OK"** — image generated & email sent! 🎉

---

## 🔒 Notes

- Gmail email sending requires an **App Password** (enable 2-Step Verification first, then generate one)
- Always manage credentials via Secrets — **never commit them directly to the repository**
- Make sure `Starting_XI.png` and the `fonts/` folder are included in the repository

---

## 📄 License

MIT License

---

*made by me*