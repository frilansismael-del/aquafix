import React, { useState, useEffect, useCallback } from "react";

// ---------- Données statiques ----------

const CITIES = ["Rabat", "Casablanca", "Marrakech", "Fès", "Agadir", "Meknès", "Tanger", "Béni Mellal", "Oujda", "Kénitra", "Settat", "Taroudant"];

const SERVICE_TYPES = [
  { id: "plumbing", label: "Plomberie", icon: "🔧" },
  { id: "waterheater", label: "Chauffe-eau", icon: "🔥" },
];

const URGENCY = [
  { id: "urgent", label: "Urgent", color: "#DC2626" },
  { id: "today", label: "Aujourd'hui", color: "#D97706" },
  { id: "week", label: "Cette semaine", color: "#2563EB" },
];

function timeAgo(iso) {
  const diffMin = Math.round((Date.now() - new Date(iso).getTime()) / 60000);
  if (diffMin < 1) return "à l'instant";
  if (diffMin < 60) return `il y a ${diffMin} min`;
  const diffH = Math.round(diffMin / 60);
  if (diffH < 24) return `il y a ${diffH} h`;
  return `il y a ${Math.round(diffH / 24)} j`;
}

function newId() {
  return `${Date.now()}-${Math.random().toString(36).slice(2, 8)}`;
}

// ---------- Composant principal ----------

