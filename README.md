<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rudra Pratap Singh | Finance · Strategy · Analytics</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;0,700;1,300;1,400&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#08111f;--deep:#0d1c32;--card:#101e35;
  --gold:#b8975a;--gold2:#d4b37a;--gold3:#e8cfa0;
  --cream:#f2ebe0;--muted:#6a7a92;--white:#ffffff;
  --border:rgba(184,151,90,.18);--border2:rgba(184,151,90,.35);
  --radius:3px;
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{font-family:'Outfit',sans-serif;background:var(--ink);color:var(--white);overflow-x:hidden;cursor:none;}

/* ── CURSOR ── */
.cursor{position:fixed;width:10px;height:10px;background:var(--gold);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);transition:transform .15s,width .3s,height .3s;}
.cursor-ring{position:fixed;width:36px;height:36px;border:1px solid var(--gold);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);opacity:.55;}

/* ── LOADER ── */
#loader{position:fixed;inset:0;background:var(--ink);z-index:9000;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:1.8rem;transition:opacity .9s ease,visibility .9s;}
#loader.done{opacity:0;visibility:hidden;}
.ld-name{font-family:'Cormorant Garamond',serif;font-size:clamp(1.8rem,5vw,3.2rem);font-weight:300;color:var(--gold);letter-spacing:.35em;opacity:0;animation:fadeIn 1s .2s forwards;}
.ld-tag{font-size:.68rem;letter-spacing:.25em;text-transform:uppercase;color:var(--muted);opacity:0;animation:fadeIn .8s .7s forwards;}
.ld-bar{width:220px;height:1px;background:rgba(184,151,90,.15);position:relative;overflow:hidden;}
.ld-bar::after{content:'';position:absolute;left:-100%;top:0;height:100%;width:100%;background:linear-gradient(90deg,transparent,var(--gold),transparent);animation:barRun 1.8s .3s ease forwards;}
@keyframes fadeIn{to{opacity:1;}}
@keyframes barRun{to{left:100%;}}

/* ── NAV ── */
nav{position:fixed;top:0;left:0;right:0;z-index:500;display:flex;align-items:center;justify-content:space-between;padding:1.4rem 5%;background:rgba(8,17,31,.88);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);transition:padding .4s;}
nav.scrolled{padding:.9rem 5%;}
.nav-logo{font-family:'Cormorant Garamond',serif;font-size:1.35rem;font-weight:600;color:var(--gold);letter-spacing:.1em;}
.nav-links{display:flex;gap:2rem;list-style:none;}
.nav-links a{color:rgba(255,255,255,.55);text-decoration:none;font-size:.74rem;letter-spacing:.12em;text-transform:uppercase;font-weight:500;position:relative;transition:color .3s;}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;width:0;height:1px;background:var(--gold);transition:width .3s;}
.nav-links a:hover{color:var(--gold);}
.nav-links a:hover::after{width:100%;}

/* ── HERO ── */
#hero{min-height:100vh;display:flex;align-items:center;padding:8rem 5% 5rem;position:relative;overflow:hidden;}
.hero-bg{position:absolute;inset:0;background:radial-gradient(ellipse 80% 60% at 72% 35%,rgba(184,151,90,.07) 0%,transparent 65%),radial-gradient(ellipse 60% 90% at 5% 85%,rgba(13,28,50,.95) 0%,transparent 60%);}
.hero-grid-lines{position:absolute;inset:0;background-image:linear-gradient(rgba(184,151,90,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(184,151,90,.035) 1px,transparent 1px);background-size:68px 68px;animation:gridShift 50s linear infinite;}
@keyframes gridShift{to{background-position:68px 68px;}}
.hero-content{position:relative;z-index:2;max-width:660px;}
.hero-eyebrow{display:inline-flex;align-items:center;gap:.7rem;border:1px solid var(--border2);padding:.38rem 1rem;border-radius:2px;font-size:.7rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);margin-bottom:2rem;opacity:0;animation:slideUp .9s .5s ease forwards;}
.hero-eyebrow i{width:22px;height:1px;background:var(--gold);display:block;}
h1.hero-name{font-family:'Cormorant Garamond',serif;font-size:clamp(3.4rem,8vw,6.2rem);font-weight:700;line-height:.98;color:var(--white);opacity:0;animation:slideUp .9s .65s ease forwards;}
h1.hero-name em{font-style:italic;color:var(--gold);display:block;font-weight:300;}
.hero-sub{margin-top:1.6rem;font-size:.97rem;color:rgba(255,255,255,.58);line-height:1.9;max-width:520px;font-weight:300;opacity:0;animation:slideUp .9s .8s ease forwards;}
.hero-actions{margin-top:2.8rem;display:flex;gap:1rem;flex-wrap:wrap;opacity:0;animation:slideUp .9s .95s ease forwards;}
.btn{display:inline-block;text-decoration:none;font-size:.76rem;letter-spacing:.1em;text-transform:uppercase;font-weight:600;padding:.9rem 2.1rem;border-radius:2px;transition:all .3s;cursor:none;}
.btn-gold{background:var(--gold);color:var(--ink);}
.btn-gold:hover{background:var(--gold2);transform:translateY(-3px);box-shadow:0 14px 34px rgba(184,151,90,.28);}
.btn-ghost{border:1px solid var(--border2);color:var(--gold);}
.btn-ghost:hover{background:rgba(184,151,90,.09);transform:translateY(-3px);}
.btn-resume{border:1px solid var(--border2);color:rgba(255,255,255,.7);display:inline-flex;align-items:center;gap:.5rem;}
.btn-resume:hover{border-color:var(--gold);color:var(--gold);transform:translateY(-3px);}
.hero-orb{position:absolute;right:6%;top:50%;transform:translateY(-50%);width:400px;height:400px;opacity:0;animation:slideUp .9s 1.1s ease forwards;}
.orb-ring{position:absolute;inset:0;border:1px solid var(--border);border-radius:50%;animation:rot 45s linear infinite;}
.orb-ring2{position:absolute;inset:50px;border:1px dashed rgba(184,151,90,.1);border-radius:50%;animation:rot 28s linear infinite reverse;}
.orb-core{position:absolute;inset:110px;background:radial-gradient(circle,rgba(184,151,90,.12),rgba(184,151,90,.02));border-radius:50%;border:1px solid var(--border2);display:flex;align-items:center;justify-content:center;}
.orb-init{font-family:'Cormorant Garamond',serif;font-size:3.2rem;font-weight:700;color:var(--gold);opacity:.65;letter-spacing:.08em;}
@keyframes rot{to{transform:rotate(360deg);}}
@keyframes slideUp{from{opacity:0;transform:translateY(26px);}to{opacity:1;transform:translateY(0);}}

