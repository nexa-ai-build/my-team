# فريقي — صفحة فريق محمد

صفحة واحدة (`index.html`) بتقرأ كل بياناتها من `data.json`. تعديل الملف بيحدّث الصفحة من غير أي إعادة بناء.

- اللينك: https://nexa-ai-build.github.io/my-team/
- بعد أي تعديل في `data.json`: ارفعه، والصفحة بتظهر بعد دقايق (كاش GitHub Pages ١٠ دقايق).

## قواعد البيانات
- ممنوع بيانات وهمية أو أرقام مخترعة. أي خانة ملهاش بيانات حقيقية تتكتب «لسه مفيش».
- مفيش أرقام تليفون ولا أسماء عملاء على الصفحة.

## حقول data.json
- `updated_label`: النص اللي بيظهر جنب «آخر تحديث».
- `agents[]`: لكل موظف: `id`, `name`, `icon`, `role`, `schedule`, `next`, `status` (`working` أو `waiting`), `status_label`, `status_note`.
  - الأيقونات المتاحة: `pen`, `target`, `megaphone`, `search`, `chat`, `palette`, `chart`, `film` — أو `icon_svg` لأي SVG.
- `deliveries[]`: `id`, `agent` (id الموظف), `date` (YYYY-MM-DD), `date_label`, `title`, `summary`, `items[]`, `note`, `link` (أو `null`).
- `empty_notes`: نص لكل موظف لسه مفيش له تسليم (بيظهر في نافذة «تفاصيل الحالة»).
- `how_it_works`: ٣ سطور.
- `ask`: `hint`, `placeholder`, `targets[]` (`id` + `label`).

## إضافة تسليم جديد
```json
{
  "id": "d-2026-12-21-sales",
  "agent": "sales",
  "date": "2026-12-21",
  "date_label": "٢١ ديسمبر ٢٠٢٦",
  "title": "قائمة ٢٠ جهة",
  "summary": "وصف سطر واحد.",
  "items": ["بند", "بند"],
  "note": "اتسلّمت في الشات.",
  "link": null
}
```

## تغيير حالة موظف
عدّل `status`, `status_label`, `status_note` في `agents[]` للموظف، وحدّث `updated_label`.
