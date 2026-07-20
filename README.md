
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gieo Quẻ — Kinh Dịch &amp; Tử Vi Bát Tự</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,600&family=Be+Vietnam+Pro:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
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

    font-family:'Be Vietnam Pro',sans-serif;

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
    font-family:'Cormorant Garamond',serif;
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
  --ink:#18120d;
  --ink-soft:#3c3128;
  --paper:#efe3c6;
  --paper-deep:#e2d1a4;
  --paper-line:#cdb885;
  --vermilion:#9c2a25;
  --vermilion-bright:#c0392b;
  --gold:#a9832f;
  --gold-soft:#c9a65c;
  --shadow:rgba(24,18,13,.35);
}
*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  background:var(--paper);
  background-image:
    radial-gradient(circle at 15% 10%, rgba(169,131,47,.08), transparent 40%),
    radial-gradient(circle at 90% 85%, rgba(156,42,37,.07), transparent 45%);
  color:var(--ink-soft);
  font-family:'Be Vietnam Pro',sans-serif;
  min-height:100vh;
  overflow-x:hidden;
}
::selection{background:var(--vermilion); color:var(--paper);}
.serif{font-family:'Cormorant Garamond',serif;}
.mono{font-family:'JetBrains Mono',monospace;}

/* ---------- HEADER ---------- */
header.topbar{
  position:sticky; top:0; z-index:50;
  display:flex; align-items:center; justify-content:space-between;
  padding:16px clamp(16px,4vw,48px);
  background:linear-gradient(180deg, var(--paper) 70%, transparent);
  backdrop-filter:blur(6px);
  border-bottom:1px solid var(--paper-line);
}
.brand{display:flex; align-items:center; gap:10px; cursor:pointer;}
.brand .seal{
  width:38px;height:38px;border-radius:50%;
  background:var(--ink);
  color:var(--paper);
  display:flex;align-items:center;justify-content:center;
  font-size:19px; font-family:'Cormorant Garamond',serif;
  border:2px solid var(--gold);
}
.brand h1{font-size:19px; letter-spacing:.14em; margin:0; font-weight:700; color:var(--ink);}
.brand span{display:block; font-size:10px; letter-spacing:.28em; color:var(--vermilion); font-weight:600;}
nav.pages{display:flex; gap:6px;}
nav.pages button{
  background:transparent; border:1px solid transparent; cursor:pointer;
  color:var(--ink-soft); font-family:'Be Vietnam Pro'; font-size:13px; font-weight:500;
  padding:8px 16px; border-radius:999px; letter-spacing:.02em;
  transition:.25s;
}
nav.pages button:hover{border-color:var(--paper-line); background:var(--paper-deep);}
nav.pages button.active{background:var(--ink); color:var(--paper); border-color:var(--ink);}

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
  font-family:'Cormorant Garamond',serif; font-weight:700; font-style:italic;
  font-size:clamp(42px,7vw,84px); line-height:1.02; margin:0 0 20px; color:var(--ink);
}
.hero h2 em{color:var(--vermilion); font-style:italic;}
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
  position:relative; border-radius:6px; padding:38px 30px; cursor:pointer;
  border:1px solid var(--paper-line);
  background:var(--paper-deep);
  overflow:hidden; text-align:left;
  transition:transform .35s, box-shadow .35s;
}
.gate:hover{transform:translateY(-6px); box-shadow:0 22px 40px var(--shadow);}
.gate .num{font-family:'JetBrains Mono'; font-size:12px; letter-spacing:.3em; color:var(--gold);}
.gate h3{font-family:'Cormorant Garamond',serif; font-size:36px; font-weight:700; margin:10px 0 12px; color:var(--ink);}
.gate p{font-size:14.5px; line-height:1.65; opacity:.8; margin:0 0 22px;}
.gate .sym{
  position:absolute; right:-10px; bottom:-30px; font-size:150px; opacity:.08; color:var(--ink);
  font-family:'Cormorant Garamond',serif; pointer-events:none;
}
.gate .cta{
  display:inline-flex; align-items:center; gap:8px; font-size:13px; font-weight:600;
  color:var(--vermilion); letter-spacing:.03em;
}
.gate.iching{border-color:var(--vermilion);}
.gate.tuvi{border-color:var(--ink);}
.gate.iching .cta::after, .gate.tuvi .cta::after{content:'→'; transition:transform .3s;}
.gate:hover .cta::after{transform:translateX(6px);}

