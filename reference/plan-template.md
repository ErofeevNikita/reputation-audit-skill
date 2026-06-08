# Каркас плана продвижения на 28 дней

Отдельный HTML, та же дизайн-система + доп-классы ниже. 4 недели по 7 дней, каждый день —
карточка `.day` с: номером, заголовком, badge-фазой, телом, ссылками на площадки, «Итогом».
Завершают: блок «постоянный ритм» (таблица) + сводный чек-лист (3 колонки) + дисклеймер.

## Доп-CSS для дней (добавить к базовому)
```css
.week{margin:28px 0 6px;display:flex;align-items:center;gap:14px;flex-wrap:wrap;}
.week .wlabel{font-size:13px;font-weight:800;text-transform:uppercase;letter-spacing:.08em;color:#fff;background:var(--orange);padding:5px 12px;border-radius:6px;}
.week .wtitle{font-size:19px;font-weight:800;color:var(--graphite);}.week .wgoal{font-size:13.5px;color:var(--muted);}
.day{border:1px solid var(--line);border-left:5px solid var(--graphite);border-radius:10px;padding:16px 18px;margin:12px 0;background:#fff;}
.day.geo{border-left-color:var(--blue);}.day.content{border-left-color:var(--green);}.day.soc{border-left-color:var(--purple);}.day.rev{border-left-color:var(--amber);}
.day-head{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:6px;}
.daynum{font-size:13px;font-weight:800;color:#fff;background:var(--graphite);border-radius:6px;padding:3px 10px;flex:none;}
.day.geo .daynum{background:var(--blue);}.day.content .daynum{background:var(--green);}.day.soc .daynum{background:var(--purple);}.day.rev .daynum{background:var(--amber);}
.day-title{font-size:16px;font-weight:700;color:var(--ink);}.day-body{font-size:14.5px;}
.day-body .links{margin:8px 0 4px;font-size:13.5px;}
.day-body .links a{display:inline-block;margin:2px 8px 2px 0;background:#f4f1ea;border:1px solid var(--line);border-radius:6px;padding:2px 9px;text-decoration:none;color:var(--graphite);}
.day-body .links a:hover{background:#fff;border-color:var(--orange);color:var(--orange);}
.goal{font-size:13px;color:var(--muted);margin-top:7px;}.goal b{color:var(--green);}
.checklist{list-style:none;padding:0;}.checklist li{padding:5px 0 5px 28px;position:relative;font-size:14.5px;}
.checklist li::before{content:"☐";position:absolute;left:0;top:2px;color:var(--orange);font-size:17px;}
```

Карточка дня:
```html
<div class="day geo">
  <div class="day-head"><span class="daynum">День 4</span><span class="day-title">...</span><span class="badge b-geo">Гео</span></div>
  <div class="day-body">текст<div class="links"><a href="...">Площадка</a></div><div class="goal">Итог: <b>...</b></div></div>
</div>
```

## Порядок — ЛИЧНЫЙ БРЕНД
- **Неделя 1** Фундамент: бренд-кит (3 bio, юр-данные, e-mail), семантика+трекер, гео-справочники.
- **Неделя 2** Контент: флагманская статья → VC/Spark/RB/E-xecutive/Деловой мир/Cossa.
- **Неделя 3** Премиум+дубли: Тинькофф Журнал, Snob, Дзен+Sostav, видео.
- **Неделя 4** Вики/биография (после публикаций — нужны пруфы): Cyclowiki/Wikiznanie/Biografguru + кросс-линковка + аудит выдачи.
- **Если каналы уже есть** → не «запуск с нуля», а «связать с сайтом + раскачать охват + кросс-постинг».

## Порядок — КОМПАНИЯ
- **Неделя 1** Доверие: юрлицо/ИНН/цены, страница «Безопасность и 152-ФЗ», бренд-кит; гео-карты (2ГИС/Яндекс/Google/Zoon/Фламп + мед-агрегаторы).
- **Неделя 2** Отзывы и брендовая выдача: сбор отзывов, отзовики, SLA+шаблоны, отстройка от неймспейса, корп-соцсети, SEO-аудит.
- **Неделя 3** B2B-контент: кейс→VC, тех-разбор→Habr, Spark/RB, Cossa, дубли в Дзен, профильные медиа.
- **Неделя 4** СМИ, лидеры мнений, видео-кейсы, добивка каталогов, контент-щит, итоговый аудит.

## Постоянный ритм (таблица в конце)
Еженедельно — мониторинг/отзывы; ежемесячно — публикации/охваты; ежеквартально — конкуренты/индекс; раз в полгода/год — полный аудит.

## Правила (выносить в красный callout вверху плана)
1. Единая идентичность везде (склейка сущности, отстройка от однофамильцев).
2. Никаких недоказанных/гарантированных цифр (правовой риск рекламы; для финансов — особенно).
3. Часть площадок может быть мёртвой — проверять; гео требует адрес/реквизиты; отзывы — только реальные.