/* ── SECTION ── */
section{padding:7rem 5%;position:relative;z-index:1;}
.s-lbl{font-size:.68rem;letter-spacing:.25em;text-transform:uppercase;color:var(--gold);margin-bottom:.5rem;}
.s-title{font-family:'Cormorant Garamond',serif;font-size:clamp(2.1rem,4vw,3rem);font-weight:700;color:var(--white);line-height:1.15;margin-bottom:.9rem;}
.s-rule{width:48px;height:1px;background:var(--gold);margin-bottom:3rem;}

/* ── REVEAL ── */
.reveal,.reveal-l{opacity:0;transition:opacity .7s ease,transform .7s ease;}
.reveal{transform:translateY(28px);}
.reveal-l{transform:translateX(-28px);}
.reveal.on,.reveal-l.on{opacity:1;transform:translate(0);}

/* ── ABOUT ── */
#about{background:var(--deep);}
.about-grid{display:grid;grid-template-columns:1.1fr 1fr;gap:5rem;align-items:start;}
.about-text p{font-size:.96rem;color:rgba(255,255,255,.62);line-height:1.9;font-weight:300;margin-bottom:1.1rem;}
.about-text strong{color:var(--gold2);}
.kpi-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem;}
.kpi{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:1.6rem;text-align:center;transition:border-color .3s,transform .3s;position:relative;overflow:hidden;}
.kpi::after{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(184,151,90,.06),transparent);opacity:0;transition:opacity .3s;}
.kpi:hover{border-color:var(--gold);transform:translateY(-5px);}
.kpi:hover::after{opacity:1;}
.kpi-n{font-family:'Cormorant Garamond',serif;font-size:2.9rem;font-weight:700;color:var(--gold);line-height:1;}
.kpi-l{font-size:.72rem;color:var(--muted);margin-top:.4rem;letter-spacing:.05em;}

/* ── EXPERIENCE ── */
#experience{background:var(--ink);}
.tl{position:relative;max-width:800px;}
.tl::before{content:'';position:absolute;left:20px;top:0;bottom:0;width:1px;background:linear-gradient(to bottom,transparent,var(--border),transparent);}
.tl-item{position:relative;padding:0 0 3.5rem 5rem;opacity:0;transform:translateX(-22px);transition:opacity .65s ease,transform .65s ease;}
.tl-item.on{opacity:1;transform:translateX(0);}
.tl-dot{position:absolute;left:12px;top:5px;width:18px;height:18px;border-radius:50%;background:var(--gold);border:3px solid var(--ink);box-shadow:0 0 0 5px rgba(184,151,90,.12);}
.tl-date{font-size:.7rem;color:var(--gold);letter-spacing:.12em;text-transform:uppercase;margin-bottom:.4rem;}
.tl-role{font-family:'Cormorant Garamond',serif;font-size:1.22rem;font-weight:600;color:var(--white);}
.tl-co{font-size:.86rem;color:var(--muted);margin-bottom:.8rem;}
.tl-bullets{padding-left:1.1rem;margin-top:.4rem;}
.tl-bullets li{font-size:.875rem;color:rgba(255,255,255,.58);line-height:1.8;font-weight:300;margin-bottom:.3rem;}

