# c-digo-INDEX-
Acá se encuentra el código de la página web "El Caimito"

<!doctype html>
<html lang='es'>
<head>
<meta charset='utf-8'>
<meta name='viewport' content='width=device-width,initial-scale=1'>
<meta name='theme-color' content='#0f4c50'>
<meta name='description' content='El Caimito, cevichería y restobar en Iquitos. Cocina peruana amazónica y terraza abierta en el tercer piso de un edificio de tres niveles. Abtao 580.'>
<title>El Caimito · Cevichería en Iquitos</title>
<link rel='preconnect' href='https://fonts.googleapis.com'>
<link rel='preconnect' href='https://fonts.gstatic.com' crossorigin>
<link href='https://fonts.googleapis.com/css2?family=Caveat:wght@500;600;700&amp;family=Fraunces:opsz,wght@9..144,600;9..144,700&amp;family=Karla:wght@400;500;600;700&amp;display=swap' rel='stylesheet'>
<style>
:root{--paper:#fbf6ea;--paper2:#f2e9d6;--ink:#16383a;--sea:#0f4c50;--coral:#d94f34;--gold:#d99b3c;--line:rgba(15,76,80,.24)}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:'Karla',system-ui,sans-serif;color:var(--ink);background-color:var(--paper);background-image:radial-gradient(rgba(15,76,80,.055) 1px,transparent 1px);background-size:21px 21px;-webkit-font-smoothing:antialiased;overflow-x:hidden}
a{color:inherit;text-decoration:none}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
img{max-width:100%;display:block}
.wrap{max-width:1120px;margin:0 auto;padding:0 24px}
.hand{font-family:'Caveat',cursive}
.section{padding:84px 0}
.section-head{max-width:640px;margin-bottom:34px}
.eyebrow{font-size:11px;letter-spacing:.2em;text-transform:uppercase;font-weight:700;color:var(--coral)}
.section-head h2{font-family:'Fraunces',Georgia,serif;font-size:clamp(34px,4.6vw,54px);line-height:1.02;letter-spacing:-.02em;margin:12px 0 12px}
.section-head p{color:#5c6f6e;font-size:14px;line-height:1.7;margin:0;max-width:520px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;border:2px solid var(--ink);border-radius:3px;background:transparent;color:var(--ink);padding:12px 18px;font-size:11px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;box-shadow:4px 4px 0 var(--ink);transition:transform .18s,box-shadow .18s,background .18s}
.btn:hover{transform:translate(-2px,-2px);box-shadow:6px 6px 0 var(--ink)}
.btn svg{width:16px;height:16px}
.btn-primary{background:var(--coral);border-color:var(--coral);color:#fff;box-shadow:4px 4px 0 var(--sea)}
.btn-primary:hover{box-shadow:6px 6px 0 var(--sea)}
.btn-sm{padding:9px 13px;font-size:10px;box-shadow:3px 3px 0 var(--ink)}
.btn-line{background:#fff}
.icon-btn{width:38px;height:38px;display:grid;place-items:center;border:2px solid var(--ink);border-radius:3px;background:var(--paper);box-shadow:2px 2px 0 var(--ink);color:var(--ink);font-size:16px}
.icon-btn:hover{transform:translate(-1px,-1px);box-shadow:3px 3px 0 var(--ink)}

/* Espacios de foto: rellena IMAGES en el script */
.photo{position:relative;overflow:hidden;background-color:#e9e0cb;background-image:repeating-linear-gradient(45deg,rgba(15,76,80,.05) 0 8px,transparent 8px 16px);background-size:cover;background-position:center}
.photo::after{content:'';position:absolute;inset:0;box-shadow:inset 0 0 0 1px rgba(15,76,80,.12);pointer-events:none}
.photo-label{position:absolute;z-index:2;left:50%;top:50%;transform:translate(-50%,-50%) rotate(-1.5deg);padding:7px 12px;background:rgba(251,246,234,.92);border:1.5px dashed var(--sea);font-family:'Caveat',cursive;font-size:15px;color:var(--sea);white-space:nowrap}
.photo.has-image .photo-label,.photo.has-image::after{display:none}

/* ---------- Franja y cabecera ---------- */
.topbar{background:var(--sea);color:#f5ecd7;font-size:10px;letter-spacing:.15em;text-transform:uppercase;padding:8px 0}
.topbar .wrap{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}
.topbar a{border-bottom:1px dotted rgba(245,236,215,.6)}
.header{position:sticky;top:0;z-index:60;background:rgba(251,246,234,.95);backdrop-filter:blur(8px);border-bottom:2px solid var(--ink)}
.header-inner{height:72px;display:flex;align-items:center;justify-content:space-between;gap:20px}
.brand{display:flex;align-items:center;gap:11px;flex:none}
.brand-mark{width:38px;height:38px;border:2px solid var(--ink);border-radius:50%;display:grid;place-items:center;transform:rotate(-7deg)}
.brand-mark svg{width:22px;height:22px;color:var(--coral)}
.brand-name{font-family:'Fraunces',Georgia,serif;font-size:21px;font-weight:700;letter-spacing:-.01em;line-height:1}
.brand-sub{display:block;font-size:9px;letter-spacing:.18em;text-transform:uppercase;color:#60726f;margin-top:4px}
.nav{display:flex;align-items:center;gap:24px}
.nav a{font-size:11px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:6px 0;border-bottom:2px solid transparent}
.nav a:hover,.nav a.active{border-color:var(--coral)}
.header-cta{display:flex;align-items:center;gap:12px}
.cart-btn{position:relative;width:40px;height:40px;border:2px solid var(--ink);border-radius:3px;background:#fff;box-shadow:2px 2px 0 var(--ink);display:grid;place-items:center;color:var(--ink);transition:.18s}
.cart-btn:hover{transform:translate(-1px,-1px);box-shadow:3px 3px 0 var(--ink)}
.cart-btn svg{width:18px;height:18px}
.cart-count{position:absolute;top:-8px;right:-9px;min-width:19px;height:19px;padding:0 4px;border:2px solid var(--ink);border-radius:50%;background:var(--gold);color:var(--ink);font-size:10px;font-weight:700;display:grid;place-items:center}
.nav-toggle{display:none;width:40px;height:40px;border:2px solid var(--ink);border-radius:3px;background:#fff;box-shadow:2px 2px 0 var(--ink);place-items:center}
.nav-toggle svg{width:20px;height:20px}

/* ---------- Hero ---------- */
.hero{padding:64px 0 0;position:relative;overflow:hidden}
.hero-grid{display:grid;grid-template-columns:1.02fr .98fr;gap:64px;align-items:center;min-height:500px}
.kicker{font-size:11px;letter-spacing:.2em;text-transform:uppercase;font-weight:700;color:var(--sea)}
.hero h1{font-family:'Fraunces',Georgia,serif;font-size:clamp(60px,8.2vw,106px);line-height:.92;letter-spacing:-.035em;margin:14px 0 8px}
.brush{position:relative;z-index:0;display:inline-block}
.brush::after{content:'';position:absolute;z-index:-1;left:-3%;right:-3%;bottom:6%;height:26%;background:var(--coral);opacity:.92;transform:rotate(-1.6deg);border-radius:46% 54% 48% 52%}
.hero .hand{font-size:clamp(23px,3vw,30px);color:var(--coral);display:inline-block;transform:rotate(-1.4deg);margin:4px 0 14px}
.hero-desc{font-size:14px;line-height:1.75;color:#526563;max-width:440px;margin:0}
.hero-actions{display:flex;flex-wrap:wrap;gap:14px;margin-top:28px}
.hero-meta{display:flex;flex-wrap:wrap;gap:18px;margin-top:28px;font-size:11px;font-weight:700;letter-spacing:.04em}
.hero-meta span{border-left:2px solid var(--coral);padding-left:10px}
.hero-visual{position:relative;padding:16px 16px 26px}
.hero-frame{position:relative;background:#fff;padding:12px 12px 40px;border:1px solid var(--line);box-shadow:12px 14px 0 rgba(15,76,80,.14);transform:rotate(1.5deg)}
.hero-frame .photo{aspect-ratio:4/4.1}
.hero-frame::before{content:'';position:absolute;z-index:3;top:-15px;left:38%;width:104px;height:26px;background:rgba(217,155,60,.6);transform:rotate(-6deg);box-shadow:0 2px 3px rgba(15,76,80,.1)}
.hero-frame figcaption{font-family:'Caveat',cursive;font-size:22px;text-align:center;margin-top:10px;color:var(--sea)}
.stamp{position:absolute;z-index:4;left:-14px;bottom:0;width:116px;height:116px;border:2px dashed var(--coral);border-radius:50%;background:var(--paper);display:grid;place-items:center;text-align:center;transform:rotate(-13deg);box-shadow:3px 4px 0 rgba(15,76,80,.12)}
.stamp b{font-family:'Fraunces',Georgia,serif;font-size:30px;line-height:1;display:block}
.stamp small{font-size:9px;letter-spacing:.1em;text-transform:uppercase;font-weight:700}
.stars{color:var(--gold);letter-spacing:2px;font-size:13px}
.ticker{background:var(--sea);color:#f5ecd7;overflow:hidden;white-space:nowrap;border-top:2px solid var(--ink);border-bottom:2px solid var(--ink);margin-top:58px}
.ticker-track{display:inline-block;padding:9px 0;font-family:'Caveat',cursive;font-size:20px;letter-spacing:.06em;animation:slide 28s linear infinite}
@keyframes slide{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* ---------- Tablero ---------- */
.board{background:#0d3b3e;color:#f5ecd7;padding:26px 0;border-bottom:2px solid var(--ink)}
.board-inner{display:flex;align-items:center;gap:26px;flex-wrap:wrap}
.board .hand{font-size:29px;color:var(--gold);margin:0;transform:rotate(-1deg)}
.board-item{display:flex;align-items:baseline;gap:9px;font-size:12px;letter-spacing:.03em;min-width:210px}
.board-item b{font-weight:700}
.board-item i{flex:1;border-bottom:1px dotted rgba(245,236,215,.45);min-width:26px}
.board .btn{margin-left:auto}

/* ---------- Menú ---------- */
.menu-grid{display:grid;grid-template-columns:1fr 1fr;gap:0 46px}
.tabs{display:flex;gap:24px;border-bottom:1px solid var(--line);margin-bottom:6px}
.tab{border:0;background:none;padding:10px 2px;margin-bottom:-1px;font-family:'Fraunces',Georgia,serif;font-size:17px;color:#6b7c7a;border-bottom:3px solid transparent}
.tab:hover{color:var(--ink)}
.tab.active{color:var(--ink);border-color:var(--coral)}
.dish{display:grid;grid-template-columns:92px 1fr auto;gap:16px;align-items:center;padding:18px 0;border-bottom:1px dashed var(--line)}
.dish-photo{width:92px;height:78px;border:4px solid #fff;box-shadow:2px 3px 0 rgba(15,76,80,.16);transform:rotate(-2deg)}
.dish-photo .photo-label{font-size:10px;white-space:normal;text-align:center;padding:4px 5px;max-width:80px}
.dish-num{font-family:'Caveat',cursive;font-size:16px;color:var(--coral);display:block;line-height:1}
.dish h3{font-family:'Fraunces',Georgia,serif;font-size:20px;margin:3px 0 5px}
.dish p{font-size:12px;line-height:1.5;color:#617370;margin:0}
.dish-right{text-align:right}
.price{font-family:'Fraunces',Georgia,serif;font-size:22px;display:block;white-space:nowrap}
.add-btn{margin-top:8px;width:34px;height:34px;border:2px solid var(--ink);border-radius:2px;background:var(--paper);box-shadow:2px 2px 0 var(--ink);display:grid;place-items:center;color:var(--ink);transition:.15s}
.add-btn:hover{background:var(--coral);color:#fff;transform:translate(-1px,-1px);box-shadow:3px 3px 0 var(--ink)}
.add-btn svg{width:16px;height:16px}

/* ---------- Terraza ---------- */
.terraza{background:var(--paper2);border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
.terraza-grid{display:grid;grid-template-columns:1.05fr .95fr;gap:64px;align-items:center}
.collage{position:relative;height:470px}
.collage .photo{position:absolute;border:8px solid #fff;box-shadow:8px 10px 0 rgba(15,76,80,.14)}
.collage .a{width:64%;height:76%;left:0;top:0;transform:rotate(-2.2deg)}
.collage .b{width:55%;height:62%;right:0;bottom:0;transform:rotate(2.6deg)}
.note{position:absolute;z-index:3;right:6%;top:6%;background:#f6dd93;padding:16px 18px;transform:rotate(4deg);box-shadow:3px 4px 0 rgba(15,76,80,.16);font-family:'Caveat',cursive;font-size:20px;line-height:1.15;max-width:180px}
.note::before{content:'';position:absolute;top:-10px;left:40%;width:64px;height:20px;background:rgba(217,155,60,.6);transform:rotate(-5deg)}
.feature{display:flex;gap:13px;padding:13px 0;border-bottom:1px dashed var(--line)}
.feature-num{font-family:'Caveat',cursive;font-size:20px;color:var(--coral);width:28px;flex:none}
.feature b{display:block;font-family:'Fraunces',Georgia,serif;font-size:17px}
.feature p{font-size:12px;color:#617370;margin:3px 0 0;line-height:1.5}
.busy{margin-top:24px;background:var(--sea);color:#f5ecd7;padding:20px 22px;border:2px solid var(--ink);box-shadow:5px 5px 0 rgba(15,76,80,.2)}
.busy h4{margin:0 0 4px;font-family:'Caveat',cursive;font-size:24px;color:var(--gold)}
.busy>small{font-size:10px;letter-spacing:.12em;text-transform:uppercase;opacity:.75}
.bars{display:flex;align-items:end;gap:8px;height:78px;margin-top:14px}
.bar{flex:1;display:flex;flex-direction:column;align-items:center;gap:6px}
.bar i{display:block;width:100%;height:var(--h);background:rgba(245,236,215,.28);border:1px solid rgba(245,236,215,.35)}
.bar.peak i{background:var(--coral);border-color:var(--coral)}
.bar small{font-family:'Caveat',cursive;font-size:14px}
.busy p{font-size:11px;opacity:.75;margin:12px 0 0}

/* ---------- Galería ---------- */
.gallery-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:26px;margin-top:34px}
.polaroid{background:#fff;padding:10px 10px 6px;border:1px solid var(--line);box-shadow:5px 7px 0 rgba(15,76,80,.12);transform:rotate(var(--r));transition:transform .2s}
.polaroid:hover{transform:rotate(0deg) translateY(-4px)}
.polaroid .photo{aspect-ratio:1/1;cursor:zoom-in}
.polaroid figcaption{font-family:'Caveat',cursive;font-size:19px;text-align:center;color:var(--sea);padding:9px 0 4px}

/* ---------- Opiniones ---------- */
.reviews{background:var(--paper2)}
.reviews-top{display:flex;align-items:center;gap:22px;margin-bottom:30px}
.score-stamp{width:104px;height:104px;flex:none;border:2px solid var(--coral);border-radius:50%;display:grid;place-items:center;transform:rotate(-8deg);background:var(--paper)}
.score-stamp b{font-family:'Fraunces',Georgia,serif;font-size:34px;line-height:1}
.score-stamp small{display:block;font-size:9px;text-transform:uppercase;letter-spacing:.1em;font-weight:700}
.reviews-top p{margin:6px 0 0;font-size:13px;color:#617370}
.review-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:34px}
.review{position:relative;padding-top:30px;border-top:2px solid var(--ink)}
.review::before{content:'“';position:absolute;top:-8px;left:0;font-family:'Fraunces',Georgia,serif;font-size:56px;line-height:1;color:var(--coral)}
.review-photo{width:100%;height:124px;border:5px solid #fff;box-shadow:3px 4px 0 rgba(15,76,80,.16);margin-bottom:14px}
.review:nth-child(1) .review-photo{transform:rotate(-1.6deg)}
.review:nth-child(2) .review-photo{transform:rotate(1.2deg)}
.review:nth-child(3) .review-photo{transform:rotate(-.8deg)}
.review p{font-family:'Caveat',cursive;font-size:21px;line-height:1.3;margin:0 0 16px}
.reviewer{font-size:10px;letter-spacing:.12em;text-transform:uppercase;font-weight:700}
.reviewer small{display:block;font-size:10px;color:#6c7d7a;letter-spacing:.03em;text-transform:none;font-weight:400;margin-top:3px}
.review-cta{display:flex;gap:14px;flex-wrap:wrap;margin-top:34px}

/* ---------- Contacto ---------- */
.contact-grid{display:grid;grid-template-columns:.9fr 1.1fr;gap:60px}
.info-list{margin:24px 0}
.info-item{display:flex;gap:14px;padding:14px 0;border-bottom:1px dashed var(--line)}
.info-item svg{width:19px;height:19px;color:var(--coral);flex:none;margin-top:2px}
.info-item b{display:block;font-size:11px;letter-spacing:.12em;text-transform:uppercase}
.info-item span{font-size:13px;color:#5c6f6e}
.map-card{border:2px solid var(--ink);background:#fff;box-shadow:6px 6px 0 rgba(15,76,80,.16)}
.map-card iframe{width:100%;height:280px;border:0;display:block;filter:grayscale(.25) contrast(.95)}
.map-foot{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;padding:14px 16px;border-top:1px solid var(--line)}
.map-foot small{font-size:11px;color:#617370}
.reserve{margin-top:26px;background:#fff;border:2px solid var(--ink);padding:24px;box-shadow:6px 6px 0 rgba(15,76,80,.16)}
.reserve h3{font-family:'Fraunces',Georgia,serif;font-size:26px;margin:0 0 5px}
.reserve>p{font-size:12px;color:#617370;margin:0 0 18px}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.field{display:flex;flex-direction:column;gap:4px;margin-bottom:14px}
.field label{font-size:10px;letter-spacing:.12em;text-transform:uppercase;font-weight:700}
.field input,.field select,.field textarea{width:100%;border:0;border-bottom:1px solid var(--line);background:transparent;border-radius:0;padding:9px 2px;font-size:14px;color:var(--ink);outline:none}
.field input:focus,.field select:focus,.field textarea:focus{border-color:var(--coral)}
.field textarea{resize:vertical;min-height:60px}
.reserve .btn{width:100%;margin-top:6px}

/* ---------- Footer ---------- */
.footer{background:var(--sea);color:#f5ecd7;padding:54px 0 24px;border-top:2px solid var(--ink)}
.footer-grid{display:flex;justify-content:space-between;gap:30px;flex-wrap:wrap;align-items:start}
.footer .brand-mark{border-color:#f5ecd7}
.footer .brand-name{color:#f5ecd7}
.footer .brand-sub{color:rgba(245,236,215,.65)}
.footer p{font-size:12px;color:rgba(245,236,215,.7);max-width:340px;line-height:1.6}
.footer-links{display:flex;gap:20px;flex-wrap:wrap;font-size:11px;letter-spacing:.1em;text-transform:uppercase;font-weight:700}
.footer-links a{border-bottom:1px dotted rgba(245,236,215,.5)}
.big-word{font-family:'Fraunces',Georgia,serif;font-size:clamp(66px,15vw,178px);line-height:.78;text-align:center;color:transparent;-webkit-text-stroke:1px rgba(245,236,215,.26);letter-spacing:-.05em;margin-top:34px;user-select:none}
.footer-bottom{border-top:1px solid rgba(245,236,215,.18);margin-top:24px;padding-top:16px;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;font-size:11px;color:rgba(245,236,215,.6)}

/* ---------- Carrito ---------- */
.overlay{position:fixed;inset:0;background:rgba(9,42,45,.6);z-index:80;opacity:0;pointer-events:none;transition:opacity .25s}
.overlay.open{opacity:1;pointer-events:auto}
.cart{position:fixed;top:0;right:0;bottom:0;width:min(430px,100%);background:var(--paper);border-left:2px solid var(--ink);z-index:90;transform:translateX(105%);transition:transform .32s cubic-bezier(.2,1,.3,1);display:flex;flex-direction:column}
.cart.open{transform:none}
.cart-head{display:flex;justify-content:space-between;align-items:center;padding:22px;border-bottom:2px solid var(--ink)}
.cart-head h3{font-family:'Fraunces',Georgia,serif;font-size:26px;margin:0}
.cart-head small{display:block;font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:#617370;margin-top:4px}
.cart-body{flex:1;overflow:auto;padding:20px 22px}
.empty{text-align:center;padding:56px 10px;color:#617370}
.empty svg{width:46px;height:46px;color:var(--coral);margin:0 auto 14px}
.empty b{display:block;font-family:'Fraunces',Georgia,serif;font-size:19px;color:var(--ink);margin-bottom:5px}
.empty p{font-size:12px}
.cart-item{display:flex;gap:12px;padding:14px 0;border-bottom:1px dashed var(--line)}
.ci-thumb{width:58px;height:58px;flex:none;border:3px solid #fff;box-shadow:2px 2px 0 rgba(15,76,80,.14)}
.ci-info{flex:1;min-width:0}
.ci-info b{font-size:13px;display:block}
.ci-info small{font-size:11px;color:#617370;display:block}
.qty{display:inline-flex;align-items:center;gap:9px;margin-top:7px;border:1px solid var(--line);background:#fff;padding:2px 5px}
.qty button{width:22px;height:22px;border:0;background:var(--paper2);color:var(--ink);font-weight:700;display:grid;place-items:center}
.qty span{font-size:12px;font-weight:700;min-width:14px;text-align:center}
.ci-price{font-weight:700;font-size:13px;text-align:right;white-space:nowrap}
.ci-remove{border:0;background:none;font-size:10px;color:#617370;text-decoration:underline;margin-top:8px;padding:0}
.cart-options{border-top:2px solid var(--ink);margin-top:10px;padding-top:16px}
.cart-options h4{font-family:'Caveat',cursive;font-size:22px;margin:0 0 10px;color:var(--sea)}
.seg{display:flex;gap:7px;flex-wrap:wrap;margin-bottom:14px}
.seg button{border:1px solid var(--line);background:#fff;padding:7px 10px;font-size:11px;font-weight:700;color:var(--ink)}
.seg button.active{background:var(--coral);border-color:var(--coral);color:#fff;box-shadow:2px 2px 0 var(--ink)}
.cart-foot{border-top:2px solid var(--ink);padding:18px 22px;background:#fff}
.total-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
.total-row span{font-size:11px;text-transform:uppercase;letter-spacing:.1em;font-weight:700}
.total-row b{font-family:'Fraunces',Georgia,serif;font-size:27px}
.cart-foot .btn{width:100%}
.cart-foot small{display:block;text-align:center;font-size:10px;color:#617370;margin-top:9px}

/* ---------- Lightbox / toast ---------- */
.lightbox{position:fixed;inset:0;z-index:100;background:rgba(8,38,41,.95);display:none;align-items:center;justify-content:center;padding:6vh 5vw}
.lightbox.open{display:flex}
.lightbox-img{width:min(980px,100%);height:min(76vh,720px);background-size:contain;background-position:center;background-repeat:no-repeat;border:8px solid #fff;box-shadow:10px 12px 0 rgba(0,0,0,.25)}
.lightbox-close{position:absolute;top:22px;right:26px;width:42px;height:42px;border:2px solid #f5ecd7;background:transparent;color:#f5ecd7;font-size:22px;display:grid;place-items:center}
.toast{position:fixed;left:50%;bottom:26px;transform:translate(-50%,150%);background:var(--ink);color:#f5ecd7;padding:12px 18px;border:2px solid var(--gold);font-size:12px;z-index:120;transition:transform .28s;max-width:90vw;text-align:center}
.toast.show{transform:translate(-50%,0)}

.reveal{opacity:0;transform:translateY(16px);transition:opacity .65s ease,transform .65s ease}
.reveal.visible{opacity:1;transform:none}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}.reveal{opacity:1;transform:none;transition:none}.ticker-track{animation:none}}

@media(max-width:980px){
.hero-grid{gap:34px}
.menu-grid{grid-template-columns:1fr}
.terraza-grid,.contact-grid{grid-template-columns:1fr;gap:40px}
.review-grid{grid-template-columns:1fr}
.gallery-grid{grid-template-columns:1fr 1fr}
.board .btn{margin-left:0}
}
@media(max-width:760px){
.section{padding:64px 0}
.topbar{font-size:9px}
.nav{position:absolute;top:72px;left:16px;right:16px;flex-direction:column;align-items:stretch;gap:0;background:var(--paper);border:2px solid var(--ink);box-shadow:5px 5px 0 rgba(15,76,80,.2);padding:8px 14px;display:none}
.nav.open{display:flex}
.nav a{padding:11px 4px;border-bottom:1px dashed var(--line)}
.nav-toggle{display:grid}
.header-cta .btn{display:none}
.hero{padding-top:42px}
.hero-grid{grid-template-columns:1fr;min-height:0;gap:40px}
.hero-visual{max-width:480px;margin:0 auto;width:100%}
.ticker{margin-top:44px}
.collage{height:390px}
.gallery-grid{gap:18px}
.form-row{grid-template-columns:1fr;gap:0}
}
@media(max-width:460px){
.collage{height:340px}
.note{font-size:16px;padding:11px 12px;max-width:140px}
.gallery-grid{grid-template-columns:1fr}
.hero-meta{gap:10px}
}
</style>
</head>
<body>

<div class='topbar'>
  <div class='wrap'>
    <span>Abtao 580 · Iquitos 16001</span>
    <span>Abierto · cierra a las 11 p.m. · <a href='tel:+51945149333'>945 149 333</a></span>
  </div>
</div>

<header class='header'>
  <div class='wrap header-inner'>
    <a class='brand' href='#inicio'>
      <span class='brand-mark'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='1.7' stroke-linecap='round' stroke-linejoin='round'><path d='M2.5 12c3-4 7-6 12-6s7 2 7 6-2 6-7 6-9-2-12-6Z'/><path d='M17 9.5v5M14.5 12h5'/><circle cx='8.5' cy='10.5' r='1' fill='currentColor' stroke='none'/></svg></span>
      <span><span class='brand-name'>El Caimito</span><span class='brand-sub'>Cevichería · Restobar</span></span>
    </a>
    <nav class='nav' id='nav'>
      <a href='#inicio'>Inicio</a><a href='#menu'>Menú</a><a href='#terraza'>Terraza</a><a href='#galeria'>Galería</a><a href='#opiniones'>Opiniones</a><a href='#contacto'>Contacto</a>
    </nav>
    <div class='header-cta'>
      <button class='cart-btn' id='cartBtn' aria-label='Ver pedido'>
        <svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='1.8' stroke-linecap='round'><circle cx='9' cy='20' r='1.4'/><circle cx='18' cy='20' r='1.4'/><path d='M2 3h2.2l2.3 12.2a2 2 0 0 0 2 1.6h8.7a2 2 0 0 0 2-1.6L21 7H5.2'/></svg>
        <span class='cart-count' id='cartCount' hidden>0</span>
      </button>
      <a class='btn btn-primary btn-sm' href='https://wa.me/51945149333?text=Hola%20El%20Caimito%2C%20quisiera%20ver%20el%20men%C3%BA' target='_blank' rel='noopener'>Pedir por WhatsApp</a>
      <button class='nav-toggle' id='navToggle' aria-label='Abrir menú'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round'><path d='M4 7h16M4 12h16M4 17h16'/></svg></button>
    </div>
  </div>
</header>

<main>
<section class='hero' id='inicio'>
  <div class='wrap hero-grid'>
    <div class='hero-copy reveal'>
      <div class='kicker'>Terraza · Cevichería · Iquitos</div>
      <h1>El <span class='brush'>Caimito</span></h1>
      <span class='hand'>sazón amazónica, corazón iquiteño</span>
      <p class='hero-desc'>Saborea ceviches frescos y clásicos de la Amazonía peruana. Disfruta nuestra cocina iquiteña en la terraza abierta del tercer piso.</p>
      <div class='hero-actions'>
        <button class='btn btn-primary' data-open-cart>Armar mi pedido</button>
        <a class='btn' href='#menu'>Ver menú</a>
      </div>
      <div class='hero-meta'>
        <span>Abtao 580</span><span>Cierra 11 p.m.</span><span>Consumo en el lugar y para llevar</span>
      </div>
    </div>
    <div class='hero-visual reveal'>
      <figure class='hero-frame'>
        <div class='photo' data-image='hero' data-label='Ceviche amazónico'><span class='photo-label'>Ceviche amazónico</span></div>
        <figcaption>de Abtao pa’l mundo</figcaption>
      </figure>
      <div class='stamp'><div><span class='stars'>★★★★★</span><b>4.1</b><small>7 opiniones</small></div></div>
    </div>
  </div>
  <div class='ticker'><div class='ticker-track'><span>Ceviche fresco · Terraza · Ají a tu gusto · Bien servido · Iquitos · Ceviche fresco · Terraza · Ají a tu gusto · Bien servido · Iquitos · </span><span>Ceviche fresco · Terraza · Ají a tu gusto · Bien servido · Iquitos · Ceviche fresco · Terraza · Ají a tu gusto · Bien servido · Iquitos · </span></div></div>
</section>

<div class='board'>
  <div class='wrap board-inner'>
    <h3 class='hand'>Sabor de nuestra Amazonía</h3>
    <div class='board-item'><b>Ceviche de corvina</b><i></i><b>S/. 32</b></div>
    <div class='board-item'><b>Juane tradicional</b><i></i><b>S/. 25</b></div>
    <a class='btn btn-sm' href='#menu'>Ver carta completa</a>
  </div>
</div>

<section class='section' id='menu'>
  <div class='wrap'>
    <div class='section-head reveal'>
      <span class='eyebrow'>La carta</span>
      <h2>Sabores de la Amazonía</h2>
      <p>Una carta inspirada en la cocina peruana amazónica: pescado fresco, juane, tacacho, cecina y bebidas de frutas regionales.</p>
    </div>
    <div class='tabs reveal' id='tabs'></div>
    <div class='menu-grid' id='menuGrid'></div>
  </div>
</section>

<section class='section terraza' id='terraza'>
  <div class='wrap terraza-grid'>
    <div class='collage reveal'>
      <div class='photo a' data-image='terraza' data-label='Terraza en el tercer piso'><span class='photo-label'>Terraza en el tercer piso</span></div>
      <div class='photo b' data-image='gal1' data-label='Ambiente de la terraza'><span class='photo-label'>Ambiente de la terraza</span></div>
      <div class='note'>Aquí se come rico y se está a gusto.</div>
    </div>
    <div class='reveal'>
      <span class='eyebrow'>El lugar</span>
      <h2 style='font-family:Fraunces,Georgia,serif;font-size:clamp(32px,4vw,48px);line-height:1.05;margin:10px 0 12px'>Nuestra terraza está en el tercer piso</h2>
      <p style='font-size:14px;line-height:1.7;color:#5c6f6e;margin:0 0 16px'>El Caimito ocupa un edificio de tres pisos. En el tercer nivel está nuestro restaurante: una terraza elevada, abierta y rodeada del ambiente tropical de Iquitos. No es un barco ni un restaurante flotante.</p>
      <div class='feature'><span class='feature-num'>01</span><div><b>Restaurante en el tercer nivel</b><p>Un espacio elevado dentro de un edificio urbano de tres pisos.</p></div></div>
      <div class='feature'><span class='feature-num'>02</span><div><b>Terraza abierta</b><p>Mesas al aire libre, plantas tropicales y ambiente iquiteño.</p></div></div>
      <div class='feature'><span class='feature-num'>03</span><div><b>Sazón amazónica</b><p>Platos peruanos regionales y bebidas de frutas de la selva.</p></div></div>
      <div class='busy'>
        <h4>Se llena los sábados</h4><small>Horarios de mayor concurrencia</small>
        <div class='bars'>
          <div class='bar'><i style='--h:22%'></i><small>6a</small></div>
          <div class='bar'><i style='--h:38%'></i><small>9a</small></div>
          <div class='bar peak'><i style='--h:74%'></i><small>12p</small></div>
          <div class='bar peak'><i style='--h:93%'></i><small>3p</small></div>
          <div class='bar peak'><i style='--h:80%'></i><small>6p</small></div>
          <div class='bar'><i style='--h:56%'></i><small>9p</small></div>
        </div>
        <p>Datos de la ficha de Google. Reserva si vienes en fin de semana.</p>
      </div>
    </div>
  </div>
</section>

<section class='section' id='galeria'>
  <div class='wrap'>
    <div class='section-head reveal'>
      <span class='eyebrow'>Del local</span>
      <h2>Así se ve el Caimito</h2>
      <p>Un vistazo a la terraza, los platos y el día a día. Haz clic en cualquier foto para ampliarla.</p>
    </div>
    <div class='gallery-grid reveal' id='galleryGrid'></div>
  </div>
</section>

<section class='section reviews' id='opiniones'>
  <div class='wrap'>
    <div class='section-head reveal'>
      <span class='eyebrow'>De boca en boca</span>
      <h2>Lo que dicen</h2>
    </div>
    <div class='reviews-top reveal'>
      <div class='score-stamp'><div><span class='stars'>★★★★★</span><b>4.1</b><small>de 5</small></div></div>
      <div><b style='font-size:14px;letter-spacing:.06em'>7 opiniones en Google</b><p>Servicio bien valorado y buena relación precio–sabor.</p></div>
    </div>
    <div class='review-grid'>
      <div class='review reveal'><div class='review-photo photo' data-image='rev1'></div><p>«La gente de Iquitos siempre es muy atenta y amable, por ello el servicio se lleva una alta puntuación.»</p><div class='reviewer'>Îиşøмиïå<small>Local Guide · 92 opiniones</small></div></div>
      <div class='review reveal'><div class='review-photo photo' data-image='rev2'></div><p>«El refresco y el ají no estuvieron a mi agrado, pero el plato de fondo estuvo muy bueno.»</p><div class='reviewer'>Jorge Flores Villar<small>Local Guide · 129 opiniones</small></div></div>
      <div class='review reveal'><div class='review-photo photo' data-image='rev3'></div><p>«Recomendado, las 3B: bueno, bonito y el precio va con la comida, bien servido.»</p><div class='reviewer'>Linda Valeria Vásquez Torres<small>Local Guide · 33 opiniones</small></div></div>
    </div>
    <div class='review-cta reveal'>
      <a class='btn' href='https://www.google.com/maps/search/?api=1&amp;query=Terraza+Restobar+Cevicheria+El+Caimito+Abtao+580+Iquitos' target='_blank' rel='noopener'>Ver opiniones en Google</a>
      <button class='btn' data-share>Compartir</button>
    </div>
  </div>
</section>

<section class='section contact' id='contacto'>
  <div class='wrap contact-grid'>
    <div class='reveal'>
      <span class='eyebrow'>Dónde estamos</span>
      <h2 style='font-family:Fraunces,Georgia,serif;font-size:clamp(32px,4vw,48px);margin:10px 0 0'>Ven al Caimito</h2>
      <div class='info-list'>
        <div class='info-item'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='1.8'><path d='M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11Z'/><circle cx='12' cy='10' r='2.5'/></svg><div><b>Dirección</b><span>Abtao 580, Iquitos 16001 · Perú</span></div></div>
        <div class='info-item'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='1.8'><path d='M5 4h4l2 5-2.5 1.5a12 12 0 0 0 5 5L15 13l5 2v4a2 2 0 0 1-2 2A16 16 0 0 1 3 6a2 2 0 0 1 2-2Z'/></svg><div><b>Teléfono y WhatsApp</b><span>945 149 333</span></div></div>
        <div class='info-item'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='1.8'><rect x='3' y='5' width='18' height='16' rx='1'/><path d='M3 10h18M8 3v4M16 3v4'/></svg><div><b>Horario</b><span>Abierto · cierra a las 11 p.m.</span></div></div>
        <div class='info-item'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='1.8'><circle cx='12' cy='12' r='9'/><path d='M3 12h18M12 3a15 15 0 0 1 0 18M12 3a15 15 0 0 0 0 18'/></svg><div><b>Plus code</b><span>6PVX+32 Iquitos</span></div></div>
      </div>
      <button class='btn btn-sm' data-copy>Copiar número</button>
    </div>
    <div class='reveal'>
      <div class='map-card'>
        <iframe title='Mapa del Caimito en Iquitos' src='https://www.google.com/maps?q=6PVX%2B32%20Iquitos&amp;output=embed' loading='lazy' referrerpolicy='no-referrer-when-downgrade'></iframe>
        <div class='map-foot'><small>Abtao 580 · 6PVX+32 Iquitos</small><a class='btn btn-sm' href='https://www.google.com/maps/dir/?api=1&amp;destination=6PVX%2B32+Iquitos' target='_blank' rel='noopener'>Cómo llegar</a></div>
      </div>
      <form class='reserve' id='reserveForm'>
        <h3>Reserva tu mesa</h3>
        <p>Te confirmamos por WhatsApp. Recomendable los sábados.</p>
        <div class='form-row'>
          <div class='field'><label for='rName'>Nombre</label><input id='rName' required placeholder='Tu nombre'></div>
          <div class='field'><label for='rPeople'>Personas</label><select id='rPeople'><option>1</option><option selected>2</option><option>3</option><option>4</option><option>5</option><option>6+</option></select></div>
        </div>
        <div class='form-row'>
          <div class='field'><label for='rDate'>Fecha</label><input id='rDate' type='date' required></div>
          <div class='field'><label for='rTime'>Hora</label><input id='rTime' type='time' value='13:00' required></div>
        </div>
        <div class='field'><label for='rNote'>Observaciones</label><textarea id='rNote' placeholder='Ej. mesa en terraza, ají suave...'></textarea></div>
        <button class='btn btn-primary' type='submit'>Reservar por WhatsApp</button>
      </form>
    </div>
  </div>
</section>
</main>

<footer class='footer'>
  <div class='wrap footer-grid'>
    <div>
      <a class='brand' href='#inicio'>
        <span class='brand-mark'><svg viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='1.7' stroke-linecap='round'><path d='M2.5 12c3-4 7-6 12-6s7 2 7 6-2 6-7 6-9-2-12-6Z'/><path d='M17 9.5v5M14.5 12h5'/><circle cx='8.5' cy='10.5' r='1' fill='currentColor' stroke='none'/></svg></span>
        <span><span class='brand-name'>El Caimito</span><span class='brand-sub'>Cevichería · Restobar</span></span>
      </a>
      <p>Ceviche, terraza y sazón iquiteña. Abtao 580, Iquitos. Cerramos a las 11 p.m.</p>
    </div>
    <div class='footer-links'>
      <a href='#menu'>Menú</a><a href='#terraza'>Terraza</a><a href='#galeria'>Galería</a><a href='#opiniones'>Opiniones</a><a href='https://wa.me/51945149333' target='_blank' rel='noopener'>WhatsApp</a><a href='https://www.google.com/maps/search/?api=1&amp;query=6PVX%2B32+Iquitos' target='_blank' rel='noopener'>Mapa</a>
    </div>
  </div>
  <div class='big-word'>EL CAIMITO</div>
  <div class='wrap footer-bottom'><span>© 2026 Terraza Restobar Cevichería El Caimito · Iquitos, Perú</span><span>Abtao 580 · 945 149 333</span></div>
</footer>

<div class='overlay' id='overlay'></div>
<aside class='cart' id='cart' aria-label='Tu pedido'>
  <div class='cart-head'><div><h3>Tu pedido</h3><small>El Caimito · Iquitos</small></div><button class='icon-btn' id='closeCart' aria-label='Cerrar'>✕</button></div>
  <div class='cart-body' id='cartBody'></div>
  <div class='cart-foot'>
    <div class='total-row'><span>Total estimado</span><b id='cartTotal'>S/. 0</b></div>
    <button class='btn btn-primary' id='checkout'>Enviar pedido por WhatsApp</button>
    <small>Confirmamos disponibilidad y tiempo de atención.</small>
  </div>
</aside>

<div class='lightbox' id='lightbox'><button class='lightbox-close' id='lightboxClose' aria-label='Cerrar foto'>×</button><div class='lightbox-img' id='lightboxImg'></div></div>
<div class='toast' id='toast' role='status' aria-live='polite'></div>

<script type='application/ld+json'>
{"@context":"https://schema.org","@type":"Restaurant","name":"Terraza Restobar Cevichería El Caimito","address":{"@type":"PostalAddress","streetAddress":"Abtao 580","addressLocality":"Iquitos","postalCode":"16001","addressCountry":"PE"},"telephone":"+51 945 149 333","priceRange":"$$","aggregateRating":{"@type":"AggregateRating","ratingValue":"4.1","reviewCount":"7"}}
</script>

<script>
/* Fotografías locales del proyecto: carpeta imagenes/ */
const PHONE = '51945149333';
const PHONE_TEXT = '945 149 333';
const IMAGES = {
  hero:'imagenes/ceviche-amazonico.jpg', terraza:'imagenes/terraza-tercer-piso.jpg',
  ceviche:'imagenes/ceviche-amazonico.jpg', mixto:'imagenes/ceviche-amazonico.jpg',
  chicharron:'imagenes/juane.jpg', arroz:'imagenes/juane.jpg',
  sudado:'imagenes/ceviche-amazonico.jpg', refresco:'imagenes/bebidas-amazonicas.jpg',
  cerveza:'imagenes/bebidas-amazonicas.jpg', juane:'imagenes/juane.jpg',
  gal1:'imagenes/terraza-interior.jpg', gal2:'imagenes/ceviche-amazonico.jpg',
  gal3:'imagenes/juane.jpg', gal4:'imagenes/terraza-tercer-piso.jpg',
  gal5:'imagenes/bebidas-amazonicas.jpg', gal6:'imagenes/ceviche-amazonico.jpg',
  rev1:'imagenes/terraza-interior.jpg', rev2:'imagenes/ceviche-amazonico.jpg', rev3:'imagenes/juane.jpg'
};
const MENU = [
  {id:'ceviche',name:'Ceviche amazónico',cat:'Ceviches',desc:'Pescado fresco, limón, cebolla roja, ají charapita y acompañamiento crocante.',price:32,img:'ceviche',label:'Ceviche amazónico'},
  {id:'mixto',name:'Ceviche mixto',cat:'Ceviches',desc:'Pescado y frutos del mar, con leche de tigre y guarnición.',price:38,img:'mixto',label:'Ceviche mixto'},
  {id:'chicharron',name:'Juane tradicional',cat:'Platos amazónicos',desc:'Arroz sazonado con gallina y especias, envuelto en hoja de bijao.',price:25,img:'juane',label:'Juane'},
  {id:'arroz',name:'Tacacho con cecina',cat:'Platos amazónicos',desc:'Plátano verde majado con manteca, acompañado de cecina regional.',price:30,img:'juane',label:'Tacacho y cecina'},
  {id:'sudado',name:'Patarashca de pescado',cat:'Platos amazónicos',desc:'Pescado sazonado con hierbas y envuelto en hoja, al estilo amazónico.',price:34,img:'ceviche',label:'Pescado amazónico'},
  {id:'refresco',name:'Refresco de chicha morada',cat:'Bebidas',desc:'Bebida tradicional peruana, dulce y refrescante, preparada a base de maíz morado.',price:12,img:'refresco',label:'Chicha morada'},
  {id:'cerveza',name:'Refrescos naturales',cat:'Bebidas',desc:'Bebidas naturales y refrescantes para acompañar tus platos.',price:12,img:'cerveza',label:'Naturales'}
];
const GALLERY = [
  {img:'gal1',label:'Terraza en el tercer piso',r:'-2deg'},{img:'gal2',label:'Ceviche amazónico',r:'1.5deg'},
  {img:'gal3',label:'Juane tradicional',r:'-1deg'},{img:'gal4',label:'Edificio de tres pisos',r:'2deg'},
  {img:'gal5',label:'Bebidas amazónicas',r:'-1.5deg'},{img:'gal6',label:'Sabor de Iquitos',r:'1deg'}
];
const ICON_PLUS = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>';
const money = n => 'S/. ' + n.toFixed(2).replace('.00','');

function applyImages(){
  document.querySelectorAll('[data-image]').forEach(el=>{
    const url = IMAGES[el.dataset.image];
    if(url){ el.style.backgroundImage = 'url(' + JSON.stringify(url) + ')'; el.classList.add('has-image'); }
    else { el.style.backgroundImage = ''; el.classList.remove('has-image'); }
  });
}
function photoHTML(key,label,cls){
  return '<div class="photo ' + (cls||'') + '" data-image="' + key + '"><span class="photo-label">' + label + '</span></div>';
}

let activeCat = 'Todos';
const tabs = document.getElementById('tabs');
const menuGrid = document.getElementById('menuGrid');
function renderTabs(){
  const cats = ['Todos'].concat(Array.from(new Set(MENU.map(d=>d.cat))));
  tabs.innerHTML = cats.map(c=>'<button class="tab' + (c===activeCat?' active':'') + '" data-cat="' + c + '">' + c + '</button>').join('');
}
function renderMenu(){
  const list = activeCat==='Todos' ? MENU : MENU.filter(d=>d.cat===activeCat);
  menuGrid.innerHTML = list.map((d,i)=>
    '<article class="dish reveal visible">' +
      photoHTML(d.img,d.label,'dish-photo') +
      '<div><span class="dish-num">' + String(i+1).padStart(2,'0') + '</span><h3>' + d.name + '</h3><p>' + d.desc + '</p></div>' +
      '<div class="dish-right"><span class="price">' + money(d.price) + '</span>' +
        '<button class="add-btn" data-add="' + d.id + '" aria-label="Agregar ' + d.name + '">' + ICON_PLUS + '</button></div>' +
    '</article>'
  ).join('');
  applyImages();
}
tabs.addEventListener('click',e=>{
  const b = e.target.closest('[data-cat]'); if(!b) return;
  activeCat = b.dataset.cat; renderTabs(); renderMenu();
});

const galleryGrid = document.getElementById('galleryGrid');
galleryGrid.innerHTML = GALLERY.map(g=>
  '<figure class="polaroid" style="--r:' + g.r + '" data-view="' + g.img + '">' +
    photoHTML(g.img,g.label) + '<figcaption>' + g.label + '</figcaption></figure>'
).join('');
applyImages();

let cart = {}, mode = 'Consumo en el lugar', ají = 'Normal';
const cartEl = document.getElementById('cart'), overlay = document.getElementById('overlay');
const cartBody = document.getElementById('cartBody'), cartCount = document.getElementById('cartCount');
const cartTotal = document.getElementById('cartTotal');
const cartItems = () => Object.keys(cart).map(id=>({dish:MENU.find(d=>d.id===id),qty:cart[id]})).filter(i=>i.dish);
const count = () => cartItems().reduce((s,i)=>s+i.qty,0);
const total = () => cartItems().reduce((s,i)=>s+i.dish.price*i.qty,0);

function renderCart(){
  const items = cartItems();
  if(!items.length){
    cartBody.innerHTML = '<div class="empty"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><circle cx="9" cy="20" r="1.4"/><circle cx="18" cy="20" r="1.4"/><path d="M2 3h2.2l2.3 12.2a2 2 0 0 0 2 1.6h8.7a2 2 0 0 0 2-1.6L21 7H5.2"/></svg><b>Aún no hay platos</b><p>Agrega algo rico desde la carta.</p></div>' +
      '<div class="cart-options"><h4>Tu pedido</h4><p style="font-size:11px;color:#617370;margin:0">Al agregar platos podrás elegir modalidad y ají.</p></div>';
  } else {
    cartBody.innerHTML = items.map(i=>
      '<div class="cart-item"><div class="ci-thumb photo" data-image="' + i.dish.img + '"></div>' +
        '<div class="ci-info"><b>' + i.dish.name + '</b><small>' + money(i.dish.price) + ' c/u</small>' +
          '<div class="qty"><button data-dec="' + i.dish.id + '" aria-label="Quitar uno">−</button><span>' + i.qty + '</span><button data-inc="' + i.dish.id + '" aria-label="Agregar uno">+</button></div></div>' +
        '<div><div class="ci-price">' + money(i.dish.price*i.qty) + '</div><button class="ci-remove" data-remove="' + i.dish.id + '">Quitar</button></div></div>'
    ).join('') +
      '<div class="cart-options"><h4>Modalidad</h4><div class="seg" id="segMode">' +
        ['Consumo en el lugar','Para llevar'].map(m=>'<button data-mode="' + m + '" class="' + (m===mode?'active':'') + '">' + m + '</button>').join('') +
      '</div><h4>Ají</h4><div class="seg" id="segAji">' +
        ['Aparte','Suave','Normal','Picante'].map(a=>'<button data-aji="' + a + '" class="' + (a===ají?'active':'') + '">' + a + '</button>').join('') +
      '</div></div>';
  }
  const n = count();
  cartCount.hidden = n===0; cartCount.textContent = n;
  cartTotal.textContent = money(total());
  const btn = document.getElementById('checkout');
  btn.disabled = n===0; btn.style.opacity = n===0 ? '.5' : '1';
  applyImages();
}
function openCart(){ cartEl.classList.add('open'); overlay.classList.add('open'); document.body.style.overflow='hidden'; renderCart(); }
function closeCart(){ cartEl.classList.remove('open'); overlay.classList.remove('open'); document.body.style.overflow=''; }
document.getElementById('cartBtn').addEventListener('click',openCart);
document.getElementById('closeCart').addEventListener('click',closeCart);
overlay.addEventListener('click',()=>{ closeCart(); closeLightbox(); });
document.querySelectorAll('[data-open-cart]').forEach(b=>b.addEventListener('click',openCart));
document.addEventListener('keydown',e=>{ if(e.key==='Escape'){ closeCart(); closeLightbox(); } });

menuGrid.addEventListener('click',e=>{
  const b = e.target.closest('[data-add]'); if(!b) return;
  cart[b.dataset.add] = (cart[b.dataset.add]||0)+1;
  renderCart(); showToast('Agregado al pedido');
});
cartBody.addEventListener('click',e=>{
  const inc=e.target.closest('[data-inc]'), dec=e.target.closest('[data-dec]'), del=e.target.closest('[data-remove]');
  const md=e.target.closest('[data-mode]'), aj=e.target.closest('[data-aji]');
  if(inc){ cart[inc.dataset.inc]++; renderCart(); }
  else if(dec){ const id=dec.dataset.dec; cart[id]--; if(cart[id]<=0) delete cart[id]; renderCart(); }
  else if(del){ delete cart[del.dataset.remove]; renderCart(); }
  else if(md){ mode=md.dataset.mode; renderCart(); }
  else if(aj){ ají=aj.dataset.aji; renderCart(); }
});
document.getElementById('checkout').addEventListener('click',()=>{
  const items = cartItems(); if(!items.length) return;
  const nl = String.fromCharCode(10);
  const lines = ['Hola El Caimito! Quiero hacer un pedido:'].concat(
    items.map(i=>'• ' + i.qty + ' x ' + i.dish.name + ' — ' + money(i.dish.price*i.qty)),
    ['Total: ' + money(total()), 'Modalidad: ' + mode, 'Ají: ' + ají, 'Gracias!']
  );
  window.open('https://wa.me/' + PHONE + '?text=' + encodeURIComponent(lines.join(nl)),'_blank','noopener');
  showToast('Abriendo WhatsApp con tu pedido');
});

const dateInput = document.getElementById('rDate');
dateInput.min = new Date().toISOString().split('T')[0];
document.getElementById('reserveForm').addEventListener('submit',e=>{
  e.preventDefault();
  const nl = String.fromCharCode(10);
  const lines = ['Hola El Caimito! Quiero reservar mesa:',
    'Nombre: ' + document.getElementById('rName').value,
    'Personas: ' + document.getElementById('rPeople').value,
    'Fecha: ' + dateInput.value,
    'Hora: ' + document.getElementById('rTime').value,
    'Observaciones: ' + (document.getElementById('rNote').value || 'Ninguna')];
  window.open('https://wa.me/' + PHONE + '?text=' + encodeURIComponent(lines.join(nl)),'_blank','noopener');
  showToast('Reserva enviada por WhatsApp');
});

const lightbox = document.getElementById('lightbox'), lightboxImg = document.getElementById('lightboxImg');
galleryGrid.addEventListener('click',e=>{
  const t = e.target.closest('[data-view]'); if(!t) return;
  const url = IMAGES[t.dataset.view];
  if(!url){ showToast('Falta la foto ' + t.dataset.view + ' en IMAGES'); return; }
  lightboxImg.style.backgroundImage = 'url(' + JSON.stringify(url) + ')';
  lightbox.classList.add('open');
});
function closeLightbox(){ lightbox.classList.remove('open'); }
document.getElementById('lightboxClose').addEventListener('click',closeLightbox);
lightbox.addEventListener('click',e=>{ if(e.target===lightbox) closeLightbox(); });

let toastTimer;
function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  clearTimeout(toastTimer); toastTimer = setTimeout(()=>t.classList.remove('show'),2600);
}
document.querySelector('[data-copy]').addEventListener('click',async()=>{
  try{ await navigator.clipboard.writeText(PHONE_TEXT); showToast('Número copiado: ' + PHONE_TEXT); }
  catch(e){ showToast('El número es ' + PHONE_TEXT); }
});
document.querySelector('[data-share]').addEventListener('click',async()=>{
  const data = {title:'El Caimito · Iquitos',text:'Ceviche y terraza en Abtao 580, Iquitos',url:location.href};
  try{
    if(navigator.share) await navigator.share(data);
    else { await navigator.clipboard.writeText(location.href); showToast('Enlace copiado'); }
  }catch(e){}
});

const navToggle = document.getElementById('navToggle');
navToggle.addEventListener('click',()=>document.getElementById('nav').classList.toggle('open'));
document.querySelectorAll('#nav a').forEach(a=>a.addEventListener('click',()=>document.getElementById('nav').classList.remove('open')));
const observer = new IntersectionObserver(entries=>{
  entries.forEach(en=>{ if(en.isIntersecting){ en.target.classList.add('visible'); observer.unobserve(en.target); } });
},{threshold:.1});
document.querySelectorAll('.reveal:not(.visible)').forEach(el=>observer.observe(el));
const ids = ['inicio','menu','terraza','galeria','opiniones','contacto'];
const navObserver = new IntersectionObserver(entries=>{
  entries.forEach(en=>{ if(en.isIntersecting) document.querySelectorAll('#nav a').forEach(a=>a.classList.toggle('active',a.getAttribute('href')==='#' + en.target.id)); });
},{rootMargin:'-45% 0px -50% 0px'});
ids.forEach(id=>{ const s=document.getElementById(id); if(s) navObserver.observe(s); });

renderTabs(); renderMenu(); renderCart(); applyImages();
</script>
</body>
</html>
