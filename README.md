<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Evaporation of Truth — Испарение истины</title>
<style>
:root{--bg:#080709;--panel:#140e11;--red:#8f2433;--red2:#b53548;--txt:#ece6e6;--mut:#a69c9c;--br:rgba(165,58,76,.3)}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--bg);color:var(--txt);font:15px/1.65 Inter,Arial,sans-serif;padding:0 0 80px}
body::before{content:"";position:fixed;inset:0;background:radial-gradient(circle at 20% 10%,rgba(143,36,51,.25),transparent 45%),radial-gradient(circle at 80% 90%,rgba(90,20,34,.2),transparent 45%),radial-gradient(circle,transparent 40%,rgba(0,0,0,.9));pointer-events:none;z-index:-1}
.wrap{max-width:960px;margin:0 auto;padding:24px 16px}
header{text-align:center;padding:28px 12px;border-bottom:1px solid var(--br);margin-bottom:20px}
.tag{display:inline-block;font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--red2);border:1px solid var(--br);padding:4px 12px;border-radius:20px;background:rgba(143,36,51,.15);margin-bottom:10px}
h1{font-family:Georgia,serif;font-size:clamp(26px,5vw,40px);color:#fff;text-shadow:0 0 20px rgba(181,53,72,.4);margin-bottom:6px}
.sub{color:var(--mut);font-size:14px;max-width:620px;margin:0 auto 14px}
a.bot{display:inline-block;color:#fff;text-decoration:none;background:linear-gradient(135deg,#4a121b,#180b0e);border:1px solid var(--red);padding:8px 18px;border-radius:20px;font-size:13px}
a.bot:hover{background:var(--red)}
nav{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;padding:10px;background:rgba(8,7,9,.9);border:1px solid var(--br);border-radius:24px;margin-bottom:24px;position:sticky;top:8px;z-index:10}
nav a{color:var(--mut);text-decoration:none;font-size:12px;padding:5px 10px;border-radius:14px}
nav a:hover{color:#fff;background:rgba(143,36,51,.3)}
section{background:rgba(20,14,17,.88);border:1px solid var(--br);border-left:3px solid var(--red);border-radius:14px;padding:20px;margin:24px 0}
section:hover{border-left-color:var(--red2)}
h2{font-family:Georgia,serif;font-size:clamp(18px,3.5vw,22px);color:#fff;border-bottom:1px solid var(--br);padding-bottom:8px;margin-bottom:12px}
h2 span{color:var(--red2);font-family:monospace;font-size:13px;margin-right:6px}
h3{font-family:Georgia,serif;font-size:17px;color:#f3d8dc;margin:16px 0 6px}
p,li{color:#dcd3d3}
ul,ol{padding-left:18px;margin:8px 0}
li{margin:5px 0}
li::marker{color:var(--red2)}
.card{background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.06);border-radius:10px;padding:10px 14px;margin:8px 0;font-size:14px}
.alert{background:rgba(143,36,51,.18);border:1px solid rgba(181,53,72,.4);border-radius:10px;padding:12px 14px;margin:10px 0;font-size:13.5px}
.r{display:inline-block;padding:1px 8px;border-radius:12px;font-size:11px;font-weight:700;margin-right:6px;text-transform:uppercase}
.r-red{background:#7d1f2d;color:#fff}.r-org{background:#7d4424;color:#fff2e6}.r-yel{background:#615120;color:#fff9db}
details{background:rgba(255,255,255,.025);border:1px solid rgba(255,255,255,.07);border-radius:10px;margin:8px 0;overflow:hidden}
summary{cursor:pointer;padding:10px 14px;font-weight:500;color:#f3e6e8;list-style:none;display:flex;justify-content:space-between;align-items:center}
summary::-webkit-details-marker{display:none}
summary::after{content:"＋";color:var(--red2)}
details[open] summary::after{content:"－"}
.db{padding:2px 14px 12px;border-top:1px solid rgba(255,255,255,.06);font-size:13.5px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:8px 0}
@media(max-width:680px){.grid{grid-template-columns:1fr}}
.box{background:rgba(0,0,0,.55);border:1px solid rgba(181,53,72,.3);border-radius:10px;padding:12px;font-family:monospace;font-size:12.5px;white-space:pre-wrap;color:#f7e3e6}
.arr{background:rgba(143,36,51,.12);border:1px solid rgba(143,36,51,.25);border-radius:8px;padding:7px 10px;font-size:12.5px;margin:4px 0}
.arr b{color:#fff}.arr span{color:var(--red2);font-weight:700;margin-right:5px}
.cmd{display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;background:rgba(143,36,51,.14);border:1px solid rgba(143,36,51,.3);padding:8px 12px;margin:6px 0;border-radius:8px;font-family:monospace;font-size:12.5px;color:#f6d5dc}
.cmd b{color:#fff}
code{background:rgba(143,36,51,.25);padding:1px 5px;border-radius:4px;font-size:12px;color:#ffc2cc}
footer{text-align:center;color:var(--mut);font-size:12px;margin-top:30px;padding-top:18px;border-top:1px solid var(--br)}
audio{width:100%;margin-top:8px;filter:invert(.9) hue-rotate(180deg)}
.up{display:inline-block;margin-top:8px;color:var(--txt);text-decoration:none;border:1px solid var(--br);padding:6px 14px;border-radius:16px;font-size:12px}
</style>
</head>
<body>
<div class="wrap">
<header>
<div class="tag">Evaporation of Truth</div>
<h1>Испарение истины</h1>
<p class="sub">Кодекс администрации, психология разборов, санкции и отчётность. Пространство, где порядок держится на спокойствии и ясности.</p>
<a class="bot" href="http://bot-1792876964-6335-mitaweq.bothost.tech/" target="_blank">🛡️ Инструкция бота</a>
</header>

<nav>
<a href="#start">Начало</a><a href="#viol">Нарушения</a><a href="#conf">Конфликты</a><a href="#psy">Психология</a><a href="#new">Новички</a><a href="#sanc">Санкции</a><a href="#duty">Должности</a><a href="#chat">Правила чата</a><a href="#rep">Отчёты</a><a href="#bot">Бот</a>
</nav>

<section id="start">
<h2><span>I</span> С чего начинается смена</h2>
<div class="card"><b>1. Режим наблюдения.</b> Сколько времени в день ты можешь уделять чату и когда чаще онлайн.</div>
<div class="card"><b>2. Приоритет внимания.</b> Оскорбления, спам, провокации, политика/религия, 18+, слив личной информации.</div>
<div class="card"><b>3. Фиксация.</b> Скриншот, цитата, ссылка — доказательная база важнее спешки.</div>
<div class="card"><b>4. Линия доклада.</b> Младший — старшему, старший — владельцу.</div>
<h3>Уровни тревоги</h3>
<div class="card"><span class="r r-red">Красный</span> <b>Немедленно:</b> доксинг, слив личных данных, 18+, расчленёнка, массовые оскорбления, прямые угрозы.</div>
<div class="card"><span class="r r-org">Оранжевый</span> <b>В течение часа:</b> оскорбления, унижения, травля, провокации, политика/религия, спам (10+ сообщений).</div>
<div class="card"><span class="r r-yel">Жёлтый</span> <b>В течение дня:</b> подколы, «шутки на грани», нарушение правил игры, мелкая дисциплина.</div>
</section>

<section id="viol">
<h2><span>II</span> Нарушения и фиксация</h2>
<ol>
<li><b>Зафиксируй факт.</b> Скриншот, цитата, ссылка.</li>
<li><b>Определи пункт правил.</b> Например 3.1, 3.2, 3.5.</li>
<li><b>Определи уровень.</b> Красный, оранжевый, жёлтый.</li>
<li><b>Выбери санкцию.</b> Варн, мут, бан — по полномочиям.</li>
<li><b>Выдай санкцию</b> с причиной и пунктом.</li>
<li><b>Внеси в отчёт.</b> Кто, когда, за что, мера.</li>
<li><b>Сообщи старшему/владельцу</b>, если ты младший или нарушение серьёзное.</li>
</ol>
<h3>Частые ошибки</h3>
<ul>
<li>Санкция без доказательств — оспорят.</li>
<li>Санкция без причины — участник не поймёт.</li>
<li>Санкция на эмоциях — передай другому админу.</li>
<li>Санкция за то, что не нарушение — превышение полномочий.</li>
<li>Санкция в споре с админом — решает владелец.</li>
</ul>
</section>

<section id="conf">
<h2><span>III</span> Конфликты</h2>
<ol>
<li><b>Останови вспышку.</b> «Конфликт окончен. Разбор — в ЛС».</li>
<li><b>Выясни причину.</b> Спроси обе стороны отдельно.</li>
<li><b>Определи нарушителя</b> по правилам.</li>
<li><b>Прими решение.</b> Кто прав, нужна ли санкция.</li>
<li><b>Объясни сторонам</b> в ЛС спокойно и по пунктам.</li>
<li><b>Внеси в отчёт.</b></li>
<li><b>Сообщи владельцу</b>, если серьёзно или сомневаешься.</li>
</ol>
<h3>Ошибки</h3>
<ul>
<li>Публичный разбор — только ЛС.</li>
<li>Поддержка одной стороны — нейтралитет.</li>
<li>Решение без выяснения — выслушай обоих.</li>
<li>Эмоции — передай другому.</li>
<li>Вовлечение других — только ЛС.</li>
</ul>
</section>

<section id="psy">
<h2>🧠 Психология конфликтов и комфорта</h2>
<div class="card"><b>1. Деэскалация ссоры:</b> убери зрителей, переведи в ЛС; сначала факты («что написано?»), потом чувства; выслушай вторую сторону; отделяй поступок от личности.</div>
<div class="card"><b>2. Эмоции админа:</b> злость/желание наказать «назло» — сигнал передать ситуацию; эмпатия не отменяет санкцию; делай перерывы от выгорания.</div>
<div class="card"><b>3. Травля и «шутки на грани»:</b> «мне неприятно» = нарушение комфорта; признаки — групповое давление, лесенка сообщений; прерви публично, разбери в ЛС.</div>
<div class="card"><b>4. Атмосфера:</b> правила для всех одинаковы; не поддерживай друзей публично; не дави на новичков; спокойный тон = уверенность.</div>
<div class="card"><b>5. Жалоба на админа:</b> проверь логи и фиксацию; объясняй по пунктам; признать ошибку и отменить санкцию — сила.</div>
<div class="card"><b>6. Фразы:</b> «Я слышу тебя. Давай в ЛС»; «Мне нужно услышать вторую сторону»; «Эмоции понятны, но оскорбления запрещены п. 3.1»; «Решение по пункту X, апелляция — в ЛС/бот».</div>
</section>

<section id="new">
<h2><span>IV</span> Новички</h2>
<ol>
<li>Поприветствуй: «Добро пожаловать!»</li>
<li>Кратко объясни правила и где полные.</li>
<li>Подскажи, где чат, бот, жалобы, интерактивы.</li>
<li>Вовлеки: «Как ты к нам попал?», «Что тебе интересно?»</li>
<li>Спроси: «Есть вопросы?»</li>
<li>Сообщи активисту, если новичок не вовлекается.</li>
</ol>
<h3>Ошибки</h3>
<ul><li>Игнорирование — приветствуй.</li><li>Слишком много информации — кратко.</li><li>Навязывание — предложи, но не дави.</li><li>Грубость — вежливость.</li></ul>
</section>

<section id="sanc">
<h2><span>V</span> Санкции</h2>
<ol>
<li>Определи нарушение (конкретный пункт).</li>
<li>Определи санкцию (варн/мут/бан).</li>
<li>Проверь полномочия — если нет, передай старшему.</li>
<li>Выдай с причиной: «варн [срок] [причина]».</li>
<li>Внеси в отчёт.</li>
<li>Сообщи участнику в ЛС при необходимости.</li>
<li>Будь готов объяснить по запросу.</li>
</ol>
<h3>Ошибки</h3>
<ul><li>Без причины — указывай пункт.</li><li>Без доказательств — фиксируй.</li><li>В эмоциях — передай другому.</li><li>Превышение полномочий — бан не в крайних случаях нельзя.</li><li>За личную неприязнь — конфликты через владельца.</li></ul>
</section>

<section id="duty">
<h2><span>VI</span> Обязанности и иерархия</h2>
<details open><summary>Владелец</summary><div class="db">Ведёт TT-аккаунт, добавляет участников, отвечает на анонимные вопросы, полная ответственность за чат, интерактивы, помощь, наказания, новички, конфликты, чистки, контроль дисциплины администрации, окончательные решения. Видео — в крайних случаях. Финальная инстанция.</div></details>
<details><summary>Совладелец</summary><div class="db">Добавляет участников, замещает владельца, интерактивы, помощь, наказания, новички, конфликты, монтаж видео (по возможности), чистки (по возможности). Подчиняется владельцу.</div></details>
<details><summary>Старшие администраторы</summary><div class="db">Следит за активностью и порядком, интерактивы, помощь, наказания, новички, конфликты, чистки, соблюдает правила, контролирует младших.</div></details>
<details><summary>Монтажёр</summary><div class="db">Монтирует видео, интерактивы/опросы, вопросы по видеоконтенту, соблюдает правила. Не модератор, санкции не выдаёт.</div></details>
<details><summary>Младшие администраторы</summary><div class="db">Следит за активностью и порядком (меньше полномочий), помогает с интерактивами и вопросами, выдаёт наказания, помогает новичкам, решает конфликты, чистки, соблюдает правила.</div></details>
<h3>Общие принципы</h3>
<ul>
<li>Уважение к союзникам и правилам чата.</li>
<li>Конфликты только в ЛС или через владельца.</li>
<li>Не использовать полномочия для личных целей и мести.</li>
<li>Не разглашать информацию из админ-чата.</li>
<li>Не обсуждать участников уничижительно.</li>
<li>Сообщать владельцу о конфликтах в составе.</li>
<li>Решение владельца окончательное.</li>
</ul>
</section>

<section id="chat">
<h2><span>VII</span> Правила чата</h2>
<div class="alert"><b>Главный принцип — комфорт.</b> Чат для участников от 10 лет.</div>
<details open><summary>Что можно</summary><div class="db">Нейтральные темы, шутки, мемы, интересы; шутить над собой; жаловаться в ЛС/бот; выражать вкусы без навязывания.</div></details>
<details open><summary>Что запрещено</summary><div class="db">Оскорбления, унижения, травля (даже под видом шутки); политика, религия, острые темы; осуждать вкусы/внешность/национальность; доксинг — бан без предупреждения; спам (10+), капс, массовые упоминания, провокации, 3+ стикера/гиф подряд; давить на администрацию; токсичная атмосфера; порно, расчленёнка, 18+.</div></details>
<details><summary>Шутки, жалобы, апелляции</summary><div class="db">Оскорбления запрещены всегда, «я же шутил» не оправдание; если неприятно — шутка прекращается. Жалобы в ЛС, публичные разборки запрещены. Каждый варн/мут/бан с причиной (пункт или п. 7.2). Право удалить без формального нарушения (п. 7.2): несколько независимых жалоб; систематическая напряжённая атмосфера; провокации; невозможность обеспечить комфорт — после обсуждения и с согласия владельца. Санкции: предупреждение, мут, бан, разговор в ЛС; при повторных строже. Апелляции в ЛС/бот; публичное оспаривание — отдельное нарушение; решение окончательное.</div></details>
</section>

<section id="rep">
<h2><span>VIII</span> Отчёты и разбор</h2>
<div class="alert"><b>График:</b> раз в неделю в <b>воскресенье после чистки (17:00 МСК)</b>. К отчётам при нарушениях прикрепляйте скриншоты или фиксируйте иначе.</div>

<h3>👑 Владелец</h3>
<div class="grid">
<div class="box">Владелец: @ник
Дата: 00/00

Итоги:
Состав:
Интерактивы/игры:
Цели на след. неделю:</div>
<div>
<div class="arr"><span>←</span><b>Владелец:</b> твой @ник.</div>
<div class="arr"><span>←</span><b>Дата:</b> день/месяц сдачи (вс, после 17:00 МСК).</div>
<div class="arr"><span>←</span><b>Итоги:</b> результаты недели.</div>
<div class="arr"><span>←</span><b>Состав:</b> кто на месте, снятия/повышения.</div>
<div class="arr"><span>←</span><b>Интерактивы:</b> что провели, сколько пришло.</div>
<div class="arr"><span>←</span><b>Цели:</b> 2–3 задачи на след. неделю.</div>
</div>
</div>

<h3>🤝 Совладелец</h3>
<div class="grid">
<div class="box">Совладелец: @ник
Дата: 00/00

Общая активность чата: %
Инциденты/ссоры: 0
Разбор состава: —
Изменения в правилах: —
Проблемы: —
Решения: —</div>
<div>
<div class="arr"><span>←</span><b>Активность:</b> % или оценка.</div>
<div class="arr"><span>←</span><b>Инциденты:</b> число разобранных.</div>
<div class="arr"><span>←</span><b>Разбор состава:</b> замечания, кто просел.</div>
<div class="arr"><span>←</span><b>Изменения:</b> что обновили или «—».</div>
<div class="arr"><span>←</span><b>Проблемы:</b> узкие места чата.</div>
<div class="arr"><span>←</span><b>Решения:</b> что сделано/планируется.</div>
</div>
</div>

<h3>🛡️ Старший админ</h3>
<div class="grid">
<div class="box">Ст. админ: @ник
Дата: 00/00

Админов активно: 0
Наказаний выдано: 0
Обжалований рассмотрено: 0
Косяки состава: —
Отчёт по чату: чисто/напряжённо</div>
<div>
<div class="arr"><span>←</span><b>Админов активно:</b> сколько реально работали.</div>
<div class="arr"><span>←</span><b>Наказаний:</b> всего варнов/мутов/банов.</div>
<div class="arr"><span>←</span><b>Обжалований:</b> сколько разобрали.</div>
<div class="arr"><span>←</span><b>Косяки:</b> ошибки админов или «—».</div>
<div class="arr"><span>←</span><b>По чату:</b> чисто / напряжённо + пояснение.</div>
</div>
</div>

<h3>⚔️ Младший админ</h3>
<div class="grid">
<div class="box">Младший админ: @ник
Дата: 00/00

Мутов: 0
Банов: 0
Варнов: 0
Жалоб обработано: 0
Активность чата: низкая/средняя/высокая
Примечания: —</div>
<div>
<div class="arr"><span>←</span><b>Мутов/Банов/Варнов:</b> личная статистика.</div>
<div class="arr"><span>←</span><b>Жалоб:</b> сколько принял/передал.</div>
<div class="arr"><span>←</span><b>Активность:</b> низкая/средняя/высокая.</div>
<div class="arr"><span>←</span><b>Примечания:</b> важное (напр. передал бан старшему).</div>
</div>
</div>

<h3>🎬 Монтажёр</h3>
<div class="grid">
<div class="box">Монтажёр: @ник
Период: 00/00

Проектов в работе: 0
Смонтировано: 0 видео
Дедлайн: соблюдён / просрочен
Материал получен: да/нет
Проблемы: —
Итог: —</div>
<div>
<div class="arr"><span>←</span><b>Период:</b> срок отчёта.</div>
<div class="arr"><span>←</span><b>В работе:</b> сколько роликов в процессе.</div>
<div class="arr"><span>←</span><b>Смонтировано:</b> завершено и сдано.</div>
<div class="arr"><span>←</span><b>Дедлайн:</b> соблюдён / просрочен.</div>
<div class="arr"><span>←</span><b>Материал:</b> хватило ли исходников.</div>
<div class="arr"><span>←</span><b>Проблемы/Итог:</b> что мешало и краткий итог.</div>
</div>
</div>
</section>

<section id="bot">
<h2><span>IX</span> Команды бота</h2>
<p>Обычным сообщением, без слэша. Регистр не важен.</p>
<details open><summary>Варны</summary><div class="db">
<div class="cmd"><b>варн [срок] [причина]</b> — предупреждение (напр. <code>варн 7д флуд</code>)</div>
<div class="cmd"><b>снять варн [@username]</b> — снять последнее</div>
<div class="cmd"><b>варны [@username]</b> — действующие варны</div>
<div class="cmd"><b>варнлист</b> — все с варнами</div>
<div class="cmd"><b>варн настройка [лимит] [действие] [минуты]</b> — правило на N-й варн</div>
<div class="cmd"><b>варн срок [срок|навсегда]</b> — стандартный срок</div>
</div></details>
<details open><summary>Мут и бан</summary><div class="db">
<div class="cmd"><b>мут [@username] [срок] [причина]</b> — по умолчанию 30 мин</div>
<div class="cmd"><b>размут [@username]</b> — снять мут</div>
<div class="cmd"><b>бан [@username] [срок] [причина]</b> — без срока навсегда</div>
<div class="cmd"><b>разбан [@username]</b> — разбанить</div>
</div></details>
<details open><summary>Отчёты</summary><div class="db">
<div class="cmd"><b>отчёт админов [срок]</b> — напр. <code>отчёт админов 7д</code></div>
</div></details>

<h3>Фоновая музыка</h3>
<p>Положи файл <code>kanat.mp3</code> рядом с <code>index.html</code>, и трек «Макулатура — Канат» заиграет:</p>
<audio controls loop src="kanat.mp3"></audio>
</section>

<footer>
<p>Evaporation of Truth · Испарение истины</p>
<a class="up" href="#">↑ Наверх</a>
</footer>
</div>
</body>
</html>
