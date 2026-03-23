# Gesteme-store
import { useState, useMemo, useRef, useEffect } from "react";

const BOOKS = [
  { id: 1, title: "Le Petit Prince", author: "Antoine de Saint-Exupéry", price: 9.99, category: "Classique", rating: 4.9, reviews: 2341, cover: "https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=300&h=400&fit=crop", description: "Un conte poétique et philosophique sur l'amitié et la vie.", stock: 12 },
  { id: 2, title: "L'Étranger", author: "Albert Camus", price: 8.50, category: "Littérature", rating: 4.7, reviews: 1892, cover: "https://images.unsplash.com/photo-1512820790803-83ca734da794?w=300&h=400&fit=crop", description: "Un chef-d'œuvre de l'existentialisme français.", stock: 8 },
  { id: 3, title: "Les Misérables", author: "Victor Hugo", price: 14.99, category: "Classique", rating: 4.8, reviews: 3104, cover: "https://images.unsplash.com/photo-1589998059171-988d887df646?w=300&h=400&fit=crop", description: "L'épopée des miséreux dans la France du XIXe siècle.", stock: 5 },
  { id: 4, title: "Dune", author: "Frank Herbert", price: 12.99, category: "Science-Fiction", rating: 4.8, reviews: 4521, cover: "https://images.unsplash.com/photo-1495640388908-05fa85288e61?w=300&h=400&fit=crop", description: "La saga épique d'un empire galactique et d'une planète désertique.", stock: 20 },
  { id: 5, title: "Harry Potter", author: "J.K. Rowling", price: 11.99, category: "Fantasy", rating: 4.9, reviews: 8932, cover: "https://images.unsplash.com/photo-1507842217343-583bb7270b66?w=300&h=400&fit=crop", description: "Le monde magique de Poudlard et ses sorciers.", stock: 15 },
  { id: 6, title: "1984", author: "George Orwell", price: 9.50, category: "Science-Fiction", rating: 4.8, reviews: 5621, cover: "https://images.unsplash.com/photo-1519682337058-a94d519337bc?w=300&h=400&fit=crop", description: "Une dystopie glaçante sur la surveillance et le totalitarisme.", stock: 10 },
  { id: 7, title: "Madame Bovary", author: "Gustave Flaubert", price: 8.99, category: "Classique", rating: 4.5, reviews: 1243, cover: "https://images.unsplash.com/photo-1476275466078-4007374efbbe?w=300&h=400&fit=crop", description: "Le destin tragique d'Emma Bovary, provinciale rêvant de grandeur.", stock: 7 },
  { id: 8, title: "Le Seigneur des Anneaux", author: "J.R.R. Tolkien", price: 18.99, category: "Fantasy", rating: 4.9, reviews: 7210, cover: "https://images.unsplash.com/photo-1629992101753-56d196c8aabb?w=300&h=400&fit=crop", description: "L'épopée fantastique ultime de la Terre du Milieu.", stock: 9 },
];

const CATEGORIES = ["Tous", "Classique", "Littérature", "Science-Fiction", "Fantasy"];

const MOCK_CLIENTS = [
  { id: "c1", name: "Sophie Martin", avatar: "SM", lastSeen: "En ligne", unread: 2 },
  { id: "c2", name: "Lucas Bernard", avatar: "LB", lastSeen: "Il y a 5 min", unread: 0 },
  { id: "c3", name: "Amina Traoré", avatar: "AT", lastSeen: "Il y a 1h", unread: 1 },
  { id: "c4", name: "Julien Petit", avatar: "JP", lastSeen: "Hier", unread: 0 },
];

const INITIAL_MESSAGES = {
  c1: [
    { id: 1, from: "client", text: "Bonjour ! Est-ce que le livre 'Dune' est disponible en version reliée ?", time: "10:22" },
    { id: 2, from: "client", text: "J'aimerais aussi savoir si vous faites des réductions pour les commandes groupées.", time: "10:23" },
  ],
  c2: [
    { id: 1, from: "owner", text: "Bonjour Lucas, votre commande a bien été expédiée ce matin !", time: "09:00" },
    { id: 2, from: "client", text: "Super merci ! Quel est le délai de livraison estimé ?", time: "09:05" },
    { id: 3, from: "owner", text: "Comptez 2 à 3 jours ouvrés. Vous recevrez un email de suivi.", time: "09:07" },
  ],
  c3: [
    { id: 1, from: "client", text: "Bonsoir, je n'arrive pas à finaliser mon paiement sur le site, pouvez-vous m'aider ?", time: "18:45" },
  ],
  c4: [
    { id: 1, from: "client", text: "Bonjour, avez-vous 'Le Seigneur des Anneaux' en stock ?", time: "Hier" },
    { id: 2, from: "owner", text: "Oui, nous en avons 9 exemplaires disponibles !", time: "Hier" },
    { id: 3, from: "client", text: "Parfait, je vais commander. Merci !", time: "Hier" },
  ],
};

const StarRating = ({ rating }) => (
  <div style={{ display: "flex", alignItems: "center", gap: 2 }}>
    {[1,2,3,4,5].map(s => (
      <svg key={s} width="14" height="14" viewBox="0 0 24 24" fill={s <= Math.round(rating) ? "#F59E0B" : "none"} stroke="#F59E0B" strokeWidth="2">
        <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
      </svg>
    ))}
    <span style={{ fontSize: 12, color: "#9CA3AF", marginLeft: 4 }}>{rating}</span>
  </div>
);

