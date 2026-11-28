<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Suture Atlas · Cairo University Veterinary Medicine</title>
<style>
:root{
  --navy:#0a2342;
  --blue:#16417a;
  --teal:#0e8a96;
  --gold:#c8a04a;
  --gold-soft:#f0d58a;
  --ink:#14243b;
  --mute:#55657d;
  --line:#dde5ef;
  --bg:#f3f6fa;
  --paper:#ffffff;
}
*{box-sizing:border-box;margin:0}
body{
  font-family:system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;
  background:var(--bg);
  color:var(--ink);
  line-height:1.55;
}
.serif,h1,h2{font-family:Georgia,"Times New Roman",serif}

.top{
  background:var(--navy);
  color:#dbe6f5;
  font-size:12.5px;
  letter-spacing:.08em;
  text-align:center;
  padding:10px 16px;
  padding-top:max(10px,env(safe-area-inset-top));
}
.top b{color:var(--gold)}

.hero{
  background:linear-gradient(135deg,var(--navy) 0%,var(--blue) 60%,var(--teal) 130%);
  color:#fff;
  text-align:center;
  padding:56px 20px 86px;
  position:relative;
}
.hero:after{
  content:"";
  position:absolute;
  left:0;right:0;bottom:0;
  height:4px;
  background:linear-gradient(90deg,var(--gold),var(--gold-soft),var(--gold));
}
.seal{
  width:64px;height:64px;
  border-radius:50%;
  border:2px solid var(--gold);
  display:grid;place-items:center;
  margin:0 auto 20px;
  font-size:28px;
  color:var(--gold);
  background:#ffffff0d;
}
h1{
  font-size:clamp(38px,8vw,62px);
  font-weight:700;
  letter-spacing:.01em;
  line-height:1.08;
}
.tag{
  margin:12px auto 18px;
  max-width:540px;
  font-size:17px;
  opacity:.94;
  font-style:italic;
  font-family:Georgia,serif;
}
.dept{
  display:inline-block;
  border:1px solid #ffffff55;
  border-radius:99px;
  padding:7px 18px;
  font-size:13px;
  letter-spacing:.06em;
  background:#ffffff14;
}

.wrap{
  max-width:860px;
  margin:-46px auto 0;
  padding:0 18px 40px;
  position:relative;
}
.card{
  background:var(--paper);
  border:1px solid var(--line);
  border-radius:16px;
  box-shadow:0 18px 40px #0a234416;
  overflow:hidden;
  margin-bottom:24px;
}

