[index.html](https://github.com/user-attachments/files/35626281/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="referrer" content="no-referrer">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@600;700;800&display=swap" rel="stylesheet">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>MESH — каталог 3D-моделей</title>
<style>
:root{--bg:#0e1116;--panel:#161b23;--line:#262d38;--tx:#e6e9ee;--mut:#8b95a5;--ac:#3dd6c6;--ac2:#f0a64a;--ac-tx:#06201d;--danger:#e5675b;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:light){:root:not([data-theme="dark"]){--bg:#f3f5f8;--panel:#fff;--line:#d9dee6;--tx:#161b23;--mut:#5d6877;--ac:#0b8f84;--ac2:#b8721a;--ac-tx:#fff}}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.5}
.wrap{max-width:1100px;margin:0 auto;padding:0 20px}
header{border-bottom:1px solid var(--line)}
header .wrap{display:flex;align-items:center;justify-content:space-between;gap:12px;height:64px}
.logo{font-weight:800;letter-spacing:.18em;font-size:18px}.logo span{color:var(--ac)}
nav{display:flex;gap:8px}
button{font:inherit;cursor:pointer;border-radius:8px;border:1px solid var(--line);background:var(--panel);color:var(--tx);padding:9px 16px;transition:.15s}
button:hover{border-color:var(--ac)}
.pri{background:var(--ac);color:var(--ac-tx);border-color:var(--ac);font-weight:600}
.pri:hover{filter:brightness(1.1)}
.danger:hover{border-color:var(--danger);color:var(--danger)}
.hero{padding:64px 0 40px;display:grid;grid-template-columns:1.2fr .8fr;gap:32px;align-items:center;
background:linear-gradient(var(--line) 1px,transparent 1px) 0 0/100% 40px,linear-gradient(90deg,var(--line) 1px,transparent 1px) 0 0/40px 100%;background-blend-mode:normal}
.hero>div:first-child{background:var(--bg);padding:8px 0}
.tag{color:var(--ac2);font-size:13px;letter-spacing:.14em;text-transform:uppercase}
h1{font-size:clamp(30px,5vw,52px);line-height:1.1;margin:10px 0 16px}
.hero p{color:var(--mut);max-width:480px;margin:0 0 24px}
.hero svg{width:100%;max-width:300px;justify-self:center;color:var(--ac)}
body:not(.owner) .adm{display:none!important}
.cats{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px;margin:24px 0 8px}
.cat{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:20px;text-align:left;display:block;width:100%}
.cat b{display:block;font-size:20px}.cat small{color:var(--mut)}
.cat .n{color:var(--ac);font-size:30px;font-weight:700;display:block}
section{padding:40px 0}
.splash{position:fixed;inset:0;z-index:100;display:grid;place-items:center;text-align:center;background:var(--bg);transition:opacity .6s}
.splash.off{opacity:0;pointer-events:none}
.splash h1{font-size:clamp(48px,14vw,96px);letter-spacing:.12em;margin:0 0 8px;color:var(--ac)}
.splash p{margin:0 0 28px;color:var(--mut)}
.splash button{font-size:18px;padding:14px 28px}
#snd{position:fixed;left:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));z-index:50;width:48px;height:48px;border-radius:50%;padding:0;font-size:20px;display:none}
.mpanel{position:fixed;left:16px;bottom:calc(72px + env(safe-area-inset-bottom,0px));z-index:50;width:min(340px,calc(100vw - 32px));background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:16px;box-shadow:0 12px 40px rgba(0,0,0,.45);display:none}
.mpanel.open{display:block}
.mpanel .mnow{font-size:14px;color:var(--mut);margin-bottom:12px}.mpanel .mnow b{display:block;font-size:18px;color:var(--tx);margin-top:2px}
.filebtn{position:relative;display:block;overflow:hidden;margin-top:10px;padding:12px 16px;text-align:center;cursor:pointer;border-radius:8px;border:1px solid var(--ac);background:var(--ac);color:var(--ac-tx);font-weight:600;transition:.15s}
.filebtn:hover{filter:brightness(1.1)}
.filebtn input{position:absolute;inset:0;width:100%;height:100%;opacity:0;cursor:pointer;font-size:0}
.mbtns{display:grid;gap:8px}
.row2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.ready{display:inline-block;margin-top:5px;padding:3px 9px;border-radius:6px;font-size:12px;font-weight:700;color:var(--ac);background:rgba(61,214,198,.14);background:color-mix(in srgb,var(--ac) 15%,transparent)}
.price{--pf:'Manrope','Segoe UI',system-ui,-apple-system,Roboto,Arial,sans-serif;align-self:flex-start;display:flex;flex-direction:column;gap:3px;margin:2px 0;padding:5px 12px 6px 9px;border-left:2px solid var(--ac2);border-radius:0 10px 10px 0;background:rgba(240,166,74,.12);background:linear-gradient(90deg,color-mix(in srgb,var(--ac2) 15%,transparent),color-mix(in srgb,var(--ac2) 2%,transparent));font-family:var(--pf)}
.price small{font:700 9px/1 var(--pf);letter-spacing:.2em;text-transform:uppercase;color:var(--mut)}
.price .pv{display:flex;align-items:baseline;gap:5px}
.price b{font:800 21px/1 var(--pf);letter-spacing:-.02em;font-variant-numeric:tabular-nums lining-nums;color:var(--ac2)}
.price i{font:700 11px/1 var(--pf);font-style:normal;letter-spacing:.14em;color:var(--ac2);opacity:.9}
.price.none{border-left-color:var(--line);background:none;gap:4px}
.price.none span{font:600 13px/1.1 var(--pf);color:var(--mut)}
.meta span.pr{font:800 13px/1.2 'Manrope','Segoe UI',system-ui,sans-serif;letter-spacing:.01em;padding:3px 11px;border:0;border-radius:999px;color:var(--bg);background:var(--ac2);background:linear-gradient(135deg,var(--ac2),color-mix(in srgb,var(--ac2) 55%,#fff));box-shadow:0 1px 8px color-mix(in srgb,var(--ac2) 30%,transparent)}
#ordBadge.hot{background:var(--ac2);color:var(--ac-tx);border-color:var(--ac2);font-weight:700}
.spbtns{display:flex;flex-direction:column;gap:10px;align-items:center}.spbtns button{min-width:min(280px,80vw)}
.arow{border-top:1px solid var(--line);padding:8px 0;font-size:14px;word-break:break-word}.arow small{display:block;color:var(--mut)}
.consent{display:flex;gap:8px;align-items:flex-start;color:var(--tx);font-size:14px;margin-top:14px}.consent input{width:auto;margin-top:3px}
.vol{display:flex;align-items:center;gap:10px;margin:0 0 12px;font-size:14px;color:var(--mut)}.vol input{flex:1;accent-color:var(--ac);min-width:0}.vol span:last-child{width:42px;text-align:right}
.mlist{display:grid;gap:8px}.mitem{display:flex;gap:8px;align-items:center;justify-content:space-between;border:1px solid var(--line);border-radius:10px;padding:10px 12px}
.mitem.cur{border-color:var(--ac)}.mitem small{display:block;color:var(--mut)}.mitem .go{display:flex;gap:6px}
.rgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:16px;align-items:start}
.vbtns{display:flex;gap:8px}.vbtns button{flex:1;font-size:18px;padding:10px}
.vbtns .like.on{background:#2fa66a;border-color:#2fa66a;color:#fff}
.vbtns .dis.on{background:var(--danger);border-color:var(--danger);color:#fff}
.score{display:flex;gap:12px;flex-wrap:wrap;font-size:14px;color:var(--mut)}
.rform{display:grid;gap:8px;border-top:1px solid var(--line);padding-top:10px}.rform label{margin:0}
.vr{border-top:1px solid var(--line);padding-top:8px;font-size:14px;word-break:break-word}.vr p{margin:4px 0;color:var(--mut);white-space:pre-wrap}
.bar{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;margin-bottom:20px}
h2{margin:0;font-size:26px}
.tabs{display:flex;gap:6px;flex-wrap:wrap}
.tabs button.on{background:var(--ac);color:var(--ac-tx);border-color:var(--ac)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:16px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:16px;display:flex;flex-direction:column;gap:8px}
.card h3{margin:0;font-size:18px;word-break:break-word}
.card p{margin:0;color:var(--mut);font-size:14px;flex:1;word-break:break-word}
.meta{display:flex;gap:6px;flex-wrap:wrap;font-size:12px}
.meta span{border:1px solid var(--line);border-radius:6px;padding:2px 8px;color:var(--mut)}
.meta .c{color:var(--ac2);border-color:var(--ac2)}.meta .f{color:var(--ac);border-color:var(--ac)}
.row{display:flex;flex-wrap:wrap;gap:8px}.row button{flex:1 1 auto;padding:8px}
.empty{border:1px dashed var(--line);border-radius:12px;padding:40px;text-align:center;color:var(--mut);grid-column:1/-1}
footer{border-top:1px solid var(--line);color:var(--mut);padding:24px 0;font-size:14px}
.modal{position:fixed;inset:0;background:rgba(5,8,12,.7);display:none;align-items:center;justify-content:center;padding:16px;z-index:20}
.modal.open{display:flex}
.box{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:24px;width:100%;max-width:480px;max-height:92vh;overflow:auto}
.box.big{max-width:760px}
.box h3{margin:0 0 16px;font-size:22px}
label{display:block;font-size:13px;color:var(--mut);margin:14px 0 6px}
input,select,textarea{width:100%;font:inherit;background:var(--bg);color:var(--tx);border:1px solid var(--line);border-radius:8px;padding:10px}
input:focus,select:focus,textarea:focus{outline:none;border-color:var(--ac)}
textarea{min-height:90px;resize:vertical}
.acts{display:flex;flex-wrap:wrap;gap:10px;justify-content:flex-end;margin-top:20px}
.pick{display:grid;gap:10px}.pick button{padding:14px;text-align:left;font-size:16px}
.thumb{width:100%;height:160px;object-fit:cover;border-radius:8px;background:var(--bg);border:1px solid var(--line);cursor:pointer;display:flex;align-items:center;justify-content:center;color:var(--mut);font-weight:700;letter-spacing:.1em}.vimg{width:100%;max-height:380px;object-fit:contain;border-radius:10px;border:1px solid var(--line);background:var(--bg);margin-top:12px;display:none}
canvas{width:100%;height:380px;display:block;border-radius:10px;background:var(--bg);border:1px solid var(--line);cursor:grab}
.note{color:var(--mut);font-size:14px;margin:10px 0 0}
.review-list{display:grid;gap:12px;margin-top:18px}.review{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:14px}.review p{margin:8px 0;color:var(--mut);white-space:pre-wrap}.review small{color:var(--mut)}
.review-form{display:grid;grid-template-columns:1fr 1fr;gap:10px}.review-form .wide{grid-column:1/-1}
@media(max-width:600px){.review-form{grid-template-columns:1fr}.review-form .wide{grid-column:auto}}
.err{color:var(--danger);font-size:13px;margin-top:8px;min-height:18px}
@media(max-width:760px){.hero{grid-template-columns:1fr}.hero svg{display:none}.cats{grid-template-columns:1fr}.logo{font-size:15px}header .wrap{height:auto;min-height:64px;flex-wrap:wrap;padding-top:10px;padding-bottom:10px}nav{flex-wrap:wrap}nav button{padding:7px 9px;font-size:13px}}
</style>
</head>
<body>
<header><div class="wrap">
  <div class="logo">ME<span>S</span>H</div>
  <nav><button id="regBtn">Зарегистрироваться</button><button id="goView">Просмотр моделей</button><button id="goReviews">Отзывы</button><button class="pri adm" id="addBtn">+ Добавить модель</button><button class="adm" id="ordBadge" aria-label="Заявки">🔔 Заявки <b id="ordN">0</b></button></nav>
</div></header>

<main class="wrap">
  <div class="hero">
    <div>
      <div class="tag">Личная библиотека 3D</div>
      <h1>Ваши 3D-модели в одном месте</h1>
      <p>Загружайте брелки, статуэтки и вазы, указывайте формат и описание, раскладывайте по категориям и просматривайте в 3D прямо в браузере.</p>
      <button class="pri adm" id="addBtn2">Добавить модель</button> <button id="goRate">Оценка моделей</button>
    </div>
    <svg viewBox="0 0 200 200" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round" aria-hidden="true">
      <path d="M100 20 170 60 170 140 100 180 30 140 30 60Z"/><path d="M30 60 100 100 170 60M100 100V180"/>
      <path d="M65 40 135 80M135 40 65 80" opacity=".4"/><circle cx="100" cy="100" r="4" fill="currentColor"/>
    </svg>
  </div>

  <div class="cats" id="cats"></div>

  <section id="view">
    <div class="bar"><h2>Мои модели</h2><div class="tabs" id="tabs"></div></div>
    <div class="grid" id="grid"></div>
  </section>
  <section id="rate">
    <div class="bar"><h2>Оценка моделей</h2><div class="tabs" id="rateTabs"></div></div>
    <div class="bar"><p class="note" style="margin:0">Отметьте ✓ если понравилась или ✗ если нет, выберите оценку от 1 до 10 и напишите почему.</p><button class="pri adm" id="addPick">+ Добавить модель</button></div>
    <div class="rgrid" id="rateGrid"></div>
  </section>
  <section id="reviews">
    <div class="bar"><h2>Отзывы клиентов</h2></div>
    <div class="card">
      <div class="review-form">
        <div><label for="reviewName">Ваше имя</label><input id="reviewName" maxlength="60" placeholder="Имя"></div>
        <div><label for="reviewRating">Оценка</label><select id="reviewRating"><option value="5">★★★★★ — Отлично</option><option value="4">★★★★☆ — Хорошо</option><option value="3">★★★☆☆ — Нормально</option><option value="2">★★☆☆☆ — Плохо</option><option value="1">★☆☆☆☆ — Очень плохо</option></select></div>
        <div class="wide"><label for="reviewText">Отзыв</label><textarea id="reviewText" maxlength="1500" placeholder="Поделитесь впечатлениями..."></textarea></div>
      </div>
      <div class="acts"><button class="pri" id="saveReview">Сохранить отзыв</button></div>
      <p class="note" id="reviewNotice">Отзывы сохраняются в общую базу и видны на всех устройствах. После отправки форма очищается — можно писать новый отзыв.</p>
    </div>
    <div class="review-list" id="reviewList"></div>
  </section>
</main>
<footer><div class="wrap">MESH · каталог 3D-моделей</div></footer>

<div class="modal" id="mAdd"><div class="box">
  <h3>Новая модель</h3>
  <label>Файл модели</label><input type="file" id="file" accept=".stl,.obj,.fbx,.glb,.gltf,.3mf,.blend,.step,.stp">
  <label>Картинка модели (необязательно; для STL и OBJ создаётся автоматически)</label><input type="file" id="img" accept="image/*">
  <label>Название</label><input id="name" maxlength="80" placeholder="Например: Брелок «Сова»">
  <label>Расширение файла</label>
  <select id="ext"><option>STL</option><option>OBJ</option><option>FBX</option><option>GLB</option><option>GLTF</option><option>3MF</option><option>BLEND</option><option>STEP</option></select>
  <label>Описание</label><textarea id="desc" maxlength="500" placeholder="Размеры, материал, заметки по печати..."></textarea>
  <label>Цена, TMT (необязательно)</label><input id="price" type="number" min="0" step="1" inputmode="numeric" placeholder="Например: 250">
  <div class="err" id="err"></div>
  <div class="acts"><button id="cancelAdd">Отмена</button><button class="pri" id="saveBtn">Сохранить модель</button></div>
</div></div>

<div class="modal" id="mConvert"><div class="box">
  <h3>Преобразовать модель в STL</h3>
  <label>Категория</label><select id="convertCategory"><option value="">Выберите категорию</option><option>Брелки</option><option>Статуэтки</option><option>Вазы</option><option>Новогодние игрушки</option><option>Гаджеты</option><option>Детали</option><option>Органайзеры</option></select>
  <label>Модель</label><select id="convertModel"><option value="">Сначала выберите категорию</option></select>
  <p class="note">Поддерживаются модели STL, OBJ, GLB, GLTF, FBX и 3MF, если геометрия читается браузером. STEP и BLEND напрямую не конвертируются.</p>
  <canvas id="cvc" style="display:none;height:260px;margin-top:12px"></canvas>
  <div class="err" id="convertErr"></div>
  <div class="acts"><button id="cancelConvert">Отмена</button><button id="prevConvert">Предварительный просмотр в 3D</button><button class="pri" id="runConvert">Скачать STL</button></div>
</div></div>
<div class="modal" id="mCat"><div class="box">
  <h3>В какую категорию сохранить?</h3>
  <div class="pick" id="pick"></div>
  <div class="acts"><button id="backCat">Назад</button></div>
</div></div>

<div class="modal" id="mView"><div class="box big">
  <h3 id="vTitle"></h3>
  <canvas id="cv"></canvas>
  <img id="vImg" class="vimg" alt="">
  <p class="note" id="vNote"></p>
  <div class="meta" id="vMeta" style="margin-top:12px"></div>
  <p id="vDesc" class="note"></p>
  <div class="acts"><button id="closeView">Закрыть</button><button class="pri" id="buyBtn">Предзаказ</button><button class="pri" id="purchBtn">Купить</button></div>
</div></div>

<div class="splash" id="splash"><div><h1>MESH</h1><p>Каталог 3D-моделей</p><div class="spbtns"><button class="pri" id="enterReg">Зарегистрироваться</button><button id="enter">Продолжить без регистрации ♪</button></div></div></div>
<button id="snd" aria-label="Мелодия">♪</button>
<div class="mpanel" id="mpanel"><div class="mnow">Сейчас играет:<b id="mname">—</b></div>
<label class="vol"><span>🔉</span><input type="range" id="mVol" min="0" max="100" step="1" value="80" aria-label="Громкость"><span id="mVolN">80%</span></label>
<div class="mbtns"><button class="danger" id="mDel">Удалить</button><button class="pri" id="mSave">Сохранить</button><button id="mChange">Сменить мелодию</button></div>
<p class="note" id="mNote" style="margin:10px 0 0"></p></div>
<div class="modal" id="mMel" style="z-index:70"><div class="box"><h3>Выберите мелодию</h3><div class="mlist" id="mlist"></div>
<h4 style="margin:20px 0 8px">Мои мелодии</h4><div class="mlist" id="ulist"></div>
<label class="filebtn" id="mAddFile">+ Добавить свою мелодию<input type="file" id="mFile" accept="audio/*,.mp3,.m4a,.wav,.ogg,.aac,.flac"></label>
<p class="note">Свой файл (mp3, m4a, wav, до 30 МБ) остаётся только на вашем устройстве и никому не передаётся. Нажмите «Выбрать», чтобы мелодия заиграла, затем «Сохранить» в панели, и она будет играть при каждом вашем заходе.</p>
<div class="acts"><button id="mClose">Закрыть</button></div></div></div>
<div class="modal" id="mReg" style="z-index:120"><div class="box">
<h3>Регистрация</h3><p class="note" id="regWhy" style="margin-top:0"></p>
<label for="regContact">Почта</label><input id="regContact" type="email" maxlength="60" autocomplete="email" inputmode="email" placeholder="name@mail.com">
<label class="consent"><input type="checkbox" id="regOk"><span>Согласен на обработку моих данных. Их видит только владелец сайта.</span></label>
<div class="err" id="regErr"></div>
<div class="acts"><button id="regCancel">Отмена</button><button class="pri" id="regSave">Зарегистрироваться</button></div>
</div></div>
<div class="modal" id="mDl" style="z-index:120"><div class="box">
<h3>Скачать модель</h3><p class="note" id="dlWhy" style="margin-top:0"></p>
<label for="dlEmail">Ваша почта</label><input id="dlEmail" type="email" maxlength="60" autocomplete="email" inputmode="email" placeholder="name@mail.com">
<label class="consent"><input type="checkbox" id="dlOk"><span>Согласен на обработку моей почты. Её видит только владелец сайта.</span></label>
<div class="err" id="dlErr"></div>
<div class="acts"><button id="dlCancel">Отмена</button><button class="pri" id="dlGo">Скачать</button></div>
</div></div>
<div class="modal adm" id="mAdmin" style="z-index:110"><div class="box big">
<h3>Заявки</h3>
        <div class="rgrid"><div class="card"><h3>Покупки</h3><div id="admBuys"></div></div><div class="card"><h3>Регистрации</h3><div id="admUsers"></div></div><div class="card"><h3>Предзаказы</h3><div id="admOrders"></div></div></div>
<div class="acts"><button id="admClose">Закрыть</button></div>
</div></div>
<div class="modal" id="mPrice" style="z-index:120"><div class="box">
<h3>Цена модели</h3><p class="note" id="prName" style="margin-top:0"></p>
<label for="prVal">Цена, TMT</label><input id="prVal" type="number" min="0" step="1" inputmode="numeric" placeholder="Например: 250">
<p class="note">Оставьте пустым, чтобы показывать «Цена по запросу».</p>
<div class="err" id="prErr"></div>
<div class="acts"><button id="prCancel">Отмена</button><button class="pri" id="prSave">Сохранить цену</button></div>
</div></div>
<div class="modal" id="mBuy" style="z-index:120"><div class="box">
<h3>Купить</h3><p class="note" id="buyWhy" style="margin-top:0"></p>
<label for="buySurname">Фамилия</label><input id="buySurname" maxlength="40" autocomplete="family-name" placeholder="Иванов">
<label for="buyName">Имя</label><input id="buyName" maxlength="40" autocomplete="given-name" placeholder="Иван">
<label for="buyEmail">Почта</label><input id="buyEmail" type="email" maxlength="60" autocomplete="email" inputmode="email" placeholder="name@mail.com">
<label>К какому сроку нужна готовая модель</label>
<div class="row2"><input id="buyDate" type="date" aria-label="Дата"><input id="buyTime" type="time" value="12:00" aria-label="Время"></div>
<p class="note" id="buyDay" style="margin:6px 0 0"></p>
<label class="consent"><input type="checkbox" id="buyOk"><span>Согласен на обработку моих данных. Их видит только владелец сайта.</span></label>
<div class="err" id="buyErr"></div>
<div class="acts"><button id="buyCancel">Отмена</button><button class="pri" id="buyGo">Отправить заказ</button></div>
</div></div>
<div class="modal" id="mPre" style="z-index:120"><div class="box">
<h3>Предзаказ</h3><p class="note" id="preWhy" style="margin-top:0"></p>
<label for="preSurname">Фамилия</label><input id="preSurname" maxlength="40" autocomplete="family-name" placeholder="Иванов">
<label for="preName">Имя</label><input id="preName" maxlength="40" autocomplete="given-name" placeholder="Иван">
<label for="prePhone">Номер телефона</label><input id="prePhone" type="tel" maxlength="25" autocomplete="tel" inputmode="tel" placeholder="+994 50 123 45 67">
<label class="consent"><input type="checkbox" id="preOk"><span>Согласен на обработку моих данных. Их видит только владелец сайта.</span></label>
<div class="err" id="preErr"></div>
<div class="acts"><button id="preCancel">Отмена</button><button class="pri" id="preGo">Отправить предзаказ</button></div>
</div></div>
<div class="modal" id="mProf" style="z-index:120"><div class="box"><h3>Ваш профиль</h3><p id="profInfo"></p>
<div class="acts"><button id="profOut">Выйти</button><button class="pri" id="profClose">Закрыть</button></div></div></div>
<div id="toast" role="status" style="position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);width:max-content;max-width:min(92vw,520px);background:var(--panel);color:var(--tx);border:1px solid var(--ac);border-radius:10px;padding:12px 16px;z-index:130;display:none;box-shadow:0 8px 30px rgba(0,0,0,.4)"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/libs/fflate.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/FBXLoader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/3MFLoader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/exporters/STLExporter.js"></script>
<script>
const CATS=['Брелки','Статуэтки','Вазы','Новогодние игрушки','Гаджеты','Детали','Органайзеры'];
let models=[],filter='Все',pending=null,votes=[],drafts={},rateNote={},rateFilter='Все',addMode='cat',rateDirty=false;
const $=id=>document.getElementById(id);

/* SEC-START */
const EXTS=['STL','OBJ','FBX','GLB','GLTF','3MF','BLEND','STEP'];
const str=(x,n)=>typeof x==='string'?x.slice(0,n):'';
const num=x=>(typeof x==='number'||(typeof x==='string'&&x.trim()!==''))&&Number.isFinite(+x)?+x:NaN;
function cleanVote(v){
  if(!v||typeof v!=='object')return null;
  const mid=num(v.mid),rating=Math.round(num(v.rating)),date=num(v.date);
  if(!Number.isFinite(mid)||!(rating>=1&&rating<=10)||(v.verdict!=='like'&&v.verdict!=='dislike'))return null;
  const name=str(v.name,60).trim(),text=str(v.text,1000).trim();if(!name||!text)return null;
  return{vid:str(v.vid,40),mid,verdict:v.verdict,rating,name,text,date:Number.isFinite(date)?date:0,pend:v.pend?1:0};
}
function cleanReview(r){
  if(!r||typeof r!=='object')return null;
  const rating=Math.round(num(r.rating)),date=num(r.date);
  if(!(rating>=1&&rating<=5))return null;
  const name=str(r.name,60).trim(),text=str(r.text,1500).trim();if(!name||!text)return null;
  return{rid:str(r.rid,40),name,text,rating,date:Number.isFinite(date)?date:0,pend:r.pend?1:0};
}
function cleanModel(m){
  if(!m||typeof m!=='object')return null;
  const id=num(m.id);if(!Number.isFinite(id))return null;
  const ext=String(m.ext).toUpperCase();if(!EXTS.includes(ext))return null;
  const cat=m.pick?'Оценка':(CATS.includes(m.cat)?m.cat:null);if(!cat)return null;
  const img=typeof m.img==='string'&&/^data:image\/(jpeg|png|webp|gif);base64,[A-Za-z0-9+\/=]*$/.test(m.img)?m.img:'';
  const assetId=typeof m.assetId==='string'&&/^[0-9A-Za-z_-]{8,80}$/.test(m.assetId)?m.assetId:'';
  const size=num(m.size);
  return{id,pick:!!m.pick,name:str(m.name,80),ext,desc:str(m.desc,500),cat,size:Number.isFinite(size)&&size>0?size:0,img,auto:!!m.auto,assetId,price:(()=>{const q=num(m.price);return Number.isFinite(q)&&q>0&&q<1e7?Math.round(q):0})()};
}
let lastPost=0;const tooFast=()=>{const n=Date.now();if(n-lastPost<8000)return true;lastPost=n;return false};
/* SEC-END */
/* ---------- storage: shared cloud db (synced across devices), fallback IndexedDB ---------- */
let db=null,cdb=null,cassets=null,cloud=false,canWrite=false;
function idb(mode,fn){return new Promise((res,rej)=>{try{const t=db.transaction('m',mode),r=fn(t.objectStore('m'));t.oncomplete=()=>res(r&&r.result);t.onerror=()=>rej(t.error)}catch(e){rej(e)}})}
async function getBuf(m){
  if(m.buf)return m.buf;
  if(!m.assetId)return null;
  const r=await fetch('/_blob/'+m.assetId);
  if(!r.ok)throw new Error('Файл не загрузился из хранилища (код '+r.status+').');
  const raw=new Uint8Array(await r.arrayBuffer());
  let dec=null;
  try{
    const txt=new TextDecoder().decode(raw).replace(/\s+/g,'');
    if(txt.length&&/^[A-Za-z0-9+\/]*={0,2}$/.test(txt)){const bin=atob(txt);dec=new Uint8Array(bin.length);for(let i=0;i<bin.length;i++)dec[i]=bin.charCodeAt(i)}
  }catch(e){dec=null}
  const want=m.size||0;
  let out;
  if(dec&&(!want||dec.length===want))out=dec;
  else if(want&&raw.length===want)out=raw;
  else out=dec||raw;
  m.buf=out.buffer.slice(out.byteOffset,out.byteOffset+out.byteLength);
  m.bufOk=!want||m.buf.byteLength===want;
  return m.buf;
}
async function initDB(){
  try{if(window.claude&&claude.use){cdb=await claude.use('db')}}catch(e){cdb=null}
  try{if(cdb)cassets=await claude.use('assets')}catch(e){cassets=null}
  if(cdb){
    cloud=true;canWrite=!!cassets;
    await new Promise(res=>{
      const t=setTimeout(res,10000);
      cdb.collection('models').onSnapshot(snap=>{
        const old=new Map(models.map(m=>[m.id,m]));
        models=snap.docs.map(d=>{const x=cleanModel(d.data());if(!x)return null;const prev=old.get(x.id);return Object.assign({},x,prev&&prev.buf?{buf:prev.buf}:{})}).filter(Boolean);
        clearTimeout(t);res();if(window.render&&document.getElementById('grid'))render();
      },()=>{clearTimeout(t);res()});
    });
    return;
  }
  try{await new Promise((res,rej)=>{const r=indexedDB.open('mesh-models',1);r.onupgradeneeded=()=>r.result.createObjectStore('m',{keyPath:'id'});r.onsuccess=()=>{db=r.result;res()};r.onerror=()=>rej()});
    models=(await idb('readonly',s=>s.getAll()))||[]}catch(e){db=null;models=[]}
  canWrite=true;
}
function cloudDoc(m){const {buf,tried,...rest}=m;return rest}
async function persist(m){
  if(!canWrite)return;
  if(cloud){await cdb.doc('models/'+m.id).set(cloudDoc(m));return}
  if(db){try{await idb('readwrite',s=>s.put(m))}catch(e){}}
}
async function unpersist(id){
  if(cloud){
    try{const m=models.find(x=>x.id===id);await cdb.doc('models/'+id).delete();
      if(m&&m.assetId&&cassets){try{await cassets.delete(m.assetId)}catch(e){}}}catch(e){console.error(e)}
    return;
  }
  if(db){try{await idb('readwrite',s=>s.delete(id))}catch(e){}}
}

/* ---------- UI ---------- */
const fmt=b=>b>1048576?(b/1048576).toFixed(1)+' МБ':Math.max(1,Math.round(b/1024))+' КБ';
const esc=s=>String(s==null?'':s).replace(/[&<>"'`]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;','`':'&#96;'}[c]));
const fmtP=n=>Number(n).toLocaleString('ru-RU');
const priceTag=m=>m.price?`<div class="price"><small>Цена</small><div class="pv"><b>${fmtP(m.price)}</b><i>TMT</i></div></div>`:'<div class="price none"><small>Цена</small><span>по запросу</span></div>';
function render(){
  $('cats').innerHTML=CATS.map(c=>`<button class="cat" data-c="${c}"><span class="n">${models.filter(m=>!m.pick&&m.cat===c).length}</span><b>${c}</b><small>Смотреть категорию</small></button>`).join('');
  $('tabs').innerHTML=['Все',...CATS].map(c=>`<button class="${c===filter?'on':''}" data-c="${c}">${c}</button>`).join('');
  const list=models.filter(m=>!m.pick&&(filter==='Все'||m.cat===filter)).sort((a,b)=>b.id-a.id);
  $('grid').innerHTML=list.length?list.map(m=>`<div class="card">${m.img?`<img class="thumb" data-v="${m.id}" src="${m.img}" alt="">`:`<div class="thumb" data-v="${m.id}">${m.ext}</div>`}<div class="meta"><span class="c">${m.cat}</span><span class="f">${m.ext}</span><span>${fmt(m.size)}</span></div><h3>${esc(m.name)}</h3><p>${esc(m.desc)||'Без описания'}</p>${priceTag(m)}<div class="row"><button class="pri" data-v="${m.id}">Смотреть</button><button data-buy="${m.id}">Предзаказ</button><button class="pri" data-purchase="${m.id}">Купить</button><button class="adm" data-price="${m.id}">Цена</button><button class="danger adm" data-d="${m.id}">Удалить</button></div></div>`).join(''):`<div class="empty">В этой категории пока нет моделей. </div>`;
  rateRender();
}
document.addEventListener('click',e=>{
  const t=e.target.closest('button,.thumb');if(!t)return;
  if(t.dataset.c){filter=t.dataset.c;render();if(t.classList.contains('cat'))$('view').scrollIntoView()}
  if(t.dataset.v)openView(+t.dataset.v);
  if(t.dataset.d&&canWrite&&confirm('Удалить модель?')){const id=+t.dataset.d;models=models.filter(m=>m.id!==id);unpersist(id);votes.filter(v=>v.mid===id).forEach(v=>{if(cdb)cdb.doc('votes/'+v.vid).delete().catch(()=>{})});render()}
  if(t.dataset.pick)finalSave(t.dataset.pick);
});
$('pick').innerHTML=CATS.map(c=>`<button data-pick="${c}">${c}</button>`).join('');
$('goView').onclick=()=>{filter='Все';render();$('view').scrollIntoView()};

/* ---------- rate section ---------- */
function votesOf(id){return votes.filter(v=>v.mid===id)}
function rateCard(m){
  const vs=votesOf(m.id).sort((a,b)=>b.date-a.date),likes=vs.filter(v=>v.verdict==='like').length,dis=vs.length-likes;
  const avg=vs.length?(vs.reduce((a,v)=>a+v.rating,0)/vs.length).toFixed(1):'—',d=drafts[m.id]||{};
  const chips=(likes?'<span class="f">Нравится</span>':'')+(dis?'<span class="c">Не нравится</span>':'');
  return `<div class="card">${m.img?`<img class="thumb" data-v="${m.id}" src="${m.img}" alt="">`:`<div class="thumb" data-v="${m.id}">${m.ext}</div>`}
<div class="meta"><span class="f">${m.ext}</span><span>${fmt(m.size)}</span>${chips}</div><h3>${esc(m.name)}</h3><p>${esc(m.desc)||'Без описания'}</p>
<div class="score"><span>✓ ${likes}</span><span>✗ ${dis}</span><span>Средняя оценка: ${avg}</span></div>
<div class="row"><button class="pri" data-v="${m.id}">Смотреть</button><button class="danger adm" data-d="${m.id}">Удалить</button></div>
<div class="rform"><div class="vbtns"><button class="like ${d.verdict==='like'?'on':''}" data-vd="like" data-m="${m.id}">✓ Нравится</button><button class="dis ${d.verdict==='dislike'?'on':''}" data-vd="dislike" data-m="${m.id}">✗ Не нравится</button></div>
<select data-dr="rating" data-m="${m.id}"><option value="">Оценка от 1 до 10</option>${[1,2,3,4,5,6,7,8,9,10].map(n=>`<option value="${n}" ${+d.rating===n?'selected':''}>${n}</option>`).join('')}</select>
<input data-dr="name" data-m="${m.id}" maxlength="60" placeholder="Ваше имя" value="${esc(d.name||'')}">
<textarea data-dr="text" data-m="${m.id}" maxlength="1000" placeholder="${d.verdict==='dislike'?'Почему не понравилась модель?':d.verdict==='like'?'Почему понравилась модель?':'Напишите, почему понравилась или не понравилась'}">${esc(d.text||'')}</textarea>
<button class="pri" data-send="${m.id}">Отправить оценку</button><p class="note" style="margin:0">${esc(rateNote[m.id]||'')}</p></div>
${vs.map(v=>`<div class="vr"><b>${v.verdict==='like'?'✓':'✗'} ${esc(v.name)}</b> · ${v.rating}/10<p>${esc(v.text)}</p><small class="note">${new Date(v.date).toLocaleString('ru-RU')}</small></div>`).join('')}</div>`;
}
function rateRender(force){
  const el=$('rateGrid');if(!el)return;
  if(!force&&document.activeElement&&el.contains(document.activeElement)&&/INPUT|TEXTAREA|SELECT/.test(document.activeElement.tagName)){rateDirty=true;return}
  rateDirty=false;
  $('rateTabs').innerHTML=['Все','Нравится','Не нравится'].map(t=>`<button class="${t===rateFilter?'on':''}" data-rt="${t}">${t}</button>`).join('');
  const kind={'Нравится':'like','Не нравится':'dislike'}[rateFilter],picks=models.filter(m=>m.pick).sort((a,b)=>b.id-a.id);
  const list=picks.filter(m=>!kind||votesOf(m.id).some(v=>v.verdict===kind));
  el.innerHTML=list.length?list.map(rateCard).join(''):`<div class="empty">${picks.length?'В этой категории пока ничего нет.':'Пока нет моделей для оценки.'}</div>`;
}
document.addEventListener('focusout',()=>{if(rateDirty)setTimeout(()=>{const a=document.activeElement;if(!(a&&$('rateGrid').contains(a)&&/INPUT|TEXTAREA|SELECT/.test(a.tagName)))rateRender()},200)});
document.addEventListener('input',e=>{const t=e.target;if(t.dataset&&t.dataset.dr){const k=t.dataset.m;drafts[k]=drafts[k]||{};drafts[k][t.dataset.dr]=t.value}});
document.addEventListener('click',e=>{
  const t=e.target.closest('button');if(!t)return;
  if(t.dataset.rt){rateFilter=t.dataset.rt;rateRender(true)}
  if(t.dataset.vd){const k=t.dataset.m;drafts[k]=drafts[k]||{};drafts[k].verdict=t.dataset.vd;rateRender(true)}
  if(t.dataset.send)sendVote(t.dataset.send);
});
async function sendVote(k){
  const mid=+k,d=drafts[k]||{},say=x=>{rateNote[k]=x;rateRender(true)};
  if(tooFast())return say('Подождите несколько секунд перед следующей оценкой.');
  if(!d.verdict)return say('Выберите ✓ или ✗.');
  if(!d.rating)return say('Выберите оценку от 1 до 10.');
  if(!(d.name||'').trim())return say('Введите имя.');
  if(!(d.text||'').trim())return say('Напишите, почему понравилась или не понравилась.');
  const v={vid:Date.now().toString(36)+Math.random().toString(36).slice(2,7),mid,verdict:d.verdict,rating:+d.rating,name:d.name.trim(),text:d.text.trim(),date:Date.now()};
  drafts[k]={};votes=votes.concat([Object.assign({pend:1},v)]);rateNote[k]='Сохраняю…';rateRender(true);
  let ok=false;
  if(cdb){try{await cdb.doc('votes/'+v.vid).set(v);ok=true;rateNote[k]='Оценка сохранена. Можно написать следующую.'}catch(e){console.error(e)}}
  if(!ok){try{const a=localVotes();a.push(v);localStorage.setItem('mesh-votes',JSON.stringify(a));ok=true;rateNote[k]='Сохранено только в этом браузере.'}catch(e){}}
  if(!ok){votes=votes.filter(x=>x.vid!==v.vid);drafts[k]=d;rateNote[k]='Не удалось сохранить.'}
  rateRender(true);
}
$('addPick').onclick=()=>openAdd('pick');
$('goRate').onclick=()=>$('rate').scrollIntoView({behavior:'smooth'});

/* ---------- add model ---------- */
function openAdd(mode){if(!canWrite)return;addMode=mode==='pick'?'pick':'cat';$('mAdd').querySelector('h3').textContent=addMode==='pick'?'Новая модель для оценки':'Новая модель';$('file').value='';$('img').value='';$('name').value='';$('desc').value='';$('price').value='';$('err').textContent='';pending=null;$('mAdd').classList.add('open')}
$('addBtn').onclick=$('addBtn2').onclick=openAdd;
$('cancelAdd').onclick=()=>$('mAdd').classList.remove('open');
$('file').onchange=()=>{
  const f=$('file').files[0];if(!f)return;
  const x=f.name.split('.').pop().toUpperCase();
  const o=[...$('ext').options].find(o=>o.value===x||(x==='STP'&&o.value==='STEP'));if(o)$('ext').value=o.value;
  if(!$('name').value)$('name').value=f.name.replace(/\.[^.]+$/,'');
};
$('saveBtn').onclick=()=>{
  const f=$('file').files[0],name=$('name').value.trim();
  if(!f){$('err').textContent='Выберите файл модели.';return}
  if(!name){$('err').textContent='Введите название.';return}
  if(!EXTS.includes(f.name.split('.').pop().toUpperCase().replace('STP','STEP'))){$('err').textContent='Недопустимый тип файла.';return}
  if(f.size>(cloud?14:50)*1048576){$('err').textContent='Файл больше '+(cloud?14:50)+' МБ.';return}
  pending={file:f,img:$('img').files[0]||null,name,ext:$('ext').value,desc:$('desc').value.trim(),price:Math.max(0,Math.round(+$('price').value)||0)};
  if(addMode==='pick'){$('mAdd').classList.remove('open');finalSave('Оценка',true);return}
  $('mAdd').classList.remove('open');$('mCat').classList.add('open');
};
$('backCat').onclick=()=>{$('mCat').classList.remove('open');$('mAdd').classList.add('open')};
async function finalSave(cat,isPick){
  const p=pending;if(!p||!canWrite)return;
  const buf=await p.file.arrayBuffer();
  const m={id:Date.now(),pick:!!isPick,price:p.price||0,name:p.name,ext:p.ext,desc:p.desc,cat,size:p.file.size,buf,img:'',auto:false};
  try{if(p.img){m.img=await imgToURL(p.img)}else{m.img=await thumbFromBuf(p.ext,buf);m.auto=!!m.img}}catch(e){}
  const fail=msg=>{$('mCat').classList.remove('open');$('mAdd').classList.add('open');$('err').textContent=msg};
  if(cloud){
    if(!cassets){fail('Добавлять модели может только владелец страницы (войдите в свой аккаунт).');return}
    try{
      const u=new Uint8Array(buf);let bin='';for(let i=0;i<u.length;i+=32768)bin+=String.fromCharCode.apply(null,u.subarray(i,i+32768));
      const a=await cassets.upload(new Blob([btoa(bin)],{type:'text/plain'}));m.assetId=a.id;
      const tmp={assetId:a.id,size:m.size};await getBuf(tmp);
      if(tmp.bufOk===false){try{await cassets.delete(a.id)}catch(e){}throw new Error('хранилище исказило файл, попробуйте ещё раз')}
    }catch(e){fail('Не удалось загрузить файл: '+((e&&(e.message||e.code))||e));return}
  }
  try{await persist(m)}catch(e){fail('Не удалось сохранить: '+((e&&(e.message||e.code))||e));return}
  if(!cloud||!models.some(x=>x.id===m.id))models.push(m);
  pending=null;
  $('mCat').classList.remove('open');if(m.pick){render();$('rate').scrollIntoView()}else{filter=cat;render();$('view').scrollIntoView()}
}

/* ---------- viewer ---------- */
function parseSTL(buf){
  const dv=new DataView(buf);let pos=[];
  const L=buf.byteLength,N=L>=84?dv.getUint32(80,true):0,txt=new TextDecoder().decode(new Uint8Array(buf,0,Math.min(L,2000)));
  const asciiLike=/^\s*solid/i.test(txt)&&/facet/i.test(txt);
  if(L>=84&&N>0&&84+N*50<=L&&(!asciiLike||84+N*50===L)){
    const n=N;
    for(let i=0;i<n;i++){const o=84+i*50+12;for(let k=0;k<9;k++)pos.push(dv.getFloat32(o+k*4,true))}
  }else{
    const t=new TextDecoder().decode(buf),re=/vertex\s+(\S+)\s+(\S+)\s+(\S+)/g;let r;
    while((r=re.exec(t)))pos.push(+r[1],+r[2],+r[3]);
  }
  return pos;
}
function parseOBJ(buf){
  const v=[],pos=[];
  for(const l of new TextDecoder().decode(buf).split('\n')){
    const p=l.trim().split(/\s+/);
    if(p[0]==='v')v.push([+p[1],+p[2],+p[3]]);
    else if(p[0]==='f'){const ix=p.slice(1).map(s=>{let i=parseInt(s);return i<0?v.length+i:i-1});
      for(let i=1;i<ix.length-1;i++)for(const j of [ix[0],ix[i],ix[i+1]])if(v[j])pos.push(...v[j])}
  }
  return pos;
}
function imgToURL(f){return new Promise((res,rej)=>{const u=URL.createObjectURL(f),i=new Image();i.onload=()=>{const k=Math.min(1,640/i.width),c=document.createElement('canvas');c.width=i.width*k;c.height=i.height*k;c.getContext('2d').drawImage(i,0,0,c.width,c.height);URL.revokeObjectURL(u);res(c.toDataURL('image/jpeg',.82))};i.onerror=rej;i.src=u})}
const MAT=()=>new THREE.MeshStandardMaterial({color:0x3dd6c6,metalness:.2,roughness:.45,side:THREE.DoubleSide});
function sniffExt(buf,ext){
  try{
    const u=new Uint8Array(buf,0,Math.min(buf.byteLength,32)),h=String.fromCharCode.apply(null,u);
    if(h.startsWith('glTF'))return 'GLB';
    if(h.startsWith('Kaydara FBX Binary'))return 'FBX';
    if(u[0]===0x50&&u[1]===0x4B)return '3MF';
  }catch(e){}
  return ext;
}
async function loadObject(ext,buf,normalize=true){
  ext=sniffExt(buf,ext);
  let obj=null;
  if(ext==='STL'||ext==='OBJ'){
    let pos=ext==='STL'?parseSTL(buf):parseOBJ(buf);
    if(pos.length<9)pos=ext==='STL'?parseOBJ(buf):parseSTL(buf);
    if(pos.length<9)return null;
    const g=new THREE.BufferGeometry();g.setAttribute('position',new THREE.Float32BufferAttribute(pos,3));g.computeVertexNormals();
    obj=new THREE.Mesh(g,MAT());
  }else if(ext==='GLB'||ext==='GLTF'){
    const data=ext==='GLTF'?new TextDecoder().decode(buf):buf;
    obj=(await new Promise((res,rej)=>new THREE.GLTFLoader().parse(data,'',res,rej))).scene;
  }else if(ext==='FBX'){obj=new THREE.FBXLoader().parse(buf,'')}
  else if(ext==='3MF'){obj=new THREE.ThreeMFLoader().parse(buf)}
  if(!obj)return null;
  let tris=0;
  obj.traverse(n=>{if(n.isMesh&&n.geometry){const g=n.geometry;tris+=Math.round((g.index?g.index.count:(g.attributes.position?g.attributes.position.count:0))/3)}});
  if(!tris)return null;
  obj.updateMatrixWorld(true);
  const box=new THREE.Box3().setFromObject(obj);if(box.isEmpty())return null;
  const c=box.getCenter(new THREE.Vector3()),z=box.getSize(new THREE.Vector3());
  if(!normalize){obj.userData={tris,size:z};return obj}
  const inner=new THREE.Group();inner.add(obj);inner.position.copy(c).negate();
  const w=new THREE.Group();w.add(inner);w.scale.setScalar(2/Math.max(z.x,z.y,z.z||1));
  const o=new THREE.Group();o.add(w);if(ext==='STL'||ext==='OBJ'||ext==='3MF')o.rotation.x=-Math.PI/2;
  o.userData={tris,size:z};return o;
}
function mkScene(o){const sc=new THREE.Scene();sc.add(o,new THREE.AmbientLight(0xffffff,.65));const dl=new THREE.DirectionalLight(0xffffff,.9);dl.position.set(3,4,5);sc.add(dl);return sc}
async function thumbFromBuf(ext,buf){
  try{
    const o=await loadObject(ext,buf);if(!o)return '';
    const root=new THREE.Group();root.add(o);root.rotation.set(.35,.6,0);
    const cv=document.createElement('canvas'),r=new THREE.WebGLRenderer({canvas:cv,antialias:true,preserveDrawingBuffer:true});
    r.setSize(480,320,false);r.setClearColor(0x161b23,1);
    const cam=new THREE.PerspectiveCamera(45,1.5,.1,100);cam.position.z=4;
    r.render(mkScene(root),cam);const u=cv.toDataURL('image/jpeg',.85);r.dispose();return u;
  }catch(e){return ''}
}
let rd=null,raf=0,viewTok=0;
function stopView(){viewTok++;cancelAnimationFrame(raf);if(rd){rd.dispose();rd=null}}
async function openView(id){
  window.curViewId=id;
  const m=models.find(x=>x.id===id);if(!m)return;
  $('vTitle').textContent=m.name;$('vDesc').textContent=m.desc||'Без описания';
  const base=`${m.price?`<span class="pr">${fmtP(m.price)} TMT</span>`:''}<span class="c">${m.cat}</span><span class="f">${m.ext}</span><span>${fmt(m.size)}</span>`;
  $('vMeta').innerHTML=base;$('mView').classList.add('open');stopView();
  const tok=viewTok,cv=$('cv'),vi=$('vImg');
  $('vNote').textContent='Чтение геометрии…';cv.style.display='none';vi.style.display='none';
  let o=null,why='';try{const bf=await getBuf(m);o=bf?await loadObject(m.ext,bf):null;if(!bf)why=' Файл модели не найден в хранилище.'}catch(e){o=null;why=' '+((e&&e.message)||e)}
  if(tok!==viewTok)return;
  vi.src=m.img||'';vi.style.display=m.img&&(!o||!m.auto)?'block':'none';
  if(!o){
    $('vNote').textContent=['BLEND','STEP'].includes(m.ext)?'Формат '+m.ext+' нельзя прочитать в браузере. Экспортируйте модель в STL, OBJ, GLB, FBX или 3MF. Показана загруженная картинка.':'Показ в 3D для этого файла недоступен, но его можно скачать кнопками ниже и открыть в OrcaSlicer.';
    return;
  }
  const d=o.userData.size;
  $('vMeta').innerHTML=base+`<span title="Треугольников">△ ${o.userData.tris.toLocaleString('ru')}</span><span title="Размеры в единицах модели">${d.x.toFixed(1)} × ${d.y.toFixed(1)} × ${d.z.toFixed(1)}</span>`;
  $('vNote').textContent='Геометрия прочитана. Тяните мышью или пальцем, чтобы вращать. Колесо — масштаб.';
  cv.style.display='block';
  const root=new THREE.Group();root.add(o);const sc=mkScene(root);
  const w=cv.clientWidth,h=380;
  rd=new THREE.WebGLRenderer({canvas:cv,antialias:true,alpha:true});rd.setPixelRatio(devicePixelRatio);rd.setSize(w,h,false);
  const cam=new THREE.PerspectiveCamera(45,w/h,.1,100);let dist=4;cam.position.z=dist;
  let drag=false,lx=0,ly=0,auto=true;
  cv.onpointerdown=e=>{drag=true;auto=false;lx=e.clientX;ly=e.clientY;cv.setPointerCapture(e.pointerId)};
  cv.onpointerup=()=>drag=false;
  cv.onpointermove=e=>{if(!drag)return;root.rotation.y+=(e.clientX-lx)*.01;root.rotation.x+=(e.clientY-ly)*.01;lx=e.clientX;ly=e.clientY};
  cv.onwheel=e=>{e.preventDefault();dist=Math.min(10,Math.max(1.5,dist+e.deltaY*.003));cam.position.z=dist};
  (function loop(){raf=requestAnimationFrame(loop);if(auto)root.rotation.y+=.008;rd.render(sc,cam)})();
}
$('closeView').onclick=()=>{$('mView').classList.remove('open');stopView()};
document.querySelectorAll('.modal').forEach(m=>m.addEventListener('pointerdown',e=>{if(e.target===m&&m.id==='mView'){$('closeView').click()}}));

async function backfill(){for(const m of models){if(m.img||m.tried)continue;m.tried=1;if(cloud&&!canWrite)continue;const bf=await getBuf(m).catch(()=>null);if(!bf)continue;const u=await thumbFromBuf(m.ext,bf);if(u){m.img=u;m.auto=true;await persist(m);render()}}}

/* ---------- customer reviews (browser-local demo storage) ---------- */
const REVIEW_KEY='mesh-customer-reviews-v1';
let reviews=[];
function localReviews(){try{return JSON.parse(localStorage.getItem(REVIEW_KEY)||'[]').map(cleanReview).filter(Boolean)}catch(e){return []}}
function renderReviews(){
  const list=reviews;
  $('reviewList').innerHTML=list.length?list.slice().sort((a,b)=>b.date-a.date).map(r=>`<article class="review"><strong>${esc(r.name)}</strong> <span class="meta">${'★'.repeat(r.rating)}${'☆'.repeat(5-r.rating)}</span><p>${esc(r.text)}</p><small>${new Date(r.date).toLocaleString('ru-RU')}</small></article>`).join(''):'<div class="empty">Пока нет отзывов. Будьте первым!</div>';
}
function localVotes(){try{return JSON.parse(localStorage.getItem('mesh-votes')||'[]').map(cleanVote).filter(Boolean)}catch(e){return []}}
function initVotes(){
  votes=localVotes();rateRender();
  if(!cdb)return;
  cdb.collection('votes').onSnapshot(snap=>{
    const remote=snap.docs.map(d=>cleanVote(d.data())).filter(Boolean),ids=new Set(remote.map(v=>v.vid));
    votes=remote.concat(votes.filter(v=>v.pend&&!ids.has(v.vid)));rateRender();
  },()=>{});
}
function initReviews(){initVotes();
  reviews=localReviews();renderReviews();
  if(!cdb)return;
  cdb.collection('reviews').onSnapshot(snap=>{
    const remote=snap.docs.map(d=>cleanReview(d.data())).filter(Boolean);
    const ids=new Set(remote.map(r=>r.rid));
    reviews=remote.concat(reviews.filter(r=>r.pend&&!ids.has(r.rid)));
    renderReviews();
  },()=>{$('reviewNotice').textContent='Не удалось загрузить общие отзывы.'});
}
$('saveReview').onclick=async()=>{
  const btn=$('saveReview');
  const name=$('reviewName').value.trim(),text=$('reviewText').value.trim(),rating=+$('reviewRating').value;
  if(!name||!text){$('reviewNotice').textContent='Заполните имя и текст отзыва.';return}
  if(tooFast()){$('reviewNotice').textContent='Подождите несколько секунд перед следующим отзывом.';return}
  const r={name,text,rating,date:Date.now(),rid:Date.now().toString(36)+Math.random().toString(36).slice(2,7)};
  /* сразу очищаем форму, чтобы можно было писать следующий отзыв */
  $('reviewName').value='';$('reviewText').value='';$('reviewRating').value='5';
  reviews=reviews.concat([Object.assign({pend:true},r)]);renderReviews();
  btn.disabled=true;
  let saved=false;
  if(cdb){
    try{await cdb.doc('reviews/'+r.rid).set(r);saved=true;$('reviewNotice').textContent='Отзыв сохранён. Можно написать следующий.'}
    catch(e){console.error(e)}
  }
  if(!saved){
    try{const all=localReviews();all.push(r);localStorage.setItem(REVIEW_KEY,JSON.stringify(all));$('reviewNotice').textContent=cdb?'Общая база недоступна — отзыв сохранён только в этом браузере.':'Отзыв сохранён в этом браузере. Можно написать следующий.'}
    catch(e){$('reviewNotice').textContent='Не удалось сохранить отзыв.';$('reviewName').value=name;$('reviewText').value=text;reviews=reviews.filter(x=>x.rid!==r.rid);renderReviews()}
  }
  btn.disabled=false;$('reviewName').focus();
};
$('goReviews').onclick=()=>$('reviews').scrollIntoView({behavior:'smooth'});
renderReviews();

/* ---------- model to STL conversion ---------- */
let convertSourceId=null;
$('cancelConvert').onclick=()=>{$('mConvert').classList.remove('open');stopPrev()};
$('convertModel').onchange=stopPrev;
let pRd=null,pRaf=0,pTok=0;
function stopPrev(){pTok++;cancelAnimationFrame(pRaf);if(pRd){pRd.dispose();pRd=null}$('cvc').style.display='none'}
$('prevConvert').onclick=async()=>{
  const id=+$('convertModel').value,m=models.find(x=>x.id===id);
  if(!$('convertCategory').value||!m){$('convertErr').textContent='Сначала выберите категорию и модель.';return}
  stopPrev();const tok=pTok;$('convertErr').textContent='Чтение геометрии…';
  let o=null,why='';try{const bf=await getBuf(m);if(!bf)why='Файл модели не найден в хранилище.';else o=await loadObject(m.ext,bf)}catch(e){o=null;why=(e&&e.message)||String(e)}
  if(tok!==pTok)return;
  if(!o){$('convertErr').textContent=['BLEND','STEP'].includes(m.ext)?'Формат '+m.ext+' нельзя просмотреть в браузере.':'Не удалось прочитать геометрию файла. '+why;return}
  $('convertErr').textContent='Предварительный просмотр: тяните, чтобы вращать, колесо — масштаб.';
  const cv=$('cvc');cv.style.display='block';
  const root=new THREE.Group();root.add(o);const sc=mkScene(root),w=cv.clientWidth||440,h=260;
  try{pRd=new THREE.WebGLRenderer({canvas:cv,antialias:true,alpha:true})}catch(e){$('convertErr').textContent='Браузер не поддерживает 3D (WebGL).';cv.style.display='none';return}
  pRd.setPixelRatio(devicePixelRatio);pRd.setSize(w,h,false);
  const cam=new THREE.PerspectiveCamera(45,w/h,.1,100);let dist=4;cam.position.z=dist;
  let drag=false,lx=0,ly=0,auto=true;
  cv.onpointerdown=e=>{drag=true;auto=false;lx=e.clientX;ly=e.clientY;cv.setPointerCapture(e.pointerId)};
  cv.onpointerup=()=>drag=false;
  cv.onpointermove=e=>{if(!drag)return;root.rotation.y+=(e.clientX-lx)*.01;root.rotation.x+=(e.clientY-ly)*.01;lx=e.clientX;ly=e.clientY};
  cv.onwheel=e=>{e.preventDefault();dist=Math.min(10,Math.max(1.5,dist+e.deltaY*.003));cam.position.z=dist};
  (function loop(){pRaf=requestAnimationFrame(loop);if(auto)root.rotation.y+=.008;pRd.render(sc,cam)})();
};
$('convertCategory').onchange=()=>{
  const cat=$('convertCategory').value;
  const found=models.filter(m=>m.cat===cat);
  $('convertModel').innerHTML='<option value="">Выберите модель</option>'+found.map(m=>`<option value="${m.id}">${esc(m.name)} (${m.ext})</option>`).join('');
};
$('runConvert').onclick=async()=>{
  const id=+$('convertModel').value,m=models.find(x=>x.id===id);
  if(!$('convertCategory').value||!m){$('convertErr').textContent='Выберите категорию и модель.';return}
  $('convertErr').textContent='Подготовка STL…';
  try{
    const bf=await getBuf(m);const obj=bf?await loadObject(m.ext,bf,false):null;
    if(!obj)throw new Error('Не удалось прочитать геометрию этой модели.');
    const exporter=new THREE.STLExporter();
    const data=exporter.parse(obj,{binary:true});
    const blob=new Blob([data],{type:'application/sla'});
    const fname=(m.name||'model').replace(/[\\/:*?"<>|]/g,'_')+'.stl';
    let dl=null;try{dl=window.claude&&claude.use?await claude.use('downloads'):null}catch(e){}
    if(dl){await dl.save({filename:fname,data:blob})}
    else{const url=URL.createObjectURL(blob),a=document.createElement('a');a.href=url;a.download=fname;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(url),1500)}
    $('convertErr').textContent='STL-файл подготовлен и скачивается.';
  }catch(e){$('convertErr').textContent=e.message||'Ошибка преобразования.'}
};

let toastT=0;function toast(t){const el=$('toast');el.textContent=t;el.style.display='block';clearTimeout(toastT);toastT=setTimeout(()=>{el.style.display='none'},14000)}
async function downloadSTL(m,say,mode){
  say('Чтение модели…');
  const bf=await getBuf(m);
  if(!bf)throw new Error('Файл модели не найден в хранилище.');
  if(m.bufOk===false)throw new Error('Файл модели в хранилище повреждён (размер не совпадает). Удалите эту модель и загрузите её заново.');
  const ext=sniffExt(bf,m.ext);
  const base=(m.name||'model').replace(/[\\/:*?"<>|]/g,'_').trim()||'model';
  const toU8=d=>d instanceof Uint8Array?d:d instanceof ArrayBuffer?new Uint8Array(d):(d&&ArrayBuffer.isView(d))?new Uint8Array(d.buffer,d.byteOffset,d.byteLength):null;
  const stlTris=u=>{if(!u||u.byteLength<134)return 0;const n=new DataView(u.buffer,u.byteOffset,u.byteLength).getUint32(80,true);return(n>0&&84+n*50<=u.byteLength)?n:0};
  let data=null,fileExt='stl',tris=0,converted=false;
  if(ext==='STL'){
    let n=0;try{n=Math.round(parseSTL(bf).length/9)}catch(e){}
    if(n>0){data=new Uint8Array(bf);tris=n;converted=true}
  }
  if(!data&&ext!=='STEP'){
    let obj=null;try{obj=await loadObject(ext,bf,false)}catch(e){obj=null}
    if(obj){
      let out=null;try{out=toU8(new THREE.STLExporter().parse(obj,{binary:true}))}catch(e){out=null}
      const n=stlTris(out);
      if(n>0){data=out;tris=n;converted=true}
    }
  }
  if(!data){data=new Uint8Array(bf);fileExt=ext.toLowerCase()}
  let dl=null;try{dl=window.claude&&claude.use?await claude.use('downloads'):null}catch(e){dl=null}
  if(!dl)throw new Error('Скачивание файлов недоступно в этом окне. Откройте сайт в браузере на компьютере.');
  if(typeof JSZip==='undefined')throw new Error('Не загрузилась библиотека архивов. Проверьте интернет и обновите страницу.');
  say('Упаковка файла…');
  const z=new JSZip();z.file((base.replace(/[^A-Za-z0-9._-]+/g,'_').replace(/^_+|_+$/g,'')||'model')+'.'+fileExt,data);
  const zip=await z.generateAsync({type:'blob',compression:'DEFLATE'});
  const zname=base+'_'+fileExt+'.zip';
  try{await dl.save({filename:zname,data:zip})}
  catch(e){
    const c=e&&e.code;
    throw new Error(c==='declined'?'Скачивание отменено.':c==='host_unavailable'?'Это приложение не умеет сохранять файлы. Откройте сайт в браузере на компьютере.':c==='rate_limited'?'Подождите несколько секунд и нажмите ещё раз.':'Не удалось сохранить файл ('+(c||(e&&e.message)||'ошибка')+').');
  }
  return{zname,fileExt,tris,converted:converted||ext==='STL'};
}
async function viewAction(kind){
  const say=t=>{$('vNote').textContent=t;toast(t)};
  const m=models.find(x=>x.id===window.curViewId);
  if(!m){say('Сначала откройте модель кнопкой «Смотреть».');return}
  say('Начинаю…');
  try{
    const r=await downloadSTL(m,say,kind);
    const info=r.tris?' (треугольников: '+r.tris.toLocaleString('ru')+')':'';
    if(kind==='orca')say('Скачан архив «'+r.zname+'»'+info+'. Распакуйте его и откройте файл .'+r.fileExt+' в OrcaSlicer: двойной клик или File → Import → Import 3D model (Ctrl+I).');
    else if(r.fileExt==='stl')say('Скачан архив «'+r.zname+'» с STL-файлом'+info+'. Распакуйте его и откройте .stl в OrcaSlicer (File → Import → Import 3D model, Ctrl+I).');
    else say('Этот формат нельзя превратить в STL прямо в браузере, поэтому скачан исходный файл в архиве «'+r.zname+'». Откройте его в OrcaSlicer и сохраните как STL: File → Export → Export plate as STL.');
  }catch(e){say((e&&e.message)||'Ошибка.')}
}

/* ---------- заставка и мелодии (все мелодии авторские, звук синтезируется в браузере) ---------- */
const MELODIES=[
 {id:'night',name:'Ретро-ночь',info:'Бегущие арпеджио, чёткий бит',bpm:100,seed:11,chords:[[57,60,64],[53,57,60],[55,59,62],[57,60,64]],lead:'sawtooth',cut:2400,bass:'triangle',kit:'four',bp:'q',pad:'sus'},
 {id:'dawn',name:'Рассвет',info:'Плавная мелодия, нарастающие аккорды',bpm:100,seed:23,chords:[[60,64,67],[55,59,62],[57,60,64],[53,57,60]],lead:'triangle',cut:3200,bass:'triangle',kit:'half',bp:'rf',pad:'swell',padv:.1,ldur:1.5,vib:3,pats:[[0,-1,1,-1,2,-1,1,-1],[2,-1,1,-1,0,-1,1,-1],[0,1,2,-1,3,-1,2,1],[4,-1,3,-1,2,-1,1,-1]]},
 {id:'cyber',name:'Киберпанк',info:'Резкие синкопы, жирный звук, бит',bpm:100,seed:37,chords:[[50,53,57],[58,62,65],[53,57,60],[48,52,55]],lead:'sawtooth',cut:3400,bass:'sawtooth',kit:'back',bp:'sync',pad:'pulse',ldur:.55,det:14,pats:[[0,-1,0,2,-1,2,4,-1],[0,-1,2,-1,2,4,-1,5],[1,-1,1,3,-1,3,5,-1],[0,0,-1,2,2,-1,4,3]]},
 {id:'calm',name:'Спокойствие',info:'Редкие длинные ноты, без ударных',bpm:100,seed:5,chords:[[53,57,60],[48,52,55],[50,53,57],[58,62,65]],lead:'sine',cut:2000,bass:'sine',kit:'none',bp:'hold',pad:'swell',padv:.16,ldur:3.6,vib:4,pats:[[0,-1,-1,-1,2,-1,-1,-1],[1,-1,-1,-1,3,-1,-1,-1],[2,-1,-1,-1,4,-1,-1,-1],[0,-1,-1,-1,1,-1,2,-1]]},
 {id:'arcade',name:'Аркада',info:'8-бит: быстрые пробежки, высокие ноты',bpm:100,seed:71,chords:[[52,55,59],[48,52,55],[55,59,62],[50,54,57]],lead:'square',cut:5200,bass:'square',kit:'chip',bp:'walk',pad:'none',ldur:.45,oct:12,pats:[[0,1,2,3,2,1,0,1],[4,3,2,1,0,1,2,3],[0,2,4,2,0,2,4,5],[3,2,1,0,1,2,3,4]]},
 {id:'neon',name:'Неон',info:'Пульсирующий бас вразрез, лёгкая хрипотца',bpm:100,seed:83,chords:[[48,51,55],[44,48,51],[46,50,53],[43,47,50]],lead:'sawtooth',cut:2800,bass:'sawtooth',kit:'off',bp:'off',pad:'sus',ldur:1.1,det:10,pats:[[0,-1,2,-1,3,-1,2,-1],[1,-1,3,-1,4,-1,3,-1],[2,-1,4,-1,5,-1,4,-1],[0,2,-1,3,-1,2,0,-1]]},
 {id:'forest',name:'Лес',info:'Тёплая, с покачиванием (свинг), ходящий бас',bpm:100,seed:97,chords:[[50,54,57],[55,59,62],[47,50,54],[52,55,59]],lead:'triangle',cut:2600,bass:'sine',kit:'half',bp:'walk',pad:'sus',swing:.12,pats:[[0,-1,1,2,-1,1,0,-1],[2,-1,1,0,-1,1,2,-1],[0,1,-1,2,3,-1,2,1],[3,-1,2,1,-1,0,-1,-1]]},
 {id:'ocean',name:'Океан',info:'Накатывающие волны, длинное звучание',bpm:100,seed:13,chords:[[57,61,64],[54,57,61],[50,54,57],[52,56,59]],lead:'sine',cut:2400,bass:'triangle',kit:'none',bp:'half',pad:'swell',padv:.12,ldur:2.8,vib:3,pats:[[0,-1,1,-1,2,-1,4,-1],[1,-1,2,-1,3,-1,5,-1],[2,-1,1,-1,0,-1,1,-1],[4,-1,2,-1,1,-1,0,-1]]},
 {id:'funk',name:'Фанк',info:'Короткие «стабы», свинг, прыгающий бас',bpm:100,seed:59,chords:[[55,58,62],[51,55,58],[53,57,60],[50,53,57]],lead:'square',cut:3000,bass:'sawtooth',kit:'break',bp:'funk',pad:'pulse',swing:.24,ldur:.4,pats:[[0,-1,2,-1,-1,1,-1,2],[1,-1,3,-1,-1,2,-1,3],[0,-1,-1,2,-1,4,2,-1],[2,-1,2,-1,-1,0,1,-1]]},
 {id:'space',name:'Космос',info:'Эхо, вибрато, редкие высокие ноты',bpm:100,seed:41,chords:[[52,55,59],[57,60,64],[53,57,60],[55,59,62]],lead:'triangle',cut:3600,bass:'sine',kit:'half',bp:'hold',pad:'swell',padv:.1,ldur:2.4,vib:5,echo:.38,oct:12,pats:[[0,-1,-1,5,-1,-1,2,-1],[1,-1,-1,4,-1,-1,3,-1],[2,-1,-1,5,-1,-1,0,-1],[3,-1,5,-1,-1,1,-1,-1]]}
];
const MKEY='mesh-melody';
let actx=null,curMel=null,melTimer=0,schedT=0,volNode=null;
function curVol(){try{const v=localStorage.getItem('mesh-vol');return v===null?.8:Math.min(1,Math.max(0,(+v||0)/100))}catch(e){return .8}}
const melById=id=>MELODIES.find(m=>m.id===id);
function getPref(){try{return localStorage.getItem(MKEY)}catch(e){return null}}
function setPref(v){try{if(v===null)localStorage.removeItem(MKEY);else localStorage.setItem(MKEY,v);return true}catch(e){return false}}
let userAu=null;
function stopMusic(){if(userAu){try{userAu.pause();URL.revokeObjectURL(userAu.src)}catch(e){}userAu=null}if(actx){try{actx.close()}catch(e){}actx=null}clearTimeout(melTimer);clearInterval(schedT)}
let userMels=[];
function udb(){return new Promise((res,rej)=>{try{const r=indexedDB.open('mesh-user-mel',1);r.onupgradeneeded=()=>r.result.createObjectStore('m',{keyPath:'id'});r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error)}catch(e){rej(e)}})}
async function uTx(mode,fn){const d=await udb();return new Promise((res,rej)=>{const t=d.transaction('m',mode),q=fn(t.objectStore('m'));t.oncomplete=()=>res(q&&q.result);t.onerror=()=>rej(t.error)})}
const uAll=()=>uTx('readonly',st=>st.getAll()).then(r=>r||[]);
const uPut=rec=>uTx('readwrite',st=>st.put(rec));
const uDel=id=>uTx('readwrite',st=>st.delete(id));
const uGet=id=>uTx('readonly',st=>st.get(id));
const KITS={
 four:{k:[.8,0,.8,0,.8,0,.8,0],s:[],h:[.1,.18,.1,.18,.1,.18,.1,.18]},
 back:{k:[.8,0,0,0,.8,0,0,0],s:[0,0,.7,0,0,0,.7,0],h:[.1,.18,.1,.18,.1,.18,.1,.18]},
 off:{k:[.8,0,0,0,.8,0,0,0],s:[],h:[0,.17,0,.17,0,.17,0,.17]},
 half:{k:[.7,0,0,0,0,0,0,0],s:[0,0,0,0,.4,0,0,0],h:[.07,0,.07,0,.07,0,.07,0]},
 chip:{k:[.5,0,0,0,.5,0,0,0],s:[0,0,.35,0,0,0,.35,0],h:[.09,0,.09,0,.09,0,.09,0]},
 break:{k:[.85,0,0,.85,0,0,.85,0],s:[0,0,.6,0,0,0,.6,0],h:[.1,.14,.1,.14,.1,.14,.1,.14]},
 none:{k:[],s:[],h:[]}
};
const bassSlots=(t,c)=>({
 q:[[0,0,1.8],[2,0,1.8],[4,0,1.8],[6,0,1.8]],
 rf:[[0,0,1.8],[2,7,1.8],[4,0,1.8],[6,7,1.8]],
 walk:[[0,0,1.8],[2,c[1]-c[0],1.8],[4,c[2]-c[0],1.8],[6,c[1]-c[0],1.8]],
 hold:[[0,0,7.6]],half:[[0,0,3.8],[4,0,3.8]],
 off:[[1,0,.8],[3,0,.8],[5,0,.8],[7,0,.8]],
 sync:[[0,0,2.5],[3,0,2.5],[6,7,1.8]],
 funk:[[0,0,1],[2,12,.8],[3,0,1],[5,7,1],[6,0,1],[7,12,.8]]
}[t]||[]);
const LEADP=[[0,1,2,1,0,1,2,3],[0,2,1,2,0,2,4,2],[2,1,0,1,2,3,4,3],[0,1,2,3,2,1,0,1],[0,0,2,2,1,1,4,4],[0,2,4,2,3,2,1,0]];
function playMelody(id){
  stopMusic();const M=melById(id);if(!M)return;
  const AC=window.AudioContext||window.webkitAudioContext;if(!AC)return;
  let A;try{A=new AC({latencyHint:'playback'})}catch(e){A=new AC()}
  actx=A;curMel=id;if(A.state==='suspended')A.resume();
  let t=M.seed;const rnd=()=>{t=(t+0x6D2B79F5)|0;let r=Math.imul(t^(t>>>15),1|t);r=(r+Math.imul(r^(r>>>7),61|r))^r;return((r^(r>>>14))>>>0)/4294967296};
  const f=n=>440*Math.pow(2,(n-69)/12),e=60/M.bpm/2,barS=e*8,N=Math.ceil(60/barS),T0=A.currentTime+.2,total=N*barS;
  const master=A.createGain();master.gain.setValueAtTime(.22,T0);master.gain.setValueAtTime(.22,T0+total-barS*2);master.gain.linearRampToValueAtTime(0.0001,T0+total+1.5);
  const vg=A.createGain();vg.gain.value=curVol()*1.2;vg.connect(A.destination);volNode=vg;master.connect(vg);
  const mkF=(type,freq)=>{const fl=A.createBiquadFilter();fl.type=type;fl.frequency.value=freq;fl.connect(master);return fl};
  const leadF=mkF('lowpass',M.cut),bassF=mkF('lowpass',700),padF=mkF('lowpass',900),hatF=mkF('highpass',7000),snF=mkF('bandpass',1800);
  if(M.echo){const d=A.createDelay(2),fb=A.createGain(),wet=A.createGain();d.delayTime.value=e*1.5;fb.gain.value=M.echo;wet.gain.value=.55;leadF.connect(d);d.connect(fb);fb.connect(d);d.connect(wet);wet.connect(master)}
  let vibG=null;if(M.vib){const vo=A.createOscillator();vibG=A.createGain();vo.frequency.value=5.2;vibG.gain.value=M.vib*5;vo.connect(vibG);vo.start(T0);vo.stop(T0+total+2)}
  const note=(n,at,d,type,vol,dest,op)=>{
    const o=A.createOscillator(),g=A.createGain();o.type=type;o.frequency.value=f(n);
    g.gain.setValueAtTime(.0001,at);
    if(op&&op.swell)g.gain.linearRampToValueAtTime(vol,at+d*.55);else g.gain.linearRampToValueAtTime(vol,at+.015);
    g.gain.exponentialRampToValueAtTime(.0001,at+d);
    o.connect(g);if(op&&op.vib&&vibG)vibG.connect(o.detune);
    g.connect(dest);o.start(at);o.stop(at+d+.03);
    if(op&&op.det){const o2=A.createOscillator();o2.type=type;o2.frequency.value=f(n);o2.detune.value=op.det;o2.connect(g);o2.start(at);o2.stop(at+d+.03)}
  };
  const kick=(at,v)=>{const o=A.createOscillator(),g=A.createGain();o.frequency.setValueAtTime(130,at);o.frequency.exponentialRampToValueAtTime(40,at+.14);g.gain.setValueAtTime(v,at);g.gain.exponentialRampToValueAtTime(.0001,at+.2);o.connect(g);g.connect(master);o.start(at);o.stop(at+.25)};
  const nb=A.createBuffer(1,Math.floor(A.sampleRate*.12),A.sampleRate),nd=nb.getChannelData(0);for(let i=0;i<nd.length;i++)nd[i]=Math.random()*2-1;
  const hat=(at,v)=>{const s=A.createBufferSource(),g=A.createGain();s.buffer=nb;g.gain.setValueAtTime(v,at);g.gain.exponentialRampToValueAtTime(.0001,at+.06);s.connect(g);g.connect(hatF);s.start(at);s.stop(at+.08)};
  const snare=(at,v)=>{const s=A.createBufferSource(),g=A.createGain();s.buffer=nb;g.gain.setValueAtTime(v*.6,at);g.gain.exponentialRampToValueAtTime(.0001,at+.11);s.connect(g);g.connect(snF);s.start(at);s.stop(at+.12)};
  const K=KITS[M.kit]||KITS.four,kf=M.kitFrom==null?4:M.kitFrom,en=M.entry==null?4:M.entry,pats=M.pats||LEADP,base=12+(M.oct||0);
  const bar=b=>{
    const c=M.chords[b%4],at=T0+b*barS,last=b===N-1,sw=i=>(i%2?e*(M.swing||0):0);
    const pm=M.pad||'sus',pv=M.padv||.09;
    if(pm==='sus')c.forEach(n=>note(n,at,barS*.98,'triangle',pv,padF));
    else if(pm==='swell')c.forEach(n=>note(n,at,barS*.98,'triangle',pv*1.4,padF,{swell:1}));
    else if(pm==='pulse')for(let q=0;q<4;q++){note(c[0]+12,at+q*e*2,e*1.5,'triangle',.07,padF);note(c[1]+12,at+q*e*2,e*1.5,'triangle',.06,padF)}
    bassSlots(M.bp||'q',c).forEach(x=>note(c[0]-12+x[1],at+x[0]*e+sw(x[0]),e*x[2],M.bass,.6,bassF));
    if(b>=kf)for(let i=0;i<8;i++){const ts=at+i*e+sw(i);if(K.k[i])kick(ts,K.k[i]);if(K.s[i])snare(ts,K.s[i])}
    if(b>=kf+4)for(let i=0;i<8;i++)if(K.h[i])hat(at+i*e+sw(i),K.h[i]);
    if(b>=en&&!last){
      const tones=[c[0]+base,c[1]+base,c[2]+base,c[0]+base+12,c[1]+base+12,c[2]+base+12],pat=pats[(rnd()*pats.length)|0],hi=b>=16;
      for(let i=0;i<8;i++){
        const ix=pat[i];if(ix<0)continue;
        if(b>=8&&rnd()<(M.rest==null?.08:M.rest))continue;
        note(tones[ix]+(hi&&i>=4&&ix<3?12:0),at+i*e+sw(i),e*(M.ldur||.92),M.lead,.3,leadF,{det:M.det,vib:!!M.vib});
      }
    }
    if(last){c.forEach(n=>note(n+12,at,barS*1.6,M.lead,.28,leadF));note(c[0]-12,at,barS*1.6,M.bass,.6,bassF);kick(at,.8)}
  };
  let next=0;
  const pump=()=>{if(actx!==A)return;while(next<N&&T0+next*barS<A.currentTime+4)bar(next++)};
  pump();schedT=setInterval(pump,500);
  melTimer=setTimeout(()=>{if(actx===A){stopMusic();uiMel()}},(total+2)*1000);
}
function playUser(id){
  stopMusic();
  const AC=window.AudioContext||window.webkitAudioContext;if(!AC)return;
  const A=new AC();actx=A;curMel=id;if(A.state==='suspended')A.resume();
  const vg=A.createGain();vg.gain.value=curVol()*1.2;vg.connect(A.destination);volNode=vg;
  (async()=>{
    try{
      let rec=userMels.find(x=>x.id===id);
      if(!rec){rec=await uGet(id);if(rec&&!userMels.some(x=>x.id===id)){userMels.push(rec);uiMel()}}
      if(!rec){if(getPref()===id)setPref(null);throw 0}
      if(rec.size>8*1048576){
        /* большие файлы проигрываем потоком, без полной распаковки в память */
        const au=new Audio();au.preload='auto';au.src=URL.createObjectURL(rec.blob);userAu=au;
        A.createMediaElementSource(au).connect(vg);
        au.onended=()=>{if(actx===A){stopMusic();uiMel()}};
        await au.play();return;
      }
      const ab=await rec.blob.arrayBuffer();
      const buf=await new Promise((ok,no)=>A.decodeAudioData(ab,ok,no));
      if(actx!==A)return;
      const src=A.createBufferSource();src.buffer=buf;src.connect(vg);src.start();
      src.onended=()=>{if(actx===A){stopMusic();uiMel()}};
    }catch(e){if(actx===A){stopMusic();curMel=null;uiMel();toast(e&&e.name==='NotAllowedError'?'Браузер не дал запустить большой файл сам. Нажмите ♪ → «Сменить мелодию» → «Выбрать».':'Не удалось воспроизвести эту мелодию. Попробуйте другой файл (mp3, m4a, wav).')}}
  })();
}
const playAny=id=>String(id).startsWith('u:')?playUser(id):playMelody(id);
function melInfo(id){const m=melById(id);if(m)return m;const u=userMels.find(x=>x.id===id);return u?{name:u.name+' (моя)'}:null}
function uiMel(){
  const vv=Math.round(curVol()*100);$('mVol').value=vv;$('mVolN').textContent=vv+'%';
  const pref=getPref(),M=melInfo(curMel),pm=pref&&pref!=='none'?melInfo(pref):null;
  $('mname').textContent=M?M.name+(actx?'':' (остановлена)'):'Тишина';
  $('mNote').textContent=pref==='none'?'При входе мелодия не играет.':pm&&pref===curMel?'Сохранена: будет играть при каждом заходе.':pm?'Сохранена другая: «'+pm.name+'».':'Не сохранена: при заходе играет «'+MELODIES[0].name+'».';
  $('mlist').innerHTML=MELODIES.map(m=>`<div class="mitem ${m.id===curMel?'cur':''}"><div><b>${esc(m.name)}</b><small>${esc(m.info)}</small></div><div class="go"><button class="pri" data-mel="${m.id}">Выбрать</button></div></div>`).join('');
  $('ulist').innerHTML=userMels.length?userMels.map(u=>`<div class="mitem ${u.id===curMel?'cur':''}"><div><b>${esc(u.name)}</b><small>${fmt(u.size)}</small></div><div class="go"><button class="pri" data-mel="${esc(u.id)}">Выбрать</button><button class="danger" data-udel="${esc(u.id)}" aria-label="Удалить">✕</button></div></div>`).join(''):'<p class="note" style="margin:0">Пока нет своих мелодий.</p>';
}
function enterSite(){
  const sp=$('splash');if(sp.classList.contains('off'))return;
  sp.classList.add('off');setTimeout(()=>{sp.style.display='none'},700);
  const pref=getPref(),id=pref==='none'?null:(pref&&(melById(pref)||pref.startsWith('u:'))?pref:MELODIES[0].id);
  curMel=id;try{if(id)playAny(id)}catch(e){}
  $('snd').style.display='block';uiMel();
}
$('enter').onclick=enterSite;
$('snd').onclick=()=>{uiMel();$('mpanel').classList.toggle('open')};
$('mChange').onclick=()=>{uiMel();$('mMel').classList.add('open')};
$('mClose').onclick=()=>$('mMel').classList.remove('open');
$('mMel').addEventListener('pointerdown',e=>{if(e.target===$('mMel'))$('mMel').classList.remove('open')});
$('mMel').addEventListener('click',e=>{
  const d=e.target.closest('[data-udel]');
  if(d){const id=d.dataset.udel;userMels=userMels.filter(x=>x.id!==id);uDel(id).catch(()=>{});if(getPref()===id)setPref(null);if(curMel===id){stopMusic();curMel=null}uiMel();return}
  const b=e.target.closest('[data-mel]');if(!b)return;
  try{playAny(b.dataset.mel)}catch(x){}uiMel();$('mMel').classList.remove('open');$('mpanel').classList.add('open');
});
$('mFile').onchange=async()=>{
  const f=$('mFile').files[0];$('mFile').value='';if(!f)return;
  const okExt=/\.(mp3|m4a|aac|wav|ogg|oga|opus|flac|webm|mp4)$/i.test(f.name);
  if(!((f.type||'').startsWith('audio/')||okExt)){toast('Выберите аудиофайл (mp3, m4a, wav, ogg).');return}
  if(f.size>30*1048576){toast('Файл больше 30 МБ.');return}
  const rec={id:'u:'+Date.now().toString(36)+Math.random().toString(36).slice(2,6),name:(f.name.replace(/\.[^.]+$/,'').slice(0,40)||'Моя мелодия'),size:f.size,blob:f,date:Date.now()};
  userMels.push(rec);playUser(rec.id);uiMel();
  try{await uPut(rec);toast('Мелодия добавлена. Нажмите «Сохранить» в панели, чтобы она играла при каждом заходе.')}
  catch(e){toast('Мелодия играет, но в этом браузере её не удалось сохранить.')}
};
uAll().then(r=>{userMels=r;uiMel()}).catch(()=>{});
$('mSave').onclick=()=>{if(!curMel){$('mNote').textContent='Сначала выберите мелодию.';return}const ok=setPref(curMel);uiMel();if(!ok)$('mNote').textContent='Не удалось сохранить в этом браузере.'};
$('mDel').onclick=()=>{stopMusic();curMel=null;setPref('none');uiMel()};
$('mVol').oninput=()=>{const v=+$('mVol').value/100;$('mVolN').textContent=Math.round(v*100)+'%';if(volNode)volNode.gain.value=v*1.2;try{localStorage.setItem('mesh-vol',String(Math.round(v*100)))}catch(e){}};

/* ---------- регистрация, покупка, скачивание ---------- */
const UKEY='mesh-user';
let me=null,afterReg=null,admUsers=[],admOrders=[];
function cleanUser(u){
  if(!u||typeof u!=='object')return null;
  const name=str(u.name,40).trim(),surname=str(u.surname,40).trim(),contact=str(u.contact,60).trim(),d=num(u.date);
  if(!contact)return null;
  return{uid:str(u.uid,40),name,surname,contact,kind:u.kind==='phone'?'phone':'email',date:Number.isFinite(d)?d:0};
}
function cleanOrder(o){
  if(!o||typeof o!=='object')return null;
  const mname=str(o.mname,80).trim(),uname=str(o.uname,90).trim(),contact=str(o.contact,60).trim(),d=num(o.date);
  if(!mname||!contact)return null;
  const ready=typeof o.ready==='string'&&/^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2})?$/.test(o.ready)?o.ready:'';
  return{oid:str(o.oid,40),mname,uname,contact,kind:o.kind==='buy'?'buy':'pre',ready,date:Number.isFinite(d)?d:0};
}
try{me=cleanUser(JSON.parse(localStorage.getItem(UKEY)||'null'))}catch(e){me=null}
function uiMe(){
  $('regBtn').textContent=me?'👤 Профиль':'Зарегистрироваться';
  $('enter').textContent=me?'Войти ♪':'Продолжить без регистрации ♪';
  $('enterReg').style.display=me?'none':'';
}
const NAME_RE=/^[\p{L}][\p{L}\s'’-]{1,39}$/u;
function parseContact(v){
  v=String(v).trim();
  if(/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(v))return{kind:'email',val:v.toLowerCase()};
  return null;
}
function openReg(why,cb){afterReg=cb||null;$('regWhy').textContent=why||'Укажите вашу почту.';$('regErr').textContent='';$('mReg').classList.add('open');setTimeout(()=>{try{$('regContact').focus()}catch(e){}},60)}
async function saveReg(){
  const c=parseContact($('regContact').value),err=t=>{$('regErr').textContent=t};
  if(!c)return err('Введите правильную почту, например name@mail.com.');
  if(!$('regOk').checked)return err('Нужно согласие на обработку данных.');
  const u={uid:Date.now().toString(36)+Math.random().toString(36).slice(2,7),name:'',surname:'',contact:c.val,kind:c.kind,date:Date.now()};
  $('regSave').disabled=true;
  let saved=false;if(cdb){try{const ec=await encObj({contact:u.contact,kind:u.kind});if(ec){await cdb.doc('users/'+u.uid).set(Object.assign({uid:u.uid,date:u.date},ec));saved=true}}catch(e){console.error(e)}}
  me=u;try{localStorage.setItem(UKEY,JSON.stringify(u))}catch(e){}
  $('regSave').disabled=false;$('mReg').classList.remove('open');
  $('regContact').value='';$('regOk').checked=false;
  uiMe();toast(saved?'Вы зарегистрированы. Спасибо!':'Вы зарегистрированы на этом устройстве, но владелец сайта пока не получил ваши данные (сайт ещё не настроен владельцем или база недоступна).');
  const cb=afterReg;afterReg=null;if(cb)cb();
}
let preId=null;
const buyModel=id=>askPreorder(id);
function parsePhone(v){const d=String(v).replace(/[\s()-]/g,'');return /^\+?\d{7,15}$/.test(d)?d:null}
function askPreorder(id){
  const m=models.find(x=>x.id===id);if(!m)return;
  preId=id;$('preWhy').textContent='Предзаказ: «'+m.name+'»'+(m.price?', '+fmtP(m.price)+' TMT':'')+'. Укажите ваши данные, владелец свяжется с вами.';
  $('preErr').textContent='';$('preOk').checked=false;
  $('mPre').classList.add('open');setTimeout(()=>{try{$('preSurname').focus()}catch(e){}},60);
}
async function sendPreorder(){
  const surname=$('preSurname').value.trim(),name=$('preName').value.trim(),phone=parsePhone($('prePhone').value),err=t=>{$('preErr').textContent=t};
  if(!NAME_RE.test(surname))return err('Введите фамилию (только буквы, от 2 символов).');
  if(!NAME_RE.test(name))return err('Введите имя (только буквы, от 2 символов).');
  if(!phone)return err('Введите номер телефона (от 7 цифр), например +994501234567.');
  if(!$('preOk').checked)return err('Нужно согласие на обработку данных.');
  const m=models.find(x=>x.id===preId);if(!m)return;
  const o={oid:Date.now().toString(36)+Math.random().toString(36).slice(2,6),mid:m.id,mname:m.name.slice(0,80),uname:(surname+' '+name).slice(0,90),contact:phone,date:Date.now()};
  $('preGo').disabled=true;
  let ok=false;
  if(cdb){try{const ec=await encObj({uname:o.uname,contact:o.contact});if(ec){await cdb.doc('orders/'+o.oid).set(Object.assign({oid:o.oid,mid:o.mid,mname:o.mname,date:o.date},ec));ok=true}}catch(e){console.error(e)}}
  $('preGo').disabled=false;
  if(!ok)return err('Не удалось отправить предзаказ: сайт ещё не настроен владельцем или база недоступна. Попробуйте позже.');
  ['preSurname','preName','prePhone'].forEach(k=>{$(k).value=''});$('preOk').checked=false;$('mPre').classList.remove('open');
  toast('Предзаказ на «'+m.name+'» отправлен. Владелец свяжется с вами.');
}
let dlId=null;
function askDownload(id){
  const m=models.find(x=>x.id===id);if(!m)return;
  dlId=id;$('dlWhy').textContent='Введите почту, чтобы скачать «'+m.name+'».';
  $('dlEmail').value=me&&me.kind==='email'?me.contact:'';$('dlOk').checked=!!me;$('dlErr').textContent='';
  $('mDl').classList.add('open');setTimeout(()=>{try{$('dlEmail').focus()}catch(e){}},60);
}
async function confirmDl(){
  const c=parseContact($('dlEmail').value),err=t=>{$('dlErr').textContent=t};
  if(!c)return err('Введите правильную почту, например name@mail.com.');
  if(!$('dlOk').checked)return err('Нужно согласие на обработку почты.');
  const id=dlId;$('dlGo').disabled=true;
  if(!canWrite&&(!me||me.contact!==c.val)){
    const u={uid:Date.now().toString(36)+Math.random().toString(36).slice(2,7),name:'',surname:'',contact:c.val,kind:'email',date:Date.now()};
    if(cdb){try{const ec=await encObj({contact:u.contact,kind:u.kind});if(ec)await cdb.doc('users/'+u.uid).set(Object.assign({uid:u.uid,date:u.date},ec))}catch(e){console.error(e)}}
    me=u;try{localStorage.setItem(UKEY,JSON.stringify(u))}catch(e){}uiMe();
  }
  $('dlGo').disabled=false;$('mDl').classList.remove('open');
  downloadModel(id,true);
}
async function downloadModel(id,ok){
  const m=models.find(x=>x.id===id);if(!m)return;
  if(!ok){askDownload(id);return}
  const say=t=>{$('vNote').textContent=t;toast(t)};
  say('Подготовка файла…');
  try{
    const bf=await getBuf(m);
    if(!bf)throw new Error('Файл модели не найден в хранилище.');
    if(m.bufOk===false)throw new Error('Файл модели повреждён. Сообщите владельцу сайта.');
    let dl=null;try{dl=window.claude&&claude.use?await claude.use('downloads'):null}catch(e){dl=null}
    if(!dl)throw new Error('Скачивание недоступно в этом окне. Откройте сайт в браузере на компьютере.');
    if(typeof JSZip==='undefined')throw new Error('Не загрузилась библиотека архивов. Обновите страницу.');
    const ext=sniffExt(bf,m.ext).toLowerCase();
    const base=(m.name||'model').replace(/[\\/:*?"<>|]/g,'_').trim()||'model';
    const z=new JSZip();z.file((base.replace(/[^A-Za-z0-9._-]+/g,'_').replace(/^_+|_+$/g,'')||'model')+'.'+ext,new Uint8Array(bf));
    const zip=await z.generateAsync({type:'blob',compression:'DEFLATE'});
    const zname=base+'_'+ext+'.zip';
    try{await dl.save({filename:zname,data:zip})}
    catch(e){const c=e&&e.code;throw new Error(c==='declined'?'Скачивание отменено.':c==='host_unavailable'?'Это приложение не умеет сохранять файлы. Откройте сайт в браузере на компьютере.':c==='rate_limited'?'Подождите несколько секунд и нажмите ещё раз.':'Не удалось сохранить файл ('+(c||(e&&e.message)||'ошибка')+').')}
    say('Скачан архив «'+zname+'». Распакуйте его: внутри файл модели (.'+ext+').');
  }catch(e){say((e&&e.message)||'Не удалось скачать.')}
}
/* шифрование: данные клиентов шифруются в браузере ключом владельца, в общей базе лежит только шифртекст */
const TXE=new TextEncoder(),TXD=new TextDecoder(),RSA={name:'RSA-OAEP',hash:'SHA-256'};
const b64=u=>{let t='';for(let i=0;i<u.length;i+=8192)t+=String.fromCharCode.apply(null,u.subarray(i,i+8192));return btoa(t)};
const unb64=t=>{const x=atob(t),u=new Uint8Array(x.length);for(let i=0;i<x.length;i++)u[i]=x.charCodeAt(i);return u};
const hasCrypto=()=>!!(window.crypto&&crypto.subtle);
let pubKey=null,privKey=null,rawU=[],rawO=[];
async function getPubKey(){
  if(pubKey)return pubKey;if(!cdb||!hasCrypto())return null;
  try{const d=await cdb.doc('config/pub').get();if(d.exists&&d.data().jwk){pubKey=await crypto.subtle.importKey('jwk',d.data().jwk,RSA,false,['encrypt']);return pubKey}}catch(e){}
  return null;
}
async function encObj(obj){
  const pk=await getPubKey();if(!pk)return null;
  const k=await crypto.subtle.generateKey({name:'AES-GCM',length:256},true,['encrypt']),iv=crypto.getRandomValues(new Uint8Array(12));
  const c=new Uint8Array(await crypto.subtle.encrypt({name:'AES-GCM',iv},k,TXE.encode(JSON.stringify(obj))));
  const wk=new Uint8Array(await crypto.subtle.encrypt({name:'RSA-OAEP'},pk,await crypto.subtle.exportKey('raw',k)));
  return{k:b64(wk),iv:b64(iv),c:b64(c)};
}
async function decObj(r){
  if(!privKey||!r||!r.k||!r.iv||!r.c)return null;
  try{
    const raw=await crypto.subtle.decrypt({name:'RSA-OAEP'},privKey,unb64(r.k));
    const k=await crypto.subtle.importKey('raw',raw,'AES-GCM',false,['decrypt']);
    return JSON.parse(TXD.decode(await crypto.subtle.decrypt({name:'AES-GCM',iv:unb64(r.iv)},k,unb64(r.c))));
  }catch(e){return null}
}
async function ensureOwnerKey(){
  if(!canWrite||!cdb||!hasCrypto())return;
  let jwk=null;try{jwk=JSON.parse(localStorage.getItem('mesh-priv')||'null')}catch(e){}
  const ex=await cdb.doc('config/pub').get().catch(()=>null),hasPub=!!(ex&&ex.exists&&ex.data().jwk);
  if(jwk){try{privKey=await crypto.subtle.importKey('jwk',jwk,RSA,false,['decrypt'])}catch(e){privKey=null}if(hasPub)return}
  if(hasPub)return;
  const kp=await crypto.subtle.generateKey({name:'RSA-OAEP',modulusLength:2048,publicExponent:new Uint8Array([1,0,1]),hash:'SHA-256'},true,['encrypt','decrypt']);
  const pj=await crypto.subtle.exportKey('jwk',kp.publicKey),vj=await crypto.subtle.exportKey('jwk',kp.privateKey);
  try{localStorage.setItem('mesh-priv',JSON.stringify(vj))}catch(e){}
  await cdb.doc('config/pub').set({jwk:pj});
  privKey=await crypto.subtle.importKey('jwk',vj,RSA,false,['decrypt']);
}
function keyNote(){const n=$('admKeyNote');if(n)n.textContent=privKey?'Ключ есть на этом устройстве. Сохраните его копию: без ключа данные клиентов не прочитать.':'На этом устройстве ключа нет. Вставьте ключ с устройства, где вы впервые открыли сайт.'}
async function redecrypt(){
  admUsers=(await Promise.all(rawU.map(async r=>{const o=await decObj(r);return o?cleanUser(Object.assign({},o,{uid:r.uid,date:r.date})):null}))).filter(Boolean);
  admOrders=(await Promise.all(rawO.map(async r=>{const o=await decObj(r);return o?cleanOrder(Object.assign({},o,{oid:r.oid,mname:r.mname,date:r.date,kind:r.kind})):null}))).filter(Boolean);
  renderAdmin();updBadge();
}
function renderAdmin(){
  if(!$('admUsers'))return;
  const dt=d=>d?new Date(d).toLocaleString('ru-RU'):'',lock=n=>'<p class="note">Записей: '+n+'. Прочитать их можно только на устройстве, где вы впервые открыли сайт.</p>';
  $('admUsers').innerHTML=admUsers.length?admUsers.slice().sort((a,b)=>b.date-a.date).slice(0,100).map(u=>`<div class="arow"><b>${esc(u.contact)}</b><small>${u.kind==='phone'?'телефон':'почта'}${(u.surname||u.name)?' · '+esc((u.surname+' '+u.name).trim()):''} · ${dt(u.date)}</small></div>`).join(''):(rawU.length&&!privKey?lock(rawU.length):'');
  const pre=admOrders.filter(o=>o.kind!=='buy'),buys=admOrders.filter(o=>o.kind==='buy'),srt=a=>a.slice().sort((x,y)=>y.date-x.date).slice(0,100);
  const when=r=>{const d=new Date(r);return isNaN(d)?'':d.toLocaleString('ru-RU',{weekday:'long',day:'numeric',month:'long',year:'numeric',hour:'2-digit',minute:'2-digit'})};
  const row=o=>`<div class="arow"><b>${esc(o.mname)}</b><small>${o.uname?esc(o.uname)+' · ':''}${esc(o.contact)} · ${dt(o.date)}</small>${o.ready?`<span class="ready">Нужно к: ${esc(when(o.ready))}</span>`:''}</div>`;
  const lk=rawO.length&&!privKey?lock(rawO.length):'';
  $('admBuys').innerHTML=buys.length?srt(buys).map(row).join(''):lk;
  $('admOrders').innerHTML=pre.length?srt(pre).map(row).join(''):lk;
}
function initAdmin(){
  renderAdmin();if(!cdb||!canWrite)return;
  ensureOwnerKey().catch(e=>console.error(e)).then(()=>{
    keyNote();
    cdb.collection('users').onSnapshot(snap=>{rawU=snap.docs.map(d=>d.data());redecrypt()},()=>{});
    cdb.collection('orders').onSnapshot(snap=>{rawO=snap.docs.map(d=>d.data());redecrypt()},()=>{});
  });
}
let ordPrev=null;
function updBadge(){
  const b=$('ordBadge');if(!b)return;
  let seen=0;try{seen=+localStorage.getItem('mesh-seen-orders')||0}catch(e){}
  const n=admOrders.filter(o=>o.date>seen).length;
  $('ordN').textContent=n;b.classList.toggle('hot',n>0);
  if(ordPrev!==null&&admOrders.length>ordPrev&&n){const o=admOrders.slice().sort((x,y)=>y.date-x.date)[0];toast((o.kind==='buy'?'Новая покупка':'Новый предзаказ')+': «'+o.mname+'», '+(o.uname?o.uname+', ':'')+o.contact+(o.kind==='buy'&&o.ready?', к '+o.ready.replace('T',' '):''))}
  ordPrev=admOrders.length;
}
$('ordBadge').onclick=()=>{try{localStorage.setItem('mesh-seen-orders',String(Date.now()))}catch(e){}$('mAdmin').classList.add('open');updBadge()};
$('regBtn').onclick=()=>{if(me){$('profInfo').textContent=(me.kind==='phone'?'Телефон: ':'Почта: ')+me.contact;$('mProf').classList.add('open')}else openReg('',null)};
$('regCancel').onclick=()=>{$('mReg').classList.remove('open');afterReg=null};
$('regSave').onclick=saveReg;
$('profClose').onclick=()=>$('mProf').classList.remove('open');
$('profOut').onclick=()=>{me=null;try{localStorage.removeItem(UKEY)}catch(e){}uiMe();$('mProf').classList.remove('open');toast('Вы вышли из профиля.')};
$('enterReg').onclick=()=>{enterSite();openReg('',null)};
$('preCancel').onclick=()=>$('mPre').classList.remove('open');
$('admClose').onclick=()=>$('mAdmin').classList.remove('open');
$('mAdmin').addEventListener('pointerdown',e=>{if(e.target===$('mAdmin'))$('mAdmin').classList.remove('open')});
$('preGo').onclick=sendPreorder;
let buyId=null;
const buyWhen=()=>{const d=$('buyDate').value,t=$('buyTime').value;if(!d||!t)return null;const x=new Date(d+'T'+t);return isNaN(x)?null:x};
const whenTxt=x=>x.toLocaleString('ru-RU',{weekday:'long',day:'numeric',month:'long',year:'numeric',hour:'2-digit',minute:'2-digit'});
function askBuy(id){
  const m=models.find(x=>x.id===id);if(!m)return;
  buyId=id;$('buyWhy').textContent='Покупка: «'+m.name+'»'+(m.price?', '+fmtP(m.price)+' TMT':'')+'. Укажите данные и к какому сроку нужна готовая модель.';
  const n=new Date(),z=v=>String(v).padStart(2,'0');
  $('buyDate').min=n.getFullYear()+'-'+z(n.getMonth()+1)+'-'+z(n.getDate());
  ['buySurname','buyName','buyEmail','buyDate'].forEach(k=>{$(k).value=''});$('buyTime').value='12:00';$('buyOk').checked=false;$('buyErr').textContent='';$('buyDay').textContent='';
  $('mBuy').classList.add('open');setTimeout(()=>{try{$('buySurname').focus()}catch(e){}},60);
}
function buyHint(){const x=buyWhen();$('buyDay').textContent=x?'Выбрано: '+whenTxt(x):''}
async function sendBuy(){
  const surname=$('buySurname').value.trim(),name=$('buyName').value.trim(),em=parseContact($('buyEmail').value),when=buyWhen(),err=t=>{$('buyErr').textContent=t};
  if(!NAME_RE.test(surname))return err('Введите фамилию (только буквы, от 2 символов).');
  if(!NAME_RE.test(name))return err('Введите имя (только буквы, от 2 символов).');
  if(!em)return err('Введите правильную почту, например name@mail.com.');
  if(!when)return err('Выберите дату и время, к которым нужна готовая модель.');
  if(when.getTime()<Date.now())return err('Выберите дату и время в будущем.');
  if(when.getTime()-Date.now()>366*864e5)return err('Выберите срок не позже чем через год.');
  if(!$('buyOk').checked)return err('Нужно согласие на обработку данных.');
  const m=models.find(x=>x.id===buyId);if(!m)return;
  const ready=$('buyDate').value+'T'+$('buyTime').value;
  const o={oid:Date.now().toString(36)+Math.random().toString(36).slice(2,6),mid:m.id,mname:m.name.slice(0,80),uname:(surname+' '+name).slice(0,90),contact:em.val,ready,date:Date.now(),kind:'buy'};
  $('buyGo').disabled=true;let ok=false;
  if(cdb){try{const ec=await encObj({uname:o.uname,contact:o.contact,ready:o.ready});if(ec){await cdb.doc('orders/'+o.oid).set(Object.assign({oid:o.oid,mid:o.mid,mname:o.mname,date:o.date,kind:'buy'},ec));ok=true}}catch(e){console.error(e)}}
  $('buyGo').disabled=false;
  if(!ok)return err('Не удалось отправить заказ: сайт ещё не настроен владельцем или база недоступна. Попробуйте позже.');
  ['buySurname','buyName','buyEmail','buyDate'].forEach(k=>{$(k).value=''});$('buyOk').checked=false;$('mBuy').classList.remove('open');
  toast('Заказ на «'+m.name+'» отправлен. Нужно к: '+whenTxt(when)+'. Владелец свяжется с вами по почте.');
}
$('buyCancel').onclick=()=>$('mBuy').classList.remove('open');
$('buyGo').onclick=sendBuy;
$('buyDate').addEventListener('input',buyHint);$('buyTime').addEventListener('input',buyHint);
document.addEventListener('click',e=>{const b=e.target.closest('[data-purchase]');if(b)askBuy(+b.dataset.purchase)});
let prId=null;
function askPrice(id){
  const m=models.find(x=>x.id===id);if(!m||!canWrite)return;
  prId=id;$('prName').textContent='«'+m.name+'»';$('prVal').value=m.price||'';$('prErr').textContent='';
  $('mPrice').classList.add('open');setTimeout(()=>{try{$('prVal').focus()}catch(e){}},60);
}
async function savePrice(){
  const m=models.find(x=>x.id===prId);if(!m)return;
  const raw=$('prVal').value.trim(),v=raw===''?0:Math.round(+raw);
  if(!Number.isFinite(v)||v<0||v>9999999){$('prErr').textContent='Введите число от 0 до 9 999 999.';return}
  m.price=v;$('prSave').disabled=true;
  try{await persist(m)}catch(e){$('prErr').textContent='Не удалось сохранить цену.';$('prSave').disabled=false;return}
  $('prSave').disabled=false;$('mPrice').classList.remove('open');render();
  toast(v?'Цена сохранена: '+fmtP(v)+' TMT.':'Цена убрана: будет «Цена по запросу».');
}
$('prCancel').onclick=()=>$('mPrice').classList.remove('open');
$('prSave').onclick=savePrice;
$('prVal').addEventListener('keydown',e=>{if(e.key==='Enter')savePrice()});
document.addEventListener('click',e=>{const b=e.target.closest('[data-price]');if(b)askPrice(+b.dataset.price)});
$('dlCancel').onclick=()=>$('mDl').classList.remove('open');
$('dlGo').onclick=confirmDl;
$('dlEmail').addEventListener('keydown',e=>{if(e.key==='Enter')confirmDl()});
document.addEventListener('click',e=>{const b=e.target.closest('[data-dl]');if(b)askDownload(+b.dataset.dl)});
$('buyBtn').onclick=()=>buyModel(window.curViewId);
$('purchBtn').onclick=()=>askBuy(window.curViewId);
document.addEventListener('click',e=>{const b=e.target.closest('[data-buy]');if(b)buyModel(+b.dataset.buy)});
uiMe();

initDB().then(()=>{render();initReviews();backfill();initAdmin();if(canWrite)document.body.classList.add('owner');render()});
</script>
</body>
</html>
