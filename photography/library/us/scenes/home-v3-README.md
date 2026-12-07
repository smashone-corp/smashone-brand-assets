# Главная, первый экран V3 — три сцены владельцев (26.11.2026, Мира; принято Валерием 26.11 08:36: «Да, давай V3»)

Доска Claude Design №315 r4 (`smm-hub-live/design/exports/2026-11-26-home-first-screen/`). Владелец за своим делом улыбается и смотрит на зрителя. Сцены сгенерированы по референсам банка героев (`heroes/margaret-ellison`, `heroes/mateo-salgado`, `heroes/owner-stories-f1`), проверка лица face_gate — PASS (3/3, 3/3, 2/2). Сцены вымышленные: на сайте под ними плашка «AI-generated scenes · sample businesses».

| Сцена | Карточка ИИ-сотрудника | Телефон (карточка 300×330) | ПК (карточка 380×440) | Мастер |
|---|---|---|---|---|
| Маргарет, кухня пасты | Avery, AI Administrator | `home-v3-margaret-kitchen-smile-300x330(.@2x).webp` | `…-380x440(@2x).webp` | `home-v3-margaret-kitchen-smile-master-2048.jpg` |
| Матео, у фургона | Jordan, AI Receptionist | `home-v3-mateo-van-smile-300x330(@2x).webp` | `…-380x440(@2x).webp` | `home-v3-mateo-van-smile-master-2048.jpg` |
| Марина, маникюрный салон | Sloane, AI SMM Manager | `home-v3-marina-salon-smile-300x330(@2x).webp` | `…-380x440(@2x).webp` | `home-v3-marina-salon-smile-master-2048.jpg` |

Каждый размер — свой файл (кроп cover с точкой фокуса доски: Маргарет 50% 25%, Матео 60% 25%, Марина 60% 30%); на сайте `object-fit: cover` без своего кропа. Пересобрать: `design/exports/2026-11-26-home-first-screen/prompts/bank_files_v3.py`.

## Home «Just message us» · frame D garage (Mira 07.12.2026, Ivo P0 2144, Klod 21:44, FIXUP-8682)
- `home-happy-owner-garage-D.jpg` — 1376×768, Don's frame D (source sha8 in Hub `design/exports/2026-12-07-home-just-message-us/picture/SHA8.txt`), JPEG q86 progressive.
- `home-happy-owner-garage-D-390crop.jpg` — 816×510 crop for 390 px (x 560–1376, y 40–550), JPEG q88 progressive.
- Plate on page: `ai_scene_plate` «AI-generated scene · not a real customer».