export default function AquaFixApp() {
  const [role, setRole] = useState(null); // null | 'client' | 'technician'
  const [status, setStatus] = useState("loading");
  const [requests, setRequests] = useState([]);
  const [myIds, setMyIds] = useState([]);
  const [respondingId, setRespondingId] = useState(null);
  const [cityFilter, setCityFilter] = useState("Toutes");
  const [serviceFilter, setServiceFilter] = useState("all");

  const loadAll = useCallback(async () => {
    setStatus("loading");
    try {
      const shared = await window.storage.get("aquafix_requests", true).catch(() => null);
      setRequests(shared ? JSON.parse(shared.value) : []);
      const mine = await window.storage.get("aquafix_my_ids", false).catch(() => null);
      setMyIds(mine ? JSON.parse(mine.value) : []);
      setStatus("ready");
    } catch (e) {
      setStatus("error");
    }
  }, []);

  useEffect(() => {
    loadAll();
  }, [loadAll]);

  const saveRequests = async (list) => {
    setRequests(list);
    try {
      await window.storage.set("aquafix_requests", JSON.stringify(list.slice(0, 200)), true);
    } catch (e) {}
  };

  const saveMyIds = async (ids) => {
    setMyIds(ids);
    try {
      await window.storage.set("aquafix_my_ids", JSON.stringify(ids), false);
    } catch (e) {}
  };

  // ---------- Client ----------
  const [form, setForm] = useState({ name: "", phone: "", city: CITIES[0], neighborhood: "", description: "", urgency: "today", service: "plumbing" });

  const submitRequest = async () => {
    if (!form.name || !form.phone || !form.description) return;
    const req = {
      id: newId(),
      clientName: form.name,
      phone: form.phone,
      city: form.city,
      neighborhood: form.neighborhood,
      description: form.description,
      urgency: form.urgency,
      service: form.service,
      status: "open",
      createdAt: new Date().toISOString(),
      responses: [],
    };
    const list = [req, ...requests];
    await saveRequests(list);
    await saveMyIds([req.id, ...myIds]);
    setForm({ name: "", phone: "", city: CITIES[0], neighborhood: "", description: "", urgency: "today", service: "plumbing" });
  };

  const markDone = async (id) => {
    const list = requests.map((r) => (r.id === id ? { ...r, status: "done" } : r));
    await saveRequests(list);
  };

  // ---------- Technicien ----------
  const [respForm, setRespForm] = useState({ name: "", phone: "", message: "" });

  const submitResponse = async (id) => {
    if (!respForm.name || !respForm.phone) return;
    const list = requests.map((r) =>
      r.id === id ? { ...r, responses: [...r.responses, { name: respForm.name, phone: respForm.phone, message: respForm.message, at: new Date().toISOString() }] } : r
    );
    await saveRequests(list);
    setRespForm({ name: "", phone: "", message: "" });
    setRespondingId(null);
  };

  const myRequests = requests.filter((r) => myIds.includes(r.id));
  const openRequests = requests.filter(
    (r) => r.status === "open" && (cityFilter === "Toutes" || r.city === cityFilter) && (serviceFilter === "all" || r.service === serviceFilter)
  );

  return (
    <div dir="ltr" style={{ fontFamily: "'Inter', sans-serif", background: "#F4F6F8", minHeight: "100vh", color: "#1F2937" }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@700;800;900&family=Inter:wght@400;500;600;700&display=swap');
        .heading { font-family: 'Poppins', sans-serif; }
        input, textarea, select { font-family: 'Inter', sans-serif; }
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        .spinner { animation: spin 1s linear infinite; }
        .btn { transition: transform .12s ease; }
        .btn:active { transform: scale(0.96); }
      `}</style>

      {/* Header */}
      <header style={{ background: "#0F2A43", color: "#F4F6F8", padding: "20px 16px 24px" }}>
        <div style={{ maxWidth: 480, margin: "0 auto" }}>
          <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
            <span style={{ fontSize: 28 }}>🔧</span>
            <h1 className="heading" style={{ fontSize: 24, fontWeight: 900, margin: 0, letterSpacing: -0.5 }}>AquaFix</h1>
          </div>
          <p style={{ margin: "4px 0 0", fontSize: 13, color: "#9FB3C8" }}>Plombiers & techniciens chauffe-eau près de chez vous</p>
        </div>
      </header>

      <main style={{ maxWidth: 480, margin: "0 auto", padding: 16 }}>
        {/* Choix du rôle */}
        {!role && (
          <div style={{ display: "flex", flexDirection: "column", gap: 12, marginTop: 20 }}>
            <button
              className="btn"
              onClick={() => setRole("client")}
              style={{ background: "#fff", border: "2px solid #D97706", borderRadius: 16, padding: "22px 18px", textAlign: "left", cursor: "pointer" }}
            >
              <div style={{ fontSize: 30, marginBottom: 8 }}>🙋</div>
              <div className="heading" style={{ fontSize: 17, fontWeight: 800 }}>Je cherche un service</div>
              <div style={{ fontSize: 12.5, color: "#6B7280", marginTop: 4 }}>Décrivez votre problème, des pros vous répondent</div>
            </button>
            <button
              className="btn"
              onClick={() => setRole("technician")}
              style={{ background: "#fff", border: "2px solid #2563EB", borderRadius: 16, padding: "22px 18px", textAlign: "left", cursor: "pointer" }}
            >
              <div style={{ fontSize: 30, marginBottom: 8 }}>🛠️</div>
              <div className="heading" style={{ fontSize: 17, fontWeight: 800 }}>Je suis plombier / technicien</div>
              <div style={{ fontSize: 12.5, color: "#6B7280", marginTop: 4 }}>Consultez les demandes près de vous et répondez</div>
            </button>
            <p style={{ fontSize: 11, color: "#9CA3AF", textAlign: "center", marginTop: 4 }}>
              Note : les informations que vous saisissez (nom, téléphone) sont visibles par tous les utilisateurs.
            </p>
          </div>
        )}

        {role && (
          <button
            onClick={() => setRole(null)}
            style={{ background: "none", border: "none", color: "#2563EB", fontSize: 13, fontFamily: "'Inter', sans-serif", cursor: "pointer", margin: "12px 0", padding: 0 }}
          >
            ← Changer de profil
          </button>
        )}

        {status === "loading" && role && (
          <div style={{ textAlign: "center", padding: "50px 0" }}>
            <div className="spinner" style={{ fontSize: 28, display: "inline-block" }}>🌀</div>
          </div>
        )}

        {status === "error" && (
          <div style={{ textAlign: "center", padding: "40px 0" }}>
            <p>⚠️ Impossible de charger les données</p>
            <button onClick={loadAll} style={{ padding: "8px 20px", borderRadius: 8, border: "none", background: "#D97706", color: "#fff" }}>Réessayer</button>
          </div>
        )}

        {/* ---------- Vue Client ---------- */}
        {status === "ready" && role === "client" && (
          <>
            <div style={{ background: "#fff", borderRadius: 16, padding: 18, marginBottom: 20, boxShadow: "0 4px 14px rgba(15,42,67,0.08)" }}>
              <h3 className="heading" style={{ fontSize: 16, fontWeight: 800, margin: "0 0 14px" }}>📝 Nouvelle demande</h3>

              <Field label="Type de service">
                <div style={{ display: "flex", gap: 8 }}>
                  {SERVICE_TYPES.map((s) => (
                    <button
                      key={s.id}
                      onClick={() => setForm({ ...form, service: s.id })}
                      style={{
                        flex: 1,
                        padding: "10px 4px",
                        borderRadius: 8,
                        border: form.service === s.id ? "2px solid #0F2A43" : "1px solid #E5E7EB",
                        background: form.service === s.id ? "#0F2A43" : "#fff",
                        color: form.service === s.id ? "#fff" : "#1F2937",
                        fontSize: 13,
                        cursor: "pointer",
                      }}
                    >
                      {s.icon} {s.label}
                    </button>
                  ))}
                </div>
              </Field>

              <Field label="Nom">
                <input value={form.name} onChange={(e) => setForm({ ...form, name: e.target.value })} style={inputStyle} placeholder="Votre nom" />
              </Field>
              <Field label="Téléphone">
                <input value={form.phone} onChange={(e) => setForm({ ...form, phone: e.target.value })} style={inputStyle} placeholder="06xxxxxxxx" />
              </Field>
              <Field label="Ville">
                <select value={form.city} onChange={(e) => setForm({ ...form, city: e.target.value })} style={inputStyle}>
                  {CITIES.map((c) => <option key={c}>{c}</option>)}
                </select>
              </Field>
              <Field label="Quartier (optionnel)">
                <input value={form.neighborhood} onChange={(e) => setForm({ ...form, neighborhood: e.target.value })} style={inputStyle} placeholder="ex: Agdal" />
              </Field>
              <Field label="Description du problème">
                <textarea value={form.description} onChange={(e) => setForm({ ...form, description: e.target.value })} style={{ ...inputStyle, minHeight: 70, resize: "vertical" }} placeholder="Décrivez le problème..." />
              </Field>
              <Field label="Urgence">
                <div style={{ display: "flex", gap: 8 }}>
                  {URGENCY.map((u) => (
                    <button
                      key={u.id}
                      onClick={() => setForm({ ...form, urgency: u.id })}
                      style={{
                        flex: 1,
                        padding: "8px 4px",
                        borderRadius: 8,
                        border: form.urgency === u.id ? `2px solid ${u.color}` : "1px solid #E5E7EB",
                        background: form.urgency === u.id ? u.color : "#fff",
                        color: form.urgency === u.id ? "#fff" : "#1F2937",
                        fontSize: 12.5,
                        cursor: "pointer",
                      }}
                    >
                      {u.label}
                    </button>
                  ))}
                </div>
              </Field>

              <button
                className="btn"
                onClick={submitRequest}
                disabled={!form.name || !form.phone || !form.description}
                style={{
                  width: "100%",
                  marginTop: 8,
                  padding: "12px",
                  borderRadius: 10,
                  border: "none",
                  background: !form.name || !form.phone || !form.description ? "#D1D5DB" : "#D97706",
                  color: "#fff",
                  fontFamily: "'Poppins', sans-serif",
                  fontWeight: 800,
                  fontSize: 14,
                  cursor: "pointer",
                }}
              >
                Envoyer la demande
              </button>
            </div>

            <h3 className="heading" style={{ fontSize: 15, fontWeight: 800, margin: "0 0 10px" }}>📋 Mes demandes ({myRequests.length})</h3>
            {myRequests.length === 0 && <p style={{ fontSize: 13, color: "#9CA3AF" }}>Vous n'avez pas encore envoyé de demande.</p>}
            <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
              {myRequests.map((r) => {
                const urg = URGENCY.find((u) => u.id === r.urgency);
                const svc = SERVICE_TYPES.find((s) => s.id === r.service);
                return (
                  <div key={r.id} style={{ background: "#fff", borderRadius: 12, padding: 14, boxShadow: "0 2px 8px rgba(15,42,67,0.06)" }}>
                    <div style={{ display: "flex", justifyContent: "space-between", alignItems: "start" }}>
                      <div style={{ display: "flex", gap: 6 }}>
                        <span style={{ fontSize: 11, padding: "2px 8px", borderRadius: 999, background: urg.color, color: "#fff" }}>{urg.label}</span>
                        <span style={{ fontSize: 11, padding: "2px 8px", borderRadius: 999, background: "#EEF2F6", color: "#0F2A43" }}>{svc.icon} {svc.label}</span>
                      </div>
                      <span style={{ fontSize: 11, color: "#9CA3AF" }}>{timeAgo(r.createdAt)}</span>
                    </div>
                    <p style={{ fontSize: 13.5, margin: "8px 0 4px" }}>{r.description}</p>
                    <p style={{ fontSize: 11.5, color: "#9CA3AF", margin: 0 }}>{r.city} {r.neighborhood && `- ${r.neighborhood}`}</p>

                    <div style={{ marginTop: 10, borderTop: "1px solid #EEF2F6", paddingTop: 8 }}>
                      <span style={{ fontSize: 12, fontWeight: 700 }}>
                        {r.responses.length > 0 ? `💬 ${r.responses.length} technicien(s) ont répondu` : "⏳ Aucune réponse pour l'instant"}
                      </span>
                      {r.responses.map((resp, i) => (
                        <div key={i} style={{ fontSize: 12.5, marginTop: 6, background: "#F4F6F8", borderRadius: 8, padding: "6px 10px" }}>
                          <b>{resp.name}</b> — {resp.phone}
                          {resp.message && <div style={{ color: "#6B7280", marginTop: 2 }}>{resp.message}</div>}
                        </div>
                      ))}
                    </div>

                    {r.status === "open" ? (
                      <button onClick={() => markDone(r.id)} style={{ marginTop: 10, fontSize: 12, padding: "6px 12px", borderRadius: 8, border: "1px solid #16A34A", background: "transparent", color: "#16A34A", cursor: "pointer" }}>
                        ✅ Problème résolu
                      </button>
                    ) : (
                      <span style={{ fontSize: 12, color: "#16A34A", fontWeight: 700 }}>✅ Terminé</span>
                    )}
                  </div>
                );
              })}
            </div>
          </>
        )}

        {/* ---------- Vue Technicien ---------- */}
        {status === "ready" && role === "technician" && (
          <>
            <div style={{ display: "flex", gap: 8, marginBottom: 14 }}>
              <select value={cityFilter} onChange={(e) => setCityFilter(e.target.value)} style={{ ...inputStyle, flex: 1 }}>
                <option value="Toutes">📍 Toutes les villes</option>
                {CITIES.map((c) => <option key={c}>{c}</option>)}
              </select>
              <select value={serviceFilter} onChange={(e) => setServiceFilter(e.target.value)} style={{ ...inputStyle, flex: 1 }}>
                <option value="all">Tous services</option>
                {SERVICE_TYPES.map((s) => <option key={s.id} value={s.id}>{s.icon} {s.label}</option>)}
              </select>
            </div>

            <h3 className="heading" style={{ fontSize: 15, fontWeight: 800, margin: "0 0 10px" }}>🔔 Demandes ouvertes ({openRequests.length})</h3>
            {openRequests.length === 0 && <p style={{ fontSize: 13, color: "#9CA3AF" }}>Aucune demande dans cette zone pour le moment.</p>}

            <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
              {openRequests.map((r) => {
                const urg = URGENCY.find((u) => u.id === r.urgency);
                const svc = SERVICE_TYPES.find((s) => s.id === r.service);
                return (
                  <div key={r.id} style={{ background: "#fff", borderRadius: 12, padding: 14, boxShadow: "0 2px 8px rgba(15,42,67,0.06)" }}>
                    <div style={{ display: "flex", justifyContent: "space-between" }}>
                      <div style={{ display: "flex", gap: 6 }}>
                        <span style={{ fontSize: 11, padding: "2px 8px", borderRadius: 999, background: urg.color, color: "#fff" }}>{urg.label}</span>
                        <span style={{ fontSize: 11, padding: "2px 8px", borderRadius: 999, background: "#EEF2F6", color: "#0F2A43" }}>{svc.icon} {svc.label}</span>
                      </div>
                      <span style={{ fontSize: 11, color: "#9CA3AF" }}>{timeAgo(r.createdAt)}</span>
                    </div>
                    <p style={{ fontSize: 13.5, margin: "8px 0 4px" }}>{r.description}</p>
                    <p style={{ fontSize: 11.5, color: "#9CA3AF", margin: 0 }}>📍 {r.city} {r.neighborhood && `- ${r.neighborhood}`} · {r.responses.length} réponse(s)</p>

                    {respondingId === r.id ? (
                      <div style={{ marginTop: 10, borderTop: "1px solid #EEF2F6", paddingTop: 10 }}>
                        <input value={respForm.name} onChange={(e) => setRespForm({ ...respForm, name: e.target.value })} style={{ ...inputStyle, marginBottom: 6 }} placeholder="Votre nom" />
                        <input value={respForm.phone} onChange={(e) => setRespForm({ ...respForm, phone: e.target.value })} style={{ ...inputStyle, marginBottom: 6 }} placeholder="Votre téléphone" />
                        <input value={respForm.message} onChange={(e) => setRespForm({ ...respForm, message: e.target.value })} style={{ ...inputStyle, marginBottom: 8 }} placeholder="Message court (optionnel)" />
                        <div style={{ display: "flex", gap: 8 }}>
                          <button
                            onClick={() => submitResponse(r.id)}
                            disabled={!respForm.name || !respForm.phone}
                            style={{ flex: 1, padding: "9px", borderRadius: 8, border: "none", background: !respForm.name || !respForm.phone ? "#D1D5DB" : "#2563EB", color: "#fff", fontWeight: 700, fontSize: 13, cursor: "pointer" }}
                          >
                            Envoyer
                          </button>
                          <button onClick={() => setRespondingId(null)} style={{ padding: "9px 14px", borderRadius: 8, border: "1px solid #E5E7EB", background: "#fff", fontSize: 13, cursor: "pointer" }}>
                            Annuler
                          </button>
                        </div>
                      </div>
                    ) : (
                      <button
                        className="btn"
                        onClick={() => setRespondingId(r.id)}
                        style={{ marginTop: 10, width: "100%", padding: "9px", borderRadius: 8, border: "none", background: "#2563EB", color: "#fff", fontWeight: 700, fontSize: 13, cursor: "pointer" }}
                      >
                        ✋ Proposer mes services
                      </button>
                    )}
                  </div>
                );
              })}
            </div>
          </>
        )}
      </main>
    </div>
  );
}

function Field({ label, children }) {
  return (
    <div style={{ marginBottom: 10 }}>
      <label style={{ fontSize: 12.5, color: "#6B7280", display: "block", marginBottom: 4 }}>{label}</label>
      {children}
    </div>
  );
}

const inputStyle = {
  width: "100%",
  padding: "10px 12px",
  borderRadius: 8,
  border: "1px solid #E5E7EB",
  fontSize: 14,
  color: "#1F2937",
  boxSizing: "border-box",
  background: "#fff",
};
