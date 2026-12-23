---
type: dashboard
cssclasses:
  - dashboard-page
---

# NEET-PG Command Center

## Control Panel

~~~dataviewjs
const root = dv.el("div", "");
root.style.display = "flex";
root.style.flexDirection = "column";
root.style.gap = "12px";

const grid = document.createElement("div");
grid.style.display = "grid";
grid.style.gridTemplateColumns = "repeat(auto-fit, minmax(230px, 1fr))";
grid.style.gap = "10px";
root.appendChild(grid);

const action = (target, label) => {
  const button = document.createElement("button");
  button.textContent = label;
  button.type = "button";
  button.style.marginTop = "8px";
  button.style.padding = "5px 10px";
  button.style.borderRadius = "7px";
  button.style.border = "1px solid var(--background-modifier-border)";
  button.style.background = "var(--background-primary)";
  button.style.color = "var(--text-normal)";
  button.style.fontSize = "0.82em";
  button.style.cursor = "pointer";
  button.addEventListener("click", () => {
    app.workspace.openLinkText(target, dv.current().file.path, false);
  });
  return button;
};

const barEl = (label, pct, color, rightText, dashed = false) => {
  const row = document.createElement("div");
  row.style.display = "flex";
  row.style.alignItems = "center";
  row.style.gap = "8px";
  row.style.marginTop = "6px";
  row.style.fontSize = "0.78em";

  const lbl = document.createElement("span");
  lbl.textContent = label;
  lbl.style.minWidth = "46px";
  lbl.style.opacity = "0.75";

  const track = document.createElement("div");
  track.style.flex = "1";
  track.style.height = "8px";
  track.style.borderRadius = "999px";
  track.style.background = "var(--background-modifier-border)";
  track.style.overflow = "hidden";

  const fill = document.createElement("div");
  fill.style.height = "100%";
  fill.style.width = `${Math.max(0, Math.min(100, pct))}%`;
  fill.style.borderRadius = "999px";
  fill.style.background = dashed
    ? `repeating-linear-gradient(90deg, ${color} 0 6px, transparent 6px 8px)`
    : color;
  track.appendChild(fill);

  const val = document.createElement("span");
  val.textContent = rightText;
  val.style.fontFamily = "var(--font-monospace)";
  val.style.whiteSpace = "nowrap";
  val.style.opacity = "0.88";

  row.appendChild(lbl);
  row.appendChild(track);
  row.appendChild(val);
  return row;
};

const card = ({tone, kicker, value, meta, detail, bars = [], buttons = []}) => {
  const el = document.createElement("div");
  el.style.border = "1px solid var(--background-modifier-border)";
  el.style.borderLeft = "5px solid " + tone;
  el.style.borderRadius = "10px";
  el.style.padding = "12px 14px";
  el.style.background = "var(--background-primary-alt)";

  const k = document.createElement("div");
  k.textContent = kicker;
  k.style.fontSize = "0.7em";
  k.style.fontWeight = "700";
  k.style.letterSpacing = "0.08em";
  k.style.textTransform = "uppercase";
  k.style.opacity = "0.68";
  el.appendChild(k);

  const v = document.createElement("div");
  v.textContent = value;
  v.style.fontSize = "1.18em";
  v.style.fontWeight = "750";
  v.style.marginTop = "4px";
  el.appendChild(v);

  if (meta) {
    const m = document.createElement("div");
    m.textContent = meta;
    m.style.marginTop = "4px";
    m.style.fontSize = "0.82em";
    m.style.opacity = "0.8";
    el.appendChild(m);
  }

  for (const b of bars) el.appendChild(b);

  if (detail) {
    const d = document.createElement("div");
    d.textContent = detail;
    d.style.marginTop = "7px";
    d.style.fontSize = "0.78em";
    d.style.opacity = "0.72";
    el.appendChild(d);
  }

  for (const [target, label] of buttons) el.appendChild(action(target, label));
  grid.appendChild(el);
};

const today = new Date().toLocaleDateString("en-CA", { timeZone: "Asia/Kolkata" });
const addDays = (ymd, n) => {
  const d = new Date(ymd + "T00:00:00+05:30");
  d.setDate(d.getDate() + n);
  return d.toLocaleDateString("en-CA", { timeZone: "Asia/Kolkata" });
};
const diffDays = (a, b) => Math.round(
  (new Date(b + "T00:00:00+05:30") - new Date(a + "T00:00:00+05:30")) / 86400000
);
const dateKey = value => {
  if (!value) return null;
  if (typeof value === "string") return value.slice(0, 10);
  if (value.toISODate) return value.toISODate();
  return String(value).slice(0, 10);
};
const niceDate = value => {
  const key = dateKey(value);
  if (!key) return "—";
  return new Date(key + "T00:00:00+05:30").toLocaleDateString("en-IN", {
    day: "numeric", month: "short", timeZone: "Asia/Kolkata"
  });
};

const cycles = dv.pages('"00_Strategy/Cycles"')
  .where(p => p.type === "study-cycle" && p.status === "active");
const cycle = cycles.length ? cycles.sort(p => dateKey(p.test_date), "asc")[0] : null;

const curriculumPages = dv.pages('"00_Strategy/Curriculum"')
  .where(p => p.type === "curriculum");
