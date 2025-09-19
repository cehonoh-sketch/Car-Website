# Car-Website
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cars · Frontend Portfolio</title>
  <meta name="description" content="Frontend portfolio — car projects, demos and case studies." />
  <link rel="icon" href="data:;base64,iVBORw0KGgo=">
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --muted:#94a3b8; --accent:#ff6b6b; --glass: rgba(255,255,255,0.03);
      --radius:12px; --gap:18px; --maxw:1100px; --fw-sans: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family:var(--fw-sans); background:linear-gradient(180deg,#071026 0%, #08111b 100%); color:#e6eef8; -webkit-font-smoothing:antialiased;
      padding:32px 16px;
      display:flex; justify-content:center;
    }
    .site{width:100%; max-width:var(--maxw)}

    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#ffa94d);display:flex;align-items:center;justify-content:center;font-weight:700;color:#071022}
    .brand h1{margin:0;font-size:18px}
    nav{display:flex;gap:12px;align-items:center}
    nav a{color:var(--muted);text-decoration:none;font-size:14px}
    .hero{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent); border-radius:var(--radius); padding:22px;display:flex;gap:18px;align-items:center;margin-bottom:20px}
    .hero-left{flex:1}
    .hero h2{margin:0 0 8px 0;font-size:22px}
    .hero p{margin:0;color:var(--muted)}
    .cta{margin-top:12px}
    .btn{background:var(--accent); color:#071022; border:none;padding:10px 14px;border-radius:10px;cursor:pointer;font-weight:600}
    .search-row{display:flex;gap:12px;align-items:center;margin-top:14px}
    input[type=search]{flex:1;padding:10px 12px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:var(--glass);color:inherit}

    main{margin-top:10px}
    .controls{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:14px}
    .chip{background:transparent;border:1px solid rgba(255,255,255,0.04);padding:8px 10px;border-radius:999px;cursor:pointer;color:var(--muted)}
    .chip.active{background:rgba(255,255,255,0.04);color:var(--accent);border-color:rgba(255,107,107,0.18)}

    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:var(--gap)}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);padding:12px;border-radius:14px;border:1px solid rgba(255,255,255,0.03);display:flex;flex-direction:column;gap:10px}
    .thumb{height:150px;border-radius:10px;background-size:cover;background-position:center;box-shadow:inset 0 -30px 40px rgba(0,0,0,0.35)}
    .card h3{margin:0;font-size:16px}
    .meta{display:flex;justify-content:space-between;color:var(--muted);font-size:13px}
    .tags{display:flex;gap:8px;flex-wrap:wrap}
    .tag{background:rgba(255,255,255,0.02);padding:6px 8px;border-radius:8px;font-size:12px;color:var(--muted)}
    .row{display:flex;gap:10px;align-items:center}
    .actions{display:flex;gap:8px;margin-top:auto}
    .ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 10px;border-radius:10px;color:var(--muted);cursor:pointer}

    footer{margin-top:22px;color:var(--muted);font-size:13px;text-align:center}

    /* modal */
    .modal-back{position:fixed;inset:0;background:rgba(0,0,0,0.45);display:none;align-items:center;justify-content:center;padding:24px}
    .modal{width:100%;max-width:920px;background:#081020;padding:18px;border-radius:14px;border:1px solid rgba(255,255,255,0.03)}
    .modal .thumb{height:260px}
    .close{background:transparent;border:none;color:var(--muted);cursor:pointer;font-size:16px}

    /* responsive */
    @media (max-width:640px){
      .hero{flex-direction:column;align-items:flex-start}
      header{flex-direction:column;align-items:flex-start;gap:12px}
    }
  </style>
</head>
<body>
  <div class="site">
    <header>
      <div class="brand">
        <div class="logo">CR</div>
        <div>
          <h1>Cars — Frontend Portfolio</h1>
          <div style="font-size:13px;color:var(--muted)">Clean UI, responsive demos & small case-studies</div>
        </div>
      </div>
      <nav>
        <a href="#projects">Projects</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <section class="hero" aria-labelledby="hero-title">
      <div class="hero-left">
        <h2 id="hero-title">Hi — I'm Wizzo. An upcoming Frontend developer.</h2>
        <p>Specialising in responsive layouts, micro-interactions and clean component structure. This demo site shows car-themed projects: galleries, configurators, and small apps.</p>
        <div class="cta">
          <button class="btn" id="viewProjects">View projects</button>
        </div>
        <div class="search-row">
          <input id="search" type="search" placeholder="Search projects, e.g. 'gallery' or 'configurator'" />
          <select id="sort">
            <option value="new">Newest</option>
            <option value="old">Oldest</option>
          </select>
        </div>
      </div>
      <div style="width:320px;">
        <img src="https://images.unsplash.com/photo-1542362567-b07e54358753?auto=format&fit=crop&w=600&q=60" alt="car hero" style="width:100%;border-radius:12px;display:block;box-shadow:0 10px 30px rgba(3,7,18,0.6)"/>
      </div>
    </section>

    <main>
      <div class="controls" aria-hidden="false">
        <button class="chip active" data-filter="all">All</button>
        <button class="chip" data-filter="gallery">Gallery</button>
        <button class="chip" data-filter="ui">UI</button>
        <button class="chip" data-filter="app">App</button>
      </div>

      <section id="projects" class="grid" aria-live="polite"></section>

      <section id="about" style="margin-top:22px;background:var(--glass);padding:14px;border-radius:12px">
        <h3 style="margin-top:0">About this portfolio</h3>
        <p style="color:var(--muted)">Built with plain HTML, CSS and vanilla JavaScript. Replace project entries below in the <code>projects</code> array inside <code>&lt;script&gt;</code>. Each card links to a live demo and the GitHub repo for the code.</p>
      </section>

      <section id="contact" style="margin-top:16px;display:flex;justify-content:space-between;gap:12px;align-items:center">
        <div>
          <h3 style="margin:0 0 8px 0">Contact</h3>
          <p style="color:var(--muted);margin:0 0 8px 0">Email — <a id="emailLink" href="mailto:chukwuebukaemmanuel2006@gmail.com?subject=Frontend%20work%20inquiry">you@example.com</a></p>
          <div style="color:var(--muted);font-size:13px">Resume · <a href="#">Download</a> · GitHub · <a href="#">your-github</a></div>
        </div>
        <div>
          <button class="ghost" id="copyLink">Copy portfolio link</button>
          <button class="btn" id="hire">Get hired</button>
        </div>
      </section>

      <footer>Built with HTML • CSS • JavaScript — replace images & project links before sharing.</footer>
    </main>
  </div>

  <div class="modal-back" id="modalBack" role="dialog" aria-modal="true">
    <div class="modal" role="document">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <h3 id="modalTitle">Project title</h3>
        <button class="close" id="closeModal">✕</button>
      </div>
      <div class="thumb" id="modalThumb" style="background-image:url('');"></div>
      <p id="modalDesc" style="color:var(--muted);margin-top:10px"></p>
      <div style="display:flex;gap:8px;margin-top:12px">
        <a id="modalLive" class="btn" href="#" target="_blank">Open demo</a>
        <a id="modalCode" class="ghost" href="#" target="_blank">View code</a>
      </div>
    </div>
  </div>

  <script>
    // --- PROJECT DATA ---
    const projects = [
      {
        id: 'p-1',
        title: 'Car Gallery — Masonry grid',
        desc: 'Responsive gallery with CSS masonry, lazy-loading thumbnails and lightbox demo.',
        img: 'https://images.unsplash.com/photo-1502877338535-766e1452684a?auto=format&fit=crop&w=1200&q=60',
        tags: ['gallery','ui'],
        live: '#',
        code: '#'
      },
      {
        id: 'p-2',
        title: 'Configurator — Paint & Wheels',
        desc: 'Small configurator demo: choose color, wheels and preview the car image using canvas compositing.',
        img: 'https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1200&q=60',
        tags: ['app','ui'],
        live: '#',
        code: '#'
      },
      {
        id: 'p-3',
        title: 'Car Stats Dashboard (UI)',
        desc: 'Dashboard showing car metrics and interactive filters — useful demo for data-driven UI.',
        img: 'https://images.unsplash.com/photo-1511919884226-fd3cad34687c?auto=format&fit=crop&w=1200&q=60',
        tags: ['ui'],
        live: '#',
        code: '#'
      }
    ];

    // --- RENDER ---
    const projectsNode = document.getElementById('projects');
    const chips = Array.from(document.querySelectorAll('.chip'));
    const search = document.getElementById('search');
    const sort = document.getElementById('sort');

    function renderProjects(filter = 'all', q = ''){
      const ql = q.trim().toLowerCase();
      let list = projects.slice();
      if(filter !== 'all') list = list.filter(p=>p.tags.includes(filter));
      if(ql) list = list.filter(p=> (p.title + ' ' + p.desc + ' ' + p.tags.join(' ')).toLowerCase().includes(ql));
      if(sort.value === 'new') list = list.reverse();

      projectsNode.innerHTML = list.map(p=>`
        <article class="card" data-id="${p.id}">
          <div class="thumb" style="background-image:url('${p.img}')" role="img" aria-label="${p.title}"></div>
          <h3>${p.title}</h3>
          <div class="meta"><div class="tags">${p.tags.map(t=>`<span class="tag">${t}</span>`).join('')}</div><div style="color:var(--muted)">2025</div></div>
          <p style="color:var(--muted);margin:0;font-size:14px">${p.desc}</p>
          <div class="actions">
            <button class="ghost" data-action="open" data-id="${p.id}">Details</button>
            <a class="ghost" href="${p.code}" target="_blank">Code</a>
            <a class="btn" href="${p.live}" target="_blank">Live</a>
          </div>
        </article>
      `).join('');

      // attach listeners
      Array.from(document.querySelectorAll('[data-action=open]')).forEach(btn=>{
        btn.onclick = ()=>openModal(btn.dataset.id);
      });
    }

    function openModal(id){
      const p = projects.find(x=>x.id === id);
      if(!p) return;
      document.getElementById('modalTitle').textContent = p.title;
      document.getElementById('modalThumb').style.backgroundImage = `url('${p.img}')`;
      document.getElementById('modalDesc').textContent = p.desc;
      document.getElementById('modalLive').href = p.live;
      document.getElementById('modalCode').href = p.code;
      document.getElementById('modalBack').style.display = 'flex';
    }

    document.getElementById('closeModal').onclick = ()=> document.getElementById('modalBack').style.display = 'none';
    document.getElementById('modalBack').onclick = (e)=>{ if(e.target.id === 'modalBack') document.getElementById('modalBack').style.display = 'none'; }

    // chips
    chips.forEach(c=> c.addEventListener('click', (e)=>{
      chips.forEach(x=>x.classList.remove('active'));
      e.currentTarget.classList.add('active');
      renderProjects(e.currentTarget.dataset.filter, search.value);
    }));

    // search + sort
    search.addEventListener('input', ()=> renderProjects(document.querySelector('.chip.active').dataset.filter, search.value));
    sort.addEventListener('change', ()=> renderProjects(document.querySelector('.chip.active').dataset.filter, search.value));

    // buttons
    document.getElementById('viewProjects').addEventListener('click', ()=>{ document.querySelector('#projects').scrollIntoView({behavior:'smooth'}); });
    document.getElementById('copyLink').addEventListener('click', async ()=>{
      try{ await navigator.clipboard.writeText(window.location.href); alert('Link copied to clipboard'); }
      catch(e){ prompt('Copy this URL', window.location.href); }
    });

    document.getElementById('hire').addEventListener('click', ()=>{
      window.location.href = 'mailto:chukwuebukaemmanuel2006@gmail.com?subject=Hiring%20Inquiry&body=Hi%20—%20I%20saw%20your%20portfolio%20and%20would%20like%20to%20talk.';
    });

    // init
    renderProjects();

  </script>
</body>
</html>