.main{
  width:100%;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:14px;
  border:0;
  cursor:pointer;
  background:var(--paper);
  color:var(--navy);
  padding:22px 26px;
  text-align:left;
  font:inherit;
}
.main:hover{background:#fafbfd}
.main:focus-visible{outline:3px solid var(--gold);outline-offset:-3px}
.main h2{font-size:24px}
.main small{
  display:block;
  color:var(--mute);
  font:14px system-ui,sans-serif;
  margin-top:3px;
}
.chev{
  flex:none;
  width:38px;height:38px;
  border-radius:50%;
  background:var(--navy);
  color:var(--gold);
  display:grid;place-items:center;
  font-size:13px;
  transition:transform .25s ease;
  transform:rotate(180deg);
}
.card.collapsed .chev{transform:rotate(0deg)}

.body-panel{display:block;border-top:1px solid var(--line)}
.card.collapsed .body-panel{display:none}

.toolbar{
  padding:16px 26px;
  background:#f8fafd;
  border-bottom:1px solid var(--line);
  display:flex;
  flex-direction:column;
  gap:12px;
}
.search-row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  flex-wrap:wrap;
  gap:10px;
}
.search-box{
  position:relative;
  flex:1 1 260px;
  display:flex;
  align-items:center;
}
.search-icon{
  position:absolute;
  left:13px;
  color:var(--mute);
  font-size:14px;
  pointer-events:none;
}
.search-input{
  width:100%;
  padding:9px 36px 9px 36px;
  border:1px solid var(--line);
  border-radius:10px;
  background:var(--paper);
  color:var(--ink);
  font:14px system-ui,sans-serif;
  transition:border-color .15s ease,box-shadow .15s ease;
}
.search-input::placeholder{color:#7c8ca3}
.search-input:focus{
  outline:none;
  border-color:var(--teal);
  box-shadow:0 0 0 3px #0e8a961f;
}
.clear-btn{
  position:absolute;
  right:8px;
  border:0;
  background:transparent;
  color:var(--mute);
  width:24px;height:24px;
  border-radius:50%;
  cursor:pointer;
  font-size:13px;
  display:none;
  place-items:center;
}
.clear-btn.visible{display:grid}
.clear-btn:hover{background:#e7eef6;color:var(--navy)}

.result-meta{
  font-size:12.5px;
  font-weight:600;
  color:var(--mute);
  white-space:nowrap;
}

.filters{
  display:flex;
  flex-wrap:wrap;
  gap:8px;
}
.filter-btn{
  border:1px solid var(--line);
  background:var(--paper);
  color:var(--ink);
  font:600 12px system-ui,sans-serif;
  letter-spacing:.03em;
  padding:6px 13px;
  border-radius:99px;
  cursor:pointer;
  transition:all .15s ease;
}
.filter-btn:hover{
  border-color:var(--blue);
  color:var(--navy);
  background:#eef4fb;
}
.filter-btn:focus-visible{
  outline:2px solid var(--gold);
  outline-offset:1px;
}
.filter-btn.active{
  background:var(--navy);
  border-color:var(--navy);
  color:var(--gold-soft);
}

.list a{
  display:flex;
  align-items:center;
  gap:16px;
  padding:16px 26px;
  color:inherit;
  text-decoration:none;
  border-bottom:1px solid var(--line);
  transition:background .15s ease,padding-left .15s ease;
}
.list a:last-child{border-bottom:0}
.list a:hover,.list a:focus-visible{
  background:#eef6f9;
  padding-left:32px;
  outline:none;
}
.n{
  flex:none;
  width:38px;height:38px;
  border-radius:10px;
  background:var(--navy);
  color:var(--gold);
  font:700 15px Georgia,serif;
  display:grid;place-items:center;
}
.nm{flex:1;min-width:0}
.nm b{display:block;font-size:16.5px;font-weight:650}
.nm span{
  font-size:11.5px;
  font-weight:700;
  letter-spacing:.12em;
  text-transform:uppercase;
  color:var(--teal);
}
.yt{
  flex:none;
  font-size:13px;
  font-weight:700;
  color:#fff;
  background:#e62117;
  padding:7px 13px;
  border-radius:99px;
  white-space:nowrap;
}

.empty-state{
  padding:32px 24px;
  text-align:center;
  color:var(--mute);
}
.empty-state p{font-size:14.5px;margin-bottom:12px}
.reset-btn{
  border:1px solid var(--navy);
  background:var(--navy);
  color:var(--gold);
  font:600 13px system-ui,sans-serif;
  padding:7px 16px;
  border-radius:99px;
  cursor:pointer;
}
.reset-btn:hover{background:var(--blue)}

.gh{
  display:flex;
  align-items:center;
  justify-content:space-between;
  flex-wrap:wrap;
  gap:12px;
  padding:18px 26px;
  border-bottom:1px solid var(--line);
}
.gh-left{display:flex;align-items:center;gap:12px}
.gh h2{font-size:22px;color:var(--navy)}
.gb{
  background:var(--gold);
  color:var(--navy);
  font:800 12px system-ui;
  letter-spacing:.14em;
  padding:5px 12px;
  border-radius:99px;
}
.count-pill{
  font-size:12.5px;
  font-weight:600;
  color:var(--mute);
  background:#f1f5fa;
  padding:4px 10px;
  border-radius:99px;
}

.table-wrap{width:100%;overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:14.5px}
th{
  background:#eef3f9;
  color:var(--mute);
  font-size:12px;
  letter-spacing:.05em;
  padding:11px 16px;
}
td{padding:12px 16px;border-top:1px solid var(--line)}
tbody tr:nth-child(even){background:#f9fbfd}
td.c,th.c{text-align:center;width:64px;color:var(--mute)}
th.r{text-align:right}
td.nmm{text-align:right;font-weight:600}
td.code{
  text-align:center;
  color:var(--blue);
  font-variant-numeric:tabular-nums;
  letter-spacing:.04em;
  font-weight:600;
}

.note{
  text-align:center;
  color:var(--mute);
  font-size:13px;
  margin-bottom:24px;
}

footer{
  background:var(--navy);
  color:#b8c8de;
  text-align:center;
  font-size:13px;
  line-height:1.9;
  padding:26px 18px calc(26px + env(safe-area-inset-bottom));
}
footer b{color:var(--gold);letter-spacing:.08em}

@media(max-width:560px){
  .main h2{font-size:20px}
  .list a,.main,.gh,.toolbar{padding-left:16px;padding-right:16px}
  .list a{gap:12px}
  .yt{font-size:12px;padding:6px 10px}
  th,td{padding:10px 8px;font-size:13.5px}
}
</style>
</head>
<body>
  <div class="top"><b>CAIRO UNIVERSITY</b> · FACULTY OF VETERINARY MEDICINE</div>

  <header class="hero">
    <div class="seal" aria-hidden="true">✚</div>
    <h1>Suture Atlas</h1>
    <p class="tag">Master every stitch, one lesson at a time</p>
    <span class="dept">Department of Surgery &amp; Anesthesia</span>
  </header>

  <main class="wrap">
    <section class="card" id="lib">
      <button class="main" id="btn" type="button" aria-expanded="true" aria-controls="panel">
        <div>
          <h2>Choose the suture</h2>
          <small>7 video lessons · opens on YouTube</small>
        </div>
        <span class="chev" aria-hidden="true">▲</span>
      </button>

      <div class="body-panel" id="panel">
        <div class="toolbar">
          <div class="search-row">
            <div class="search-box">
              <span class="search-icon" aria-hidden="true">🔍</span>
              <input
                type="search"
                id="searchInput"
                class="search-input"
                placeholder="Search suture name or pattern (e.g. Lembert, Mattress)..."
                aria-label="Search suture lessons"
              />
              <button type="button" id="clearSearch" class="clear-btn" aria-label="Clear search">✕</button>
            </div>
            <span class="result-meta" id="resultMeta">Showing 7 of 7 lessons</span>
          </div>

          <div class="filters" id="filters" role="group" aria-label="Filter by suture type"></div>
        </div>

        <div class="list" id="list"></div>
      </div>
    </section>

    <section class="card" dir="rtl">
      <div class="gh">
        <div class="gh-left">
          <span class="gb">GROUP 1</span>
          <h2>Team Members</h2>
        </div>
        <span class="count-pill">8 Members</span>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th class="c">#</th>
              <th class="r">الاسم</th>
              <th class="c">الكود</th>
            </tr>
          </thead>
          <tbody id="tb"></tbody>
        </table>
      </div>
    </section>

    <p class="note">
      Videos are hosted on YouTube and open in a new tab. Practical competence must be assessed by direct supervised observation.
    </p>
  </main>

  <footer>
    Designed by <b>TIBA DESIGNS</b><br />
    Cairo University · Faculty of Veterinary Medicine · Department of Surgery &amp; Anesthesia
  </footer>

<script>
const V = [
  ["klXUizRg2pA", "Simple Interrupted Suture Technique", "Interrupted"],
  ["zU-Avx-D_tI", "Running Suture Technique", "Continuous"],
  ["oCdjVCNIswM", "Continuous Interlocking Sutures", "Continuous"],
  ["UBZ9to28lgg", "Horizontal Mattress Suture Technique", "Mattress"],
  ["bCUlmdFvS50", "Vertical Mattress Suture Technique", "Mattress"],
  ["H8gTsEs2YOg", "Cruciate Suture (Kreuzstich-Naht)", "Cross-stitch"],
  ["psY8OL_nDbY", "Lembert Suture Pattern", "Inverting"]
];

const M = [
  ["رينادا خالد سلامة بكر أحمد", "1101222100008"],
  ["هدير محمود محمد عبد الحميد عبد الصمد", "1101222100009"],
  ["تسنيم محمد داود عبد المجيد", "1101222100018"],
  ["محمود عبد الإله محروس أبو بكر خلاف", "1101222100024"],
  ["ملك سامي حسن محمد مرجان", "1101222100025"],
  ["أسماء فتحي محمد حسن جندية", "1101222100026"],
  ["محمد أحمد فتحي أحمد محمد", "1101222100034"],
  ["جومانا هاني يوسف حبيب", "1101222100040"]
];

const TYPES = ["All", ...new Set(V.map(v => v[2]))];
let activeType = "All";
let searchQuery = "";

const filtersEl = document.getElementById("filters");
const listEl = document.getElementById("list");
const searchInput = document.getElementById("searchInput");
const clearBtn = document.getElementById("clearSearch");
const resultMeta = document.getElementById("resultMeta");
const lib = document.getElementById("lib");
const btn = document.getElementById("btn");

function setExpanded(expanded) {
  lib.classList.toggle("collapsed", !expanded);
  btn.setAttribute("aria-expanded", String(expanded));
}

function renderFilters() {
  filtersEl.innerHTML = TYPES.map(type => `
    <button
      type="button"
      class="filter-btn ${type === activeType ? "active" : ""}"
      data-type="${type}"
      aria-pressed="${type === activeType}"
    >${type}</button>
  `).join("");
}

function renderLessons() {
  const q = searchQuery.trim().toLowerCase();
  clearBtn.classList.toggle("visible", q.length > 0);

  const items = V
    .map((v, idx) => ({ id: v[0], title: v[1], type: v[2], index: idx + 1 }))
    .filter(item => {
      const matchesType = activeType === "All" || item.type === activeType;
      const matchesQuery =
        !q ||
        item.title.toLowerCase().includes(q) ||
        item.type.toLowerCase().includes(q) ||
        String(item.index) === q;
      return matchesType && matchesQuery;
    });

  resultMeta.textContent = `Showing ${items.length} of ${V.length} lessons`;

  if (!items.length) {
    listEl.innerHTML = `
      <div class="empty-state">
        <p>No matching suture lessons found for your current filter or search.</p>
        <button type="button" class="reset-btn" id="resetFilters">Reset Search &amp; Filter</button>
      </div>
    `;
    document.getElementById("resetFilters")?.addEventListener("click", () => {
      activeType = "All";
      searchQuery = "";
      searchInput.value = "";
      renderFilters();
      renderLessons();
    });
    return;
  }

  listEl.innerHTML = items.map(item => `
    <a href="https://www.youtube.com/watch?v=${item.id}" target="_blank" rel="noopener noreferrer">
      <span class="n">${item.index}</span>
      <span class="nm">
        <b>${item.title}</b>
        <span>${item.type}</span>
      </span>
      <span class="yt">▶ YouTube</span>
    </a>
  `).join("");
}

filtersEl.addEventListener("click", e => {
  const target = e.target.closest(".filter-btn");
  if (!target) return;
  activeType = target.dataset.type;
  setExpanded(true);
  renderFilters();
  renderLessons();
});

searchInput.addEventListener("input", e => {
  searchQuery = e.target.value;
  if (searchQuery.trim()) setExpanded(true);
  renderLessons();
});

clearBtn.addEventListener("click", () => {
  searchQuery = "";
  searchInput.value = "";
  renderLessons();
  searchInput.focus();
});

btn.addEventListener("click", () => {
  const isCurrentlyCollapsed = lib.classList.contains("collapsed");
  setExpanded(isCurrentlyCollapsed);
});

document.getElementById("tb").innerHTML = M.map((m, i) => `
  <tr>
    <td class="c">${i + 1}</td>
    <td class="nmm">${m[0]}</td>
    <td class="code">${m[1]}</td>
  </tr>
`).join("");

renderFilters();
renderLessons();
</script>
</body>
</html>
