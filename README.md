<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Navas & Saffrin — 10 May 2026</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@400;700;900&family=Cinzel:wght@400;500;600&family=IM+Fell+English:ital@0;1&family=Amiri:ital,wght@0,400;0,700;1,400&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&display=swap" rel="stylesheet">
<style>
:root{
  --ivory:#fdf8f0;
  --cream:#f9f2e5;
  --parchment:#f2e8d5;
  --gold:#b8963e;
  --gold-light:#d4af6a;
  --gold-pale:#eddcb0;
  --emerald:#1a5c45;
  --emerald-mid:#2a7a5c;
  --emerald-light:#3d9970;
  --emerald-pale:#c8e6da;
  --rose:#c4707a;
  --rose-light:#e8a0aa;
  --dark:#1a120a;
  --text:#3d2a1a;
  --text-mid:#6b4f35;
  --text-light:#9a7a5a;
  --shadow:rgba(26,18,10,0.15);
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth;overflow-x:hidden}
body{
  background:var(--ivory);
  font-family:'Cormorant Garamond',serif;
  color:var(--text);
  cursor:none;
  overflow-x:hidden;
}

/* ===== CUSTOM CURSOR ===== */
#cursor{
  position:fixed;width:12px;height:12px;
  background:var(--gold);border-radius:50%;
  pointer-events:none;z-index:99999;
  transform:translate(-50%,-50%);
  transition:transform 0.1s ease,width 0.3s,height 0.3s,background 0.3s;
  mix-blend-mode:multiply;
}
#cursor-ring{
  position:fixed;width:40px;height:40px;
  border:1.5px solid var(--gold);border-radius:50%;
  pointer-events:none;z-index:99998;
  transform:translate(-50%,-50%);
  transition:transform 0.08s ease,width 0.4s,height 0.4s,border-color 0.3s;
  opacity:0.6;
}
body:hover #cursor{opacity:1}

/* ===== NOISE TEXTURE OVERLAY ===== */
body::before{
  content:'';position:fixed;inset:0;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events:none;z-index:9990;opacity:0.4;
}

/* ===== LOADER ===== */
#loader{
  position:fixed;inset:0;
  background:var(--dark);
  display:flex;flex-direction:column;
  align-items:center;justify-content:center;
  z-index:99990;
  transition:opacity 1.2s ease,visibility 1.2s;
}
#loader.out{opacity:0;visibility:hidden}
.loader-arabic{
  font-family:'Amiri',serif;
  font-size:clamp(1.6rem,4vw,2.8rem);
  color:var(--gold-light);
  opacity:0;animation:fadeUp 1s ease 0.4s forwards;
  letter-spacing:0.05em;
}
.loader-bar{
  width:180px;height:1px;
  background:rgba(212,175,106,0.2);
  margin:28px auto 0;
  position:relative;overflow:hidden;
  opacity:0;animation:fadeUp 1s ease 0.8s forwards;
}
.loader-bar::after{
  content:'';position:absolute;top:0;left:-100%;
  width:100%;height:100%;
  background:linear-gradient(90deg,transparent,var(--gold-light),transparent);
  animation:barSweep 1.8s ease 1.2s infinite;
}
.loader-name{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(1.2rem,3vw,2rem);
  color:rgba(212,175,106,0.7);
  margin-top:20px;
  opacity:0;animation:fadeUp 1s ease 1s forwards;
  letter-spacing:0.15em;
}
@keyframes barSweep{0%{left:-100%}100%{left:100%}}
@keyframes fadeUp{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}

/* ===== ART NOUVEAU SVG BORDER (decorative frame) ===== */
.art-frame{
  position:absolute;inset:0;pointer-events:none;
  overflow:hidden;
}

/* ===== SECTION BASE ===== */
section{
  min-height:100vh;
  position:relative;
  overflow:hidden;
  display:flex;flex-direction:column;
  align-items:center;justify-content:center;
}

/* ===== HERO ===== */
#hero{
  background:var(--ivory);
  min-height:100vh;
}
.hero-bg-pattern{
  position:absolute;inset:0;
  background:
    radial-gradient(ellipse 80% 60% at 20% 50%,rgba(168,210,190,0.18) 0%,transparent 70%),
    radial-gradient(ellipse 60% 80% at 80% 30%,rgba(184,150,62,0.1) 0%,transparent 70%),
    radial-gradient(ellipse 50% 50% at 50% 100%,rgba(196,112,122,0.08) 0%,transparent 70%);
}

/* Particles canvas */
#particleCanvas{
  position:absolute;inset:0;
  pointer-events:none;z-index:1;
}

.hero-inner{
  position:relative;z-index:5;
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:0;
  width:100%;max-width:1100px;
  padding:0 40px;
  align-items:center;
  min-height:100vh;
}
@media(max-width:768px){
  .hero-inner{
    grid-template-columns:1fr;
    padding:80px 24px 60px;
    text-align:center;
    min-height:auto;
  }
  .hero-image-col{order:2;margin-top:0;}
  .hero-text-col{order:1;}
}

.hero-text-col{
  padding:80px 40px 80px 0;
}
@media(max-width:768px){
  .hero-text-col{padding:40px 16px 20px;width:100%;}
}
.hero-tag{
  display:inline-block;
  font-family:'Cinzel',serif;
  font-size:0.65rem;letter-spacing:0.35em;
  text-transform:uppercase;
  color:var(--gold);
  border:1px solid var(--gold-pale);
  padding:6px 18px;
  margin-bottom:28px;
  opacity:0;
  animation:fadeUp 1s ease 2.6s forwards;
}
.hero-bismillah{
  font-family:'Amiri',serif;
  font-size:clamp(1.4rem,2.5vw,2rem);
  color:var(--emerald);
  line-height:1.6;
  margin-bottom:20px;
  opacity:0;animation:fadeUp 1s ease 2.8s forwards;
}
.hero-names{
  opacity:0;animation:fadeUp 1.2s ease 3s forwards;
}
.h-groom{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(3rem,6vw,5.5rem);
  color:var(--emerald);
  line-height:0.95;
  display:block;
  text-shadow:0 4px 24px rgba(26,92,69,0.15);
}
.h-amp{
  font-family:'IM Fell English',serif;
  font-style:italic;
  font-size:clamp(2rem,4vw,3.5rem);
  color:var(--gold);
  display:block;
  margin:4px 0;
  line-height:1;
}
.h-bride{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(3rem,6vw,5.5rem);
  color:var(--emerald);
  line-height:0.95;
  display:block;
  text-shadow:0 4px 24px rgba(196,112,122,0.15);
}
.hero-divider{
  width:80px;height:1px;
  background:linear-gradient(90deg,var(--gold),transparent);
  margin:24px 0;
  opacity:0;animation:fadeUp 1s ease 3.2s forwards;
}
@media(max-width:768px){.hero-divider{margin:24px auto}}
.hero-date-row{
  display:flex;align-items:center;gap:16px;
  opacity:0;animation:fadeUp 1s ease 3.4s forwards;
  flex-wrap:wrap;
}
@media(max-width:768px){.hero-date-row{justify-content:center;flex-wrap:wrap;gap:10px;}}
.h-date{
  font-family:'Cinzel',serif;
  font-size:clamp(0.85rem,1.5vw,1.1rem);
  letter-spacing:0.2em;
  color:var(--text-mid);
}
.h-dot{width:4px;height:4px;border-radius:50%;background:var(--gold);}
.hero-invite-text{
  margin-top:24px;
  font-family:'IM Fell English',serif;
  font-style:italic;
  font-size:clamp(1rem,1.6vw,1.2rem);
  color:var(--text-light);
  line-height:1.8;
  max-width:420px;
  opacity:0;animation:fadeUp 1s ease 3.6s forwards;
}
@media(max-width:768px){.hero-invite-text{max-width:100%}}

