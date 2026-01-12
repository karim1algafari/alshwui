# 🚀 دليل النشر - نظام الشويع الذكي

دليل شامل لنشر التطبيق على منصات **Vercel** و **Netlify**.

---

## 📋 المتطلبات الأساسية

قبل البدء، تأكد من توفر:

- ✅ حساب على [GitHub](https://github.com) أو [GitLab](https://gitlab.com)
- ✅ مشروعك مرفوع على Git repository
- ✅ حساب على [Supabase](https://supabase.com) مع قاعدة البيانات المُعدّة
- ✅ مفتاح API من [Google AI Studio](https://makersuite.google.com/app/apikey)

---

## 🌐 النشر على Vercel

### الطريقة 1: النشر عبر واجهة Vercel (موصى بها)

#### الخطوة 1: إنشاء حساب والربط

1. اذهب إلى [vercel.com](https://vercel.com)
2. سجل دخول باستخدام حساب GitHub/GitLab
3. اضغط على **"Add New Project"**
4. اختر المستودع الخاص بك

#### الخطوة 2: إعداد المشروع

في صفحة الإعداد:

```
Framework Preset: Vite
Build Command: npm run build
Output Directory: dist
Install Command: npm install
```

#### الخطوة 3: إضافة المتغيرات البيئية

في قسم **Environment Variables**، أضف:

| المتغير | القيمة | الوصف |
|---------|--------|-------|
| `VITE_SUPABASE_URL` | `https://xaolczjmsrksqqihnlus.supabase.co` | رابط Supabase |
| `VITE_SUPABASE_ANON_KEY` | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` | مفتاح Supabase العام |
| `VITE_GEMINI_API_KEY` | `AIzaSyD...` | مفتاح Gemini AI |

> **⚠️ مهم**: احصل على هذه القيم من:
> - Supabase: [Project Settings → API](https://app.supabase.com/project/_/settings/api)
> - Gemini: [Google AI Studio](https://makersuite.google.com/app/apikey)

#### الخطوة 4: النشر

1. اضغط على **"Deploy"**
2. انتظر حتى تكتمل عملية البناء (2-5 دقائق)
3. سيتم توفير رابط للتطبيق مثل: `https://your-app.vercel.app`

### الطريقة 2: النشر عبر سطر الأوامر

```bash
# تثبيت Vercel CLI
npm install -g vercel

# تسجيل الدخول
vercel login

# النشر
vercel

# للنشر على الإنتاج
vercel --prod
```

---

## 🎯 النشر على Netlify

### الطريقة 1: النشر عبر واجهة Netlify (موصى بها)

#### الخطوة 1: إنشاء حساب والربط

1. اذهب إلى [netlify.com](https://netlify.com)
2. سجل دخول باستخدام حساب GitHub/GitLab
3. اضغط على **"Add new site"** → **"Import an existing project"**
4. اختر المستودع الخاص بك

#### الخطوة 2: إعداد البناء

في صفحة الإعداد:

```
Build command: npm run build
Publish directory: dist
```

#### الخطوة 3: إضافة المتغيرات البيئية

اذهب إلى **Site settings → Environment variables** وأضف:

```
VITE_SUPABASE_URL=https://xaolczjmsrksqqihnlus.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key_here
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

#### الخطوة 4: النشر

1. اضغط على **"Deploy site"**
2. انتظر حتى تكتمل عملية البناء
3. سيتم توفير رابط للتطبيق مثل: `https://your-app.netlify.app`

### الطريقة 2: النشر عبر سطر الأوامر

```bash
# تثبيت Netlify CLI
npm install -g netlify-cli

# تسجيل الدخول
netlify login

# النشر
netlify deploy

# للنشر على الإنتاج
netlify deploy --prod
```

---

## 🔧 إعداد الدومين المخصص

### على Vercel

1. اذهب إلى **Project Settings → Domains**
2. اضغط على **"Add Domain"**
3. أدخل اسم النطاق الخاص بك
4. اتبع التعليمات لتحديث DNS records

### على Netlify

1. اذهب إلى **Site settings → Domain management**
2. اضغط على **"Add custom domain"**
3. أدخل اسم النطاق الخاص بك
4. اتبع التعليمات لتحديث DNS records

---

## 🔄 التحديثات التلقائية

كلا المنصتين تدعمان **النشر التلقائي**:

- ✅ عند عمل `git push` للفرع الرئيسي، سيتم النشر تلقائياً
- ✅ يمكنك تفعيل **Preview Deployments** لمراجعة التغييرات قبل الدمج
- ✅ يتم إنشاء رابط معاينة لكل Pull Request

---

## 🐛 حل المشاكل الشائعة

### مشكلة: فشل البناء (Build Failed)

**الحل:**
```bash
# اختبر البناء محلياً أولاً
npm run build

# تحقق من الأخطاء في Terminal
```

### مشكلة: صفحة بيضاء بعد النشر

**الأسباب المحتملة:**
1. ❌ المتغيرات البيئية غير مضافة
2. ❌ خطأ في مسار الملفات

**الحل:**
- تحقق من إضافة جميع المتغيرات البيئية
- افتح Console في المتصفح وتحقق من الأخطاء

### مشكلة: خطأ 404 عند التنقل

**الحل:**
- تأكد من وجود ملف `vercel.json` أو `netlify.toml` في المشروع
- هذه الملفات موجودة بالفعل وتحتوي على إعدادات SPA الصحيحة

### مشكلة: بطء التحميل

**الحل:**
- تأكد من تفعيل Caching (موجود في الإعدادات الحالية)
- استخدم CDN للصور الكبيرة
- قلل حجم الحزم باستخدام code splitting

---

## 📊 مراقبة الأداء

### Vercel Analytics

1. اذهب إلى **Analytics** في لوحة التحكم
2. فعّل **Web Analytics** (مجاني)
3. راقب:
   - عدد الزوار
   - سرعة التحميل
   - معدل الارتداد

### Netlify Analytics

1. اذهب إلى **Analytics** (خدمة مدفوعة)
2. أو استخدم Google Analytics مجاناً

---

## 🔐 الأمان

### نصائح مهمة:

- ✅ **لا تشارك** المتغيرات البيئية علناً
- ✅ استخدم `.env.local` للتطوير المحلي
- ✅ تأكد من إضافة `.env` إلى `.gitignore`
- ✅ قم بتدوير مفاتيح API بشكل دوري
- ✅ فعّل **HTTPS** (مفعّل تلقائياً على كلا المنصتين)

---

## 📝 قائمة التحقق النهائية

قبل النشر، تأكد من:

- [ ] تم اختبار التطبيق محلياً (`npm run build` و `npm run preview`)
- [ ] تم رفع جميع التغييرات على Git
- [ ] تم إضافة جميع المتغيرات البيئية
- [ ] تم اختبار قاعدة البيانات والاتصال بـ Supabase
- [ ] تم اختبار Gemini AI integration
- [ ] تم مراجعة إعدادات الأمان

---

## 🆘 الدعم

إذا واجهت أي مشاكل:

1. **Vercel**: [Documentation](https://vercel.com/docs) | [Support](https://vercel.com/support)
2. **Netlify**: [Documentation](https://docs.netlify.com) | [Support](https://www.netlify.com/support/)
3. **Supabase**: [Documentation](https://supabase.com/docs) | [Discord](https://discord.supabase.com)

---

## 🎉 تهانينا!

تطبيقك الآن جاهز للنشر على الإنترنت! 🚀

**روابط سريعة:**
- 🔗 [نشر سريع على Vercel](https://vercel.com/new)
- 🔗 [نشر سريع على Netlify](https://app.netlify.com/start)
