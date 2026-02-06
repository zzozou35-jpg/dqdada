# 📝 دليل إضافة أسئلة جديدة - How to Add Questions

## 📍 مكان الملف - File Location

الملف موجود في:
```
discord_bot/data/questions.json
```

## 📖 كيفية إضافة أسئلة - How to Add Questions

### طريقة إضافة سؤال جديد:

افتح ملف `data/questions.json` وأضف سؤالك بهذا الشكل:

```json
{
    "question": "سؤالك هنا؟",
    "options": ["خيار 1", "خيار 2", "خيار 3", "خيار 4"],
    "correct": 0
}
```

### ⚠️ ملاحظات مهمة:

1. **`correct`** = رقم الإجابة الصحيحة (يبدأ من 0)
   - الخيار الأول = 0
   - الخيار الثاني = 1
   - الخيار الثالث = 2
   - الخيار الرابع = 3

2. **يجب أن يكون عندك 4 خيارات دائماً**

3. **لا تنسى الفاصلة (`,`) بين الأسئلة**

---

## 🎯 أمثلة كاملة - Complete Examples

### مثال 1: سؤال بالعربي

```json
{
    "question": "ما هي أشهر لعبة في العالم حالياً؟",
    "options": ["Minecraft", "Fortnite", "PUBG", "Free Fire"],
    "correct": 0
}
```

### مثال 2: سؤال بالإنجليزي

```json
{
    "question": "Who created Minecraft?",
    "options": ["Notch", "Bill Gates", "Steve Jobs", "Elon Musk"],
    "correct": 0
}
```

### مثال 3: سؤال عن شخصية

```json
{
    "question": "من هي الشخصية الرئيسية في لعبة The Witcher؟",
    "options": ["Geralt", "Kratos", "Link", "Cloud"],
    "correct": 0
}
```

---

## 📋 نموذج جاهز للنسخ - Ready Template

### للإضافة في القسم العربي (`"arabic"`):

```json
{
    "question": "سؤالك هنا؟",
    "options": ["الخيار الأول", "الخيار الثاني", "الخيار الثالث", "الخيار الرابع"],
    "correct": 0
}
```

### للإضافة في القسم الإنجليزي (`"english"`):

```json
{
    "question": "Your question here?",
    "options": ["Option 1", "Option 2", "Option 3", "Option 4"],
    "correct": 0
}
```

---

## 🔧 كيفية التعديل - How to Edit

### الخطوة 1: افتح الملف
```bash
# على Windows
notepad data/questions.json

# على Linux/Mac
nano data/questions.json
```

### الخطوة 2: أضف سؤالك

**للأسئلة العربية:**
ابحث عن `"arabic": [` وأضف سؤالك داخل الأقواس المربعة

**للأسئلة الإنجليزية:**
ابحث عن `"english": [` وأضف سؤالك داخل الأقواس المربعة

### الخطوة 3: احفظ الملف

اضغط `Ctrl + S` (Windows) أو `Command + S` (Mac)

### الخطوة 4: أعد تشغيل البوت

```bash
# أوقف البوت (Ctrl + C)
# ثم شغله مرة أخرى
python main.py
```

---

## ✅ مثال كامل - Complete Example

```json
{
    "english": [
        {
            "question": "What year was Minecraft released?",
            "options": ["2009", "2010", "2011", "2012"],
            "correct": 0
        },
        {
            "question": "YOUR NEW QUESTION HERE?",
            "options": ["Answer 1", "Answer 2", "Answer 3", "Answer 4"],
            "correct": 1
        }
    ],
    "arabic": [
        {
            "question": "في أي عام تم إصدار لعبة ماينكرافت؟",
            "options": ["2009", "2010", "2011", "2012"],
            "correct": 0
        },
        {
            "question": "سؤالك الجديد هنا؟",
            "options": ["إجابة 1", "إجابة 2", "إجابة 3", "إجابة 4"],
            "correct": 1
        }
    ]
}
```

---

## 💡 أفكار للأسئلة - Question Ideas

### أسئلة عن الألعاب:
- ✅ تاريخ إصدار الألعاب
- ✅ الشخصيات الرئيسية
- ✅ الشركات المطورة
- ✅ أوضاع اللعب
- ✅ عملات الألعاب
- ✅ أسماء الخرائط

### أسئلة عن الشخصيات:
- ✅ من هو بطل اللعبة؟
- ✅ من هو الشرير الرئيسي؟
- ✅ ما اسم الشخصية الشهيرة؟

### أسئلة عن الشركات:
- ✅ من طور اللعبة؟
- ✅ من يملك الشركة؟
- ✅ متى تأسست الشركة؟

### أسئلة عن منصات الألعاب:
- ✅ PlayStation
- ✅ Xbox
- ✅ Nintendo
- ✅ PC Gaming

---

## ⚠️ أخطاء شائعة - Common Mistakes

### ❌ خطأ 1: نسيان الفاصلة
```json
{
    "question": "سؤال 1",
    "options": ["أ", "ب", "ج", "د"],
    "correct": 0
}  // ← يجب إضافة فاصلة هنا إذا كان هناك سؤال بعده
{
    "question": "سؤال 2",
```

### ✅ صحيح:
```json
{
    "question": "سؤال 1",
    "options": ["أ", "ب", "ج", "د"],
    "correct": 0
},  // ← الفاصلة موجودة
{
    "question": "سؤال 2",
```

### ❌ خطأ 2: رقم الإجابة خاطئ
```json
{
    "question": "ما هي الإجابة؟",
    "options": ["خطأ", "صح", "خطأ", "خطأ"],
    "correct": 1  // ← الإجابة الثانية (صح) = رقم 1 ✅
}
```

### ❌ خطأ 3: عدد الخيارات
```json
// خطأ - 3 خيارات فقط
"options": ["أ", "ب", "ج"]  // ❌

// صحيح - 4 خيارات
"options": ["أ", "ب", "ج", "د"]  // ✅
```

---

## 🎯 عدد الأسئلة الحالي - Current Questions Count

- **عربي**: 30 سؤال
- **English**: 25 سؤال

**يمكنك إضافة أسئلة غير محدودة!** ✨

---

## 🔄 تحديث الأسئلة أثناء تشغيل البوت

**ملاحظة:** إذا عدلت الأسئلة والبوت شغال، لازم تعيد تشغيله:

```bash
# في Terminal/Command Prompt
# اضغط Ctrl + C لإيقاف البوت
# ثم شغله مرة أخرى:
python main.py
```

---

## 📞 مساعدة - Help

### لو عندك مشكلة في الملف:

1. **تحقق من الصيغة**: استخدم أداة JSON Validator
   - https://jsonlint.com/

2. **نسخة احتياطية**: احتفظ بنسخة من الملف قبل التعديل

3. **ابدأ من جديد**: إذا فسد الملف، امسحه وشغل البوت - هيعمل ملف جديد تلقائياً

---

## 💻 أدوات مفيدة - Useful Tools

### محررات JSON موصى بها:
- **Visual Studio Code** - الأفضل للمبرمجين
- **Notepad++** - خفيف وسريع
- **Online JSON Editor** - https://jsoneditoronline.org/

### للتحقق من الصيغة:
- **JSON Lint** - https://jsonlint.com/

---

## 🎉 جاهز!

الآن يمكنك إضافة أسئلة غير محدودة وتخصيص الكويز كما تريد!

**ملف الأسئلة موجود في:**
```
discord_bot/data/questions.json
```

**استمتع بالتعديل!** 🎮✨