.footnote{margin-top:70px; text-align:center; font-size:12px; color:var(--ink-soft); opacity:.55; letter-spacing:.03em;}

/* ---------- BACK NAV ---------- */
.subnav{display:flex; align-items:center; gap:14px; padding:28px 0 10px;}
.subnav button.back{
  background:none; border:1px solid var(--paper-line); color:var(--ink-soft);
  padding:7px 14px; border-radius:999px; cursor:pointer; font-size:13px; font-family:'Be Vietnam Pro';
}
.subnav button.back:hover{background:var(--paper-deep);}
.section-title{font-family:'Cormorant Garamond',serif; font-weight:700; font-style:italic; font-size:clamp(30px,4vw,46px); color:var(--ink); margin:6px 0 6px;}
.section-sub{font-size:14.5px; opacity:.75; max-width:560px; line-height:1.6; margin-bottom:30px;}

/* ---------- ICHING: ASPECT SELECT ---------- */
.aspects{display:grid; grid-template-columns:repeat(3,1fr); gap:14px; margin-bottom:8px;}
@media(max-width:720px){ .aspects{grid-template-columns:repeat(2,1fr);} }
.aspect-chip{
  border:1px solid var(--paper-line); background:var(--paper-deep); border-radius:8px;
  padding:20px 14px; text-align:center; cursor:pointer; transition:.25s;
}
.aspect-chip:hover{border-color:var(--vermilion); transform:translateY(-3px);}
.aspect-chip.selected{background:var(--ink); border-color:var(--ink); color:var(--paper);}
.aspect-chip .ic{font-size:22px; display:block; margin-bottom:8px; color:var(--vermilion);}
.aspect-chip.selected .ic{color:var(--gold-soft);}
.aspect-chip .lb{font-size:13.5px; font-weight:600;}

.proceed-wrap{text-align:center; margin:36px 0 10px;}
.btn-main{
  background:var(--vermilion); color:var(--paper); border:none; padding:15px 40px; border-radius:999px;
  font-size:14.5px; font-weight:600; letter-spacing:.05em; cursor:pointer; transition:.25s;
  box-shadow:0 10px 26px rgba(156,42,37,.35);
}
.btn-main:hover{background:var(--vermilion-bright); transform:translateY(-2px);}
.btn-main:disabled{opacity:.4; cursor:not-allowed; box-shadow:none;}
.btn-ghost{
  background:transparent; border:1px solid var(--ink); color:var(--ink); padding:13px 32px; border-radius:999px;
  font-size:13.5px; font-weight:600; cursor:pointer;
}

