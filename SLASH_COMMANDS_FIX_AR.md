# 🔧 حل مشكلة السلاش كوماند - Slash Commands Fix

## المشكلة: السلاش كوماند مش ظاهرة في Discord

### ✅ الحل السريع (5 دقائق)

#### الخطوة 1: تأكد من الصلاحيات في Discord Developer Portal

1. افتح https://discord.com/developers/applications
2. اختر البوت بتاعك
3. روح على تاب **"Bot"**
4. انزل تحت لحد **"Privileged Gateway Intents"**
5. تأكد إن دول شغالين:
   - ✅ **Message Content Intent**
   - ✅ **Server Members Intent**
   - ✅ **Presence Intent**
6. اضغط **"Save Changes"**

#### الخطوة 2: تأكد من رابط الدعوة

1. روح على تاب **"OAuth2"** → **"URL Generator"**
2. اختار الصلاحيات دي:
   
   **Scopes:**
   - ✅ `bot`
   - ✅ `applications.commands` ← **مهم جداً!**
   
   **Bot Permissions:**
   - ✅ Send Messages
   - ✅ Embed Links
   - ✅ Use Slash Commands
   - ✅ Read Message History
   - ✅ Add Reactions

3. انسخ الرابط وافتحه في المتصفح
4. **اطرد البوت من السيرفر الأول**
5. استخدم الرابط الجديد لدعوة البوت تاني

#### الخطوة 3: شغل البوت واعمل Sync يدوي

1. شغل البوت:
```bash
python main.py
```

2. في Discord، اكتب الكومند دي (بدون سلاش):
```
!sync
```

3. لازم تكون Owner للبوت عشان الكومند تشتغل
4. هتشوف رسالة: ✅ Synced X slash commands!

#### الخطوة 4: استنى وتأكد

- السلاش كوماند هتظهر **فوراً** في السيرفر بتاعك
- لو مظهرتش، جرب:
  - اعمل Restart للـ Discord
  - اطلع من السيرفر وادخل تاني
  - استنى 5 دقائق

---

## 🔍 حلول إضافية

### الحل 1: استخدم كومند عادي للسينك

إذا `!sync` مشتغلتش، جرب دي:

1. افتح ملف `main.py`
2. ابحث عن السطر دي:
```python
owner_ids=self.load_config().get('owner_ids', [])
```

3. غيرها لـ:
```python
owner_ids=[YOUR_DISCORD_ID]  # حط الـ ID بتاعك
```

4. عشان تعرف الـ ID بتاعك:
   - افتح Discord
   - روح Settings → Advanced → شغل "Developer Mode"
   - كليك يمين على اسمك → Copy User ID

### الحل 2: Sync تلقائي لكل سيرفر

البوت الجديد بيعمل sync تلقائي لكل سيرفر لما يشتغل!

فقط:
1. شغل البوت: `python main.py`
2. شوف الـ logs هتلاقي:
```
✓ Synced commands to guild: Your Server Name
```

### الحل 3: لو لسه مظهرتش

جرب تطرد البوت وتدعوه تاني بالطريقة دي:

1. اطرد البوت من السيرفر
2. استخدم الرابط دي (غير الـ CLIENT_ID):
```
https://discord.com/api/oauth2/authorize?client_id=YOUR_BOT_CLIENT_ID&permissions=274878294080&scope=bot%20applications.commands
```

3. `YOUR_BOT_CLIENT_ID` = البوت ID من Developer Portal
4. ادعي البوت للسيرفر
5. شغل البوت: `python main.py`

---

## 📱 اختبار سريع

بعد ما تعمل الخطوات، جرب:

1. في Discord، اكتب `/` (سلاش)
2. المفروض تشوف قائمة السلاش كوماند
3. ابحث عن اسم البوت بتاعك
4. جرب `/help`

### السلاش كوماند المتاحة:

**Quiz Commands:**
- `/quiz` - ابدأ الكويز
- `/answer` - جاوب على السؤال
- `/leaderboard` - شوف اللوحة
- `/quizstop` - وقف الكويز

**DM Commands (للأدمن فقط):**
- `/dm` - ابعت رسالة خاصة
- `/dmembed` - ابعت embed
- `/dmall` - ابعت للكل
- `/dmhistory` - شوف التاريخ
- `/dmstats` - احصائيات

**Utility Commands:**
- `/help` - المساعدة
- `/ping` - السرعة
- `/info` - معلومات البوت
- `/serverinfo` - معلومات السيرفر
- `/userinfo` - معلومات المستخدم
- `/avatar` - الصورة الشخصية

---

## ⚠️ ملاحظات مهمة

### 1. الـ Global Sync يأخذ وقت
- السينك العالمي (Global) يأخذ **حتى ساعة**
- لكن السينك للسيرفر المحدد **فوري**
- البوت الجديد بيعمل sync للسيرفر مباشرة ✅

### 2. صلاحيات البوت
تأكد إن البوت عنده الصلاحيات دي في السيرفر:
- Use Slash Commands
- Send Messages
- Embed Links

### 3. Developer Mode
لازم تشغل Developer Mode في Discord عشان تشوف الـ IDs

---

## 🆘 لسه فيه مشكلة؟

### جرب الخطوات دي بالترتيب:

1. ✅ تأكد من Intents في Developer Portal
2. ✅ اطرد البوت وادعيه تاني بـ `applications.commands` scope
3. ✅ شغل البوت واكتب `!sync`
4. ✅ استنى 5 دقائق
5. ✅ اعمل restart للـ Discord
6. ✅ جرب `/help`

### شوف الـ Logs

افتح ملف `bot.log` وشوف الرسائل:

**لو شفت:**
```
✓ Synced commands to guild: Your Server
```
يبقى كل حاجة تمام! السلاش كوماند المفروض تظهر.

**لو شفت:**
```
✗ Failed to sync
```
يبقى فيه مشكلة في الصلاحيات.

---

## 💡 نصائح

1. **للتجربة السريعة**: استخدم `!sync` بعد كل تشغيل
2. **للسيرفرات الكبيرة**: السينك التلقائي هيشتغل
3. **لو عندك مشاكل**: اطرد البوت وادعيه تاني
4. **اصبر شوية**: أول مرة ممكن تأخذ دقائق

---

## ✅ الحل النهائي المضمون

إذا جربت كل حاجة ولسه مفيش فايدة:

```bash
# 1. احذف البوت من السيرفر
# 2. روح Developer Portal
# 3. استخدم الرابط دي بس بدل YOUR_CLIENT_ID بـ ID البوت:

https://discord.com/api/oauth2/authorize?client_id=YOUR_CLIENT_ID&permissions=277025508416&scope=bot%20applications.commands

# 4. ادعي البوت
# 5. شغل: python main.py
# 6. اكتب: !sync
# 7. جرب: /help
```

**مضمون 100%!** 🎯

---

**محتاج مساعدة؟** شوف ملف `README.md` للتفاصيل الكاملة!
