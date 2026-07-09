# DevRef — دليل المطوّر المرجعي (Git & GitHub + Linux)

تطبيق ويب تفاعلي مبني بـ **React + Vite + Tailwind CSS** يعمل كمرجع شامل لأوامر Git وGitHub وLinux، مع شرح عربي لكل أمر، وزر نسخ سريع، وبحث ذكي فوري.

## المميزات

- 🌿 قسم **Git & GitHub** كامل: الإعداد، البدء، دورة حياة الملفات، الفروع، المستودعات البعيدة، التراجع عن الأخطاء.
- 🐧 قسم **Linux** كامل: الملفات، التحرير، الصلاحيات، العمليات والشبكة، إدارة الحزم، أدوات مطوري الويب.
- 🔍 بحث فوري يبحث في العناوين والشروحات وأوامر الكود معًا، عبر القسمين في آن واحد.
- 📋 نسخ أي أمر بضغطة زر واحدة.
- 🌙 تصميم داكن احترافي بطابع الطرفية (Terminal)، متجاوب بالكامل مع الجوال.
- 🏷️ تصنيف كل أمر حسب المستوى: مبتدئ / متوسط / متقدم.

## التشغيل محليًا

```bash
# 1. تثبيت الحزم
npm install

# 2. تشغيل بيئة التطوير
npm run dev

# 3. فتح الرابط الذي يظهر في الطرفية (عادة http://localhost:5173)
```

## البناء للإنتاج

```bash
npm run build
npm run preview   # لمعاينة نسخة الإنتاج محليًا
```

سيتم إنشاء مجلد `dist/` جاهز للرفع على أي استضافة (Vercel, Netlify, GitHub Pages...).

## هيكل المشروع

```
dev-guide/
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx                 # المكوّن الرئيسي: التبويبات + البحث
    ├── index.css                # تنسيقات عامة + خطوط
    ├── components/
    │   ├── SearchBar.jsx        # شريط البحث الذكي
    │   └── CommandCard.jsx      # بطاقة الأمر بتصميم الطرفية
    └── data/
        ├── gitCommands.js       # قاعدة بيانات أوامر Git & GitHub
        └── linuxCommands.js     # قاعدة بيانات أوامر Linux
```

## إضافة أوامر جديدة

كل أمر هو كائن (object) داخل `src/data/gitCommands.js` أو `src/data/linuxCommands.js` بهذا الشكل:

```js
{
  id: 'unique-id',
  group: 'اسم التصنيف',
  title: 'عنوان الأمر بالعربية',
  command: 'the actual command',
  description: 'شرح تفصيلي بالعربية',
  tip: 'ملاحظة اختيارية (تحذير أو نصيحة)',
  level: 'beginner' | 'intermediate' | 'advanced',
}
```

فقط أضف كائنًا جديدًا للمصفوفة وسيظهر تلقائيًا في الواجهة والبحث دون أي تعديل آخر.
