# ABDO BOT — نسخة Termux

بوت واتساب (Baileys) — 295 بلوجن، الأونر متظبط على `201070804125`.

## التنصيب على Termux

```bash
pkg update -y && pkg install nodejs git unzip -y
git clone https://github.com/fkhr2444-pixel/abdo-bot.git
cd abdo-bot
unzip abdo-bot.zip
npm install --omit=dev
node index.js
```

بعد أول تشغيل هيطلب كود الربط (pairing code) — اكتبه في واتساب: الإعدادات > الأجهزة المرتبطة > ربط جهاز.

## الملفات
- `abdo-bot.zip` — كود البوت كامل (من غير ميديا، ومن غير أي مفاتيح أو داتا جروبات/أرقام ناس).

## مفاتيح API
النسخة دي مفيهاش أي مفتاح. لو عايز أوامر الذكاء الاصطناعي تشتغل، ابعت مفتاح Groq جوه البوت بالأمر:

```
.setgroq gsk_مفتاحك
```

(المفتاح بيتخزن محليًا في `keys.local.json` وده متجاهَل في git.)
