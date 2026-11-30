![Banner](screenshots/repo_banner.png)

# سبلنتر سيل: غد باندورا — التعريب العربي الكامل
# SPLINTER CELL: PANDORA TOMORROW (GBA) — Arabic Localization

[![Release](https://img.shields.io/github/v/release/gn754061-design/splinter-cell-pandora-tomorrow-arabic?label=Download%20BPS%20Patch&color=blue)](https://github.com/gn754061-design/splinter-cell-pandora-tomorrow-arabic/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-GBA-informational.svg)]()
[![Language: Arabic](https://img.shields.io/badge/Language-Arabic%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-gold.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## تحميل الباتش / Download Patch

- **التحميل المباشر من الإصدار الرسمي:** [GitHub Release v1.0.0 — `splinter_cell_pt_ar.bps`](https://github.com/gn754061-design/splinter-cell-pandora-tomorrow-arabic/releases/tag/v1.0.0)
- **المسار داخل المستودع:** [`patch/splinter_cell_pt_ar.bps`](patch/splinter_cell_pt_ar.bps) (`49,458` bytes)
  - `SHA-256`: `1c2fd1a97917cdf3ab692fc7ad3e26521862962ba80fa42981c2f2c5f38ca8c9`

## أبرز المميزات / Highlights

- ترجمة عربية عسكرية كاملة بنسبة **100%** (1,035 نص لعب ومهمات وإيجازات وOPSAT).
- إعادة توجيه 1,136 مؤشر وتوسعة قياسية نظيفة لـ 16MB بدون أي تضارب.
- دمج خط **Rooyin** البكسلي النقي عبر جميع الخطوط الثلاثة في اللعبة والتحقق البصري في mGBA.
- باتش `BPS1` قياسي مُتحقَّق منه بايت-ببايت (حجم 48 KB فقط).

## النسخة الأساسية المطلوبة / Required Base ROM

يُطبَّق الباتش باستخدام [Floating IPS (Flips)](https://github.com/Alcaro/Flips) أو [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/) على نسختك القانونية النظيفة من:

| الحقل / Field | القيمة / Value |
|---|---|
| **Platform** | Game Boy Advance (GBA) |
| **Base File** | `Tom Clancy's Splinter Cell - Pandora Tomorrow (USA) (En,Fr,Es).gba` |
| **Size** | `8,388,608` bytes |
| **CRC32** | `AEFB7B54` |
| **SHA-256** | `b5ebb6f404433057361f8b883d8d650ad8727f0f8930e9ef6aa0c0bfc2c45919` |

## طريقة التطبيق / How to Apply

1. حمّل ملف الباتش `splinter_cell_pt_ar.bps` من [صفحة الإصدارات](https://github.com/gn754061-design/splinter-cell-pandora-tomorrow-arabic/releases/latest).
2. افتح أداة **Flips** أو موقع **RomPatcher.js**.
3. اختر ملف الباتش `splinter_cell_pt_ar.bps` ثم اختر نسختك الأصلية النظيفة المطابقة للبصمة أعلاه.
4. احفظ الملف الناتج وشغّله على المحاكي أو الجهاز الأصلي.

---

## ⚠️ Legal & Copyright Notice / إخلاء المسؤولية القانوني

- هذا المستودع يحتوي **فقط على باتش الفروقات (`BPS1`) وملفات التوثيق** ولا يحتوي على أي ملفات ROM أو ISO أو أصول محمية بحقوق النشر.
- جميع حقوق اللعبة الأصلية محفوظة لمطوّريها وناشريها الأصليين.
- This repository contains **only a binary difference patch (`.bps`) and original documentation/tooling** — **no copyrighted ROM, ISO, BIOS, or original game assets are included**. You must supply your own legally obtained clean copy of the game.
- Original localization work is released under the [MIT License](LICENSE).