.scroll-cue{
  position:absolute;
  bottom:36px;left:50%;transform:translateX(-50%);
  z-index:10;
  display:flex;flex-direction:column;align-items:center;gap:10px;
  opacity:0;animation:fadeUp 1s ease 4s forwards;
}
.scroll-cue-label{
  font-family:'Cinzel',serif;
  font-size:0.6rem;letter-spacing:0.3em;
  color:var(--text-light);text-transform:uppercase;
}
.scroll-cue-line{
  width:1px;height:50px;
  background:linear-gradient(180deg,var(--gold),transparent);
  animation:scrollLine 2s ease-in-out infinite;
}
@keyframes scrollLine{
  0%{transform:scaleY(0);transform-origin:top;opacity:1}
  50%{transform:scaleY(1);transform-origin:top;opacity:1}
  51%{transform:scaleY(1);transform-origin:bottom;opacity:1}
  100%{transform:scaleY(0);transform-origin:bottom;opacity:0}
}

/* Hero image */
.hero-image-col{
  position:relative;
  display:flex;align-items:center;justify-content:center;
  padding:60px 0;
}
.hero-img-wrap {
  position: relative;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: flex-end;
}
.hero-img-wrap::before{
  content:'';
  position:absolute;
  inset:-20px;
  border-radius:60% 40% 55% 45% / 45% 55% 45% 55%;
  
  animation:morphBg 8s ease-in-out infinite alternate;
}
@keyframes morphBg{
  0%{border-radius:60% 40% 55% 45% / 45% 55% 45% 55%}
  100%{border-radius:40% 60% 45% 55% / 55% 45% 55% 45%}
}
.hero-img-wrap .image {
  position: relative;
  width: 100%;
  height: auto;
  display: block;
  z-index: 5;
}

@keyframes floatImg{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-12px)}
}
/* Orbiting decorative rings */
.orbit-ring{
  position:absolute;
  border-radius:50%;
  border:1px solid;
  pointer-events:none;
  animation:orbitSpin linear infinite;
}
.orbit-1{
  width:110%;height:110%;top:-5%;left:-5%;
  border-color:rgba(184,150,62,0.15);
  animation-duration:20s;
}
.orbit-2{
  width:120%;height:120%;top:-10%;left:-10%;
  border-color:rgba(168,210,190,0.12);
  animation-duration:30s;animation-direction:reverse;
}
@keyframes orbitSpin{from{transform:rotate(0)}to{transform:rotate(360deg)}}
/* Floating ornament dots */
.float-dot{
  position:absolute;
  border-radius:50%;
  pointer-events:none;
  animation:floatDot ease-in-out infinite;
}
@keyframes floatDot{
  0%,100%{transform:translateY(0) scale(1)}
  50%{transform:translateY(-15px) scale(1.1)}
}

/* ===== FALLING PETALS GLOBAL ===== */
.petal-canvas{
  position:absolute;inset:0;
  pointer-events:none;z-index:3;
  overflow:hidden;
}
.petal{
  position:absolute;
  border-radius:50% 0 50% 0;
  animation:petalDrift linear infinite;
  opacity:0;
}
@keyframes petalDrift{
  0%{opacity:0;transform:translateY(-20px) rotate(0deg) translateX(0)}
  10%{opacity:0.7}
  90%{opacity:0.4}
  100%{opacity:0;transform:translateY(110vh) rotate(720deg) translateX(40px)}
}

/* ===== ORNAMENTAL ART NOUVEAU SEPARATOR ===== */
.nouveau-sep{
  width:100%;max-width:600px;
  margin:0 auto 48px;
  position:relative;
  display:flex;align-items:center;justify-content:center;
  gap:0;
}

/* ===== SECTION TITLES ===== */
.sec-eyebrow{
  font-family:'Cinzel',serif;
  font-size:0.6rem;letter-spacing:0.4em;
  text-transform:uppercase;
  color:var(--gold);
  text-align:center;
  margin-bottom:14px;
  display:block;
}
.sec-title{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(2rem,4.5vw,3.5rem);
  text-align:center;
  color:var(--emerald);
  line-height:1.15;
  margin-bottom:12px;
}
.sec-subtitle{
  font-family:'IM Fell English',serif;
  font-style:italic;
  font-size:clamp(1rem,1.8vw,1.3rem);
  color:var(--text-light);
  text-align:center;
  max-width:540px;
  margin:0 auto 48px;
  line-height:1.7;
}

/* Reveal */
.reveal{opacity:0;transform:translateY(50px);transition:opacity 0.9s cubic-bezier(.16,1,.3,1),transform 0.9s cubic-bezier(.16,1,.3,1)}
.reveal.up{opacity:1;transform:none}
.reveal-delay-1{transition-delay:0.1s}
.reveal-delay-2{transition-delay:0.22s}
.reveal-delay-3{transition-delay:0.34s}
.reveal-delay-4{transition-delay:0.46s}

/* ===== WRITEUP / INVITATION TEXT SECTION ===== */
#writeup {
  background: linear-gradient(160deg, var(--parchment) 0%, var(--cream) 100%);
  padding: 80px 20px; /* Reduced padding for mobile screens */
}

.writeup-inner {
  max-width: 760px;
  margin: 0 auto;
  text-align: center;
  position: relative;
  z-index: 5;
}

