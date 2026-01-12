# 🌟 نظام الشويع الذكي - Smart Finance AI ERP

<div align="center">

[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/YOUR_REPO)
[![Netlify](https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=for-the-badge&logo=netlify)](https://app.netlify.com/start/deploy?repository=https://github.com/YOUR_USERNAME/YOUR_REPO)
[![License](https://img.shields.io/badge/License-Private-red?style=for-the-badge)](LICENSE)

**نظام محاسبة ذكي متكامل لإدارة وكالات القات مدعوم بالذكاء الاصطناعي**

[🚀 دليل النشر](DEPLOYMENT.md) • [📖 التوثيق](#-المميزات) • [🐛 الإبلاغ عن مشكلة](#)

</div>

---

## 📋 نظرة عامة

نظام الشويع الذكي هو تطبيق ويب سحابي متكامل لإدارة العمليات المحاسبية والمالية لوكالات القات في اليمن. يتميز بواجهة عربية كاملة، دعم الأوامر الصوتية، وتكامل مع الذكاء الاصطناعي لتحليل البيانات والتنبؤات.

## ✨ المميزات

- 💰 **إدارة مالية شاملة**: متابعة المبيعات، المشتريات، المصروفات، والديون
- 📊 **تقارير ذكية**: تحليلات مدعومة بالذكاء الاصطناعي باستخدام Google Gemini
- 🎤 **أوامر صوتية**: تحكم كامل بالنظام عبر الصوت
- 📱 **متوافق مع الجوال**: تصميم متجاوب يعمل على جميع الأجهزة
- 🌙 **الوضع الليلي**: دعم كامل للثيم الفاتح والداكن
- ☁️ **سحابي بالكامل**: بيانات آمنة ومتزامنة عبر جميع الأجهزة
- 🔐 **آمن**: مصادقة متقدمة وتشفير للبيانات

## 🛠️ التقنيات المستخدمة

- **Frontend**: React 19 + TypeScript + Vite
- **UI**: TailwindCSS + Custom Components
- **Database**: Supabase (PostgreSQL)
- **AI**: Google Gemini AI
- **Charts**: Recharts
- **Validation**: Zod

## 🚀 التشغيل المحلي

### المتطلبات

- Node.js 20 أو أحدث
- npm أو yarn

### خطوات التشغيل

1. **استنساخ المشروع**
   ```bash
   git clone <repository-url>
   cd وكاله_الشويع_مرفوع
   ```

2. **تثبيت الحزم**
   ```bash
   npm install
   ```

3. **إعداد المتغيرات البيئية**
   ```bash
   # انسخ ملف .env.example إلى .env.local
   cp .env.example .env.local
   
   # عدّل الملف وأضف مفاتيح API الخاصة بك
   ```

4. **تشغيل التطبيق**
   ```bash
   npm run dev
   ```

5. **افتح المتصفح**
   ```
   http://localhost:3000
   ```

## 📦 البناء للإنتاج

```bash
# بناء التطبيق
npm run build

# معاينة البناء
npm run preview
```

## 🌐 النشر

للحصول على دليل شامل لنشر التطبيق على **Vercel** أو **Netlify**، راجع:

📖 **[دليل النشر الكامل](DEPLOYMENT.md)**

### نشر سريع

<div align="center">

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

</div>

## 📁 هيكل المشروع

```
وكاله_الشويع_مرفوع/
├── components/          # مكونات React
├── services/           # خدمات API والاتصال بقاعدة البيانات
├── context/            # React Context للحالة العامة
├── hooks/              # Custom React Hooks
├── public/             # الملفات الثابتة
├── types.ts            # تعريفات TypeScript
├── schemas.ts          # Zod validation schemas
├── vercel.json         # إعدادات Vercel
├── netlify.toml        # إعدادات Netlify
└── DEPLOYMENT.md       # دليل النشر

```

## 🔐 المتغيرات البيئية

المتغيرات المطلوبة (راجع `.env.example` للتفاصيل):

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_GEMINI_API_KEY=your_gemini_api_key
```

## 📝 الترخيص

هذا المشروع خاص ومملوك لوكالة الشويع. جميع الحقوق محفوظة.

## 🤝 المساهمة

هذا مشروع خاص. للاستفسارات، يرجى التواصل مع المطور.

---

<div align="center">

**صُنع بـ ❤️ في اليمن**

نسخة 3.1.0

</div>
