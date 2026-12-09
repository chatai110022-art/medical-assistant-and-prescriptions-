// Netlify Function: AI clinical decision support (suggestions only, never final).
// Netlify AI Gateway supplies the provider credentials at runtime. Optional:
// ACCESS_CODE (shared code the page asks for).
const SCHEMA = {
  differential: '{"differential":[{"name":"","rank":0,"evidence":[""],"contradictory":"","uncertainty":"","missing":[""],"reference":""}]} - at most 6 items, most likely first, rank 0-100, always include dangerous must-not-miss causes',
  management: '{"management":[{"category":"Immediate considerations | Medication | Monitoring and follow-up | Red flags and referral","text":"","evidence":"","reference":""}]} - at most 8 items, for the final diagnoses given',
  interactions: '{"interactions":[{"level":"critical | warning | info","text":"","ref":""}]} - only real drug-drug, drug-allergy, drug-condition, pregnancy, age or weight issues among the listed medicines; empty array if none'
};
const SYSTEM = "You are a clinical decision-support assistant for a licensed doctor in Pakistan. You only suggest; the doctor decides. Be concise and cautious, state uncertainty, never invent references (name guideline bodies generally, e.g. 'WHO', 'NICE'). Reply with ONLY valid JSON in exactly the schema requested, no markdown.";
export default async (req) => {
  const J = (o, s = 200) => new Response(JSON.stringify(o), { status: s, headers: { "Content-Type": "application/json" } });
  if (req.method !== "POST") return J({ error: "POST only" }, 405);
  const need = process.env.ACCESS_CODE;
  if (need && req.headers.get("x-access-code") !== need) return J({ error: "access code required" }, 401);
  let body; try { body = await req.json(); } catch { return J({ error: "bad request" }, 400); }
  const { kind, payload } = body || {};
  if (!SCHEMA[kind]) return J({ error: "unknown kind" }, 400);
  const text = JSON.stringify(payload || {});
  if (text.length > 20000) return J({ error: "too large" }, 413);
  try {
    const gatewayUrl = process.env.NETLIFY_AI_GATEWAY_URL.replace(/\/$/, "");
    const r = await fetch(`${gatewayUrl}/anthropic/v1/messages`, {
      method: "POST",
      headers: {
        "content-type": "application/json",
        "authorization": `Bearer ${process.env.NETLIFY_AI_GATEWAY_KEY}`,
        "anthropic-version": "2023-06-01"
      },
      body: JSON.stringify({
        model: "claude-sonnet-5-5", max_tokens: 1800, system: SYSTEM,
        messages: [{ role: "user", content: `Task: ${kind}\nReturn JSON: ${SCHEMA[kind]}\n\nDe-identified case data:\n${text}` }]
      })
    });
    if (!r.ok) return J({ error: "AI provider error" }, 502);
    const d = await r.json();
    const t = (d.content || []).map(c => c.text || "").join("");
    const out = JSON.parse(t.slice(t.indexOf("{"), t.lastIndexOf("}") + 1));
    return J(out);
  } catch (e) { return J({ error: "AI failed" }, 502); }
};
export const config = { path: "/api/clinical-support" };
