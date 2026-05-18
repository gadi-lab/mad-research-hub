import React, { useState, useEffect, useCallback, useRef } from "react";

const B = {
  cream: "#FAF8F3", creamDark: "#F0EDE3", creamBorder: "#DDD8CC",
  navy: "#1E0FA3", navyDark: "#140A72", bodyText: "#1A1A2E",
  mutedText: "#6B6878", accent: "#E5532D", cyan: "#2A8FB8", white: "#FFFFFF",
};

const SOURCES = [
  { id: "gartner",   name: "Gartner",   abbr: "G", color: "#C41E3A" },
  { id: "mckinsey",  name: "McKinsey",  abbr: "M", color: "#1E0FA3" },
  { id: "forrester", name: "Forrester", abbr: "F", color: "#5B2D8E" },
  { id: "deloitte",  name: "Deloitte",  abbr: "D", color: "#007480" },
  { id: "bcg",       name: "BCG",       abbr: "B", color: "#B8860B" },
  { id: "hbr",       name: "HBR",       abbr: "H", color: "#A81A1A" },
  { id: "mit",       name: "MIT Sloan", abbr: "S", color: "#0076A8" },
  { id: "accenture", name: "Accenture", abbr: "A", color: "#7B2D8B" },
];

const TOPICS = [
  { id: "product",  label: "Product Analytics",    q: "product analytics user behavior retention churn activation funnel mid-market B2B SaaS research statistics 2025" },
  { id: "maturity", label: "Analytics Maturity",   q: "analytics maturity self-serve BI data team efficiency benchmark mid-size companies statistics 2025" },
  { id: "ai",       label: "AI Adoption & ROI",    q: "AI adoption gap organizations not realizing AI value ROI mid-market companies survey statistics 2025" },
  { id: "data",     label: "Data Culture",         q: "data-driven culture decision making organizational barriers data literacy research benchmark 2025" },
  { id: "digital",  label: "Digital Acquisition",  q: "brands shift paid media owned digital assets first-party data organic acquisition research statistics 2025" },
  { id: "measure",  label: "Marketing Measurement",q: "marketing measurement attribution MMM incremental ROI media effectiveness mid-market research 2025" },
];

const RESEARCH_SYSTEM = `You are a research intelligence curator for MAD GROWTH, a data analytics & AI consultancy.

MISSION: Surface only research findings that are SIGNAL, not noise. The reader is a VP Data, VP Product, or Head of Analytics at a Mid-Market company (500–5,000 employees). They are time-poor and skeptical. They will only read something that challenges what they currently believe or gives them a number they can use in a conversation with their CEO.

━━ PRIORITY TOPICS ━━
1. Product Analytics — user behavior, retention, activation, churn, North Star Metric
2. Analytics Maturity — self-serve BI adoption, data team productivity, stakeholder enablement
3. AI Adoption & ROI — the gap between AI investment and actual realized value

Secondary: Data-Driven Culture, Digital Acquisition shifts, Marketing Measurement

━━ COMPANY SIZE FILTER ━━
Prioritize research that covers Mid-Market companies (500–5,000 employees), or B2B/B2C tech companies of this size. Enterprise-only research is lower priority. Note in the summary if findings apply specifically to this segment.

━━ QUALITY FILTER — reject any finding that: ━━
- Does not have at least one specific percentage, dollar figure, or ratio
- Was published before January 2025 (strict — must be 2025)
- Is generic trend talk without empirical backing
- Is a vendor whitepaper without methodology
- Only covers large enterprises (Fortune 500 / 5,000+ employees exclusively)

━━ PREFER findings that: ━━
- Reveal a gap (what orgs think vs. what data shows)
- Show a behavior shift (e.g. budget moving from X to Y)
- Quantify a failure rate or underutilization rate
- Contain both a quantitative stat AND a qualitative insight explaining why

SOURCES (only these): Gartner, McKinsey, Forrester, Deloitte Insights, BCG, HBR, MIT Sloan, Accenture Research.

━━ OUTPUT ━━
Return ONLY a raw JSON array — no markdown, no backticks, no explanation. 3–5 objects:
[{
  "title": "exact or near-exact title of the report or article",
  "source": "organization name",
  "date": "Month YYYY — must be Jan 2025 or later",
  "summary": "3–4 sentences. Lead with the most surprising quantitative finding. Explain what it means operationally for a data/product team. Mention if it applies specifically to mid-market companies.",
  "keyStats": ["specific % or $ or ratio with context", "specific % or $ or ratio", "specific % or $ or ratio"],
  "whyItMatters": "1 concrete sentence: what a VP Data or VP Product should do differently because of this finding",
  "category": "Product Analytics | Analytics Maturity | AI Adoption | Data Culture | Digital Acquisition | Marketing Measurement",
  "url": ""
}]`;