.writeup-quran {
  font-family: 'Amiri', serif;
  font-size: clamp(1.5rem, 6vw, 2.2rem); /* Slightly larger on mobile */
  color: var(--emerald);
  line-height: 1.9;
  margin-bottom: 16px;
  direction: rtl;
}

.writeup-quran-ref {
  font-family: 'Cinzel', serif;
  font-size: 0.7rem;
  letter-spacing: 0.25em;
  color: var(--gold);
  margin-bottom: 40px;
  display: block;
}

.writeup-body {
  font-family: 'IM Fell English', serif;
  font-size: clamp(1rem, 4vw, 1.25rem);
  color: var(--text-mid);
  line-height: 1.8;
  font-style: italic;
  margin-bottom: 32px;
}

.writeup-families {
  display: flex;
  flex-direction: row; /* Default side-by-side for desktop */
  align-items: stretch;
  margin: 48px 0;
  border: 1px solid var(--gold-pale);
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.3);
}

.fam-block {
  flex: 1;
  padding: 32px 20px;
  text-align: center;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.9), rgba(249, 242, 229, 0.7));
  position: relative;
  transition: all 0.3s ease;
}

.fam-block::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--emerald), var(--gold), var(--emerald));
}

.fam-role {
  font-family: 'Cinzel', serif;
  font-size: 0.6rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 8px;
}

.fam-name {
  font-family: 'Cinzel Decorative', cursive;
  font-size: clamp(1.4rem, 5vw, 2rem);
  color: var(--emerald);
  display: block;
  margin-bottom: 6px;
}

.fam-sep {
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  color: var(--gold-light);
  font-size: 1.5rem;
  padding: 10px;
}

.writeup-dua {
  margin-top: 36px;
  padding: 24px;
  font-family: 'Amiri', serif;
  font-size: clamp(1.2rem, 5vw, 2rem);
  border-top: 1px solid var(--gold-pale);
  border-bottom: 1px solid var(--gold-pale);
}

/* ===== MOBILE ALIGNMENT FIXES ===== */
@media (max-width: 768px) {
  #writeup {
    padding: 60px 15px;
  }

  .writeup-families {
    flex-direction: column; /* Stacks Groom above Bride */
    border: none;
    background: transparent;
    gap: 20px;
  }

  .fam-block {
    border: 1px solid var(--gold-pale);
    border-radius: 8px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.05);
  }

  .fam-block:first-child {
    border-right: 1px solid var(--gold-pale); /* Restores border for mobile */
  }

  .fam-sep {
    background: transparent;
    padding: 0;
    margin: -10px 0;
    z-index: 10;
  }
  
  .writeup-dua {
      padding: 20px 10px;
  }
}
/* ===== CELEBRATION / EVENT DETAILS ===== */
#celebration{
  background:var(--dark);
  padding:120px 40px;
  min-height:100vh;
}
.celebration-bg{
  position:absolute;inset:0;
  background:
    radial-gradient(ellipse 70% 50% at 15% 50%,rgba(26,92,69,0.35) 0%,transparent 70%),
    radial-gradient(ellipse 60% 60% at 85% 70%,rgba(184,150,62,0.15) 0%,transparent 70%);
}
.celebration-inner{
  position:relative;z-index:5;
  max-width:1100px;width:100%;
}
.event-cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:20px;
  margin-top:60px;
}
/* Tilt card */
.event-card{
  position:relative;
  background:rgba(255,255,255,0.03);
  border:1px solid rgba(212,175,106,0.2);
  border-radius:4px;
  padding:36px 28px;
  cursor:none;
  transition:border-color 0.4s;
  transform-style:preserve-3d;
  transform:perspective(800px);
  overflow:hidden;
}
.event-card::before{
  content:'';
  position:absolute;inset:0;
  background:linear-gradient(135deg,rgba(212,175,106,0.06),transparent 60%);
  opacity:0;transition:opacity 0.4s;
}
.event-card:hover::before{opacity:1}
.event-card:hover{border-color:rgba(212,175,106,0.5)}
.card-glow{
  position:absolute;
  width:200px;height:200px;
  border-radius:50%;
  background:radial-gradient(circle,rgba(212,175,106,0.15),transparent 70%);
  pointer-events:none;
  transition:opacity 0.3s;
  opacity:0;
  transform:translate(-50%,-50%);
}
.event-card:hover .card-glow{opacity:1}
.card-num{
  font-family:'Cinzel Decorative',cursive;
  font-size:3.5rem;
  color:rgba(212,175,106,0.08);
  position:absolute;top:10px;right:16px;
  line-height:1;pointer-events:none;
}
.card-icon-wrap{
  width:52px;height:52px;
  border:1px solid rgba(212,175,106,0.3);
  border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  margin-bottom:20px;
  font-size:1.4rem;
  transition:border-color 0.3s,transform 0.3s;
}
.event-card:hover .card-icon-wrap{
  border-color:var(--gold-light);
  transform:rotate(15deg) scale(1.1);
}
.card-label{
  font-family:'Cinzel',serif;
  font-size:0.6rem;letter-spacing:0.3em;
  text-transform:uppercase;
  color:var(--gold);margin-bottom:10px;
}
.card-title{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(1.1rem,2vw,1.5rem);
  color:#fff;line-height:1.3;margin-bottom:10px;
}
.card-value{
  font-family:'Cormorant Garamond',serif;
  font-size:1.05rem;color:rgba(255,255,255,0.55);
  line-height:1.7;
}
.card-accent{
  display:inline-block;
  margin-top:14px;
  font-family:'Cinzel',serif;
  font-size:0.6rem;letter-spacing:0.2em;
  color:var(--gold-light);
  border-top:1px solid rgba(212,175,106,0.3);
  padding-top:10px;
  width:100%;
}

/* ===== COUNTDOWN ===== */
#countdown{
  background:var(--ivory);
  padding:120px 40px;
}
.countdown-grid{
  display:flex;gap:0;
  justify-content:center;
  margin-top:60px;
  flex-wrap:wrap;
}
.count-unit{
  position:relative;
  padding:40px 36px;
  text-align:center;
  flex:1;min-width:130px;max-width:200px;
}
.count-unit::after{
  content:':';;
  position:absolute;right:-2px;top:50%;
  transform:translateY(-60%);
  font-family:'Cinzel Decorative',cursive;
  font-size:2.5rem;color:var(--gold-light);opacity:0.4;
}
.count-unit:last-child::after{display:none}
.count-inner{
  position:relative;
  border:1px solid var(--gold-pale);
  padding:28px 16px;
  background:linear-gradient(160deg,rgba(255,255,255,0.9),rgba(249,242,229,0.6));
  overflow:hidden;
}
.count-inner::before{
  content:'';
  position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--gold),transparent);
}
.count-num{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(3rem,6vw,5rem);
  color:var(--emerald);
  line-height:1;
  display:block;
  transition:transform 0.3s cubic-bezier(.34,1.56,.64,1);
}
.count-num.flip{transform:translateY(-8px) scale(1.05)}
.count-label{
  font-family:'Cinzel',serif;
  font-size:0.6rem;letter-spacing:0.25em;
  text-transform:uppercase;color:var(--text-light);
  margin-top:10px;
}

