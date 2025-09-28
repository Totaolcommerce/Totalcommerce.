:root{
  --max-width: 1100px;
  --gap: 1.2rem;
  --accent: #0b78d1;
  --muted: #6b7280;
  --bg: #ffffff;
  --card: #f8fafc;
  --radius: 12px;
  --container-padding: 24px;
  font-size: 16px;
  color-scheme: light;
}
*{box-sizing:border-box}
html,body{margin:0;height:100%}
body{
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  color:#111827;
  background:var(--bg);
  line-height:1.45;
}
.container{max-width:var(--max-width);margin:0 auto;padding:0 var(--container-padding)}
.header-inner{display:flex;align-items:center;justify-content:space-between;padding:14px 0}
.logo{font-weight:700;text-decoration:none;color:inherit}
.nav{display:flex;gap:16px}
.nav a{color:inherit;text-decoration:none;font-weight:600}
#navToggle{display:none}

.hero{padding:64px 0;text-align:center}
.hero h1{margin:0 0 10px;font-size:2rem}
.btn{display:inline-block;padding:10px 16px;border-radius:8px;background:var(--accent);color:#fff;text-decoration:none;font-weight:600}
.btn.outline{background:transparent;border:2px solid var(--accent);color:var(--accent);margin-left:8px}

.about{padding:48px 0}
.about-inner{display:flex;gap:24px;align-items:center}
.profile{width:120px;height:120px;border-radius:12px;object-fit:cover}

.projects{padding:48px 0}
.project-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:var(--gap)}
.project{background:var(--card);padding:14px;border-radius:10px;box-shadow:0 6px 18px rgba(15,23,42,0.06)}
.project img{width:100%;border-radius:8px;height:140px;object-fit:cover}
.project h3{margin:10px 0 6px}
.project p{margin:0 0 10px;color:var(--muted)}
.links a{margin-right:10px;text-decoration:none;font-weight:600;color:var(--accent)}

.site-footer{padding:24px 0;text-align:center;color:var(--muted)}

@media (max-width:720px){
  .about-inner{flex-direction:column;text-align:center}
  .nav{display:none}
  #navToggle{display:inline-block}
  #mainNav.open{display:flex;flex-direction:column;gap:8px;margin-top:12px}
}
:root{
  --max-width: 1100px;
  --gap: 1.2rem;
  --accent: #0b78d1;
  --muted: #6b7280;
  --bg: #ffffff;
  --card: #f8fafc;
  --radius: 12px;
  --container-padding: 24px;
  font-size: 16px;
  color-scheme: light;
}
*{box-sizing:border-box}
html,body{margin:0;height:100%}
body{
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  color:#111827;
  background:var(--bg);
  line-height:1.45;
}
.container{max-width:var(--max-width);margin:0 auto;padding:0 var(--container-padding)}
.header-inner{display:flex;align-items:center;justify-content:space-between;padding:14px 0}
.logo{font-weight:700;text-decoration:none;color:inherit}
.nav{display:flex;gap:16px}
.nav a{color:inherit;text-decoration:none;font-weight:600}
#navToggle{display:none}

.hero{padding:64px 0;text-align:center}
.hero h1{margin:0 0 10px;font-size:2rem}
.btn{display:inline-block;padding:10px 16px;border-radius:8px;background:var(--accent);color:#fff;text-decoration:none;font-weight:600}
.btn.outline{background:transparent;border:2px solid var(--accent);color:var(--accent);margin-left:8px}

.about{padding:48px 0}
.about-inner{display:flex;gap:24px;align-items:center}
.profile{width:120px;height:120px;border-radius:12px;object-fit:cover}

.projects{padding:48px 0}
.project-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:var(--gap)}
.project{background:var(--card);padding:14px;border-radius:10px;box-shadow:0 6px 18px rgba(15,23,42,0.06)}
.project img{width:100%;border-radius:8px;height:140px;object-fit:cover}
.project h3{margin:10px 0 6px}
.project p{margin:0 0 10px;color:var(--muted)}
.links a{margin-right:10px;text-decoration:none;font-weight:600;color:var(--accent)}

.site-footer{padding:24px 0;text-align:center;color:var(--muted)}

@media (max-width:720px){
  .about-inner{flex-direction:column;text-align:center}
  .nav{display:none}
  #navToggle{display:inline-block}
  #mainNav.open{display:flex;flex-direction:column;gap:8px;margin-top:12px}
}
// small helpers: year, smooth scroll, mobile nav toggle
document.getElementById('year').textContent = new Date().getFullYear();

document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click', function(e){
    const href = this.getAttribute('href');
    if(href.startsWith('#')){
      e.preventDefault();
      const el = document.querySelector(href);
      if(el) el.scrollIntoView({behavior:'smooth', block:'start'});
      // close mobile nav if open
      const nav = document.getElementById('mainNav');
      if(nav && nav.classList.contains('open')) {
        nav.classList.remove('open');
        document.getElementById('navToggle').setAttribute('aria-expanded','false');
      }
    }
  });
});

const toggle = document.getElementById('navToggle');
if(toggle){
  toggle.addEventListener('click', ()=>{
    const nav = document.getElementById('mainNav');
    const open = nav.classList.toggle('open');
    toggle.setAttribute('aria-expanded', open ? 'true' : 'false');
  });
}
