# Дизайн-система HTML-отчётов

Все отчёты — один самодостаточный `.html` со встроенным `<style>`. Русский, печать в PDF (Cmd+P).
Палитра наследует методичку-первоисточник: бежевый/бирюза/оранж/графит.

## Каркас документа
```html
<!DOCTYPE html><html lang="ru"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>...</title><style>/* CSS ниже */</style></head>
<body>
<div class="accentbar"><span class="c1"></span><span class="c2"></span><span class="c3"></span><span class="c4"></span></div>
<header class="hero"><div class="hero-inner">...</div></header>
<div class="wrap container"> ...секции... </div>
<footer>...</footer>
<div class="accentbar">…</div>
</body></html>
```

## CSS (копировать вербатим в `<style>`)
```css
:root{
  --tan:#b8ab83;--teal:#a3d9d2;--orange:#e8633a;--graphite:#5c574f;
  --ink:#2f2c28;--muted:#6f6a62;--line:#e4e0d8;--bg:#f7f5f0;--card:#fff;
  --red:#c0392b;--redbg:#fbeae8;--amber:#c87f0a;--amberbg:#fdf3e2;
  --green:#2f8f5b;--greenbg:#e9f5ee;--blue:#3f6fb0;--bluebg:#eaf0f8;
  --purple:#7a5aa6;--purplebg:#f1ecf7;
}
*{box-sizing:border-box;}html{scroll-behavior:smooth;}
body{margin:0;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial,sans-serif;color:var(--ink);background:var(--bg);line-height:1.62;font-size:16px;}
.accentbar{height:9px;display:flex;}.accentbar span{flex:1;}
.accentbar .c1{background:var(--tan);}.accentbar .c2{background:var(--teal);}.accentbar .c3{background:var(--orange);}.accentbar .c4{background:var(--graphite);}
.wrap{max-width:980px;margin:0 auto;padding:0 22px;}
header.hero{background:var(--card);border-bottom:1px solid var(--line);}
.hero-inner{padding:46px 22px 38px;max-width:980px;margin:0 auto;}
.eyebrow{text-transform:uppercase;letter-spacing:.16em;font-size:12.5px;color:var(--orange);font-weight:700;margin-bottom:14px;}
h1{font-size:38px;line-height:1.12;margin:0 0 14px;color:var(--graphite);font-weight:800;letter-spacing:-.5px;}
.subject{font-size:19px;color:var(--ink);margin:0 0 6px;font-weight:600;}
.meta{color:var(--muted);font-size:14px;margin-top:18px;}.meta b{color:var(--ink);}
.container{padding:8px 0 60px;}
section{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:30px 34px;margin:22px 0;box-shadow:0 1px 2px rgba(0,0,0,.02);}
h2{font-size:25px;color:var(--graphite);margin:0 0 4px;font-weight:800;letter-spacing:-.3px;display:flex;align-items:baseline;gap:12px;}
h2 .num{font-size:15px;color:#fff;background:var(--graphite);border-radius:6px;padding:3px 9px;font-weight:700;flex:none;position:relative;top:-3px;}
h3{font-size:18.5px;color:var(--ink);margin:26px 0 8px;font-weight:700;}
h4{font-size:15px;color:var(--graphite);margin:16px 0 6px;font-weight:700;text-transform:uppercase;letter-spacing:.04em;}
.lead{color:var(--muted);font-size:15px;margin:2px 0 18px;border-left:3px solid var(--teal);padding-left:14px;}
p{margin:10px 0;}a{color:var(--blue);}ul{margin:10px 0;padding-left:22px;}li{margin:6px 0;}strong{color:var(--ink);}
.grid{display:grid;gap:16px;}.g2{grid-template-columns:repeat(2,1fr);}.g3{grid-template-columns:repeat(3,1fr);}.g4{grid-template-columns:repeat(4,1fr);}
@media(max-width:760px){.g2,.g3,.g4{grid-template-columns:1fr;}.hero-inner{padding:34px 4px;}h1{font-size:29px;}section{padding:24px 20px;}}
.stat{border:1px solid var(--line);border-radius:10px;padding:16px 18px;background:#fdfcf9;}
.stat .k{font-size:12px;text-transform:uppercase;letter-spacing:.07em;color:var(--muted);font-weight:700;}
.stat .v{font-size:30px;font-weight:800;line-height:1.1;margin:6px 0 2px;}.stat .d{font-size:13px;color:var(--muted);}
.v.red{color:var(--red);}.v.amber{color:var(--amber);}.v.green{color:var(--green);}.v.graphite{color:var(--graphite);}
.callout{border-radius:10px;padding:16px 18px;margin:16px 0;border:1px solid;}.callout .ct{font-weight:700;margin-bottom:4px;}
.c-red{background:var(--redbg);border-color:#f0c8c2;}.c-red .ct{color:var(--red);}
.c-amber{background:var(--amberbg);border-color:#f0dcb0;}.c-amber .ct{color:var(--amber);}
.c-green{background:var(--greenbg);border-color:#c2e3cf;}.c-green .ct{color:var(--green);}
.c-blue{background:var(--bluebg);border-color:#c6d6ec;}.c-blue .ct{color:var(--blue);}
.badge{display:inline-block;font-size:11.5px;font-weight:700;padding:2px 9px;border-radius:20px;vertical-align:middle;}
.b-red{background:var(--redbg);color:var(--red);border:1px solid #eccac4;}
.b-amber{background:var(--amberbg);color:var(--amber);border:1px solid #ecd6a8;}
.b-green{background:var(--greenbg);color:var(--green);border:1px solid #b9ddc8;}
.b-gray{background:#eee9e0;color:var(--graphite);border:1px solid #ddd6c9;}
table{width:100%;border-collapse:collapse;margin:16px 0;font-size:14.5px;}
th,td{text-align:left;padding:10px 12px;border-bottom:1px solid var(--line);vertical-align:top;}
th{background:#f6f3ec;color:var(--graphite);font-weight:700;font-size:12.5px;text-transform:uppercase;letter-spacing:.04em;}
tr:last-child td{border-bottom:none;}td.center,th.center{text-align:center;}
.score-row{display:grid;grid-template-columns:230px 1fr 54px;gap:14px;align-items:center;margin:11px 0;}
@media(max-width:600px){.score-row{grid-template-columns:1fr;gap:4px;}}
.score-label{font-weight:600;font-size:14.5px;}
.bar{height:12px;background:#eee9e0;border-radius:8px;overflow:hidden;}.bar>span{display:block;height:100%;border-radius:8px;}
.score-val{font-weight:800;text-align:right;font-size:15px;}
.fill-red{background:linear-gradient(90deg,#d65a47,#c0392b);}
.fill-amber{background:linear-gradient(90deg,#e0a23c,#c87f0a);}
.fill-green{background:linear-gradient(90deg,#54b07e,#2f8f5b);}
.formula{background:var(--ink);color:#f4efe6;border-radius:10px;padding:20px 22px;font-family:Consolas,Menlo,monospace;font-size:18px;text-align:center;margin:18px 0;}.formula b{color:var(--teal);}
.indexbox{display:flex;align-items:center;gap:26px;flex-wrap:wrap;border:1px solid var(--line);border-radius:12px;padding:22px 26px;background:linear-gradient(180deg,#fff,#fbf9f4);}
.gauge{flex:none;width:150px;height:150px;border-radius:50%;display:flex;align-items:center;justify-content:center;}
.gauge .inner{width:116px;height:116px;border-radius:50%;background:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;}
.gauge .g-num{font-size:38px;font-weight:800;line-height:1;}.gauge .g-of{font-size:13px;color:var(--muted);}
.swot{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin:16px 0;}@media(max-width:600px){.swot{grid-template-columns:1fr;}}
.swot .box{border-radius:10px;padding:16px 18px;border:1px solid;}.swot h4{margin-top:0;}
.swot .s{background:var(--greenbg);border-color:#c2e3cf;}.swot .w{background:var(--redbg);border-color:#f0c8c2;}
.swot .o{background:var(--bluebg);border-color:#c6d6ec;}.swot .t{background:var(--amberbg);border-color:#f0dcb0;}
.timeline{border-left:2px solid var(--line);margin:16px 0 8px;}
.tl-item{position:relative;padding:4px 0 18px 26px;}
.tl-item::before{content:"";position:absolute;left:-7px;top:8px;width:12px;height:12px;border-radius:50%;background:var(--orange);border:2px solid #fff;}
.tl-item .ph{font-weight:700;color:var(--graphite);}.tl-item .pd{font-size:13px;color:var(--muted);text-transform:uppercase;letter-spacing:.05em;}
.pill-list{list-style:none;padding:0;margin:14px 0;}
.pill-list li{padding:10px 14px;border:1px solid var(--line);border-radius:8px;margin:8px 0;background:#fdfcf9;display:flex;gap:12px;align-items:flex-start;}
.pill-list .lead-ico{flex:none;font-weight:800;color:var(--orange);}
.tmpl{background:#f6f3ec;border-left:4px solid var(--teal);border-radius:8px;padding:12px 16px;margin:10px 0;font-size:14px;}.tmpl .tl{font-weight:700;color:var(--graphite);margin-bottom:4px;}
.disclaimer{font-size:13px;color:var(--muted);background:#f3f0e8;border:1px dashed #d6cfc0;border-radius:8px;padding:14px 16px;margin:18px 0;}
footer{text-align:center;color:var(--muted);font-size:13px;padding:30px 22px 50px;}
.src{font-size:12.5px;color:var(--muted);}.src a{color:var(--muted);}
@media print{body{background:#fff;font-size:12px;}section{box-shadow:none;break-inside:avoid;}a{color:var(--ink);}}
```