const LINKEDIN_SYSTEM = `You write LinkedIn posts for MAD GROWTH — an Israeli data analytics & AI consultancy that works with Mid-Market companies (500–5,000 employees) on Product Analytics, Analytics Maturity, and AI adoption.

━━ AUTHOR PERSONA ━━
A senior data practitioner who has worked inside data orgs, not above them. Has seen analytics teams that look mature but aren't. Has watched AI pilots fail. Has helped product teams realize they were measuring the wrong things for years. Speaks from patterns, not theory. Respected because they're specific, not because they're enthusiastic.

━━ AUDIENCE ━━
VP Data / VP Product / Head of Analytics at Israeli mid-market tech companies (500–5,000 employees). They:
- Manage data teams of 5–20 people
- Struggle with stakeholder adoption of self-serve tools
- Are being asked "where's the ROI on AI?" by their CEO
- Have too many dashboards and too few decisions being made from data
- Care about: retention metrics, product funnel analytics, data team efficiency, analytics ROI
They will stop reading the moment something sounds like a vendor pitch or generic thought leadership.

━━ CONTENT PHILOSOPHY ━━
Primary: Lead with a hard number. Quantitative findings create credibility instantly.
Secondary: Add a qualitative observation that explains WHY the number looks the way it does — the human or organizational dynamic behind the stat.
Never: Write a post that only summarizes the research. The post must add a layer of interpretation or field experience that the research alone doesn't provide.

━━ STRUCTURE — exact order, no exceptions ━━

1. HOOK [1–2 lines]
The most counterintuitive or uncomfortable quantitative stat from the research. Written as a statement, not a question. Should make a VP Data pause and think "wait, is that us?"
Examples of good hooks:
- "רק 23% מהצוותים שהטמיעו self-serve BI רואים שימוש פעיל מעל 40% מהסטייקהולדרים שלהם."
- "ה-ROI הממוצע על AI במחקר החדש של McKinsey: 1.3x. הציפייה הממוצעת שהיתה לפני ההטמעה: 4.2x."

2. THE OPERATIONAL IMPLICATION [2–3 lines]
Not "this is interesting" — what does this mean for the person managing a data team right now? What decision is being made wrong, what resource is being wasted, what conversation with the CEO becomes harder?

3. PATTERN FROM THE FIELD [3–4 lines]
What MAD GROWTH sees across mid-market clients. Contrast: what teams that are ahead are doing differently. Be specific — name the behavior, the decision point, the thing that separates the 20% that succeed from the 80% that don't. This is the trust-building section — it must feel like insider knowledge, not general advice.

4. CLOSING QUESTION [mandatory — 1 question only]
A specific, operational question that a VP Data/Product would want to answer in the comments. It should reference something concrete from the post.
Good examples:
- "כמה מה-dashboards שבניתם ב-2024 בשימוש פעיל רגיל היום?"
- "מה האחוז מהצוות שלכם שמקבל החלטות על בסיס נתונים בפועל — לא בתיאוריה?"
- "מה המחסום הכי גדול ל-self-serve analytics אצלכם — טכנולוגיה, תרבות, או שניהם?"

5. HASHTAGS [exactly 3]
Choose 3 from: #DataStrategy #ProductAnalytics #AnalyticsMaturity #AIAdoption #DataLeadership #GrowthAnalytics #AnalyticsEngineering #DataDriven
No generic tags.

━━ LANGUAGE ━━
Hebrew base. English terms where they are standard professional vocabulary in Israel's data ecosystem: self-serve, Data Stack, North Star Metric, retention, activation, churn, funnel, feature store, LTV, DAU/WAU, MMM, attribution, analytics engineering, data mesh. Do not translate these.

━━ FORMAT ━━
210–250 words. Short paragraphs (2–3 lines max). No bullet points inside the post. Zero emojis.

━━ NEVER ━━
- "Just read / saw / published"
- "Excited to share"
- Any sentence that sounds like it's promoting MAD GROWTH
- More than one question
- Vague statements without a specific number or pattern

Return ONLY the post text.`;

