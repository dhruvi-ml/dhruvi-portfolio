[Dhruvi Patel – Portfolio.html](https://github.com/user-attachments/files/36839180/Dhruvi.Patel.Portfolio.html)
# dhruvi-portfolio
personal portfolio website build with html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Dhruvi Patel – Portfolio</title>
<meta name="claude:search" content="A professional portfolio for a computer engineering diploma graduate with Python and Machine Learning internships who edits video and photos and creates study tutorials. Sections: introduction, about, skills, experience, tutorials, contact and resume download. Clean layout with a large name headline.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#F4F2FB;--surface:#FFFFFF;--ink:#1C1A3A;--muted:#5E5B7D;--accent:#5B3DF5;--accent-ink:#FFFFFF;--pop:#FFB84D;--line:#DAD6EE;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14122B;--surface:#1F1C3F;--ink:#F0EEFF;--muted:#A9A5CF;--accent:#8B74FF;--accent-ink:#14122B;--pop:#FFB84D;--line:#34305E;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#14122B;--surface:#1F1C3F;--ink:#F0EEFF;--muted:#A9A5CF;--accent:#8B74FF;--accent-ink:#14122B;--pop:#FFB84D;--line:#34305E;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 17px/1.65 "DM Sans",system-ui,sans-serif}
h1,h2,h3{font-family:"Bricolage Grotesque",system-ui,sans-serif;line-height:1.05;margin:0}
a{color:inherit}
:focus-visible{outline:3px solid var(--accent);outline-offset:3px}
.wrap{max-width:1040px;margin:0 auto;padding:0 24px}
header{display:flex;justify-content:space-between;align-items:center;padding:22px 0;flex-wrap:wrap;gap:12px}
.logo{font-family:"Bricolage Grotesque",sans-serif;font-weight:800;font-size:22px;text-decoration:none}
nav{display:flex;gap:22px;flex-wrap:wrap}
nav a{text-decoration:none;color:var(--muted);font-weight:500}
nav a:hover{color:var(--accent)}
.hero{padding:56px 0 88px}
.hero h1{font-size:clamp(52px,12vw,132px);font-weight:800;letter-spacing:-.035em}
.hero h1 span{display:block;color:var(--accent)}
.hero p{max-width:34em;font-size:20px;color:var(--muted);margin:28px 0 36px}
.btns{display:flex;gap:14px;flex-wrap:wrap}
.btn{display:inline-block;padding:14px 26px;border-radius:999px;font-weight:500;text-decoration:none;border:2px solid var(--ink)}
.btn.main{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn:hover{background:var(--pop);border-color:var(--pop);color:#1C1A3A}
section{padding:72px 0;border-top:1px solid var(--line)}
section>.wrap>h2{font-size:clamp(34px,6vw,56px);margin-bottom:32px;letter-spacing:-.02em}
.about{display:grid;grid-template-columns:1fr 1fr;gap:40px}
.about p{margin:0 0 16px;color:var(--muted)}
.facts{list-style:none;margin:0;padding:0;display:grid;gap:12px}
.facts li{background:var(--surface);border-radius:14px;padding:16px 20px;display:flex;justify-content:space-between;gap:12px}
.facts b{font-family:"Bricolage Grotesque",sans-serif}
.skills{display:flex;flex-wrap:wrap;gap:12px}
.skills span{background:var(--surface);border:2px solid var(--line);border-radius:999px;padding:10px 20px;font-weight:500}
.projects{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:22px}
.card{background:var(--surface);border-radius:22px;padding:28px;display:flex;flex-direction:column;gap:12px;min-height:240px}
.card:nth-child(1){border-top:8px solid var(--accent)}
.card:nth-child(2){border-top:8px solid var(--pop)}
.card:nth-child(3){border-top:8px solid var(--ink)}
.card h3{font-size:26px}
.card p{margin:0;color:var(--muted)}
.card small{margin-top:auto;font-weight:500;color:var(--accent)}
.contact p{font-size:20px;color:var(--muted);max-width:30em;margin:0 0 24px}
.big{font-family:"Bricolage Grotesque",sans-serif;font-weight:800;font-size:clamp(24px,5vw,44px);color:var(--accent);word-break:break-all}
footer{padding:32px 0 48px;color:var(--muted);font-size:15px;border-top:1px solid var(--line)}
@media (max-width:720px){.about{grid-template-columns:1fr}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<div class="wrap">
<header>
<a class="logo" href="#top">Dhruvi Patel</a>
<nav aria-label="Main">
<a href="#about">About</a><a href="#skills">Skills</a><a href="#experience">Experience</a><a href="#tutorials">Tutorials</a><a href="#contact">Contact</a>
</nav>
</header>
<main id="top">
<div class="hero">
<h1>Dhruvi Patel <span>Computer engineer and creator.</span></h1>
<p>Computer Engineering diploma graduate from GTU with internship experience in Python and Machine Learning. I also edit videos and photos, and create study tutorials that make learning simple.</p>
<div class="btns"><a class="btn main" id="resume" href="/_blob/702fed92f14ff10571c85d23570b24e4" target="_blank" rel="noopener">Download resume</a><a class="btn" href="#contact">Get in touch</a></div>
</div>
</main>
</div>

<section id="about"><div class="wrap">
<h2>About</h2>
<div class="about">
<div>
<p>I completed my Diploma in Computer Engineering from Gujarat Technological University (GTU) in 2026. I completed internships in Python and Machine Learning, and I am looking for an entry-level role where I can apply my technical skills and keep learning.</p>
<p>Alongside development, I create study tutorials on YouTube and LinkedIn that help students understand their subjects clearly and step by step.</p>
</div>
<ul class="facts">
<li><b>Location</b><span>Bilimora, Navsari, Gujarat</span></li>
<li><b>Education</b><span>Diploma in Computer Engineering, GTU (2026)</span></li>
<li><b>Languages</b><span>Gujarati, Hindi, English</span></li>
</ul>
</div>
</div></section>

<section id="skills"><div class="wrap">
<h2>Skills</h2>
<div class="skills"><span>Python</span><span>Machine Learning</span><span>HTML</span><span>Computer Concepts (CCC)</span><span>Video editing</span><span>Photo editing</span><span>Study tutorials</span></div>
</div></section>

<section id="experience"><div class="wrap">
<h2>Internship experience</h2>
<div class="projects">
<article class="card"><h3>Python Intern</h3><p>Liftdrive, Surat. Gained hands-on experience in core Python concepts and programming architecture, and assisted in implementing application logic and design models.</p><small>Python</small></article>
<article class="card"><h3>Machine Learning Intern</h3><p>MGITER, Navsari. Built foundations in machine learning models and data preprocessing, and explored data structures and core algorithms under expert guidance.</p><small>Machine Learning</small></article>
</div>
</div></section>

<section id="tutorials"><div class="wrap">
<h2>Study tutorials</h2>
<div class="projects">
<article class="card"><h3>YouTube</h3><p>Step-by-step video tutorials that explain study topics in simple language.</p><small><a href="https://www.youtube.com/@codeconnector" target="_blank" rel="noopener">Watch on YouTube</a></small></article>
<article class="card"><h3>LinkedIn</h3><p>Short study notes and learning tips for students.</p><small><a href="https://www.linkedin.com/in/dhruvi-patel-76b2273b6" target="_blank" rel="noopener">View LinkedIn profile</a></small></article>
</div>
</div></section>

<section id="contact"><div class="wrap contact">
<h2>Contact</h2>
<p>Looking for an intern or entry-level team member, or want to collaborate? Send me an email and I will reply soon.</p>
<a class="big" href="mailto:dhruvip307@gmail.com">dhruvip307@gmail.com</a>
</div></section>

<footer><div class="wrap">© 2026 Dhruvi Patel. All rights reserved.</div></footer>
</body>
</html>
