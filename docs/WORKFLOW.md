# Workflow الفرونت

**لكل خطوة:** Plan Mode ← راجع الخطة ← نفّذ ← جرّب "تمام لما" ← `/review` ← commit.

## 0. التجهيز
```bash
npm create vite@latest portfolio-web -- --template react-ts
cd portfolio-web
npm install
npm install tailwindcss @tailwindcss/vite react-router lucide-react react-icons zustand
npm install three @react-three/fiber @react-three/drei @react-three/rapier @marsidev/react-turnstile
npm install -D @types/three
```
حط `AGENTS.md` في الـ root، و`docs/WORKFLOW.md` ده، وانسخ الـ BRD باسم `docs/BRD.md`. ارفع على GitHub واربط Vercel.

**تمام لما:** الصفحة الفاضية تفتح على رابط Vercel.

## 1. المحتوى والهوية
> اقرا docs/BRD.md. اعمل ملفات JSON في src/data للمشاريع والمهارات والإنجازات والشهادات ببيانات مؤقتة، وظبط Tailwind v4 بـ plugin الـ Vite، وضيف ألوان وخطوط الهوية البصرية بـ @theme، واعمل layout أساسي و React Router و vercel.json فيه rewrite للـ SPA.

**تمام لما:** الألوان والخطوط ظاهرة، وإنت مليت الـ JSON ببياناتك وحطيت الـ CV في public.

## 2. Quick View
> اعمل صفحة Quick View بكل الأقسام من ملفات JSON، وزر Download CV و Contact ظاهرين طول الوقت. من غير أي كود 3D.

**تمام لما:** شكلها مظبوط على الموبايل، ومفيش أي ملف Three.js بيتحمل.

## 3. شاشة البداية
> اعمل شاشة بداية فيها اختيار Game Mode أو Quick View، وزر Quick View ظاهر من أول ثانية وأثناء التحميل.

**تمام لما:** تقدر تدخل Quick View من غير ما تستنى أي تحميل.

## 4. الربط بالباك (بعد ما الباك يبقى جاهز)
> اربط المشاريع بـ GET /projects و GET /projects/:slug، وفورم التواصل بـ POST /contact مع Turnstile. خد أشكال الـ response من Swagger. اعرض أخطاء كل خانة وحالة الإرسال، ولو الـ API وقع اعرض زر إعادة محاولة.

**تمام لما:** رسالة تجريبية توصل، والصفحة متبوظش وإنت قافل الباك.

## 5. نموذج اللعبة (مكعبات بس)
اطلب كل story لوحدها بالترتيب:
1. أرضية ومكعبات و capsule وتصادم (AV-6)
2. الحركة بالكيبورد (AV-2)
3. الكاميرا (AV-5)
4. زر E و panel واحدة (AV-7)
5. تحكم اللمس (AV-3)

> نفّذ AV-6 بس من docs/BRD.md باستخدام capsule مكان الشخصية.

**تمام لما:** كله شغال على موبايل حقيقي.

## 6. الشخصية (جهز الملف بالتوازي من بدري)
اتبع خطوات "تجهيز الملف" في الـ BRD، وبعدين:
> نفّذ AV-1 و AV-4: حمّل public/models/avatar.glb، ولو فشل اعرض capsule.

**تمام لما:** Idle و Walk و Run شغالين والانتقال ناعم.

## 7. المدينة
> استبدل المكعبات بمبنى لكل قسم من مجسمات Kenney أو Quaternius، مبنى واحد الأول.

بعدها الـ panels، وحفظ التقدم، وعداد المهمات، والخريطة الصغيرة.

**تمام لما:** العداد بيفضل محفوظ بعد الـ refresh.

## 8. لوحة التحكم
> اعمل /admin: login، وإدارة المشاريع والرسايل، ولو التوكن انتهى رجّعني لصفحة الدخول.

**تمام لما:** تضيف مشروع من اللوحة ويظهر في Quick View.

## 9. التحسين والنشر
- Quick View أقل من 2.5 ثانية على 4G
- ملفات اللعبة الأولية أقل من 8 ميجا، والشخصية أقل من 4 ميجا
- 30 إطار على الأقل على موبايل متوسط
- جرّب الموقع و WebGL مقفول
- الصوت (FR-9) لو فيه وقت