/* ===== LOCATION ===== */
#location{
  background:linear-gradient(160deg,var(--parchment),var(--cream));
  padding:120px 40px;
}
.location-inner{
  max-width:800px;width:100%;position:relative;z-index:5;
}
.location-card{
  background:rgba(255,255,255,0.85);
  border:1px solid var(--gold-pale);
  border-radius:4px;
  overflow:hidden;
  backdrop-filter:blur(12px);
}
.loc-top{
  padding:48px 48px 32px;
  text-align:center;
  border-bottom:1px solid var(--gold-pale);
}
.loc-venue{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(1.6rem,3.5vw,2.8rem);
  color:var(--emerald);
  line-height:1.2;margin-bottom:8px;
}
.loc-city{
  font-family:'IM Fell English',serif;
  font-style:italic;font-size:1.1rem;
  color:var(--text-light);margin-bottom:0;
}
.loc-bottom{
  display:grid;grid-template-columns:1fr 1fr;
}
@media(max-width:600px){.loc-bottom{grid-template-columns:1fr}}
.loc-qr{
  padding:36px;
  display:flex;flex-direction:column;
  align-items:center;justify-content:center;
  border-right:1px solid var(--gold-pale);
  gap:12px;
}
@media(max-width:600px){.loc-qr{border-right:none;border-bottom:1px solid var(--gold-pale)}}
.qr-box{
  width:150px;height:150px;
  background:white;border:2px solid var(--gold-pale);
  border-radius:4px;padding:10px;
  box-shadow:0 4px 20px rgba(184,150,62,0.1);
}
.qr-box svg{width:100%;height:100%}
.qr-note{
  font-family:'Cinzel',serif;
  font-size:0.55rem;letter-spacing:0.25em;
  text-transform:uppercase;color:var(--text-light);
  text-align:center;
}
.loc-actions{
  padding:36px;
  display:flex;flex-direction:column;
  justify-content:center;gap:16px;
}
.btn-maps{
  display:flex;align-items:center;gap:14px;
  padding:16px 24px;
  background:var(--emerald);
  color:#fff;
  text-decoration:none;
  font-family:'Cinzel',serif;
  font-size:0.7rem;letter-spacing:0.2em;
  transition:background 0.3s,transform 0.2s;
  border-radius:2px;
}
.btn-maps:hover{background:var(--emerald-mid);transform:translateX(4px)}
.btn-maps-icon{font-size:1.2rem}
.loc-detail{
  font-family:'Cormorant Garamond',serif;
  font-style:italic;font-size:1rem;
  color:var(--text-light);line-height:1.8;
}

/* ===== BLESSING / CLOSING ===== */
#blessing{
  background:var(--dark);
  padding:120px 40px;
  text-align:center;
  position:relative;
  overflow:hidden;
}
.blessing-bg{
  position:absolute;inset:0;
  background:radial-gradient(ellipse 80% 60% at 50% 50%,rgba(26,92,69,0.3) 0%,transparent 70%);
}
.blessing-inner{max-width:720px;margin:0 auto;position:relative;z-index:5}
.blessing-arabic{
  font-family:'Amiri',serif;
  font-size:clamp(1.4rem,3vw,2.2rem);
  color:var(--gold-light);
  line-height:2;margin-bottom:12px;
}
.blessing-trans{
  font-family:'IM Fell English',serif;
  font-style:italic;font-size:1.05rem;
  color:rgba(255,255,255,0.5);
  margin-bottom:48px;line-height:1.8;
}
.blessing-note{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(1rem,1.8vw,1.2rem);
  color:rgba(255,255,255,0.6);
  line-height:2;margin-bottom:48px;
}

/* ===== FOOTER ===== */
footer{
  background:var(--dark);
  border-top:1px solid rgba(212,175,106,0.15);
  padding:60px 40px 48px;
  text-align:center;
  position:relative;overflow:hidden;
}
.footer-names{
  font-family:'Cinzel Decorative',cursive;
  font-size:clamp(1.6rem,4vw,2.8rem);
  color:var(--gold-light);
  margin-bottom:12px;
}
.footer-date{
  font-family:'Cinzel',serif;
  font-size:0.7rem;letter-spacing:0.3em;
  color:rgba(255,255,255,0.35);
  text-transform:uppercase;
  margin-bottom:24px;
}
.footer-arabic{
  font-family:'Amiri',serif;
  font-size:1.3rem;color:rgba(212,175,106,0.4);
}

/* ===== ART NOUVEAU GOLD SVG LINE ===== */
.art-line{
  display:block;width:100%;max-width:500px;margin:0 auto;
  opacity:0.6;
}

/* ===== SIDE PROGRESS ===== */
.progress-bar{
  position:fixed;left:0;top:0;width:2px;
  background:linear-gradient(180deg,var(--emerald),var(--gold));
  transform-origin:top;z-index:100;
  transform:scaleY(0);transition:transform 0.1s;
}

/* ===== MARQUEE TEXT ===== */
.marquee-wrap{
  overflow:hidden;
  border-top:1px solid var(--gold-pale);
  border-bottom:1px solid var(--gold-pale);
  padding:16px 0;
  background:var(--parchment);
  position:relative;z-index:10;
}
/* Standard Desktop Speed */
.marquee-track {
  display: flex;
  gap: 0;
  animation: marqueeSlide 15s linear infinite;
  white-space: nowrap;
}

/* Faster Mobile Speed */
@media (max-width: 768px) {
  .marquee-track {
    animation: marqueeSlide 8s linear infinite;
  }
}
.marquee-item{
  font-family:'Cinzel',serif;
  font-size:0.65rem;letter-spacing:0.3em;
  text-transform:uppercase;
  color:var(--gold);padding:0 32px;
  flex-shrink:0;
}
.marquee-sep{color:var(--emerald-light);padding:0 8px;}
@keyframes marqueeSlide{0%{transform:translateX(0)}100%{transform:translateX(-50%)}}