/* ── PROJECTS ── */
#projects{background:var(--deep);overflow:hidden;}
.proj-filters{display:flex;gap:.7rem;flex-wrap:wrap;margin-bottom:3rem;}
.pf-btn{border:1px solid var(--border);background:transparent;color:rgba(255,255,255,.5);font-family:'Outfit',sans-serif;font-size:.72rem;letter-spacing:.1em;text-transform:uppercase;padding:.55rem 1.2rem;border-radius:2px;cursor:none;transition:all .3s;}
.pf-btn.active,.pf-btn:hover{background:var(--gold);color:var(--ink);border-color:var(--gold);}
.proj-grid{display:grid;grid-template-columns:repeat(12,1fr);gap:1.6rem;}
.proj-card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;position:relative;cursor:none;opacity:0;transform:translateY(30px);transition:opacity .65s ease,transform .65s ease,border-color .35s,box-shadow .35s;}
.proj-card.on{opacity:1;transform:translateY(0);}
.proj-card:hover{border-color:var(--gold);box-shadow:0 22px 55px rgba(0,0,0,.45),0 0 0 1px rgba(184,151,90,.08);}
.pc-bar{height:2px;width:0;background:linear-gradient(90deg,var(--gold),var(--gold3));transition:width .5s ease;}
.proj-card:hover .pc-bar{width:100%;}
.pc-inner{padding:1.9rem;}
.pc-cat{font-size:.66rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);margin-bottom:.75rem;display:flex;align-items:center;gap:.5rem;}
.pc-cat::before{content:'';display:block;width:16px;height:1px;background:var(--gold);}
.pc-title{font-family:'Cormorant Garamond',serif;font-size:1.38rem;font-weight:700;color:var(--white);line-height:1.2;margin-bottom:.9rem;}
.pc-desc{font-size:.855rem;color:rgba(255,255,255,.58);line-height:1.82;font-weight:300;margin-bottom:1.4rem;}
.pc-metrics{display:flex;gap:1.2rem;flex-wrap:wrap;padding:.9rem 0;border-top:1px solid var(--border);border-bottom:1px solid var(--border);margin-bottom:1.2rem;}
.pm-val{font-family:'Cormorant Garamond',serif;font-size:1.35rem;font-weight:600;color:var(--gold);line-height:1;}
.pm-key{font-size:.66rem;color:var(--muted);margin-top:.25rem;letter-spacing:.04em;}
.pc-tags{display:flex;flex-wrap:wrap;gap:.4rem;}
.ptag{font-size:.68rem;padding:.22rem .65rem;border:1px solid var(--border);border-radius:2px;color:rgba(255,255,255,.52);letter-spacing:.03em;transition:all .3s;}
.proj-card:hover .ptag{border-color:rgba(184,151,90,.3);color:rgba(255,255,255,.72);}
.proj-card.span-12{grid-column:span 12;}
.proj-card.span-7{grid-column:span 7;}
.proj-card.span-5{grid-column:span 5;}
.proj-card.span-6{grid-column:span 6;}
.proj-card.span-4{grid-column:span 4;}
.proj-card.span-12 .pc-inner{display:grid;grid-template-columns:1.1fr 1fr;gap:2.5rem;align-items:start;}
.proj-card.hidden{opacity:0!important;transform:scale(.96)!important;pointer-events:none;transition:opacity .35s,transform .35s!important;}

/* ── SKILLS ── */
#skills{background:var(--ink);}
.sk-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(265px,1fr));gap:1.5rem;}
.sk-card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:1.8rem;transition:border-color .3s,transform .3s;}
.sk-card:hover{border-color:var(--gold);transform:translateY(-4px);}
.sk-ico{font-size:1.55rem;margin-bottom:.9rem;}
.sk-name{font-family:'Cormorant Garamond',serif;font-size:1.05rem;font-weight:600;color:var(--gold);margin-bottom:.85rem;}
.tags{display:flex;flex-wrap:wrap;gap:.42rem;}
.tag{font-size:.7rem;padding:.25rem .65rem;border:1px solid var(--border);border-radius:2px;color:rgba(255,255,255,.58);}

/* ── EDUCATION ── */
#education{background:var(--deep);}
.edu-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:2rem;}
.edu-card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:2rem;position:relative;overflow:hidden;transition:border-color .3s,transform .3s;}
.edu-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--gold),transparent);}
.edu-card:hover{border-color:var(--gold);transform:translateY(-5px);}
.edu-deg{font-family:'Cormorant Garamond',serif;font-size:1.12rem;font-weight:700;color:var(--white);margin-bottom:.3rem;}
.edu-school{font-size:.87rem;color:var(--gold);font-weight:500;margin-bottom:.3rem;}
.edu-yr{font-size:.76rem;color:var(--muted);margin-bottom:.85rem;}
.edu-info{font-size:.84rem;color:rgba(255,255,255,.58);line-height:1.72;font-weight:300;}
.edu-courses{margin-top:.8rem;font-size:.78rem;color:var(--muted);}
.edu-courses span{color:rgba(255,255,255,.5);}

/* ── CERTIFICATIONS ── */
#certifications{background:var(--ink);}
.cert-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(255px,1fr));gap:1.4rem;}
.cert-card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:1.5rem;display:flex;gap:1rem;align-items:flex-start;transition:border-color .3s,transform .3s;}
.cert-card:hover{border-color:var(--gold);transform:translateY(-3px);}
.cert-ico{font-size:1.65rem;flex-shrink:0;}
.cert-n{font-weight:600;font-size:.92rem;color:var(--white);margin-bottom:.25rem;}
.cert-i{font-size:.78rem;color:var(--gold);margin-bottom:.2rem;}
.cert-d{font-size:.72rem;color:var(--muted);line-height:1.55;}