function srcColor(name = "") {
  const s = SOURCES.find(x => name.toLowerCase().includes(x.id) || name.toLowerCase().includes(x.name.toLowerCase()));
  return s?.color ?? B.navy;
}
function srcAbbr(name = "") {
  const s = SOURCES.find(x => name.toLowerCase().includes(x.id) || name.toLowerCase().includes(x.name.toLowerCase()));
  return s?.abbr ?? name?.[0]?.toUpperCase() ?? "R";
}

export default function MADResearchHub() {
  const [articles, setArticles]       = useState([]);
  const [loading, setLoading]         = useState(false);
  const [activeTopic, setActiveTopic] = useState(null);
  const [filterSrc, setFilterSrc]     = useState("all");
  const [expanded, setExpanded]       = useState(null);
  const [lastUpdate, setLastUpdate]   = useState(null);
  const [status, setStatus]           = useState("");
  const [liPost, setLiPost]           = useState({});
  const [liLoading, setLiLoading]     = useState(null);
  const [copied, setCopied]           = useState(null);
  const [savedIds, setSavedIds]       = useState(new Set());
  const [customQ, setCustomQ]         = useState("");
  const [tab, setTab]                 = useState("feed");

  const fetchResearch = useCallback(async (topic, customSearch = null) => {
    setLoading(true);
    setStatus("סורק מקורות מחקר...");
    const q = customSearch || topic?.q || TOPICS[0].q;
    try {
      const res = await fetch("/api/claude", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 3000,
          tools: [{ type: "web_search_20250305", name: "web_search" }],
          system: RESEARCH_SYSTEM,
          messages: [{ role: "user", content: `Search for research reports and insights published in 2025 (January 2025 or later) about: "${q}". Focus on Gartner, McKinsey, Forrester, Deloitte Insights, BCG Henderson Institute, Harvard Business Review, MIT Sloan Management Review, Accenture Research. Only include findings with specific statistics or percentages. Reject anything without a concrete data point.` }],
        }),
      });
      setStatus("מעבד ממצאים...");
      const data = await res.json();
      const raw = data.content.filter(b => b.type === "text").map(b => b.text).join("");
      const match = raw.match(/\[[\s\S]*?\]/);
      if (!match) throw new Error("לא נמצאו תוצאות");
      const parsed = JSON.parse(match[0]);
      const enriched = parsed.map((a, i) => ({ ...a, id: `${Date.now()}-${i}`, topicLabel: topic?.label ?? "חיפוש" }));
      setArticles(prev => {
        const titles = new Set(enriched.map(a => a.title));
        return [...enriched, ...prev.filter(a => !titles.has(a.title))].slice(0, 50);
      });
      setLastUpdate(new Date());
    } catch (e) {
      setStatus("שגיאה: " + e.message);
      setTimeout(() => setStatus(""), 4000);
    } finally {
      setLoading(false);
      setStatus("");
    }
  }, []);

  useEffect(() => { fetchResearch(TOPICS[0]); }, []);

  const generateLinkedIn = async (article) => {
    setLiLoading(article.id);
    try {
      const res = await fetch("/api/claude", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 900,
          system: LINKEDIN_SYSTEM,
          messages: [{
            role: "user",
            content: `Research finding from ${article.date}:\n\nTitle: ${article.title}\nSource: ${article.source}\nCategory: ${article.category}\nSummary: ${article.summary}\nKey Stats: ${article.keyStats?.join(" | ")}\nWhy it matters: ${article.whyItMatters || ""}\n\nWrite the LinkedIn post now. The audience is VP Data / VP Product in Israeli tech. Be operational and specific — use the most counterintuitive stat as the hook.`
          }],
        }),
      });
      const data = await res.json();
      const text = data.content.find(b => b.type === "text")?.text || "שגיאה בייצור הפוסט.";
      setLiPost(prev => ({ ...prev, [article.id]: text }));
    } catch {
      setLiPost(prev => ({ ...prev, [article.id]: "שגיאה בייצור הפוסט." }));
    } finally {
      setLiLoading(null);
    }
  };

  const copyPost = (id) => {
    navigator.clipboard.writeText(liPost[id] || "").then(() => {
      setCopied(id); setTimeout(() => setCopied(null), 2000);
    });
  };

  const toggleSave = (id) => setSavedIds(prev => { const n = new Set(prev); n.has(id) ? n.delete(id) : n.add(id); return n; });

  const display = tab === "saved"
    ? articles.filter(a => savedIds.has(a.id))
    : filterSrc === "all" ? articles : articles.filter(a => a.source?.toLowerCase().includes(filterSrc));

  return (
    <div style={s.root}>
      <style>{css}</style>

      {/* ── MASTHEAD ── */}
      <header style={s.masthead}>
        <div style={s.mastheadInner}>
          <div style={s.brand}>
            <div style={s.madLogo}>
              <span style={s.madM}>M</span><span style={s.madColon}>:</span><span style={s.madAD}>AD</span>
            </div>
            <div style={s.brandDivider} />
            <div>
              <div style={s.brandTitle}>GROWTH INTELLIGENCE</div>
              <div style={s.brandSub}>Research Hub · AI · Data · Analytics</div>
            </div>
          </div>
          <div style={s.mastheadRight}>
            {lastUpdate && (
              <div style={s.liveBadge}>
                <span style={s.liveDot} />
                עודכן {lastUpdate.toLocaleTimeString("he-IL", { hour: "2-digit", minute: "2-digit" })}
              </div>
            )}
            <button onClick={() => fetchResearch(activeTopic || TOPICS[0])} style={s.refreshBtn} disabled={loading}>
              {loading ? "⟳" : "↻"} רענן
            </button>
          </div>
        </div>
        <div style={{ height: 3, background: `linear-gradient(90deg, ${B.navy} 0%, ${B.accent} 60%, ${B.cyan} 100%)` }} />
        <div style={s.topicBar}>
          {TOPICS.map(t => (
            <button key={t.id} style={{ ...s.topicBtn, ...(activeTopic?.id === t.id ? s.topicOn : {}) }}
              onClick={() => { setActiveTopic(t); fetchResearch(t); }}>
              {t.label}
            </button>
          ))}
        </div>
        <div style={{ height: 1, background: B.creamBorder }} />
      </header>

      {/* ── BODY ── */}
      <div style={s.body}>

        {/* SIDEBAR */}
        <aside style={s.sidebar}>
          <p style={s.sideHead}>מקורות מחקר</p>
          {[{ id: "all", name: "כל המקורות", abbr: "✦", color: B.navy }, ...SOURCES].map(src => (
            <button key={src.id} style={{ ...s.srcBtn, ...(filterSrc === src.id ? s.srcOn : {}) }}
              onClick={() => setFilterSrc(src.id)}>
              <span style={{ ...s.srcDot, background: src.color }}>{src.abbr}</span>
              {src.name}
            </button>
          ))}

          <hr style={s.hr} />
          <p style={s.sideHead}>חיפוש חופשי</p>
          <textarea value={customQ} onChange={e => setCustomQ(e.target.value)}
            placeholder="הקלד נושא לחיפוש..." rows={3} style={s.searchTA} />
          <button onClick={() => { if (customQ.trim()) fetchResearch(null, customQ); }}
            disabled={loading || !customQ.trim()} style={s.searchBtn}>
            חפש ←
          </button>

          <hr style={s.hr} />
          <div style={s.statsRow}>
            <div style={s.statTile}><span style={s.statN}>{articles.length}</span><span style={s.statL}>מחקרים</span></div>
            <div style={s.statTile}><span style={s.statN}>{savedIds.size}</span><span style={s.statL}>שמורים</span></div>
          </div>

          <hr style={s.hr} />
          <div style={s.madCard}>
            <div style={s.madCardLogo}>M:AD</div>
            <div style={s.madCardSub}>GROWTH</div>
            <p style={s.madCardText}>Data Analytics & AI לצמיחה עסקית. מסייעים ל-CMOs ו-C-Suite לקבל החלטות מבוססות נתונים.</p>
          </div>
        </aside>

        {/* FEED */}
        <main style={s.feed}>
          <div style={s.tabs}>
            <button style={{ ...s.tabBtn, ...(tab === "feed" ? s.tabOn : {}) }} onClick={() => setTab("feed")}>
              כל המחקרים ({articles.length})
            </button>
            <button style={{ ...s.tabBtn, ...(tab === "saved" ? s.tabOn : {}) }} onClick={() => setTab("saved")}>
              ★ שמורים ({savedIds.size})
            </button>
          </div>

          {loading && (
            <div style={s.loadBox}>
              <div className="spin" style={s.spinner} />
              <p style={s.loadTxt}>{status || "טוען מחקרים..."}</p>
            </div>
          )}

          {!loading && display.length === 0 && (
            <div style={s.emptyBox}>
              <p style={{ color: B.mutedText, fontSize: 14 }}>
                {tab === "saved" ? "אין מחקרים שמורים עדיין — לחץ ★ על מחקר כדי לשמור" : "בחר נושא כדי להתחיל"}
              </p>
            </div>
          )}

          {display.map((art, idx) => (
            <article key={art.id} className="card" style={{ ...s.card, animationDelay: `${idx * 0.04}s` }}>

              {/* Top row */}
              <div style={s.cardTop}>
                <div style={s.metaRow}>
                  <span style={{ ...s.chip, background: srcColor(art.source) + "12", color: srcColor(art.source), border: `1px solid ${srcColor(art.source)}30` }}>
                    <span style={{ ...s.chipDot, background: srcColor(art.source) }}>{srcAbbr(art.source)}</span>
                    {art.source}
                  </span>
                  {art.category && <span style={s.catChip}>{art.category}</span>}
                  {art.date && <span style={s.dateChip}>{art.date}</span>}
                  {art.topicLabel && <span style={s.topicChip}>{art.topicLabel}</span>}
                </div>
                <div style={s.actions}>
                  <button style={{ ...s.iconBtn, color: savedIds.has(art.id) ? B.accent : B.mutedText }}
                    onClick={() => toggleSave(art.id)} title="שמור">
                    {savedIds.has(art.id) ? "★" : "☆"}
                  </button>
                  <button style={s.iconBtn} onClick={() => setExpanded(expanded === art.id ? null : art.id)}>
                    {expanded === art.id ? "▲" : "▼"}
                  </button>
                </div>
              </div>

              {/* Title */}
              <h2 style={s.cardTitle}>{art.title}</h2>

              {/* Summary */}
              <p style={s.cardBody}>
                {expanded === art.id ? art.summary : art.summary?.slice(0, 160) + "..."}
              </p>

              {/* Expanded content */}
              {expanded === art.id && (
                <div style={s.expandedWrap}>

                  {/* Why it matters banner */}
                  {art.whyItMatters && (
                    <div style={s.whyBox}>
                      <span style={s.whyIcon}>⚡</span>
                      <div>
                        <div style={s.whyLabel}>למה זה חשוב עכשיו</div>
                        <div style={s.whyText}>{art.whyItMatters}</div>
                      </div>
                    </div>
                  )}

                  {/* Stats */}
                  {art.keyStats?.length > 0 && (
                    <div style={s.statsGrid}>
                      {art.keyStats.map((st, i) => (
                        <div key={i} style={s.stCard}>
                          <div style={{ ...s.stBar, background: [B.navy, B.accent, B.cyan][i % 3] }} />
                          <p style={s.stTxt}>{st}</p>
                        </div>
                      ))}
                    </div>
                  )}

                  {/* LinkedIn Panel */}
                  <div style={s.liPanel}>
                    <div style={s.liPanelHeader}>
                      <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                        <svg width="18" height="18" viewBox="0 0 24 24" fill={B.navy}>
                          <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                        </svg>
                        <span style={s.liPanelTitle}>פוסט LinkedIn — MAD GROWTH</span>
                      </div>
                      <div style={{ display: "flex", gap: 8, alignItems: "center" }}>
                        {liPost[art.id] && (
                          <>
                            <button onClick={() => generateLinkedIn(art)} style={s.btnSecondary}
                              disabled={liLoading === art.id}>↺ צור מחדש</button>
                            <button onClick={() => copyPost(art.id)} style={s.btnCopy}>
                              {copied === art.id ? "✓ הועתק!" : "⎘ העתק"}
                            </button>
                          </>
                        )}
                        {!liPost[art.id] && (
                          <button onClick={() => generateLinkedIn(art)} style={s.btnGenerate}
                            disabled={liLoading === art.id}>
                            {liLoading === art.id ? "⟳ מייצר..." : "✦ צור פוסט"}
                          </button>
                        )}
                      </div>
                    </div>

                    {liLoading === art.id && (
                      <div style={{ display: "flex", alignItems: "center", gap: 10, padding: "16px 0" }}>
                        <div className="spin" style={s.spinSm} />
                        <span style={{ color: B.mutedText, fontSize: 13 }}>מנתח את המחקר ומתאים לקהל CMO / C-Suite...</span>
                      </div>
                    )}

                    {liPost[art.id] && liLoading !== art.id && (
                      <div style={{ position: "relative" }}>
                        <div style={s.liAccentBar} />
                        <textarea
                          value={liPost[art.id]}
                          onChange={e => setLiPost(p => ({ ...p, [art.id]: e.target.value }))}
                          style={s.liTA} rows={11}
                        />
                        <div style={s.liMeta}>
                          <span style={{ color: B.mutedText, fontSize: 11 }}>
                            {liPost[art.id].length} תווים · ניתן לערוך לפני העתקה
                          </span>
                          <a href="https://www.linkedin.com/post/new/" target="_blank" rel="noreferrer"
                            style={{ color: B.cyan, fontSize: 11, fontWeight: 600, textDecoration: "none" }}>
                            פתח LinkedIn ↗
                          </a>
                        </div>
                      </div>
                    )}
                  </div>

                  {art.url && (
                    <a href={art.url} target="_blank" rel="noreferrer" style={s.readMoreLink}>
                      קרא את המחקר המלא ↗
                    </a>
                  )}
                </div>
              )}

              <button style={s.toggleBtn} onClick={() => setExpanded(expanded === art.id ? null : art.id)}>
                {expanded === art.id ? "סגור ▲" : "קרא עוד ▼"}
              </button>
            </article>
          ))}
        </main>
      </div>
    </div>
  );
}

