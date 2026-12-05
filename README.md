# Bot Sharding Manager

> A ready sharding manager file to run your bot across several processes. Discord requires sharding at 2,500 servers, and the shard count is chosen automatically.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/sharding-manager)

**Language:** JavaScript  
`Discord` `Discord.js` `Sharding` `Scaling` `Large Bots` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `sharder.js` file next to your bot file `bot.js` (change the name if yours differs)
2. Put the token in the `TOKEN` environment variable
3. Run `node sharder.js` instead of `node bot.js`. You only need this when your bot approaches 2,500 servers

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `sharder.js` بجانب ملف البوت `bot.js` (غيّر الاسم لو ملفك مختلف)
2. ضع التوكن في متغير البيئة `TOKEN`
3. شغّل `node sharder.js` بدل `node bot.js`. ما تحتاجه إلا لما يقارب بوتك 2500 سيرفر

## 💻 Code

See [`sharder.js`](sharder.js).

## 📝 بالعربي

**كود تقسيم البوت إلى شاردات (Sharding)**

ملف مدير الشاردات الجاهز لتشغيل بوتك على عدة عمليات. ديسكورد تلزم بالشاردات عند 2500 سيرفر، والرقم يتحدد تلقائياً.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/sharding-manager/releases)
