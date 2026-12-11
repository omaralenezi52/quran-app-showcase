# 📖 تطبيق القرآن · Quran App

> تطبيق إسلامي متكامل: مصحف بنص **محقّق السلامة ببصمة رقمية**، وتلاوات بتحميل للاستماع بدون إنترنت، ومواقيت الصلاة والقبلة، والأذكار، والتسبيح، ومتابعة الحفظ، مع نظام إشعارات هجين يشتغل حتى بدون إنترنت.

> 🔒 **الكود المصدري خاص.** هذا المستودع يشرح المشروع تقنيًا فقط.

---

## 📌 المبدأ الأساسي: سلامة النص أولًا

في أي تطبيق قرآن، **خطأ واحد في حرف غير مقبول**. لذلك بُني الباك إند على طبقة تحقق صارمة، وما يدخل نص للنظام إلا بعد المرور عليها.

---

## 🏗️ المعمارية

```
┌──────────────── التطبيق (React 19 + Vite + TS) ────────────────┐
│  Tabs: المصحف · الصلاة · الأذكار · التسبيح · الحفظ · اللوحة     │
│  lib/api.ts (cache-first) · audioStore.ts · notifications.ts    │
│  prayerSettings.ts · stats.ts                                   │
│                    ▼ Capacitor ▼                                │
│                 iOS Native (Swift)                               │
└───────────────────────────┬─────────────────────────────────────┘
                            │ REST API v1
┌───────────────────────────▼─────────────────────────────────────┐
│                     Django + DRF Backend                         │
│  quran_canon.py ── الثوابت القانونية + التحقق                     │
│  prayer.py      ── حساب المواقيت + القبلة (adhanpy)               │
│  push.py        ── FCM                                           │
│  dashboard_views ── لوحة الإدارة                                 │
│  management/    ── import_quran_text · verify_quran ·            │
│                    import_reciter · import_adhan · seed_cities · │
│                    seed_notifications · send_due_notifications   │
└──────────────────────────────────────────────────────────────────┘
          PostgreSQL · Media (الصوت والأذان) · R2/S3 (لاحقًا)
```

---

## 🧩 الوحدات بالتفصيل

### 1) نص القرآن والتحقق من سلامته: `quran_canon.py`

**الاستيراد** (`import_quran_text`) يمر بأربع مراحل:
1. **التحقق من الأعداد القانونية:** عدد آيات كل سورة ثابت ومعروف (رواية حفص، المصحف المدني)، وأي اختلاف يُرفض فورًا. الإجمالي **114 سورة / 6236 آية**.
2. **فصل البسملة:** إزالة البسملة من بداية الآية الأولى في كل سورة ما عدا الفاتحة (اللي البسملة فيها آية) وسورة التوبة (اللي ما فيها بسملة)، عشان تُعرض كعنوان مستقل.
3. **التطبيع العربي** للمقارنة: توحيد أشكال الحروف والتشكيل.
4. **بصمة SHA-256** للنص كاملًا.

**التدقيق المستمر** (`verify_quran`): الأعداد القانونية + **فحص نقطي** لآيات مرجعية معروفة + مطابقة البصمة. أي تغيير غير مقصود في القاعدة يُكتشف فورًا.

### 2) التلاوات: `import_reciter`
- استيراد القرّاء وتلاواتهم من مصدر **mp3quran**.
- **وضعان:**
  - **Reference:** الروابط تشير للمصدر الأصلي، بدون تخزين.
  - **Download:** تنزيل الملفات وتخزينها وخدمتها من سيرفرنا، مع إمكانية تحديد سور معينة.
- يدعم اختيار **المصحف** عند تعدد الروايات للقارئ الواحد.
- حاليًا: ياسر الدوسري وماهر المعيقلي، **228 تلاوة**.

**في التطبيق** (`audioStore.ts`): شاشة تحميلات تدير الملفات محليًا، مع مفتاح فريد لكل تلاوة (القارئ + السورة) وعرض المساحة المستخدمة، فيشتغل الاستماع **بدون إنترنت**.

### 3) مواقيت الصلاة والقبلة: `prayer.py`
- الحساب على الباك إند عبر **adhanpy**، بطرق حساب متعددة قابلة للاختيار، والافتراضية **أم القرى**.
- بحث المدن، مع تهيئة 20 مدينة أساسية (`seed_cities`).
- **جدول لعدة أيام** دفعة وحدة، يُخزّن محليًا في التطبيق فيشتغل بدون إنترنت.
- **اتجاه القبلة** محسوب من إحداثيات المدينة.
- ملفات **الأذان** تُستورد وتُخزّن (`import_adhan`).

### 4) الإشعارات الهجينة
تصميم على طبقتين، يضمن أن التذكيرات الأساسية **ما تفشل أبدًا**:

| الطبقة | المصدر | تشتغل بدون إنترنت؟ | أمثلة |
|---|---|---|---|
| **محلية أساسية** | `notifications.ts` داخل التطبيق | ✅ دائمًا | الصلاة، أذكار الصباح والمساء، الورد، الصدقة، القيام |
| **ديناميكية من الباك إند** | `NotificationSchedule` | ✅ بعد أول مزامنة | الكهف يوم الجمعة، صيام الاثنين والخميس، دعاء ثلث الليل |
| **Push من السيرفر** | FCM + `send_due_notifications` | ❌ | إشعارات فورية من الإدارة |

- التطبيق يجلب الجدول الفعّال من الباك إند ويخزنه محليًا، ثم يدمجه مع التذكيرات الأساسية. **أي تذكير جديد يُضاف من لوحة الإدارة يظهر تلقائيًا** بدون تحديث للتطبيق.
- تسجيل الأجهزة (`POST /devices`) لإرسال Push.
- أمر `send_due_notifications` يشتغل كل دقيقة (Cron أو Celery Beat)، وفيه نافذة زمنية ووضع تجريبي `--dry-run`.

### 5) الأذكار والتسبيح والحفظ
- **الأذكار:** أذكار الصباح والمساء وغيرها مع عدّاد لكل ذكر.
- **التسبيح:** مسبحة رقمية.
- **الحفظ:** متابعة تقدم الحفظ.
- **لوحة المتابعة:** إحصائيات الاستخدام والإنجاز (`stats.ts`).

### 6) طبقة الاتصال: `api.ts` (Cache-First)
كل البيانات (النص، القرّاء، المواقيت) تُقرأ **من الكاش المحلي أولًا**، ويحدّثها التطبيق من الباك إند في الخلفية. النتيجة فتح فوري، وتجربة كاملة بدون إنترنت.

---

## 📡 الـ API (v1)

| Method | Path | الوصف |
|---|---|---|
| GET | `/manifest` | نسخة المحتوى وملخّصه (لمعرفة متى يحتاج التطبيق يحدّث كاشه) |
| GET | `/surahs` | قائمة السور |
| GET | `/surahs/<n>/ayahs` | نص سورة كاملة |
| GET | `/reciters` | القرّاء |
| GET | `/reciters/<slug>/tracks` | روابط تلاوات القارئ |
| GET | `/cities?q=` | بحث المدن |
| GET | `/prayer-times?city=&days=&method=&from=` | جدول المواقيت + القبلة |
| POST | `/devices` | تسجيل جهاز |
| GET | `/notifications/schedule` | جدول الإشعارات الفعّال |

**الـ Manifest** يحمل نسخة المحتوى، فالتطبيق يعرف متى يحتاج يحدّث بدل ما يعيد تنزيل كل شيء.

---

## 🗺️ حالة المشروع

- [x] أساس الباك إند (Django + DRF + النماذج + لوحة الإدارة)
- [x] نص القرآن: استيراد وتحقق، 114 سورة / 6236 آية ✅
- [x] القرّاء والصوت: 228 تلاوة ✅
- [x] ربط التطبيق + Offline (cache-first) ✅
- [x] الصلاة والقبلة: 20 مدينة، حساب بالباك إند ✅
- [x] الإشعارات الهجينة + FCM ✅
- [ ] التغليف النهائي (Capacitor) + النشر + تخزين الصوت على R2/S3

---

## 🛠️ التقنيات

| الطبقة | التقنيات |
|---|---|
| Frontend | React 19 · Vite 8 · TypeScript · Tailwind CSS 4 |
| Mobile | Capacitor · iOS (Swift) |
| Backend | Python · Django · Django REST Framework |
| Prayer | adhanpy |
| Integrity | SHA-256 · Canonical verse counts |
| Notifications | FCM · Local Notifications · Cron / Celery Beat |
| Database | PostgreSQL (الإنتاج) · SQLite (التطوير) |
| DevOps | Railway · CranL · Procfile |

---

## 🇬🇧 English Summary

An **all-in-one Islamic app** with a React 19 + Capacitor client and a Django REST backend.

**Text integrity first:** the import validates canonical verse counts per surah (Hafs, Madani Mushaf, 114 surahs / 6236 ayahs), separates the Basmala (with the correct handling of Al-Fatiha and At-Tawbah), normalizes Arabic, and stores a SHA-256 fingerprint. `verify_quran` re-checks counts, spot-checks reference ayahs and matches the fingerprint.

**Recitations:** imported from mp3quran in reference mode or download mode, with per-surah selection and mushaf choice (228 tracks so far). Offline playback is handled by a local audio store.

**Prayer:** times and Qibla are computed server-side with adhanpy, with selectable methods and multi-day schedules cached on the device.

**Hybrid notifications:** core reminders are always local and work offline. Admin-managed schedules sync from the backend and merge locally. FCM push is sent by a cron or Celery Beat job.

**Offline-first:** a cache-first API layer and a versioned content manifest.

**Stack:** React 19 · Vite · TypeScript · Tailwind 4 · Capacitor · Django · DRF · adhanpy · FCM

---

👤 **Omar Alenezi** · [@omaralenezi52](https://github.com/omaralenezi52)
🔒 Source code is private. Contact me for a demo or code access.