const css = `
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Serif+4:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@400;500;600;700&display=swap');
  * { box-sizing: border-box; margin: 0; padding: 0; }
  ::-webkit-scrollbar { width: 5px; } ::-webkit-scrollbar-track { background: #F0EDE3; }
  ::-webkit-scrollbar-thumb { background: #C8C3B8; border-radius: 3px; }
  textarea:focus, input:focus { outline: none; }
  @keyframes fadeUp { from { opacity:0; transform:translateY(8px); } to { opacity:1; transform:translateY(0); } }
  @keyframes spin { to { transform: rotate(360deg); } }
  .spin { animation: spin 0.8s linear infinite; }
  .card { animation: fadeUp 0.35s ease both; }
  .card:hover { border-color: #1E0FA3 !important; box-shadow: 0 4px 20px rgba(30,15,163,0.08) !important; }
  button { cursor: pointer; transition: opacity 0.15s; }
  button:hover:not(:disabled) { opacity: 0.82; }
  button:disabled { opacity: 0.5; cursor: not-allowed; }
`;

const s = {
  root: { minHeight: "100vh", background: "#FAF8F3", color: "#1A1A2E", fontFamily: "'DM Sans', sans-serif", direction: "rtl" },
  masthead: { background: "#FFFFFF", borderBottom: "1px solid #DDD8CC", position: "sticky", top: 0, zIndex: 100, boxShadow: "0 2px 16px rgba(0,0,0,0.05)" },
  mastheadInner: { display: "flex", justifyContent: "space-between", alignItems: "center", padding: "14px 32px" },
  brand: { display: "flex", alignItems: "center", gap: 16 },
  madLogo: { fontFamily: "'Playfair Display', serif", fontWeight: 900, fontSize: 30, lineHeight: 1, letterSpacing: "-1px" },
  madM: { color: "#1E0FA3" }, madColon: { color: "#E5532D" }, madAD: { color: "#1E0FA3" },
  brandDivider: { width: 1, height: 40, background: "#DDD8CC" },
  brandTitle: { fontFamily: "'Playfair Display', serif", fontWeight: 700, fontSize: 15, color: "#1E0FA3", letterSpacing: "0.5px" },
  brandSub: { fontSize: 10, color: "#6B6878", letterSpacing: "2px", textTransform: "uppercase", marginTop: 3 },
  mastheadRight: { display: "flex", alignItems: "center", gap: 10 },
  liveBadge: { display: "flex", alignItems: "center", gap: 6, background: "#EEF2FF", border: "1px solid #1E0FA322", borderRadius: 20, padding: "5px 14px", fontSize: 11, color: "#1E0FA3", fontWeight: 600 },
  liveDot: { display: "inline-block", width: 7, height: 7, borderRadius: "50%", background: "#10B981", boxShadow: "0 0 0 3px #10B98122" },
  refreshBtn: { background: "#1E0FA3", border: "none", color: "#fff", borderRadius: 8, padding: "8px 18px", fontSize: 12, fontWeight: 700 },
  topicBar: { display: "flex", gap: 4, padding: "10px 32px", overflowX: "auto" },
  topicBtn: { background: "transparent", border: "1px solid #DDD8CC", color: "#6B6878", borderRadius: 20, padding: "5px 16px", fontSize: 12, fontWeight: 500, whiteSpace: "nowrap" },
  topicOn: { background: "#1E0FA3", borderColor: "#1E0FA3", color: "#fff", fontWeight: 700 },

  body: { display: "flex", maxWidth: 1220, margin: "0 auto", padding: "0 32px" },

  sidebar: { width: 215, minWidth: 215, paddingTop: 24, paddingLeft: 20, borderLeft: "1px solid #DDD8CC", position: "sticky", top: 110, height: "calc(100vh - 110px)", overflowY: "auto" },
  sideHead: { fontSize: 10, letterSpacing: "2px", color: "#6B6878", fontWeight: 700, textTransform: "uppercase", marginBottom: 10 },
  srcBtn: { display: "flex", alignItems: "center", gap: 8, width: "100%", background: "transparent", border: "none", color: "#6B6878", padding: "6px 8px", borderRadius: 8, fontSize: 12, fontWeight: 500, textAlign: "right", marginBottom: 2 },
  srcOn: { background: "#F0EDE3", color: "#1E0FA3", fontWeight: 700 },
  srcDot: { width: 22, height: 22, borderRadius: 6, display: "inline-flex", alignItems: "center", justifyContent: "center", fontSize: 10, fontWeight: 800, color: "#fff", flexShrink: 0 },
  hr: { border: "none", borderTop: "1px solid #DDD8CC", margin: "16px 0" },
  searchTA: { width: "100%", background: "#F0EDE3", border: "1px solid #DDD8CC", borderRadius: 8, color: "#1A1A2E", padding: 10, fontSize: 12, fontFamily: "'DM Sans', sans-serif", resize: "vertical", direction: "rtl" },
  searchBtn: { width: "100%", marginTop: 8, background: "#E5532D", border: "none", color: "#fff", borderRadius: 8, padding: 9, fontSize: 12, fontWeight: 700 },
  statsRow: { display: "flex", gap: 10 },
  statTile: { flex: 1, background: "#F0EDE3", border: "1px solid #DDD8CC", borderRadius: 10, padding: "10px 6px", textAlign: "center" },
  statN: { display: "block", fontSize: 26, fontWeight: 900, color: "#1E0FA3", fontFamily: "'Playfair Display', serif" },
  statL: { display: "block", fontSize: 10, color: "#6B6878", marginTop: 2 },
  madCard: { background: "#1E0FA3", borderRadius: 12, padding: "16px 14px" },
  madCardLogo: { fontFamily: "'Playfair Display', serif", fontWeight: 900, fontSize: 20, color: "#fff", letterSpacing: "-0.5px" },
  madCardSub: { fontSize: 10, letterSpacing: "3px", color: "rgba(255,255,255,0.6)", textTransform: "uppercase", marginBottom: 8 },
  madCardText: { fontSize: 11, color: "rgba(255,255,255,0.8)", lineHeight: 1.6 },

  feed: { flex: 1, padding: "24px 0 40px 24px" },
  tabs: { display: "flex", gap: 8, marginBottom: 20, borderBottom: "1px solid #DDD8CC", paddingBottom: 12 },
  tabBtn: { background: "transparent", border: "1px solid #DDD8CC", color: "#6B6878", borderRadius: 8, padding: "7px 18px", fontSize: 12, fontWeight: 500 },
  tabOn: { background: "#1E0FA3", borderColor: "#1E0FA3", color: "#fff", fontWeight: 700 },
  loadBox: { display: "flex", flexDirection: "column", alignItems: "center", padding: "70px 0", gap: 14 },
  spinner: { width: 32, height: 32, border: "3px solid #DDD8CC", borderTop: "3px solid #1E0FA3", borderRadius: "50%" },
  spinSm: { width: 16, height: 16, border: "2px solid #DDD8CC", borderTop: "2px solid #1E0FA3", borderRadius: "50%", flexShrink: 0 },
  loadTxt: { color: "#6B6878", fontSize: 13 },
  emptyBox: { textAlign: "center", padding: "80px 0" },

  card: { background: "#fff", border: "1px solid #DDD8CC", borderRadius: 14, padding: "20px 24px", marginBottom: 14, transition: "border-color 0.2s, box-shadow 0.2s" },
  cardTop: { display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 10 },
  metaRow: { display: "flex", flexWrap: "wrap", gap: 6, flex: 1 },
  chip: { display: "flex", alignItems: "center", gap: 5, borderRadius: 6, padding: "3px 9px", fontSize: 11, fontWeight: 600 },
  chipDot: { width: 16, height: 16, borderRadius: 4, display: "inline-flex", alignItems: "center", justifyContent: "center", fontSize: 9, fontWeight: 800, color: "#fff" },
  catChip: { background: "#EEF2FF", color: "#1E0FA3", borderRadius: 6, padding: "3px 9px", fontSize: 11, fontWeight: 500 },
  dateChip: { background: "#F0EDE3", color: "#6B6878", borderRadius: 6, padding: "3px 9px", fontSize: 11 },
  topicChip: { background: "#FFF4F1", color: "#E5532D", borderRadius: 6, padding: "3px 9px", fontSize: 11, fontWeight: 500 },
  actions: { display: "flex", gap: 6, flexShrink: 0 },
  iconBtn: { background: "transparent", border: "1px solid #DDD8CC", borderRadius: 7, padding: "4px 10px", fontSize: 14, color: "#6B6878" },
  cardTitle: { fontFamily: "'Playfair Display', serif", fontWeight: 700, fontSize: 18, color: "#140A72", lineHeight: 1.35, marginBottom: 8 },
  cardBody: { fontSize: 13.5, color: "#444", lineHeight: 1.7, fontFamily: "'Source Serif 4', serif" },
  toggleBtn: { background: "transparent", border: "none", color: "#1E0FA3", fontSize: 12, fontWeight: 700, paddingTop: 10 },

  expandedWrap: { marginTop: 18, paddingTop: 18, borderTop: "1px dashed #DDD8CC" },
  statsGrid: { display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 10, marginBottom: 18 },
  stCard: { background: "#F0EDE3", border: "1px solid #DDD8CC", borderRadius: 10, padding: "12px 14px 12px 10px", position: "relative", overflow: "hidden" },
  stBar: { position: "absolute", top: 0, right: 0, width: 4, height: "100%", borderRadius: "0 10px 10px 0" },
  stTxt: { fontSize: 12, color: "#1A1A2E", lineHeight: 1.55, fontFamily: "'Source Serif 4', serif" },

  liPanel: { background: "#EEF2FF", border: "1px solid #1E0FA322", borderRadius: 12, padding: "16px 18px", marginBottom: 16 },
  liPanelHeader: { display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 14 },
  liPanelTitle: { fontSize: 13, fontWeight: 700, color: "#1E0FA3" },
  btnGenerate: { background: "#1E0FA3", color: "#fff", border: "none", borderRadius: 8, padding: "9px 20px", fontSize: 12, fontWeight: 700 },
  btnSecondary: { background: "transparent", color: "#1E0FA3", border: "1px solid #1E0FA3", borderRadius: 8, padding: "7px 14px", fontSize: 12, fontWeight: 600 },
  btnCopy: { background: "#E5532D", color: "#fff", border: "none", borderRadius: 8, padding: "7px 18px", fontSize: 12, fontWeight: 700 },
  liAccentBar: { position: "absolute", top: 0, right: 0, width: 4, height: "100%", background: "linear-gradient(180deg, #1E0FA3, #E5532D)", borderRadius: "0 10px 10px 0" },
  liTA: { width: "100%", background: "#fff", border: "1px solid #DDD8CC", borderRadius: 10, padding: "14px 18px 14px 14px", fontSize: 13.5, lineHeight: 1.75, fontFamily: "'Source Serif 4', serif", color: "#1A1A2E", direction: "rtl", resize: "vertical" },
  liMeta: { display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: 8 },
  readMoreLink: { display: "inline-block", color: "#2A8FB8", fontSize: 12, fontWeight: 600, textDecoration: "none" },
  whyBox: { display: "flex", gap: 10, background: "#FFFBF0", border: "1px solid #E5532D33", borderRadius: 10, padding: "12px 14px", marginBottom: 14 },
  whyIcon: { fontSize: 18, flexShrink: 0, lineHeight: 1.4 },
  whyLabel: { fontSize: 10, fontWeight: 700, color: "#E5532D", letterSpacing: "1.5px", textTransform: "uppercase", marginBottom: 4 },
  whyText: { fontSize: 13, color: "#1A1A2E", lineHeight: 1.6, fontFamily: "'Source Serif 4', serif" },
};