/* ===== MOBILE STICKY IMAGE EFFECT ===== */
@media(max-width:768px){
  #hero{min-height:auto;padding-bottom:0;}
  .hero-text-col{
    position:relative;z-index:2;
    padding-bottom:40px;
  }
  .hero-image-col{
    position:sticky;
    bottom:0;
    z-index:1;
    padding:0;
    margin:0;
    background:transparent;
  }
  .hero-img-wrap{
    margin:0 auto;
    max-width:280px;
  }
  .hero-img-wrap img{
    animation:none;
  }
}

/* Particle fall */
.particle-fall-wrap{
  position:absolute;inset:0;pointer-events:none;overflow:hidden;z-index:2;
}
</style>
</head>
<body>

<div id="cursor"></div>
<div id="cursor-ring"></div>
<div class="progress-bar" id="progressBar"></div>

<!-- LOADER -->
<div id="loader">
  <div class="loader-arabic">بِسْمِ اللهِ الرَّحْمٰنِ الرَّحِيْمِ</div>
  <div class="loader-name">Navas &amp; Saffrin</div>
  <div class="loader-bar"></div>
</div>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg-pattern"></div>
  <canvas id="particleCanvas"></canvas>

  <!-- Art nouveau corner decorations -->
  <svg style="position:absolute;top:0;left:0;width:220px;pointer-events:none;opacity:0.35" viewBox="0 0 220 220" fill="none">
    <path d="M0 0 Q60 0 80 80 Q100 160 0 220" stroke="#b8963e" stroke-width="1.2" fill="none"/>
    <path d="M0 0 Q40 20 50 80 Q60 140 0 180" stroke="#b8963e" stroke-width="0.6" fill="none" opacity="0.5"/>
    <circle cx="80" cy="80" r="4" fill="#b8963e" opacity="0.6"/>
    <path d="M30 0 Q60 30 50 70" stroke="#1a5c45" stroke-width="0.8" fill="none" opacity="0.4"/>
    <path d="M0 40 Q30 50 35 90" stroke="#1a5c45" stroke-width="0.8" fill="none" opacity="0.4"/>
    <circle cx="50" cy="70" r="3" fill="#1a5c45" opacity="0.5"/>
    <circle cx="35" cy="90" r="2" fill="#1a5c45" opacity="0.4"/>
  </svg>
  <svg style="position:absolute;top:0;right:0;width:220px;pointer-events:none;opacity:0.35;transform:scaleX(-1)" viewBox="0 0 220 220" fill="none">
    <path d="M0 0 Q60 0 80 80 Q100 160 0 220" stroke="#b8963e" stroke-width="1.2" fill="none"/>
    <path d="M0 0 Q40 20 50 80 Q60 140 0 180" stroke="#b8963e" stroke-width="0.6" fill="none" opacity="0.5"/>
    <circle cx="80" cy="80" r="4" fill="#b8963e" opacity="0.6"/>
    <path d="M30 0 Q60 30 50 70" stroke="#1a5c45" stroke-width="0.8" fill="none" opacity="0.4"/>
    <path d="M0 40 Q30 50 35 90" stroke="#1a5c45" stroke-width="0.8" fill="none" opacity="0.4"/>
  </svg>
  <svg style="position:absolute;bottom:0;left:0;width:220px;pointer-events:none;opacity:0.35;transform:scaleY(-1)" viewBox="0 0 220 220" fill="none">
    <path d="M0 0 Q60 0 80 80 Q100 160 0 220" stroke="#b8963e" stroke-width="1.2" fill="none"/>
    <circle cx="80" cy="80" r="4" fill="#b8963e" opacity="0.6"/>
  </svg>
  <svg style="position:absolute;bottom:0;right:0;width:220px;pointer-events:none;opacity:0.35;transform:scale(-1)" viewBox="0 0 220 220" fill="none">
    <path d="M0 0 Q60 0 80 80 Q100 160 0 220" stroke="#b8963e" stroke-width="1.2" fill="none"/>
    <circle cx="80" cy="80" r="4" fill="#b8963e" opacity="0.6"/>
  </svg>

  <div class="hero-inner">
    <div class="hero-text-col">
      <div class="hero-tag">&#10022; Wedding Invitation &#10022;</div>
      <div class="hero-bismillah">بِسْمِ اللهِ الرَّحْمٰنِ الرَّحِيْمِ</div>

      <div class="hero-names">
        <span class="h-groom">Navas</span>
        <span class="h-amp">&amp;</span>
        <span class="h-bride">Saffrin</span>
      </div>

      <div class="hero-divider"></div>

      <div class="hero-date-row">
        <span class="h-date">Sunday</span>
        <span class="h-dot"></span>
        <span class="h-date">10 May 2026</span>
        <span class="h-dot"></span>
        <span class="h-date">11:00 AM</span>
      </div>

      <p class="hero-invite-text">
        With joy in our hearts and gratitude to Allah, we invite you to witness the blessed union of our beloved ones in the sacred bonds of Nikah.
      </p>
    </div>

    <div class="hero-image-col">
      <div class="hero-img-wrap">
        <div class="orbit-ring orbit-1"></div>
        <div class="orbit-ring orbit-2"></div>
        <div class="float-dot" style="width:10px;height:10px;background:#b8963e;top:10%;left:5%;animation-duration:4s;animation-delay:0s;opacity:0.6"></div>
        <div class="float-dot" style="width:6px;height:6px;background:#1a5c45;top:20%;right:8%;animation-duration:5s;animation-delay:1s;opacity:0.5"></div>
        <div class="float-dot" style="width:8px;height:8px;background:#c4707a;bottom:25%;left:0%;animation-duration:6s;animation-delay:0.5s;opacity:0.5"></div>
        <div class="float-dot" style="width:5px;height:5px;background:#b8963e;bottom:15%;right:5%;animation-duration:4.5s;animation-delay:2s;opacity:0.4"></div>
        <img src="https://i.ibb.co/L3KLLcv/hero.png" alt="Navas and Saffrin" class="image" loading="eager">
      </div>
    </div>
  </div>

    <!-- Falling petals in hero -->
  <div class="petal-canvas" id="heroPetals"></div>
</section>

<!-- MARQUEE -->
<div class="marquee-wrap">
  <div class="marquee-track" id="marqueeTrack">
    <span class="marquee-item">Nikah Ceremony <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">10 May 2026 <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">Navas &amp; Saffrin <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">Lena Thirumana Mahal <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">Veppur <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">11:00 AM <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">بِسْمِ اللهِ <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">Nikah Ceremony <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">10 May 2026 <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">Navas &amp; Saffrin <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">Lena Thirumana Mahal <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">Veppur <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">11:00 AM <span class="marquee-sep">✦</span></span>
    <span class="marquee-item">بِسْمِ اللهِ <span class="marquee-sep">✦</span></span>
  </div>
