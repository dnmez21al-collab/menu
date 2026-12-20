<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>LUNA — Menü</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0e0d0c;
      --surface: #171513;
      --card: #1d1a17;
      --text: #f3eee6;
      --muted: #a39a8e;
      --gold: #c87d55;
      --line: rgba(200, 125, 85, 0.22);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: radial-gradient(circle at top, #221c15 0%, var(--bg) 55%);
      color: var(--text);
      font-family: 'Plus Jakarta Sans', sans-serif;
      min-height: 100vh;
      padding: 28px 16px 64px;
    }
    .wrap { max-width: 520px; margin: 0 auto; }
    header { text-align: center; padding: 12px 0 24px; border-bottom: 1px solid var(--line); }
    .tag { font-size: 11px; letter-spacing: 3px; text-transform: uppercase; color: var(--gold); margin-bottom: 8px; }
    h1 { font-family: 'Cormorant Garamond', serif; font-size: 44px; line-height: 1; letter-spacing: 2px; font-weight: 700; }
    .sub { color: var(--muted); font-size: 13px; margin-top: 8px; }
    .controls { position: sticky; top: 0; z-index: 10; background: rgba(14, 13, 12, 0.88); backdrop-filter: blur(10px); padding: 14px 0 12px; margin-bottom: 18px; border-bottom: 1px solid var(--line); }
    .search { width: 100%; background: var(--surface); border: 1px solid var(--line); color: var(--text); padding: 11px 14px; border-radius: 12px; font-size: 14px; outline: none; margin-bottom: 10px; }
    .tabs { display: flex; gap: 8px; overflow-x: auto; scrollbar-width: none; }
    .tabs::-webkit-scrollbar { display: none; }
    .tab { background: var(--surface); color: var(--muted); border: 1px solid var(--line); padding: 8px 14px; border-radius: 999px; font-size: 13px; white-space: nowrap; cursor: pointer; }
    .tab.active { background: var(--gold); color: #14110d; border-color: var(--gold); font-weight: 600; }
    .cat-title { font-family: 'Cormorant Garamond', serif; font-size: 28px; color: var(--gold); margin: 26px 0 12px; display: flex; align-items: center; gap: 10px; }
    .cat-title::after { content: ""; flex: 1; height: 1px; background: var(--line); }
    .card { background: var(--card); border: 1px solid rgba(255,255,255,0.05); border-radius: 16px; padding: 15px 16px; margin-bottom: 10px; display: flex; justify-content: space-between; gap: 14px; }
    .top { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .name { font-weight: 600; font-size: 15px; }
    .badge { font-size: 10px; text-transform: uppercase; letter-spacing: 1px; padding: 2px 7px; border-radius: 999px; background: rgba(200, 125, 85, 0.16); color: var(--gold); border: 1px solid rgba(200, 125, 85, 0.35); }
    .desc { color: var(--muted); font-size: 13px; margin-top: 5px; line-height: 1.45; }
    .price { font-weight: 600; font-size: 15px; color: var(--gold); white-space: nowrap; font-variant-numeric: tabular-nums; }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="tag">Specialty Coffee & Patisserie</div>
      <h1>LUNA</h1>
      <p class="sub">Taze çekim kahveler, günlük el yapımı tatlılar</p>
    </header>
    <div class="controls">
      <input id="search" class="search" type="search" placeholder="Ürün veya içerik ara...">
      <div class="tabs" id="tabs"></div>
    </div>
    <main id="menu"></main>
  </div>
  <script>
    const DATA = [
      { category: "İmza Kahveler", items: [
        { name: "Cortado", desc: "Çift shot espresso, eşit oranda kadifemsi süt.", price: "125 ₺", badge: "Favori" },
        { name: "Spanish Latte", desc: "Espresso, soğuk süt ve yoğunlaştırılmış tatlı süt.", price: "155 ₺", badge: "Yeni" }
      ]},
      { category: "Tatlılar", items: [
        { name: "San Sebastian Cheesecake", desc: "İçi akışkan, yanında ılık Belçika çikolatası.", price: "240 ₺", badge: "İmza" }
      ]}
    ];
    const menuEl = document.getElementById("menu"), tabsEl = document.getElementById("tabs"), searchEl = document.getElementById("search");
    let activeCat = "Tümü";
    function renderTabs() {
      const cats = ["Tümü", ...DATA.map(d => d.category)];
      tabsEl.innerHTML = cats.map(c => `<button class="tab ${c === activeCat ? "active" : ""}" data-cat="${c}">${c}</button>`).join("");
      tabsEl.querySelectorAll(".tab").forEach(b => b.onclick = () => { activeCat = b.dataset.cat; renderTabs(); renderMenu(); });
    }
    function renderMenu() {
      const q = searchEl.value.trim().toLowerCase();
      let html = "";
      for (const g of DATA) {
        if (activeCat !== "Tümü" && g.category !== activeCat) continue;
        const items = g.items.filter(i => !q || i.name.toLowerCase().includes(q) || i.desc.toLowerCase().includes(q));
        if (!items.length) continue;
        html += `<h2 class="cat-title">${g.category}</h2>` + items.map(i => `<article class="card"><div><div class="top"><span class="name">${i.name}</span>${i.badge ? `<span class="badge">${i.badge}</span>` : ""}</div><p class="desc">${i.desc}</p></div><div class="price">${i.price}</div></article>`).join("");
      }
      menuEl.innerHTML = html || `<div style="text-align:center;color:#a39a8e;padding:40px 10px;">Ürün bulunamadı.</div>`;
    }
    searchEl.oninput = renderMenu; renderTabs(); renderMenu();
  </script>
</body>
</html>