/* ---------- REEL ---------- */
.reel-stage{
  position:relative; margin:40px 0; padding:30px 0;
  background:var(--ink); border-radius:14px; overflow:hidden;
  border:1px solid var(--gold);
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
  flex:0 0 auto; width:96px; height:140px; border-radius:8px;
  background:linear-gradient(160deg, var(--paper) 0%, var(--paper-deep) 100%);
  border:1px solid var(--gold-soft);
  display:flex; flex-direction:column; align-items:center; justify-content:center;
  color:var(--ink); box-shadow:0 6px 16px rgba(0,0,0,.4);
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
.reel-caption{text-align:center; color:var(--paper); font-size:12px; letter-spacing:.2em; margin-top:16px; opacity:.6; font-family:'JetBrains Mono';}

/* ---------- RESULT ---------- */
.result{
  border:1px solid var(--paper-line); border-radius:14px; padding:clamp(24px,5vw,50px);
  background:var(--paper-deep); margin-top:20px; position:relative; overflow:hidden;
}
.result .bigsym{
  position:absolute; right:24px; top:10px; font-size:130px; color:var(--ink); opacity:.06; font-family:'Cormorant Garamond';
}
.result-head{display:flex; align-items:flex-start; justify-content:space-between; gap:20px; flex-wrap:wrap;}
.result-badge{
  display:inline-block; padding:5px 14px; border-radius:999px; font-size:11.5px; font-weight:700; letter-spacing:.08em;
  margin-bottom:14px;
}
.badge-daicat{background:var(--vermilion); color:var(--paper);}
.badge-cat{background:var(--gold); color:var(--ink);}
.badge-binh{background:var(--paper-line); color:var(--ink);}
.badge-hung{background:var(--ink); color:var(--paper);}
.result h3{font-family:'Cormorant Garamond',serif; font-style:italic; font-weight:700; font-size:clamp(28px,4vw,42px); margin:0 0 6px; color:var(--ink);}
.result .trieu{font-size:15px; color:var(--vermilion); font-weight:600; margin-bottom:4px;}
.result .meta{font-size:12.5px; opacity:.7; margin-bottom:20px; font-family:'JetBrains Mono';}
.result .trigrams{
  display:flex; flex-direction:column; align-items:center; gap:2px; font-size:34px; color:var(--ink);
  border-left:2px solid var(--gold); padding-left:22px; min-width:80px;
}
.result-body{margin-top:22px; border-top:1px dashed var(--paper-line); padding-top:22px;}
.result-body h4{font-size:11.5px; letter-spacing:.16em; text-transform:uppercase; color:var(--vermilion); margin:0 0 8px;}
.result-body p{font-size:15px; line-height:1.75; margin:0 0 22px; color:var(--ink-soft);}
.result-actions{display:flex; gap:12px; flex-wrap:wrap; margin-top:6px;}

/* ---------- TU VI FORM ---------- */
.form-card{
  border:1px solid var(--paper-line); background:var(--paper-deep); border-radius:14px;
  padding:clamp(24px,5vw,44px); margin-top:10px;
}
.form-grid{display:grid; grid-template-columns:1fr 1fr; gap:18px;}
@media(max-width:640px){.form-grid{grid-template-columns:1fr;}}
.field{display:flex; flex-direction:column; gap:7px;}
.field label{font-size:12px; letter-spacing:.08em; text-transform:uppercase; color:var(--ink-soft); font-weight:600;}
.field input, .field select{
  padding:12px 14px; border-radius:8px; border:1px solid var(--paper-line); background:var(--paper);
  font-family:'Be Vietnam Pro'; font-size:14.5px; color:var(--ink); outline:none;
}
.field input:focus, .field select:focus{border-color:var(--vermilion);}
.gender-toggle{display:flex; gap:10px;}
.gender-toggle button{
  flex:1; padding:11px; border-radius:8px; border:1px solid var(--paper-line); background:var(--paper);
  cursor:pointer; font-size:13.5px; font-weight:600; color:var(--ink-soft);
}
.gender-toggle button.active{background:var(--ink); color:var(--paper); border-color:var(--ink);}
.form-actions{text-align:center; margin-top:30px;}

/* ---------- TU VI RESULT ---------- */
.tv-header{text-align:center; padding:20px 0 10px;}
.tv-header .menh{font-family:'Cormorant Garamond',serif; font-style:italic; font-weight:700; font-size:clamp(30px,5vw,50px); color:var(--vermilion);}
.tv-header .sub{font-size:13px; opacity:.7;}
.pillars{display:grid; grid-template-columns:repeat(4,1fr); gap:12px; margin:26px 0 10px;}
@media(max-width:640px){.pillars{grid-template-columns:repeat(2,1fr);}}
.pillar{
  border:1px solid var(--paper-line); border-radius:10px; padding:16px 8px; text-align:center; background:var(--paper);
}
.pillar .lb{font-size:10.5px; letter-spacing:.14em; text-transform:uppercase; color:var(--vermilion); font-weight:700;}
.pillar .val{font-family:'Cormorant Garamond',serif; font-size:22px; font-weight:700; margin-top:6px; color:var(--ink);}
.tv-sections{margin-top:30px; display:flex; flex-direction:column; gap:18px;}
.tv-block{border:1px solid var(--paper-line); border-radius:10px; padding:20px 24px; background:var(--paper);}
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
    <span class="btn-icon">🏯</span>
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

const TEMPLATES = {
 tinhduyen:{
  daicat:h=>({s:`Quẻ ${h.name} ứng vào chuyện tình cảm là điềm lành bậc nhất. Triệu "${h.trieu}" (${h.trieuY}) cho thấy duyên phận đang thuận theo dòng chảy tự nhiên, như ${h.ngoai.n} gặp ${h.noi.n}, trên dưới hòa hợp. Người độc thân dễ gặp được đối tượng tâm đầu ý hợp; người đã có đôi thì tình cảm càng thêm gắn bó, có thể tính đến chuyện hôn nhân, gia thất.`,
    a:`Hãy mạnh dạn bày tỏ và đón nhận, đừng vì đa nghi mà bỏ lỡ nhân duyên đang đến. Ngũ hành ${h.nguhanh} của quẻ này hợp với sự chân thành, cứ sống thật với lòng mình.`}),
  cat:h=>({s:`Quẻ ${h.name}, triệu "${h.trieu}" (${h.trieuY}), báo hiệu đường tình duyên đang có chuyển biến tốt dù chưa đến mức rực rỡ. Mối quan hệ hiện tại cần thêm thời gian vun đắp, như ${h.ngoai.n} trên ${h.noi.n} dưới, cần sự kiên nhẫn để đi đến hòa hợp thật sự.`,
    a:`Đừng nóng vội thúc ép, cứ để tình cảm chín muồi tự nhiên theo thời gian, phúc duyên ắt sẽ đến.`}),
  binh:h=>({s:`Quẻ ${h.name} ứng vào tình duyên mang tính trung bình, không xấu cũng chưa hẳn tốt. Triệu "${h.trieu}" (${h.trieuY}) nhắc rằng mọi chuyện đang ở thế cân bằng, được mất chưa rõ ràng.`,
    a:`Giữ tâm thế bình thản, đừng đặt quá nhiều kỳ vọng vào một thời điểm nhất định, hãy để mọi việc diễn ra tự nhiên và quan sát thêm.`}),
  hung:h=>({s:`Quẻ ${h.name} ứng vào tình duyên là điềm cần thận trọng. Triệu "${h.trieu}" (${h.trieuY}) cho thấy có thể xảy ra hiểu lầm, xa cách hoặc rạn nứt trong chuyện tình cảm nếu không khéo léo gìn giữ.`,
    a:`Nên bình tĩnh lắng nghe đối phương, tránh nóng giận nhất thời gây đổ vỡ; đôi khi lùi một bước để giữ hòa khí ắt sẽ tốt hơn.`})
 },
 sunghiep:{
  daicat:h=>({s:`Quẻ ${h.name}, triệu "${h.trieu}" (${h.trieuY}), là điềm cực tốt cho đường công danh sự nghiệp. Đây là lúc tài năng được công nhận, công việc hanh thông, có cơ hội thăng tiến hoặc khởi sự lớn.`,
    a:`Hãy chủ động nắm bắt thời cơ, mạnh dạn đề xuất ý tưởng và nhận thêm trách nhiệm, vận may đang ủng hộ bước tiến của bạn.`}),
  cat:h=>({s:`Quẻ ${h.name} ứng vào sự nghiệp cho thấy công việc đang trên đà tiến triển tốt. Triệu "${h.trieu}" (${h.trieuY}) là dấu hiệu của sự nỗ lực bắt đầu sinh trái ngọt.`,
    a:`Tiếp tục kiên trì với hướng đi hiện tại, đừng nản lòng trước khó khăn nhỏ, thành quả xứng đáng đang ở phía trước.`}),
  binh:h=>({s:`Quẻ ${h.name} ứng vào công việc ở mức bình ổn, không có biến động lớn. Triệu "${h.trieu}" (${h.trieuY}) nhắc nhở rằng đây là giai đoạn tích lũy hơn là bứt phá.`,
    a:`Nên tập trung trau dồi năng lực, xây dựng nền tảng vững chắc, không vội vàng thay đổi lớn trong giai đoạn này.`}),
  hung:h=>({s:`Quẻ ${h.name} ứng vào sự nghiệp là điềm báo trở ngại. Triệu "${h.trieu}" (${h.trieuY}) cho thấy có thể gặp cản trở, tiểu nhân gây khó hoặc quyết định sai lầm nếu chủ quan.`,
    a:`Cẩn trọng trong lời nói và các quyết định quan trọng, tránh tranh chấp nơi công sở, nên lùi lại quan sát hơn là hành động vội vàng.`})
 },
 tailoc:{
  daicat:h=>({s:`Quẻ ${h.name}, triệu "${h.trieu}" (${h.trieuY}), là điềm đại lợi về tài lộc. Tiền bạc hanh thông, có thể đến từ nhiều nguồn, đầu tư hay kinh doanh trong giai đoạn này đều có cơ hội sinh lời tốt.`,
    a:`Nên tận dụng thời cơ để mở rộng, nhưng vẫn giữ sự tính toán cẩn thận, tránh vì hưng phấn mà chi tiêu quá đà.`}),
  cat:h=>({s:`Quẻ ${h.name} ứng vào tài lộc cho thấy tiền bạc đang dần cải thiện. Triệu "${h.trieu}" (${h.trieuY}) là dấu hiệu công sức bỏ ra bắt đầu được đền đáp.`,
    a:`Duy trì kế hoạch chi tiêu hợp lý, tích lũy dần dần, tránh những khoản đầu tư mạo hiểm chưa chắc chắn.`}),
  binh:h=>({s:`Quẻ ${h.name} ứng vào tài lộc ở mức trung bình, thu chi cân bằng. Triệu "${h.trieu}" (${h.trieuY}) cho thấy chưa có đột phá lớn về tiền bạc trong thời gian tới.`,
    a:`Nên thắt chặt chi tiêu không cần thiết, ưu tiên tiết kiệm phòng thân hơn là mạo hiểm tìm kiếm lợi nhuận nhanh.`}),
  hung:h=>({s:`Quẻ ${h.name} ứng vào tài lộc là điềm cần đề phòng hao tổn. Triệu "${h.trieu}" (${h.trieuY}) cảnh báo khả năng thất thoát tiền bạc, đầu tư thua lỗ hoặc bị lừa gạt nếu không cẩn trọng.`,
    a:`Tránh xa các quyết định tài chính rủi ro cao, không nên cho vay mượn lớn trong giai đoạn này, nên giữ tiền mặt dự phòng.`})
 },
 suckhoe:{
  daicat:h=>({s:`Quẻ ${h.name}, triệu "${h.trieu}" (${h.trieuY}), báo hiệu sức khỏe dồi dào, tinh thần minh mẫn. Đây là thời điểm cơ thể và tâm trí đều ở trạng thái cân bằng tốt.`,
    a:`Nên tận dụng nguồn năng lượng dồi dào để rèn luyện thể chất, xây dựng thói quen tốt lâu dài.`}),
  cat:h=>({s:`Quẻ ${h.name} ứng vào sức khỏe cho thấy thể trạng đang trên đà hồi phục và cải thiện. Triệu "${h.trieu}" (${h.trieuY}) là tín hiệu tích cực nếu duy trì lối sống điều độ.`,
    a:`Chú ý nghỉ ngơi đầy đủ, ăn uống điều độ, tránh làm việc quá sức để giữ vững đà tiến triển tốt.`}),
  binh:h=>({s:`Quẻ ${h.name} ứng vào sức khỏe ở mức ổn định, không có dấu hiệu bất thường rõ rệt. Triệu "${h.trieu}" (${h.trieuY}) nhắc nhở cần duy trì sự cân bằng trong sinh hoạt.`,
    a:`Duy trì thói quen sinh hoạt điều độ, không chủ quan cũng không cần quá lo lắng, lắng nghe cơ thể mỗi ngày.`}),
  hung:h=>({s:`Quẻ ${h.name} ứng vào sức khỏe là điềm cần lưu tâm. Triệu "${h.trieu}" (${h.trieuY}) cảnh báo nguy cơ mệt mỏi, căng thẳng hoặc bệnh tật có thể phát sinh nếu không chú ý chăm sóc bản thân.`,
    a:`Nên đi kiểm tra sức khỏe định kỳ, giảm tải công việc, tránh thức khuya và giữ tinh thần lạc quan.`})
 },
 hoctap:{
  daicat:h=>({s:`Quẻ ${h.name}, triệu "${h.trieu}" (${h.trieuY}), là điềm cực tốt cho việc học hành, thi cử. Trí tuệ minh mẫn, khả năng tiếp thu tốt, dễ đạt được kết quả vượt mong đợi.`,
    a:`Hãy tự tin với kiến thức đã chuẩn bị, đây là thời điểm vàng để bứt phá trong học tập và thi cử.`}),
  cat:h=>({s:`Quẻ ${h.name} ứng vào học tập cho thấy sự nỗ lực đang dần mang lại kết quả. Triệu "${h.trieu}" (${h.trieuY}) là dấu hiệu của sự tiến bộ từng bước.`,
    a:`Tiếp tục duy trì phương pháp học hiện tại, ôn luyện đều đặn, thành quả sẽ đến đúng lúc.`}),
  binh:h=>({s:`Quẻ ${h.name} ứng vào học tập, thi cử ở mức bình thường, chưa có đột phá rõ rệt. Triệu "${h.trieu}" (${h.trieuY}) cho thấy cần thêm nỗ lực để đạt kết quả như ý.`,
    a:`Nên lập kế hoạch ôn tập cụ thể hơn, tránh học lan man, tập trung vào những phần còn yếu.`}),
  hung:h=>({s:`Quẻ ${h.name} ứng vào học tập, thi cử là điềm cần cẩn trọng. Triệu "${h.trieu}" (${h.trieuY}) cảnh báo khả năng phân tâm, mất tập trung hoặc kết quả không như mong đợi nếu chủ quan.`,
    a:`Nên sắp xếp lại thời gian biểu, tránh trì hoãn, tập trung ôn luyện nghiêm túc thay vì lo lắng suông.`})
 },
 giadao:{
  daicat:h=>({s:`Quẻ ${h.name}, triệu "${h.trieu}" (${h.trieuY}), là điềm đại lành cho gia đạo. Trong nhà trên thuận dưới hòa, các thành viên gắn kết yêu thương, mọi việc trong gia đình đều thuận lợi êm ấm.`,
    a:`Hãy dành nhiều thời gian sum vầy bên gia đình, đây là lúc nên tổ chức việc lớn như cưới hỏi, tân gia nếu có dự định.`}),
  cat:h=>({s:`Quẻ ${h.name} ứng vào gia đạo cho thấy không khí gia đình đang ấm áp dần lên. Triệu "${h.trieu}" (${h.trieuY}) là điềm báo sự hòa thuận đang được vun đắp.`,
    a:`Nên chủ động quan tâm, chia sẻ nhiều hơn với người thân, những rạn nứt nhỏ trước đây sẽ dần được hàn gắn.`}),
  binh:h=>({s:`Quẻ ${h.name} ứng vào gia đạo ở mức bình hòa, không có biến cố gì đặc biệt. Triệu "${h.trieu}" (${h.trieuY}) cho thấy mọi việc trong nhà vẫn diễn ra như thường lệ.`,
    a:`Duy trì sự quan tâm thường xuyên tới các thành viên trong gia đình, đừng để sự bận rộn làm nhạt phai tình cảm.`}),
  hung:h=>({s:`Quẻ ${h.name} ứng vào gia đạo là điềm cần chú ý. Triệu "${h.trieu}" (${h.trieuY}) cảnh báo khả năng xảy ra bất hòa, hiểu lầm giữa các thành viên trong gia đình nếu không khéo léo dung hòa.`,
    a:`Nên nhẫn nhịn, lắng nghe nhau nhiều hơn, tránh để những chuyện nhỏ nhặt tích tụ thành mâu thuẫn lớn.`})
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
  const tone=toneOf(hex.cathung);
  const content=TEMPLATES[selectedAspect][tone](hex);
  const aspectLabel=ASPECTS.find(a=>a.key===selectedAspect).label;
  const wrap=document.getElementById('iching-step-result');
  wrap.style.display='block';
  wrap.innerHTML=`
    <div class="result">
      <div class="bigsym">${hex.ngoai.s}</div>
      <div class="result-head">
        <div>
          <span class="result-badge ${badgeClass(tone)}">${hex.cathung.toUpperCase()}</span>
          <h3>Quẻ số ${hex.id}: ${hex.name}</h3>
          <div class="trieu">Triệu: “${hex.trieu}” — ${hex.trieuY}</div>
          <div class="meta">NGOẠI QUÁI ${hex.ngoai.s} ${hex.ngoai.n} · NỘI QUÁI ${hex.noi.s} ${hex.noi.n} · NHÓM ${hex.nhom} · NGŨ HÀNH ${hex.nguhanh}</div>
        </div>
        <div class="trigrams"><span>${hex.ngoai.s}</span><span>${hex.noi.s}</span></div>
      </div>
      <div class="result-body">
        <h4>Luận giải — ${aspectLabel}</h4>
        <p>${content.s}</p>
        <h4>Lời khuyên</h4>
        <p>${content.a}</p>
      </div>
      <div class="result-actions">
        <button class="btn-main" onclick="resetIching()">Gieo quẻ khác</button>
        <button class="btn-ghost" onclick="goHome()">Về trang chủ</button>
      </div>
    </div>
    <div class="disclaimer">Kết quả mang tính chiêm nghiệm văn hóa Kinh Dịch truyền thống, chỉ để tham khảo và giải trí.</div>
  `;
  document.getElementById('iching-step-reel').style.display='none';
  wrap.scrollIntoView({behavior:'smooth', block:'start'});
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

  const html=`
  <div class="tv-header">
    <div class="sub">BẢN MỆNH NẠP ÂM CỦA ${hoten.toUpperCase()}</div>
    <div class="menh">${nayin.n}</div>
    <div class="sub">Ngũ hành bản mệnh: ${nayin.e} · Nhật chủ: ${STEMS[dayStemIdx]} (${dayElement}) — biểu tượng ${dayInfo.arche}</div>
  </div>
  <div class="pillars">
    <div class="pillar"><div class="lb">Trụ Năm</div><div class="val">${yearPillar}</div></div>
    <div class="pillar"><div class="lb">Trụ Tháng</div><div class="val">${monthPillar}</div></div>
    <div class="pillar"><div class="lb">Trụ Ngày</div><div class="val">${dayPillar}</div></div>
    <div class="pillar"><div class="lb">Trụ Giờ</div><div class="val">${hourPillar}</div></div>
  </div>
  <div class="tv-sections">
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
  <div class="disclaimer">Bát Tự tính theo phương pháp truyền thống được đơn giản hóa cho mục đích tham khảo, chiêm nghiệm văn hóa. Không thay thế cho luận giải chuyên sâu hoặc lời khuyên chuyên môn.</div>
  `;
  document.getElementById('tuvi-result').innerHTML=html;
  document.getElementById('tuvi-result').scrollIntoView({behavior:'smooth', block:'start'});
}

/* init */
showPage('home');
</script>
<script>
// Danh sách các link được phép hiển thị
const allowedLinks = [
   
];

// Duyệt tất cả thẻ <a>
document.querySelectorAll("a").forEach(link => {
    const href = link.href;

    const allowed = allowedLinks.some(url => href.startsWith(url));

    if (!allowed) {
        // Xóa hoàn toàn khỏi trang
        link.remove();

        // Hoặc nếu chỉ muốn ẩn thì thay bằng:
        // link.style.display = "none";
    }
});
</script>
</body>
</html>
