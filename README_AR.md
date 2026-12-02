<div dir="rtl">

# Firefighting Robot — Graduation Project

[![CI](https://github.com/Alqudimi/firefighting-robot/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/firefighting-robot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/firefighting-robot/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/firefighting-robot?style=social)](https://github.com/Alqudimi/firefighting-robot/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/firefighting-robot)](https://github.com/Alqudimi/firefighting-robot/issues)

**روبوت إطفاء حرائق بأردوينو: تقرير مشروع كامل وكود ومخططات**

Arduino-based DIY firefighting robot: full project report, code, and diagrams

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

تقرير مشروع روبوت إطفاء الحرائق: DIY fire-fighting robot based on Arduino — full graduation report (executive summary through future work), Arduino code (FireFighterRobot.ino), flowchart, and Wokwi-style diagrams. Team project by Abdulaziz Alqudimi and colleagues.

**Firefighting Robot — Graduation Project** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **hardware** وهو من نوع **research**.

**التقنيات المستخدمة:** Arduino (C++) · Flame sensors · Motor drivers · Wokwi simulation

## الميزات الرئيسية

- روبوت autonomous بكشف وإطفاء ذاتي للحرائق
- تقرير مشروع كامل: متطلبات وتصميم عتادي وبرمجي ومنهجية ونتائج
- الكود المصدري في FireFighterRobot.ino
- مخططات تدفق وتوصيل PNG
- مشروع فريق من خمسة طلاب

## كيف يعمل

The robot samples flame sensors, navigates toward detected fire, and activates an extinguisher — the report covers requirements, design, methodology, results, and future work in Arabic.

## البدء السريع

### المتطلبات

- بيئة Arduino IDE (أو arduino-cli)
- لوحة أردوينو (يُنصح بـUno)

### التثبيت

```bash
# Arduino IDE: open FireFighterRobot.ino and upload
```

### الاستخدام

```bash
# see Readme.md for the full project report
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `FireFighterRobot.ino` | Robot firmware |
| `Readme.md` | Full 26KB project report (Arabic) |
| `flowchart.png` | Logic flowchart |
| `docs/PROJECT_DOCUMENTATION.md` | Short doc |
| `images` | Design renders |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