const Toast = ({ message, onClose }) => (
  <div style={{ position: "fixed", bottom: 90, right: 32, background: "#1a1a2e", color: "#fff", padding: "14px 24px", borderRadius: 12, boxShadow: "0 8px 32px rgba(0,0,0,0.4)", display: "flex", alignItems: "center", gap: 12, zIndex: 9999, animation: "slideIn 0.3s ease", border: "1px solid rgba(212,175,55,0.3)" }}>
    <span style={{ fontSize: 18 }}>✅</span>
    <span style={{ fontFamily: "'Lora', serif", fontSize: 14 }}>{message}</span>
    <button onClick={onClose} style={{ background: "none", border: "none", color: "#9CA3AF", cursor: "pointer", marginLeft: 8 }}>✕</button>
  </div>
);

// ── CLIENT CHAT WIDGET ──────────────────────────────────────────────────────
const ClientChat = ({ onClose }) => {
  const [step, setStep] = useState("name");
  const [clientName, setClientName] = useState("");
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState("");
  const endRef = useRef(null);

  useEffect(() => { endRef.current?.scrollIntoView({ behavior: "smooth" }); }, [messages]);

  const now = () => new Date().toLocaleTimeString("fr-FR", { hour: "2-digit", minute: "2-digit" });

  const send = () => {
    if (!input.trim()) return;
    const msg = { id: Date.now(), from: "client", text: input.trim(), time: now() };
    setMessages(prev => [...prev, msg]);
    setInput("");
    setTimeout(() => {
      setMessages(prev => [...prev, { id: Date.now() + 1, from: "owner", text: "Merci pour votre message ! L'équipe Gesteme Store vous répondra très prochainement. 📚", time: now() }]);
    }, 1200);
  };

  return (
    <div style={{ position: "fixed", bottom: 100, right: 28, width: 350, background: "#1a1a2e", borderRadius: 20, border: "1px solid rgba(212,175,55,0.35)", boxShadow: "0 20px 60px rgba(0,0,0,0.6)", zIndex: 400, overflow: "hidden", display: "flex", flexDirection: "column", maxHeight: 500 }}>
      {/* Header */}
      <div style={{ background: "linear-gradient(135deg, #D4AF37, #B8960C)", padding: "16px 20px", display: "flex", alignItems: "center", gap: 12 }}>
        <div style={{ width: 38, height: 38, borderRadius: "50%", background: "rgba(0,0,0,0.15)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 20 }}>📚</div>
        <div>
          <p style={{ fontFamily: "'Cinzel', serif", fontWeight: 800, fontSize: 14, color: "#0f0f1a" }}>Gesteme Store</p>
          <p style={{ fontSize: 11, color: "rgba(0,0,0,0.55)" }}>Support client • En ligne</p>
        </div>
        <button onClick={onClose} style={{ marginLeft: "auto", background: "none", border: "none", fontSize: 20, cursor: "pointer", color: "rgba(0,0,0,0.45)" }}>✕</button>
      </div>

      {step === "name" ? (
        <div style={{ padding: 24 }}>
          <p style={{ color: "#e8e0d0", fontSize: 14, lineHeight: 1.7, marginBottom: 20 }}>👋 Bienvenue ! Comment vous appelez-vous ?</p>
          <input value={clientName} onChange={e => setClientName(e.target.value)} onKeyDown={e => e.key === "Enter" && clientName.trim() && setStep("chat")}
            placeholder="Votre prénom..."
            style={{ width: "100%", background: "rgba(255,255,255,0.07)", border: "1px solid rgba(212,175,55,0.3)", borderRadius: 10, padding: "11px 16px", color: "#e8e0d0", fontSize: 14, fontFamily: "'Lora', serif", marginBottom: 12 }} />
          <button onClick={() => clientName.trim() && setStep("chat")}
            style={{ width: "100%", background: "linear-gradient(135deg, #D4AF37, #B8960C)", border: "none", borderRadius: 10, padding: "12px", color: "#0f0f1a", fontFamily: "'Cinzel', serif", fontWeight: 700, fontSize: 13, cursor: "pointer" }}>
            Commencer →
          </button>
        </div>
      ) : (
        <>
          <div style={{ flex: 1, overflowY: "auto", padding: "16px 14px 8px" }}>
            <div style={{ textAlign: "center", marginBottom: 16 }}>
              <span style={{ background: "rgba(212,175,55,0.1)", border: "1px solid rgba(212,175,55,0.2)", borderRadius: 20, padding: "4px 14px", fontSize: 12, color: "#D4AF37" }}>Bonjour {clientName} ! 👋 Comment pouvons-nous vous aider ?</span>
            </div>
            {messages.map(msg => (
              <div key={msg.id} style={{ display: "flex", justifyContent: msg.from === "client" ? "flex-end" : "flex-start", marginBottom: 10, alignItems: "flex-end", gap: 8 }}>
                {msg.from === "owner" && <div style={{ width: 28, height: 28, borderRadius: "50%", background: "linear-gradient(135deg, #D4AF37, #B8960C)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 11, fontFamily: "'Cinzel', serif", fontWeight: 700, color: "#0f0f1a", flexShrink: 0 }}>G</div>}
                <div style={{ maxWidth: "76%", padding: "10px 14px", borderRadius: msg.from === "client" ? "16px 16px 4px 16px" : "16px 16px 16px 4px", background: msg.from === "client" ? "linear-gradient(135deg, #D4AF37, #B8960C)" : "rgba(255,255,255,0.08)", color: msg.from === "client" ? "#0f0f1a" : "#e8e0d0", fontSize: 13, lineHeight: 1.5 }}>
                  <p>{msg.text}</p>
                  <p style={{ fontSize: 10, opacity: 0.55, marginTop: 3, textAlign: "right" }}>{msg.time}</p>
                </div>
              </div>
            ))}
            <div ref={endRef} />
          </div>
          <div style={{ padding: "10px 14px", borderTop: "1px solid rgba(212,175,55,0.12)", display: "flex", gap: 8 }}>
            <input value={input} onChange={e => setInput(e.target.value)} onKeyDown={e => e.key === "Enter" && send()}
              placeholder="Votre message..."
              style={{ flex: 1, background: "rgba(255,255,255,0.06)", border: "1px solid rgba(212,175,55,0.2)", borderRadius: 20, padding: "9px 16px", color: "#e8e0d0", fontSize: 13, fontFamily: "'Lora', serif" }} />
            <button onClick={send} style={{ width: 38, height: 38, borderRadius: "50%", background: "linear-gradient(135deg, #D4AF37, #B8960C)", border: "none", cursor: "pointer", fontSize: 15, display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>➤</button>
          </div>
        </>
      )}
    </div>
  );
};

// ── OWNER MESSAGING PANEL ───────────────────────────────────────────────────
const OwnerPanel = ({ onClose }) => {
  const [selected, setSelected] = useState(MOCK_CLIENTS[0]);
  const [messages, setMessages] = useState(INITIAL_MESSAGES);
  const [clients, setClients] = useState(MOCK_CLIENTS);
  const [input, setInput] = useState("");
  const endRef = useRef(null);

  useEffect(() => { endRef.current?.scrollIntoView({ behavior: "smooth" }); }, [messages, selected]);

  const now = () => new Date().toLocaleTimeString("fr-FR", { hour: "2-digit", minute: "2-digit" });

  const send = () => {
    if (!input.trim() || !selected) return;
    setMessages(prev => ({ ...prev, [selected.id]: [...(prev[selected.id] || []), { id: Date.now(), from: "owner", text: input.trim(), time: now() }] }));
    setInput("");
  };

  const selectClient = (c) => {
    setSelected(c);
    setClients(prev => prev.map(cl => cl.id === c.id ? { ...cl, unread: 0 } : cl));
  };

  const totalUnread = clients.reduce((s, c) => s + c.unread, 0);

  return (
    <>
      <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.72)", zIndex: 200, backdropFilter: "blur(5px)" }} onClick={onClose} />
      <div style={{ position: "fixed", inset: "4%", background: "#0f0f1a", borderRadius: 22, zIndex: 300, border: "1px solid rgba(212,175,55,0.3)", boxShadow: "0 30px 80px rgba(0,0,0,0.7)", display: "flex", overflow: "hidden", maxWidth: 860, maxHeight: 640, margin: "auto" }}>

        {/* SIDEBAR */}
        <div style={{ width: 255, background: "#1a1a2e", borderRight: "1px solid rgba(212,175,55,0.12)", display: "flex", flexDirection: "column", flexShrink: 0 }}>
          <div style={{ padding: "20px 18px 14px", borderBottom: "1px solid rgba(212,175,55,0.12)" }}>
            <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 4 }}>
              <span style={{ fontFamily: "'Cinzel', serif", fontSize: 14, color: "#D4AF37", fontWeight: 700 }}>💬 Messagerie Pro</span>
              {totalUnread > 0 && <span style={{ background: "#ef4444", color: "#fff", borderRadius: 20, padding: "2px 8px", fontSize: 11, fontWeight: 700 }}>{totalUnread}</span>}
            </div>
            <p style={{ fontSize: 11, color: "#6B7280" }}>Gesteme Store — Propriétaire</p>
          </div>
          <div style={{ flex: 1, overflowY: "auto" }}>
            {clients.map(c => (
              <div key={c.id} onClick={() => selectClient(c)} style={{ padding: "13px 16px", cursor: "pointer", display: "flex", alignItems: "center", gap: 11, borderBottom: "1px solid rgba(255,255,255,0.035)", background: selected?.id === c.id ? "rgba(212,175,55,0.07)" : "transparent", borderLeft: selected?.id === c.id ? "3px solid #D4AF37" : "3px solid transparent", transition: "all 0.15s" }}>
                <div style={{ width: 38, height: 38, borderRadius: "50%", background: "linear-gradient(135deg, #D4AF37, #B8960C)", display: "flex", alignItems: "center", justifyContent: "center", fontFamily: "'Cinzel', serif", fontSize: 12, fontWeight: 700, color: "#0f0f1a", flexShrink: 0 }}>{c.avatar}</div>
                <div style={{ flex: 1, minWidth: 0 }}>
                  <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
                    <p style={{ fontSize: 13, fontWeight: 700, color: "#e8e0d0", overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{c.name}</p>
                    {c.unread > 0 && <span style={{ background: "#ef4444", color: "#fff", borderRadius: "50%", width: 18, height: 18, fontSize: 10, display: "flex", alignItems: "center", justifyContent: "center", fontWeight: 700, flexShrink: 0 }}>{c.unread}</span>}
                  </div>
                  <p style={{ fontSize: 11, color: c.lastSeen === "En ligne" ? "#34D399" : "#6B7280" }}>{c.lastSeen}</p>
                </div>
              </div>
            ))}
          </div>
        </div>

        {/* CHAT */}
        <div style={{ flex: 1, display: "flex", flexDirection: "column", minWidth: 0 }}>
          {selected && (
            <>
              <div style={{ padding: "15px 22px", borderBottom: "1px solid rgba(212,175,55,0.12)", display: "flex", alignItems: "center", gap: 13, background: "rgba(255,255,255,0.015)" }}>
                <div style={{ width: 40, height: 40, borderRadius: "50%", background: "linear-gradient(135deg, #D4AF37, #B8960C)", display: "flex", alignItems: "center", justifyContent: "center", fontFamily: "'Cinzel', serif", fontWeight: 700, color: "#0f0f1a", fontSize: 13 }}>{selected.avatar}</div>
                <div>
                  <p style={{ fontSize: 15, fontWeight: 700, color: "#e8e0d0" }}>{selected.name}</p>
                  <p style={{ fontSize: 12, color: selected.lastSeen === "En ligne" ? "#34D399" : "#6B7280" }}>{selected.lastSeen}</p>
                </div>
                <button onClick={onClose} style={{ marginLeft: "auto", background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 8, padding: "7px 16px", color: "#9CA3AF", cursor: "pointer", fontSize: 13, fontFamily: "'Lora', serif" }}>✕ Fermer</button>
              </div>

              <div style={{ flex: 1, overflowY: "auto", padding: "22px 22px 12px" }}>
                {(messages[selected.id] || []).map(msg => (
                  <div key={msg.id} style={{ display: "flex", justifyContent: msg.from === "owner" ? "flex-end" : "flex-start", marginBottom: 14, alignItems: "flex-end", gap: 10 }}>
                    {msg.from === "client" && <div style={{ width: 30, height: 30, borderRadius: "50%", background: "rgba(255,255,255,0.08)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 11, fontFamily: "'Cinzel', serif", color: "#D4AF37", flexShrink: 0 }}>{selected.avatar}</div>}
                    <div style={{ maxWidth: "65%" }}>
                      <div style={{ padding: "12px 16px", borderRadius: msg.from === "owner" ? "16px 16px 4px 16px" : "16px 16px 16px 4px", background: msg.from === "owner" ? "linear-gradient(135deg, #D4AF37, #B8960C)" : "rgba(255,255,255,0.07)", color: msg.from === "owner" ? "#0f0f1a" : "#e8e0d0", fontSize: 14, lineHeight: 1.6, border: msg.from === "client" ? "1px solid rgba(212,175,55,0.1)" : "none" }}>
                        {msg.text}
                      </div>
                      <p style={{ fontSize: 11, color: "#4B5563", marginTop: 4, textAlign: msg.from === "owner" ? "right" : "left" }}>{msg.time}</p>
                    </div>
                    {msg.from === "owner" && <div style={{ width: 30, height: 30, borderRadius: "50%", background: "linear-gradient(135deg, #D4AF37, #B8960C)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 11, fontFamily: "'Cinzel', serif", fontWeight: 700, color: "#0f0f1a", flexShrink: 0 }}>G</div>}
                  </div>
                ))}
                <div ref={endRef} />
              </div>

              <div style={{ padding: "14px 22px", borderTop: "1px solid rgba(212,175,55,0.12)", display: "flex", gap: 10 }}>
                <input value={input} onChange={e => setInput(e.target.value)} onKeyDown={e => e.key === "Enter" && send()}
                  placeholder={`Répondre à ${selected.name}...`}
                  style={{ flex: 1, background: "rgba(255,255,255,0.05)", border: "1px solid rgba(212,175,55,0.2)", borderRadius: 12, padding: "12px 18px", color: "#e8e0d0", fontSize: 14, fontFamily: "'Lora', serif" }} />
                <button onClick={send} style={{ padding: "12px 22px", background: "linear-gradient(135deg, #D4AF37, #B8960C)", border: "none", borderRadius: 12, cursor: "pointer", fontFamily: "'Cinzel', serif", fontWeight: 700, color: "#0f0f1a", fontSize: 13, whiteSpace: "nowrap" }}>Envoyer ➤</button>
              </div>
            </>
          )}
        </div>
      </div>
    </>
  );
};

// ── MAIN ─────────────────────────────────────────────────────────────────────
export default function BookStore() {
  const [cart, setCart] = useState([]);
  const [search, setSearch] = useState("");
  const [category, setCategory] = useState("Tous");
  const [cartOpen, setCartOpen] = useState(false);
  const [detailBook, setDetailBook] = useState(null);
  const [toast, setToast] = useState(null);
  const [sort, setSort] = useState("default");
  const [clientChatOpen, setClientChatOpen] = useState(false);
  const [ownerPanelOpen, setOwnerPanelOpen] = useState(false);
  const [ownerLoginOpen, setOwnerLoginOpen] = useState(false);
  const [ownerMode, setOwnerMode] = useState(false);
  const [passInput, setPassInput] = useState("");
  const OWNER_PASS = "gesteme2026";

  const showToast = (msg) => { setToast(msg); setTimeout(() => setToast(null), 3000); };
  const addToCart = (book) => {
    setCart(prev => { const e = prev.find(i => i.id === book.id); if (e) return prev.map(i => i.id === book.id ? { ...i, qty: i.qty + 1 } : i); return [...prev, { ...book, qty: 1 }]; });
    showToast(`"${book.title}" ajouté au panier !`);
  };
  const removeFromCart = (id) => setCart(prev => prev.filter(i => i.id !== id));
  const updateQty = (id, qty) => { if (qty < 1) return removeFromCart(id); setCart(prev => prev.map(i => i.id === id ? { ...i, qty } : i)); };
  const totalItems = cart.reduce((s, i) => s + i.qty, 0);
  const totalPrice = cart.reduce((s, i) => s + i.price * i.qty, 0);

  const filtered = useMemo(() => {
    let list = BOOKS.filter(b => (category === "Tous" || b.category === category) && (b.title.toLowerCase().includes(search.toLowerCase()) || b.author.toLowerCase().includes(search.toLowerCase())));
    if (sort === "price-asc") list = [...list].sort((a,b) => a.price - b.price);
    if (sort === "price-desc") list = [...list].sort((a,b) => b.price - a.price);
    if (sort === "rating") list = [...list].sort((a,b) => b.rating - a.rating);
    return list;
  }, [search, category, sort]);

  const handleOwnerLogin = () => {
    if (passInput === OWNER_PASS) { setOwnerMode(true); setOwnerLoginOpen(false); setOwnerPanelOpen(true); setPassInput(""); }
    else { showToast("❌ Mot de passe incorrect"); }
  };

  return (
    <div style={{ minHeight: "100vh", background: "#0f0f1a", fontFamily: "'Lora', serif", color: "#e8e0d0" }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;0,700;1,400&family=Cinzel:wght@600;800&display=swap');
        * { box-sizing: border-box; margin: 0; padding: 0; }
        ::-webkit-scrollbar { width: 5px; } ::-webkit-scrollbar-track { background: #1a1a2e; } ::-webkit-scrollbar-thumb { background: #D4AF37; border-radius: 3px; }
        @keyframes slideIn { from { transform: translateX(100px); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
        @keyframes fadeUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes fabPulse { 0%,100% { box-shadow: 0 6px 28px rgba(212,175,55,0.45); } 50% { box-shadow: 0 6px 40px rgba(212,175,55,0.75); } }
        .book-card { transition: transform 0.3s ease, box-shadow 0.3s ease; animation: fadeUp 0.45s ease; }
        .book-card:hover { transform: translateY(-8px); box-shadow: 0 20px 50px rgba(212,175,55,0.15) !important; }
        .btn-primary { background: linear-gradient(135deg, #D4AF37, #B8960C); color: #0f0f1a; border: none; cursor: pointer; font-family: 'Cinzel', serif; font-weight: 700; transition: all 0.2s; }
        .btn-primary:hover { transform: scale(1.04); box-shadow: 0 4px 20px rgba(212,175,55,0.4); }
        .category-btn { transition: all 0.2s; cursor: pointer; border: 1px solid rgba(212,175,55,0.3); font-family: 'Lora', serif; }
        .category-btn:hover { border-color: #D4AF37; color: #D4AF37; }
        .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.7); z-index: 100; backdrop-filter: blur(4px); }
        input:focus, select:focus { outline: none; border-color: #D4AF37 !important; }
        .fab { animation: fabPulse 2.5s infinite; transition: transform 0.2s; }
        .fab:hover { animation: none; transform: scale(1.12) !important; }
      `}</style>

      {/* HEADER */}
      <header style={{ background: "rgba(15,15,26,0.96)", backdropFilter: "blur(10px)", borderBottom: "1px solid rgba(212,175,55,0.2)", padding: "0 40px", position: "sticky", top: 0, zIndex: 50 }}>
        <div style={{ maxWidth: 1200, margin: "0 auto", display: "flex", alignItems: "center", justifyContent: "space-between", height: 72 }}>
          <div>
            <h1 style={{ fontFamily: "'Cinzel', serif", fontSize: 22, fontWeight: 800, color: "#D4AF37", letterSpacing: 2 }}>📚 GESTEME STORE</h1>
            <p style={{ fontSize: 10, color: "#9CA3AF", letterSpacing: 4, textTransform: "uppercase", marginTop: -1 }}>Votre univers littéraire</p>
          </div>
          <div style={{ display: "flex", gap: 10, alignItems: "center" }}>
            <button onClick={() => setOwnerLoginOpen(true)}
              style={{ background: ownerMode ? "rgba(212,175,55,0.12)" : "rgba(255,255,255,0.04)", border: `1px solid ${ownerMode ? "rgba(212,175,55,0.5)" : "rgba(255,255,255,0.1)"}`, borderRadius: 8, padding: "8px 16px", color: ownerMode ? "#D4AF37" : "#9CA3AF", cursor: "pointer", fontSize: 12, fontFamily: "'Lora', serif", transition: "all 0.2s" }}>
              {ownerMode ? "🔓 Espace Pro" : "🔐 Propriétaire"}
            </button>
            <button onClick={() => setCartOpen(true)} className="btn-primary" style={{ padding: "10px 22px", borderRadius: 8, fontSize: 14, display: "flex", alignItems: "center", gap: 8, position: "relative" }}>
              🛒 Panier
              {totalItems > 0 && <span style={{ background: "#ef4444", color: "#fff", borderRadius: "50%", width: 20, height: 20, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 11, fontWeight: 700, position: "absolute", top: -8, right: -8 }}>{totalItems}</span>}
            </button>
          </div>
        </div>
      </header>

      {/* HERO */}
      <div style={{ background: "linear-gradient(135deg, #1a1a2e 0%, #16213e 55%, #0f3460 100%)", padding: "64px 40px", textAlign: "center", position: "relative", overflow: "hidden" }}>
        <div style={{ position: "absolute", inset: 0, backgroundImage: "radial-gradient(circle at 20% 50%, rgba(212,175,55,0.08) 0%, transparent 50%), radial-gradient(circle at 80% 50%, rgba(15,52,96,0.3) 0%, transparent 50%)" }} />
        <div style={{ position: "relative", maxWidth: 680, margin: "0 auto" }}>
          <p style={{ fontStyle: "italic", color: "#D4AF37", fontSize: 13, letterSpacing: 3, textTransform: "uppercase", marginBottom: 14 }}>— Bienvenue chez —</p>
          <h2 style={{ fontFamily: "'Cinzel', serif", fontSize: 44, fontWeight: 800, color: "#e8e0d0", lineHeight: 1.1, marginBottom: 14 }}>Gesteme Store</h2>
          <p style={{ color: "#9CA3AF", fontSize: 15, marginBottom: 38 }}>Explorez notre sélection soigneusement choisie pour les passionnés de lecture</p>
          <div style={{ display: "flex", gap: 10, maxWidth: 480, margin: "0 auto" }}>
            <input value={search} onChange={e => setSearch(e.target.value)} placeholder="Rechercher un titre, un auteur..."
              style={{ flex: 1, background: "rgba(255,255,255,0.07)", border: "1px solid rgba(212,175,55,0.3)", borderRadius: 10, padding: "13px 18px", color: "#e8e0d0", fontSize: 14, fontFamily: "'Lora', serif" }} />
            <button className="btn-primary" style={{ padding: "13px 18px", borderRadius: 10, fontSize: 16 }}>🔍</button>
          </div>
        </div>
      </div>

      <div style={{ maxWidth: 1200, margin: "0 auto", padding: "36px 40px" }}>
        <div style={{ display: "flex", flexWrap: "wrap", gap: 10, marginBottom: 28, alignItems: "center", justifyContent: "space-between" }}>
          <div style={{ display: "flex", gap: 8, flexWrap: "wrap" }}>
            {CATEGORIES.map(cat => (
              <button key={cat} onClick={() => setCategory(cat)} className="category-btn"
                style={{ padding: "8px 18px", borderRadius: 20, fontSize: 13, background: category === cat ? "linear-gradient(135deg, #D4AF37, #B8960C)" : "transparent", color: category === cat ? "#0f0f1a" : "#9CA3AF", fontWeight: category === cat ? 700 : 400 }}>
                {cat}
              </button>
            ))}
          </div>
          <select value={sort} onChange={e => setSort(e.target.value)}
            style={{ background: "rgba(255,255,255,0.07)", border: "1px solid rgba(212,175,55,0.3)", borderRadius: 8, padding: "8px 14px", color: "#e8e0d0", fontSize: 13, fontFamily: "'Lora', serif", cursor: "pointer" }}>
            <option value="default">Trier par défaut</option>
            <option value="price-asc">Prix croissant</option>
            <option value="price-desc">Prix décroissant</option>
            <option value="rating">Meilleures notes</option>
          </select>
        </div>
        <p style={{ color: "#6B7280", fontSize: 13, marginBottom: 22, fontStyle: "italic" }}>{filtered.length} livre{filtered.length > 1 ? "s" : ""} trouvé{filtered.length > 1 ? "s" : ""}</p>

        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(210px, 1fr))", gap: 26 }}>
          {filtered.map(book => (
            <div key={book.id} className="book-card" style={{ background: "rgba(255,255,255,0.03)", borderRadius: 16, overflow: "hidden", border: "1px solid rgba(212,175,55,0.1)", boxShadow: "0 4px 20px rgba(0,0,0,0.3)" }}>
              <div style={{ position: "relative", cursor: "pointer" }} onClick={() => setDetailBook(book)}>
                <img src={book.cover} alt={book.title} style={{ width: "100%", height: 195, objectFit: "cover", display: "block" }} />
                <div style={{ position: "absolute", top: 10, right: 10, background: "rgba(15,15,26,0.85)", borderRadius: 6, padding: "3px 9px", fontSize: 10, color: "#D4AF37", border: "1px solid rgba(212,175,55,0.4)", fontFamily: "'Cinzel', serif" }}>{book.category}</div>
              </div>
              <div style={{ padding: 16 }}>
                <h3 onClick={() => setDetailBook(book)} style={{ fontSize: 14, fontWeight: 700, color: "#e8e0d0", marginBottom: 3, cursor: "pointer", lineHeight: 1.3 }}>{book.title}</h3>
                <p style={{ fontSize: 12, color: "#9CA3AF", marginBottom: 9, fontStyle: "italic" }}>{book.author}</p>
                <StarRating rating={book.rating} />
                <p style={{ fontSize: 11, color: "#6B7280", marginTop: 2, marginBottom: 12 }}>{book.reviews.toLocaleString()} avis</p>
                <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between" }}>
                  <span style={{ fontSize: 19, fontWeight: 700, color: "#D4AF37", fontFamily: "'Cinzel', serif" }}>{book.price.toFixed(2)}€</span>
                  <button onClick={() => addToCart(book)} className="btn-primary" style={{ padding: "7px 14px", borderRadius: 8, fontSize: 12 }}>+ Panier</button>
                </div>
              </div>
            </div>
          ))}
        </div>
        {filtered.length === 0 && (
          <div style={{ textAlign: "center", padding: "80px 0", color: "#6B7280" }}>
            <p style={{ fontSize: 48, marginBottom: 14 }}>📭</p>
            <p style={{ fontFamily: "'Cinzel', serif", fontSize: 18 }}>Aucun livre trouvé</p>
          </div>
        )}
      </div>

      {/* CART DRAWER */}
      {cartOpen && (
        <>
          <div className="overlay" onClick={() => setCartOpen(false)} />
          <div style={{ position: "fixed", right: 0, top: 0, bottom: 0, width: 400, background: "#1a1a2e", zIndex: 200, borderLeft: "1px solid rgba(212,175,55,0.2)", display: "flex", flexDirection: "column", boxShadow: "-10px 0 50px rgba(0,0,0,0.5)" }}>
            <div style={{ padding: "22px 26px", borderBottom: "1px solid rgba(212,175,55,0.2)", display: "flex", justifyContent: "space-between", alignItems: "center" }}>
              <h2 style={{ fontFamily: "'Cinzel', serif", fontSize: 19, color: "#D4AF37" }}>🛒 Mon Panier</h2>
              <button onClick={() => setCartOpen(false)} style={{ background: "none", border: "none", color: "#9CA3AF", fontSize: 22, cursor: "pointer" }}>✕</button>
            </div>
            <div style={{ flex: 1, overflowY: "auto", padding: "18px 24px" }}>
              {cart.length === 0 ? (
                <div style={{ textAlign: "center", padding: "60px 0", color: "#6B7280" }}>
                  <p style={{ fontSize: 38, marginBottom: 12 }}>📚</p><p>Votre panier est vide</p>
                </div>
              ) : cart.map(item => (
                <div key={item.id} style={{ display: "flex", gap: 13, marginBottom: 18, padding: 13, background: "rgba(255,255,255,0.04)", borderRadius: 12, border: "1px solid rgba(212,175,55,0.1)" }}>
                  <img src={item.cover} alt={item.title} style={{ width: 55, height: 75, objectFit: "cover", borderRadius: 6 }} />
                  <div style={{ flex: 1 }}>
                    <p style={{ fontSize: 13, fontWeight: 700, color: "#e8e0d0", marginBottom: 2 }}>{item.title}</p>
                    <p style={{ fontSize: 11, color: "#9CA3AF", fontStyle: "italic", marginBottom: 7 }}>{item.author}</p>
                    <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between" }}>
                      <div style={{ display: "flex", alignItems: "center", gap: 7 }}>
                        <button onClick={() => updateQty(item.id, item.qty - 1)} style={{ width: 24, height: 24, borderRadius: "50%", background: "rgba(255,255,255,0.07)", border: "1px solid rgba(212,175,55,0.3)", color: "#D4AF37", cursor: "pointer", fontSize: 14 }}>−</button>
                        <span style={{ fontSize: 13, minWidth: 18, textAlign: "center" }}>{item.qty}</span>
                        <button onClick={() => updateQty(item.id, item.qty + 1)} style={{ width: 24, height: 24, borderRadius: "50%", background: "rgba(255,255,255,0.07)", border: "1px solid rgba(212,175,55,0.3)", color: "#D4AF37", cursor: "pointer", fontSize: 14 }}>+</button>
                      </div>
                      <div style={{ display: "flex", alignItems: "center", gap: 9 }}>
                        <span style={{ color: "#D4AF37", fontWeight: 700, fontFamily: "'Cinzel', serif", fontSize: 13 }}>{(item.price * item.qty).toFixed(2)}€</span>
                        <button onClick={() => removeFromCart(item.id)} style={{ background: "none", border: "none", color: "#6B7280", cursor: "pointer", fontSize: 13 }}>🗑️</button>
                      </div>
                    </div>
                  </div>
                </div>
              ))}
            </div>
            {cart.length > 0 && (
              <div style={{ padding: "18px 24px", borderTop: "1px solid rgba(212,175,55,0.2)" }}>
                <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 18 }}>
                  <span style={{ fontSize: 15, color: "#9CA3AF" }}>Total</span>
                  <span style={{ fontSize: 20, fontWeight: 700, color: "#D4AF37", fontFamily: "'Cinzel', serif" }}>{totalPrice.toFixed(2)}€</span>
                </div>
                <button className="btn-primary" style={{ width: "100%", padding: "15px", borderRadius: 10, fontSize: 14 }}>Passer la commande →</button>
                <button onClick={() => setCart([])} style={{ width: "100%", padding: "9px", background: "none", border: "1px solid rgba(255,255,255,0.1)", borderRadius: 10, color: "#6B7280", cursor: "pointer", marginTop: 9, fontSize: 13, fontFamily: "'Lora', serif" }}>Vider le panier</button>
              </div>
            )}
          </div>
        </>
      )}

      {/* BOOK DETAIL MODAL */}
      {detailBook && (
        <>
          <div className="overlay" onClick={() => setDetailBook(null)} />
          <div style={{ position: "fixed", inset: "6%", background: "#1a1a2e", borderRadius: 20, zIndex: 200, border: "1px solid rgba(212,175,55,0.3)", overflow: "auto", boxShadow: "0 30px 80px rgba(0,0,0,0.6)", maxWidth: 680, margin: "auto" }}>
            <button onClick={() => setDetailBook(null)} style={{ position: "absolute", top: 18, right: 18, background: "rgba(255,255,255,0.08)", border: "none", color: "#9CA3AF", width: 34, height: 34, borderRadius: "50%", cursor: "pointer", fontSize: 17, zIndex: 10 }}>✕</button>
            <div style={{ display: "flex", minHeight: 280 }}>
              <img src={detailBook.cover} alt={detailBook.title} style={{ width: 200, objectFit: "cover", borderRadius: "20px 0 0 0", flexShrink: 0 }} />
              <div style={{ padding: 32, flex: 1 }}>
                <span style={{ background: "rgba(212,175,55,0.15)", color: "#D4AF37", borderRadius: 6, padding: "4px 11px", fontSize: 11, fontFamily: "'Cinzel', serif", border: "1px solid rgba(212,175,55,0.3)" }}>{detailBook.category}</span>
                <h2 style={{ fontFamily: "'Cinzel', serif", fontSize: 24, color: "#e8e0d0", margin: "13px 0 5px" }}>{detailBook.title}</h2>
                <p style={{ color: "#9CA3AF", fontStyle: "italic", marginBottom: 12 }}>par {detailBook.author}</p>
                <StarRating rating={detailBook.rating} />
                <p style={{ fontSize: 12, color: "#6B7280", marginTop: 3, marginBottom: 18 }}>{detailBook.reviews.toLocaleString()} avis clients</p>
                <p style={{ color: "#b0a898", fontSize: 14, lineHeight: 1.7, marginBottom: 20 }}>{detailBook.description}</p>
                <p style={{ fontSize: 12, color: "#6B7280", marginBottom: 18 }}>📦 {detailBook.stock} exemplaires en stock</p>
                <div style={{ display: "flex", alignItems: "center", gap: 18 }}>
                  <span style={{ fontSize: 28, fontWeight: 800, color: "#D4AF37", fontFamily: "'Cinzel', serif" }}>{detailBook.price.toFixed(2)}€</span>
                  <button onClick={() => { addToCart(detailBook); setDetailBook(null); }} className="btn-primary" style={{ padding: "11px 24px", borderRadius: 10, fontSize: 13 }}>🛒 Ajouter au panier</button>
                </div>
              </div>
            </div>
            <div style={{ padding: "24px 32px", borderTop: "1px solid rgba(212,175,55,0.1)" }}>
              <h3 style={{ fontFamily: "'Cinzel', serif", fontSize: 15, color: "#D4AF37", marginBottom: 14 }}>Avis clients</h3>
              {[{ name: "Marie L.", note: 5, text: "Un livre absolument magnifique, je le recommande vivement !" }, { name: "Pierre D.", note: 4, text: "Très belle édition, livraison rapide. Histoire captivante." }].map((r, i) => (
                <div key={i} style={{ marginBottom: 14, padding: 14, background: "rgba(255,255,255,0.03)", borderRadius: 10, border: "1px solid rgba(212,175,55,0.08)" }}>
                  <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 6 }}>
                    <span style={{ fontWeight: 700, fontSize: 13, color: "#e8e0d0" }}>{r.name}</span>
                    <StarRating rating={r.note} />
                  </div>
                  <p style={{ fontSize: 13, color: "#9CA3AF", fontStyle: "italic" }}>{r.text}</p>
                </div>
              ))}
            </div>
          </div>
        </>
      )}

      {/* OWNER LOGIN MODAL */}
      {ownerLoginOpen && (
        <>
          <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.75)", zIndex: 400, backdropFilter: "blur(5px)" }} onClick={() => setOwnerLoginOpen(false)} />
          <div style={{ position: "fixed", top: "50%", left: "50%", transform: "translate(-50%,-50%)", background: "#1a1a2e", borderRadius: 20, zIndex: 500, border: "1px solid rgba(212,175,55,0.4)", padding: 34, width: 350, boxShadow: "0 30px 80px rgba(0,0,0,0.7)" }}>
            <h2 style={{ fontFamily: "'Cinzel', serif", fontSize: 19, color: "#D4AF37", marginBottom: 8 }}>🔐 Espace Propriétaire</h2>
            <p style={{ color: "#9CA3AF", fontSize: 13, marginBottom: 6, lineHeight: 1.6 }}>Connectez-vous pour accéder à la messagerie et gérer vos conversations clients.</p>
            <p style={{ color: "#4B5563", fontSize: 11, marginBottom: 18, fontStyle: "italic" }}>Mot de passe démo : <span style={{ color: "#D4AF37" }}>gesteme2026</span></p>
            <input type="password" value={passInput} onChange={e => setPassInput(e.target.value)} onKeyDown={e => e.key === "Enter" && handleOwnerLogin()}
              placeholder="Mot de passe..."
              style={{ width: "100%", background: "rgba(255,255,255,0.07)", border: "1px solid rgba(212,175,55,0.3)", borderRadius: 10, padding: "12px 15px", color: "#e8e0d0", fontSize: 14, fontFamily: "'Lora', serif", marginBottom: 14 }} />
            <button onClick={handleOwnerLogin} className="btn-primary" style={{ width: "100%", padding: "13px", borderRadius: 10, fontSize: 14 }}>Accéder à la messagerie →</button>
            {ownerMode && (
              <button onClick={() => { setOwnerPanelOpen(true); setOwnerLoginOpen(false); }}
                style={{ width: "100%", padding: "10px", background: "none", border: "1px solid rgba(212,175,55,0.25)", borderRadius: 10, color: "#D4AF37", cursor: "pointer", marginTop: 10, fontSize: 13, fontFamily: "'Lora', serif" }}>
                📬 Ouvrir la messagerie directement
              </button>
            )}
          </div>
        </>
      )}

      {/* OWNER PANEL */}
      {ownerPanelOpen && <OwnerPanel onClose={() => setOwnerPanelOpen(false)} />}

      {/* CLIENT CHAT */}
      {clientChatOpen && <ClientChat onClose={() => setClientChatOpen(false)} />}

      {/* FAB */}
      {!clientChatOpen && (
        <button onClick={() => setClientChatOpen(true)} className="fab"
          style={{ position: "fixed", bottom: 28, right: 28, width: 58, height: 58, borderRadius: "50%", background: "linear-gradient(135deg, #D4AF37, #B8960C)", border: "none", cursor: "pointer", fontSize: 26, zIndex: 150, display: "flex", alignItems: "center", justifyContent: "center" }}>
          💬
        </button>
      )}

      {toast && <Toast message={toast} onClose={() => setToast(null)} />}

      <footer style={{ borderTop: "1px solid rgba(212,175,55,0.1)", padding: "28px 40px", textAlign: "center", color: "#4B5563", fontSize: 13 }}>
        <p style={{ fontFamily: "'Cinzel', serif", color: "#D4AF37", marginBottom: 5 }}>📚 GESTEME STORE</p>
        <p>© 2026 · Votre boutique de livres en ligne · Tous droits réservés</p>
      </footer>
    </div>
  );
}
