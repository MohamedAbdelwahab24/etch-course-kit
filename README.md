# باقة كورس Etch AI

بتخلي Claude Code يمشي معاك بطريقة الكورس: بالمصري، وببساطة، وخطوة خطوة.

## التسطيب

افتح الـ Terminal، واكتب الأمر الأول:

```
claude plugin marketplace add MohamedAbdelwahab24/etch-course-kit
```

وبعده الأمر التاني:

```
claude plugin install etch-course@etch
```

لو Claude Code مفتوح، اقفله وافتحه تاني. وبعدها جرّب: «أنا في درس 0.10.1».

## جواها إيه

| الـ Skill | بتشتغل لما تقول |
|---|---|
| `course` | «أنا في درس 0.8.1» |
| `explain-simply` | «يعني إيه كذا؟» |
| `start-project` | «عندي فكرة وعايز أبدأ» |
| `save-work` | «احفظ الشغل» |
| `help-ladder` | «وقفت، ومش عارف أكمّل» |

## نسخة البداية ونسخة النهاية

فولدر `track-0` فيه المشروع مرتين:

- `start`: أول صفحة، زي ما خلصت في الوحدة 0.6.
- `finish`: نفس الصفحة في آخر المسار 0.

عشان تجيبهم على جهازك، افتح الـ Terminal في فولدر جديد بعيد عن المشروع بتاعك، واكتب:

```
git clone https://github.com/MohamedAbdelwahab24/etch-course-kit
```

افتح `index.html` من كل فولدر، وقارن. وماتنسخش `finish` فوق المشروع بتاعك.

## ملاحظات

النسخة 0.2.1 فيها أسامي دروس الكورس كلها: 201 درس في 5 مسارات. الخطوات نفسها في صفحة كل درس.

عندك نسخة أقدم؟ اكتب:

```
claude plugin marketplace update etch
claude plugin update etch-course@etch
```

الباقة نفسها ملفات كلام بس: مابتشغّلش برامج، ومابتبعتش أي حاجة لحد.