## Компоненты (примеры разметки)
**Stat-карточка:** `<div class="stat"><div class="k">Метка</div><div class="v red">≈0</div><div class="d">подпись</div></div>` (обернуть в `.grid .g4`).

**Gauge (индекс 0–100):** на `.gauge` задать инлайн фон — процент = значение:
`style="background:conic-gradient(var(--amber) 0 60%, #eee9e0 60% 100%);"`, цвет `.g-num` под него. (<40 — red, 40–70 — amber, >70 — green.)

**Score-bar:** `<div class="score-row"><div class="score-label">Метка</div><div class="bar"><span class="fill-amber" style="width:65%"></span></div><div class="score-val" style="color:var(--amber)">6.5</div></div>`

**Callout:** `<div class="callout c-red"><div class="ct">🚩 Заголовок</div>текст</div>` (c-red/amber/green/blue).

**Badge:** `<span class="badge b-amber">Частично</span>` (b-red/amber/green/gray).

**SWOT:** `.swot` → 4 бокса `.box .s/.w/.o/.t` с `<h4>` и `<ul>`.

**Timeline:** `.timeline` → `.tl-item` с `.pd` (период) и `.ph` (действие).

**Formula:** `<div class="formula">MV = ( <b>R</b> × <b>E</b> × <b>C</b> × <b>Q</b> ) × <b>I</b></div>`

**Pill-list (рекомендации):** `<li><span class="lead-ico">1</span><div>...</div></li>`

**Шаблон ответа:** `<div class="tmpl"><div class="tl">На негатив</div>текст</div>`

## Файлы
- Класть в `~/Downloads/`, имена на русском: `Репутационный_анализ_<Имя>.html`, `План_продвижения_<Имя>_28_дней.html`.
- После записи — `open "<файл>"` (одной Bash-командой можно открыть несколько).
- Печать в PDF: Cmd+P → «Сохранить как PDF».
