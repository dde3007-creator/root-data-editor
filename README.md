<div dir="rtl">

# RoOt Data Editor

**أداة تحرير وتوسيم مجموعات البيانات** — مطوَّرة بواسطة فريق احد اعضاء **المركز الوطني العراقي للذكاء الاصطناعي**

تتيح هذه الأداة تحميل ملفات البيانات النصية والصوتية والمرئية وتحريرها وتصديرها بصيغ متعددة، مع دعم كامل للغة العربية واتجاه RTL.

</div>

---

## Features / المميزات

| Feature | الوصف |
|---|---|
| **Text Editor** | تحرير مجموعات البيانات النصية (محادثات، تعليمات، ...) |
| **Audio Editor** | مراجعة وتوسيم البيانات الصوتية مع تشغيل مباشر |
| **Visual Editor** | مراجعة وتوسيم البيانات المرئية مع تكبير وتحريك الصور |
| **Multi-format** | JSON · JSONL · CSV · ShareGPT · OpenAI · Alpaca · Llama · Mistral |
| **RTL Support** | دعم كامل للغة العربية واتجاه RTL |
| **Themes** | 12 ثيم مختلف (فاتح وداكن) |
| **Virtual Scroll** | تشغيل سلس لمجموعات تتجاوز المليون عنصر |

---

## Installation / التثبيت

```bash
# 1. استنسخ المستودع
git clone https://github.com/YOUR_USERNAME/root-data-editor.git
cd root-data-editor

# 2. ثبّت الاعتماديات
npm install

# 3. شغّل وضع التطوير
npm run dev
```

افتح المتصفح على: **http://localhost:3000**

---

## Usage / طريقة الاستخدام

### محرر النصوص (Text Editor)
1. اسحب وأفلت ملف البيانات (JSON / JSONL / CSV) في منطقة التحميل
2. حرِّر الحقول وأضف أو احذف الرسائل
3. اضغط **Export** لتصدير البيانات بالصيغة المطلوبة

### محرر الصوت (Audio Editor)
1. حمِّل ملف البيانات (metadata CSV/JSON) من الزون الأيسر
2. حمِّل مجلد الملفات الصوتية (WAV / MP3 / FLAC) من زر **Load Audio Folder**
3. راجع كل مقطع واضغط **Save** للانتقال للتالي — اختصار: `Ctrl+Enter`

### محرر الصور (Visual Editor)
1. حمِّل ملف البيانات من الزون الأيسر
2. حمِّل مجلد الصور من زر **Load Images Folder**
3. استخدم عجلة الماوس للتكبير، واسحب الصورة للتحريك

### اختصارات لوحة المفاتيح
| المفتاح | الإجراء |
|---|---|
| `Ctrl+Enter` | حفظ والانتقال للعنصر التالي |
| `↑ / ↓` | التنقل بين العناصر |
| `Ctrl+Z` | تراجع |

---

## Tech Stack

- **Next.js 16** — App Router + Turbopack
- **TypeScript** — Strict mode
- **Tailwind CSS v4**
- **Framer Motion** — Animations
- **Zustand + Immer** — State management
- **WaveSurfer.js** — Audio waveform
- **PapaParse** — CSV parsing

---

<div dir="rtl">

## المركز الوطني العراقي للذكاء الاصطناعي

طُوِّرت هذه الأداة لدعم جهود بناء مجموعات بيانات اللغة العربية وتوسيمها.

</div>