/* ── CONTACT ── */
#contact{background:var(--deep);}
.contact-wrap{max-width:700px;margin:0 auto;text-align:center;}
.contact-wrap .sub{font-size:.97rem;color:rgba(255,255,255,.58);line-height:1.9;font-weight:300;margin-bottom:2.4rem;}
.contact-row{display:flex;justify-content:center;gap:1rem;flex-wrap:wrap;}
.clink{display:flex;align-items:center;gap:.6rem;background:var(--card);border:1px solid var(--border);color:var(--cream);text-decoration:none;padding:.85rem 1.6rem;border-radius:2px;font-size:.8rem;font-weight:500;transition:border-color .3s,color .3s,transform .3s;cursor:none;}
.clink:hover{border-color:var(--gold);color:var(--gold);transform:translateY(-3px);}
.clink.gold-clink{background:var(--gold);color:var(--ink);border-color:var(--gold);}
.clink.gold-clink:hover{background:var(--gold2);color:var(--ink);}

/* ── FOOTER ── */
footer{background:#050d18;text-align:center;padding:2rem;font-size:.76rem;color:var(--muted);border-top:1px solid var(--border);}
footer a{color:var(--gold);text-decoration:none;}
::-webkit-scrollbar{width:3px;}
::-webkit-scrollbar-track{background:var(--ink);}
::-webkit-scrollbar-thumb{background:var(--gold);border-radius:2px;}

@media(max-width:900px){
  .hero-orb,.nav-links{display:none;}
  .about-grid{grid-template-columns:1fr;gap:3rem;}
  .proj-card.span-12,.proj-card.span-7,.proj-card.span-5,.proj-card.span-6,.proj-card.span-4{grid-column:span 12;}
  .proj-card.span-12 .pc-inner{grid-template-columns:1fr;}
}
@media(max-width:600px){section{padding:4.5rem 5%;}h1.hero-name{font-size:3rem;}.hero-actions{flex-direction:column;}.btn{text-align:center;}}
</style>
</head>
<body>

<div class="cursor" id="cur"></div>
<div class="cursor-ring" id="curRing"></div>

<!-- LOADER -->
<div id="loader">
  <div class="ld-name">RUDRA PRATAP SINGH</div>
  <div class="ld-tag">Finance · Strategy · Analytics</div>
  <div class="ld-bar"></div>
</div>

<!-- NAV -->
<nav id="nav">
  <div class="nav-logo">RPS</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#education">Education</a></li>
    <li><a href="#certifications">Certifications</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid-lines"></div>
  <div class="hero-content">
    <div class="hero-eyebrow"><i></i>MBA · Finance · Business Analytics<i></i></div>
    <h1 class="hero-name">Rudra Pratap<em>Singh</em></h1>
    <p class="hero-sub">MBA student specialising in Finance & Business Analytics — combining financial modeling expertise, data-driven market research, and real-world sales experience to drive strategic value at the world's leading firms.</p>
    <div class="hero-actions">
      <a href="#projects" class="btn btn-gold">View Projects</a>
      <a href="https://www.linkedin.com/in/rudrapratapsingh0001" target="_blank" class="btn btn-ghost">LinkedIn</a>
      <a href="Rudra_Pratap_Singh_Resume.pdf" download class="btn btn-resume">⬇ Download Resume</a>
    </div>
  </div>
  <div class="hero-orb">
    <div class="orb-ring"></div>
    <div class="orb-ring2"></div>
    <div class="orb-core"><div class="orb-init">RPS</div></div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="s-lbl reveal">Profile</div>
  <h2 class="s-title reveal">About Me</h2>
  <div class="s-rule reveal"></div>
  <div class="about-grid">
    <div class="about-text reveal-l">
      <p>MBA student at <strong>IILM University, Gurugram</strong> specialising in Finance and Business Analytics, backed by a <strong>BBA in Finance</strong> (CGPA 7.4/10) from Prestige Institute of Management & Research, Gwalior.</p>
      <p>My career spans financial sales at <strong>HDB Financial Services Ltd.</strong> — managing 20–30+ customer interactions weekly and maintaining 100% compliance — and community development at <strong>Shramik Bharti NGO</strong>, where I engaged 200+ beneficiaries through structured outreach programs.</p>
      <p>Currently conducting <strong>independent market analysis</strong> as a freelance business researcher, applying analytics frameworks to real-world SME challenges. I am seeking roles in <strong>Finance, Business Analytics, or Product Management</strong> where I can leverage financial modeling, stakeholder management, and strategic analysis.</p>
    </div>
    <div class="kpi-grid reveal">
      <div class="kpi"><div class="kpi-n">7.4</div><div class="kpi-l">BBA CGPA / 10</div></div>
      <div class="kpi"><div class="kpi-n">78</div><div class="kpi-l">CAT 2024 Percentile</div></div>
      <div class="kpi"><div class="kpi-n">227</div><div class="kpi-l">NMAT 2024 Score</div></div>
      <div class="kpi"><div class="kpi-n">30+</div><div class="kpi-l">Professionals Trained</div></div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="s-lbl reveal">Career Journey</div>
  <h2 class="s-title reveal">Experience</h2>
  <div class="s-rule reveal"></div>
  <div class="tl">

    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-date">Aug 2024 – Present</div>
      <div class="tl-role">Business & Market Researcher</div>
      <div class="tl-co">Freelance · Agra, Uttar Pradesh</div>
      <ul class="tl-bullets">
        <li>Conduct independent market analysis on customer pricing sensitivity and operational cost structures for local SMEs, translating insights into actionable business recommendations.</li>
        <li>Achieved 78 percentile in CAT 2024 and 227 in NMAT while concurrently managing multiple freelance research projects, demonstrating exceptional time management.</li>
        <li>Apply business analytics frameworks to identify cost optimisation opportunities and pricing strategies for SME clients across diverse sectors.</li>
      </ul>
    </div>

    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-date">Dec 2022 – Sep 2023</div>
      <div class="tl-role">Sales Executive</div>
      <div class="tl-co">HDB Financial Services Ltd. · Full-time · India</div>
      <ul class="tl-bullets">
        <li>Managed end-to-end sales lifecycle for retail financial products, conducting 20–30+ customer interactions weekly and consistently achieving monthly conversion targets.</li>
        <li>Executed documentation and eligibility assessments for loan products, maintaining 100% compliance with company policies and regulatory requirements.</li>
        <li>Gained hands-on exposure to NBFC operations, credit risk assessment fundamentals, and financial sales funnels, developing deep understanding of lending processes.</li>
        <li>Collaborated with cross-functional teams (credit, operations, customer service) to ensure seamless customer experience and process efficiency.</li>
      </ul>
    </div>

    <div class="tl-item">
      <div class="tl-dot"></div>
      <div class="tl-date">Aug 2022 – Sep 2022</div>
      <div class="tl-role">Project Intern</div>
      <div class="tl-co">Shramik Bharti (NGO) · Kanpur, Uttar Pradesh</div>
      <ul class="tl-bullets">
        <li>Organised and facilitated outreach programs, improving communication channels between the NGO and 200+ local beneficiaries through structured feedback mechanisms.</li>
        <li>Analysed ground-level qualitative and quantitative data to support implementation of public policy projects, creating impact reports and documentation.</li>
        <li>Developed stakeholder management skills working with government officials, community leaders, and beneficiaries across multiple touchpoints.</li>
      </ul>
    </div>

  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="s-lbl reveal">Portfolio of Work</div>
  <h2 class="s-title reveal">Projects & Case Studies</h2>
  <div class="s-rule reveal"></div>

  <div class="proj-filters reveal">
    <button class="pf-btn active" data-filter="all">All Projects</button>
    <button class="pf-btn" data-filter="finance">Finance & Valuation</button>
    <button class="pf-btn" data-filter="strategy">Strategy & Consulting</button>
    <button class="pf-btn" data-filter="analytics">Business Analytics</button>
    <button class="pf-btn" data-filter="market">Market Research</button>
  </div>

  <div class="proj-grid" id="projGrid">

    <!-- FEATURED -->
    <div class="proj-card span-12" data-cat="finance">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div>
          <div class="pc-cat">Finance & Valuation · Featured</div>
          <div class="pc-title">DCF Valuation & Three-Statement Financial Model — FMCG Sector</div>
          <div class="pc-desc">Built a fully integrated three-statement financial model (P&L, Balance Sheet, Cash Flow) for a mid-cap FMCG firm. Applied financial statement analysis and valuation techniques from Udemy Financial Analyst Certification training. Conducted bottom-up DCF using WACC, terminal growth assumptions, and EV/EBITDA peer benchmarking to arrive at an intrinsic value range.</div>
          <div class="pc-metrics">
            <div><div class="pm-val">3-Stmt</div><div class="pm-key">Integrated Model</div></div>
            <div><div class="pm-val">DCF + Comps</div><div class="pm-key">Valuation Methods</div></div>
            <div><div class="pm-val">3 Scenarios</div><div class="pm-key">Bull / Base / Bear</div></div>
            <div><div class="pm-val">±18%</div><div class="pm-key">Sensitivity Range</div></div>
          </div>
          <div class="pc-tags">
            <span class="ptag">MS Excel Advanced</span><span class="ptag">Financial Modeling</span>
            <span class="ptag">DCF</span><span class="ptag">WACC</span><span class="ptag">EV/EBITDA</span>
          </div>
        </div>
        <div>
          <div style="font-size:.72rem;letter-spacing:.15em;text-transform:uppercase;color:var(--gold);margin-bottom:.8rem;">Key Deliverables</div>
          <div class="pc-desc" style="margin-bottom:1.2rem;">Modeled revenue growth, EBIT margin expansion, working capital cycles, and capex schedules over a 5-year horizon. Stress-tested valuation under bull, base, and bear macro scenarios. Delivered a final investment note with a clear buy/hold/sell recommendation — structured identically to an equity research pitch book deliverable presented to senior stakeholders.</div>
          <div class="pc-tags">
            <span class="ptag">Scenario Analysis</span><span class="ptag">Investment Thesis</span>
            <span class="ptag">Pivot Tables</span><span class="ptag">VLOOKUP</span>
            <span class="ptag">Capital Structure</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Row 2 -->
    <div class="proj-card span-7" data-cat="market">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div class="pc-cat">Market Research · SME Analytics</div>
        <div class="pc-title">Pricing Sensitivity & Cost Structure Analysis for SME Clients</div>
        <div class="pc-desc">Conducted independent market analysis across multiple local small-scale businesses as a freelance researcher. Used analytics frameworks to map customer pricing sensitivity, identify operational cost inefficiencies, and translate findings into actionable business recommendations — directly informing pricing strategy revisions and cost optimisation for clients.</div>
        <div class="pc-metrics">
          <div><div class="pm-val">Multiple</div><div class="pm-key">SME Clients</div></div>
          <div><div class="pm-val">Cost + Price</div><div class="pm-key">Dual Analysis</div></div>
          <div><div class="pm-val">Actionable</div><div class="pm-key">Recommendations</div></div>
        </div>
        <div class="pc-tags">
          <span class="ptag">Market Analysis</span><span class="ptag">Pricing Strategy</span>
          <span class="ptag">Cost Optimisation</span><span class="ptag">Google Analytics</span>
        </div>
      </div>
    </div>

    <div class="proj-card span-5" data-cat="analytics">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div class="pc-cat">Business Analytics</div>
        <div class="pc-title">Sales Performance Dashboard — NBFC Retail Products</div>
        <div class="pc-desc">Designed a Power BI dashboard consolidating weekly sales KPIs and conversion metrics from HDB Financial Services CRM data. Identified performance patterns across customer segments to highlight high-conversion profiles and pipeline gaps, enabling targeted sales focus.</div>
        <div class="pc-metrics">
          <div><div class="pm-val">20–30+</div><div class="pm-key">Weekly Interactions</div></div>
          <div><div class="pm-val">100%</div><div class="pm-key">Compliance Rate</div></div>
        </div>
        <div class="pc-tags">
          <span class="ptag">Power BI</span><span class="ptag">CRM Systems</span>
          <span class="ptag">Data Visualisation</span>
        </div>
      </div>
    </div>

    <!-- Row 3 -->
    <div class="proj-card span-4" data-cat="strategy">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div class="pc-cat">Strategy & Product</div>
        <div class="pc-title">Product Lifecycle & User Research Framework</div>
        <div class="pc-desc">Applied Product Management Insights certification frameworks (LinkedIn) to map a product lifecycle for a consumer-facing fintech feature. Developed a user research plan, defined success metrics, and proposed an agile sprint structure aligned to product-market fit goals.</div>
        <div class="pc-metrics">
          <div><div class="pm-val">Agile</div><div class="pm-key">Methodology</div></div>
          <div><div class="pm-val">PMF</div><div class="pm-key">Framework</div></div>
        </div>
        <div class="pc-tags">
          <span class="ptag">Product Management</span><span class="ptag">User Research</span><span class="ptag">Agile</span>
        </div>
      </div>
    </div>

    <div class="proj-card span-4" data-cat="finance">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div class="pc-cat">Finance & Credit</div>
        <div class="pc-title">Credit Risk Assessment — NBFC Loan Portfolio Study</div>
        <div class="pc-desc">Leveraged hands-on NBFC exposure from HDB Financial Services to conduct a structured study of credit risk fundamentals. Mapped the loan origination funnel, analysed eligibility parameters, and benchmarked NPA risk indicators against sector norms using publicly available NBFC data.</div>
        <div class="pc-metrics">
          <div><div class="pm-val">NPA</div><div class="pm-key">Risk Benchmarked</div></div>
          <div><div class="pm-val">Full Funnel</div><div class="pm-key">Loan Lifecycle</div></div>
        </div>
        <div class="pc-tags">
          <span class="ptag">Credit Risk</span><span class="ptag">NBFC</span><span class="ptag">Financial Analysis</span>
        </div>
      </div>
    </div>

    <div class="proj-card span-4" data-cat="market">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div class="pc-cat">Market Research · NGO</div>
        <div class="pc-title">Community Impact Assessment — Shramik Bharti NGO</div>
        <div class="pc-desc">Analysed ground-level qualitative and quantitative data across 200+ beneficiaries at Shramik Bharti. Created structured impact reports for public policy implementation projects, combining data collection, stakeholder feedback mechanisms, and policy outcome documentation.</div>
        <div class="pc-metrics">
          <div><div class="pm-val">200+</div><div class="pm-key">Beneficiaries</div></div>
          <div><div class="pm-val">Multi-tier</div><div class="pm-key">Stakeholders</div></div>
        </div>
        <div class="pc-tags">
          <span class="ptag">Impact Assessment</span><span class="ptag">Data Collection</span><span class="ptag">Policy Analysis</span>
        </div>
      </div>
    </div>

    <!-- Row 4 -->
    <div class="proj-card span-6" data-cat="analytics">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div class="pc-cat">Business Analytics · Strategy</div>
        <div class="pc-title">Competitive Benchmarking — Indian NBFC Sector</div>
        <div class="pc-desc">Performed a comparative analysis of five NBFCs across NPA ratios, capital adequacy, ROA, and growth metrics. Built a weighted scoring matrix to rank competitive positioning and highlight strategic white-space opportunities — structured as a Big 4 style due-diligence deliverable with Power BI visualisations and Excel modelling.</div>
        <div class="pc-metrics">
          <div><div class="pm-val">5 Firms</div><div class="pm-key">Benchmarked</div></div>
          <div><div class="pm-val">12 Metrics</div><div class="pm-key">Analyzed</div></div>
          <div><div class="pm-val">Scoring Matrix</div><div class="pm-key">Output</div></div>
        </div>
        <div class="pc-tags">
          <span class="ptag">Competitive Analysis</span><span class="ptag">Power BI</span>
          <span class="ptag">NPA Ratios</span><span class="ptag">Due Diligence</span>
        </div>
      </div>
    </div>

    <div class="proj-card span-6" data-cat="strategy">
      <div class="pc-bar"></div>
      <div class="pc-inner">
        <div class="pc-cat">Strategy & Consulting</div>
        <div class="pc-title">Market Entry Strategy — D2C Brand in Tier-2 Indian Cities</div>
        <div class="pc-desc">Developed a go-to-market strategy for a direct-to-consumer startup targeting Tier-2 cities. Used Porter's Five Forces, SWOT analysis, and customer segmentation to evaluate distribution channels and pricing architecture. Delivered a phased entry roadmap with risk-adjusted financial projections across four revenue scenarios.</div>
        <div class="pc-metrics">
          <div><div class="pm-val">12 Cities</div><div class="pm-key">Analyzed</div></div>
          <div><div class="pm-val">3-Phase</div><div class="pm-key">GTM Roadmap</div></div>
          <div><div class="pm-val">4 Scenarios</div><div class="pm-key">Revenue Models</div></div>
        </div>
        <div class="pc-tags">
          <span class="ptag">Porter's 5 Forces</span><span class="ptag">SWOT</span>
          <span class="ptag">Market Sizing</span><span class="ptag">GTM Strategy</span>
        </div>
      </div>
    </div>

  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="s-lbl reveal">Competencies</div>
  <h2 class="s-title reveal">Skills & Expertise</h2>
  <div class="s-rule reveal"></div>
  <div class="sk-grid">
    <div class="sk-card reveal">
      <div class="sk-ico">💰</div>
      <div class="sk-name">Finance & Analytics</div>
      <div class="tags"><span class="tag">Financial Analysis</span><span class="tag">Financial Modeling</span><span class="tag">Cost Accounting</span><span class="tag">Budgeting</span><span class="tag">Valuation</span><span class="tag">Credit Risk Assessment</span><span class="tag">Data Interpretation</span></div>
    </div>
    <div class="sk-card reveal">
      <div class="sk-ico">🛠</div>
      <div class="sk-name">Tools & Technologies</div>
      <div class="tags"><span class="tag">MS Excel Advanced</span><span class="tag">VLOOKUP</span><span class="tag">Pivot Tables</span><span class="tag">Power BI</span><span class="tag">Google Analytics</span><span class="tag">CRM Systems</span></div>
    </div>
    <div class="sk-card reveal">
      <div class="sk-ico">🎯</div>
      <div class="sk-name">Business Skills</div>
      <div class="tags"><span class="tag">Stakeholder Management</span><span class="tag">Strategic Analysis</span><span class="tag">Market Research</span><span class="tag">Sales Strategy</span><span class="tag">Product Management</span><span class="tag">Project Coordination</span></div>
    </div>
    <div class="sk-card reveal">
      <div class="sk-ico">🧠</div>
      <div class="sk-name">Soft Skills</div>
      <div class="tags"><span class="tag">Team Leadership</span><span class="tag">Cross-Functional Collaboration</span><span class="tag">Problem Solving</span><span class="tag">Communication</span><span class="tag">Adaptability</span><span class="tag">Time Management</span></div>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section id="education">
  <div class="s-lbl reveal">Academic Background</div>
  <h2 class="s-title reveal">Education</h2>
  <div class="s-rule reveal"></div>
  <div class="edu-grid">
    <div class="edu-card reveal">
      <div class="edu-deg">MBA – Finance & Business Analytics</div>
      <div class="edu-school">IILM University, Gurugram, Haryana</div>
      <div class="edu-yr">Apr 2025 – Aug 2027</div>
      <div class="edu-info">Specialising in Finance (General) and Business Analytics at a leading Gurugram management institution.</div>
      <div class="edu-courses">Key Coursework: <span>Corporate Finance · Business Analytics · Marketing Management · Organisational Behaviour</span></div>
    </div>
    <div class="edu-card reveal">
      <div class="edu-deg">BBA – Finance (General)</div>
      <div class="edu-school">Prestige Institute of Management & Research, Gwalior, MP</div>
      <div class="edu-yr">Jul 2020 – Oct 2023 · CGPA: 7.4 / 10</div>
      <div class="edu-info">Built core competencies in Financial Modeling, Corporate Finance, and Business Administration. Led as Head of Group Seminars, served on the Discipline Committee, and contributed to the Spandan Cultural Festival.</div>
    </div>
  </div>
</section>

<!-- CERTIFICATIONS -->
<section id="certifications">
  <div class="s-lbl reveal">Credentials</div>
  <h2 class="s-title reveal">Certifications</h2>
  <div class="s-rule reveal"></div>
  <div class="cert-grid">
    <div class="cert-card reveal">
      <div class="cert-ico">📈</div>
      <div>
        <div class="cert-n">Financial Analyst Certification</div>
        <div class="cert-i">Udemy</div>
        <div class="cert-d">Comprehensive training in financial statement analysis, valuation techniques, and investment fundamentals.</div>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-ico">💡</div>
      <div>
        <div class="cert-n">Product Management Insights</div>
        <div class="cert-i">LinkedIn Learning</div>
        <div class="cert-d">Product lifecycle management, user research methodologies, and agile development frameworks.</div>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-ico">🟢</div>
      <div>
        <div class="cert-n">Google Digital Training — Trainer Certification</div>
        <div class="cert-i">Google · Asia Centre</div>
        <div class="cert-d">Certified to deliver digital marketing & analytics training. Trained 30+ professionals under the mentorship of Dr. Sanjay Gathia (Asia Centre × Google).</div>
      </div>
    </div>
    <div class="cert-card reveal">
      <div class="cert-ico">🔒</div>
      <div>
        <div class="cert-n">Digital Security Training (DST)</div>
        <div class="cert-i">Asia Centre × Google · WISCOMP</div>
        <div class="cert-d">Cybersecurity fundamentals, data protection, and digital risk management — organised by Asia Centre, Google, and WISCOMP.</div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-wrap">
    <div class="s-lbl reveal">Get In Touch</div>
    <h2 class="s-title reveal">Let's Connect</h2>
    <div class="s-rule reveal" style="margin:1rem auto 1.8rem;"></div>
    <p class="sub reveal">Open to internship opportunities, consulting engagements, case competitions, and strategic conversations around finance, analytics, and business strategy. Let's build something great together.</p>
    <div class="contact-row reveal">
      <a href="https://www.linkedin.com/in/rudrapratapsingh0001" target="_blank" class="clink">🔗 LinkedIn</a>
      <a href="mailto:rudrapratapsinghchauhan0011@gmail.com" class="clink">✉️ Gmail</a>
      <a href="mailto:rudrachauhan0011@icloud.com" class="clink">✉️ iCloud Mail</a>
      <a href="tel:+918960669802" class="clink">📞 +91 896-066-9802</a>
      <a href="Rudra_Pratap_Singh_Resume.pdf" download class="clink gold-clink">⬇ Download Resume</a>
    </div>
  </div>
</section>

<footer>
  <p>© 2026 Rudra Pratap Singh &nbsp;·&nbsp; Gurugram, Haryana, India &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/rudrapratapsingh0001" target="_blank">linkedin.com/in/rudrapratapsingh0001</a></p>
</footer>

<script>
/* ── CURSOR ── */
const cur=document.getElementById('cur'),ring=document.getElementById('curRing');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;cur.style.left=mx+'px';cur.style.top=my+'px';});
(function lerp(){rx+=(mx-rx)*.14;ry+=(my-ry)*.14;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(lerp);})();
document.querySelectorAll('a,button').forEach(el=>{
  el.addEventListener('mouseenter',()=>{ring.style.width='50px';ring.style.height='50px';cur.style.transform='translate(-50%,-50%) scale(1.8)';});
  el.addEventListener('mouseleave',()=>{ring.style.width='36px';ring.style.height='36px';cur.style.transform='translate(-50%,-50%) scale(1)';});
});

/* ── LOADER ── */
window.addEventListener('load',()=>setTimeout(()=>document.getElementById('loader').classList.add('done'),2100));

/* ── NAV SCROLL ── */
window.addEventListener('scroll',()=>document.getElementById('nav').classList.toggle('scrolled',scrollY>60));

/* ── SCROLL REVEAL ── */
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting)e.target.classList.add('on');}),{threshold:.1});
document.querySelectorAll('.reveal,.reveal-l,.tl-item,.proj-card').forEach((el,i)=>{
  el.style.transitionDelay=(i%6)*0.07+'s';
  io.observe(el);
});

/* ── PROJECT FILTER ── */
const cards=[...document.querySelectorAll('.proj-card')];
document.querySelectorAll('.pf-btn').forEach(btn=>{
  btn.addEventListener('click',()=>{
    document.querySelectorAll('.pf-btn').forEach(b=>b.classList.remove('active'));
    btn.classList.add('active');
    const f=btn.dataset.filter;
    cards.forEach(c=>c.classList.toggle('hidden',f!=='all'&&c.dataset.cat!==f));
  });
});
</script>
</body>
</html>
