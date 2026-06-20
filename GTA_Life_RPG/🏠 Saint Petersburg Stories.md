---
tags: [главная, dashboard]
cssclasses: [gta-dashboard]
---

<div class="gta-header">
  <div class="gta-rockstar">ROCKSTAR GAMES PRESENTS</div>
  <div class="gta-title-wrap">
    <span class="gta-title">Saint Petersburg</span>
    <span class="gta-title-sub">S &nbsp; T &nbsp; O &nbsp; R &nbsp; I &nbsp; E &nbsp; S</span>
  </div>
  <div class="gta-roman">V</div>
  <div class="gta-tagline">⚡ &nbsp; Твоя жизнь. Твои правила. Твой город. &nbsp; ⚡</div>
</div>

---

<div class="gta-section-title">👤 ЛИЧНОЕ ДЕЛО</div>

```dataviewjs
const pages = dv.pages('"GTA_Life_RPG/Дневник"')
  .where(p => p.xp != null && !p.file.name.includes("Шаблон"));

const totalXP    = pages.map(p => Number(p.xp) || 0).reduce((a,b) => a+b, 0);
const totalMoney = pages.map(p => Number(p.деньги) || 0).reduce((a,b) => a+b, 0);
const days       = pages.length;

const level    = Math.floor(Math.sqrt(totalXP / 100));
const nextLvl  = level + 1;
const xpCur    = level * level * 100;
const xpNext   = nextLvl * nextLvl * 100;
const progress = totalXP - xpCur;
const needed   = xpNext - xpCur;
const pct      = Math.min(100, Math.floor((progress / needed) * 100));

const ranks = [
  { min:0,  max:4,   icon:"🧢", name:"Пехота",   color:"#aaaaaa" },
  { min:5,  max:9,   icon:"🔫", name:"Боец",      color:"#44ff44" },
  { min:10, max:14,  icon:"🚗", name:"Водила",    color:"#ffdd00" },
  { min:15, max:19,  icon:"💼", name:"Делец",     color:"#ff8800" },
  { min:20, max:29,  icon:"👑", name:"Авторитет", color:"#ff4444" },
  { min:30, max:49,  icon:"🌆", name:"Босс",      color:"#cc44ff" },
  { min:50, max:999, icon:"🏙️", name:"Легенда",  color:"#00eeff" },
];
const rank = ranks.find(r => level >= r.min && level <= r.max) || ranks[0];

// --- карточки ---
const grid = dv.el("div","",{cls:"gta-stats-grid"});
grid.innerHTML = `
<div class="gta-stat-card">
  <div class="gta-stat-icon">⚡</div>
  <div class="gta-stat-value" style="color:#f5c518">${totalXP.toLocaleString("ru")}</div>
  <div class="gta-stat-label">ОБЩИЙ XP</div>
</div>
<div class="gta-stat-card">
  <div class="gta-stat-icon">📊</div>
  <div class="gta-stat-value" style="color:#44ff44">${level}</div>
  <div class="gta-stat-label">УРОВЕНЬ</div>
</div>
<div class="gta-stat-card">
  <div class="gta-stat-icon">${rank.icon}</div>
  <div class="gta-stat-value" style="color:${rank.color};font-size:20px">${rank.name.toUpperCase()}</div>
  <div class="gta-stat-label">РАНГ</div>
</div>
<div class="gta-stat-card">
  <div class="gta-stat-icon">💵</div>
  <div class="gta-stat-value" style="color:#44ff44">${totalMoney.toLocaleString("ru")} ₽</div>
  <div class="gta-stat-label">ЗАРАБОТАНО</div>
</div>
<div class="gta-stat-card">
  <div class="gta-stat-icon">📅</div>
  <div class="gta-stat-value" style="color:#ff8800">${days}</div>
  <div class="gta-stat-label">ДНЕЙ В ДЕЛЕ</div>
</div>
`;

// --- прогресс-бар ---
const bar = dv.el("div","",{cls:"gta-progress-wrap"});
bar.innerHTML = `
<div class="gta-progress-label">
  <span style="color:#888">УР. ${level}</span>
  <span style="color:#f5c518;letter-spacing:2px">▶ ПРОГРЕСС ДО УР. ${nextLvl}</span>
  <span style="color:#888">${progress} / ${needed} XP</span>
</div>
<div class="gta-progress-track">
  <div class="gta-progress-fill" style="width:${pct}%">
    <span class="gta-progress-pct">${pct}%</span>
  </div>
</div>`;
```

---

<div class="gta-section-title">📈 XP ПО НАВЫКАМ</div>