</div>

<!-- WRITEUP / INVITATION -->
<section id="writeup">
  <div class="petal-canvas" id="writeupPetals"></div>

  <div class="writeup-inner">
    <span class="sec-eyebrow reveal">✦ In the name of Allah ✦</span>

    <div class="writeup-quran reveal reveal-delay-1">
      وَمِنْ آيَاتِهِ أَنْ خَلَقَ لَكُم مِّنْ أَنفُسِكُمْ أَزْوَاجًا لِّتَسْكُنُوا إِلَيْهَا
    </div>
    <span class="writeup-quran-ref reveal reveal-delay-2">— Surah Ar-Rum 30:21</span>

    <p class="writeup-body reveal reveal-delay-2">
      "And of His signs is that He created for you from yourselves mates that you may find tranquillity in them; and He placed between you affection and mercy. Indeed in that are signs for a people who give thought."
    </p>

    <div class="writeup-dua reveal reveal-delay-3">
      <p>بَارَكَ اللهُ لَكَ وَبَارَكَ عَلَيْكَ وَجَمَعَ بَيْنَكُمَا فِي خَيْرٍ</p>
     <p class="writeup-body reveal reveal-delay-2">
      "May Allah bless you, shower His blessings upon you, and unite you both in goodness."
    </p>
    </div>

    <p class="writeup-body reveal reveal-delay-3" style="margin-top:36px">
      With immense joy and gratitude to the Almighty, the families of &nbsp <strong style="font-style:normal;color:var(--emerald)">Navas</strong> and <strong style="font-style:normal;color:var(--emerald)">Saffrin</strong> &nbsp joyfully announce the Nikah of their children. We humbly request the honour of your presence, your warmth, and most importantly your sincere prayers and duas.
    </p>


    <p class="writeup-body reveal reveal-delay-3">
      <em style="color:var(--gold);font-size:1.1em">Please grace us with your presence and make this blessed occasion even more memorable with your love.</em>
    </p>
  </div>
</section>

<!-- CELEBRATION / EVENT DETAILS -->
<section id="celebration">
  <div class="celebration-bg"></div>
  <!-- Falling gold particles -->
  <div class="particle-fall-wrap" id="celebParticles"></div>

  <div class="celebration-inner">
    <span class="sec-eyebrow reveal" style="color:var(--gold)">&#10022; The Blessed Day &#10022;</span>
    <h2 class="sec-title reveal reveal-delay-1" style="color:#fff">The Celebration</h2>
    <p class="sec-subtitle reveal reveal-delay-2" style="color:rgba(255,255,255,0.5)">
      Join us in witnessing this sacred covenant — a Nikah blessed by Allah ﷻ, surrounded by those we love.
    </p>

    <!-- Art nouveau SVG divider -->
    <svg class="art-line reveal reveal-delay-2" viewBox="0 0 500 40" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M0 20 Q50 5 100 20 Q150 35 200 20 Q250 5 300 20 Q350 35 400 20 Q450 5 500 20" stroke="rgba(212,175,106,0.4)" stroke-width="1" fill="none"/>
      <circle cx="250" cy="20" r="5" fill="rgba(212,175,106,0.5)"/>
      <circle cx="100" cy="20" r="3" fill="rgba(212,175,106,0.3)"/>
      <circle cx="400" cy="20" r="3" fill="rgba(212,175,106,0.3)"/>
    </svg>

    <div class="event-cards">
      <div class="event-card reveal reveal-delay-1">
        <div class="card-glow"></div>
        <div class="card-num">01</div>
        <div class="card-icon-wrap">🕌</div>
        <div class="card-label">Ceremony</div>
        <div class="card-title">Nikah</div>
        <div class="card-value">The sacred covenant of marriage, witnessed before Allah and our loved ones.</div>
        <span class="card-accent">Islamic Nikah Ceremony</span>
      </div>
      <div class="event-card reveal reveal-delay-2">
        <div class="card-glow"></div>
        <div class="card-num">02</div>
        <div class="card-icon-wrap">📅</div>
        <div class="card-label">Date</div>
        <div class="card-title">Sunday<br>10 May 2026</div>
        <div class="card-value">A day chosen in hope, faith, and the blessings of Allah ﷻ upon this union.</div>
        <span class="card-accent">May the day be blessed</span>
      </div>
      <div class="event-card reveal reveal-delay-3">
        <div class="card-glow"></div>
        <div class="card-num">03</div>
        <div class="card-icon-wrap">🕐</div>
        <div class="card-label">Time</div>
        <div class="card-title">11:00 AM</div>
        <div class="card-value">Nikah begins at 11 in the morning, followed by celebrations and Walima.</div>
        <span class="card-accent">Please arrive on time</span>
      </div>
      <div class="event-card reveal reveal-delay-4">
        <div class="card-glow"></div>
        <div class="card-num">04</div>
        <div class="card-icon-wrap">📍</div>
        <div class="card-label">Venue</div>
        <div class="card-title">Lena Thirumana Mahal</div>
        <div class="card-value">A beautiful hall nestled in Veppur, adorned for this auspicious occasion.</div>
        <span class="card-accent">Veppur, Tamil Nadu</span>
      </div>
    </div>
  </div>
</section>

<!-- COUNTDOWN -->
<section id="countdown">
  <!-- Art nouveau corner decorations -->
  <svg style="position:absolute;bottom:0;right:0;width:180px;pointer-events:none;opacity:0.2;transform:rotate(180deg)" viewBox="0 0 220 220" fill="none">
    <path d="M0 0 Q60 0 80 80 Q100 160 0 220" stroke="#b8963e" stroke-width="1.5" fill="none"/>
    <circle cx="80" cy="80" r="5" fill="#b8963e"/>
    <path d="M0 0 Q40 20 50 80 Q60 140 0 180" stroke="#1a5c45" stroke-width="0.8" fill="none" opacity="0.7"/>
  </svg>

  <span class="sec-eyebrow reveal">&#10022; Anticipation &#10022;</span>
  <h2 class="sec-title reveal reveal-delay-1">Counting The Moments</h2>
  <p class="sec-subtitle reveal reveal-delay-2">
    Every second brings us closer to the most beautiful day of our lives — a union destined by Allah ﷻ.
  </p>

  <div class="countdown-grid reveal reveal-delay-3" id="countGrid">
    <div class="count-unit">
      <div class="count-inner">
        <span class="count-num" id="cd-days">--</span>
        <div class="count-label">Days</div>
      </div>
    </div>
    <div class="count-unit">
      <div class="count-inner">
        <span class="count-num" id="cd-hours">--</span>
        <div class="count-label">Hours</div>
      </div>
    </div>
    <div class="count-unit">
      <div class="count-inner">
        <span class="count-num" id="cd-mins">--</span>
        <div class="count-label">Minutes</div>
      </div>
    </div>
    <div class="count-unit">
      <div class="count-inner">
        <span class="count-num" id="cd-secs">--</span>
        <div class="count-label">Seconds</div>
      </div>
    </div>
  </div>
