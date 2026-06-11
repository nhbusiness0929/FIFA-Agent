<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FIFA Agent Exam フラッシュカード</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { background: #f9fafb; font-family: 'Inter','Helvetica Neue',sans-serif; }
    button:focus { outline: 2px solid #4f46e5; outline-offset: 2px; }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState } = React;

    const CARD_DB = {
      ffar: [
        { front: "What is the maximum service fee (commission) a football agent can charge when representing a player?", back: "3% of the player's basic gross remuneration for the duration of the contract.", explanation: "FFAR Art. 15(1)：エージェントが選手を代理する場合、報酬上限は選手の基本総報酬の3%。クラブ代理の場合は別途規定あり。", article: "FFAR Art. 15", difficulty: "medium" },
        { front: "Can a football agent represent both the player AND the club in the same transaction?", back: "No. Dual representation in the same transaction is prohibited as it creates a conflict of interest.", explanation: "FFAR Art. 12：同一取引における選手とクラブの同時代理は利益相反として禁止。ただし両当事者の書面による同意がある場合を除く（ただし報酬上限規定は依然適用）。", article: "FFAR Art. 12", difficulty: "hard" },
        { front: "What is the minimum duration of a Representation Agreement between an agent and a player?", back: "There is no minimum, but the maximum duration is 2 years.", explanation: "FFAR Art. 16：代理人契約の最長期間は2年。自動更新条項は無効。更新する場合は新たな契約締結が必要。", article: "FFAR Art. 16", difficulty: "easy" },
        { front: "Who is responsible for registering a Representation Agreement on the FIFA Agent Platform?", back: "The football agent is responsible for registering the agreement within 7 days of signing.", explanation: "FFAR Art. 17：エージェントはFIFA Agent Platformへの登録義務を負う。7日以内に登録しなければならない。", article: "FFAR Art. 17", difficulty: "medium" },
        { front: "At what age can a football agent first enter into a Representation Agreement with a player?", back: "A player must be at least 16 years old to sign a Representation Agreement.", explanation: "FFAR Art. 3：16歳未満の未成年選手との代理契約締結は禁止。16歳以上でも保護者の同意が必要な場合がある。", article: "FFAR Art. 3", difficulty: "easy" },
        { front: "What happens if a Representation Agreement expires during an ongoing transfer negotiation?", back: "The agent retains the right to complete the transaction and receive their service fee for that specific deal.", explanation: "FFAR Art. 16(4)：契約期間中に開始された取引は、契約満了後も当該取引完了まで効力が継続する。", article: "FFAR Art. 16", difficulty: "hard" },
        { front: "Can a club employee also act as a licensed football agent?", back: "No. Club officials, directors, or employees cannot hold a football agent licence simultaneously.", explanation: "FFAR Art. 5：クラブの役員・従業員はエージェントライセンスを保有できない。利益相反防止のための規定。", article: "FFAR Art. 5", difficulty: "medium" },
        { front: "What is the 'FIFA Agent Platform' used for?", back: "It is the official FIFA system for registering agents, filing representation agreements, and processing agent fees via the clearing house.", explanation: "FFAR Art. 6・17：全ての代理人登録、契約登録、報酬請求はFIFA Agent Platformを通じて行う義務がある。", article: "FFAR Art. 6", difficulty: "easy" },
      ],
      rstp: [
        { front: "What is the 'transfer window' and how many are permitted per year per association?", back: "A defined registration period for players. Associations may have a maximum of two transfer windows per season.", explanation: "RSTP Art. 6：移籍ウィンドウは1シーズンに最大2回（通常夏・冬）。ウィンドウ外での登録は原則不可。", article: "RSTP Art. 6", difficulty: "easy" },
        { front: "What is 'Training Compensation' and when is it triggered?", back: "A payment owed to the club(s) that trained a player, triggered when a player under 23 signs their first professional contract or transfers before age 23.", explanation: "RSTP Art. 20 & Annex 4：23歳未満選手の最初のプロ契約締結時、または23歳以前の移籍時に発生。育成クラブに対して支払われる。", article: "RSTP Art. 20", difficulty: "medium" },
        { front: "What is the 'Solidarity Mechanism' in football transfers?", back: "5% of any transfer fee is distributed to clubs that trained the player between ages 12 and 23, proportional to years trained.", explanation: "RSTP Art. 21 & Annex 5：移籍金の5%が育成クラブに分配される。12〜15歳は0.25%/年、16〜23歳は0.5%/年。", article: "RSTP Art. 21", difficulty: "medium" },
        { front: "What is the 'Protected Period' in a player's contract?", back: "The first 3 years (or 2 years for players over 28) of a contract, during which termination without just cause results in heavier sanctions.", explanation: "RSTP Art. 17：保護期間中の一方的契約解除は、スポーツ制裁（出場停止）および財務的補償の対象となる。", article: "RSTP Art. 17", difficulty: "hard" },
        { front: "Under RSTP, can a player be registered for more than two clubs in one season?", back: "No. A player may only be registered for a maximum of three clubs in one season, but can only play for two.", explanation: "RSTP Art. 5(3)：1シーズン中に登録できるのは最大3クラブだが、実際に公式戦に出場できるのは2クラブまで。", article: "RSTP Art. 5", difficulty: "hard" },
        { front: "What is an ITC (International Transfer Certificate) and who requests it?", back: "A document confirming a player's registration is clear. The new association requests it from the old association via FIFA's TMS.", explanation: "RSTP Art. 9：国際移籍にはITCが必須。新しい協会がFIFA Transfer Matching System（TMS）を通じて前協会に発行依頼する。", article: "RSTP Art. 9", difficulty: "medium" },
      ],
      statutes: [
        { front: "How many members does the FIFA Council have, and how often does it meet?", back: "The FIFA Council has 37 members and meets at least twice per year.", explanation: "FIFA Statutes Art. 35：FIFAカウンシルは37名（会長・副会長・委員）で構成。年2回以上の開催が義務付けられている。", article: "Statutes Art. 35", difficulty: "medium" },
        { front: "What is the highest decision-making body of FIFA?", back: "The FIFA Congress, which meets at least once a year.", explanation: "FIFA Statutes Art. 25：FIFA会議（Congress）は最高意思決定機関。全加盟協会が参加し、年1回以上開催される。", article: "Statutes Art. 25", difficulty: "easy" },
        { front: "What vote majority is required to amend the FIFA Statutes?", back: "A three-quarter (3/4) majority of the FIFA Congress is required.", explanation: "FIFA Statutes Art. 85：規約改正には議会の4分の3以上の賛成が必要。通常の決議は単純過半数。", article: "Statutes Art. 85", difficulty: "medium" },
        { front: "What is the principle of 'non-political interference' under the FIFA Statutes?", back: "Member associations must be independent and free from government or third-party interference in their activities.", explanation: "FIFA Statutes Art. 19：加盟協会は政府・第三者からの政治的干渉を受けてはならない。違反した場合は資格停止処分の可能性あり。", article: "Statutes Art. 19", difficulty: "hard" },
        { front: "According to FIFA Statutes, which body has jurisdiction over disputes between players and clubs at international level?", back: "The Dispute Resolution Chamber (DRC) of FIFA.", explanation: "FIFA Statutes Art. 57：国際レベルの選手・クラブ間紛争はFIFAの紛争解決委員会（DRC）が管轄。", article: "Statutes Art. 57", difficulty: "medium" },
      ],
      disciplinary: [
        { front: "What is the standard sanction for a player who receives two yellow cards in one match?", back: "The player is sent off (red card equivalent) and automatically suspended for the next match.", explanation: "FDC Art. 52：1試合中の2枚目のイエローカードは退場処分となり、次の公式戦1試合の出場停止が科される。", article: "FDC Art. 52", difficulty: "easy" },
        { front: "Under the FIFA Disciplinary Code, what is 'match manipulation'?", back: "Arranging or influencing the course or result of a match in a manner contrary to sporting ethics, including for betting purposes.", explanation: "FDC Art. 18：試合操作は最も重大な違反の一つ。最低2年の活動停止と罰金が科される。再犯の場合は永久追放も。", article: "FDC Art. 18", difficulty: "medium" },
        { front: "What is the limitation period for disciplinary proceedings under the FIFA Disciplinary Code?", back: "10 years for offences relating to match manipulation; otherwise 2 years for most other offences.", explanation: "FDC Art. 42：八百長関連は10年、その他の違反は原則2年の時効。時効は違反行為が終了した日から起算。", article: "FDC Art. 42", difficulty: "hard" },
        { front: "Can a FIFA sanction be appealed, and if so, to which body?", back: "Yes. FIFA disciplinary decisions can be appealed to the FIFA Appeal Committee, and then to the Court of Arbitration for Sport (CAS).", explanation: "FDC Art. 57：第一審判決はFIFA Appeal Committeeへ不服申し立て可。その後CAS（スポーツ仲裁裁判所）への上訴が最終手段。", article: "FDC Art. 57", difficulty: "medium" },
        { front: "What sanction applies to a club that fields an ineligible player in an official match?", back: "The match may be declared forfeited (3-0 loss) and the club may face additional fines or point deductions.", explanation: "FDC Art. 22：出場資格のない選手を使用したクラブは没収試合（0-3の扱い）となる可能性があり、追加制裁も科される。", article: "FDC Art. 22", difficulty: "medium" },
      ],
      ethics: [
        { front: "What are the core principles of the FIFA Code of Ethics?", back: "Integrity, responsibility, reliability, respect, and loyalty. Officials must uphold these at all times.", explanation: "FIFA Code of Ethics Art. 3：誠実性・責任・信頼性・尊重・忠誠心の5原則。FIFA関係者全員に適用される。", article: "Code of Ethics Art. 3", difficulty: "easy" },
        { front: "What is the '7-step Ethical Decision-Making Framework' in the Ethical Recruitment Guide?", back: "A structured process: (1) identify the issue, (2) gather facts, (3) identify stakeholders, (4) consider options, (5) evaluate consequences, (6) make a decision, (7) reflect.", explanation: "Ethical Recruitment Guide：未成年選手の勧誘場面など倫理的判断が求められる場面で使用する7段階の意思決定プロセス。", article: "Ethical Recruitment Guide", difficulty: "medium" },
        { front: "Under the FIFA Code of Ethics, what constitutes 'corruption'?", back: "Offering, promising, giving, or accepting any undue advantage to/from a person in exchange for acting or refraining from acting in a certain way.", explanation: "Code of Ethics Art. 21：不正な利益の提供・約束・受領が腐敗行為に該当。直接・間接を問わず禁止。", article: "Code of Ethics Art. 21", difficulty: "medium" },
        { front: "What are an agent's obligations under the FFAR when recruiting a minor player?", back: "Agents must comply with the Ethical Recruitment Guide, ensure the minor's best interests are prioritized, and obtain parental/guardian consent.", explanation: "FFAR Art. 3 & Ethical Recruitment Guide：未成年選手の勧誘には保護者同意が必須。選手の教育・福祉を最優先にしなければならない。", article: "FFAR Art. 3", difficulty: "hard" },
        { front: "What is a 'conflict of interest' under the FIFA Code of Ethics, and how should it be handled?", back: "A situation where personal interests could improperly influence professional duties. It must be disclosed immediately to the relevant body.", explanation: "Code of Ethics Art. 19：利益相反は発見次第、関係機関に速やかに開示する義務がある。開示なく行動した場合は違反となる。", article: "Code of Ethics Art. 19", difficulty: "medium" },
      ],
    };

    const TOPICS = [
      { id: "ffar",         label: "FFAR",     full: "FIFA Football Agent Regulations",            desc: "代理人契約・報酬・利益相反・未成年選手",    emoji: "📋", color: "#4f46e5", light: "#eef2ff" },
      { id: "rstp",         label: "RSTP",     full: "Regulations on Status & Transfer of Players", desc: "移籍ルール・選手ステータス・トレーニング補償", emoji: "🔄", color: "#0891b2", light: "#ecfeff" },
      { id: "statutes",     label: "Statutes", full: "FIFA Statutes",                               desc: "FIFA組織構造・加盟協会の権利義務",            emoji: "🏛️", color: "#7c3aed", light: "#f5f3ff" },
      { id: "disciplinary", label: "FDC",      full: "FIFA Disciplinary Code",                     desc: "制裁・懲戒手続き・違反の分類",                emoji: "⚖️", color: "#dc2626", light: "#fef2f2" },
      { id: "ethics",       label: "Ethics",   full: "Code of Ethics & Ethical Recruitment",       desc: "倫理規程・未成年リクルート7ステップ",          emoji: "🤝", color: "#d97706", light: "#fffbeb" },
    ];

    function shuffle(arr) { return [...arr].sort(() => Math.random() - 0.5); }

    function DiffBadge({ level }) {
      const map = { easy: ["#dcfce7","#166534","Easy"], medium: ["#fef9c3","#854d0e","Medium"], hard: ["#fee2e2","#991b1b","Hard"] };
      const [bg, fg, label] = map[level] || map.medium;
      return <span style={{ background: bg, color: fg, fontSize: 11, fontWeight: 700, padding: "2px 8px", borderRadius: 99 }}>{label}</span>;
    }

    function ProgressBar({ correct, total, color }) {
      const pct = total === 0 ? 0 : Math.round((correct / total) * 100);
      return (
        <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
          <div style={{ flex: 1, height: 6, background: "#e5e7eb", borderRadius: 99, overflow: "hidden" }}>
            <div style={{ width: `${pct}%`, height: "100%", background: color, borderRadius: 99, transition: "width 0.4s" }} />
          </div>
          <span style={{ fontSize: 12, color: "#6b7280", minWidth: 36, textAlign: "right" }}>{total > 0 ? `${pct}%` : "—"}</span>
        </div>
      );
    }

    function Home({ stats, onSelect }) {
      const total = Object.values(stats).reduce((a, s) => ({ c: a.c + s.correct, t: a.t + s.total }), { c: 0, t: 0 });
      return (
        <div style={{ minHeight: "100vh", background: "#f9fafb" }}>
          <div style={{ background: "#fff", borderBottom: "1px solid #e5e7eb", padding: "16px 24px", display: "flex", justifyContent: "space-between", alignItems: "center" }}>
            <div>
              <div style={{ fontSize: 11, fontWeight: 700, letterSpacing: "0.12em", color: "#9ca3af", textTransform: "uppercase" }}>FIFA Agent Exam</div>
              <div style={{ fontSize: 20, fontWeight: 800, color: "#111827", marginTop: 2 }}>フラッシュカード学習</div>
            </div>
            {total.t > 0 && (
              <div style={{ background: "#f3f4f6", borderRadius: 10, padding: "8px 16px", textAlign: "center" }}>
                <div style={{ fontSize: 11, color: "#6b7280" }}>総合スコア</div>
                <div style={{ fontSize: 18, fontWeight: 800, color: "#111827" }}>
                  {total.c}/{total.t} <span style={{ fontSize: 12, color: "#6b7280" }}>({Math.round(total.c / total.t * 100)}%)</span>
                </div>
              </div>
            )}
          </div>
          <div style={{ maxWidth: 680, margin: "0 auto", padding: "32px 20px" }}>
            <p style={{ color: "#6b7280", fontSize: 14, marginBottom: 28 }}>セットを選んで学習を始めてください。合格ラインは <strong>75%</strong> 以上です。</p>
            <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
              {TOPICS.map(t => {
                const s = stats[t.id];
                const pct = s.total > 0 ? Math.round(s.correct / s.total * 100) : null;
                const cardCount = CARD_DB[t.id].length;
                return (
                  <button key={t.id} onClick={() => onSelect(t)}
                    style={{ background: "#fff", border: "1px solid #e5e7eb", borderRadius: 14, padding: "18px 20px", cursor: "pointer", textAlign: "left", boxShadow: "0 1px 3px rgba(0,0,0,0.04)" }}
                    onMouseEnter={e => e.currentTarget.style.boxShadow = "0 4px 12px rgba(0,0,0,0.1)"}
                    onMouseLeave={e => e.currentTarget.style.boxShadow = "0 1px 3px rgba(0,0,0,0.04)"}
                  >
                    <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 10 }}>
                      <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
                        <span style={{ fontSize: 24 }}>{t.emoji}</span>
                        <div>
                          <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                            <span style={{ fontSize: 15, fontWeight: 800, color: "#111827" }}>{t.label}</span>
                            <span style={{ fontSize: 11, background: t.light, color: t.color, fontWeight: 600, padding: "2px 8px", borderRadius: 99 }}>{cardCount}問</span>
                          </div>
                          <div style={{ fontSize: 12, color: "#6b7280", marginTop: 2 }}>{t.desc}</div>
                        </div>
                      </div>
                      {pct !== null && (
                        <span style={{ fontSize: 13, fontWeight: 700, color: pct >= 75 ? "#16a34a" : "#dc2626" }}>{pct}%</span>
                      )}
                    </div>
                    <ProgressBar correct={s.correct} total={s.total} color={t.color} />
                    {s.total > 0 && <div style={{ fontSize: 11, color: "#9ca3af", marginTop: 6 }}>{s.total}問回答 · {s.correct}問正解</div>}
                  </button>
                );
              })}
            </div>
          </div>
        </div>
      );
    }

    function CardScreen({ topic, stats, onResult, onHome }) {
      const [deck] = useState(() => shuffle(CARD_DB[topic.id]));
      const [index, setIndex] = useState(0);
      const [flipped, setFlipped] = useState(false);
      const [done, setDone] = useState(false);

      const card = deck[index];
      const s = stats[topic.id];

      const next = (correct) => {
        onResult(correct);
        if (index + 1 >= deck.length) { setDone(true); return; }
        setIndex(i => i + 1);
        setFlipped(false);
      };

      if (done) {
        const pct = Math.round(s.correct / s.total * 100);
        return (
          <div style={{ minHeight: "100vh", background: "#f9fafb", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", padding: 24 }}>
            <div style={{ background: "#fff", border: "1px solid #e5e7eb", borderRadius: 20, padding: "40px 32px", maxWidth: 420, width: "100%", textAlign: "center", boxShadow: "0 4px 24px rgba(0,0,0,0.08)" }}>
              <div style={{ fontSize: 48, marginBottom: 16 }}>{pct >= 75 ? "🏆" : "📚"}</div>
              <div style={{ fontSize: 22, fontWeight: 800, color: "#111827", marginBottom: 8 }}>セット完了！</div>
              <div style={{ fontSize: 36, fontWeight: 800, color: pct >= 75 ? "#16a34a" : "#dc2626", marginBottom: 4 }}>{pct}%</div>
              <div style={{ fontSize: 14, color: "#6b7280", marginBottom: 24 }}>{deck.length}問中 {s.correct} 問正解</div>
              <p style={{ fontSize: 14, color: pct >= 75 ? "#16a34a" : "#dc2626", marginBottom: 24 }}>
                {pct >= 75 ? "合格ライン突破！次のセットに進みましょう。" : "もう一度復習してスコアを上げましょう。"}
              </p>
              <button onClick={onHome} style={{ width: "100%", background: "#f3f4f6", border: "none", borderRadius: 12, padding: "12px", cursor: "pointer", fontWeight: 700, color: "#374151", fontSize: 14 }}>ホームへ</button>
            </div>
          </div>
        );
      }

      return (
        <div style={{ minHeight: "100vh", background: "#f9fafb" }}>
          <div style={{ background: "#fff", borderBottom: "1px solid #e5e7eb", padding: "14px 20px", display: "flex", alignItems: "center", gap: 16 }}>
            <button onClick={onHome} style={{ background: "none", border: "none", cursor: "pointer", color: "#6b7280", fontSize: 20, padding: 0 }}>←</button>
            <div style={{ flex: 1 }}>
              <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
                <span style={{ fontSize: 18 }}>{topic.emoji}</span>
                <span style={{ fontWeight: 800, fontSize: 15, color: "#111827" }}>{topic.label}</span>
                <span style={{ fontSize: 12, color: "#9ca3af" }}>{index + 1} / {deck.length}</span>
              </div>
              <div style={{ height: 4, background: "#e5e7eb", borderRadius: 99, marginTop: 6, overflow: "hidden" }}>
                <div style={{ width: `${(index / deck.length) * 100}%`, height: "100%", background: topic.color, borderRadius: 99, transition: "width 0.3s" }} />
              </div>
            </div>
            <div style={{ display: "flex", gap: 12, fontSize: 13 }}>
              <span style={{ color: "#16a34a", fontWeight: 700 }}>✓ {s.correct}</span>
              <span style={{ color: "#dc2626", fontWeight: 700 }}>✗ {s.total - s.correct}</span>
            </div>
          </div>

          <div style={{ maxWidth: 620, margin: "0 auto", padding: "32px 20px" }}>
            <div
              onClick={() => !flipped && setFlipped(true)}
              style={{ background: flipped ? topic.color : "#fff", border: `2px solid ${flipped ? topic.color : "#e5e7eb"}`, borderRadius: 20, minHeight: 280, padding: "32px 28px", cursor: flipped ? "default" : "pointer", display: "flex", flexDirection: "column", justifyContent: "space-between", boxShadow: "0 4px 24px rgba(0,0,0,0.08)", transition: "background 0.25s, border-color 0.25s" }}
            >
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
                <span style={{ fontSize: 11, fontWeight: 700, letterSpacing: "0.1em", textTransform: "uppercase", color: flipped ? "rgba(255,255,255,0.55)" : "#9ca3af" }}>
                  {flipped ? "ANSWER" : "QUESTION"}
                </span>
                <div style={{ display: "flex", gap: 8 }}>
                  {card.article && <span style={{ fontSize: 11, background: flipped ? "rgba(255,255,255,0.18)" : "#f3f4f6", color: flipped ? "#fff" : "#6b7280", padding: "2px 8px", borderRadius: 99 }}>{card.article}</span>}
                  <DiffBadge level={card.difficulty} />
                </div>
              </div>
              <div style={{ flex: 1, display: "flex", alignItems: "center" }}>
                <p style={{ fontSize: 17, fontWeight: 600, lineHeight: 1.7, color: flipped ? "#fff" : "#111827", margin: 0 }}>
                  {flipped ? card.back : card.front}
                </p>
              </div>
              {flipped && card.explanation && (
                <div style={{ marginTop: 20, paddingTop: 16, borderTop: "1px solid rgba(255,255,255,0.2)", fontSize: 13, color: "rgba(255,255,255,0.8)", lineHeight: 1.7 }}>
                  {card.explanation}
                </div>
              )}
              {!flipped && (
                <div style={{ textAlign: "center", fontSize: 12, color: "#9ca3af", marginTop: 20 }}>タップして答えを見る 👆</div>
              )}
            </div>

            {flipped ? (
              <div style={{ display: "flex", gap: 12, marginTop: 20 }}>
                <button onClick={() => next(false)}
                  style={{ flex: 1, background: "#fff", border: "2px solid #fca5a5", borderRadius: 14, padding: "16px", cursor: "pointer", fontSize: 15, fontWeight: 700, color: "#dc2626" }}
                  onMouseEnter={e => e.currentTarget.style.background = "#fef2f2"}
                  onMouseLeave={e => e.currentTarget.style.background = "#fff"}
                >✗　わからなかった</button>
                <button onClick={() => next(true)}
                  style={{ flex: 1, background: "#fff", border: "2px solid #86efac", borderRadius: 14, padding: "16px", cursor: "pointer", fontSize: 15, fontWeight: 700, color: "#16a34a" }}
                  onMouseEnter={e => e.currentTarget.style.background = "#f0fdf4"}
                  onMouseLeave={e => e.currentTarget.style.background = "#fff"}
                >✓　わかった</button>
              </div>
            ) : (
              <div style={{ display: "flex", gap: 12, marginTop: 20 }}>
                <button onClick={() => setFlipped(true)}
                  style={{ flex: 1, background: topic.color, border: "none", borderRadius: 14, padding: "16px", cursor: "pointer", fontSize: 15, fontWeight: 700, color: "#fff" }}
                >答えを見る</button>
                <button onClick={() => next(false)}
                  style={{ background: "#fff", border: "1px solid #e5e7eb", borderRadius: 14, padding: "16px 20px", cursor: "pointer", fontSize: 13, color: "#6b7280" }}
                >スキップ</button>
              </div>
            )}
          </div>
        </div>
      );
    }

    function App() {
      const [screen, setScreen] = useState("home");
      const [activeTopic, setActiveTopic] = useState(null);
      const [stats, setStats] = useState(() => {
        const s = {};
        TOPICS.forEach(t => (s[t.id] = { correct: 0, total: 0 }));
        return s;
      });

      const handleSelect = (topic) => { setActiveTopic(topic); setScreen("card"); };
      const handleResult = (correct) => {
        setStats(prev => ({
          ...prev,
          [activeTopic.id]: { correct: prev[activeTopic.id].correct + (correct ? 1 : 0), total: prev[activeTopic.id].total + 1 },
        }));
      };

      if (screen === "card" && activeTopic) {
        return <CardScreen topic={activeTopic} stats={stats} onResult={handleResult} onHome={() => setScreen("home")} />;
      }
      return <Home stats={stats} onSelect={handleSelect} />;
    }

    ReactDOM.createRoot(document.getElementById("root")).render(<App />);
  </script>
</body>
</html>