```dataviewjs
const pages = dv.pages('"GTA_Life_RPG/Дневник"')
  .where(p => !p.file.name.includes("Шаблон"));

const cats = [
  { key:"физуха_xp",     label:"🏋️ ФИЗУХА",     color:"#ff4444" },
  { key:"интеллект_xp",  label:"🧠 ИНТЕЛЛЕКТ",   color:"#44aaff" },
  { key:"бизнес_xp",     label:"💼 БИЗНЕС",      color:"#f5c518" },
  { key:"дисциплина_xp", label:"🎯 ДИСЦИПЛИНА",  color:"#44ff44" },
];

const totals = cats.map(c => ({
  ...c,
  val: pages.map(p => Number(p[c.key]) || 0).reduce((a,b) => a+b, 0)
}));

const max = Math.max(...totals.map(t => t.val), 1);

const wrap = dv.el("div","",{cls:"gta-chars-grid"});
wrap.innerHTML = totals.map(t => {
  const pct = Math.min(100, Math.floor((t.val / max) * 100));
  return `
  <div class="gta-char-row">
    <span class="gta-char-name" style="min-width:160px">${t.label}</span>
    <div class="gta-char-track" style="flex:1">
      <div class="gta-char-fill" style="width:${pct}%;background:${t.color};box-shadow:0 0 8px ${t.color}"></div>
    </div>
    <span class="gta-char-val" style="color:${t.color};min-width:60px;text-align:right">${t.val} XP</span>
  </div>`;
}).join("");
```

---

<div class="gta-section-title">🎯 АКТИВНЫЕ МИССИИ</div>

```dataview
TABLE WITHOUT ID
  "🎯 " + file.link as "МИССИЯ",
  сложность as "СЛОЖНОСТЬ",
  xp_награда as "💰 XP",
  дедлайн as "⏰ ДЕДЛАЙН"
FROM "GTA_Life_RPG/Задания/Активные"
WHERE статус = "активное"
SORT xp_награда DESC
```

---

<div class="gta-section-title">📅 ПОСЛЕДНИЕ 7 ДНЕЙ</div>

```dataviewjs
const pages = dv.pages('"GTA_Life_RPG/Дневник"')
  .where(p => !p.file.name.includes("Шаблон"))
  .sort(p => p.file.name, "desc")
  .limit(7);

const moodMap = { 1:"💀", 2:"😤", 3:"😐", 4:"😎", 5:"🔥" };

const wrap = dv.el("div","",{cls:"gta-week-grid"});
wrap.innerHTML = `
<div class="gta-week-header">
  <span>ДЕНЬ</span><span>XP</span><span>💵 БАБКИ</span><span>НАСТРОЕНИЕ</span><span>ГЛАВНОЕ</span>
</div>
` + pages.map(p => {
  const mood = moodMap[p.настроение] || "😐";
  const money = Number(p.деньги) || 0;
  const xp = Number(p.xp) || 0;
  const main = p.главное || "—";
  return `
  <div class="gta-week-row">
    <span class="gta-week-date">${p.file.link}</span>
    <span style="color:#f5c518;font-weight:700">+${xp}</span>
    <span style="color:#44ff44">${money > 0 ? money.toLocaleString("ru")+" ₽" : "—"}</span>
    <span style="font-size:18px">${mood}</span>
    <span style="color:#aaa;font-size:13px">${main}</span>
  </div>`;
}).join("");
```

---

<div class="gta-section-title">📊 ХАРАКТЕРИСТИКИ</div>

```dataviewjs
const page = dv.pages('"GTA_Life_RPG/Характеристики"')
  .find(p => p.file.name === "Характеристики");

if (page) {
  const stats = [
    { name:"СИЛА",         icon:"💪", val: page.сила        || 0, color:"#ff4444" },
    { name:"ВЫНОСЛИВОСТЬ", icon:"🏃", val: page.выносливость|| 0, color:"#ff8800" },
    { name:"ИНТЕЛЛЕКТ",    icon:"🧠", val: page.интеллект   || 0, color:"#44aaff" },
    { name:"ХАРИЗМА",      icon:"🗣️", val: page.харизма     || 0, color:"#cc44ff" },
    { name:"ДИСЦИПЛИНА",   icon:"🎯", val: page.дисциплина  || 0, color:"#44ff44" },
    { name:"УДАЧА",        icon:"🍀", val: page.удача       || 0, color:"#f5c518" },
  ];
  const wrap = dv.el("div","",{cls:"gta-chars-grid"});
  wrap.innerHTML = stats.map(s => `
    <div class="gta-char-row">
      <span class="gta-char-icon">${s.icon}</span>
      <span class="gta-char-name">${s.name}</span>
      <div class="gta-char-track">
        <div class="gta-char-fill" style="width:${s.val}%;background:${s.color};box-shadow:0 0 6px ${s.color}88"></div>
      </div>
      <span class="gta-char-val" style="color:${s.color}">${s.val}</span>
    </div>`).join("");
}
```

---

<div class="gta-footer">© ROCKSTAR GAMES &nbsp;·&nbsp; SAINT PETERSBURG &nbsp;·&nbsp; 2026</div>