</section>

<!-- LOCATION -->
<section id="location">
  <div class="petal-canvas" id="locationPetals"></div>
  <span class="sec-eyebrow reveal" style="position:relative;z-index:5">✦ Directions ✦</span>
  <h2 class="sec-title reveal reveal-delay-1" style="position:relative;z-index:5">Find Us Here</h2>
  <p class="sec-subtitle reveal reveal-delay-2" style="position:relative;z-index:5">
    We await you with open hearts at this beautiful venue in Veppur, where joy and blessings fill the air.
  </p>
  <div class="location-inner reveal reveal-delay-3">
    <div class="location-card">
      <div class="loc-top">
        <div class="loc-venue">Lena Thirumana Mahal</div>
        <div class="loc-city">Veppur, Tamil Nadu — Sunday, 10 May 2026 · 11:00 AM</div>
      </div>
      <div class="loc-bottom">
        <div class="loc-qr">
          <div class="qr-box">
            <img id="qrcode" src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=http%3A%2F%2Fgoogleusercontent.com%2Fmaps.google.com%2F0&color=1a5c45" alt="Scan for Location" style="width:100%; height:100%; display:block;">
          </div>
          <span class="qr-note">Scan to open in Google Maps</span>
        </div>
        <div class="loc-actions">
          <a href="https://maps.app.goo.gl/wonbP4PG3raUxqN49" target="_blank" class="btn-maps">
            <span class="btn-maps-icon">🗺️</span>
            Open in Google Maps
          </a>
          <div class="loc-detail">
            Lena Thirumana Mahal<br>
            Veppur, Tamil Nadu<br>
            <em style="color:#b8963e">Sunday · 10 May 2026 · 11 AM</em>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- BLESSING / CLOSING -->
<section id="blessing">
  <div class="blessing-bg"></div>
  <div class="particle-fall-wrap" id="blessingParticles"></div>

  <div class="blessing-inner">
    <span class="sec-eyebrow reveal" style="color:var(--gold)">&#10022; Prayers & Duas &#10022;</span>

    <div class="blessing-arabic reveal reveal-delay-1">
      رَبَّنَا هَبْ لَنَا مِنْ أَزْوَاجِنَا وَذُرِّيَّاتِنَا قُرَّةَ أَعْيُنٍ وَاجْعَلْنَا لِلْمُتَّقِينَ إِمَامًا
    </div>
    <div class="blessing-trans reveal reveal-delay-2">
      "Our Lord, grant us from among our wives and offspring comfort to our eyes and make us a leader for the righteous." — Surah Al-Furqan 25:74
    </div>

    <p class="blessing-note reveal reveal-delay-3">
      As Navas and Saffrin embark on this beautiful journey together, they humbly ask for your duas, your love, and your blessings. May Allah ﷻ bless this union with love, mercy, and barakah in this life and the hereafter.
      <br><br>
      Your presence on this blessed day would fill our hearts with immeasurable joy.
    </p>

    <!-- Art nouveau gold separator -->
    <svg class="art-line reveal reveal-delay-3" viewBox="0 0 500 60" fill="none">
      <path d="M0 30 Q80 10 160 30 Q240 50 320 30 Q400 10 500 30" stroke="rgba(212,175,106,0.35)" stroke-width="1" fill="none"/>
      <path d="M100 30 Q150 20 200 30 Q250 40 300 30" stroke="rgba(212,175,106,0.25)" stroke-width="0.5" fill="none"/>
      <circle cx="250" cy="30" r="6" fill="none" stroke="rgba(212,175,106,0.5)" stroke-width="1"/>
      <circle cx="250" cy="30" r="2" fill="rgba(212,175,106,0.6)"/>
      <path d="M240 30 L244 26 L250 24 L256 26 L260 30 L256 34 L250 36 L244 34 Z" stroke="rgba(212,175,106,0.3)" stroke-width="0.6" fill="none"/>
    </svg>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="particle-fall-wrap" id="footerParticles"></div>
  <div style="position:relative;z-index:5">
    <div class="footer-names">Navas &amp; Saffrin</div>
    <div class="footer-date">10 · May · 2026 &nbsp;|&nbsp; Lena Thirumana Mahal, Veppur</div>
    <div class="footer-arabic">بِسْمِ اللهِ الرَّحْمٰنِ الرَّحِيْمِ</div>
  </div>
</footer>

<script>
// ===== LOADER =====
window.addEventListener('load',()=>{
  setTimeout(()=>{
    document.getElementById('loader').classList.add('out');
  },2400);
});

// ===== CURSOR =====
const cur=document.getElementById('cursor');
const ring=document.getElementById('cursor-ring');
let mx=0,my=0,rx=0,ry=0;
window.addEventListener('mousemove',(e)=>{
  mx=e.clientX;my=e.clientY;
  cur.style.left=mx+'px';cur.style.top=my+'px';
});
function animRing(){
  rx+=(mx-rx)*0.12;ry+=(my-ry)*0.12;
  ring.style.left=rx+'px';ring.style.top=ry+'px';
  requestAnimationFrame(animRing);
}animRing();
document.querySelectorAll('a,button,.event-card').forEach(el=>{
  el.addEventListener('mouseenter',()=>{
    cur.style.width='20px';cur.style.height='20px';
    ring.style.width='60px';ring.style.height='60px';
    ring.style.borderColor='#d4af6a';
  });
  el.addEventListener('mouseleave',()=>{
    cur.style.width='12px';cur.style.height='12px';
    ring.style.width='40px';ring.style.height='40px';
    ring.style.borderColor='#b8963e';
  });
});

// ===== SCROLL PROGRESS =====
window.addEventListener('scroll',()=>{
  const pct=window.scrollY/(document.body.scrollHeight-window.innerHeight);
  document.getElementById('progressBar').style.transform='scaleY('+pct+')';
});