const revisionDue = curriculumPages.where(p => {
  if (!p.next_revision) return false;
  const next = dateKey(p.next_revision);
  return next && next <= addDays(today, 14);
});
const weakPages = curriculumPages.where(p => p.confidence === "weak");
const weakBySubj = {};
for (const p of weakPages) {
  const s = String(p.subject ?? "Other");
  weakBySubj[s] = (weakBySubj[s] ?? 0) + 1;
}
const weakSummary = Object.entries(weakBySubj).map(([s, c]) => `${s} (${c})`).join(", ");

const curriculumTotal = curriculumPages.length;
const revised = curriculumPages.where(p => Number(p.revision_count ?? 0) > 0).length;
const revPct = curriculumTotal ? Math.round(revised / curriculumTotal * 100) : 0;

const subjectOrder = [
  "Anatomy", "Physiology", "Biochemistry", "Pathology", "Pharmacology",
  "Microbiology", "Forensic Medicine", "Community Medicine",
  "Medicine", "Surgery", "Pediatrics", "OBG", "Orthopaedics", "Dermatology",
  "Psychiatry", "Radiology", "Anesthesia", "ENT", "Ophthalmology"
];
const normalize = name => {
  const k = String(name ?? "").trim().toLowerCase();
  if (k === "orthopedics") return "orthopaedics";
  if (k === "forensics") return "forensic medicine";
  if (k === "psm") return "community medicine";
  if (k === "paediatrics") return "pediatrics";
  if (k === "anaesthesia") return "anesthesia";
  if (k === "obgyn") return "obg";
  return k;
};

const unitsByNorm = new Map();
const extraSubjects = [];
for (const p of curriculumPages) {
  if (!p.subject) continue;
  const n = normalize(p.subject);
  if (!unitsByNorm.has(n)) {
    unitsByNorm.set(n, []);
    if (!subjectOrder.map(normalize).includes(n)) extraSubjects.push(String(p.subject));
  }
  unitsByNorm.get(n).push(p);
}

