# مافيا الفرسان

<div dir="ltr">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

</div>

🌐 [English](README.md)

لعبة مافيا تعمل داخل المتصفح بلا إنترنت وعلى جهاز واحد يتنقّل بين اللاعبين، بلا حكم: التطبيق يوزّع الأدوار السرية ويدير الليل والنقاش والتصويت وشروط الفوز.

**[افتح النسخة الحية](https://mohamedalnatsh.github.io/Mafia_Game/)**

---

## نظرة عامة

يتنقّل جهاز واحد بين اللاعبين. كل لاعب يفتح بطاقة دوره بحركة قلب ثلاثية الأبعاد، ينفّذ دوره في الليل ثم يمرّر الجهاز. التطبيق يحفظ حالة اللعبة والمؤقتات والنقاط، فتستطيع المجموعة اللعب دون مدير يقرأ السكربت. الواجهة بهوية ملكية داكنة (كريمسون وذهبي) بالعربية والإنجليزية، واللعبة قابلة للتثبيت كتطبيق يعمل دون اتصال.

## المميزات

- **٢٠ دوراً**: المافيا، العراب (سيد الظلال)، الجاسوس الملكي، المشعوذ (المحرّف)، السفاح المنفرد، القناص الملكي، الساحرة الكيميائية، الحارس الشخصي، طبيب الطاعون، العقيد الحاكم، المحقق الإمبراطوري، صياد الوحوش، العمدة، كيوبيد، المجنون الأبله، المهرج، الجلاد، الانتحاري المتمرد، النسّاخ، والمواطن الشريف، ولكل دور بطاقة وصورة خاصة.
- **ترتيب الجلسة الدائري** ليمرّر الجهاز باتجاه عقارب الساعة دون التباس في الأدوار.
- **كشف الدور ببطاقة ثلاثية الأبعاد** بهيئة «وثيقة سرية».
- **دورة ليل ونهار كاملة**: شاشات أفعال الليل، نتيجة الصباح، مؤقت النقاش، التصويت، الإعدام والحسم.
- **أحداث عشوائية** و**محرك صوت** لانتقالات الليل والتصويت.
- **استعادة الجلسة**: اللعبة الجارية تُحفظ في `localStorage`، فلا ينتهي الدور بتحديث الصفحة أو قفل الشاشة.
- **جدول نتائج دائم**: الانتصارات والخسائر والنقاط ونتيجة كل دور تُحفظ بين الجلسات.
- **عربية وإنجليزية** بزر تبديل، مع زر تثبيت وservice worker للعب دون اتصال.

## التقنيات المستخدمة

| المجال | التقنيات |
| :--- | :--- |
| البنية | HTML5 |
| التنسيق | CSS3 (Grid وFlexbox وتحويلات ثلاثية الأبعاد ومتغيّرات CSS) |
| المنطق | JavaScript ES6+ مقسّم إلى وحدات داخل `js/` |
| الحالة | Web Storage (`localStorage`) |
| العمل دون اتصال | Service worker وملف manifest (تطبيق قابل للتثبيت) |
| الاستضافة | GitHub Pages |

## لقطات الشاشة

![شاشة البداية](imges/Start_menu.png)

بطاقات الأدوار في مجلد `imges/` (`card_*.webp`).

## التشغيل والإعداد

لا خطوة بناء ولا مكتبات. استنسخ المستودع:

```bash
git clone https://github.com/mohamedalnatsh/Mafia_Game.git
cd Mafia_Game
```

افتح `index.html` في المتصفح، أو شغّل سيرفراً محلياً:

```bash
python -m http.server 8000
```

ثم افتح <http://localhost:8000>.

## طريقة الاستخدام

1. اختر عدد اللاعبين ومجموعة الأدوار.
2. مرّر الجهاز ليدور كل لاعب على بطاقته ويقرأ دوره.
3. اتبع تعليمات الليل، ثم الصباح ومؤقت النقاش والتصويت.
4. يتحقق التطبيق من شروط الفوز ويسجّل النتيجة في جدول النتائج.

## ملاحظات

اللعبة مبنية لجهاز واحد يتنقل بين اللاعبين، فلا تحتاج حسابات ولا اتصالاً ولا خادماً. أضفها إلى الشاشة الرئيسية للعب دون إنترنت.

## هيكل المشروع

```text
Mafia_Game/
├── index.html              # شاشات الإعداد والليل والنهار والتصويت والنتائج
├── css/                    # الأساس والمكوّنات والنوافذ وبطاقات الأدوار
├── js/
│   ├── config_state.js     # إعدادات اللعبة القابلة للتعديل
│   ├── roles_data.js       # تعريف الأدوار وتوازنها
│   ├── localization_data.js
│   ├── player_setup.js     # عدد اللاعبين وترتيب الجلسة
│   ├── role_distribution.js
│   ├── night_phase_entry.js وnight_actions.js وnight_core_logic.js
│   ├── morning_phase.js
│   ├── day_discussion_ui.js وvoting_phase.js
│   ├── game_phases.js وgame_settlement.js وvictory_actions.js
│   ├── random_events.js وscoring_badges.js وstats_ui.js
│   ├── session_state.js وsession_restore.js
│   ├── audio_engine.js وtimers_audio.js
│   └── pwa_handler.js وui_modals.js وui_templates.js وmain_entry.js
├── imges/                  # بطاقات الأدوار وشاشة البداية وأيقونات التطبيق
├── manifest.json
├── sw.js                   # تخزين مؤقت للعمل دون اتصال
└── generate-icons.html     # أداة لإعادة توليد أيقونات التطبيق
```

## المؤلف

**محمد عبد النبي (النتشة)**، مطوّر واجهات أمامية وبرمجيات.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- الموقع الشخصي: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- البريد: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## الترخيص

المستودع لا يحتوي على ملف ترخيص. راجع المؤلف قبل إعادة استخدام الكود.