// ===== PARTICLE CANVAS (hero background) =====
(function(){
  const canvas=document.getElementById('particleCanvas');
  const ctx=canvas.getContext('2d');
  let W,H,particles=[];
  function resize(){W=canvas.width=canvas.offsetWidth;H=canvas.height=canvas.offsetHeight;}
  resize();window.addEventListener('resize',resize);
  function Particle(){
    this.reset=function(){
      this.x=Math.random()*W;this.y=Math.random()*H;
      this.r=Math.random()*2+0.5;this.vx=(Math.random()-0.5)*0.3;
      this.vy=(Math.random()-0.5)*0.3;
      this.a=Math.random()*0.4+0.1;
      this.color=['rgba(184,150,62,','rgba(26,92,69,','rgba(196,112,122,'][Math.floor(Math.random()*3)];
    };this.reset();
    this.draw=function(){
      ctx.beginPath();ctx.arc(this.x,this.y,this.r,0,Math.PI*2);
      ctx.fillStyle=this.color+this.a+')';ctx.fill();
    };
    this.update=function(){
      this.x+=this.vx;this.y+=this.vy;
      if(this.x<0||this.x>W||this.y<0||this.y>H)this.reset();
    };
  }
  for(let i=0;i<80;i++){const p=new Particle();p.x=Math.random()*W;p.y=Math.random()*H;particles.push(p);}
  function draw(){
    ctx.clearRect(0,0,W,H);
    particles.forEach(p=>{p.update();p.draw();});
    requestAnimationFrame(draw);
  }draw();
})();

// ===== TILT CARDS =====
document.querySelectorAll('.event-card').forEach(card=>{
  const glow=card.querySelector('.card-glow');
  card.addEventListener('mousemove',e=>{
    const r=card.getBoundingClientRect();
    const x=(e.clientX-r.left)/r.width-0.5;
    const y=(e.clientY-r.top)/r.height-0.5;
    card.style.transform='perspective(800px) rotateY('+x*14+'deg) rotateX('+(-y*14)+'deg) translateZ(8px)';
    if(glow){glow.style.left=(e.clientX-r.left)+'px';glow.style.top=(e.clientY-r.top)+'px';}
  });
  card.addEventListener('mouseleave',()=>{
    card.style.transform='perspective(800px) rotateY(0) rotateX(0) translateZ(0)';
  });
});

// ===== COUNTDOWN =====
function pad(n){return String(n).padStart(2,'0')}
function updateCD(){
  const target=new Date('2026-05-10T11:00:00');
  const now=new Date();
  const diff=target-now;
  if(diff<=0){['days','hours','mins','secs'].forEach(k=>document.getElementById('cd-'+k).textContent='00');return;}
  const days=Math.floor(diff/86400000);
  const hrs=Math.floor((diff%86400000)/3600000);
  const mins=Math.floor((diff%3600000)/60000);
  const secs=Math.floor((diff%60000)/1000);
  function setNum(id,val){
    const el=document.getElementById(id);
    const p=pad(val);
    if(el.textContent!==p){el.classList.add('flip');setTimeout(()=>el.classList.remove('flip'),300);}
    el.textContent=p;
  }
  setNum('cd-days',days);setNum('cd-hours',hrs);setNum('cd-mins',mins);setNum('cd-secs',secs);
}
updateCD();setInterval(updateCD,1000);

// ===== LOCATION & QR CODE =====
(function() {
  // 1. Set your actual Google Maps URL here
  const locationUrl = "https://maps.app.goo.gl/wonbP4PG3raUxqN49"; 

  // 2. Generate the QR Code image automatically
  const qrImg = document.getElementById('qrcode');
  if (qrImg) {
    // This uses a free API to turn your link into a QR code
    qrImg.src = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(locationUrl)}&color=1a5c45`;
  }

  // 3. Ensure the "Open in Google Maps" button uses the same link
  const mapsBtn = document.querySelector('.btn-maps');
  if (mapsBtn) {
    mapsBtn.href = locationUrl;
  }
})();

// ===== FALLING PARTICLES FACTORY =====
function createFallingParticles(containerId,count,opts){
  const c=document.getElementById(containerId);
  if(!c)return;
  const colors=opts.colors||['rgba(184,150,62,0.5)','rgba(26,92,69,0.4)','rgba(196,112,122,0.4)'];
  for(let i=0;i<count;i++){
    const el=document.createElement('div');
    const isCircle=Math.random()>0.5;
    el.style.cssText=`
      position:absolute;
      left:\${Math.random()*100}%;
      top:\${Math.random()*-30}%;
      width:\${Math.random()*(opts.maxSize||8)+3}px;
      height:\${Math.random()*(opts.maxSize||8)+3}px;
      background:\${colors[Math.floor(Math.random()*colors.length)]};
      border-radius:\${isCircle?'50%':'2px'};
      animation:petalDrift \${10+Math.random()*14}s linear \${Math.random()*10}s infinite;
      transform:rotate(\${Math.random()*360}deg);
    `;
    c.appendChild(el);
  }
}
createFallingParticles('heroPetals',6,{colors:['rgba(184,150,62,0.35)','rgba(168,210,190,0.35)','rgba(242,212,200,0.45)'],maxSize:10});
createFallingParticles('writeupPetals',4,{colors:['rgba(184,150,62,0.2)','rgba(196,112,122,0.25)','rgba(168,210,190,0.2)'],maxSize:8});
createFallingParticles('locationPetals',4,{colors:['rgba(184,150,62,0.3)','rgba(168,210,190,0.3)','rgba(200,230,218,0.4)'],maxSize:9});
createFallingParticles('celebParticles',5,{colors:['rgba(212,175,106,0.3)','rgba(255,255,255,0.08)','rgba(61,153,112,0.2)'],maxSize:7});
createFallingParticles('blessingParticles',4,{colors:['rgba(212,175,106,0.25)','rgba(255,255,255,0.06)'],maxSize:6});
createFallingParticles('footerParticles',4,{colors:['rgba(212,175,106,0.2)','rgba(255,255,255,0.05)'],maxSize:5});

// ===== SCROLL REVEAL =====
const revealEls=document.querySelectorAll('.reveal');
const revObs=new IntersectionObserver((entries)=>{
  entries.forEach(e=>{
    if(e.isIntersecting){
      e.target.classList.add('up');
    }
  });
},{threshold:0.08,rootMargin:'0px 0px -60px 0px'});
revealEls.forEach(el=>revObs.observe(el));
</script>
</body>
</html>