const recentRaw = (await dv.io.load("00_Strategy/Curriculum/Recent subject coverage.md")) ?? "";
const recentClean = recentRaw.replace(/^---[\s\S]*?---\s*/, "").replace(/\r\n/g, "\n");
const selfByNorm = new Map();
for (const part of recentClean.split(/^##\s+/m).slice(1)) {
  const nl = part.indexOf("\n");
  const rawHeading = (nl >= 0 ? part.slice(0, nl) : part).trim();
  const body = (nl >= 0 ? part.slice(nl + 1) : "").trim();
  if (!rawHeading) continue;
  const n = normalize(rawHeading);
  let total = 0, sum = 0;
  for (const seg of body.split(/(?<=\.)\s+|\n+/)) {
    const colon = seg.indexOf(":");
    if (colon < 0) continue;
    const lhs = seg.slice(0, colon).trim();
    const rhs = seg.slice(colon + 1).trim();
    if (/\bnot\s+rated\b/i.test(rhs)) continue;
    let score = null;
    if (/\bnot\s+(yet|covered)\b|\bunsure\b/i.test(rhs)) score = 0;
    else if (/\bmostly\s+partial\b/i.test(rhs)) score = 0.6;
    else if (/\bpartial\b/i.test(rhs)) score = 0.5;
    else if (/\b(most|mostly|substantial|covered)\b/i.test(rhs)) score = 1;
    if (score === null) continue;
    let count = 1;
    if (lhs.includes(",")) {
      const parts = lhs.split(",").map(s => s.trim()).filter(Boolean);
      const last = parts.pop() ?? "";
      const lastParts = last.split(/\s+and\s+/i).map(s => s.trim()).filter(Boolean);
      count = parts.length + lastParts.length;
    }
    total += count;
    sum += count * score;
  }
  const pct = total > 0
    ? Math.round((sum / total) * 100)
    : (/\bpartial\b/i.test(body) ? 50 : (/\b(covered|most)\b/i.test(body) ? 80 : 0));
  selfByNorm.set(n, { pct });
}

const schedRaw = (await dv.io.load("00_Strategy/Cycles/Upcoming Schedule.md")) ?? "";
const schedClean = schedRaw.replace(/^---[\s\S]*?---\s*/, "").replace(/\r\n/g, "\n");
const matchTndSubject = title => {
  const t = String(title ?? "").toLowerCase();
  if (/\bpathology\b/.test(t)) return "pathology";
  if (/\bbiochem/.test(t)) return "biochemistry";
  if (/\bsurgery\b/.test(t)) return "surgery";
  if (/\bmicro/.test(t)) return "microbiology";
  if (/\bpsm\b|\bcommunity\b/.test(t)) return "community medicine";
  if (/\banaesth|\banesth/.test(t)) return "anesthesia";
  if (/\bradiology\b/.test(t)) return "radiology";
  if (/\bmedicine\b/.test(t)) return "medicine";
  if (/\bobs|\bgyn|\bobg\b/.test(t)) return "obg";
  if (/\banatomy\b/.test(t)) return "anatomy";
  if (/\bpsych/.test(t)) return "psychiatry";
  if (/\bpharma/.test(t)) return "pharmacology";
  if (/\bpediat|\bpeds\b/.test(t)) return "pediatrics";
  if (/\bforensic|\bfmt\b/.test(t)) return "forensic medicine";
  if (/\bortho/.test(t)) return "orthopaedics";
  if (/\bderm|\bskin\b/.test(t)) return "dermatology";
  if (/\bent\b/.test(t)) return "ent";
  if (/\bophth|\beye\b/.test(t)) return "ophthalmology";
  if (/\bphysio/.test(t)) return "physiology";
  return null;
};
const schedRows = schedClean.split("\n")
  .filter(l => l.trim().startsWith("|")).slice(2)
  .map(l => l.split("|").slice(1, -1).map(c => c.trim()))
  .filter(c => c.length >= 4 && /^\d{4}-\d{2}-\d{2}$/.test(c[0]))
  .map(([start, end, event]) => ({ start, end: end || start, subj: matchTndSubject(event) }))
  .filter(r => r.subj);
const hasSchedule = schedRows.length > 0;
const upcomingNorms = new Set();
let maxEnd = "";
for (const r of schedRows) {
  if (r.end >= today) {
    upcomingNorms.add(r.subj);
    if (r.end > maxEnd) maxEnd = r.end;
  }
}

const allSubjects = [...subjectOrder, ...extraSubjects];
let sumPct = 0, pastSumPct = 0, selfUsed = 0;
for (const subj of allSubjects) {
  const n = normalize(subj);
  let pct = 0;
  if (unitsByNorm.has(n)) {
    const list = unitsByNorm.get(n);
    const fp = list.filter(p => p.coverage === "first-pass-complete").length;
    pct = list.length ? Math.round(fp / list.length * 100) : 0;
  } else if (selfByNorm.has(n)) {
    pct = selfByNorm.get(n).pct;
    selfUsed++;
  }
  sumPct += pct;
  if (hasSchedule && !upcomingNorms.has(n)) pastSumPct += pct;
}
const wholePct = allSubjects.length ? Math.round(sumPct / allSubjects.length) : 0;
const isEst = selfUsed > 0;

// Card 1: Active cycle
if (cycle) {
  const start = dateKey(cycle.cycle_start);
  const test = dateKey(cycle.test_date);
  const prepEnd = addDays(test, -1);
  const prepDays = Math.max(1, diffDays(start, prepEnd) + 1);
  const cycleDay = Math.min(Math.max(diffDays(start, today) + 1, 1), prepDays);
  card({
    tone: "#3b82f6",
    kicker: "Active cycle",
    value: String(cycle.subject ?? cycle.file.name),
    bars: [barEl("Prep", Math.round(cycleDay / prepDays * 100), "#3b82f6", `Day ${cycleDay}/${prepDays}`)],
    detail: `${niceDate(start)}–${niceDate(prepEnd)} · Test ${niceDate(test)}`,
    buttons: [[`00_Strategy/Cycles/${cycle.file.name}.md`, "Open cycle"]]
  });
} else {
  card({
    tone: "#8b5cf6",
    kicker: "Active cycle",
    value: "None",
    buttons: [["00_Strategy/Templates/01 Study Cycle.md", "New Cycle"]]
  });
}

// Card 2: Whole syllabus · Pace
if (hasSchedule) {
  const pastCount = allSubjects.length - upcomingNorms.size;
  const targetPct = allSubjects.length ? Math.round(pastCount / allSubjects.length * 100) : 0;
  const deltaPct = wholePct - targetPct;
  const sign = deltaPct > 0 ? "+" : "";
  const actualSubj = (sumPct / 100).toFixed(1);
  const lagSubj = ((pastCount * 100 - sumPct) / 100).toFixed(1);
  const pastBacklog = ((pastCount * 100 - pastSumPct) / 100).toFixed(1);
  const deadlineMatch = schedRaw.match(/syllabus_deadline:\s*(\d{4}-\d{2}-\d{2})/)?.[1] ?? "";
  const deadline = deadlineMatch || maxEnd;
  const daysLeft = deadline ? Math.max(0, diffDays(today, deadline)) : 0;
  const remSubj = Math.max(0, allSubjects.length - sumPct / 100);
  const daysPerSubj = (daysLeft > 0 && remSubj > 0) ? (daysLeft / remSubj).toFixed(1) : "—";
  const paceTone = deltaPct <= -15 ? "#ef4444" : (deltaPct < 0 ? "#f59e0b" : "#10b981");

  card({
    tone: paceTone,
    kicker: "Whole syllabus · Pace",
    value: `${isEst ? "~" : ""}${wholePct}% vs ${targetPct}% (${sign}${deltaPct}%)`,
    bars: [
      barEl("Actual", wholePct, "#8b5cf6", `${isEst ? "~" : ""}${wholePct}% (${actualSubj}/${allSubjects.length})`, isEst),
      barEl("Target", targetPct, "#64748b", `${targetPct}% (${pastCount}/${allSubjects.length})`, false)
    ],
    detail: `${deltaPct < 0 ? `Lag ${lagSubj} subj (${pastBacklog} past)` : `On pace (${pastBacklog} past)`} · Deadline ${deadline ? `${niceDate(deadline)} (${daysLeft}d · ${daysPerSubj}d/subj)` : "—"}`,
    buttons: [
      ["00_Strategy/Curriculum/Recent subject coverage.md", "Self-report"],
      ["00_Strategy/Cycles/Upcoming Schedule.md", "Deadline"]
    ]
  });
} else {
  card({
    tone: "#8b5cf6",
    kicker: "Whole syllabus",
    value: `${isEst ? "~" : ""}${wholePct}%`,
    bars: [barEl("Done", wholePct, "#8b5cf6", `${(sumPct / 100).toFixed(1)}/${allSubjects.length}`, isEst)],
    buttons: [["00_Strategy/Curriculum/Recent subject coverage.md", "Self-report"]]
  });
}

// Card 3: Revision & Weak
card({
  tone: (revisionDue.length > 0 || weakPages.length > 0) ? "#f59e0b" : "#10b981",
  kicker: "Revision & Weak",
  value: `${revisionDue.length} due · ${weakPages.length} weak`,
  bars: [barEl("Revised", revPct, "#10b981", `${revised}/${curriculumTotal}`)],
  detail: `14d due: ${revisionDue.length}${weakSummary ? ` · Weak: ${weakSummary}` : ""}`
});

const quick = document.createElement("div");
quick.style.display = "flex";
quick.style.flexWrap = "wrap";
quick.style.gap = "8px";
[
  ["00_Strategy/Templates/01 Study Cycle.md", "New Cycle"],
  ["00_Strategy/Templates/02 Test Review.md", "Test Review"],
  ["00_Strategy/Templates/05 Daily Study Plan.md", "Daily Plan"],
  ["00_Strategy/Templates/06 Revision Session.md", "Revision"],
  ["00_Strategy/Curriculum/Subject Dashboards.md", "Dashboards"],
].forEach(([target, label]) => quick.appendChild(action(target, label)));
root.appendChild(quick);
~~~

---

## Active Cycle

![[Views/active-cycles.base]]

~~~dataviewjs
const today = new Date().toLocaleDateString("en-CA", { timeZone: "Asia/Kolkata" });
const dateKey = value => {
  if (!value) return "";
  if (typeof value === "string") return value.slice(0, 10);
  if (value.toISODate) return value.toISODate();
  return String(value).slice(0, 10);
};
const months = { jan:"01", feb:"02", mar:"03", apr:"04", may:"05", jun:"06", jul:"07", aug:"08", sep:"09", oct:"10", nov:"11", dec:"12" };
const parseSpan = (label, year) => {
  const m = label.match(/^(\d{1,2})(?:[–-](\d{1,2}))?\s+([A-Za-z]{3})$/);
  if (!m) return null;
  const mm = months[m[3].toLowerCase()];
  if (!mm) return null;
  const s = `${year}-${mm}-${m[1].padStart(2, "0")}`;
  const e = `${year}-${mm}-${(m[2] ?? m[1]).padStart(2, "0")}`;
  return { s, e };
};

const active = dv.pages('"00_Strategy/Cycles"')
  .where(p => p.type === "study-cycle" && p.status === "active")
  .sort(p => dateKey(p.test_date), "asc");

if (active.length) {
  const c = active[0];
  const cycleYear = (dateKey(c.cycle_start) || today).slice(0, 4);
  const testDate = dateKey(c.test_date);
  const raw = (await dv.io.load(c.file.path)) ?? "";
  const clean = raw.replace(/^---[\s\S]*?---\s*/, "").replace(/\r\n/g, "\n");
  const parts = clean.split(/^##\s+/m);

  const schedPart = parts.slice(1).find(part =>
    /^(test schedule|five-day syllabus|syllabus for this cycle|cycle goals)/i.test(part.split("\n")[0].trim())
  );
  if (schedPart) {
    const body = schedPart.slice(schedPart.indexOf("\n") + 1).trim();
    const chunks = body
      .split(/\n+/)
      .flatMap(line => line.split(/;\s*(?=\d{1,2}(?:[–-]\d{1,2})?\s+[A-Za-z]{3}\b)/))
      .map(s => s.trim())
      .filter(Boolean);

    const rows = [];
    for (const chunk of chunks) {
      const m = chunk.match(/^(\d{1,2}(?:[–-]\d{1,2})?\s+[A-Za-z]{3})\s*[—–-]\s*(.+)$/);
      if (!m) continue;
      const dateLabel = m[1].trim();
      const focus = m[2].trim().replace(/\.$/, "");
      const span = parseSpan(dateLabel, cycleYear);
      let status = "○";
      if (span) {
        if (testDate && span.s <= testDate && span.e >= testDate) status = "★ Test";
        else if (span.s <= today && span.e >= today) status = "▶ Today";
        else if (span.e < today) status = "✓";
      }
      rows.push([dateLabel, focus, status]);
    }
    if (rows.length) dv.table(["Date", "Focus", "Status"], rows);
    else if (body) dv.paragraph(body);
  }
  dv.paragraph(dv.fileLink(c.file.path, false, "Open cycle →"));
}
~~~

---

## Upcoming Schedule

~~~dataviewjs
const path = "00_Strategy/Cycles/Upcoming Schedule.md";
const raw = (await dv.io.load(path)) ?? "";
const syncDate = raw.match(/synced_date:\s*(\d{4}-\d{2}-\d{2})/)?.[1] ?? "";
const deadline = raw.match(/syllabus_deadline:\s*(\d{4}-\d{2}-\d{2})/)?.[1] ?? "";
const clean = raw.replace(/^---[\s\S]*?---\s*/, "").replace(/\r\n/g, "\n");

const today = new Date().toLocaleDateString("en-CA", { timeZone: "Asia/Kolkata" });
const diffDays = (a, b) => Math.round(
  (new Date(b + "T00:00:00+05:30") - new Date(a + "T00:00:00+05:30")) / 86400000
);
const niceDate = ymd => new Date(ymd + "T00:00:00+05:30").toLocaleDateString("en-IN", {
  day: "numeric", month: "short", timeZone: "Asia/Kolkata"
});
const fmtRange = (s, e) => {
  if (s === e) return niceDate(s);
  if (s.slice(0, 7) === e.slice(0, 7)) return `${Number(s.slice(8, 10))}–${niceDate(e)}`;
  return `${niceDate(s)}–${niceDate(e)}`;
};
const flagBadge = (event, source, notes) => {
  if (/unverified/i.test(source)) return /overlap/i.test(notes) ? "Unverified · Overlap" : "Unverified";
  if (/active/i.test(notes)) return "Active · 9–7";
  if (/pt 1/i.test(notes)) return "Pt 2 (Pt 1: 28 Nov)";
  if (/overlap/i.test(notes)) return "PSM overlap?";
  if (/7d|7 days/i.test(notes)) return "7d window";
  if (/9 am/i.test(notes)) return "9 AM–7 PM";
  return notes || "—";
};

const rows = clean.split("\n")
  .filter(l => l.trim().startsWith("|")).slice(2)
  .map(l => l.split("|").slice(1, -1).map(c => c.trim()))
  .filter(c => c.length >= 4 && /^\d{4}-\d{2}-\d{2}$/.test(c[0]))
  .map(([start, end, event, source, notes = ""]) => ({ start, end: end || start, event, source, notes }))
  .filter(r => r.end >= today);

if (!rows.length) {
  dv.paragraph("No upcoming events.");
} else {
  dv.table(
    ["In", "Date", "Event", "Flag"],
    rows.map(r => [
      r.start <= today ? "Now" : `${diffDays(today, r.start)}d`,
      fmtRange(r.start, r.end),
      r.event,
      flagBadge(r.event, r.source, r.notes)
    ])
  );
  dv.paragraph(`Deadline ${deadline ? `${niceDate(deadline)} (${diffDays(today, deadline)}d)` : "—"} · Synced ${syncDate ? niceDate(syncDate) : "—"} · ${dv.fileLink(path, false, "Edit →")}`);
}
~~~

---

## Tracked subject progress

> `█` units · `▓` est · `░` left · `C/N` Canonical / 00_Notes · `?` unverified cal · `Past` T&D passed

~~~dataviewjs
const subjectOrder = [
  "Anatomy", "Physiology", "Biochemistry", "Pathology", "Pharmacology",
  "Microbiology", "Forensic Medicine", "Community Medicine",
  "Medicine", "Surgery", "Pediatrics", "OBG", "Orthopaedics", "Dermatology",
  "Psychiatry", "Radiology", "Anesthesia", "ENT", "Ophthalmology"
];
const normalize = name => {
  const k = String(name ?? "").trim().toLowerCase();
  if (k === "orthopedics") return "orthopaedics";
  if (k === "forensics") return "forensic medicine";
  if (k === "psm") return "community medicine";
  if (k === "paediatrics") return "pediatrics";
  if (k === "anaesthesia") return "anesthesia";
  if (k === "obgyn") return "obg";
  return k;
};
const subjectDashboards = {
  "Pharmacology": "00_Strategy/Curriculum/Pharmacology Dashboard.md",
  "Forensic Medicine": "00_Strategy/Curriculum/Forensic Medicine Dashboard.md",
  "Pediatrics": "00_Strategy/Curriculum/Pediatrics Dashboard.md",
  "Ophthalmology": "00_Strategy/Curriculum/Ophthalmology Dashboard.md"
};
const bar = (pct, fill = "█") => {
  const n = Math.max(0, Math.min(10, Math.round(pct / 10)));
  return fill.repeat(n) + "░".repeat(10 - n);
};
const today = new Date().toLocaleDateString("en-CA", { timeZone: "Asia/Kolkata" });
const addDays = (ymd, n) => {
  const d = new Date(ymd + "T00:00:00+05:30");
  d.setDate(d.getDate() + n);
  return d.toLocaleDateString("en-CA", { timeZone: "Asia/Kolkata" });
};
const diffDays = (a, b) => Math.round(
  (new Date(b + "T00:00:00+05:30") - new Date(a + "T00:00:00+05:30")) / 86400000
);
const dateKey = value => {
  if (!value) return "";
  if (typeof value === "string") return value.slice(0, 10);
  if (value.toISODate) return value.toISODate();
  return String(value).slice(0, 10);
};
const monthShort = ymd => new Date(ymd + "T00:00:00+05:30").toLocaleDateString("en-IN", {
  month: "short", timeZone: "Asia/Kolkata"
});
const dayNum = ymd => Number(ymd.slice(8, 10));
const fmtRange = (s, e) => {
  if (s === e) return `${dayNum(s)} ${monthShort(s)}`;
  if (s.slice(0, 7) === e.slice(0, 7)) return `${dayNum(s)}–${dayNum(e)} ${monthShort(s)}`;
  return `${dayNum(s)} ${monthShort(s)}–${dayNum(e)} ${monthShort(e)}`;
};

// 1. Unit-tracked curriculum
const unitPages = dv.pages('"00_Strategy/Curriculum"').where(p => p.type === "curriculum");
const unitsByNorm = new Map();
const extraSubjects = [];
for (const p of unitPages) {
  if (!p.subject) continue;
  const n = normalize(p.subject);
  if (!unitsByNorm.has(n)) {
    unitsByNorm.set(n, []);
    if (!subjectOrder.map(normalize).includes(n)) extraSubjects.push(String(p.subject));
  }
  unitsByNorm.get(n).push(p);
}

// 2. Self-reported coverage
const selfPath = "00_Strategy/Curriculum/Recent subject coverage.md";
const selfRaw = (await dv.io.load(selfPath)) ?? "";
const selfClean = selfRaw.replace(/^---[\s\S]*?---\s*/, "").replace(/\r\n/g, "\n");
const selfByNorm = new Map();
for (const part of selfClean.split(/^##\s+/m).slice(1)) {
  const nl = part.indexOf("\n");
  const rawHeading = (nl >= 0 ? part.slice(0, nl) : part).trim();
  const body = (nl >= 0 ? part.slice(nl + 1) : "").trim();
  if (!rawHeading) continue;
  const n = normalize(rawHeading);
  let total = 0, sum = 0, full = 0;
  for (const seg of body.split(/(?<=\.)\s+|\n+/)) {
    const colon = seg.indexOf(":");
    if (colon < 0) continue;
    const lhs = seg.slice(0, colon).trim();
    const rhs = seg.slice(colon + 1).trim();
    if (/\bnot\s+rated\b/i.test(rhs)) continue;
    let score = null;
    if (/\bnot\s+(yet|covered)\b|\bunsure\b/i.test(rhs)) score = 0;
    else if (/\bmostly\s+partial\b/i.test(rhs)) score = 0.6;
    else if (/\bpartial\b/i.test(rhs)) score = 0.5;
    else if (/\b(most|mostly|substantial|covered)\b/i.test(rhs)) score = 1;
    if (score === null) continue;
    let count = 1;
    if (lhs.includes(",")) {
      const parts = lhs.split(",").map(s => s.trim()).filter(Boolean);
      const last = parts.pop() ?? "";
      const lastParts = last.split(/\s+and\s+/i).map(s => s.trim()).filter(Boolean);
      count = parts.length + lastParts.length;
    }
    total += count;
    sum += count * score;
    if (score === 1) full += count;
  }
  let pct = 0, leftLabel = "~";
  if (total > 0) {
    pct = Math.round((sum / total) * 100);
    leftLabel = `${total - full} / ${total}`;
  } else {
    pct = /\bpartial\b/i.test(body) ? 50 : (/\b(covered|most)\b/i.test(body) ? 80 : 0);
  }
  selfByNorm.set(n, { rawHeading, pct, leftLabel });
}

// 3. Active cycle fallback
const activeByNorm = new Map();
for (const c of dv.pages('"00_Strategy/Cycles"').where(p => p.type === "study-cycle" && p.status === "active")) {
  if (!c.subject) continue;
  const start = dateKey(c.cycle_start);
  const test = dateKey(c.test_date);
  if (!start || !test) continue;
  const prepEnd = addDays(test, -1);
  const prepDays = Math.max(1, diffDays(start, prepEnd) + 1);
  const cycleDay = Math.min(Math.max(diffDays(start, today) + 1, 1), prepDays);
  activeByNorm.set(normalize(c.subject), { cycleDay, prepDays });
}

// 4. Live note counts (Canonical / 00_Notes, excl. *.excalidraw.md)
const isNoteFile = p => {
  const path = String(p?.file?.path ?? "");
  return path.endsWith(".md") && !path.endsWith(".excalidraw.md") && !path.endsWith("/AGENTS.md") && path !== "AGENTS.md";
};
const canMap = {
  "Biochemistry": "Biochemistry", "Dermatology": "Dermatology", "Eye": "Ophthalmology",
  "Orthopaedics": "Orthopaedics", "Radiology Notes": "Radiology", "Surgery": "Surgery"
};
const crossCanFolders = ["Endocrinology", "GIT", "Oncology", "Respiratory Sytem"];
const crossCounts = Object.fromEntries(crossCanFolders.map(f => [f, 0]));
const canByNorm = new Map();
for (const p of dv.pages('"Canonical notes"')) {
  if (!isNoteFile(p)) continue;
  const top = String(p.file.path).replace(/^Canonical notes\//, "").split("/")[0];
  if (crossCanFolders.includes(top)) crossCounts[top] += 1;
  else if (canMap[top]) {
    const n = normalize(canMap[top]);
    canByNorm.set(n, (canByNorm.get(n) ?? 0) + 1);
  }
}

const notesMap = {
  "Dermatology_Test_OMR_Integrated": "Dermatology", "ENT": "ENT", "Forensic": "Forensic Medicine",
  "Ophthalmology": "Ophthalmology", "Orthopaedics": "Orthopaedics", "Pediatrics": "Pediatrics",
  "Pharmacology": "Pharmacology", "Physiology": "Physiology"
};
const notesByNorm = new Map();
for (const p of dv.pages('"01_Study Material/00_Notes"')) {
  if (!isNoteFile(p)) continue;
  const top = String(p.file.path).replace(/^01_Study Material\/00_Notes\//, "").split("/")[0];
  if (notesMap[top]) {
    const n = normalize(notesMap[top]);
    notesByNorm.set(n, (notesByNorm.get(n) ?? 0) + 1);
  }
}

// 5. Upcoming & past T&Ds
const schedRaw = (await dv.io.load("00_Strategy/Cycles/Upcoming Schedule.md")) ?? "";
const schedClean = schedRaw.replace(/^---[\s\S]*?---\s*/, "").replace(/\r\n/g, "\n");
const matchTndSubject = title => {
  const t = String(title ?? "").toLowerCase();
  if (/\bpathology\b/.test(t)) return "pathology";
  if (/\bbiochem/.test(t)) return "biochemistry";
  if (/\bsurgery\b/.test(t)) return "surgery";
  if (/\bmicro/.test(t)) return "microbiology";
  if (/\bpsm\b|\bcommunity/.test(t)) return "community medicine";
  if (/\banaesth|\banesth/.test(t)) return "anesthesia";
  if (/\bradiology\b/.test(t)) return "radiology";
  if (/\bmedicine\b/.test(t)) return "medicine";
  if (/\bobs|\bgyn|\bobg\b/.test(t)) return "obg";
  if (/\banatomy\b/.test(t)) return "anatomy";
  if (/\bpsych/.test(t)) return "psychiatry";
  if (/\bpharma/.test(t)) return "pharmacology";
  if (/\bpediat|\bpeds\b/.test(t)) return "pediatrics";
  if (/\bforensic|\bfmt\b/.test(t)) return "forensic medicine";
  if (/\bortho/.test(t)) return "orthopaedics";
  if (/\bderm|\bskin\b/.test(t)) return "dermatology";
  if (/\bent\b/.test(t)) return "ent";
  if (/\bophth|\beye\b/.test(t)) return "ophthalmology";
  if (/\bphysio/.test(t)) return "physiology";
  return null;
};

const tndByNorm = new Map();
const pastTndByNorm = new Map();
let hasSchedRows = false;
for (const line of schedClean.split("\n").filter(l => l.trim().startsWith("|")).slice(2)) {
  const cols = line.split("|").slice(1, -1).map(c => c.trim());
  if (cols.length < 4 || !/^\d{4}-\d{2}-\d{2}$/.test(cols[0])) continue;
  const [start, endRaw, event, source, notes = ""] = cols;
  const end = endRaw || start;
  const n = matchTndSubject(event);
  if (!n) continue;
  hasSchedRows = true;
  if (end < today) {
    const prev = pastTndByNorm.get(n);
    if (!prev || end > prev.end) pastTndByNorm.set(n, { start, end });
    continue;
  }
  const workOnly = source.trim().toLowerCase() === "work";
  const tentative = /tentative|unverified/i.test(event) || /tentative|unverified/i.test(source) || /tentative|unverified/i.test(notes);
  if (!tndByNorm.has(n)) tndByNorm.set(n, []);
  tndByNorm.get(n).push({ start, end, workOnly, tentative });
}

const formatNextTnd = n => {
  const list = tndByNorm.get(n);
  if (!list || !list.length) {
    if (!hasSchedRows) return "—";
    const past = pastTndByNorm.get(n);
    return past ? `Past (${fmtRange(past.start, past.end)})` : "Past";
  }
  list.sort((a, b) => a.start.localeCompare(b.start));
  const merged = [];
  for (const item of list) {
    const prev = merged[merged.length - 1];
    if (prev && diffDays(prev.end, item.start) <= 1) {
      if (item.end > prev.end) prev.end = item.end;
      prev.workOnly = prev.workOnly || item.workOnly;
      prev.tentative = prev.tentative || item.tentative;
    } else merged.push({ ...item });
  }
  const first = merged[0];
  return fmtRange(first.start, first.end) + (first.workOnly ? "*" : "") + (first.tentative ? "?" : "");
};

// 6. Stacked pace bar above the 19-subject table
const allSubjects = [...subjectOrder, ...extraSubjects];
let sumPct = 0;
const rows = allSubjects.map(subject => {
  const n = normalize(subject);
  const self = selfByNorm.get(n);
  const units = unitsByNorm.get(n);
  const active = activeByNorm.get(n);

  let subjectCell = subject;
  if (subjectDashboards[subject]) subjectCell = dv.fileLink(subjectDashboards[subject], false, subject);
  else if (self) subjectCell = `[[Curriculum/Recent subject coverage#${self.rawHeading}|${subject}]]`;

  let firstPassCol = "░░░░░░░░░░ —";
  let leftCol = "—";
  let revisedCol = "—";
  let pct = 0;

  if (units && units.length) {
    const total = units.length;
    const fp = units.filter(p => p.coverage === "first-pass-complete").length;
    const ip = units.filter(p => p.coverage === "in-progress").length;
    const rev = units.filter(p => Number(p.revision_count ?? 0) > 0).length;
    pct = Math.round((fp / total) * 100);
    const revPct = Math.round((rev / total) * 100);
    firstPassCol = `${bar(pct, "█")} ${pct}%`;
    leftCol = `${total - fp} / ${total}` + (ip > 0 ? ` (${ip} IP)` : "");
    revisedCol = `${bar(revPct, "█")} ${revPct}%`;
  } else if (self) {
    pct = self.pct;
    firstPassCol = `${bar(pct, "▓")} ~${pct}%`;
    leftCol = self.leftLabel;
  } else if (active) {
    firstPassCol = `░░░░░░░░░░ Day ${active.cycleDay}/${active.prepDays}`;
  }
  sumPct += pct;

  const cCount = canByNorm.get(n) ?? 0;
  const nCount = notesByNorm.get(n) ?? 0;
  const notesCol = (cCount === 0 && nCount === 0) ? "—" : `${cCount} / ${nCount}`;
  return [subjectCell, firstPassCol, leftCol, revisedCol, notesCol, formatNextTnd(n)];
});

const wholePct = allSubjects.length ? Math.round(sumPct / allSubjects.length) : 0;
const pastCount = hasSchedRows ? (allSubjects.length - tndByNorm.size) : 0;
const targetPct = (hasSchedRows && allSubjects.length) ? Math.round(pastCount / allSubjects.length * 100) : 0;
const lagPct = Math.max(0, targetPct - wholePct);
const upcomingPct = Math.max(0, 100 - wholePct - lagPct);
const doneSubj = (sumPct / 100).toFixed(1);
const lagSubj = Math.max(0, (pastCount * 100 - sumPct) / 100).toFixed(1);
const remSubj = hasSchedRows
  ? Math.max(0, allSubjects.length - pastCount).toFixed(1)
  : Math.max(0, (upcomingPct / 100) * allSubjects.length).toFixed(1);

const stackWrap = dv.el("div", "");
stackWrap.style.marginBottom = "10px";
const stackBar = document.createElement("div");
stackBar.style.display = "flex";
stackBar.style.height = "12px";
stackBar.style.borderRadius = "999px";
stackBar.style.overflow = "hidden";
stackBar.style.background = "var(--background-modifier-border)";
const seg = (pct, bg) => {
  const el = document.createElement("div");
  el.style.width = `${pct}%`;
  el.style.height = "100%";
  el.style.background = bg;
  return el;
};
stackBar.appendChild(seg(wholePct, "#8b5cf6"));
if (lagPct > 0) stackBar.appendChild(seg(lagPct, "#ef4444"));
stackWrap.appendChild(stackBar);
const stackLegend = document.createElement("div");
stackLegend.textContent = `Done ~${wholePct}% (${doneSubj}) · Lag ${lagPct}% (${lagSubj}) · Remaining ${upcomingPct}% (${remSubj})`;
stackLegend.style.fontSize = "0.78em";
stackLegend.style.fontFamily = "var(--font-monospace)";
stackLegend.style.marginTop = "4px";
stackLegend.style.opacity = "0.8";
stackWrap.appendChild(stackLegend);

dv.table(["Subject", "First pass", "Left", "Revised", "Notes (C/N)", "Next T&D"], rows);
const crossLine = crossCanFolders.map(f => `${f} (${crossCounts[f]})`).join(" · ");
dv.paragraph(`**Cross-subject canonical notes:** ${crossLine}`);
~~~

---

## Vault Inventory

~~~dataviewjs
const isNoteFile = p => {
  const path = String(p?.file?.path ?? "");
  return path.endsWith(".md") && !path.endsWith(".excalidraw.md") && !path.endsWith("/AGENTS.md") && path !== "AGENTS.md";
};
const countStatus = pages => ({
  total: pages.length,
  final: pages.filter(p => p.note_status === "final").length,
  review: pages.filter(p => p.note_status === "needs-review" || p.note_status === "draft").length
});

const curr = dv.pages('"00_Strategy/Curriculum"').where(p => p.type === "curriculum");
const currFp = curr.where(p => p.coverage === "first-pass-complete").length;
const currSubj = new Set(curr.map(p => p.subject).filter(Boolean)).size;
const currS = countStatus(curr);

const can = [...dv.pages('"Canonical notes"')].filter(isNoteFile);
const canS = countStatus(can);

const notes = [...dv.pages('"01_Study Material/00_Notes"')].filter(isNoteFile);
const notesS = countStatus(notes);

const src = dv.pages('"00_Strategy/Sources"').where(p => p.type === "study-source");
const srcS = countStatus(src);

dv.table(
  ["Layer", "Items", "Final", "Review / Draft", "Breakdown"],
  [
    ["Curriculum", currS.total, currS.final, currS.review, `${currFp} first-pass · ${currSubj} subj`],
    ["Canonical notes", canS.total, canS.final, canS.review || "—", "6 subj + 4 sys"],
    ["00_Notes", notesS.total, notesS.final, notesS.review || "—", "8 subj"],
    ["Source registry", srcS.total, srcS.final, srcS.review, "—"]
  ]
);

for (const subj of ["Medicine", "Surgery"]) {
  const units = curr.where(p => p.subject === subj && p.section);
  if (!units.length) continue;
  dv.header(3, `${subj} — Systems`);
  const sections = [...new Set(units.map(p => p.section))].sort();
  dv.table(
    ["System", "First pass", "Coverage"],
    sections.map(section => {
      const sUnits = units.where(p => p.section === section);
      const done = sUnits.where(p => p.coverage === "first-pass-complete").length;
      const pct = sUnits.length ? Math.round(done / sUnits.length * 100) : 0;
      const bar = "█".repeat(Math.round(pct / 10)) + "░".repeat(10 - Math.round(pct / 10));
      return [section, `${bar} ${pct}%`, `${done} / ${sUnits.length}`];
    })
  );
}
~~~

---

[[Curriculum/Subject Dashboards|Dashboards]] · [[Curriculum/Recent subject coverage|Self-Report]] · [[Cycles/Upcoming Schedule|Schedule]] · [[Views/medicine-systems.base|Medicine]] · [[Views/surgery-systems.base|Surgery]] · [[Views/study-sources.base|Sources]] · [[STUDY OS — README|Guide]]
