# حزم وصفات 29 ديسمبر 2026 — لتركيب كلود على المعاينة فقط

البنية:
- `packages-dec29/<batch>/package.md`: نص الحزمة الكامل لكل دفعة (slug، عنوان SEO، وصف، كلمات بحث، إنجليزي، حصص، نص بالجرام، تكة، تنبيهات).
- `packages-dec29-images/<batch>/<slug>.jpg.b64`: صورة كل وصفة مشفرة base64 (JPEG بحد أقصى 1200px جودة 82، نسخة ويب من الأصل المحلي).

الفك: `base64 -d packages-dec29-images/<batch>/<slug>.jpg.b64 > recipes/images/<slug>.jpg`
ثم ركّب كل وصفة من package.md بنفس نمط طبقة المصري في فرع design/phase-1-home-refresh، وحدّث الفهارس والعدّادات والبحث والسايت ماب، وتحقق حياً بعد نشرة مجدولة. لا تلمس main الرسمي ولا ملف تحقق جوجل، ولا نقل للرسمي قبل مراجعة Muse وموافقة محمد. التخمير غير موجود هنا ولا يُركّب. إسكندر خارج الجولة.

الأعداد:
- saudi: 9
- desserts: 80
- shami: 7
- yemeni: 2
- afghan: 5
- algerian: 4
- chicken: 8
- cold-drinks: 24
- diet: 24
- grills: 10
- hot-drinks: 20
- indian: 20
- iranian: 10
- iraqi: 6
- jordanian: 3
- libyan: 1
- mexican: 17
- moroccan: 6
- pakistani: 14
- palestinian: 2
- pasta-baked: 28
- pickles: 24
- salads: 25
- sandwiches: 20
- sauces: 71
- soups: 28
- spanish: 17
- sudanese: 1
- tunisian: 2
- turkish: 13

المجموع: 501 وصفة/صورة في 30 دفعة (4 حزم + 26 دفعة).
