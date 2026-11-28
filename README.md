# ⚡ Kali Scanner

**Captive Portal Voucher Scanner** — ကွန်ရက် captive portal တွေရဲ့ voucher code တွေကို အလိုအလျောက် စမ်းသပ်စစ်ဆေးပေးတဲ့ terminal tool။

> Channel: [https://t.me/kali280366](https://t.me/kali280366)  
> Owner: [@Kali2442006](https://t.me/Kali2442006)

---

## 📋 အကြောင်းအရာ

Kali Scanner က captive portal (WiFi login page) တွေမှာ voucher code တွေ ထည့်ပြီး valid ဟုတ်မဟုတ် စစ်ဆေးပေးတဲ့ tool ဖြစ်ပါတယ်။ NUM, ENG, MIX mode တွေနဲ့ စမ်းသပ်နိုင်ပြီး speed level သုံးမျိုး ရွေးချယ်နိုင်ပါတယ်။

---

## ✨ အင်္ဂါရပ်များ

- NUM / ENG / MIX mode သုံးမျိုး
- Length 6 မှ 9 လုံးအထိ ရွေးချယ်နိုင်ခြင်း
- Thite (စတင်မည့်ဂဏန်း) သတ်မှတ်နိုင်ခြင်း
- Speed level သုံးမျိုး — Slow / Fast / Insane
- Auto-detect captive portal သို့မဟုတ် Custom URL
- Real-time live logs နဲ့ hits display
- Program ပြတ်သွားရင် Resume လုပ်နိုင်ခြင်း
- SQLite နဲ့ စမ်းသပ်ပြီး code တွေ သိမ်းဆည်းခြင်း
- Hits တွေကို `kali_hits.txt` မှာ သိမ်းဆည်းခြင်း

---

## ⚙️ လိုအပ်ချက်များ

- **Python** 3.8 သို့မဟုတ် အထက်
- **pip** package manager
- Internet connection

---

## 🚀 Install လုပ်နည်း

### 1. Repository ကို clone လုပ်ပါ

```bash
git clone https://github.com/stivinadan145-spec/kali-scanner.gitcd
cd kali-scanner
pip install -r requirements.txt
python3 kali_scanner.py
