<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gieo Quẻ — Kinh Dịch &amp; Tử Vi Bát Tự</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600;1,700&family=Lora:ital,wght@0,500;0,600;0,700;1,500;1,600;1,700&family=Mulish:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800;1,600&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
    .home-origin-btn{
    position:relative;
    display:flex;
    align-items:center;
    gap:12px;

    padding:10px 18px;
    margin-left:14px;

    border:none;
    border-radius:999px;

    background:
        linear-gradient(135deg,#b02b27,#8d221f);

    color:#f7eed7;
    cursor:pointer;

    font-family:'Mulish',sans-serif;

    box-shadow:
        0 10px 24px rgba(156,42,37,.28),
        inset 0 1px 0 rgba(255,255,255,.15);

    transition:
        transform .28s,
        box-shadow .28s,
        background .28s;
}

.home-origin-btn::before{
    content:"";
    position:absolute;
    inset:2px;
    border-radius:999px;
    border:1px solid rgba(255,215,120,.45);
    pointer-events:none;
}

.home-origin-btn:hover{
    transform:translateY(-3px);
    background:linear-gradient(135deg,#c53a35,#a42a25);
    box-shadow:
        0 16px 32px rgba(156,42,37,.4),
        inset 0 1px 0 rgba(255,255,255,.2);
}

.home-origin-btn:active{
    transform:scale(.96);
}

.btn-icon{
    width:42px;
    height:42px;
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;

    background:
        radial-gradient(circle,#e8c574,#a9832f);

    color:#2d2118;
    font-size:22px;

    box-shadow:
        inset 0 2px 5px rgba(255,255,255,.3),
        0 5px 10px rgba(0,0,0,.18);
}

.btn-text{
    display:flex;
    flex-direction:column;
    line-height:1.1;
    text-align:left;
}

.btn-text small{
    font-size:9px;
    letter-spacing:.35em;
    opacity:.75;
    font-weight:700;
}

.btn-text strong{
    font-size:15px;
    font-weight:700;
    font-family:'Lora',serif;
    letter-spacing:.05em;
}

@media(max-width:768px){

    .home-origin-btn{
        padding:10px;
        border-radius:50%;
        width:52px;
        height:52px;
        justify-content:center;
        margin-left:8px;
    }

    .btn-text{
        display:none;
    }

    .btn-icon{
        width:36px;
        height:36px;
        font-size:20px;
    }
}
:root{
  --ink:#2a1d14;
  --ink-soft:#5a4a37;
  --paper:#fdf9ef;
  --paper-deep:#fbf1da;
  --paper-card:#ffffff;
  --paper-line:#e8d9b5;
  --vermilion:#c23c2f;
  --vermilion-bright:#e2503f;
  --gold:#b8903d;
  --gold-soft:#e3c078;
  --gold-pale:#f6e6bd;
  --shadow:rgba(180,140,60,.16);
  --shadow-soft:rgba(120,90,40,.10);
}
*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  background:var(--paper);
  background-image:
    radial-gradient(circle at 12% 8%, rgba(230,182,90,.16), transparent 42%),
    radial-gradient(circle at 92% 6%, rgba(194,60,47,.09), transparent 40%),
    radial-gradient(circle at 85% 90%, rgba(230,182,90,.14), transparent 45%),
    radial-gradient(circle at 8% 85%, rgba(194,60,47,.06), transparent 40%),
    linear-gradient(180deg, #fffdf7 0%, #fdf9ef 40%, #fbf2dc 100%);
  color:var(--ink-soft);
  font-family:'Mulish',sans-serif;
  min-height:100vh;
  overflow-x:hidden;
}
::selection{background:var(--vermilion); color:var(--paper);}
.serif{font-family:'Lora',serif;}
.mono{font-family:'JetBrains Mono',monospace;}

/* ---------- HEADER ---------- */
header.topbar{
  position:sticky; top:0; z-index:50;
  display:flex; align-items:center; justify-content:space-between;
  padding:16px clamp(16px,4vw,48px);
  background:linear-gradient(180deg, rgba(253,249,239,.97) 75%, rgba(253,249,239,.7));
  backdrop-filter:blur(10px);
  border-bottom:1px solid var(--paper-line);
  box-shadow:0 1px 0 rgba(255,255,255,.6) inset, 0 10px 24px -18px rgba(150,110,40,.5);
}
.brand{display:flex; align-items:center; gap:11px; cursor:pointer;}
.brand .seal{
  width:40px;height:40px;border-radius:50%;
  background:radial-gradient(circle at 32% 28%, #4a3423, var(--ink) 72%);
  color:var(--gold-pale);
  display:flex;align-items:center;justify-content:center;
  font-size:19px; font-family:'Lora',serif;
  border:2px solid var(--gold-soft);
  box-shadow:0 6px 14px rgba(160,120,40,.28), inset 0 1px 2px rgba(255,255,255,.25);
}
.brand h1{font-size:19px; letter-spacing:.14em; margin:0; font-weight:700; color:var(--ink);}
.brand span{display:block; font-size:10px; letter-spacing:.28em; color:var(--vermilion); font-weight:600;}
nav.pages{display:flex; gap:6px;}
nav.pages button{
  background:transparent; border:1px solid transparent; cursor:pointer;
  color:var(--ink-soft); font-family:'Mulish'; font-size:13px; font-weight:500;
  padding:8px 16px; border-radius:999px; letter-spacing:.02em;
  transition:.25s;
}
nav.pages button:hover{border-color:var(--gold-soft); background:var(--gold-pale); color:var(--ink);}
nav.pages button.active{background:linear-gradient(135deg,#3a2a1c,var(--ink)); color:var(--gold-pale); border-color:var(--ink); box-shadow:0 6px 14px rgba(60,40,20,.25);}

/* ---------- LAYOUT ---------- */
.page{display:none; padding:0 clamp(16px,5vw,60px) 80px; max-width:1180px; margin:0 auto;}
.page.active{display:block; animation:fadeUp .5s ease;}
@keyframes fadeUp{from{opacity:0; transform:translateY(14px);} to{opacity:1; transform:translateY(0);}}

/* ---------- HOME ---------- */
.hero{padding:70px 0 40px; text-align:center;}
.hero .eyebrow{
  font-family:'JetBrains Mono'; font-size:11px; letter-spacing:.4em; color:var(--vermilion);
  text-transform:uppercase; margin-bottom:18px;
}
.hero h2{
  font-family:'Playfair Display',serif; font-weight:700; font-style:italic;
  font-size:clamp(42px,7vw,84px); line-height:1.04; margin:0 0 20px; color:var(--ink);
  letter-spacing:-.01em;
}
.hero h2 em{color:var(--vermilion); font-style:italic; position:relative;}
.hero p.lead{max-width:560px; margin:0 auto; font-size:16px; line-height:1.7; color:var(--ink-soft); opacity:.85;}
.brush{
  width:120px; height:6px; margin:26px auto; border-radius:3px;
  background:linear-gradient(90deg, transparent, var(--vermilion) 20%, var(--gold) 55%, transparent);
}
.gates{
  display:grid; grid-template-columns:1fr 1fr; gap:26px; margin-top:56px;
}
@media(max-width:720px){ .gates{grid-template-columns:1fr;} }
.gate{
  position:relative; border-radius:16px; padding:40px 32px; cursor:pointer;
  border:1px solid var(--paper-line);
  background:linear-gradient(160deg, var(--paper-card) 0%, var(--paper-deep) 100%);
  overflow:hidden; text-align:left;
  box-shadow:0 14px 34px -20px rgba(140,100,40,.35), 0 1px 0 rgba(255,255,255,.7) inset;
  transition:transform .35s, box-shadow .35s, border-color .35s;
}
.gate::before{
  content:''; position:absolute; top:0; left:0; right:0; height:4px;
  background:linear-gradient(90deg, var(--vermilion), var(--gold-soft));
  opacity:.85;
}
.gate:hover{transform:translateY(-8px); box-shadow:0 28px 48px -20px rgba(140,100,40,.45);}
.gate .num{font-family:'JetBrains Mono'; font-size:12px; letter-spacing:.3em; color:var(--gold);}
.gate h3{font-family:'Lora',serif; font-size:36px; font-weight:700; margin:10px 0 12px; color:var(--ink);}
.gate p{font-size:14.5px; line-height:1.65; opacity:.85; margin:0 0 22px;}
.gate .sym{
  position:absolute; right:-8px; bottom:-28px; font-size:150px; opacity:.07; color:var(--gold);
  font-family:'Lora',serif; pointer-events:none;
}
.gate .cta{
  display:inline-flex; align-items:center; gap:8px; font-size:13px; font-weight:600;
  color:var(--vermilion); letter-spacing:.03em;
}
.gate.iching:hover{border-color:var(--vermilion);}
.gate.tuvi:hover{border-color:var(--gold);}
.gate.iching .cta::after, .gate.tuvi .cta::after{content:'→'; transition:transform .3s;}
.gate:hover .cta::after{transform:translateX(6px);}

.footnote{margin-top:70px; text-align:center; font-size:12px; color:var(--ink-soft); opacity:.6; letter-spacing:.03em;}

/* ---------- BACK NAV ---------- */
.subnav{display:flex; align-items:center; gap:14px; padding:28px 0 10px;}
.subnav button.back{
  background:var(--paper-card); border:1px solid var(--paper-line); color:var(--ink-soft);
  padding:7px 14px; border-radius:999px; cursor:pointer; font-size:13px; font-family:'Mulish';
  transition:.2s;
}
.subnav button.back:hover{background:var(--gold-pale); border-color:var(--gold-soft); color:var(--ink);}
.section-title{font-family:'Lora',serif; font-weight:700; font-style:italic; font-size:clamp(30px,4vw,46px); color:var(--ink); margin:6px 0 6px;}
.section-sub{font-size:14.5px; opacity:.75; max-width:560px; line-height:1.6; margin-bottom:30px;}

/* ---------- ICHING: ASPECT SELECT ---------- */
.aspects{display:grid; grid-template-columns:repeat(3,1fr); gap:14px; margin-bottom:8px;}
@media(max-width:720px){ .aspects{grid-template-columns:repeat(2,1fr);} }
.aspect-chip{
  border:1px solid var(--paper-line); background:var(--paper-card); border-radius:12px;
  padding:20px 14px; text-align:center; cursor:pointer; transition:.25s;
  box-shadow:0 8px 18px -14px rgba(140,100,40,.4);
}
.aspect-chip:hover{border-color:var(--vermilion); transform:translateY(-3px); box-shadow:0 14px 24px -14px rgba(194,60,47,.3);}
.aspect-chip.selected{background:linear-gradient(150deg,#3a2a1c,var(--ink)); border-color:var(--ink); color:var(--gold-pale); box-shadow:0 14px 26px -14px rgba(60,40,20,.5);}
.aspect-chip .ic{font-size:22px; display:block; margin-bottom:8px; color:var(--vermilion);}
.aspect-chip.selected .ic{color:var(--gold-soft);}
.aspect-chip .lb{font-size:13.5px; font-weight:600;}

.proceed-wrap{text-align:center; margin:36px 0 10px;}
.btn-main{
  background:linear-gradient(135deg,var(--vermilion-bright),var(--vermilion)); color:#fff8ee; border:none; padding:15px 40px; border-radius:999px;
  font-size:14.5px; font-weight:600; letter-spacing:.05em; cursor:pointer; transition:.25s;
  box-shadow:0 12px 28px -8px rgba(194,60,47,.5), inset 0 1px 0 rgba(255,255,255,.25);
}
.btn-main:hover{background:linear-gradient(135deg,#ef5c49,var(--vermilion-bright)); transform:translateY(-2px); box-shadow:0 16px 32px -8px rgba(194,60,47,.6);}
.btn-main:disabled{opacity:.35; cursor:not-allowed; box-shadow:none; transform:none;}
.btn-ghost{
  background:var(--paper-card); border:1.5px solid var(--gold); color:var(--ink); padding:12.5px 32px; border-radius:999px;
  font-size:13.5px; font-weight:600; cursor:pointer; transition:.25s;
}
.btn-ghost:hover{background:var(--gold-pale); transform:translateY(-2px);}

/* ---------- REEL ---------- */
.reel-stage{
  position:relative; margin:40px 0; padding:32px 0;
  background:
    radial-gradient(circle at 50% 0%, rgba(230,182,90,.35), transparent 60%),
    linear-gradient(160deg, #fffaf0 0%, var(--gold-pale) 100%);
  border-radius:18px; overflow:hidden;
  border:1px solid var(--gold-soft);
  box-shadow:0 20px 44px -20px rgba(150,110,40,.4), inset 0 1px 0 rgba(255,255,255,.8);
}
.reel-mask{
  position:relative; height:180px; overflow:hidden;
  -webkit-mask-image:linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent);
  mask-image:linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent);
}
.reel-track{
  position:absolute; top:0; left:0; height:100%;
  display:flex; align-items:center; gap:14px; will-change:transform;
  padding-left:50%;
}
.reel-track.idle{animation:idleSpin 14s linear infinite;}
@keyframes idleSpin{ from{transform:translateX(0);} to{transform:translateX(-2100px);} }
.card{
  flex:0 0 auto; width:96px; height:140px; border-radius:10px;
  background:linear-gradient(160deg, #ffffff 0%, var(--paper-deep) 100%);
  border:1px solid var(--gold-soft);
  display:flex; flex-direction:column; align-items:center; justify-content:center;
  color:var(--ink); box-shadow:0 8px 18px -6px rgba(150,110,40,.35);
}
.card .trig{font-size:26px; line-height:1; letter-spacing:2px; color:var(--vermilion);}
.card .trig.small{font-size:20px; margin-top:2px; color:var(--ink-soft);}
.card .no{font-family:'JetBrains Mono'; font-size:10px; margin-top:8px; opacity:.6;}
.marker{
  position:absolute; left:50%; top:0; bottom:0; width:2px; background:var(--vermilion-bright);
  transform:translateX(-1px); z-index:5;
}
.marker::before, .marker::after{content:''; position:absolute; left:50%; width:0;height:0; transform:translateX(-50%);}
.marker::before{top:-2px; border-left:8px solid transparent; border-right:8px solid transparent; border-top:10px solid var(--vermilion-bright);}
.marker::after{bottom:-2px; border-left:8px solid transparent; border-right:8px solid transparent; border-bottom:10px solid var(--vermilion-bright);}
.reel-caption{text-align:center; color:var(--ink-soft); font-size:12px; letter-spacing:.2em; margin-top:16px; opacity:.65; font-family:'JetBrains Mono';}

/* ---------- RESULT ---------- */
.result{
  border:1px solid var(--paper-line); border-radius:18px; padding:clamp(24px,5vw,50px);
  background:linear-gradient(165deg, var(--paper-card) 0%, var(--paper-deep) 100%);
  margin-top:20px; position:relative; overflow:hidden;
  box-shadow:0 24px 50px -26px rgba(150,110,40,.4), inset 0 1px 0 rgba(255,255,255,.8);
}
.result::before{
  content:''; position:absolute; top:0; left:0; right:0; height:4px;
  background:linear-gradient(90deg, var(--vermilion), var(--gold-soft));
}
.result .bigsym{
  position:absolute; right:24px; top:16px; font-size:130px; color:var(--gold); opacity:.09; font-family:'Lora';
}
.result-head{display:flex; align-items:flex-start; justify-content:space-between; gap:20px; flex-wrap:wrap;}
.result-badge{
  display:inline-block; padding:5px 14px; border-radius:999px; font-size:11.5px; font-weight:700; letter-spacing:.08em;
  margin-bottom:14px; box-shadow:0 4px 10px -2px rgba(0,0,0,.15);
}
.badge-daicat{background:linear-gradient(135deg,var(--vermilion-bright),var(--vermilion)); color:#fff8ee;}
.badge-cat{background:linear-gradient(135deg,var(--gold-soft),var(--gold)); color:#2a1d10;}
.badge-binh{background:var(--paper-line); color:var(--ink);}
.badge-hung{background:linear-gradient(135deg,#4a3423,var(--ink)); color:var(--gold-pale);}
.result h3{font-family:'Lora',serif; font-style:italic; font-weight:700; font-size:clamp(28px,4vw,42px); margin:0 0 6px; color:var(--ink);}
.result .trieu{font-size:15px; color:var(--vermilion); font-weight:600; margin-bottom:4px;}
.result .meta{font-size:12.5px; opacity:.7; margin-bottom:20px; font-family:'JetBrains Mono';}
.result .trigrams{
  display:flex; flex-direction:column; align-items:center; gap:2px; font-size:34px; color:var(--vermilion);
  border-left:2px solid var(--gold); padding-left:22px; min-width:80px;
}
.result-body{margin-top:22px; border-top:1px dashed var(--paper-line); padding-top:22px;}
.result-body h4{font-size:11.5px; letter-spacing:.16em; text-transform:uppercase; color:var(--vermilion); margin:0 0 8px;}
.result-body p{font-size:15px; line-height:1.75; margin:0 0 22px; color:var(--ink-soft);}
.result-actions{display:flex; gap:12px; flex-wrap:wrap; margin-top:6px;}

/* ---------- TU VI FORM ---------- */
.form-card{
  border:1px solid var(--paper-line);
  background:linear-gradient(165deg, var(--paper-card) 0%, var(--paper-deep) 100%);
  border-radius:18px;
  padding:clamp(24px,5vw,44px); margin-top:10px;
  box-shadow:0 20px 44px -26px rgba(150,110,40,.4), inset 0 1px 0 rgba(255,255,255,.8);
}
.form-grid{display:grid; grid-template-columns:1fr 1fr; gap:18px;}
@media(max-width:640px){.form-grid{grid-template-columns:1fr;}}
.field{display:flex; flex-direction:column; gap:7px;}
.field label{font-size:12px; letter-spacing:.08em; text-transform:uppercase; color:var(--ink-soft); font-weight:600;}
.field input, .field select{
  padding:12px 14px; border-radius:9px; border:1px solid var(--paper-line); background:var(--paper-card);
  font-family:'Mulish'; font-size:14.5px; color:var(--ink); outline:none; transition:.2s;
}
.field input:focus, .field select:focus{border-color:var(--vermilion); box-shadow:0 0 0 3px rgba(194,60,47,.12);}
.gender-toggle{display:flex; gap:10px;}
.gender-toggle button{
  flex:1; padding:11px; border-radius:9px; border:1px solid var(--paper-line); background:var(--paper-card);
  cursor:pointer; font-size:13.5px; font-weight:600; color:var(--ink-soft); transition:.2s;
}
.gender-toggle button.active{background:linear-gradient(135deg,#3a2a1c,var(--ink)); color:var(--gold-pale); border-color:var(--ink);}
.form-actions{text-align:center; margin-top:30px;}

/* ---------- TU VI RESULT ---------- */
.tv-header{text-align:center; padding:20px 0 10px;}
.tv-header .menh{font-family:'Lora',serif; font-style:italic; font-weight:700; font-size:clamp(30px,5vw,50px); color:var(--vermilion);}
.tv-header .sub{font-size:13px; opacity:.7;}
.numeral-wrap{
  display:inline-flex; align-items:center; gap:16px; margin-top:24px; padding:14px 26px 14px 14px;
  border:1px solid var(--gold-soft); border-radius:999px;
  background:linear-gradient(135deg, var(--paper-card), var(--gold-pale));
  box-shadow:0 12px 26px -16px rgba(150,110,40,.45);
}
.numeral-badge{
  width:54px; height:54px; border-radius:50%; flex:0 0 auto;
  display:flex; align-items:center; justify-content:center;
  background:radial-gradient(circle at 32% 28%, #4a3423, var(--ink) 75%);
  color:var(--gold-pale); border:2px solid var(--gold-soft);
  font-family:'Lora',serif; font-weight:700; font-style:italic; font-size:22px;
  box-shadow:inset 0 1px 2px rgba(255,255,255,.25);
}
.numeral-label{text-align:left;}
.numeral-eyebrow{font-family:'JetBrains Mono'; font-size:10px; letter-spacing:.16em; text-transform:uppercase; color:var(--vermilion); font-weight:600;}
.numeral-title{font-family:'Lora',serif; font-weight:700; font-size:17px; color:var(--ink); margin-top:2px;}
.tv-block.numeral-block{
  border-color:var(--gold-soft);
  background:linear-gradient(165deg,#fffaf0,var(--gold-pale));
}
.tv-block.numeral-block h4{color:var(--vermilion);}
@media(max-width:520px){
  .numeral-wrap{flex-direction:column; text-align:center; padding:18px 24px;}
  .numeral-label{text-align:center;}
}
.pillars{display:grid; grid-template-columns:repeat(4,1fr); gap:12px; margin:26px 0 10px;}
@media(max-width:640px){.pillars{grid-template-columns:repeat(2,1fr);}}

/* ---------- LÁ SỐ TỬ VI 12 CUNG ---------- */
.chart-card{
  margin:30px 0 4px; border:1px solid var(--paper-line); border-radius:16px;
  padding:clamp(20px,4vw,32px);
  background:linear-gradient(165deg,#fffaf0,var(--paper-deep));
  box-shadow:0 18px 40px -26px rgba(150,110,40,.4), inset 0 1px 0 rgba(255,255,255,.8);
}
.chart-card-head{text-align:center; margin-bottom:20px;}
.chart-card-title{font-family:'Lora',serif; font-style:italic; font-weight:700; font-size:clamp(20px,3vw,26px); color:var(--ink);}
.chart-card-sub{font-size:12.5px; color:var(--ink-soft); opacity:.75; margin-top:4px;}
.chart-grid{
  display:grid; grid-template-columns:repeat(4,1fr); grid-template-rows:repeat(4,minmax(78px,1fr));
  gap:6px; max-width:520px; margin:0 auto;
}
.cung-cell{
  position:relative; border:1px solid var(--paper-line); border-radius:8px; background:var(--paper-card);
  padding:8px 6px; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center;
  transition:.2s;
}
.cung-cell .cung-branch{font-family:'JetBrains Mono'; font-size:9.5px; letter-spacing:.1em; color:var(--gold); opacity:.85;}
.cung-cell .cung-name{font-family:'Lora',serif; font-weight:600; font-size:13.5px; color:var(--ink-soft); margin-top:3px; line-height:1.2;}
.cung-cell.is-menh{
  background:linear-gradient(150deg,var(--vermilion-bright),var(--vermilion));
  border-color:var(--vermilion);
}
.cung-cell.is-menh .cung-branch{color:var(--gold-pale); opacity:.9;}
.cung-cell.is-menh .cung-name{color:#fff8ee;}
.cung-cell.is-than{border-color:var(--gold); box-shadow:0 0 0 2px var(--gold-soft) inset;}
.cung-tag{
  position:absolute; top:3px; right:4px; font-family:'JetBrains Mono'; font-size:7px; letter-spacing:.06em;
  background:var(--gold); color:#2a1d10; padding:1px 4px; border-radius:4px; font-weight:700;
}
.cung-tag.alt{background:var(--ink); color:var(--gold-pale);}
.chart-center{
  grid-row:2/4; grid-column:2/4; border-radius:10px;
  background:radial-gradient(circle at 32% 22%,#4a3423,var(--ink) 75%);
  border:1px solid var(--gold-soft);
  display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center; padding:10px;
  box-shadow:inset 0 1px 2px rgba(255,255,255,.15);
}
.chart-center-label{font-family:'JetBrains Mono'; font-size:9px; letter-spacing:.16em; color:var(--gold-soft);}
.chart-center-star{font-family:'Lora',serif; font-style:italic; font-weight:700; font-size:clamp(19px,3vw,25px); color:var(--gold-pale); margin:6px 0 4px;}
.chart-center-sub{font-size:10.5px; color:var(--paper-deep); opacity:.75; line-height:1.4;}
@media(max-width:520px){
  .chart-grid{grid-template-rows:repeat(4,minmax(62px,1fr));}
  .cung-cell .cung-name{font-size:11.5px;}
  .chart-center-star{font-size:17px;}
}
.pillar{
  border:1px solid var(--paper-line); border-radius:12px; padding:16px 8px; text-align:center;
  background:linear-gradient(165deg,#ffffff,var(--paper-deep));
  box-shadow:0 10px 22px -16px rgba(150,110,40,.4);
}
.pillar .lb{font-size:10.5px; letter-spacing:.14em; text-transform:uppercase; color:var(--vermilion); font-weight:700;}
.pillar .val{font-family:'Lora',serif; font-size:22px; font-weight:700; margin-top:6px; color:var(--ink);}
.tv-sections{margin-top:30px; display:flex; flex-direction:column; gap:18px;}
.tv-block{
  border:1px solid var(--paper-line); border-radius:12px; padding:20px 24px;
  background:linear-gradient(165deg,#ffffff,var(--paper-deep));
  box-shadow:0 10px 22px -18px rgba(150,110,40,.35);
}
.tv-block h4{margin:0 0 8px; font-size:12px; letter-spacing:.14em; text-transform:uppercase; color:var(--vermilion);}
.tv-block p{margin:0; font-size:14.5px; line-height:1.75; color:var(--ink-soft);}
.disclaimer{margin-top:30px; font-size:12px; opacity:.6; text-align:center; line-height:1.6;}

@media(max-width:640px){
  nav.pages{display:none;}
}
</style>
</head>
<body>
<header class="topbar">
    
  <div class="brand" onclick="goHome()">
    <div class="seal">*</div>
    <div><h1>GIEO QUẺ<span> SOI VẬN SỐ</span></h1></div>
  </div>
  <nav class="pages">
    <button class="home-origin-btn" onclick="window.location.href='https://2410phongnguyen-eng.github.io/Koi/'">
    <span class="btn-icon"></span>
    <span class="btn-text">
        <small>TRANG CHỦ</small>
        <strong>Nishiki Hub</strong>
    </span>
</button>
    <button data-p="home" onclick="showPage('home')">Trang Chủ</button> 
  <button data-p="iching" onclick="showPage('iching')">Gieo Quẻ Dịch</button>
    <button data-p="tuvi" onclick="showPage('tuvi')">Tử Vi Bát Tự</button>
  </nav>
</header>

<!-- ================= HOME ================= -->
<section class="page" id="page-home">
  <div class="hero">
    <div class="eyebrow">KOI HOROSCOPE</div>
    <h2>Vén màn <em>vận mệnh</em><br>của chính bạn</h2>
    <div class="brush"></div>
    <p class="lead">Một không gian chiêm nghiệm do Koi kiến tạo, nơi bạn có thể gieo một quẻ Dịch cho câu hỏi đang canh cánh trong lòng, hoặc lập tứ trụ bát tự để soi rọi bản mệnh của riêng mình.</p>
  </div>
  <div class="gates">
    <div class="gate iching" onclick="showPage('iching')">
      <div class="num">Quẻ Dịch</div>
      <h3>Gieo Quẻ Kinh Dịch</h3>
      <p>Chọn một khía cạnh đang trăn trở, xoay vòng 64 lá quẻ và để định mệnh rút ra một quẻ dành riêng cho câu hỏi của bạn.</p>
      <span class="cta">Bắt đầu gieo quẻ</span>
      <div class="sym">☰</div>
    </div>
    <div class="gate tuvi" onclick="showPage('tuvi')">
      <div class="num">Tử Vi Bát Tự</div>
      <h3>Luận Giải Tử Vi Bát Tự</h3>
      <p>Nhập ngày giờ sinh để lập tứ trụ, tìm ra bản mệnh nạp âm và luận giải chi tiết về tính cách, sự nghiệp, tài lộc, tình duyên, sức khỏe.</p>
      <span class="cta">Lập tứ trụ của bạn</span>
      <div class="sym">卦</div>
    </div>
  </div>
  <div class="footnote">Nội dung mang tính chiêm nghiệm văn hóa truyền thống · Chỉ để tham khảo, giải trí</div>
</section>

<!-- ================= ICHING ================= -->
<section class="page" id="page-iching">
  <div class="subnav"><button class="back" onclick="goHome()">← Trang chủ</button></div>

  <div id="iching-step-aspect">
    <div class="section-title">Bạn muốn hỏi về điều gì?</div>
    <p class="section-sub">Hãy tĩnh tâm, nghĩ về một điều bạn đang thực sự băn khoăn, rồi chọn khía cạnh phù hợp nhất trước khi gieo quẻ.</p>
    <div class="aspects" id="aspect-grid"></div>
    <div class="proceed-wrap">
      <button class="btn-main" id="btn-to-reel" disabled onclick="goToReel()">Tiến hành gieo quẻ</button>
    </div>
  </div>

  <div id="iching-step-reel" style="display:none;">
    <div class="section-title">Xoay vòng 64 quẻ</div>
    <p class="section-sub">Nhấn <strong>“Gieo Quẻ”</strong> và để dòng chảy ngẫu nhiên chọn ra lá quẻ dành cho bạn.</p>
    <div class="reel-stage">
      <div class="reel-mask">
        <div class="marker"></div>
        <div class="reel-track idle" id="reel-track"></div>
      </div>
      <div class="reel-caption">— ĐANG XOAY VÒNG ĐỊNH MỆNH —</div>
    </div>
    <div class="proceed-wrap">
      <button class="btn-main" id="btn-draw" onclick="drawHexagram()">🀄 Gieo Quẻ</button>
    </div>
  </div>

  <div id="iching-step-result" style="display:none;"></div>
</section>

<!-- ================= TU VI ================= -->
<section class="page" id="page-tuvi">
  <div class="subnav"><button class="back" onclick="goHome()">← Trang chủ</button></div>
  <div class="section-title">Lập Tứ Trụ Bát Tự</div>
  <p class="section-sub">Nhập thông tin ngày giờ sinh dương lịch để luận giải bản mệnh. Kết quả mang tính tham khảo văn hóa, dựa trên phương pháp Bát Tự truyền thống được đơn giản hóa.</p>

  <div class="form-card">
    <div class="form-grid">
      <div class="field">
        <label>Họ và tên (không bắt buộc)</label>
        <input type="text" id="tv-name" placeholder="Nguyễn Văn A">
      </div>
      <div class="field">
        <label>Giới tính</label>
        <div class="gender-toggle">
          <button type="button" class="active" id="gender-nam" onclick="setGender('nam')">Nam</button>
          <button type="button" id="gender-nu" onclick="setGender('nu')">Nữ</button>
        </div>
      </div>
      <div class="field">
        <label>Ngày sinh dương lịch</label>
        <input type="date" id="tv-date">
      </div>
      <div class="field">
        <label>Giờ sinh (nếu biết)</label>
        <input type="time" id="tv-time" value="12:00">
      </div>
    </div>
    <div class="form-actions">
      <button class="btn-main" onclick="computeBaTu()">Luận Giải Bát Tự</button>
    </div>
  </div>

  <div id="tuvi-result"></div>
</section>

<script>
/* ============================================================
   DATA — 64 QUẺ KINH DỊCH
   ============================================================ */
const HEXAGRAMS = [
{id:1,name:"Thiên Vi Càn",ngoai:{s:"☰",n:"Càn"},noi:{s:"☰",n:"Càn"},nhom:"Càn",nguhanh:"Kim",cathung:"Đại Cát",trieu:"Khốn Long Đắc Thủy",trieuY:"Thời vận đã đến"},
{id:2,name:"Địa Vi Khôn",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☷",n:"Khôn"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Đại Cát",trieu:"Ngạ Hổ Đắc Thực",trieuY:"Thỏa lòng mãn ý"},
{id:3,name:"Thủy Lôi Truân",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☳",n:"Chấn"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Hung",trieu:"Loạn Ti Vô Đầu",trieuY:"Lòng dạ rối bời"},
{id:4,name:"Sơn Thủy Mông",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☵",n:"Khảm"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Hung",trieu:"Tiểu Quỷ Thâu Tiền",trieuY:"Thời vận không hay"},
{id:5,name:"Thủy Thiên Nhu",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☰",n:"Càn"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Cát",trieu:"Minh Châu Xuất Thổ",trieuY:"Vận tốt đã đến"},
{id:6,name:"Thiên Thủy Tụng",ngoai:{s:"☰",n:"Càn"},noi:{s:"☵",n:"Khảm"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Hung",trieu:"Nhị Nhân Tranh Lộ",trieuY:"Việc làm không thuận"},
{id:7,name:"Địa Thủy Sư",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☵",n:"Khảm"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Cát",trieu:"Mã Đáo Thành Công",trieuY:"Mọi sự tốt đẹp"},
{id:8,name:"Thủy Địa Tỷ",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☷",n:"Khôn"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Cát",trieu:"Thuận Phong Hành Thuyền",trieuY:"Việc gì cũng lợi"},
{id:9,name:"Phong Thiên Tiểu Súc",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☰",n:"Càn"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Bình Hòa",trieu:"Mật Vân Bất Vũ",trieuY:"Tạm thời phải nhẫn"},
{id:10,name:"Thiên Trạch Lý",ngoai:{s:"☰",n:"Càn"},noi:{s:"☱",n:"Đoài"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Cát",trieu:"Phượng Minh Kỳ Sơn",trieuY:"Quốc gia cát tường"},
{id:11,name:"Địa Thiên Thái",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☰",n:"Càn"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Cát",trieu:"Hỷ Báo Tam Nguyên",trieuY:"Đại cát đại lợi"},
{id:12,name:"Thiên Địa Bĩ",ngoai:{s:"☰",n:"Càn"},noi:{s:"☷",n:"Khôn"},nhom:"Càn",nguhanh:"Kim",cathung:"Hung",trieu:"Hổ Lạc Hãm Khanh",trieuY:"Cát ít hung nhiều"},
{id:13,name:"Thiên Hỏa Đồng Nhân",ngoai:{s:"☰",n:"Càn"},noi:{s:"☲",n:"Ly"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Cát",trieu:"Tiên Nhân Chỉ Lộ",trieuY:"Đi đâu cũng lợi"},
{id:14,name:"Hỏa Thiên Đại Hữu",ngoai:{s:"☲",n:"Ly"},noi:{s:"☰",n:"Càn"},nhom:"Càn",nguhanh:"Kim",cathung:"Đại Cát",trieu:"Nhuyễn Mộc Nô Tước",trieuY:"Làm việc chắc chắn"},
{id:15,name:"Địa Sơn Khiêm",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☶",n:"Cấn"},nhom:"Đoài",nguhanh:"Kim",cathung:"Cát",trieu:"Nhị Nhân Phân Kim",trieuY:"Vạn sự hanh thông"},
{id:16,name:"Lôi Địa Dự",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☷",n:"Khôn"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Cát",trieu:"Thanh Long Đắc Vị",trieuY:"Gặp hung hóa cát"},
{id:17,name:"Trạch Lôi Tùy",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☳",n:"Chấn"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Bình Hòa",trieu:"Bộ Bộ Đăng Cao",trieuY:"Lên cao từng bước"},
{id:18,name:"Sơn Phong Cổ",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☴",n:"Tốn"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Hung",trieu:"Thôi Ma Phần Đạo",trieuY:"Làm không đúng cách"},
{id:19,name:"Địa Trạch Lâm",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☱",n:"Đoài"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Bình Hòa",trieu:"Phát Chánh Thi Nhân",trieuY:"Thời vận hanh thông"},
{id:20,name:"Phong Địa Quán",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☷",n:"Khôn"},nhom:"Càn",nguhanh:"Kim",cathung:"Bình Hòa",trieu:"Hạn Bồng Phùng Hà",trieuY:"Quý nhân phù trợ"},
{id:21,name:"Hỏa Lôi Phệ Hạp",ngoai:{s:"☲",n:"Ly"},noi:{s:"☳",n:"Chấn"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Bình Hòa",trieu:"Cô Nhân Ngộ Thực",trieuY:"Gặp may gặp mắn"},
{id:22,name:"Sơn Hỏa Bí",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☲",n:"Ly"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Cát",trieu:"Hỷ Khí Doanh Môn",trieuY:"Vạn sự như ý"},
{id:23,name:"Sơn Địa Bác",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☷",n:"Khôn"},nhom:"Càn",nguhanh:"Kim",cathung:"Hung",trieu:"Ưng Thước Đồng Lâm",trieuY:"Việc không thành"},
{id:24,name:"Địa Lôi Phục",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☳",n:"Chấn"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Bình Hòa",trieu:"Phu Thê Phản Mục",trieuY:"Tráo trở lật lọng"},
{id:25,name:"Thiên Lôi Vô Vọng",ngoai:{s:"☰",n:"Càn"},noi:{s:"☳",n:"Chấn"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Hung",trieu:"Điểu Bị Lao Lung",trieuY:"Tù túng buồn lo"},
{id:26,name:"Sơn Thiên Đại Súc",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☰",n:"Càn"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Cát",trieu:"Trận Thế Đắc Khai",trieuY:"Không còn trở ngại"},
{id:27,name:"Sơn Lôi Di",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☳",n:"Chấn"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Cát Hanh",trieu:"Vị Thủy Phỏng Hiền",trieuY:"Bĩ cực thái lai"},
{id:28,name:"Trạch Phong Đại Quá",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☴",n:"Tốn"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Cát",trieu:"Dạ Mộng Kim Ngân",trieuY:"Không vẫn hoàn không"},
{id:29,name:"Thủy Vi Khảm",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☵",n:"Khảm"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Bình Hòa",trieu:"Thủy Để Lao Nguyệt",trieuY:"Uổng công phí sức"},
{id:30,name:"Hỏa Vi Ly",ngoai:{s:"☲",n:"Ly"},noi:{s:"☲",n:"Ly"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Cát",trieu:"Thiên Quan Tứ Phước",trieuY:"Phát phúc sinh tài"},
{id:31,name:"Trạch Sơn Hàm",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☶",n:"Cấn"},nhom:"Đoài",nguhanh:"Kim",cathung:"Cát",trieu:"Manh Nha Xuất Thổ",trieuY:"Thời vận đã đến"},
{id:32,name:"Lôi Phong Hằng",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☴",n:"Tốn"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Cát",trieu:"Ngư Lai Tràng Võng",trieuY:"Vạn sự như ý"},
{id:33,name:"Thiên Sơn Độn",ngoai:{s:"☰",n:"Càn"},noi:{s:"☶",n:"Cấn"},nhom:"Càn",nguhanh:"Kim",cathung:"Hung",trieu:"Nùng Vân Tế Nhật",trieuY:"Mưu sự bất thành"},
{id:34,name:"Lôi Thiên Đại Tráng",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☰",n:"Càn"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Cát",trieu:"Công Sư Đắc Mộc",trieuY:"Vận khí sắp lên"},
{id:35,name:"Hỏa Địa Tấn",ngoai:{s:"☲",n:"Ly"},noi:{s:"☷",n:"Khôn"},nhom:"Càn",nguhanh:"Kim",cathung:"Cát",trieu:"Sừ Địa Đắc Kim",trieuY:"Vận đỏ sắp đến"},
{id:36,name:"Địa Hỏa Minh Di",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☲",n:"Ly"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Hung",trieu:"Quá Giang Chiết Kiều",trieuY:"Vô cùng khó khăn"},
{id:37,name:"Phong Hỏa Gia Nhân",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☲",n:"Ly"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Cát",trieu:"Cảnh Lý Quan Hoa",trieuY:"Theo đuổi ảo ảnh"},
{id:38,name:"Hỏa Trạch Khuê",ngoai:{s:"☲",n:"Ly"},noi:{s:"☱",n:"Đoài"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Hung",trieu:"Phản Mại Trư Dương",trieuY:"Long đong lận đận"},
{id:39,name:"Thủy Sơn Kiển",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☶",n:"Cấn"},nhom:"Đoài",nguhanh:"Kim",cathung:"Hung",trieu:"Vũ Tuyết Tải Đồ",trieuY:"Mưu sự không đúng"},
{id:40,name:"Lôi Thủy Giải",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☵",n:"Khảm"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Cát",trieu:"Ngũ Quan Thoát Nạn",trieuY:"May mắn thoát nạn"},
{id:41,name:"Sơn Trạch Tổn",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☱",n:"Đoài"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Bình Hòa",trieu:"Thôi Xa Phí Lực",trieuY:"Uổng phí công sức"},
{id:42,name:"Phong Lôi Ích",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☳",n:"Chấn"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Cát",trieu:"Khô Mộc Khai Hoa",trieuY:"Bĩ cực vinh lai"},
{id:43,name:"Trạch Thiên Quải",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☰",n:"Càn"},nhom:"Khôn",nguhanh:"Thổ",cathung:"Hung",trieu:"Du Phong Thoát Võng",trieuY:"Gặp hung hoá cát"},
{id:44,name:"Thiên Phong Cấu",ngoai:{s:"☰",n:"Càn"},noi:{s:"☴",n:"Tốn"},nhom:"Càn",nguhanh:"Kim",cathung:"Bình Hòa",trieu:"Tha Hương Ngộ Hữu",trieuY:"Thời vận đã đến"},
{id:45,name:"Trạch Địa Tụy",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☷",n:"Khôn"},nhom:"Đoài",nguhanh:"Kim",cathung:"Cát",trieu:"Ngư Lý Hóa Long",trieuY:"Rồng bay lên trời"},
{id:46,name:"Địa Phong Thăng",ngoai:{s:"☷",n:"Khôn"},noi:{s:"☴",n:"Tốn"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Cát",trieu:"Chỉ Nhật Cao Thăng",trieuY:"Phát tài phát lộc"},
{id:47,name:"Trạch Thủy Khốn",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☵",n:"Khảm"},nhom:"Đoài",nguhanh:"Kim",cathung:"Bình Hòa",trieu:"Thoát Lãng Trừu Đê",trieuY:"Tình trạng bất ổn"},
{id:48,name:"Thủy Phong Tỉnh",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☴",n:"Tốn"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Bình Hòa",trieu:"Khô Tỉnh Sanh Tuyền",trieuY:"Vận tốt đã đến"},
{id:49,name:"Trạch Hỏa Cách",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☲",n:"Ly"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Cát",trieu:"Hạn Miêu Đắc Vũ",trieuY:"Vận tốt đã đến"},
{id:50,name:"Hỏa Phong Đỉnh",ngoai:{s:"☲",n:"Ly"},noi:{s:"☴",n:"Tốn"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Cát",trieu:"Ngư Ông Đắc Lợi",trieuY:"Nhất cử lưỡng tiện"},
{id:51,name:"Lôi Vi Chấn",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☳",n:"Chấn"},nhom:"Chấn",nguhanh:"Mộc",cathung:"Bình Hòa",trieu:"Kim Chung Dạ Tràng",trieuY:"Mọi sự thành công"},
{id:52,name:"Sơn Vi Cấn",ngoai:{s:"☶",n:"Cấn"},noi:{s:"☶",n:"Cấn"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Bình Hòa",trieu:"Nhân Đoản Táo Cao",trieuY:"Mọi việc bất thuận"},
{id:53,name:"Phong Sơn Tiệm",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☶",n:"Cấn"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Cát",trieu:"Tuấn Mã Xuất Lung",trieuY:"Trứng để đầu đẳng"},
{id:54,name:"Lôi Trạch Quy Muội",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☱",n:"Đoài"},nhom:"Đoài",nguhanh:"Kim",cathung:"Hung",trieu:"Duyên Mộc Cầu Ngư",trieuY:"Mưu sự bất thành"},
{id:55,name:"Lôi Hỏa Phong",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☲",n:"Ly"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Cát",trieu:"Cổ Kính Trùng Minh",trieuY:"Vận tốt trở lại"},
{id:56,name:"Hỏa Sơn Lữ",ngoai:{s:"☲",n:"Ly"},noi:{s:"☶",n:"Cấn"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Bình Hòa",trieu:"Túc Điểu Phần Sào",trieuY:"Việc làm không thành"},
{id:57,name:"Phong Vi Tốn",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☴",n:"Tốn"},nhom:"Tốn",nguhanh:"Mộc",cathung:"Bình Hòa",trieu:"Châu Đắc Thuận Phong",trieuY:"Khốn cực sinh phúc"},
{id:58,name:"Trạch Vi Đoài",ngoai:{s:"☱",n:"Đoài"},noi:{s:"☱",n:"Đoài"},nhom:"Đoài",nguhanh:"Kim",cathung:"Cát",trieu:"Chẩn Thủy Hòa Nê",trieuY:"Vô cùng thuận tiện"},
{id:59,name:"Phong Thủy Hoán",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☵",n:"Khảm"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Hung",trieu:"Cách Hà Vọng Kim",trieuY:"Uổng công phí sức"},
{id:60,name:"Thủy Trạch Tiết",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☱",n:"Đoài"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Cát",trieu:"Trảm Tướng Phong Thần",trieuY:"Không phải kiêng kị"},
{id:61,name:"Phong Trạch Trung Phu",ngoai:{s:"☴",n:"Tốn"},noi:{s:"☱",n:"Đoài"},nhom:"Cấn",nguhanh:"Thổ",cathung:"Cát",trieu:"Hành Tẩu Bạc Băng",trieuY:"Vô cùng tốt lành"},
{id:62,name:"Lôi Sơn Tiểu Quá",ngoai:{s:"☳",n:"Chấn"},noi:{s:"☶",n:"Cấn"},nhom:"Đoài",nguhanh:"Kim",cathung:"Bình Hòa",trieu:"Cấp Quá Độc Kiều",trieuY:"Tiến lợi lui hại"},
{id:63,name:"Thủy Hỏa Ký Tế",ngoai:{s:"☵",n:"Khảm"},noi:{s:"☲",n:"Ly"},nhom:"Khảm",nguhanh:"Thủy",cathung:"Đại Cát",trieu:"Kim Bảng Đề Danh",trieuY:"Cát khánh như ý"},
{id:64,name:"Hỏa Thủy Vị Tế",ngoai:{s:"☲",n:"Ly"},noi:{s:"☵",n:"Khảm"},nhom:"Ly",nguhanh:"Hỏa",cathung:"Hung",trieu:"Thái Tuế Nguyệt Kiến",trieuY:"Tiểu nhân ám hại"}
];

const ASPECTS = [
 {key:'tinhduyen', label:'Tình Duyên', ic:'♥'},
 {key:'sunghiep', label:'Sự Nghiệp', ic:'⚑'},
 {key:'tailoc', label:'Tài Lộc', ic:'⧫'},
 {key:'suckhoe', label:'Sức Khỏe', ic:'✚'},
 {key:'hoctap', label:'Học Tập - Thi Cử', ic:'✎'},
 {key:'giadao', label:'Gia Đạo', ic:'⌂'}
];

const ICHING_READINGS = {
  1: {
    tinhduyen: {
      s: "Càn là trời, tượng của sức mạnh, chủ động và chí tiến thủ. Trong chuyện tình cảm, quẻ này cho thấy duyên phận có xu hướng tiến về phía trước, nhưng một mối quan hệ bền lâu cần sự cân bằng giữa chủ động và lắng nghe. Người độc thân có thể gặp một người có cá tính mạnh; người đang có đôi nên cùng nhau xác lập hướng đi rõ ràng.",
      a: "Đừng chỉ dùng ý chí của mình để dẫn dắt tình cảm. Hãy để đối phương có tiếng nói và dành thời gian tìm hiểu nhau trước khi đưa ra quyết định lớn."
    },
    sunghiep: {
      s: "Thiên Vi Càn tượng trưng cho sức sáng tạo, nghị lực và khả năng tự mình khai mở con đường. Với sự nghiệp, đây là quẻ của người có thể đứng ra đảm nhiệm việc khó, thích hợp bắt đầu một mục tiêu mới hoặc gánh vác trách nhiệm lớn. Thành quả đến từ năng lực thực sự chứ không phải may rủi nhất thời.",
      a: "Hãy đặt mục tiêu cao nhưng chia thành từng bước cụ thể. Có tài mà quá nóng vội thì dễ tự tạo trở ngại cho chính mình."
    },
    tailoc: {
      s: "Quẻ Càn mang khí thế mạnh và chủ về sự vận động không ngừng. Tài lộc có cơ hội mở rộng khi tiền bạc được tạo ra bằng năng lực, sự chủ động và khả năng nắm bắt thời cơ. Tuy nhiên, càng có khả năng kiếm tiền càng cần biết tiết chế ham muốn mở rộng quá nhanh.",
      a: "Ưu tiên tích lũy và xây nền tảng trước khi mạo hiểm lớn. Đừng để lòng tham lợi khiến một vận tốt trở thành quá tay."
    },
    suckhoe: {
      s: "Khí Càn thiên về cương kiện, biểu tượng cho sức sống và nghị lực. Quẻ này nhắc đến trạng thái tinh thần mạnh mẽ nhưng cũng cảnh báo việc cố gắng quá mức. Khi luôn muốn tiến về phía trước, con người dễ quên mất nhu cầu nghỉ ngơi của chính mình.",
      a: "Giữ nhịp sinh hoạt cân bằng, xen kẽ vận động và nghỉ ngơi. Đừng xem sự mệt mỏi là điều phải chịu đựng mãi."
    },
    hoctap: {
      s: "Càn tượng cho sự tự cường và không ngừng tiến thủ. Trong học tập, đây là hình tượng của người có khả năng tự đặt mục tiêu và vượt qua giới hạn của bản thân. Kết quả tốt nhất đến khi ý chí được kết hợp với phương pháp học có hệ thống.",
      a: "Chọn một mục tiêu rõ ràng rồi kiên trì theo đuổi đến cùng. Đừng học theo cảm hứng nhất thời; kỷ luật mới biến năng lực thành thành quả."
    },
    giadao: {
      s: "Càn mang hình tượng của người đứng đầu và tinh thần gánh vác. Trong gia đạo, quẻ nhắc rằng một người mạnh mẽ có thể trở thành chỗ dựa cho gia đình, nhưng cũng dễ vô tình áp đặt suy nghĩ của mình lên người thân.",
      a: "Hãy dùng sự vững vàng để che chở thay vì điều khiển. Một gia đình hòa thuận cần cả trách nhiệm lẫn sự lắng nghe."
    }
  },

  2: {
    tinhduyen: {
      s: "Khôn là đất, tượng của sự bao dung, tiếp nhận và nuôi dưỡng. Trong tình duyên, quẻ cho thấy tình cảm không nhất thiết phải rực rỡ mới sâu sắc; sự chân thành và khả năng đồng hành mới là nền móng lâu dài. Người đang yêu nên chú trọng sự thấu hiểu hơn là đòi hỏi đối phương phải thay đổi.",
      a: "Hãy học cách lắng nghe và nhường nhịn đúng lúc. Tình cảm bền lâu thường được vun bằng những điều nhỏ bé nhưng đều đặn."
    },
    sunghiep: {
      s: "Địa Vi Khôn không thiên về tranh đoạt vị trí đứng đầu mà thiên về khả năng nâng đỡ, phối hợp và bền bỉ hoàn thành công việc. Trong sự nghiệp, đây là thời kỳ thích hợp để xây nền móng, học hỏi kinh nghiệm và phát huy năng lực làm việc cùng người khác.",
      a: "Không cần lúc nào cũng đứng ở vị trí nổi bật. Hãy trở thành người đáng tin cậy; thành quả sẽ đến từ sự bền bỉ."
    },
    tailoc: {
      s: "Khôn tượng đất đai, chủ về sự tích lũy và sinh dưỡng. Tài lộc vì thế thiên về kiểu tăng trưởng chậm mà chắc hơn là khoản lợi bất ngờ. Những gì được vun đắp đều đặn có khả năng trở thành nền tảng tài chính lâu dài.",
      a: "Ưu tiên tiết kiệm, tích lũy và quản lý tiền bạc có kế hoạch. Đừng nóng lòng tìm con đường làm giàu quá nhanh."
    },
    suckhoe: {
      s: "Khôn mang tính nhu thuận, ổn định và dưỡng sinh. Quẻ nhắc rằng sức khỏe được tạo nên từ nếp sống đều đặn hơn là những thay đổi nhất thời. Khi tinh thần quá lo nghĩ hoặc sinh hoạt thất thường, sự cân bằng dễ bị phá vỡ.",
      a: "Giữ giờ giấc sinh hoạt ổn định, ăn uống điều độ và dành thời gian thư giãn. Sự bình ổn cũng là một dạng dưỡng sinh."
    },
    hoctap: {
      s: "Địa Vi Khôn tượng cho quá trình tiếp nhận, tích lũy và bồi đắp. Trong học tập, người biết kiên nhẫn tiếp thu từng phần sẽ tiến xa hơn người chỉ muốn đạt kết quả thật nhanh. Đây là quẻ của nền tảng vững chắc.",
      a: "Học chậm mà chắc, ghi nhớ bằng cách hệ thống hóa kiến thức. Đừng nóng vội so sánh tiến độ của mình với người khác."
    },
    giadao: {
      s: "Khôn là hình tượng của đất mẹ, chủ về sự bao dung và che chở. Trong gia đình, quẻ cho thấy giá trị của sự nhẫn nại, chăm sóc và biết giữ hòa khí. Một người biết lùi lại đúng lúc có thể hóa giải nhiều mâu thuẫn.",
      a: "Hãy trân trọng những người âm thầm vun vén cho gia đình. Có những tình cảm không cần nói lớn nhưng cần được đáp lại bằng hành động."
    }
  },
  3: {
    tinhduyen: {
      s: "Thủy Lôi Truân tượng lúc vạn vật mới sinh, phía trước còn nhiều trở ngại. Trong tình cảm, duyên có thể đến nhưng chưa thuận ngay từ đầu, dễ có sự ngập ngừng, hiểu lầm hoặc hoàn cảnh khiến hai người khó tiến gần.",
      a: "Đừng ép một mối duyên phải có kết quả quá sớm. Hãy để thời gian làm rõ lòng người và chỉ tiến thêm khi cả hai thật sự hiểu nhau."
    },
    sunghiep: {
      s: "Truân là cảnh tượng khởi đầu gian nan, như mầm non phải xuyên qua lớp đất dày mới có thể vươn lên. Công việc mới có thể nhiều vướng mắc, kế hoạch dễ phát sinh điều ngoài dự liệu.",
      a: "Lúc này nên củng cố nền móng thay vì nóng vội mở rộng. Gặp khó thì tìm người có kinh nghiệm để cùng tháo gỡ."
    },
    tailoc: {
      s: "Tài vận của Truân thiên về giai đoạn gây dựng. Tiền bạc có thể chưa thông suốt, việc kiếm được rồi giữ được đều cần sự tính toán. Càng nóng lòng muốn thu lợi nhanh càng dễ gặp trở ngại.",
      a: "Ưu tiên bảo toàn nguồn lực, hạn chế quyết định tài chính thiếu thông tin và kiên nhẫn chờ thời thế sáng rõ hơn."
    },
    suckhoe: {
      s: "Truân tượng cho trạng thái ban đầu nhiều bất ổn. Quẻ nhắc đến sự cần thiết của việc điều chỉnh nhịp sống và không để áp lực kéo dài.",
      a: "Giữ sinh hoạt đều đặn và chú ý những dấu hiệu bất thường. Nếu có vấn đề sức khỏe thực tế, hãy tìm sự tư vấn phù hợp thay vì dựa vào quẻ."
    },
    hoctap: {
      s: "Truân là quẻ của giai đoạn bắt đầu khó khăn. Kiến thức mới có thể khiến người học cảm thấy chậm tiến bộ, nhưng chính những trở ngại ban đầu lại tạo nên nền tảng vững chắc.",
      a: "Đừng bỏ cuộc chỉ vì chưa hiểu ngay. Chia kiến thức thành từng phần nhỏ, học chắc từng bước rồi mới tiến lên."
    },
    giadao: {
      s: "Trong gia đạo, Truân cho thấy một số việc có thể chưa được thuận hòa, mỗi người có một nỗi lo riêng. Muốn gia đình yên ổn cần có người biết đứng ra kết nối.",
      a: "Đừng để những chuyện nhỏ tích tụ thành khoảng cách. Nên nói chuyện bình tĩnh và giải quyết từng vấn đề một."
    }
  },

  4: {
    tinhduyen: {
      s: "Sơn Thủy Mông tượng người trẻ đứng trước con đường chưa rõ lối, cần được khai mở bằng sự học hỏi. Trong tình duyên, điều quan trọng không phải cảm xúc nhất thời mà là hiểu rõ chính mình và hiểu người đối diện.",
      a: "Đừng vội lý tưởng hóa một người khi còn chưa hiểu họ. Tình cảm cần trưởng thành cùng với sự hiểu biết."
    },
    sunghiep: {
      s: "Mông chủ về sự non trẻ và học hỏi. Trong công việc, đây là thời kỳ nên tích lũy kinh nghiệm, chấp nhận mình còn thiếu sót và tìm đúng người để học hỏi.",
      a: "Đừng ngại hỏi người giỏi hơn. Biết mình chưa biết gì chính là bước đầu của tiến bộ."
    },
    tailoc: {
      s: "Quẻ Mông nhắc rằng thiếu hiểu biết dễ dẫn đến quyết định sai về tiền bạc. Tài vận không nên đặt trên sự phỏng đoán hoặc nghe theo lời rủ rê.",
      a: "Trước khi quyết định chuyện tiền bạc, hãy tìm hiểu thật kỹ. Không hiểu rõ thì chưa nên mạo hiểm."
    },
    suckhoe: {
      s: "Mông thiên về sự thiếu kinh nghiệm và chưa hiểu rõ căn nguyên. Quẻ nhắc con người không nên tự suy đoán mọi vấn đề liên quan đến cơ thể.",
      a: "Nếu có dấu hiệu bất thường, hãy hỏi người lớn hoặc chuyên gia y tế. Đừng tự chẩn đoán chỉ dựa trên những thông tin không chắc chắn."
    },
    hoctap: {
      s: "Mông chính là hình tượng của người học đang đứng trước cánh cửa tri thức. Đây là quẻ rất hợp với việc cầu học, đặt câu hỏi và tìm người dẫn đường.",
      a: "Hãy hỏi đúng câu hỏi và sửa sai ngay khi phát hiện thiếu sót. Người biết học từ sai lầm sẽ tiến rất nhanh."
    },
    giadao: {
      s: "Trong gia đạo, Mông nhắc đến khoảng cách về nhận thức giữa các thành viên. Có người cần được hướng dẫn, có người cần học cách kiên nhẫn.",
      a: "Thay vì trách móc, hãy giải thích. Gia đình càng bình tĩnh thì những khác biệt càng dễ hóa giải."
    }
  },

  5: {
    tinhduyen: {
      s: "Thủy Thiên Nhu là quẻ của sự chờ đợi đúng thời. Trong tình cảm, có những duyên phận không thể cưỡng cầu; càng nóng vội càng dễ làm hỏng điều vốn đang có khả năng phát triển.",
      a: "Hãy để tình cảm có thời gian tự bộc lộ. Chờ đợi không phải thụ động, mà là biết giữ đúng khoảng cách."
    },
    sunghiep: {
      s: "Nhu tượng mây nước tụ trên trời nhưng chưa thành mưa, báo hiệu thời cơ đang hình thành nhưng chưa đến lúc hành động mạnh. Công việc cần chuẩn bị kỹ trước khi bước vào giai đoạn quyết định.",
      a: "Chuẩn bị thật tốt trong lúc chờ thời. Khi cơ hội xuất hiện, người có nền tảng sẽ là người nắm được nó."
    },
    tailoc: {
      s: "Tài vận của Nhu thiên về tích lũy và chờ thời. Không nên vì muốn có lợi ngay mà đưa ra quyết định hấp tấp.",
      a: "Giữ nguồn lực ổn định, tránh tiêu dùng hoặc đầu tư theo cảm xúc. Chờ thông tin rõ ràng rồi mới hành động."
    },
    suckhoe: {
      s: "Nhu nhắc đến việc giữ trạng thái ổn định thay vì cưỡng ép cơ thể hoạt động quá mức. Sự nghỉ ngơi đúng lúc có giá trị không kém sự cố gắng.",
      a: "Biết dừng khi cần. Giấc ngủ, nghỉ ngơi và nhịp sinh hoạt đều đặn là điều nên được ưu tiên."
    },
    hoctap: {
      s: "Trong học tập, Nhu khuyên người học không nên nóng lòng muốn hiểu tất cả ngay lập tức. Một số kiến thức cần thời gian để lắng xuống rồi mới thật sự thấu hiểu.",
      a: "Ôn lại kiến thức cũ trước khi học phần mới. Có những điều càng học chậm lại càng nhớ lâu."
    },
    giadao: {
      s: "Gia đạo dưới quẻ Nhu cần sự nhẫn nại. Một số chuyện chưa thể giải quyết ngay, nhưng nếu mọi người giữ bình tĩnh thì tình thế sẽ dần sáng.",
      a: "Đừng tranh luận khi cảm xúc đang cao. Chọn đúng thời điểm nói chuyện sẽ hiệu quả hơn nhiều."
    }
  },

  6: {
    tinhduyen: {
      s: "Thiên Thủy Tụng mang tượng tranh luận và bất đồng. Trong tình cảm, hai người dễ nhìn một sự việc từ hai phía khác nhau, càng cố chứng minh mình đúng càng khiến khoảng cách lớn hơn.",
      a: "Đừng biến tình yêu thành cuộc phân thắng bại. Khi có mâu thuẫn, hãy tìm điều cả hai cùng muốn bảo vệ."
    },
    sunghiep: {
      s: "Tụng báo hiệu sự bất đồng quan điểm. Công việc có thể xuất hiện tranh chấp, cạnh tranh hoặc vấn đề cần phân định rõ ràng.",
      a: "Giữ bằng chứng, nguyên tắc và lời nói chừng mực. Không phải cuộc tranh luận nào cũng cần thắng."
    },
    tailoc: {
      s: "Tụng cảnh báo tài lộc dễ bị hao bởi tranh chấp hoặc quyết định thiếu bình tĩnh. Những khoản lợi tưởng như hấp dẫn có thể kéo theo rắc rối.",
      a: "Rõ ràng trong chuyện tiền bạc, tránh vay mượn hoặc thỏa thuận thiếu minh bạch."
    },
    suckhoe: {
      s: "Quẻ Tụng cho thấy trạng thái tinh thần dễ căng thẳng vì bất đồng và áp lực. Khi tâm trí không được nghỉ ngơi, việc học tập và sinh hoạt cũng dễ bị ảnh hưởng.",
      a: "Tìm cách giải tỏa căng thẳng lành mạnh và nói chuyện với người đáng tin cậy khi áp lực kéo dài."
    },
    hoctap: {
      s: "Trong học tập, Tụng có thể biểu hiện sự bất đồng quan điểm hoặc quá chú trọng việc hơn thua. Người học dễ mất thời gian chứng minh mình đúng thay vì tìm ra đáp án đúng.",
      a: "Hãy tranh luận để tìm chân lý chứ không phải để thắng người khác. Biết sửa sai là một dạng tiến bộ."
    },
    giadao: {
      s: "Tụng trong gia đạo dễ xuất hiện khi các thành viên đều muốn bảo vệ quan điểm riêng. Nếu không ai chịu lùi một bước, chuyện nhỏ cũng thành chuyện lớn.",
      a: "Hãy chọn hòa khí thay vì hơn thua. Có lúc im lặng một lúc lại là cách tốt nhất để giữ tình thân."
    }
  },

  7: {
    tinhduyen: {
      s: "Địa Thủy Sư tượng đoàn quân có tổ chức, chủ về kỷ luật và sự đồng lòng. Trong tình cảm, một mối quan hệ muốn bền cần hai người cùng đứng về một phía thay vì kéo nhau vào những cuộc đối đầu.",
      a: "Hãy thống nhất nguyên tắc và tôn trọng ranh giới của nhau. Đừng biến người mình thương thành đối thủ."
    },
    sunghiep: {
      s: "Sư là quẻ của tổ chức, kỷ luật và khả năng tập hợp lực lượng. Trong sự nghiệp, thành công đến mạnh hơn khi biết phối hợp với tập thể.",
      a: "Đừng ôm hết mọi việc. Biết phân công và tin tưởng người khác sẽ giúp công việc tiến xa."
    },
    tailoc: {
      s: "Tài lộc của Sư đến từ tổ chức và khả năng quản lý nguồn lực. Tiền bạc cần được phân bổ có kế hoạch, tránh sử dụng tùy tiện.",
      a: "Lập kế hoạch chi tiêu rõ ràng và ưu tiên những mục tiêu dài hạn."
    },
    suckhoe: {
      s: "Sư đề cao kỷ luật. Sức khỏe cũng vậy, không thể chỉ dựa vào vài ngày cố gắng mà cần một nếp sống ổn định.",
      a: "Xây dựng thói quen đều đặn thay vì đặt mục tiêu quá sức rồi nhanh chóng bỏ cuộc."
    },
    hoctap: {
      s: "Sư trong học tập tượng cho chiến lược và kỷ luật. Một khối lượng kiến thức lớn sẽ trở nên dễ kiểm soát khi được chia thành từng phần và có kế hoạch.",
      a: "Hãy lập thời khóa biểu thực tế, ưu tiên phần quan trọng và duy trì đều đặn."
    },
    giadao: {
      s: "Trong gia đình, Sư nhấn mạnh vai trò của trật tự và trách nhiệm. Mỗi người cần biết phần việc của mình nhưng không nên dùng quyền hạn để áp đặt.",
      a: "Phân chia trách nhiệm rõ ràng nhưng vẫn giữ sự tôn trọng và yêu thương."
    }
  },

  8: {
    tinhduyen: {
      s: "Thủy Địa Tỷ tượng sự gần gũi, tương trợ và kết hợp. Trong tình cảm, đây là quẻ coi trọng sự đồng hành; một mối duyên tốt thường khiến hai người cảm thấy có thể dựa vào nhau mà vẫn giữ được sự tự do cần thiết.",
      a: "Hãy xây dựng niềm tin bằng hành động đều đặn. Đừng chỉ nói về tình cảm, hãy để cách đối xử chứng minh điều đó."
    },
    sunghiep: {
      s: "Tỷ chủ về liên kết và hợp tác. Trong sự nghiệp, cơ hội có thể đến thông qua bạn bè, đồng nghiệp hoặc một tập thể phù hợp.",
      a: "Biết hợp tác nhưng cũng cần chọn đúng người. Quan hệ tốt phải dựa trên sự tin cậy và trách nhiệm."
    },
    tailoc: {
      s: "Tài lộc của Tỷ có thể được thúc đẩy bởi sự hợp tác và hỗ trợ lẫn nhau. Tuy nhiên, tiền bạc càng liên quan nhiều người càng cần minh bạch.",
      a: "Nếu cùng làm việc hoặc sử dụng tài chính chung, hãy thống nhất rõ ràng ngay từ đầu."
    },
    suckhoe: {
      s: "Tỷ nhắc rằng con người không nên tự mình gánh mọi áp lực. Sự quan tâm và hỗ trợ đúng lúc cũng góp phần giữ tinh thần ổn định.",
      a: "Đừng ngại tìm người đáng tin để chia sẻ khi thấy quá tải."
    },
    hoctap: {
      s: "Trong học tập, Tỷ thuận cho việc học nhóm, trao đổi và giúp đỡ lẫn nhau. Một kiến thức được giải thích cho người khác thường cũng trở nên sâu sắc hơn trong chính mình.",
      a: "Hãy tìm một nhóm học tập nghiêm túc và cùng nhau giải quyết những phần khó."
    },
    giadao: {
      s: "Tỷ là quẻ của sự gắn kết nên khá thuận cho gia đạo. Mỗi thành viên khi biết nghĩ cho nhau sẽ tạo thành một mái nhà vững.",
      a: "Giữ sự đoàn kết nhưng không can thiệp quá sâu vào mọi chuyện riêng của nhau."
    }
  },

  9: {
    tinhduyen: {
      s: "Phong Thiên Tiểu Súc tượng sức mạnh đang được tích tụ nhưng chưa thể phát huy hoàn toàn. Trong tình cảm, duyên có nhưng còn một lớp ngăn cách nhỏ; mọi việc cần thêm thời gian.",
      a: "Đừng cưỡng ép tiến độ của mối quan hệ. Kiên nhẫn vun bồi những điều nhỏ sẽ có giá trị hơn một lời hứa lớn."
    },
    sunghiep: {
      s: "Tiểu Súc chủ tích lũy từng chút một. Sự nghiệp chưa phải lúc bùng nổ mạnh nhưng rất thích hợp để hoàn thiện kỹ năng và chuẩn bị cho bước tiến sau.",
      a: "Đừng coi những tiến bộ nhỏ là vô nghĩa. Tích lũy đủ lâu sẽ tạo thành bước chuyển lớn."
    },
    tailoc: {
      s: "Tài vận của Tiểu Súc thiên về những khoản nhỏ tích lũy dần. Không nên kỳ vọng lợi nhuận quá lớn trong thời gian ngắn.",
      a: "Tiết chế chi tiêu và duy trì thói quen tích lũy. Ít nhưng đều còn tốt hơn nhiều mà thiếu ổn định."
    },
    suckhoe: {
      s: "Tiểu Súc nhắc đến việc điều chỉnh từng chút thay vì thay đổi quá mạnh. Cơ thể và tinh thần cần thời gian thích nghi.",
      a: "Xây dựng thói quen tốt từng bước và tránh ép bản thân thay đổi quá đột ngột."
    },
    hoctap: {
      s: "Quẻ này rất hợp với phương pháp học tích lũy. Mỗi ngày thêm một ít kiến thức, lâu dần sẽ tạo thành nền tảng đáng kể.",
      a: "Đặt mục tiêu nhỏ nhưng duy trì đều. Đừng chờ có hứng mới học."
    },
    giadao: {
      s: "Tiểu Súc trong gia đạo cho thấy những điều chưa thuận chỉ ở mức nhỏ nếu mọi người biết nhường nhau. Một vài lời nói nhẹ nhàng có thể hóa giải nhiều điều.",
      a: "Giữ hòa khí từ những chuyện nhỏ, đừng để tiểu tiết trở thành nguyên nhân của khoảng cách."
    }
  },

  10: {
    tinhduyen: {
      s: "Thiên Trạch Lý tượng bước đi trên con đường cần thận trọng. Trong tình cảm, có sức hút nhưng cũng có ranh giới; nếu thiếu tinh tế, một lời nói hoặc hành động nhỏ cũng có thể khiến đối phương tổn thương.",
      a: "Biết tôn trọng khoảng cách và cảm xúc của người kia. Tình cảm đẹp nhất khi cả hai cảm thấy được trân trọng."
    },
    sunghiep: {
      s: "Lý tượng cho việc bước đi đúng phép tắc giữa hoàn cảnh phức tạp. Trong sự nghiệp, năng lực quan trọng nhưng cách ứng xử, kỷ luật và biết giữ chừng mực cũng quyết định thành công.",
      a: "Làm việc cẩn trọng, giữ lời và đừng xem nhẹ quy tắc. Uy tín được xây từ những điều rất nhỏ."
    },
    tailoc: {
      s: "Tài vận của Lý cần sự thận trọng. Có cơ hội nhưng không nên vì thấy lợi trước mắt mà bỏ qua những rủi ro phía sau.",
      a: "Trước mỗi quyết định tài chính, hãy cân nhắc cả khả năng mất mát chứ không chỉ nhìn vào lợi ích."
    },
    suckhoe: {
      s: "Lý nhắc đến sự cẩn trọng trong từng bước. Trong đời sống, việc giữ thói quen điều độ và tránh những hành động bất cẩn sẽ quan trọng hơn việc cố gắng quá mức.",
      a: "Quan tâm đến an toàn trong sinh hoạt, nghỉ ngơi đầy đủ và không chủ quan trước những dấu hiệu bất thường."
    },
    hoctap: {
      s: "Lý trong học tập tượng cho việc tiến từng bước có phương pháp. Người học không nên chỉ chạy theo tốc độ mà cần biết mình đang học gì và học để làm gì.",
      a: "Lập trình tự học rõ ràng, làm chắc từng dạng bài rồi mới nâng độ khó."
    },
    giadao: {
      s: "Trong gia đạo, Lý nhắc mỗi người cần biết chừng mực. Tôn trọng người thân không có nghĩa là xa cách, mà là hiểu đâu là lời nên nói và việc nên làm.",
      a: "Giữ lễ nghĩa trong lời nói, nhất là khi đang bất đồng. Một thái độ đúng có thể làm dịu cả một cuộc tranh luận."
    }
  },
    11: {
    tinhduyen: {
      s: "Địa Thiên Thái tượng trời đất giao hòa, âm dương thông đạt. Trong tình duyên, đây là thời điểm dễ tạo cảm giác thấu hiểu và gần gũi; những khoảng cách trước đó có cơ hội được hóa giải.",
      a: "Nếu đang có một mối quan hệ tốt, hãy biết trân trọng thay vì xem đó là điều hiển nhiên."
    },
    sunghiep: {
      s: "Thái là thời vận thông suốt, công việc dễ gặp sự phối hợp thuận lợi. Những điều từng đình trệ có thể bắt đầu chuyển động.",
      a: "Tận dụng thời thuận để xây nền lâu dài, đừng chỉ hưởng thành quả trước mắt."
    },
    tailoc: {
      s: "Thái chủ thông đạt nên tài vận có chiều hướng rộng mở. Tuy vậy, lúc thuận lợi nhất cũng là lúc cần tỉnh táo trước việc tiêu dùng quá tay.",
      a: "Có lộc nên biết giữ lộc. Dành một phần cho tích lũy thay vì sử dụng hết ngay."
    },
    suckhoe: {
      s: "Thái mang tượng cân bằng và giao hòa. Tinh thần ổn định sẽ giúp đời sống trở nên nhẹ nhàng hơn.",
      a: "Duy trì những thói quen đang tốt và đừng vì cảm thấy khỏe mà bỏ qua việc chăm sóc bản thân."
    },
    hoctap: {
      s: "Thái cho thấy kiến thức bắt đầu thông suốt, những điều trước đây khó hiểu có thể dần kết nối thành hệ thống.",
      a: "Đây là lúc nên tổng hợp kiến thức thay vì chỉ học từng phần rời rạc."
    },
    giadao: {
      s: "Thái là một trong những tượng đẹp cho sự hòa hợp. Trong gia đình, sự cảm thông giữa các thành viên có thể giúp nhiều chuyện trở nên nhẹ nhàng.",
      a: "Hãy chủ động tạo không khí vui vẻ và đừng để những chuyện nhỏ phá mất sự hòa thuận."
    }
  },

  12: {
    tinhduyen: {
      s: "Thiên Địa Bĩ tượng trời đất không giao, khí vận bị ngăn cách. Trong tình cảm, hai người có thể vẫn quan tâm nhưng khó tìm được tiếng nói chung.",
      a: "Đừng cố ép mọi chuyện phải giải quyết ngay. Có lúc giữ bình tĩnh và cho nhau không gian lại tốt hơn."
    },
    sunghiep: {
      s: "Bĩ cho thấy hoàn cảnh chưa thông, ý tưởng và thực tế chưa gặp nhau. Công việc có thể gặp trì trệ hoặc thiếu sự phối hợp.",
      a: "Tập trung giữ nền tảng, hoàn thiện năng lực và tránh những quyết định quá lớn khi tình thế chưa rõ."
    },
    tailoc: {
      s: "Tài vận của Bĩ thiên về phòng thủ. Tiền bạc nên được giữ chắc thay vì mạo hiểm mở rộng.",
      a: "Hạn chế các quyết định tài chính nóng vội và ưu tiên bảo toàn những gì đang có."
    },
    suckhoe: {
      s: "Bĩ tượng sự không thông, dễ tạo cảm giác nặng nề về tinh thần. Điều cần thiết là khôi phục sự cân bằng từng bước.",
      a: "Nghỉ ngơi và tìm người đáng tin để chia sẻ khi áp lực kéo dài."
    },
    hoctap: {
      s: "Trong học tập, Bĩ cho thấy cảm giác kiến thức rời rạc hoặc học mãi chưa thông. Đây thường là lúc cần quay lại củng cố nền tảng.",
      a: "Đừng cố lao vào phần khó khi phần cơ bản còn hổng. Hãy lấp từng khoảng trống."
    },
    giadao: {
      s: "Gia đạo có thể xuất hiện khoảng cách vì mỗi người giữ một suy nghĩ riêng. Nếu thiếu đối thoại, sự im lặng dễ trở thành hiểu lầm.",
      a: "Nên chủ động nói chuyện nhẹ nhàng, nhưng tránh khơi lại những chuyện cũ khi cảm xúc chưa ổn định."
    }
  },

  13: {
    tinhduyen: {
      s: "Thiên Hỏa Đồng Nhân tượng những người đồng chí hướng gặp nhau. Trong tình cảm, sự đồng điệu về suy nghĩ và giá trị sống quan trọng hơn vẻ ngoài hay cảm xúc nhất thời.",
      a: "Hãy tìm điểm chung để xây dựng mối quan hệ, nhưng vẫn tôn trọng những khác biệt riêng."
    },
    sunghiep: {
      s: "Đồng Nhân chủ về hợp tác và cùng hướng đến một mục tiêu. Công việc thuận khi biết kết nối đúng người.",
      a: "Hãy xây dựng quan hệ bằng năng lực và sự chân thành, không nên chỉ tìm người có lợi cho mình."
    },
    tailoc: {
      s: "Tài vận có thể đến thông qua hợp tác, tập thể hoặc những người cùng chí hướng. Tuy nhiên lợi ích chung cần được phân định rõ.",
      a: "Minh bạch trong tiền bạc và trách nhiệm ngay từ đầu."
    },
    suckhoe: {
      s: "Đồng Nhân nhắc con người không nên sống quá tách biệt. Sự kết nối lành mạnh với gia đình và bạn bè có thể giúp tinh thần ổn định.",
      a: "Giữ những mối quan hệ tích cực và tìm sự hỗ trợ khi cần."
    },
    hoctap: {
      s: "Đồng Nhân rất thuận cho học nhóm, trao đổi kiến thức và cùng nhau tiến bộ. Người khác có thể giúp mình nhìn ra điều mình chưa nhận thấy.",
      a: "Hãy học cùng những người có tinh thần nghiêm túc và biết chia sẻ kiến thức."
    },
    giadao: {
      s: "Gia đạo thuận khi các thành viên cùng nhìn về một hướng. Sự đoàn kết sẽ giúp gia đình vượt qua những việc khó.",
      a: "Đặt lợi ích chung lên trên những bất đồng nhỏ."
    }
  },

  14: {
    tinhduyen: {
      s: "Hỏa Thiên Đại Hữu tượng có được sự phong phú và quý giá. Trong tình cảm, quẻ cho thấy một mối duyên đáng trân trọng, nhưng càng có điều tốt đẹp càng cần biết giữ gìn.",
      a: "Đừng xem sự quan tâm của người khác là điều đương nhiên. Biết trân trọng chính là cách giữ duyên."
    },
    sunghiep: {
      s: "Đại Hữu tượng sở hữu năng lực và nguồn lực lớn. Sự nghiệp có thể mở ra cơ hội đáng kể nếu biết sử dụng đúng khả năng.",
      a: "Có năng lực càng cần khiêm tốn. Đừng để thành công nhất thời khiến mình đánh giá quá cao bản thân."
    },
    tailoc: {
      s: "Đại Hữu là tượng có nhiều, nên tài vận khá sáng. Nhưng của cải càng nhiều càng cần quản lý cẩn trọng.",
      a: "Biết giữ và phân bổ nguồn lực. Có thêm không có nghĩa là nên tiêu thêm."
    },
    suckhoe: {
      s: "Quẻ nhắc rằng khi đời sống thuận lợi, con người dễ quên chăm sóc bản thân. Sự sung túc về tinh thần cũng cần được duy trì bằng nếp sống cân bằng.",
      a: "Đừng để công việc hoặc thành tích chiếm hết thời gian nghỉ ngơi."
    },
    hoctap: {
      s: "Đại Hữu tượng sự phong phú về nguồn lực. Người học có thể tiếp cận nhiều kiến thức, tài liệu hoặc cơ hội phát triển.",
      a: "Đừng học quá dàn trải. Hãy chọn lĩnh vực trọng tâm và đào sâu."
    },
    giadao: {
      s: "Trong gia đạo, Đại Hữu cho thấy giá trị của sự đủ đầy và biết chia sẻ. Gia đình càng có điều kiện càng cần giữ lòng biết ơn.",
      a: "Chia sẻ thành quả với người thân và đừng để vật chất trở thành thước đo tình cảm."
    }
  },

  15: {
    tinhduyen: {
      s: "Địa Sơn Khiêm tượng núi ở trong đất, có thực lực nhưng không phô trương. Trong tình cảm, sự khiêm nhường và chân thành có sức hấp dẫn bền hơn những lời khoe khoang.",
      a: "Đừng cố chứng minh giá trị của mình. Người phù hợp sẽ nhận ra điều quý giá qua cách bạn sống."
    },
    sunghiep: {
      s: "Khiêm là quẻ của người có năng lực nhưng biết giữ mình. Trong sự nghiệp, càng khiêm tốn càng dễ được người khác tin cậy.",
      a: "Làm tốt trước khi nói nhiều. Hãy để kết quả lên tiếng thay cho sự phô trương."
    },
    tailoc: {
      s: "Khiêm không chủ sự giàu nhanh mà chủ sự bền. Tài lộc tốt nhất khi biết vừa đủ và không chạy theo lòng tham.",
      a: "Giữ chi tiêu trong khả năng và tránh khoe khoang tài chính."
    },
    suckhoe: {
      s: "Khiêm nhắc đến sự điều hòa, không thái quá. Một đời sống biết đủ và ít căng thẳng có lợi cho tinh thần.",
      a: "Giữ nhịp sống cân bằng và đừng tự tạo áp lực phải luôn hoàn hảo."
    },
    hoctap: {
      s: "Khiêm rất hợp với người học thật sự cầu tiến: biết mình còn thiếu và không ngại sửa sai. Càng khiêm tốn, càng có nhiều cơ hội học hỏi.",
      a: "Hãy xem mỗi lỗi sai là một bài học thay vì điều đáng xấu hổ."
    },
    giadao: {
      s: "Trong gia đạo, Khiêm khuyên mỗi người biết nhường một bước. Sự khiêm nhường không làm mất vị thế mà giúp giữ hòa khí.",
      a: "Nói ít lời nặng, nhiều lời chân thành; biết nhận lỗi khi mình sai."
    }
  },

  16: {
    tinhduyen: {
      s: "Lôi Địa Dự tượng niềm vui và sự hứng khởi. Trong tình cảm, dễ có những rung động vui vẻ, những cuộc trò chuyện khiến hai người gần nhau hơn.",
      a: "Tận hưởng niềm vui nhưng đừng để cảm xúc nhất thời khiến mình hứa những điều chưa chắc chắn."
    },
    sunghiep: {
      s: "Dự mang khí thế phấn chấn, thích hợp để khởi động một tập thể hoặc dự án. Tuy nhiên hứng khởi cần được chuyển thành hành động thực tế.",
      a: "Đừng chỉ lập kế hoạch trong lúc hào hứng. Hãy biến nó thành từng nhiệm vụ cụ thể."
    },
    tailoc: {
      s: "Tài vận có thể khởi sắc nhờ tinh thần chủ động và sự lạc quan. Nhưng Dự cũng cảnh báo tâm lý vui quá mà chi tiêu quá tay.",
      a: "Có niềm vui thì tốt, nhưng hãy giữ lại một phần nguồn lực cho tương lai."
    },
    suckhoe: {
      s: "Dự tượng tinh thần phấn chấn. Tâm trạng tích cực có thể giúp cuộc sống nhẹ nhàng hơn, nhưng vẫn cần giữ nếp sống điều độ.",
      a: "Duy trì những hoạt động lành mạnh giúp tinh thần vui vẻ và ổn định."
    },
    hoctap: {
      s: "Trong học tập, Dự giúp khơi lại hứng thú. Đây là lúc thích hợp để tìm phương pháp mới khiến việc học trở nên sinh động hơn.",
      a: "Biến hứng thú thành thói quen. Học đều quan trọng hơn học thật nhiều trong một ngày."
    },
    giadao: {
      s: "Dự đem lại không khí vui vẻ cho gia đình. Những buổi trò chuyện và hoạt động chung có thể giúp mọi người gần nhau hơn.",
      a: "Hãy chủ động tạo những khoảnh khắc vui vẻ thay vì chờ người khác bắt đầu."
    }
  },

  17: {
    tinhduyen: {
      s: "Trạch Lôi Tùy tượng thuận theo hoàn cảnh nhưng không đánh mất nguyên tắc. Trong tình cảm, biết điều chỉnh mình vì người mình thương là điều tốt, nhưng không nên vì tình cảm mà đánh mất chính mình.",
      a: "Biết nhường nhịn nhưng phải giữ những giới hạn lành mạnh."
    },
    sunghiep: {
      s: "Tùy chủ thích ứng. Công việc có thể yêu cầu thay đổi kế hoạch hoặc học cách làm việc theo hoàn cảnh mới.",
      a: "Linh hoạt nhưng đừng thiếu nguyên tắc. Thay đổi phương pháp, không nhất thiết phải thay đổi mục tiêu."
    },
    tailoc: {
      s: "Tùy cho thấy tài vận chịu ảnh hưởng khá nhiều từ hoàn cảnh. Khả năng thích ứng sẽ giúp giảm thiểu rủi ro.",
      a: "Theo dõi tình hình trước khi quyết định, đừng cố chấp với một phương án đã không còn phù hợp."
    },
    suckhoe: {
      s: "Tùy nhắc đến khả năng thích ứng với hoàn cảnh. Khi lịch sinh hoạt thay đổi, cơ thể cũng cần thời gian điều chỉnh.",
      a: "Giữ những thói quen nền tảng ổn định dù hoàn cảnh có thay đổi."
    },
    hoctap: {
      s: "Trong học tập, Tùy khuyên biết thay đổi phương pháp khi cách cũ không còn hiệu quả. Một người học tốt không nhất thiết học theo một cách duy nhất.",
      a: "Thử nhiều phương pháp và giữ lại cách phù hợp nhất với bản thân."
    },
    giadao: {
      s: "Tùy trong gia đạo đề cao khả năng thích nghi và biết đặt mình vào hoàn cảnh của người thân.",
      a: "Đừng cố bắt mọi người phải giống mình. Hãy học cách hiểu trước khi phán xét."
    }
  },

  18: {
    tinhduyen: {
      s: "Sơn Phong Cổ tượng việc sửa chữa những điều đã hư hỏng từ trước. Trong tình cảm, có thể tồn tại một vấn đề cũ chưa được giải quyết hoàn toàn.",
      a: "Muốn đi tiếp thì cần thành thật nhìn lại nguyên nhân, không nên chỉ che phủ vấn đề bằng những lời hứa mới."
    },
    sunghiep: {
      s: "Cổ chủ về chỉnh sửa và cải tổ. Công việc có thể cần rà soát những điểm yếu tồn tại lâu ngày.",
      a: "Đừng ngại sửa một hệ thống cũ. Cải thiện nền móng thường quan trọng hơn mở thêm việc mới."
    },
    tailoc: {
      s: "Tài vận cần được xem xét lại cách quản lý. Những khoản thất thoát nhỏ kéo dài có thể trở thành vấn đề lớn.",
      a: "Kiểm tra lại chi tiêu và thói quen sử dụng tiền trước khi tìm cách kiếm thêm."
    },
    suckhoe: {
      s: "Cổ tượng vấn đề tồn tại từ trước cần được quan tâm. Quẻ nhắc không nên bỏ qua những dấu hiệu kéo dài.",
      a: "Nếu có triệu chứng thực tế kéo dài hoặc bất thường, hãy trao đổi với người lớn và nhân viên y tế."
    },
    hoctap: {
      s: "Trong học tập, Cổ chỉ ra những lỗ hổng kiến thức cũ đang ảnh hưởng đến phần mới. Muốn tiến xa phải sửa nền tảng.",
      a: "Quay lại phần mình chưa chắc trước khi học tiếp. Đừng xây kiến thức mới trên nền tảng còn thiếu."
    },
    giadao: {
      s: "Cổ trong gia đạo cho thấy có chuyện cũ cần được giải quyết thay vì tiếp tục né tránh. Sự im lặng lâu ngày có thể làm khoảng cách lớn hơn.",
      a: "Nói về vấn đề với thái độ xây dựng, tập trung vào cách giải quyết chứ không chỉ nhắc lại lỗi cũ."
    }
  },
    19: {
    tinhduyen: {
      s: "Địa Trạch Lâm tượng sự đến gần, như mùa xuân đang tiến lại sau những ngày lạnh. Trong tình cảm, khoảng cách có xu hướng được thu hẹp, sự quan tâm trở nên rõ ràng hơn và một mối duyên có thể dần bước vào giai đoạn gần gũi.",
      a: "Hãy chủ động quan tâm nhưng đừng vội đặt tên cho mọi cảm xúc. Duyên lành cần được vun bồi bằng sự chân thành và thời gian."
    },
    sunghiep: {
      s: "Lâm mang tượng tiến gần cơ hội và được người khác nâng đỡ. Trong sự nghiệp, có thể xuất hiện người dẫn đường, cơ hội học hỏi hoặc một công việc mới đang dần đến.",
      a: "Hãy mở lòng đón nhận cơ hội nhưng vẫn giữ sự tỉnh táo. Chuẩn bị năng lực trước khi cơ hội thực sự xuất hiện."
    },
    tailoc: {
      s: "Tài vận của Lâm có chiều hướng tiến triển từng bước. Những nguồn lực mới có thể đến từ công việc, sự hợp tác hoặc sự giúp đỡ của người khác.",
      a: "Khi tài lộc bắt đầu khởi sắc, hãy dùng một phần để củng cố nền tảng thay vì tiêu hết cho những mong muốn nhất thời."
    },
    suckhoe: {
      s: "Lâm tượng sự tiến gần và tăng trưởng, thích hợp với việc từng bước xây dựng một đời sống lành mạnh hơn. Những thay đổi nhỏ nhưng đều đặn có thể đem lại kết quả tốt.",
      a: "Hãy bắt đầu từ những điều đơn giản như ngủ đủ, vận động phù hợp và giữ tinh thần ổn định."
    },
    hoctap: {
      s: "Trong học tập, Lâm tượng sự tiến bộ đang đến gần. Những kiến thức từng khó hiểu có thể bắt đầu sáng rõ khi người học kiên trì tiếp cận.",
      a: "Hãy duy trì nhịp học đều đặn. Đừng bỏ cuộc ngay trước thời điểm kiến thức bắt đầu kết nối với nhau."
    },
    giadao: {
      s: "Lâm mang ý nghĩa đến gần nên trong gia đạo dễ có sự xích lại giữa các thành viên. Những người từng xa cách có cơ hội hiểu nhau hơn.",
      a: "Hãy chủ động hỏi han và dành thời gian cho người thân. Đôi khi một cuộc trò chuyện đơn giản có thể kéo gần cả một khoảng cách."
    }
  },

  20: {
    tinhduyen: {
      s: "Phong Địa Quán tượng sự quan sát từ xa, nhìn cảnh mà xét lòng. Trong tình cảm, đây là lúc nên quan sát cách đối phương đối xử thay vì chỉ nghe lời nói. Duyên tình cần được nhìn bằng sự tỉnh táo.",
      a: "Đừng vội kết luận khi chưa hiểu đủ. Hãy nhìn vào hành động, sự nhất quán và cách người ấy đối xử với những người xung quanh."
    },
    sunghiep: {
      s: "Quán chủ về quan sát và suy xét. Trong sự nghiệp, trước khi hành động lớn nên nhìn toàn cục, đánh giá hoàn cảnh và nhận diện những yếu tố mình chưa thấy.",
      a: "Đừng quyết định chỉ vì một dấu hiệu trước mắt. Hãy nhìn rộng hơn và chuẩn bị nhiều phương án."
    },
    tailoc: {
      s: "Quẻ Quán thiên về quan sát tài vận hơn là hành động vội vàng. Tiền bạc cần được nhìn tổng thể: thu nhập, chi tiêu, khả năng tích lũy và rủi ro.",
      a: "Hãy ghi chép và kiểm soát dòng tiền. Hiểu rõ tình hình hiện tại rồi mới tính bước tiếp theo."
    },
    suckhoe: {
      s: "Quán nhắc đến sự quan sát bản thân. Những thay đổi trong sinh hoạt và trạng thái cơ thể cần được chú ý thay vì bỏ qua.",
      a: "Theo dõi sức khỏe một cách bình tĩnh. Nếu có vấn đề kéo dài hoặc bất thường, hãy tìm sự hỗ trợ chuyên môn."
    },
    hoctap: {
      s: "Quán rất hợp với tư duy quan sát. Người học không chỉ cần nhớ kiến thức mà còn phải nhìn ra mối liên hệ giữa các vấn đề.",
      a: "Sau mỗi bài học hãy tự hỏi: điều này liên quan gì đến những gì mình đã biết? Tư duy kết nối sẽ giúp hiểu sâu hơn."
    },
    giadao: {
      s: "Trong gia đạo, Quán khuyên mỗi người nên nhìn hoàn cảnh của nhau trước khi phán xét. Có những hành động tưởng như lạnh nhạt nhưng phía sau lại là một nỗi lo khác.",
      a: "Hãy quan sát bằng sự cảm thông. Hiểu nguyên nhân trước khi đưa ra kết luận."
    }
  },

  21: {
    tinhduyen: {
      s: "Hỏa Lôi Phệ Hạp tượng việc cắn xuyên qua vật cản để thông đường. Trong tình cảm, một vấn đề đang tồn tại cần được nói thẳng và giải quyết thay vì tiếp tục né tránh.",
      a: "Nếu có điều khiến bạn buồn hoặc không thoải mái, hãy nói bằng thái độ bình tĩnh. Thành thật đúng cách tốt hơn im lặng kéo dài."
    },
    sunghiep: {
      s: "Phệ Hạp chủ về xử lý trở ngại bằng quyết đoán. Trong công việc, một vấn đề tồn đọng cần được giải quyết dứt điểm thì toàn bộ tiến trình mới có thể thông suốt.",
      a: "Xác định đúng nguyên nhân rồi xử lý từng nút thắt. Đừng chỉ giải quyết phần ngọn."
    },
    tailoc: {
      s: "Tài vận có thể bị cản bởi những khoản chi hoặc vấn đề chưa được giải quyết. Muốn tiền bạc thông hơn cần cắt bỏ những điểm thất thoát.",
      a: "Rà soát những khoản chi không cần thiết và tránh để nợ nần hoặc cam kết tài chính kéo dài."
    },
    suckhoe: {
      s: "Phệ Hạp mang ý nghĩa xử lý vật cản. Về đời sống, quẻ nhắc không nên bỏ qua những vấn đề đang gây ảnh hưởng đến sự cân bằng.",
      a: "Nếu có dấu hiệu sức khỏe đáng lo, hãy nói với người lớn và tìm tư vấn y tế phù hợp."
    },
    hoctap: {
      s: "Trong học tập, Phệ Hạp tượng việc tháo gỡ một điểm khó đang cản cả hệ thống kiến thức. Một bài toán khó đôi khi chỉ cần tìm đúng nút thắt.",
      a: "Đừng bỏ qua phần mình không hiểu. Hãy tìm chính xác bước nào khiến mình mắc lại rồi giải quyết nó."
    },
    giadao: {
      s: "Trong gia đình, một vấn đề tồn đọng có thể cần được nói ra để giải quyết. Né tránh chỉ khiến khoảng cách ngày càng lớn.",
      a: "Nói về vấn đề chứ không công kích con người. Mục tiêu là hóa giải, không phải tìm người có lỗi."
    }
  },

  22: {
    tinhduyen: {
      s: "Sơn Hỏa Bí tượng vẻ đẹp được tô điểm, chủ về duyên dáng và sự hài hòa. Trong tình cảm, sức hút có thể đến từ cách cư xử tinh tế hơn là những điều phô trương.",
      a: "Đừng để vẻ ngoài che khuất bản chất. Một mối quan hệ đẹp cần cả hình thức lẫn sự chân thành bên trong."
    },
    sunghiep: {
      s: "Bí tượng việc làm cho cái tốt vốn có trở nên sáng rõ hơn. Trong sự nghiệp, cách trình bày, giao tiếp và xây dựng hình ảnh có thể giúp năng lực được nhìn nhận đúng.",
      a: "Hãy chăm chút cách thể hiện nhưng đừng dùng hình thức thay cho thực lực."
    },
    tailoc: {
      s: "Tài vận của Bí có liên quan đến giá trị được thể hiện ra bên ngoài. Tuy nhiên, vẻ hào nhoáng không đồng nghĩa với sự giàu có thực sự.",
      a: "Đừng tiêu tiền chỉ để gây ấn tượng. Giá trị bền vững nằm ở khả năng quản lý và tích lũy."
    },
    suckhoe: {
      s: "Bí nhắc đến sự hài hòa giữa bên ngoài và bên trong. Một vẻ ngoài khỏe khoắn cần đi cùng đời sống cân bằng thực sự.",
      a: "Chăm sóc bản thân vì sức khỏe và sự thoải mái, không phải chỉ vì hình thức."
    },
    hoctap: {
      s: "Trong học tập, Bí nhắc người học biết trình bày kiến thức sao cho rõ ràng, đẹp mắt và có hệ thống. Cách diễn đạt tốt giúp tri thức được truyền tải hiệu quả hơn.",
      a: "Sau khi hiểu bài, hãy luyện cách trình bày lại bằng ngôn ngữ của chính mình."
    },
    giadao: {
      s: "Bí trong gia đạo chủ sự hòa nhã và biết giữ thể diện cho nhau. Nhiều mâu thuẫn có thể được hóa giải bằng một lời nói mềm.",
      a: "Giữ sự tế nhị khi góp ý người thân, nhất là trước mặt người khác."
    }
  },

  23: {
    tinhduyen: {
      s: "Sơn Địa Bác tượng sự bong tróc từng lớp, những gì không còn vững sẽ dần rời khỏi nền móng. Trong tình cảm, một mối quan hệ thiếu nền tảng có thể bộc lộ những điểm yếu vốn đã tồn tại.",
      a: "Đừng cố níu giữ một điều chỉ còn tồn tại bằng thói quen. Hãy nhìn thẳng vào bản chất của mối quan hệ."
    },
    sunghiep: {
      s: "Bác tượng sự suy giảm của nền tảng cũ. Trong công việc, có thể cần loại bỏ những phương pháp không còn phù hợp trước khi xây dựng lại.",
      a: "Đừng sợ sửa chữa. Có những thứ cần được bỏ đi để có chỗ cho một nền móng tốt hơn."
    },
    tailoc: {
      s: "Tài vận của Bác thiên về bảo toàn. Những khoản chi nhỏ nhưng kéo dài hoặc một nền tài chính thiếu chắc chắn cần được xem xét.",
      a: "Hạn chế mua sắm không cần thiết và ưu tiên giữ nguồn lực hiện có."
    },
    suckhoe: {
      s: "Bác nhắc đến việc không nên xem nhẹ những dấu hiệu nhỏ kéo dài. Một vấn đề nếu bị bỏ qua có thể ảnh hưởng đến sự cân bằng chung.",
      a: "Chú ý những thay đổi bất thường của cơ thể và tìm sự tư vấn phù hợp khi cần."
    },
    hoctap: {
      s: "Trong học tập, Bác thường chỉ ra những phần kiến thức nền đang bị thiếu hoặc quên. Nếu không củng cố, phần mới sẽ ngày càng khó.",
      a: "Quay lại kiến thức cơ bản và sửa từng lỗ hổng. Đừng cố học phần nâng cao khi nền chưa chắc."
    },
    giadao: {
      s: "Bác trong gia đạo có thể cho thấy sự rạn nứt âm thầm hoặc cảm giác xa cách. Điều cần thiết là nhận ra vấn đề trước khi nó trở nên quá lớn.",
      a: "Quan tâm đến những dấu hiệu nhỏ của sự xa cách và chủ động trò chuyện với người thân."
    }
  },

  24: {
    tinhduyen: {
      s: "Địa Lôi Phục tượng sự trở về, như ánh dương quay lại sau thời gian chìm khuất. Trong tình cảm, một mối duyên có thể được hàn gắn hoặc một cảm xúc tưởng đã nguôi lại xuất hiện.",
      a: "Nếu có cơ hội làm lại, hãy bắt đầu bằng sự chân thành chứ đừng lặp lại những nguyên nhân từng khiến mọi chuyện dang dở."
    },
    sunghiep: {
      s: "Phục chủ sự quay về đúng đường. Công việc có thể trở lại quỹ đạo sau một thời gian chững lại, hoặc một hướng đi cũ được nhìn nhận bằng con mắt mới.",
      a: "Hãy xem lại những điều từng làm tốt. Đôi khi con đường phù hợp đã ở ngay phía sau mình."
    },
    tailoc: {
      s: "Tài vận của Phục thiên về hồi phục từng bước. Những nguồn lực tưởng đã mất có thể dần được củng cố.",
      a: "Ưu tiên khôi phục nền tảng tài chính trước khi nghĩ đến việc mở rộng."
    },
    suckhoe: {
      s: "Phục tượng sự hồi phục và trở lại trạng thái cân bằng. Quẻ nhắc rằng sự ổn định thường được xây dựng từ những thói quen đơn giản.",
      a: "Kiên trì với những thói quen tốt và cho bản thân đủ thời gian để phục hồi."
    },
    hoctap: {
      s: "Trong học tập, Phục là quẻ rất hợp với việc ôn lại. Những kiến thức tưởng quên có thể trở lại nhanh hơn nếu được hệ thống hóa.",
      a: "Đừng ngại học lại từ đầu một phần chưa chắc. Ôn tập đúng cách không phải bước lùi mà là củng cố nền móng."
    },
    giadao: {
      s: "Phục mang ý nghĩa trở về nên gia đạo có cơ hội hàn gắn những khoảng cách. Người xa có thể tìm lại sự gần gũi.",
      a: "Nếu từng có hiểu lầm, hãy mở lời trước bằng sự chân thành và không nhắc lại lỗi cũ để trách móc."
    }
  },

  25: {
    tinhduyen: {
      s: "Thiên Lôi Vô Vọng tượng sự chân thành, không toan tính. Trong tình cảm, duyên tốt thường đến khi con người sống đúng với lòng mình thay vì cố tạo ra một hình ảnh để được yêu thích.",
      a: "Hãy thành thật với cảm xúc nhưng cũng tôn trọng cảm xúc của người khác. Đừng dùng mưu tính để giữ một mối quan hệ."
    },
    sunghiep: {
      s: "Vô Vọng khuyên hành động ngay chính, không tính toán quanh co. Trong sự nghiệp, uy tín và sự minh bạch có giá trị lâu dài hơn những đường tắt.",
      a: "Làm đúng việc, đúng cách và đừng vì lợi ích trước mắt mà đánh đổi danh dự."
    },
    tailoc: {
      s: "Tài lộc của Vô Vọng không nên đến từ sự tham cầu quá mức. Những lợi ích bất ngờ nhưng thiếu căn cứ cần được xem xét kỹ.",
      a: "Không chạy theo lời hứa lợi nhuận dễ dàng. Giữ sự tỉnh táo trước mọi cơ hội tài chính."
    },
    suckhoe: {
      s: "Vô Vọng nhắc đến sự tự nhiên và không cưỡng ép. Đời sống lành mạnh cần sự cân bằng thay vì những biện pháp cực đoan.",
      a: "Giữ sinh hoạt bình thường, điều độ và tìm sự hỗ trợ chuyên môn khi có vấn đề thực tế."
    },
    hoctap: {
      s: "Trong học tập, Vô Vọng đề cao sự trung thực với chính mình. Biết phần nào chưa hiểu sẽ giúp người học tiến bộ nhanh hơn việc cố tỏ ra đã biết.",
      a: "Đừng ngại thừa nhận mình chưa hiểu. Câu hỏi đúng đôi khi có giá trị hơn một đáp án thuộc lòng."
    },
    giadao: {
      s: "Vô Vọng trong gia đạo khuyên mọi người giữ sự chân thành, tránh đoán ý hoặc tính toán với nhau. Gia đình bền khi lời nói và hành động thống nhất.",
      a: "Nói điều mình thật sự nghĩ bằng thái độ ôn hòa, thay vì để người thân phải đoán lòng mình."
    }
  },

  26: {
    tinhduyen: {
      s: "Sơn Thiên Đại Súc tượng sức mạnh được thu giữ và nuôi dưỡng. Trong tình cảm, có thể có cảm xúc sâu nhưng chưa nên bộc lộ hoặc quyết định quá nhanh; cần thời gian để tình duyên trưởng thành.",
      a: "Hãy để cảm xúc có thời gian được kiểm chứng. Tình cảm càng sâu càng cần sự điềm tĩnh."
    },
    sunghiep: {
      s: "Đại Súc chủ tích lũy năng lực lớn để chờ thời phát huy. Đây là quẻ tốt cho việc học hỏi, rèn luyện và chuẩn bị cho một bước tiến đáng kể.",
      a: "Đừng nóng lòng chứng minh mình ngay. Hãy tích lũy đến khi năng lực đủ mạnh để tự lên tiếng."
    },
    tailoc: {
      s: "Tài vận của Đại Súc thiên về tích lũy và quản lý nguồn lực. Có khả năng xây dựng nền tài chính tốt nếu biết kiên nhẫn.",
      a: "Tập trung tích lũy dài hạn, tránh tiêu dùng theo cảm xúc."
    },
    suckhoe: {
      s: "Đại Súc tượng sức mạnh được dưỡng bên trong. Quẻ nhắc đến việc xây dựng thể lực và tinh thần từng bước thay vì tìm kết quả tức thời.",
      a: "Duy trì vận động phù hợp, nghỉ ngơi đủ và tránh ép bản thân vượt quá khả năng."
    },
    hoctap: {
      s: "Đại Súc là tượng của kho tri thức được tích lũy. Rất thích hợp với giai đoạn học sâu, đọc rộng và xây nền kiến thức lâu dài.",
      a: "Đừng chỉ học để vượt qua một bài kiểm tra. Hãy tích lũy kiến thức có thể dùng về sau."
    },
    giadao: {
      s: "Trong gia đạo, Đại Súc tượng sự vững vàng và khả năng giữ gìn những giá trị tốt đẹp. Gia đình cần một nền tảng đủ chắc để cùng nhau vượt qua biến động.",
      a: "Giữ những nguyên tắc tốt của gia đình nhưng vẫn nên lắng nghe sự thay đổi của từng thành viên."
    }
  },

  27: {
    tinhduyen: {
      s: "Sơn Lôi Di tượng cái miệng và sự nuôi dưỡng. Trong tình cảm, lời nói có sức ảnh hưởng rất lớn; một câu dịu dàng có thể nuôi dưỡng duyên, một lời vô tâm cũng có thể làm nó tổn thương.",
      a: "Hãy chú ý cách mình nói với người mình thương. Đừng chỉ quan tâm mình muốn nói gì, hãy nghĩ người kia sẽ cảm nhận thế nào."
    },
    sunghiep: {
      s: "Di chủ về nuôi dưỡng. Trong sự nghiệp, điều quan trọng là xem mình đang nuôi dưỡng kỹ năng, uy tín và quan hệ nghề nghiệp như thế nào.",
      a: "Đầu tư vào năng lực thật. Những gì được nuôi dưỡng đều đặn sẽ trở thành vốn quý."
    },
    tailoc: {
      s: "Di liên quan đến việc ăn, dùng và nuôi dưỡng nên tài vận cần chú ý dòng tiền ra. Cách sử dụng tiền phản ánh khả năng quản lý nguồn lực.",
      a: "Phân biệt điều cần thiết với điều chỉ muốn có. Biết giữ tiền cũng là một năng lực."
    },
    suckhoe: {
      s: "Di đặc biệt nhắc đến việc nuôi dưỡng thân tâm. Chất lượng đời sống phụ thuộc nhiều vào những gì con người đưa vào cơ thể và tâm trí.",
      a: "Ăn uống điều độ, nghỉ ngơi phù hợp và chọn những nội dung lành mạnh để tiếp nhận."
    },
    hoctap: {
      s: "Trong học tập, Di tượng việc nuôi dưỡng trí tuệ. Những gì người học đọc, nghe và suy nghĩ mỗi ngày dần hình thành năng lực tư duy.",
      a: "Hãy chọn nguồn kiến thức chất lượng và duy trì thói quen học đều thay vì tiếp nhận thông tin quá tùy tiện."
    },
    giadao: {
      s: "Trong gia đạo, Di nhắc về cách mọi người nuôi dưỡng nhau bằng lời nói và hành động. Một gia đình tốt không chỉ cung cấp vật chất mà còn nuôi dưỡng tinh thần.",
      a: "Hãy nói lời khích lệ nhiều hơn trách móc. Sự ấm áp trong gia đình được tạo nên từ những điều rất nhỏ."
    }
  },

  28: {
    tinhduyen: {
      s: "Trạch Phong Đại Quá tượng cây cong dưới sức nặng, báo hiệu một mối quan hệ đang chịu áp lực lớn. Tình cảm có thể sâu nhưng hoàn cảnh hoặc kỳ vọng đang vượt quá sức chịu đựng.",
      a: "Đừng cố gánh một mối quan hệ một mình. Hãy chia sẻ áp lực và xác định điều gì thực sự cần thiết."
    },
    sunghiep: {
      s: "Đại Quá tượng gánh nặng vượt mức bình thường. Trong sự nghiệp, trách nhiệm có thể quá lớn hoặc một kế hoạch đang đòi hỏi nguồn lực vượt quá khả năng.",
      a: "Biết phân chia công việc và xin hỗ trợ khi cần. Cố gắng không đồng nghĩa với ôm tất cả."
    },
    tailoc: {
      s: "Tài vận của Đại Quá cần thận trọng vì dễ có khoản chi vượt dự tính. Mở rộng quá nhanh có thể tạo áp lực lâu dài.",
      a: "Ưu tiên bảo toàn tài chính và tránh những cam kết vượt quá khả năng hiện tại."
    },
    suckhoe: {
      s: "Đại Quá mang tượng gánh nặng. Quẻ nhắc con người cần nhận ra giới hạn của bản thân thay vì luôn cố chịu đựng.",
      a: "Nếu cảm thấy quá tải, hãy nghỉ ngơi và tìm sự hỗ trợ từ người đáng tin cậy."
    },
    hoctap: {
      s: "Trong học tập, Đại Quá có thể tượng lượng bài vở hoặc áp lực vượt quá khả năng xử lý trong một thời điểm.",
      a: "Chia nhỏ khối lượng học tập, ưu tiên việc quan trọng và đừng cố hoàn thành tất cả cùng lúc."
    },
    giadao: {
      s: "Đại Quá trong gia đạo cho thấy có người đang gánh quá nhiều trách nhiệm. Nếu không chia sẻ, sự mệt mỏi dễ biến thành bất hòa.",
      a: "Hãy phân chia trách nhiệm công bằng và hỏi han người đang âm thầm chịu áp lực."
    }
  },

  29: {
    tinhduyen: {
      s: "Khảm Vi Thủy tượng nước sâu, nhiều lần hiểm trở. Trong tình cảm, có thể xuất hiện cảm giác bất an hoặc những hoàn cảnh khiến lòng người khó yên.",
      a: "Đừng đưa ra quyết định lớn chỉ vì sợ hãi. Hãy bình tĩnh xác định điều mình thật sự cần và điều gì nằm trong khả năng của mình."
    },
    sunghiep: {
      s: "Khảm là quẻ của hiểm trở lặp lại. Công việc có thể gặp nhiều thử thách nối tiếp, đòi hỏi sự bình tĩnh và khả năng ứng biến.",
      a: "Không cần giải quyết tất cả cùng lúc. Xử lý từng khó khăn một và giữ nguyên tắc an toàn."
    },
    tailoc: {
      s: "Khảm nhắc đến rủi ro tài chính và những khoản tiền khó kiểm soát. Đây không phải lúc thích hợp cho những quyết định thiếu thông tin.",
      a: "Ưu tiên bảo toàn tiền bạc, tránh vay mượn hoặc mạo hiểm vượt quá khả năng."
    },
    suckhoe: {
      s: "Khảm tượng nước sâu và hiểm trở, thường nhắc đến trạng thái tinh thần dễ lo lắng. Điều quan trọng là không để nỗi sợ dẫn dắt mọi quyết định.",
      a: "Giữ sinh hoạt ổn định và tìm người lớn hoặc chuyên gia hỗ trợ nếu cảm giác lo lắng kéo dài."
    },
    hoctap: {
      s: "Trong học tập, Khảm tượng những bài khó liên tiếp. Tuy nhiên nước chảy qua chỗ hiểm vẫn tìm được đường; người học kiên trì sẽ dần vượt qua.",
      a: "Đừng bỏ cuộc khi gặp một chuỗi bài khó. Chia nhỏ vấn đề và giải từng bước."
    },
    giadao: {
      s: "Khảm trong gia đạo có thể cho thấy một thời kỳ nhiều lo lắng hoặc bất an. Gia đình cần trở thành nơi mọi người có thể tìm thấy sự bình tĩnh.",
      a: "Đừng giấu mọi khó khăn một mình. Hãy chia sẻ với người thân đáng tin để cùng tìm cách giải quyết."
    }
  },

  30: {
    tinhduyen: {
      s: "Ly Vi Hỏa tượng ánh sáng, sự rõ ràng và khả năng soi chiếu. Trong tình cảm, những điều mập mờ có xu hướng được nhìn rõ hơn; cảm xúc chân thật cũng dễ được bộc lộ.",
      a: "Hãy thành thật với cảm xúc nhưng đừng để cảm xúc nhất thời thiêu đốt sự tỉnh táo."
    },
    sunghiep: {
      s: "Ly chủ văn minh, sáng rõ và khả năng nhìn thấy vấn đề. Trong sự nghiệp, năng lực trình bày, sáng tạo và tư duy rõ ràng có thể trở thành điểm mạnh.",
      a: "Hãy để năng lực được nhìn thấy qua sản phẩm cụ thể. Ánh sáng tốt nhất là ánh sáng đến từ thực lực."
    },
    tailoc: {
      s: "Ly mang tính sáng rõ nên tài vận thuận hơn khi mọi khoản thu chi được minh bạch. Những gì không rõ ràng dễ trở thành nguồn rủi ro.",
      a: "Ghi chép tài chính rõ ràng và đừng quyết định dựa trên lời hứa mơ hồ."
    },
    suckhoe: {
      s: "Ly tượng ánh sáng nên nhắc đến sự tỉnh thức và nhận biết. Biết lắng nghe cơ thể sẽ giúp phát hiện những thay đổi cần quan tâm.",
      a: "Giữ thói quen sinh hoạt lành mạnh và tìm tư vấn chuyên môn nếu có dấu hiệu bất thường."
    },
    hoctap: {
      s: "Ly là ánh sáng của tri thức, rất hợp với việc học, nghiên cứu và làm sáng tỏ vấn đề. Những điều trước đây mơ hồ có thể dần trở nên rõ ràng.",
      a: "Hãy học bằng cách giải thích lại cho chính mình. Khi có thể nói rõ một vấn đề bằng lời của mình, đó là lúc kiến thức thực sự được hiểu."
    },
    giadao: {
      s: "Ly trong gia đạo khuyên sự rõ ràng và chân thành. Những điều được nói ra đúng lúc có thể giúp gia đình tránh nhiều hiểu lầm.",
      a: "Đừng để những chuyện quan trọng nằm trong sự đoán ý. Nói rõ nhưng nói bằng sự ôn hòa."
    }
  },  43: {
    tinhduyen: {
      s: "Trạch Thiên Quải tượng quyết đoán, như dòng nước dâng đến lúc phải phá vỡ bờ ngăn. Trong tình cảm, một vấn đề đã tích tụ đủ lâu có thể cần được nói rõ để mối quan hệ không tiếp tục mập mờ.",
      a: "Hãy thành thật nhưng đừng nóng nảy. Nói điều cần nói để tìm hướng giải quyết, không phải để làm tổn thương nhau."
    },
    sunghiep: {
      s: "Quải chủ quyết đoán và loại bỏ điều cản trở. Trong sự nghiệp, có thể đã đến lúc chấm dứt một phương án không còn hiệu quả hoặc đưa ra quyết định rõ ràng.",
      a: "Khi đã đủ thông tin, hãy quyết đoán. Nhưng đừng hành động chỉ vì tức giận hoặc áp lực nhất thời."
    },
    tailoc: {
      s: "Tài vận của Quải cần sự dứt khoát trong việc cắt bỏ những khoản thất thoát. Một quyết định đúng lúc có thể giúp bảo toàn nguồn lực.",
      a: "Hãy mạnh dạn loại bỏ những khoản chi không cần thiết, nhưng tránh quyết định tài chính khi đang xúc động."
    },
    suckhoe: {
      s: "Quải nhắc đến những điều cần được xử lý thay vì kéo dài. Một thói quen không tốt nếu được nhận ra sớm sẽ dễ thay đổi hơn.",
      a: "Hãy điều chỉnh từng điều gây ảnh hưởng đến sức khỏe và tìm sự hỗ trợ phù hợp khi cần."
    },
    hoctap: {
      s: "Trong học tập, Quải tượng việc phá bỏ một điểm yếu đang cản trở tiến bộ. Có thể cần thay đổi phương pháp hoặc loại bỏ thói quen học tập kém hiệu quả.",
      a: "Xác định một điểm yếu lớn nhất rồi tập trung sửa nó trước. Đừng cố thay đổi tất cả cùng lúc."
    },
    giadao: {
      s: "Quải trong gia đạo cho thấy một chuyện tồn đọng cần được giải quyết minh bạch. Sự im lặng quá lâu có thể khiến khoảng cách lớn hơn.",
      a: "Nói thẳng nhưng giữ lễ và tình. Đừng biến một cuộc giải quyết vấn đề thành cuộc tranh thắng thua."
    }
  },

  44: {
    tinhduyen: {
      s: "Thiên Phong Cấu tượng cuộc gặp gỡ bất ngờ, như cơn gió chợt đến giữa trời rộng. Trong tình cảm, một cuộc gặp hoặc cảm xúc mới có thể xuất hiện nhanh chóng nhưng chưa chắc đã đủ nền tảng để đi xa.",
      a: "Đừng vì một cảm xúc mạnh mà vội trao trọn niềm tin. Hãy quan sát con người và thời gian sẽ trả lời."
    },
    sunghiep: {
      s: "Cấu tượng sự gặp gỡ bất ngờ. Trong sự nghiệp, có thể xuất hiện một cơ hội hoặc một người mang đến ảnh hưởng mới.",
      a: "Đón nhận cơ hội nhưng kiểm chứng kỹ trước khi hợp tác hoặc đưa ra cam kết quan trọng."
    },
    tailoc: {
      s: "Tài vận của Cấu có thể xuất hiện cơ hội nhanh nhưng cũng tiềm ẩn yếu tố khó lường. Những lời mời hấp dẫn cần được xem xét kỹ.",
      a: "Đừng để lợi ích trước mắt khiến mình bỏ qua rủi ro phía sau."
    },
    suckhoe: {
      s: "Cấu nhắc về những ảnh hưởng bất ngờ từ môi trường và thói quen. Sự chủ động phòng ngừa thường tốt hơn xử lý khi vấn đề đã xuất hiện.",
      a: "Giữ nếp sống ổn định và chú ý những thay đổi bất thường trong sinh hoạt."
    },
    hoctap: {
      s: "Trong học tập, một ý tưởng hoặc người thầy mới có thể tạo ra bước ngoặt bất ngờ. Tuy nhiên điều quan trọng vẫn là khả năng chọn lọc.",
      a: "Hãy cởi mở với kiến thức mới nhưng đừng tiếp nhận mọi thông tin mà không kiểm chứng."
    },
    giadao: {
      s: "Cấu trong gia đạo có thể báo hiệu một ảnh hưởng mới bước vào đời sống gia đình. Điều này có thể tốt hoặc không tùy cách mọi người ứng xử.",
      a: "Giữ ranh giới phù hợp và đừng để một yếu tố bên ngoài làm xáo trộn sự hòa thuận trong nhà."
    }
  },

  45: {
    tinhduyen: {
      s: "Trạch Địa Tụy tượng tụ hội, người tìm đến nhau và cùng chia sẻ một nơi. Trong tình cảm, duyên phận có xu hướng được kết nối thông qua cộng đồng, bạn bè hoặc những cuộc gặp gỡ.",
      a: "Hãy trân trọng những cuộc gặp chân thành. Duyên tốt thường lớn lên từ sự đồng điệu chứ không phải cưỡng cầu."
    },
    sunghiep: {
      s: "Tụy chủ tập hợp sức người và nguồn lực. Trong sự nghiệp, hợp tác và làm việc nhóm có thể đem lại kết quả tốt hơn việc đơn độc.",
      a: "Biết kết nối người phù hợp với việc phù hợp. Một tập thể tốt có thể đưa ý tưởng đi xa hơn rất nhiều."
    },
    tailoc: {
      s: "Tụy cho thấy tài lộc có thể đến thông qua tập thể, hợp tác hoặc nhiều nguồn lực cùng hội tụ.",
      a: "Giữ sự minh bạch khi tiền bạc liên quan đến nhiều người và thống nhất nguyên tắc ngay từ đầu."
    },
    suckhoe: {
      s: "Tụy nhắc rằng đời sống tinh thần cũng cần sự kết nối. Một môi trường tích cực có thể giúp con người cảm thấy vững vàng hơn.",
      a: "Đừng tự cô lập khi đang gặp khó khăn. Hãy tìm đến những người khiến mình cảm thấy an toàn và được lắng nghe."
    },
    hoctap: {
      s: "Trong học tập, Tụy rất hợp với học nhóm, trao đổi và cùng nhau giải quyết vấn đề. Mỗi người có thể đóng góp một góc nhìn riêng.",
      a: "Hãy chọn nhóm học nghiêm túc và biến việc trao đổi thành cơ hội hiểu sâu hơn."
    },
    giadao: {
      s: "Tụy trong gia đạo tượng sự sum họp. Những dịp gia đình cùng ngồi lại có thể củng cố tình cảm và giúp mọi người hiểu nhau hơn.",
      a: "Hãy dành thời gian cho những bữa cơm và cuộc trò chuyện chung. Sự sum vầy cần được vun đắp."
    }
  },

  46: {
    tinhduyen: {
      s: "Địa Phong Thăng tượng cây mọc từ đất, từng chút vươn lên trời. Trong tình cảm, duyên phận phát triển chậm nhưng có chiều hướng tốt nếu hai bên cùng vun đắp.",
      a: "Đừng nóng lòng đòi hỏi một kết quả lớn ngay lập tức. Hãy để tình cảm lớn lên qua từng ngày."
    },
    sunghiep: {
      s: "Thăng chủ tiến lên từng bước, rất thuận cho quá trình học hỏi và tích lũy. Thành công đến từ sự kiên trì hơn là bước nhảy bất ngờ.",
      a: "Tập trung vào bước tiếp theo thay vì quá lo lắng về đích cuối cùng."
    },
    tailoc: {
      s: "Tài vận của Thăng có xu hướng tăng dần. Nguồn lực được tích lũy qua thời gian có thể tạo thành nền tảng vững chắc.",
      a: "Hãy kiên trì tiết kiệm và phát triển năng lực tạo thu nhập thay vì tìm lợi nhuận tức thời."
    },
    suckhoe: {
      s: "Thăng tượng sự sinh trưởng, thích hợp với những thay đổi tích cực được thực hiện từng bước.",
      a: "Chọn một thói quen lành mạnh rồi duy trì đều đặn trước khi thêm mục tiêu mới."
    },
    hoctap: {
      s: "Trong học tập, Thăng là hình tượng của tiến bộ chậm mà chắc. Mỗi ngày hiểu thêm một chút sẽ tạo thành bước tiến lớn.",
      a: "Đừng xem thường những tiến bộ nhỏ. Hãy ghi lại quá trình để thấy mình đã đi xa đến đâu."
    },
    giadao: {
      s: "Thăng trong gia đạo cho thấy sự hòa thuận có thể được xây dựng từng bước. Những thay đổi nhỏ trong cách cư xử sẽ tạo ảnh hưởng lâu dài.",
      a: "Hãy bắt đầu từ một lời nói nhẹ nhàng hoặc một hành động quan tâm mỗi ngày."
    }
  },

  47: {
    tinhduyen: {
      s: "Trạch Thủy Khốn tượng bị vây hãm, như dòng nước khó tìm lối thoát. Trong tình cảm, có thể xuất hiện cảm giác cô đơn, không được thấu hiểu hoặc hoàn cảnh khiến đôi bên khó gần nhau.",
      a: "Đừng để một giai đoạn khó khăn khiến bạn nghĩ mọi thứ sẽ mãi như vậy. Hãy giữ sự bình tĩnh và tìm người đáng tin để chia sẻ."
    },
    sunghiep: {
      s: "Khốn tượng hoàn cảnh bị hạn chế, năng lực chưa thể phát huy hết. Trong sự nghiệp, có thể cần kiên nhẫn vượt qua một thời kỳ khó khăn trước khi tình thế thay đổi.",
      a: "Giữ vững điều cốt lõi và đừng để nghịch cảnh làm mình đánh mất phương hướng."
    },
    tailoc: {
      s: "Tài vận của Khốn cần phòng thủ. Nguồn lực có thể hạn chế hoặc phát sinh những khoản khiến kế hoạch bị thu hẹp.",
      a: "Ưu tiên nhu cầu thiết yếu, giữ tiền dự phòng và tránh các quyết định mạo hiểm."
    },
    suckhoe: {
      s: "Khốn nhắc đến trạng thái dễ mệt mỏi khi áp lực kéo dài. Điều quan trọng là nhận ra khi nào mình cần nghỉ và cần sự hỗ trợ.",
      a: "Đừng âm thầm chịu đựng quá lâu. Hãy chia sẻ với người lớn hoặc người đáng tin khi cảm thấy quá tải."
    },
    hoctap: {
      s: "Trong học tập, Khốn tượng cảm giác bị mắc kẹt trước một vấn đề. Nhưng chính lúc này việc tìm một cách tiếp cận mới trở nên quan trọng.",
      a: "Nếu học mãi không vào, hãy tạm dừng, đổi cách học hoặc nhờ người khác giải thích."
    },
    giadao: {
      s: "Khốn trong gia đạo có thể biểu hiện cảm giác mọi người đều đang chịu áp lực riêng. Vì vậy sự cảm thông càng trở nên cần thiết.",
      a: "Đừng chỉ nhìn vào thái độ bên ngoài. Hãy thử hỏi xem người thân đang phải đối mặt với điều gì."
    }
  },

  48: {
    tinhduyen: {
      s: "Thủy Phong Tỉnh tượng chiếc giếng nuôi dưỡng cộng đồng, nước vẫn ở đó dù người đến rồi đi. Trong tình cảm, điều quý giá nằm ở chiều sâu và sự ổn định chứ không phải những cảm xúc nhất thời.",
      a: "Hãy xây dựng một mối quan hệ có nền tảng. Đừng chỉ chăm chút cho cảm xúc hôm nay mà quên ngày mai."
    },
    sunghiep: {
      s: "Tỉnh tượng nguồn lực bền vững được mọi người cùng sử dụng. Trong sự nghiệp, kiến thức và năng lực tích lũy lâu dài chính là 'nguồn nước' quý giá.",
      a: "Hãy đầu tư vào kỹ năng có thể sử dụng trong nhiều hoàn cảnh. Năng lực thật sẽ luôn có giá trị."
    },
    tailoc: {
      s: "Tỉnh chủ nguồn tài nguyên ổn định. Tài lộc tốt nhất đến từ một nền tảng có thể duy trì lâu dài thay vì những khoản lợi bất chợt.",
      a: "Hãy xây dựng nguồn thu và khả năng quản lý tiền theo hướng bền vững."
    },
    suckhoe: {
      s: "Tỉnh tượng nguồn nước nuôi dưỡng, nhắc đến việc duy trì những điều cơ bản cho cơ thể và tinh thần.",
      a: "Đừng xem nhẹ những nhu cầu căn bản như ngủ nghỉ, ăn uống điều độ và vận động phù hợp."
    },
    hoctap: {
      s: "Trong học tập, Tỉnh tượng một nguồn tri thức có thể quay lại phục vụ nhiều lần. Kiến thức nền càng sâu thì càng giúp ích cho những môn học khác.",
      a: "Hãy học đến bản chất thay vì chỉ ghi nhớ đáp án. Kiến thức sâu sẽ trở thành nền móng cho nhiều lĩnh vực."
    },
    giadao: {
      s: "Tỉnh trong gia đạo tượng nguồn nuôi dưỡng chung. Mỗi thành viên đều cần được quan tâm để gia đình giữ được sự ổn định.",
      a: "Hãy cùng nhau giữ những giá trị căn bản của gia đình: tin cậy, trách nhiệm và yêu thương."
    }
  },

  49: {
    tinhduyen: {
      s: "Trạch Hỏa Cách tượng thay đổi và cải cách, như lớp cũ được thay bằng lớp mới. Trong tình cảm, một mối quan hệ có thể bước sang giai đoạn mới sau khi những điều không còn phù hợp được thay đổi.",
      a: "Nếu muốn một mối quan hệ tốt hơn, hãy thay đổi điều cần thay đổi chứ đừng chỉ mong người khác thay đổi."
    },
    sunghiep: {
      s: "Cách chủ cải tổ và đổi mới. Trong sự nghiệp, đây có thể là thời điểm cần thay đổi phương pháp, môi trường hoặc cách nhìn.",
      a: "Đổi mới có mục đích, không đổi chỉ vì chán. Hãy giữ những gì tốt và thay những gì đã lỗi thời."
    },
    tailoc: {
      s: "Tài vận của Cách có thể thay đổi theo một hướng mới. Một cách kiếm tiền hoặc quản lý tiền cũ có thể không còn phù hợp.",
      a: "Trước khi thay đổi lớn, hãy tính toán kỹ và có phương án dự phòng."
    },
    suckhoe: {
      s: "Cách nhắc đến sự đổi mới trong nếp sống. Những thói quen không phù hợp có thể cần được thay thế bằng cách lành mạnh hơn.",
      a: "Thay đổi từ từ và thực tế. Đừng áp dụng những phương pháp cực đoan chỉ vì muốn có kết quả nhanh."
    },
    hoctap: {
      s: "Trong học tập, Cách là lời nhắc hãy đổi phương pháp nếu cách cũ không còn hiệu quả. Một góc nhìn mới có thể mở ra kết quả khác.",
      a: "Thử một cách học mới nhưng hãy đánh giá bằng kết quả thực tế, không chỉ bằng cảm giác."
    },
    giadao: {
      s: "Cách trong gia đạo báo hiệu sự thay đổi trong nếp sống hoặc cách ứng xử. Thay đổi đúng lúc có thể giúp gia đình thích nghi tốt hơn.",
      a: "Đừng thay đổi chỉ để thắng một cuộc tranh luận. Hãy thay đổi vì điều đó thực sự tốt cho cả nhà."
    }
  },

  50: {
    tinhduyen: {
      s: "Hỏa Phong Đỉnh tượng chiếc đỉnh dùng để nấu luyện và tạo thành điều tinh quý. Trong tình cảm, đây là hình tượng của sự trưởng thành, khi một mối quan hệ được vun đắp để trở nên sâu sắc hơn.",
      a: "Hãy cùng nhau trưởng thành thay vì chỉ tìm cảm giác vui vẻ. Tình cảm đẹp cần được nuôi dưỡng bằng sự tử tế."
    },
    sunghiep: {
      s: "Đỉnh tượng biến đổi nguyên liệu thành giá trị mới. Trong sự nghiệp, khả năng học hỏi, sáng tạo và biến kiến thức thành thành quả là điểm mạnh.",
      a: "Đừng chỉ tích lũy kiến thức. Hãy biến điều mình biết thành sản phẩm, kỹ năng hoặc giá trị thực tế."
    },
    tailoc: {
      s: "Tài vận của Đỉnh đến từ việc nâng cao giá trị của nguồn lực hiện có. Cùng một tài nguyên, người biết sử dụng tốt có thể tạo ra kết quả lớn hơn.",
      a: "Tập trung nâng cao năng lực thay vì chỉ tìm cách có thêm tiền ngay lập tức."
    },
    suckhoe: {
      s: "Đỉnh tượng sự nuôi dưỡng và chuyển hóa. Đời sống cân bằng cần biết lựa chọn điều gì nên tiếp nhận và điều gì nên loại bỏ.",
      a: "Quan tâm đến chất lượng sinh hoạt hằng ngày và tránh những thói quen khiến cơ thể quá tải."
    },
    hoctap: {
      s: "Trong học tập, Đỉnh tượng quá trình luyện tri thức thành năng lực. Học hỏi không chỉ để biết mà để biến kiến thức thành khả năng giải quyết vấn đề.",
      a: "Sau mỗi phần kiến thức, hãy thử áp dụng vào bài tập hoặc một vấn đề thực tế."
    },
    giadao: {
      s: "Đỉnh trong gia đạo tượng việc cùng nhau tạo dựng một nền nếp có giá trị. Người lớn truyền kinh nghiệm, người trẻ tiếp nối và đổi mới.",
      a: "Hãy giữ những giá trị tốt của gia đình nhưng vẫn tạo không gian để mỗi thành viên phát triển."
    }
  },

  51: {
    tinhduyen: {
      s: "Chấn Vi Lôi tượng tiếng sấm làm vạn vật kinh động rồi tỉnh thức. Trong tình cảm, một sự kiện bất ngờ có thể khiến đôi bên nhìn lại điều mình thật sự coi trọng.",
      a: "Khi cảm xúc bị xáo động, đừng vội quyết định. Hãy bình tâm rồi mới nói hoặc hành động."
    },
    sunghiep: {
      s: "Chấn tượng biến động mạnh và sự thức tỉnh. Trong sự nghiệp, một thay đổi bất ngờ có thể buộc con người nhanh chóng thích nghi.",
      a: "Giữ bình tĩnh trước biến động. Người thích nghi tốt thường biến bất ngờ thành cơ hội."
    },
    tailoc: {
      s: "Tài vận của Chấn có thể biến động nhanh. Có cơ hội nhưng cũng có nguy cơ nếu hành động theo cảm xúc.",
      a: "Luôn giữ một phần nguồn lực an toàn và đừng quyết định tiền bạc trong lúc quá phấn khích hoặc hoảng loạn."
    },
    suckhoe: {
      s: "Chấn tượng sự giật mình và thức tỉnh, nhắc đến việc chú ý những thay đổi bất ngờ trong đời sống.",
      a: "Giữ sinh hoạt ổn định và nếu có dấu hiệu sức khỏe bất thường, hãy tìm sự tư vấn phù hợp."
    },
    hoctap: {
      s: "Trong học tập, Chấn có thể tượng một khoảnh khắc 'bừng tỉnh' khi người học bất ngờ hiểu ra điều trước đó còn mơ hồ.",
      a: "Khi một ý tưởng mới xuất hiện, hãy ghi lại và phát triển nó. Những khoảnh khắc hiểu sâu rất đáng được lưu giữ."
    },
    giadao: {
      s: "Chấn trong gia đạo có thể báo hiệu một sự kiện khiến mọi người chú ý và cùng nhìn lại điều quan trọng.",
      a: "Khi có biến động, hãy ưu tiên sự an toàn và bình tĩnh của cả gia đình."
    }
  },

  52: {
    tinhduyen: {
      s: "Cấn Vi Sơn tượng dừng lại, núi đứng yên giữa trời đất. Trong tình cảm, đôi khi sự im lặng và khoảng cách đúng lúc giúp con người hiểu rõ cảm xúc của mình.",
      a: "Đừng ép một mối quan hệ phải tiến liên tục. Biết dừng đúng lúc cũng là cách giữ gìn điều quý giá."
    },
    sunghiep: {
      s: "Cấn chủ dừng, ổn định và giữ vị trí. Trong sự nghiệp, đây là lúc thích hợp để củng cố những gì đã có thay vì liên tục mở rộng.",
      a: "Biết khi nào nên tiến và khi nào nên dừng. Sự ổn định cũng là một thành tựu."
    },
    tailoc: {
      s: "Tài vận của Cấn thiên về giữ hơn là tăng nhanh. Bảo toàn nguồn lực có thể quan trọng hơn tìm kiếm lợi nhuận mới.",
      a: "Kiểm soát chi tiêu và tránh chạy theo những cơ hội khiến mình mất sự ổn định."
    },
    suckhoe: {
      s: "Cấn tượng sự tĩnh tại. Một nhịp sống quá bận rộn đôi khi cần được chậm lại để cơ thể và tinh thần lấy lại cân bằng.",
      a: "Dành thời gian nghỉ ngơi, thư giãn và hạn chế để lịch trình quá tải."
    },
    hoctap: {
      s: "Trong học tập, Cấn nhắc người học biết dừng để tiêu hóa kiến thức. Học liên tục mà không ôn lại dễ khiến thông tin trở nên rời rạc.",
      a: "Sau một chặng học, hãy dừng lại tổng kết và tự kiểm tra trước khi tiếp tục."
    },
    giadao: {
      s: "Cấn trong gia đạo chủ sự bình tĩnh và biết dừng tranh luận đúng lúc. Không phải vấn đề nào cũng cần giải quyết ngay trong một lần nói chuyện.",
      a: "Khi không khí căng thẳng, hãy cho mọi người thời gian bình tâm rồi mới tiếp tục."
    }
  },

  53: {
    tinhduyen: {
      s: "Phong Sơn Tiệm tượng cây mọc trên núi, tiến triển từng bước. Trong tình cảm, đây là quẻ của duyên phận chậm mà chắc, càng hiểu nhau lâu càng dễ hình thành nền tảng bền vững.",
      a: "Đừng nóng vội. Hãy để sự tin tưởng được xây từng chút qua thời gian và hành động."
    },
    sunghiep: {
      s: "Tiệm chủ tiến dần từng bước. Trong sự nghiệp, con đường tốt nhất là tích lũy năng lực, kinh nghiệm và uy tín theo thời gian.",
      a: "Đừng so sánh tốc độ của mình với người khác. Điều quan trọng là mỗi bước tiến đều thật."
    },
    tailoc: {
      s: "Tài vận của Tiệm tăng trưởng chậm nhưng có nền tảng. Những khoản tích lũy nhỏ có thể trở thành nguồn lực đáng kể.",
      a: "Kiên trì tiết kiệm và tránh tâm lý muốn giàu nhanh."
    },
    suckhoe: {
      s: "Tiệm tượng sự sinh trưởng tự nhiên. Sức khỏe cũng nên được cải thiện từng bước, không ép buộc cơ thể thay đổi quá nhanh.",
      a: "Duy trì những thói quen vừa sức và đánh giá tiến bộ theo thời gian."
    },
    hoctap: {
      s: "Trong học tập, Tiệm là quẻ của tiến bộ tuần tự. Mỗi kiến thức mới nên được xây trên nền tảng đã hiểu.",
      a: "Học theo trình tự từ cơ bản đến nâng cao. Đừng bỏ qua bước nền vì muốn chạm ngay vào phần khó."
    },
    giadao: {
      s: "Tiệm trong gia đạo tượng sự trưởng thành từng bước của mỗi thành viên. Gia đình tốt lên qua những thay đổi nhỏ nhưng bền.",
      a: "Kiên nhẫn với người thân. Ai cũng cần thời gian để trưởng thành theo cách riêng."
    }
  },

  54: {
    tinhduyen: {
      s: "Lôi Trạch Quy Muội tượng một mối duyên đến trong hoàn cảnh chưa hoàn toàn thuận. Trong tình cảm, cảm xúc có thể mạnh nhưng vị trí hoặc thời điểm chưa thật sự phù hợp.",
      a: "Đừng để cảm xúc khiến mình bỏ qua những điều căn bản như sự tôn trọng, rõ ràng và phù hợp."
    },
    sunghiep: {
      s: "Quy Muội nhắc về việc bước vào một hoàn cảnh mới mà chưa hoàn toàn làm chủ được vị trí của mình. Trong sự nghiệp, cần biết vai trò và giới hạn.",
      a: "Hãy quan sát kỹ trước khi nhận trách nhiệm mới. Biết vị trí của mình giúp tránh nhiều va chạm không đáng có."
    },
    tailoc: {
      s: "Tài vận của Quy Muội không nên dựa vào kỳ vọng quá cao. Những cơ hội chưa rõ vị trí hoặc điều kiện cần được xem xét thận trọng.",
      a: "Đọc kỹ điều khoản, hiểu rõ quyền lợi và nghĩa vụ trước khi đồng ý với bất kỳ cam kết tài chính nào."
    },
    suckhoe: {
      s: "Quy Muội nhắc đến sự thích nghi với hoàn cảnh. Khi lịch sinh hoạt hoặc môi trường thay đổi, cơ thể cũng cần thời gian để thích ứng.",
      a: "Giữ những thói quen căn bản ổn định ngay cả khi hoàn cảnh thay đổi."
    },
    hoctap: {
      s: "Trong học tập, Quy Muội có thể tượng việc bước vào một môi trường hoặc lĩnh vực mới khi nền tảng chưa hoàn chỉnh.",
      a: "Đừng ngại bắt đầu, nhưng hãy bổ sung kiến thức nền song song để không bị hụt về sau."
    },
    giadao: {
      s: "Quy Muội trong gia đạo nhắc mỗi người cần hiểu rõ vai trò của mình và tôn trọng vị trí của người khác.",
      a: "Đừng để kỳ vọng về vai trò của một thành viên trở thành áp lực. Gia đình cần sự hợp tác hơn là khuôn mẫu cứng nhắc."
    }
  },
  55: {
    tinhduyen: {
      s: "Lôi Hỏa Phong tượng thời vận rực rỡ, ánh sáng và khí thế cùng đạt đến cực thịnh. Trong tình cảm, cảm xúc có thể trở nên nồng nhiệt, vui vẻ và đầy sức sống. Tuy nhiên, điều gì quá rực rỡ cũng cần biết giữ gìn để không chóng tàn.",
      a: "Hãy trân trọng những ngày tình cảm đang tốt đẹp, nhưng đừng vì vui mà quên sự chân thành và bình tĩnh."
    },
    sunghiep: {
      s: "Phong chủ sự phong thịnh, tượng thời cơ và thành quả cùng hội tụ. Trong sự nghiệp, đây có thể là giai đoạn dễ được chú ý, có cơ hội thể hiện năng lực và đạt thành quả rõ rệt.",
      a: "Khi đang ở thời kỳ thuận lợi, hãy tận dụng để xây nền tảng lâu dài thay vì chỉ hưởng thành công trước mắt."
    },
    tailoc: {
      s: "Tài vận của Phong có xu hướng dồi dào, nhưng sự thịnh vượng thường không kéo dài mãi nếu thiếu quản lý. Có vào nhiều thì cũng cần biết giữ.",
      a: "Khi tài lộc tăng, hãy ưu tiên tích lũy và quản lý chặt chẽ thay vì tăng chi tiêu theo cảm xúc."
    },
    suckhoe: {
      s: "Phong tượng trạng thái sung mãn và hoạt động mạnh. Khi tinh thần đang hưng phấn, con người dễ quên giới hạn của bản thân.",
      a: "Dù đang tràn đầy năng lượng, vẫn cần giữ nhịp nghỉ ngơi đều đặn và tránh để lịch sinh hoạt quá tải."
    },
    hoctap: {
      s: "Trong học tập, Phong tượng thời kỳ trí lực và động lực cùng phát triển. Đây là lúc thích hợp để chinh phục những mục tiêu lớn hơn.",
      a: "Khi đang có hứng học, hãy biến cảm hứng thành kết quả cụ thể bằng kế hoạch rõ ràng."
    },
    giadao: {
      s: "Phong trong gia đạo tượng niềm vui và sự sum vầy. Gia đình có thể có những thời điểm hưng thịnh, mọi người cùng chia sẻ thành quả.",
      a: "Khi gia đình đang thuận hòa, hãy chủ động vun đắp tình thân thay vì chờ đến lúc xa cách mới nhận ra giá trị."
    }
  },

  56: {
    tinhduyen: {
      s: "Hỏa Sơn Lữ tượng người lữ khách trên đường xa, có duyên gặp gỡ nhưng chưa thật sự an cư. Trong tình cảm, một mối quan hệ có thể đang ở giai đoạn tìm hiểu, khoảng cách hoặc chưa xác định rõ tương lai.",
      a: "Đừng vội ép một mối quan hệ phải có câu trả lời ngay. Hãy để thời gian cho thấy ai thực sự muốn đồng hành."
    },
    sunghiep: {
      s: "Lữ tượng người đi xa, thích nghi với hoàn cảnh mới. Trong sự nghiệp, có thể xuất hiện môi trường, nhiệm vụ hoặc hướng đi mới đòi hỏi khả năng thích ứng.",
      a: "Giữ thái độ khiêm nhường khi bước vào môi trường mới. Quan sát trước, hành động sau."
    },
    tailoc: {
      s: "Tài vận của Lữ thiên về biến động và chưa thật ổn định. Những khoản thu chi có thể thay đổi theo hoàn cảnh.",
      a: "Giữ ngân sách linh hoạt và tránh đặt toàn bộ nguồn lực vào một kế hoạch chưa chắc chắn."
    },
    suckhoe: {
      s: "Lữ nhắc đến sự thay đổi môi trường và nhịp sống. Khi đi xa hoặc lịch trình biến động, cơ thể dễ cần thời gian thích nghi.",
      a: "Duy trì những thói quen cơ bản dù hoàn cảnh thay đổi và chú ý nghỉ ngơi đầy đủ."
    },
    hoctap: {
      s: "Trong học tập, Lữ tượng việc tiếp xúc với môi trường và kiến thức mới. Những trải nghiệm bên ngoài có thể mở rộng tầm nhìn.",
      a: "Hãy chủ động khám phá điều mới nhưng đừng bỏ quên nền tảng kiến thức đang có."
    },
    giadao: {
      s: "Lữ trong gia đạo có thể tượng một thành viên thường xuyên bận rộn, đi xa hoặc ít có thời gian ở nhà. Khoảng cách khiến sự quan tâm càng cần được duy trì.",
      a: "Dù không ở gần nhau, hãy giữ liên lạc và dành thời gian hỏi han người thân."
    }
  },

  57: {
    tinhduyen: {
      s: "Tốn Vi Phong tượng gió len qua muôn vật, mềm mà thấm sâu. Trong tình cảm, sức mạnh không nằm ở lời nói lớn mà ở sự quan tâm nhẹ nhàng, đều đặn và tinh tế.",
      a: "Đừng cố chứng minh tình cảm bằng những điều quá lớn. Một sự quan tâm chân thành lặp lại mỗi ngày có sức nặng hơn."
    },
    sunghiep: {
      s: "Tốn chủ sự thâm nhập và ảnh hưởng dần dần. Trong sự nghiệp, những bước tiến âm thầm có thể tạo ra thay đổi lớn theo thời gian.",
      a: "Kiên trì xây dựng uy tín và kỹ năng. Không phải thành công nào cũng cần xuất hiện thật nhanh."
    },
    tailoc: {
      s: "Tài vận của Tốn thiên về tích lũy nhỏ và đều. Những nguồn lực tưởng như không đáng kể nếu được quản lý tốt có thể trở thành nền tảng.",
      a: "Theo dõi những khoản thu chi nhỏ. Chính những khoản nhỏ lặp lại lâu dài thường tạo ra khác biệt."
    },
    suckhoe: {
      s: "Tốn tượng gió nhẹ lan tỏa, nhắc đến ảnh hưởng của những thói quen tưởng nhỏ nhưng kéo dài. Điều tốt hay xấu đều có thể tích lũy.",
      a: "Hãy thay đổi từng thói quen nhỏ theo hướng tích cực thay vì tìm giải pháp quá cực đoan."
    },
    hoctap: {
      s: "Trong học tập, Tốn tượng sự thấm dần của kiến thức. Việc ôn lại nhiều lần và tiếp xúc thường xuyên giúp hiểu sâu hơn.",
      a: "Hãy học đều đặn thay vì chỉ học dồn. Kiến thức được lặp lại đúng cách sẽ dần trở thành phản xạ."
    },
    giadao: {
      s: "Tốn trong gia đạo nhấn mạnh ảnh hưởng của lời nói và cách cư xử hằng ngày. Một thái độ mềm mại có thể lan tỏa đến cả gia đình.",
      a: "Hãy bắt đầu thay đổi bầu không khí gia đình từ chính cách mình nói chuyện."
    }
  },

  58: {
    tinhduyen: {
      s: "Đoài Vi Trạch tượng niềm vui, sự giao hòa và lời nói cởi mở. Trong tình cảm, đây là quẻ thuận cho sự chia sẻ, tiếng cười và cảm giác thoải mái khi ở cạnh nhau.",
      a: "Hãy nói ra điều tốt đẹp nhiều hơn. Một lời động viên đúng lúc có thể khiến tình cảm thêm bền."
    },
    sunghiep: {
      s: "Đoài chủ giao tiếp và niềm vui. Trong sự nghiệp, khả năng trình bày, thuyết phục và tạo bầu không khí tích cực là lợi thế.",
      a: "Hãy phát triển khả năng giao tiếp nhưng đừng để lời nói vượt quá năng lực thực tế."
    },
    tailoc: {
      s: "Tài vận của Đoài có thể đến qua giao tiếp, hợp tác và những mối quan hệ tốt. Tuy nhiên, niềm vui quá mức cũng dễ kéo theo chi tiêu.",
      a: "Tận hưởng thành quả nhưng vẫn giữ giới hạn trong mua sắm và chi tiêu."
    },
    suckhoe: {
      s: "Đoài tượng niềm vui và sự thư thái. Một tinh thần nhẹ nhàng có thể giúp đời sống trở nên cân bằng hơn.",
      a: "Dành thời gian cho những hoạt động khiến mình vui vẻ nhưng vẫn giữ nhịp sinh hoạt điều độ."
    },
    hoctap: {
      s: "Trong học tập, Đoài cho thấy việc trao đổi và thảo luận có thể giúp kiến thức trở nên sinh động hơn.",
      a: "Hãy thử giải thích bài cho người khác. Khi có thể diễn đạt rõ ràng, bạn thường đã hiểu sâu hơn."
    },
    giadao: {
      s: "Đoài trong gia đạo chủ tiếng cười và sự giao hòa. Không khí vui vẻ có thể giúp những khoảng cách nhỏ dần được xóa bỏ.",
      a: "Hãy tạo thêm những khoảnh khắc gia đình cùng cười và trò chuyện, thay vì chỉ trao đổi khi có vấn đề."
    }
  },

  59: {
    tinhduyen: {
      s: "Phong Thủy Hoán tượng nước bị gió thổi tan, những lớp ngăn cách dần được hóa giải. Trong tình cảm, khoảng cách hoặc hiểu lầm có thể được tháo bỏ nếu hai bên chịu mở lòng.",
      a: "Hãy giải tỏa điều đang mắc kẹt trong lòng bằng một cuộc trò chuyện bình tĩnh và chân thành."
    },
    sunghiep: {
      s: "Hoán chủ phân tán cái cũ để mở ra dòng chảy mới. Trong sự nghiệp, những bế tắc có thể được giải quyết bằng cách thay đổi cấu trúc hoặc phương pháp.",
      a: "Đừng cố giữ một cách làm đã không còn phù hợp. Hãy tìm cách tổ chức lại công việc."
    },
    tailoc: {
      s: "Tài vận của Hoán nhắc đến dòng tiền dễ phân tán. Nếu không có kế hoạch, nguồn lực có thể nhanh chóng bị chia nhỏ.",
      a: "Hãy xác định rõ tiền dành cho mục tiêu nào và hạn chế những khoản chi không có kế hoạch."
    },
    suckhoe: {
      s: "Hoán tượng sự giải tỏa và lưu thông. Khi áp lực tinh thần được giảm bớt, con người thường dễ tìm lại sự cân bằng.",
      a: "Tìm cách giải tỏa căng thẳng lành mạnh và đừng giữ mọi áp lực trong lòng."
    },
    hoctap: {
      s: "Trong học tập, Hoán tượng việc phá bỏ sự rối ren để kiến thức trở nên thông suốt. Một hệ thống học tập mới có thể giúp mọi thứ rõ ràng hơn.",
      a: "Hãy sắp xếp lại tài liệu, chia nhỏ kiến thức và loại bỏ những phần khiến việc học bị quá tải."
    },
    giadao: {
      s: "Hoán trong gia đạo là hình tượng hóa giải khoảng cách. Những người từng ít nói chuyện có thể tìm lại tiếng nói chung.",
      a: "Nếu có hiểu lầm, hãy chủ động mở lời trước bằng thái độ bình tĩnh và không trách móc."
    }
  },

  60: {
    tinhduyen: {
      s: "Thủy Trạch Tiết tượng tiết chế, biết đặt giới hạn để dòng nước không tràn bờ. Trong tình cảm, sự rõ ràng về ranh giới và kỳ vọng giúp mối quan hệ trở nên lành mạnh hơn.",
      a: "Yêu thương cần tự do nhưng cũng cần giới hạn. Hãy tôn trọng không gian riêng của nhau."
    },
    sunghiep: {
      s: "Tiết chủ quy củ và giới hạn. Trong sự nghiệp, kỷ luật và khả năng quản lý thời gian giúp nguồn lực được sử dụng hiệu quả.",
      a: "Đặt ra giới hạn rõ ràng cho thời gian, công việc và trách nhiệm. Kỷ luật giúp năng lực được phát huy."
    },
    tailoc: {
      s: "Tài vận của Tiết thiên về quản lý và tiết chế. Biết giới hạn chi tiêu sẽ giúp nguồn lực được bảo toàn lâu dài.",
      a: "Lập ngân sách và phân biệt rõ điều cần thiết với điều chỉ muốn có."
    },
    suckhoe: {
      s: "Tiết nhắc đến sự điều độ. Cơ thể cần một nhịp sinh hoạt cân bằng chứ không phải những thay đổi cực đoan.",
      a: "Giữ giờ giấc ổn định, nghỉ ngơi phù hợp và tránh những thói quen quá mức."
    },
    hoctap: {
      s: "Trong học tập, Tiết tượng khả năng giới hạn phạm vi để tập trung. Biết học đúng trọng tâm giúp tiết kiệm thời gian mà vẫn đạt hiệu quả.",
      a: "Chia mục tiêu thành từng phần nhỏ và hoàn thành từng phần trước khi mở rộng."
    },
    giadao: {
      s: "Tiết trong gia đạo cho thấy gia đình cần nguyên tắc để giữ hòa thuận. Tuy nhiên quy tắc quá cứng cũng dễ tạo áp lực.",
      a: "Đặt ra nguyên tắc rõ ràng nhưng hãy để mọi người có cơ hội trao đổi và giải thích."
    }
  },

  61: {
    tinhduyen: {
      s: "Phong Trạch Trung Phu tượng lòng thành tín, niềm tin phát xuất từ bên trong. Trong tình cảm, điều quan trọng nhất là sự chân thành và khả năng tin cậy lẫn nhau.",
      a: "Đừng dùng thử lòng để kiểm tra tình cảm. Hãy nói thật điều mình nghĩ và để sự chân thành xây dựng niềm tin."
    },
    sunghiep: {
      s: "Trung Phu chủ thành tín và sự đáng tin. Trong sự nghiệp, uy tín lâu dài có thể quan trọng hơn một thành công nhất thời.",
      a: "Giữ lời hứa và làm việc nhất quán. Uy tín cần rất lâu để xây nhưng có thể mất chỉ vì một hành động thiếu suy nghĩ."
    },
    tailoc: {
      s: "Tài vận của Trung Phu nhấn mạnh sự minh bạch và đáng tin cậy. Những hợp tác bền vững thường dựa trên chữ tín.",
      a: "Rõ ràng trong tiền bạc và giữ đúng cam kết. Đừng để lợi ích ngắn hạn làm mất lòng tin lâu dài."
    },
    suckhoe: {
      s: "Trung Phu nhắc đến sự cân bằng giữa bên trong và bên ngoài. Tinh thần ổn định và đời sống điều độ có thể hỗ trợ trạng thái khỏe mạnh.",
      a: "Hãy quan tâm đến cảm xúc của mình thay vì luôn cố tỏ ra ổn trước người khác."
    },
    hoctap: {
      s: "Trong học tập, Trung Phu tượng sự thành thật với chính mình. Biết mình chưa hiểu ở đâu là bước đầu để tiến bộ.",
      a: "Đừng ngại thừa nhận phần kiến thức mình chưa chắc. Hỏi đúng chỗ sẽ giúp tiến nhanh hơn."
    },
    giadao: {
      s: "Trung Phu trong gia đạo đề cao lòng tin. Một gia đình bền vững cần nơi mỗi người có thể nói thật mà không sợ bị coi thường.",
      a: "Hãy giữ lời và tạo cảm giác an toàn để người thân có thể chia sẻ với nhau."
    }
  },

  62: {
    tinhduyen: {
      s: "Lôi Sơn Tiểu Quá tượng việc nhỏ vượt lên, nhắc con người chú trọng những điều gần gũi thay vì mưu cầu quá lớn. Trong tình cảm, những cử chỉ nhỏ lại có ý nghĩa đặc biệt.",
      a: "Đừng chờ những lời hứa lớn. Hãy nhìn vào cách một người đối xử với bạn qua những điều nhỏ mỗi ngày."
    },
    sunghiep: {
      s: "Tiểu Quá chủ việc nhỏ nhưng làm kỹ. Trong sự nghiệp, đây không phải lúc phô trương tham vọng mà là lúc hoàn thiện từng chi tiết.",
      a: "Làm tốt việc nhỏ trước khi nghĩ đến việc lớn. Sự chính xác hôm nay tạo nên thành công ngày mai."
    },
    tailoc: {
      s: "Tài vận của Tiểu Quá thiên về những khoản nhỏ và ổn định. Không nên kỳ vọng một bước nhảy quá lớn.",
      a: "Quản lý tốt từng khoản nhỏ. Tích lũy bền vững thường bắt đầu từ những điều rất giản dị."
    },
    suckhoe: {
      s: "Tiểu Quá nhắc chú ý đến những dấu hiệu nhỏ trong đời sống. Những vấn đề nhỏ nếu được quan tâm sớm thường dễ xử lý hơn.",
      a: "Lắng nghe cơ thể và điều chỉnh nếp sống từng bước. Nếu có dấu hiệu bất thường kéo dài, hãy tìm tư vấn phù hợp."
    },
    hoctap: {
      s: "Trong học tập, Tiểu Quá khuyên chú trọng từng chi tiết và lỗi nhỏ. Những sai sót tưởng không đáng kể có thể là chìa khóa để tiến bộ.",
      a: "Sau mỗi bài, hãy xem lại lỗi sai. Đừng chỉ quan tâm số điểm mà quên mất điều mình có thể học từ lỗi đó."
    },
    giadao: {
      s: "Tiểu Quá trong gia đạo cho thấy hạnh phúc nhiều khi nằm trong những việc rất nhỏ: một lời hỏi han, một bữa cơm, một sự giúp đỡ.",
      a: "Đừng chờ dịp đặc biệt mới quan tâm người thân. Tình thân được giữ bằng những điều bình dị mỗi ngày."
    }
  },

  63: {
    tinhduyen: {
      s: "Thủy Hỏa Ký Tế tượng việc đã hoàn thành, như thuyền đã qua sông. Trong tình cảm, một mối quan hệ có thể đang ở trạng thái ổn định, nhưng chính lúc tưởng đã yên ổn lại càng cần vun đắp.",
      a: "Đừng nghĩ đạt được sự ổn định là có thể ngừng quan tâm. Điều đã tốt vẫn cần được gìn giữ."
    },
    sunghiep: {
      s: "Ký Tế tượng công việc đã thành, các yếu tố đã vào vị trí. Trong sự nghiệp, đây là thời điểm thuận để hoàn thiện thành quả và chuẩn bị cho chặng tiếp theo.",
      a: "Sau khi hoàn thành một mục tiêu, hãy kiểm tra lại toàn bộ trước khi bắt đầu mục tiêu mới."
    },
    tailoc: {
      s: "Tài vận của Ký Tế có dấu hiệu ổn định và đạt được điều mong muốn. Nhưng sự ổn định có thể đảo chiều nếu chủ quan.",
      a: "Khi tài chính đang thuận, hãy giữ nguyên tắc quản lý thay vì tăng chi tiêu quá nhanh."
    },
    suckhoe: {
      s: "Ký Tế tượng trạng thái tương đối cân bằng. Tuy nhiên, sự cân bằng cần được duy trì chứ không phải mặc nhiên tồn tại mãi.",
      a: "Tiếp tục giữ những thói quen tốt và đừng chủ quan khi cảm thấy mọi thứ đang ổn."
    },
    hoctap: {
      s: "Trong học tập, Ký Tế tượng một giai đoạn đã đạt kết quả rõ ràng. Điều quan trọng tiếp theo là củng cố để kiến thức không bị mai một.",
      a: "Sau khi học xong một phần, hãy ôn lại và thử vận dụng. Hoàn thành chưa phải là kết thúc của việc học."
    },
    giadao: {
      s: "Ký Tế trong gia đạo tượng sự ổn định và trật tự. Mọi người có thể đang ở trạng thái hòa thuận nhưng vẫn cần chủ động vun đắp.",
      a: "Hãy tiếp tục giữ những điều đang làm gia đình tốt đẹp. Đừng đợi mâu thuẫn xuất hiện mới quan tâm."
    }
  },

  64: {
    tinhduyen: {
      s: "Hỏa Thủy Vị Tế tượng việc chưa hoàn thành, như con cáo còn chưa qua hết dòng sông. Trong tình cảm, duyên phận có thể đang ở một chặng chuyển tiếp, chưa nên vội kết luận thành hay bại.",
      a: "Hãy kiên nhẫn với những điều chưa có câu trả lời. Một đoạn đường chưa hoàn thành không có nghĩa là con đường đã kết thúc."
    },
    sunghiep: {
      s: "Vị Tế là quẻ cuối nhưng lại tượng việc chưa xong, nhắc rằng mỗi kết thúc đều mở ra một khởi đầu mới. Trong sự nghiệp, kế hoạch có thể còn dang dở nhưng vẫn còn nhiều khả năng phía trước.",
      a: "Đừng bỏ cuộc chỉ vì chưa thấy kết quả cuối cùng. Hãy hoàn thiện từng phần và chuẩn bị cho bước tiếp theo."
    },
    tailoc: {
      s: "Tài vận của Vị Tế chưa hoàn toàn ổn định. Cơ hội có thể tồn tại nhưng kết quả vẫn phụ thuộc vào cách quản lý và những bước tiếp theo.",
      a: "Đừng vội tiêu trước khoản lợi chưa chắc chắn. Hãy giữ nguồn lực và hoàn thành kế hoạch từng bước."
    },
    suckhoe: {
      s: "Vị Tế tượng trạng thái chưa hoàn toàn cân bằng. Điều quan trọng là nhận ra những phần còn thiếu trong nếp sống và từng bước điều chỉnh.",
      a: "Đừng tìm một giải pháp tức thời. Hãy xây dựng lại nhịp sinh hoạt cân bằng và tìm sự hỗ trợ phù hợp nếu cần."
    },
    hoctap: {
      s: "Trong học tập, Vị Tế tượng kiến thức còn dang dở và những vấn đề chưa được giải quyết hoàn toàn. Đây không phải thất bại mà là lời nhắc tiếp tục tiến bước.",
      a: "Hãy xem phần chưa biết là điểm xuất phát. Chia nhỏ vấn đề và hoàn thiện từng phần thay vì nản lòng vì chưa hiểu hết."
    },
    giadao: {
      s: "Vị Tế trong gia đạo cho thấy một số vấn đề có thể vẫn còn bỏ ngỏ. Gia đình cần thời gian để từng bước tìm lại sự cân bằng.",
      a: "Đừng cố giải quyết mọi chuyện trong một lần. Hãy bắt đầu từ điều nhỏ nhất có thể làm tốt hôm nay."
    }
  }

};
function toneOf(cathung){
  if(cathung.indexOf('Hung')>=0) return 'hung';
  if(cathung.indexOf('Đại Cát')>=0) return 'daicat';
  if(cathung.indexOf('Cát')>=0) return 'cat';
  return 'binh';
}
function badgeClass(tone){ return 'badge-'+tone; }

/* ============================================================
   NAVIGATION
   ============================================================ */
let currentPage='home';
function showPage(p){
  currentPage=p;
  document.querySelectorAll('.page').forEach(el=>el.classList.remove('active'));
  document.getElementById('page-'+p).classList.add('active');
  document.querySelectorAll('nav.pages button').forEach(b=>b.classList.toggle('active', b.dataset.p===p));
  window.scrollTo({top:0, behavior:'smooth'});
  if(p==='iching' && !reelBuilt) buildReel();
}
function goHome(){ showPage('home'); }

/* ============================================================
   ICHING FLOW
   ============================================================ */
let selectedAspect=null;
function buildAspectGrid(){
  const grid=document.getElementById('aspect-grid');
  grid.innerHTML='';
  ASPECTS.forEach(a=>{
    const d=document.createElement('div');
    d.className='aspect-chip';
    d.id='chip-'+a.key;
    d.innerHTML=`<span class="ic">${a.ic}</span><span class="lb">${a.label}</span>`;
    d.onclick=()=>{
      selectedAspect=a.key;
      document.querySelectorAll('.aspect-chip').forEach(c=>c.classList.remove('selected'));
      d.classList.add('selected');
      document.getElementById('btn-to-reel').disabled=false;
    };
    grid.appendChild(d);
  });
}
buildAspectGrid();

function goToReel(){
  document.getElementById('iching-step-aspect').style.display='none';
  document.getElementById('iching-step-reel').style.display='block';
  document.getElementById('iching-step-result').style.display='none';
}

let reelBuilt=false;
function buildReel(){
  reelBuilt=true;
  const track=document.getElementById('reel-track');
  let html='';
  for(let lap=0;lap<3;lap++){
    HEXAGRAMS.forEach(h=>{
      html+=`<div class="card"><div class="trig">${h.ngoai.s}</div><div class="trig small">${h.noi.s}</div><div class="no">QUẺ ${String(h.id).padStart(2,'0')}</div></div>`;
    });
  }
  track.innerHTML=html;
}

let drawing=false;
function drawHexagram(){
  if(drawing) return;
  drawing=true;
  const btn=document.getElementById('btn-draw');
  btn.disabled=true;
  const track=document.getElementById('reel-track');
  track.classList.remove('idle');

  const finalIndex=Math.floor(Math.random()*HEXAGRAMS.length);
  const chosen=HEXAGRAMS[finalIndex];
  const pitch=110; // card width 96 + gap 14
  const laps=6;
  const extraCards=[];
  for(let lap=0; lap<laps; lap++){
    HEXAGRAMS.forEach(h=>{
      extraCards.push(`<div class="card"><div class="trig">${h.ngoai.s}</div><div class="trig small">${h.noi.s}</div><div class="no">QUẺ ${String(h.id).padStart(2,'0')}</div></div>`);
    });
  }
  track.innerHTML=extraCards.join('');
  track.style.transition='none';
  track.style.transform='translateX(0px)';
  void track.offsetWidth;

  const stopIndex=(laps-1)*HEXAGRAMS.length + finalIndex;
  const stageWidth=track.parentElement.clientWidth;
  const targetX = -(stopIndex*pitch) + (stageWidth/2) - (pitch/2) - 50 /* padding-left 50% offset compensation */;
  track.style.transition='transform 4.2s cubic-bezier(.1,.85,.15,1)';
  requestAnimationFrame(()=>{ track.style.transform=`translateX(${targetX}px)`; });

  setTimeout(()=>{ showIchingResult(chosen); drawing=false; btn.disabled=false; }, 4400);
}

function showIchingResult(hex){
  const aspectLabel =
    ASPECTS.find(a => a.key === selectedAspect)?.label || "Tổng Quan";

  const reading =
    ICHING_READINGS[hex.id]?.[selectedAspect];

  // Nếu chưa nhập dữ liệu riêng cho quẻ nào đó
  if(!reading){
    console.warn(
      `Chưa có luận giải riêng cho quẻ ${hex.id} - ${aspectLabel}`
    );
    return;
  }

  const tone = toneOf(hex.cathung);
  const wrap = document.getElementById('iching-step-result');

  wrap.style.display = 'block';

  wrap.innerHTML = `
    <div class="result">

      <div class="bigsym">${hex.ngoai.s}</div>

      <div class="result-head">
        <div>

          <span class="result-badge ${badgeClass(tone)}">
            ${hex.cathung.toUpperCase()}
          </span>

          <h3>
            Quẻ số ${hex.id}: ${hex.name}
          </h3>

          <div class="trieu">
            Triệu: “${hex.trieu}” — ${hex.trieuY}
          </div>

          <div class="meta">
            NGOẠI QUÁI ${hex.ngoai.s} ${hex.ngoai.n}
            ·
            NỘI QUÁI ${hex.noi.s} ${hex.noi.n}
            ·
            NHÓM ${hex.nhom}
            ·
            NGŨ HÀNH ${hex.nguhanh}
          </div>

        </div>

        <div class="trigrams">
          <span>${hex.ngoai.s}</span>
          <span>${hex.noi.s}</span>
        </div>

      </div>

      <div class="result-body">

        <h4>Luận giải — ${aspectLabel}</h4>

        <p>${reading.s}</p>

        <h4>Lời khuyên riêng cho quẻ</h4>

        <p>${reading.a}</p>

      </div>

      <div class="result-actions">

        <button
          class="btn-main"
          onclick="resetIching()">
          Gieo quẻ khác
        </button>

        <button
          class="btn-ghost"
          onclick="goHome()">
          Về trang chủ
        </button>

      </div>

    </div>

    <div class="disclaimer">
      Kết quả mang tính chiêm nghiệm văn hóa Kinh Dịch truyền thống,
      chỉ để tham khảo và giải trí.
    </div>
  `;

  document.getElementById('iching-step-reel').style.display='none';

  wrap.scrollIntoView({
    behavior:'smooth',
    block:'start'
  });
}
function resetIching(){
  document.getElementById('iching-step-result').style.display='none';
  document.getElementById('iching-step-aspect').style.display='block';
  document.getElementById('iching-step-reel').style.display='none';
  selectedAspect=null;
  document.querySelectorAll('.aspect-chip').forEach(c=>c.classList.remove('selected'));
  document.getElementById('btn-to-reel').disabled=true;
  reelBuilt=false;
  buildReel();
  const track=document.getElementById('reel-track');
  track.style.transition='none';
  track.style.transform='translateX(0)';
  track.classList.add('idle');
}

/* ============================================================
   TU VI BAT TU
   ============================================================ */
let gender='nam';
function setGender(g){
  gender=g;
  document.getElementById('gender-nam').classList.toggle('active', g==='nam');
  document.getElementById('gender-nu').classList.toggle('active', g==='nu');
}

const STEMS=["Giáp","Ất","Bính","Đinh","Mậu","Kỷ","Canh","Tân","Nhâm","Quý"];
const BRANCHES=["Tý","Sửu","Dần","Mão","Thìn","Tỵ","Ngọ","Mùi","Thân","Dậu","Tuất","Hợi"];
const STEM_ELEMENT=["Mộc","Mộc","Hỏa","Hỏa","Thổ","Thổ","Kim","Kim","Thủy","Thủy"];
const NAYIN=[
 {n:"Hải Trung Kim",e:"Kim"},{n:"Lư Trung Hỏa",e:"Hỏa"},{n:"Đại Lâm Mộc",e:"Mộc"},{n:"Lộ Bàng Thổ",e:"Thổ"},
 {n:"Kiếm Phong Kim",e:"Kim"},{n:"Sơn Đầu Hỏa",e:"Hỏa"},{n:"Giản Hạ Thủy",e:"Thủy"},{n:"Thành Đầu Thổ",e:"Thổ"},
 {n:"Bạch Lạp Kim",e:"Kim"},{n:"Dương Liễu Mộc",e:"Mộc"},{n:"Tuyền Trung Thủy",e:"Thủy"},{n:"Ốc Thượng Thổ",e:"Thổ"},
 {n:"Tích Lịch Hỏa",e:"Hỏa"},{n:"Tùng Bách Mộc",e:"Mộc"},{n:"Trường Lưu Thủy",e:"Thủy"},{n:"Sa Trung Kim",e:"Kim"},
 {n:"Sơn Hạ Hỏa",e:"Hỏa"},{n:"Bình Địa Mộc",e:"Mộc"},{n:"Bích Thượng Thổ",e:"Thổ"},{n:"Kim Bạc Kim",e:"Kim"},
 {n:"Phú Đăng Hỏa",e:"Hỏa"},{n:"Thiên Hà Thủy",e:"Thủy"},{n:"Đại Trạch Thổ",e:"Thổ"},{n:"Thoa Xuyến Kim",e:"Kim"},
 {n:"Tang Đố Mộc",e:"Mộc"},{n:"Đại Khê Thủy",e:"Thủy"},{n:"Sa Trung Thổ",e:"Thổ"},{n:"Thiên Thượng Hỏa",e:"Hỏa"},
 {n:"Thạch Lựu Mộc",e:"Mộc"},{n:"Đại Hải Thủy",e:"Thủy"}
];
const DAYSTEM_INFO=[
 {arche:"cây đại thụ", desc:"cương trực, mạnh mẽ, có chí tiến thủ, thẳng thắn nhưng đôi khi cứng nhắc"},
 {arche:"hoa cỏ dây leo", desc:"mềm mại, linh hoạt, khéo léo thích nghi, giỏi ứng biến nhưng đôi khi thiếu quyết đoán"},
 {arche:"ánh mặt trời", desc:"nhiệt huyết, hào phóng, thu hút người khác, thích thể hiện nhưng đôi khi nóng vội"},
 {arche:"ánh lửa nến, ánh trăng", desc:"tinh tế, sâu sắc, ấm áp trong lặng lẽ, giàu nội tâm"},
 {arche:"núi đồi vững chãi", desc:"đáng tin cậy, kiên định, chững chạc nhưng đôi khi bảo thủ"},
 {arche:"đất ruộng màu mỡ", desc:"bao dung, cẩn trọng, chu đáo, giỏi vun vén nhưng hay lo nghĩ"},
 {arche:"kim loại thô, gươm đao", desc:"quyết đoán, mạnh mẽ, thẳng thắn, đôi khi cứng nhắc thiếu mềm dẻo"},
 {arche:"kim loại tinh luyện, trang sức", desc:"tinh tế, sắc sảo, chú trọng hình thức, cầu toàn"},
 {arche:"biển cả sông lớn", desc:"phóng khoáng, trí tuệ, thích tự do, tầm nhìn xa nhưng đôi khi khó đoán"},
 {arche:"mưa, sương, nước nhỏ", desc:"sâu sắc, nhạy cảm, tinh tế, đôi khi đa sầu đa cảm"}
];
const MENH_NGHE={
 Kim:"tài chính, ngân hàng, luật pháp, cơ khí, kim hoàn hoặc kỹ thuật chính xác",
 Mộc:"giáo dục, y dược, nông lâm nghiệp, thiết kế, nội thất hoặc nghệ thuật sáng tạo",
 Thủy:"giao thương, vận tải, du lịch, truyền thông, xuất nhập khẩu hoặc thủy hải sản",
 Hỏa:"năng lượng, công nghệ, ẩm thực, giải trí, truyền thông hoặc làm đẹp",
 Thổ:"bất động sản, xây dựng, nông nghiệp, gốm sứ hoặc bảo hiểm"
};
const MENH_SUCKHOE={
 Mộc:"gan và mật", Hỏa:"tim mạch và hệ tuần hoàn", Thổ:"tỳ vị, dạ dày và hệ tiêu hóa",
 Kim:"phổi và đường hô hấp", Thủy:"thận và hệ bài tiết"
};

/* ---------- Chỉ số Thần Số Học (numerology life-path number) ---------- */
const LIFE_NUMBERS={
 1:{title:"Số 1 — Người Khai Sáng", desc:"mang năng lượng của người tiên phong: độc lập, giàu ý chí và luôn muốn dẫn đầu. Bạn có bản năng lãnh đạo tự nhiên, thích tự mình vạch đường đi thay vì đi theo lối mòn có sẵn. Điểm cần lưu ý là đôi khi quá cố chấp hoặc nóng vội, nên học cách lắng nghe người xung quanh nhiều hơn."},
 2:{title:"Số 2 — Người Hòa Hợp", desc:"tinh tế, nhạy cảm và giỏi kết nối, luôn là cầu nối giúp các mối quan hệ trở nên hài hòa. Bạn hợp làm việc nhóm hơn là đơn độc, có trực giác tốt trong việc thấu hiểu cảm xúc người khác. Cần tránh xu hướng phụ thuộc cảm xúc quá nhiều vào người khác."},
 3:{title:"Số 3 — Người Sáng Tạo", desc:"tràn đầy năng lượng nghệ thuật, hoạt ngôn và có khả năng truyền cảm hứng cho những người xung quanh. Bạn thường tỏa sáng ở những lĩnh vực cần sự biểu đạt như nghệ thuật, truyền thông, giao tiếp. Điểm cần cân bằng là sự tản mạn, thiếu kiên trì khi theo đuổi mục tiêu dài hạn."},
 4:{title:"Số 4 — Người Kiến Tạo", desc:"thực tế, kỷ luật và đáng tin cậy, luôn xây dựng nền móng vững chắc cho mọi việc mình làm. Bạn coi trọng sự ổn định, làm việc có phương pháp và ít khi bỏ cuộc giữa chừng. Cần chú ý để không trở nên quá cứng nhắc hay ngại thay đổi."},
 5:{title:"Số 5 — Người Tự Do", desc:"ham thích khám phá, linh hoạt và không ngừng tìm kiếm những trải nghiệm mới mẻ trong cuộc sống. Bạn thích nghi nhanh với hoàn cảnh, tràn đầy năng lượng và luôn hướng về phía trước. Nên rèn thêm tính kiên định để tránh cảm giác chông chênh, thiếu định hướng."},
 6:{title:"Số 6 — Người Vun Đắp", desc:"giàu lòng trắc ẩn, có trách nhiệm và luôn đặt gia đình, người thân lên hàng đầu. Bạn có khả năng chăm sóc, cân bằng và mang lại cảm giác an toàn cho những người xung quanh. Cần lưu ý không hy sinh bản thân quá mức vì người khác."},
 7:{title:"Số 7 — Người Chiêm Nghiệm", desc:"sâu sắc, thích phân tích và luôn tìm kiếm những chân lý ẩn sau bề mặt sự việc. Bạn có đời sống nội tâm phong phú, thiên về tri thức, tâm linh và triết học. Nên cởi mở chia sẻ nhiều hơn để tránh rơi vào trạng thái cô lập, khép kín."},
 8:{title:"Số 8 — Người Kiến Lập", desc:"có tầm nhìn xa về tài chính và quyền lực, khả năng tổ chức và điều hành công việc quy mô lớn. Bạn hướng đến thành công vật chất rõ ràng, có tố chất của người quản lý, doanh nhân. Cần cân bằng giữa tham vọng sự nghiệp và đời sống tinh thần, tình cảm."},
 9:{title:"Số 9 — Người Vị Tha", desc:"mang tầm nhìn nhân văn, giàu lòng bao dung và luôn hướng đến những giá trị lớn lao hơn bản thân mình. Bạn dễ đồng cảm, có khả năng truyền cảm hứng và thường được tin tưởng như một người dẫn dắt tinh thần. Nên học cách buông bỏ những điều không thể thay đổi để giữ sự thanh thản."},
 11:{title:"Số 11 — Bậc Thầy Trực Giác", desc:"là số chủ đạo mang năng lượng đặc biệt: trực giác nhạy bén, giàu cảm hứng và có khả năng truyền năng lượng tích cực cho người khác. Bạn thường nhìn thấy những điều người khác bỏ lỡ, nhưng cũng dễ nhạy cảm quá mức trước áp lực. Nên rèn sự vững vàng nội tâm để phát huy trọn vẹn thiên phú của mình."},
 22:{title:"Số 22 — Bậc Thầy Kiến Thiết", desc:"là số chủ đạo của người có khả năng biến những ước mơ lớn thành hiện thực cụ thể. Bạn hội tụ cả tầm nhìn của số 4 và sự thực tế, có thể tạo ra ảnh hưởng lâu dài trên quy mô lớn. Thách thức là học cách không tự đặt áp lực quá lớn lên chính mình."},
 33:{title:"Số 33 — Bậc Thầy Yêu Thương", desc:"là số chủ đạo hiếm gặp, tượng trưng cho lòng vị tha và khả năng chữa lành cho những người xung quanh. Bạn đặt sự phụng sự và yêu thương lên hàng đầu, thường được xem như chỗ dựa tinh thần cho tập thể. Cần biết giữ ranh giới để không kiệt sức vì cho đi quá nhiều."}
};
function lifePathNumber(y,m,d){
  const digits=(''+y+m+d).split('').map(Number);
  let sum=digits.reduce((a,b)=>a+b,0);
  while(sum>9 && sum!==11 && sum!==22 && sum!==33){
    sum=(''+sum).split('').map(Number).reduce((a,b)=>a+b,0);
  }
  return sum;
}

/* ---------- LÁ SỐ TỬ VI — 12 CUNG & SAO CHIẾU MỆNH RIÊNG ---------- */
const CUNG_NAMES=["Mệnh","Phụ Mẫu","Phúc Đức","Điền Trạch","Quan Lộc","Nô Bộc","Thiên Di","Tật Ách","Tài Bạch","Tử Tức","Phu Thê","Huynh Đệ"];
const CUNG_DESC={
 "Mệnh":"cốt cách, vận trình và cách bạn hiện diện trước cuộc đời",
 "Phụ Mẫu":"duyên phận với cha mẹ, người lớn và bậc bề trên",
 "Phúc Đức":"phúc phần, đời sống tinh thần và căn cơ để lại về sau",
 "Điền Trạch":"nhà cửa, đất đai và nơi chốn an cư",
 "Quan Lộc":"con đường công danh, sự nghiệp",
 "Nô Bộc":"bạn bè, đồng nghiệp và các mối quan hệ xã giao",
 "Thiên Di":"chuyện đi xa, thay đổi môi trường sống hoặc làm việc",
 "Tật Ách":"sức khỏe và những điều cần phòng tránh",
 "Tài Bạch":"tiền bạc, của cải và cách dòng tài lộc vận hành",
 "Tử Tức":"con cái và chuyện truyền đời",
 "Phu Thê":"hôn nhân, người bạn đời",
 "Huynh Đệ":"anh chị em và các mối quan hệ đồng trang lứa"
};
/* Vị trí 12 cung cố định trên lá số theo Chi (Tý=0...Hợi=11), sắp theo bố cục truyền thống 4x4 */
const CHART_LAYOUT=[
 {branch:5, row:1, col:1},{branch:6, row:1, col:2},{branch:7, row:1, col:3},{branch:8, row:1, col:4},
 {branch:9, row:2, col:4},{branch:10, row:3, col:4},{branch:11, row:4, col:4},
 {branch:0, row:4, col:3},{branch:1, row:4, col:2},{branch:2, row:4, col:1},
 {branch:3, row:3, col:1},{branch:4, row:2, col:1}
];
/* Cửu Diệu — sao bản mệnh cố định theo năm sinh & giới tính (văn hóa dân gian) */
const NINE_STARS_NAM=["La Hầu","Thổ Tú","Thủy Diệu","Thái Bạch","Thái Dương","Vân Hớn","Kế Đô","Thái Âm","Mộc Đức"];
const NINE_STARS_NU=["Kế Đô","Vân Hớn","Mộc Đức","Thái Âm","Thổ Tú","Thái Bạch","Thái Dương","La Hầu","Thủy Diệu"];
const STAR_MEANING={
 "La Hầu":"cảnh báo dễ gặp thị phi, tai tiếng hoặc chuyện bất ngờ; nên cẩn trọng lời ăn tiếng nói, giữ cái đầu lạnh khi quyết định.",
 "Thổ Tú":"mang tính trầm ổn nhưng dễ trì trệ, hao tốn; cần kiên nhẫn, tránh nóng vội trong tài chính và công việc.",
 "Thủy Diệu":"linh hoạt, có duyên giao tiếp nhưng dễ xáo trộn tình cảm; nên giữ sự nhất quán trong các mối quan hệ.",
 "Thái Bạch":"liên quan đến tiền bạc, dễ có biến động thu chi; nên thận trọng khi ký kết, đầu tư hay cho vay mượn.",
 "Thái Dương":"sáng sủa, vượng về danh tiếng và nam giới trong nhà; thuận lợi cho việc thể hiện năng lực trước đám đông.",
 "Vân Hớn":"dễ nóng nảy, va chạm hoặc tai nạn nhỏ; nên giữ bình tĩnh, hạn chế tranh cãi không cần thiết.",
 "Kế Đô":"biến động bất ngờ, cần đề phòng khẩu thiệt và những rắc rối đến từ người ngoài.",
 "Thái Âm":"êm dịu, vượng về nữ giới trong nhà và đời sống nội tâm; thuận cho chuyện gia đạo, tình cảm.",
 "Mộc Đức":"hiền hòa, nhiều may mắn và quý nhân trợ giúp; là sao tốt lành trong Cửu Diệu."
};

function computeTuViChart(y,m,d,hourBranchIdx,genderNam){
  const monthChiIdx=mod(m+1,12); // cung tháng, tính thuận từ Dần (idx2) tại tháng 1
  const menhIdx=mod(monthChiIdx-hourBranchIdx,12); // đếm nghịch theo giờ sinh
  const thanIdx=mod(monthChiIdx+hourBranchIdx,12); // đếm thuận theo giờ sinh
  const starArr= genderNam ? NINE_STARS_NAM : NINE_STARS_NU;
  const starIdx=mod(y-1,9);
  const star=starArr[starIdx];
  return {menhIdx, thanIdx, star};
}
function cungNameAt(branchIdx, menhIdx){
  return CUNG_NAMES[mod(menhIdx-branchIdx,12)];
}
function buildTuViChartHTML(chart){
  const cells=CHART_LAYOUT.map(pos=>{
    const cungName=cungNameAt(pos.branch, chart.menhIdx);
    const isMenh = pos.branch===chart.menhIdx;
    const isThan = pos.branch===chart.thanIdx;
    let tag='';
    if(isMenh && isThan) tag='<span class="cung-tag">MỆNH · THÂN</span>';
    else if(isMenh) tag='<span class="cung-tag">MỆNH</span>';
    else if(isThan) tag='<span class="cung-tag alt">THÂN</span>';
    return `<div class="cung-cell${isMenh?' is-menh':''}${isThan&&!isMenh?' is-than':''}" style="grid-row:${pos.row};grid-column:${pos.col};">
      <div class="cung-branch">${BRANCHES[pos.branch]}</div>
      <div class="cung-name">${cungName}</div>
      ${tag}
    </div>`;
  }).join('');
  return `<div class="chart-grid">
    ${cells}
    <div class="chart-center">
      <div class="chart-center-label">SAO BẢN MỆNH</div>
      <div class="chart-center-star">${chart.star}</div>
      <div class="chart-center-sub">Cung Mệnh tại ${BRANCHES[chart.menhIdx]} · Cung Thân tại ${BRANCHES[chart.thanIdx]}</div>
    </div>
  </div>`;
}

const CUTOFFS={
 1:{day:6, before:0, after:1}, 2:{day:4, before:1, after:2}, 3:{day:6, before:2, after:3},
 4:{day:5, before:3, after:4}, 5:{day:6, before:4, after:5}, 6:{day:6, before:5, after:6},
 7:{day:7, before:6, after:7}, 8:{day:8, before:7, after:8}, 9:{day:8, before:8, after:9},
 10:{day:8, before:9, after:10}, 11:{day:7, before:10, after:11}, 12:{day:7, before:11, after:0}
};

function toJDN(y,m,d){
  const a=Math.floor((14-m)/12);
  const y2=y+4800-a;
  const m2=m+12*a-3;
  return d+Math.floor((153*m2+2)/5)+365*y2+Math.floor(y2/4)-Math.floor(y2/100)+Math.floor(y2/400)-32045;
}
function mod(n,m){ return ((n%m)+m)%m; }
function sinhOf(e){ const order=['Mộc','Hỏa','Thổ','Kim','Thủy']; return order[(order.indexOf(e)+1)%5]; }
function khacOf(e){ const order=['Mộc','Thổ','Thủy','Hỏa','Kim']; return order[(order.indexOf(e)+1)%5]; }
function jiaziIndex(stemIdx,branchIdx){
  for(let i=0;i<60;i++){ if(i%10===stemIdx && i%12===branchIdx) return i; }
  return 0;
}

function computeBaTu(){
  const dateVal=document.getElementById('tv-date').value;
  const timeVal=document.getElementById('tv-time').value || '12:00';
  if(!dateVal){ alert('Vui lòng chọn ngày sinh dương lịch.'); return; }
  const [y,m,d]=dateVal.split('-').map(Number);
  const [hh,mm]=timeVal.split(':').map(Number);

  // Year pillar (adjusted for Lap Xuan ~Feb 4)
  let effYear=y;
  if(m<2 || (m===2 && d<4)) effYear=y-1;
  const yearStemIdx=mod(effYear-4,10);
  const yearBranchIdx=mod(effYear-4,12);

  // Month pillar
  const cut=CUTOFFS[m];
  const monthBranchIdx = d<cut.day ? cut.before : cut.after;
  const group=mod(yearStemIdx,5);
  const groupStartStem=[2,4,6,8,0][group]; // Giap/Ky->Binh, At/Canh->Mau, Binh/Tan->Canh, Dinh/Nham->Nham, Mau/Quy->Giap
  const monthOffset=mod(monthBranchIdx-2,12);
  const monthStemIdx=mod(groupStartStem+monthOffset,10);

  // Day pillar
  const jdn=toJDN(y,m,d);
  const dayStemIdx=mod(jdn+9,10);
  const dayBranchIdx=mod(jdn+1,12);

  // Hour pillar
  let hourBranchIdx;
  const hourVal = hh + mm/60;
  if(hourVal>=23 || hourVal<1) hourBranchIdx=0;
  else hourBranchIdx = Math.floor((hourVal+1)/2) % 12;
  const dgroup=mod(dayStemIdx,5);
  const dayStemStart=[0,2,4,6,8][dgroup];
  const hourStemIdx=mod(dayStemStart+hourBranchIdx,10);

  const yearPillar=STEMS[yearStemIdx]+' '+BRANCHES[yearBranchIdx];
  const monthPillar=STEMS[monthStemIdx]+' '+BRANCHES[monthBranchIdx];
  const dayPillar=STEMS[dayStemIdx]+' '+BRANCHES[dayBranchIdx];
  const hourPillar=STEMS[hourStemIdx]+' '+BRANCHES[hourBranchIdx];

  const jz=jiaziIndex(yearStemIdx,yearBranchIdx);
  const nayin=NAYIN[Math.floor(jz/2)];
  const dayInfo=DAYSTEM_INFO[dayStemIdx];
  const dayElement=STEM_ELEMENT[dayStemIdx];

  let relation;
  if(dayElement===nayin.e) relation="nhật chủ và bản mệnh cùng hành, khí chất thuần nhất, tính cách kiên định và nhất quán";
  else if(sinhOf(dayElement)===nayin.e) relation="nhật chủ sinh xuất cho bản mệnh, chủ động cho đi nhiều hơn nhận lại, cần biết giữ sức";
  else if(sinhOf(nayin.e)===dayElement) relation="được bản mệnh sinh trợ, nền tảng vững vàng, thuận lợi khi tiến thân";
  else if(khacOf(dayElement)===nayin.e) relation="nhật chủ khắc chế bản mệnh, có khả năng chi phối hoàn cảnh, tính cách mạnh mẽ";
  else relation="bị bản mệnh khắc chế, dễ chịu áp lực từ hoàn cảnh, cần thêm trợ lực để cân bằng";

  const name=document.getElementById('tv-name').value.trim();
  const hoten = name ? name : 'Bạn';

  const lifeNum=lifePathNumber(y,m,d);
  const numInfo=LIFE_NUMBERS[lifeNum];
  const chart=computeTuViChart(y,m,d,hourBranchIdx,gender==='nam');
  const chartHTML=buildTuViChartHTML(chart);
  const menhCungLabel=CUNG_NAMES[0];

  const html=`
  <div class="tv-header">
    <div class="sub">BẢN MỆNH NẠP ÂM CỦA ${hoten.toUpperCase()}</div>
    <div class="menh">${nayin.n}</div>
    <div class="sub">Ngũ hành bản mệnh: ${nayin.e} · Nhật chủ: ${STEMS[dayStemIdx]} (${dayElement}) — biểu tượng ${dayInfo.arche}</div>
    <div class="numeral-wrap">
      <div class="numeral-badge">${lifeNum}</div>
      <div class="numeral-label">
        <div class="numeral-eyebrow">Chỉ Số Thần Số Học Riêng Của Bạn</div>
        <div class="numeral-title">${numInfo.title}</div>
      </div>
    </div>
  </div>
  <div class="pillars">
    <div class="pillar"><div class="lb">Trụ Năm</div><div class="val">${yearPillar}</div></div>
    <div class="pillar"><div class="lb">Trụ Tháng</div><div class="val">${monthPillar}</div></div>
    <div class="pillar"><div class="lb">Trụ Ngày</div><div class="val">${dayPillar}</div></div>
    <div class="pillar"><div class="lb">Trụ Giờ</div><div class="val">${hourPillar}</div></div>
  </div>
  <div class="chart-card">
    <div class="chart-card-head">
      <div class="chart-card-title">Lá Số Tử Vi Riêng Của ${hoten}</div>
      <div class="chart-card-sub">An theo tháng và giờ sinh · Cung Mệnh an tại <strong>${BRANCHES[chart.menhIdx]}</strong></div>
    </div>
    ${chartHTML}
  </div>
  <div class="tv-sections">
    <div class="tv-block numeral-block">
      <h4>Mệnh Số Chiêm Tinh — ${numInfo.title}</h4>
      <p>Từ ngày sinh dương lịch của bạn, thần số học rút ra một con số chủ đạo riêng biệt là <strong>${lifeNum}</strong>. Đây là con số ${numInfo.desc}</p>
    </div>
    <div class="tv-block">
      <h4>Lá Số &amp; Sao Chiếu Mệnh</h4>
      <p>Lá số tử vi của bạn an Cung Mệnh tại chi <strong>${BRANCHES[chart.menhIdx]}</strong> và Cung Thân tại chi <strong>${BRANCHES[chart.thanIdx]}</strong>, mỗi cung trong 12 cung xoay quanh đó mang một ý nghĩa riêng — chẳng hạn Cung Mệnh nói về ${CUNG_DESC["Mệnh"]}, còn cung đối xung là Thiên Di nói về ${CUNG_DESC["Thiên Di"]}. Theo Cửu Diệu dân gian, sao chiếu mệnh của bạn là <strong>${chart.star}</strong>: sao này ${STAR_MEANING[chart.star]}</p>
    </div>
    <div class="tv-block">
      <h4>Bản Mệnh &amp; Nhật Chủ</h4>
      <p>Trụ năm sinh cho ra bản mệnh nạp âm <strong>${nayin.n}</strong>, thuộc hành <strong>${nayin.e}</strong>. Ngày sinh mang thiên can <strong>${STEMS[dayStemIdx]}</strong> hành ${dayElement}, ví như ${dayInfo.arche} — người mang nhật chủ này thường ${dayInfo.desc}. Xét quan hệ giữa nhật chủ và bản mệnh: ${relation}.</p>
    </div>
    <div class="tv-block">
      <h4>Sự Nghiệp</h4>
      <p>Với bản mệnh hành ${nayin.e}, con đường sự nghiệp phù hợp thường nghiêng về các lĩnh vực ${MENH_NGHE[nayin.e]}. Tính cách ${dayInfo.desc.split(',')[0]} của nhật chủ ${STEMS[dayStemIdx]} là lợi thế để phát triển lâu dài trong nghề, miễn là biết kiên trì đúng hướng đã chọn thay vì đổi nghề liên tục.</p>
    </div>
    <div class="tv-block">
      <h4>Tài Lộc</h4>
      <p>Tài vận của người mang bản mệnh ${nayin.n} thường đến từ sự tích lũy bền bỉ hơn là may mắn bất ngờ. Nên tập trung vào lĩnh vực thuộc hành ${nayin.e} hoặc hành được ${nayin.e} sinh ra là ${sinhOf(nayin.e)} để dòng tiền lưu thông thuận lợi, tránh đầu tư vào lĩnh vực thuộc hành khắc bản mệnh là ${khacOf(nayin.e)}.</p>
    </div>
    <div class="tv-block">
      <h4>Tình Duyên</h4>
      <p>Người có nhật chủ ${STEMS[dayStemIdx]} thường hợp với người có ngũ hành tương sinh, cụ thể là bản mệnh thuộc hành ${sinhOf(dayElement)} hoặc ${(function(){const o=['Mộc','Hỏa','Thổ','Kim','Thủy']; return o[mod(o.indexOf(dayElement)-1,5)];})()}, vì đôi bên bổ trợ cho nhau về tính cách. Nên hạn chế xung khắc kéo dài với người mang hành ${khacOf(dayElement)}, dễ nảy sinh bất đồng nếu không khéo dung hòa.</p>
    </div>
    <div class="tv-block">
      <h4>Sức Khỏe</h4>
      <p>Theo ngũ hành bản mệnh ${nayin.e}, tạng phủ cần đặc biệt chú ý là ${MENH_SUCKHOE[nayin.e]}. Nên duy trì chế độ sinh hoạt điều độ, khám sức khỏe định kỳ, đặc biệt lưu tâm hơn vào những giai đoạn giao mùa hoặc khi công việc căng thẳng kéo dài.</p>
    </div>
    <div class="tv-block">
      <h4>Lời Khuyên Tổng Quan</h4>
      <p>Tứ trụ ${yearPillar} — ${monthPillar} — ${dayPillar} — ${hourPillar} phác họa một người mang cốt cách ${dayInfo.arche}. Điều cốt lõi là phát huy thế mạnh ${dayInfo.desc.split(',')[0]}, đồng thời chủ động khắc phục điểm còn hạn chế đã nêu ở trên. Vận mệnh không phải điều đã định sẵn tuyệt đối, mà là nền tảng để mỗi người chủ động lựa chọn cách sống và hành xử của riêng mình.</p>
    </div>
  </div>
  <div class="disclaimer">Bát Tự, lá số Tử Vi 12 cung và sao chiếu mệnh được tính theo phương pháp truyền thống đơn giản hóa cho mục đích tham khảo, chiêm nghiệm văn hóa dân gian. Không thay thế cho luận giải chuyên sâu bởi người có chuyên môn hoặc lời khuyên chuyên môn.</div>
  `;
  document.getElementById('tuvi-result').innerHTML=html;
  document.getElementById('tuvi-result').scrollIntoView({behavior:'smooth', block:'start'});
}

/* init */
showPage('home');
</script>
<script>
const blockedLink = "https://2410phongnguyen-eng.github.io/KOIHOROSCOPE/";

document.addEventListener("DOMContentLoaded", () => {
    document.querySelectorAll("a").forEach(link => {
        if (
            link.href === blockedLink ||
            link.href.startsWith(blockedLink)
        ) {
            link.remove(); // Xóa hoàn toàn khỏi trang
        }
    });
});
</script>
</body>
</html>
