<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IA desde Cero → Agente Workflows</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
* { margin:0; padding:0; box-sizing:border-box; }

:root {
  --bg: #060912;
  --surface: #0e1525;
  --surface2: #151e32;
  --border: #1d2b45;
  --cyan: #00e5ff;
  --green: #00ff88;
  --purple: #a78bfa;
  --orange: #ff6b35;
  --text: #e2e8f0;
  --muted: #64748b;
  --dim: #2a3a52;
}

html, body {
  width: 100%; height: 100%;
  overflow: hidden;
  background: #000;
}

#stage {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  background: var(--bg);
  overflow: hidden;
}

#deck {
  display: flex;
  height: 100%;
  transition: transform 0.55s cubic-bezier(0.77,0,0.18,1);
  will-change: transform;
}

.slide {
  flex-shrink: 0;
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6% 7%;
}

.slide::before {
  content:'';
  position:absolute; inset:0;
  background-image:
    linear-gradient(rgba(29,43,69,0.35) 1px, transparent 1px),
    linear-gradient(90deg, rgba(29,43,69,0.35) 1px, transparent 1px);
  background-size: 56px 56px;
  mask-image: radial-gradient(ellipse at center, transparent 20%, black 75%);
  pointer-events:none;
}

.slide-content {
  position: relative;
  z-index: 2;
  width: 100%;
  max-width: 100%;
}

.glow {
  position:absolute; border-radius:50%;
  filter: blur(80px); pointer-events:none; z-index:1;
}

/* ── SLIDE NUM — color visible ── */
.snum {
  font-family:'JetBrains Mono',monospace;
  font-size:0.85em;
  color: var(--cyan);
  letter-spacing:3px;
  text-transform:uppercase;
  margin-bottom:1.5%;
  opacity: 0.75;
}

.tag {
  display:inline-flex; align-items:center; gap:7px;
  padding: 5px 14px; border-radius: 20px;
  font-size: 1.1em; font-weight:600;
  letter-spacing: 1.5px; text-transform:uppercase;
  margin-bottom: 2.2%;
}
.tag-cyan   { background:rgba(0,229,255,.1); color:var(--cyan);   border:1px solid rgba(0,229,255,.25); }
.tag-green  { background:rgba(0,255,136,.1); color:var(--green);  border:1px solid rgba(0,255,136,.25); }
.tag-purple { background:rgba(167,139,250,.12); color:var(--purple); border:1px solid rgba(167,139,250,.3); }
.tag-orange { background:rgba(255,107,53,.1); color:var(--orange); border:1px solid rgba(255,107,53,.25); }

h1 {
  font-family:'Syne',sans-serif;
  font-size: 5.8em;
  font-weight:800; line-height:1.0; letter-spacing:-2px;
  color: var(--text);
  margin-bottom: 2%;
}
h2 {
  font-family:'Syne',sans-serif;
  font-size: 3.8em;
  font-weight:800; line-height:1.05; letter-spacing:-1px;
  color: var(--text);
  margin-bottom: 2%;
}
h3 { font-size:1.3em; font-weight:600; color: var(--text); margin-bottom:.5em; }
p  { font-size:1.15em; line-height:1.7; color:#94a3b8; }

.hl  { color:var(--cyan); }
.hlg { color:var(--green); }
.hlp { color:var(--purple); }
.hlo { color:var(--orange); }

.card {
  background:var(--surface);
  border:1px solid var(--border);
  border-radius: 14px;
  padding: 3.2% 3.5%;
  position:relative; overflow:hidden;
}
.card::after {
  content:''; position:absolute;
  top:0; left:0; right:0; height:1px;
  background:linear-gradient(90deg,transparent,rgba(0,229,255,.2),transparent);
}
.ca-cyan   { border-top: 2px solid var(--cyan); }
.ca-green  { border-top: 2px solid var(--green); }
.ca-purple { border-top: 2px solid var(--purple); }
.ca-orange { border-top: 2px solid var(--orange); }

.g2 { display:grid; grid-template-columns:1fr 1fr; gap:2.5%; }
.g3 { display:grid; grid-template-columns:1fr 1fr 1fr; gap:2%; }
.g4 { display:grid; grid-template-columns:1fr 1fr 1fr 1fr; gap:1.8%; }

/* ── CHIP — sin chips de espacio vacío ── */
.chip {
  display:inline-flex; align-items:center; justify-content:center;
  border-radius:6px; padding:4px 10px;
  font-family:'JetBrains Mono',monospace;
  font-size:.85em; min-width:32px;
}
.chip-p { background:rgba(167,139,250,.15); border:1px solid rgba(167,139,250,.4); color:var(--purple); }
.chip-c { background:rgba(0,229,255,.1);    border:1px solid rgba(0,229,255,.3);   color:var(--cyan); }

.mbar { height:10px; border-radius:5px; background:var(--surface2); overflow:hidden; margin-top:6px; }
.mfill { height:100%; border-radius:5px; transition:width 1s ease; }

.n8n-flow { display:flex; align-items:center; gap:0; overflow:visible; }
.nnode {
  border-radius:9px; padding:8px 14px;
  font-size:.85em; font-weight:600;
  text-align:center; min-width:90px;
  border:1px solid var(--border); background:var(--surface2);
}
.nnode small { display:block; font-family:'JetBrains Mono'; font-size:.7em; opacity:.6; margin-top:2px; }
.nnode.tr { border-color:var(--orange); color:var(--orange); }
.nnode.ai { border-color:var(--purple); color:var(--purple); }
.nnode.ac { border-color:var(--cyan);   color:var(--cyan); }
.nnode.ou { border-color:var(--green);  color:var(--green); }
.narr { color:var(--cyan); padding:0 6px; font-size:16px; }

.crow { display:flex; align-items:flex-start; gap:16px; padding:1.2% 0; border-bottom:1px solid var(--border); }
.crow:last-child { border-bottom:none; }
.cletter { font-family:'Syne',sans-serif; font-size:2em; font-weight:800; width:36px; flex-shrink:0; line-height:1; }

.wfstep { display:flex; gap:16px; align-items:flex-start; margin-bottom:3%; position:relative; }
.wfstep::before { content:''; position:absolute; left:17px; top:38px; bottom:-3%; width:2px;
  background:linear-gradient(180deg,var(--green),transparent); }
.wfstep:last-child::before { display:none; }
.wficon { width:36px; height:36px; border-radius:9px; display:flex; align-items:center; justify-content:center; font-size:16px; flex-shrink:0; border:1px solid var(--border); }

.vgrid { display:grid; grid-template-columns:repeat(3,1fr); gap:7px; }
.vi { background:var(--surface2); border:1px solid var(--border); border-radius:7px; padding:8px; font-size:.75em; text-align:center; color:#94a3b8; }
.vi.rel { border-color:rgba(0,229,255,.4); background:rgba(0,229,255,.05); color:var(--cyan); }

.cpill { background:var(--surface2); border:1px solid var(--border); border-radius:7px;
  padding:6px 14px; font-size:.85em; color:#94a3b8;
  display:inline-flex; align-items:center; gap:7px; }

#dots {
  position:absolute; bottom: 2.2%; left:50%;
  transform:translateX(-50%);
  display:flex; gap:8px; z-index:100;
}
.dot {
  width:7px; height:7px; border-radius:50%;
  background:var(--dim); cursor:pointer;
  transition:all .3s;
}
.dot.on {
  background:var(--cyan);
  box-shadow:0 0 8px var(--cyan);
  transform:scale(1.3);
}

.arr {
  position:absolute; top:50%; transform:translateY(-50%);
  background:rgba(14,21,37,.8); border:1px solid var(--border);
  border-radius:50%; width:42px; height:42px;
  display:flex; align-items:center; justify-content:center;
  cursor:pointer; z-index:100; color:var(--muted);
  font-size:18px; transition:all .25s;
  user-select:none;
}
.arr:hover { color:var(--cyan); border-color:var(--cyan); box-shadow:0 0 14px rgba(0,229,255,.2); }
#arr-l { left:2%; }
#arr-r { right:2%; }
.arr.hide { opacity:0; pointer-events:none; }
</style>
</head>
<body>

<div id="stage">
  <div id="deck">

    <!-- SLIDE 0 — PORTADA -->
    <div class="slide">
      <div class="glow" style="width:50%;height:70%;background:radial-gradient(circle,rgba(0,229,255,.07),transparent 70%);top:15%;left:25%;"></div>
      <div class="slide-content">
        <div class="snum">00 — Introducción</div>
        <div class="tag tag-cyan">● Video Educativo · IA desde Cero</div>
        <h1>De cero a<br><span class="hl">Agente</span><br>Workflows</h1>
        <p style="font-size:1.2em;max-width:55%;margin-bottom:3%;color:#64748b;">Todo lo que necesitas saber sobre IA Generativa y cómo usarla para automatizar tu vida — sin saber programar.</p>
        <div style="display:flex;flex-wrap:wrap;gap:8px;">
          <span class="cpill"><span style="width:6px;height:6px;border-radius:50%;background:var(--cyan);flex-shrink:0;"></span>¿Qué es la IA?</span>
          <span class="cpill"><span style="width:6px;height:6px;border-radius:50%;background:var(--purple);flex-shrink:0;"></span>Tokenización</span>
          <span class="cpill"><span style="width:6px;height:6px;border-radius:50%;background:var(--green);flex-shrink:0;"></span>Bases Vectoriales</span>
          <span class="cpill"><span style="width:6px;height:6px;border-radius:50%;background:var(--cyan);flex-shrink:0;"></span>Context Window</span>
          <span class="cpill"><span style="width:6px;height:6px;border-radius:50%;background:var(--orange);flex-shrink:0;"></span>Context Engineering</span>
          <span class="cpill"><span style="width:6px;height:6px;border-radius:50%;background:var(--purple);flex-shrink:0;"></span>Automatización n8n</span>
          <span class="cpill"><span style="width:6px;height:6px;border-radius:50%;background:var(--green);flex-shrink:0;"></span>Agente Workflows</span>
        </div>
      </div>
    </div>

    <!-- SLIDE 1 — ¿QUÉ ES LA IA? -->
    <div class="slide">
      <div class="glow" style="width:40%;height:60%;background:radial-gradient(circle,rgba(0,229,255,.06),transparent 70%);top:10%;right:0;"></div>
      <div class="slide-content">
        <div class="snum">01 — Fundamentos</div>
        <div class="tag tag-cyan">◈ ¿Qué es la IA Generativa?</div>
        <div class="g2" style="align-items:start;">
          <div>
            <h2>No es <span class="hl">magia</span>.<br>Es matemática.</h2>
            <p style="margin-bottom:4%;">Una IA aprende <strong style="color:var(--cyan)">patrones</strong> de millones de datos para predecir o generar texto, imágenes y código.</p>
            <p style="margin-bottom:4%;">No piensa. No siente. Solo reconoce patrones. Pero si aprendes a hablarle bien, puede trabajar contigo.</p>
            <div class="card ca-cyan" style="padding:3%;">
              <h3 style="color:var(--cyan);font-size:1em;margin-bottom:8px;">Ejemplos en tu vida diaria</h3>
              <div style="display:flex;flex-direction:column;gap:8px;">
                <div style="display:flex;gap:10px;align-items:center;font-size:.9em;color:#94a3b8;"><span style="font-size:1.3em;">🎬</span>Netflix recomendándote series</div>
                <div style="display:flex;gap:10px;align-items:center;font-size:.9em;color:#94a3b8;"><span style="font-size:1.3em;">🎵</span>Spotify eligiendo tu próxima canción</div>
                <div style="display:flex;gap:10px;align-items:center;font-size:.9em;color:#94a3b8;"><span style="font-size:1.3em;">✉️</span>Gmail completando tus frases</div>
              </div>
            </div>
          </div>
          <div style="display:flex;flex-direction:column;gap:3%;">
            <div class="card ca-cyan" style="text-align:center;padding:4%;">
              <div style="font-family:'Syne',sans-serif;font-size:2em;font-weight:800;color:var(--cyan);">ChatGPT</div>
              <p style="font-size:.8em;margin-top:4px;">OpenAI · El más conocido del mundo</p>
            </div>
            <div class="card ca-orange" style="text-align:center;padding:4%;">
              <div style="font-family:'Syne',sans-serif;font-size:2em;font-weight:800;color:var(--orange);">Claude</div>
              <p style="font-size:.8em;margin-top:4px;">Anthropic · Enfocado en seguridad</p>
            </div>
            <div class="card ca-purple" style="text-align:center;padding:4%;">
              <div style="font-family:'Syne',sans-serif;font-size:2em;font-weight:800;color:var(--purple);">Gemini</div>
              <p style="font-size:.8em;margin-top:4px;">Google · Integrado en todo Google</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SLIDE 2 — TOKENIZACIÓN -->
    <div class="slide">
      <div class="glow" style="width:40%;height:50%;background:radial-gradient(circle,rgba(167,139,250,.07),transparent 70%);bottom:0;left:0;"></div>
      <div class="slide-content">
        <div class="snum">02 — Cómo funciona</div>
        <div class="tag tag-purple">◉ Tokenización</div>
        <div class="g2" style="align-items:start;">
          <div>
            <h2>La IA no lee<br>palabras. Lee <span class="hlp">fragmentos</span>.</h2>
            <p style="margin-bottom:4%;">Antes de procesar tu texto, la IA lo divide en <strong style="color:var(--purple)">tokens</strong> — pedacitos de palabras, sílabas o caracteres. Es su propio alfabeto.</p>
            <p style="margin-bottom:4%;">Cada modelo tiene un límite de tokens por conversación. Entender esto te ayuda a escribir mejores prompts.</p>
            <div class="card ca-purple" style="padding:3%;">
              <h3 style="color:var(--purple);font-size:.95em;margin-bottom:6px;">¿Por qué importa?</h3>
              <p style="font-size:.85em;">Cuanto más eficiente es tu prompt, más "espacio mental" le queda a la IA para razonar sobre tu problema.</p>
            </div>
          </div>
          <div>
            <p style="font-family:'JetBrains Mono';font-size:.75em;color:var(--muted);margin-bottom:10px;">EJEMPLO DE TOKENIZACIÓN</p>
            <div class="card" style="padding:4%;margin-bottom:3%;">
              <p style="font-size:1.1em;font-style:italic;color:var(--text);margin-bottom:14px;">"¡Qué buena idea!"</p>
              <!-- Tokens SIN chips de espacio vacío — los espacios se representan con prefijo "_" -->
              <div style="display:flex;flex-wrap:wrap;gap:7px;align-items:center;">
                <span class="chip chip-p">¡</span>
                <span class="chip chip-p">Qu</span>
                <span class="chip chip-p">é</span>
                <span class="chip chip-c">_bu</span>
                <span class="chip chip-c">ena</span>
                <span class="chip chip-c">_idea</span>
                <span class="chip chip-c">!</span>
              </div>
              <p style="font-size:.75em;color:var(--muted);margin-top:10px;">→ El prefijo <code style="color:var(--purple);background:var(--bg);padding:1px 5px;border-radius:3px;">_</code> indica espacio antes del token</p>
            </div>
            <div style="background:#070d1a;border:1px solid var(--border);border-radius:10px;padding:14px 18px;font-family:'JetBrains Mono';font-size:.8em;color:var(--green);line-height:1.7;">
              <span style="color:var(--muted);">// Lo que la IA "ve"</span><br>
              <span style="color:var(--cyan);">tokens:</span> [<span style="color:#fbbf24;">"¡","Qu","é","_bu","ena","_idea","!"</span>]
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SLIDE 3 — BASES VECTORIALES -->
    <div class="slide">
      <div class="glow" style="width:45%;height:60%;background:radial-gradient(circle,rgba(0,255,136,.05),transparent 70%);top:0;right:0;"></div>
      <div class="slide-content">
        <div class="snum">03 — Memoria de la IA</div>
        <div class="tag tag-green">◈ Bases de Datos Vectoriales</div>
        <div class="g2" style="align-items:start;">
          <div>
            <h2>La <span class="hlg">biblioteca</span><br>de la IA</h2>
            <p style="margin-bottom:4%;">Bases de datos que buscan por <strong style="color:var(--green)">significado</strong>, no por texto exacto. Organizan la información por cercanía de ideas.</p>
            <div class="card" style="margin-bottom:2.5%;padding:3%;border-color:rgba(255,107,53,.3);">
              <h3 style="color:var(--orange);font-size:.9em;margin-bottom:6px;">Base Tradicional ✗</h3>
              <p style="font-size:.85em;">Buscas <code style="color:var(--cyan);background:var(--bg);padding:2px 6px;border-radius:4px;">"coche"</code> → Solo encuentra "coche". No encuentra "automóvil".</p>
            </div>
            <div class="card" style="padding:3%;border-color:rgba(0,255,136,.35);background:rgba(0,255,136,.03);">
              <h3 style="color:var(--green);font-size:.9em;margin-bottom:6px;">Base Vectorial ✓</h3>
              <p style="font-size:.85em;">Buscas <code style="color:var(--cyan);background:var(--bg);padding:2px 6px;border-radius:4px;">"coche"</code> → Encuentra también "auto", "vehículo", "carro", "automóvil".</p>
            </div>
          </div>
          <div>
            <p style="font-family:'JetBrains Mono';font-size:.75em;color:var(--muted);margin-bottom:10px;">BÚSQUEDA: "coche"</p>
            <div class="card" style="padding:3%;margin-bottom:3%;">
              <div class="vgrid">
                <div class="vi rel">🚗 coche<br><small>100%</small></div>
                <div class="vi rel">🚙 auto<br><small>98%</small></div>
                <div class="vi rel">🚕 vehículo<br><small>95%</small></div>
                <div class="vi rel">🏎️ automóvil<br><small>93%</small></div>
                <div class="vi rel">🚐 carro<br><small>91%</small></div>
                <div class="vi">🚂 tren<br><small>30%</small></div>
              </div>
            </div>
            <div class="g2" style="gap:2%;">
              <div class="card" style="text-align:center;padding:3%;">
                <div style="font-size:1.5em;margin-bottom:4px;">🎵</div>
                <p style="font-size:.8em;font-weight:600;color:var(--text);">Spotify</p>
                <p style="font-size:.75em;">Canciones similares a tus gustos</p>
              </div>
              <div class="card" style="text-align:center;padding:3%;">
                <div style="font-size:1.5em;margin-bottom:4px;">🛒</div>
                <p style="font-size:.8em;font-weight:600;color:var(--text);">Amazon Visual</p>
                <p style="font-size:.75em;">Foto de silla → sillas similares</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SLIDE 4 — CONTEXT WINDOW -->
    <div class="slide">
      <div class="glow" style="width:40%;height:55%;background:radial-gradient(circle,rgba(0,229,255,.06),transparent 70%);bottom:0;left:10%;"></div>
      <div class="slide-content">
        <div class="snum">04 — Memoria a corto plazo</div>
        <div class="tag tag-cyan">◐ Context Window</div>
        <div class="g2" style="align-items:start;">
          <div>
            <h2>La <span class="hl">memoria</span><br>de la conversación</h2>
            <p style="margin-bottom:4%;">El <strong style="color:var(--cyan)">Context Window</strong> es la cantidad de tokens que una IA puede recordar en una sola conversación. Es su capacidad de atención.</p>
            <p>Cuando la conversación supera ese límite, la IA empieza a "olvidar" lo que dijiste al principio.</p>
          </div>
          <div style="display:flex;flex-direction:column;gap:3%;">
            <div class="card ca-orange" style="padding:4%;">
              <h3 style="color:var(--orange);font-size:.95em;margin-bottom:8px;">🪟 Ventana Pequeña (~4,000 tokens)</h3>
              <p style="font-size:.85em;margin-bottom:10px;">Das un documento de 20 páginas, solo lee las primeras 3–4 y olvida el resto. Como ver solo los primeros 5 minutos de una película.</p>
              <div class="mbar"><div class="mfill" style="width:15%;background:linear-gradient(90deg,var(--orange),#ff9a6c);"></div></div>
              <p style="font-size:.7em;color:var(--muted);margin-top:4px;">15% de un libro estándar</p>
            </div>
            <div class="card" style="padding:4%;border-color:rgba(0,255,136,.35);background:rgba(0,255,136,.03);">
              <h3 style="color:var(--green);font-size:.95em;margin-bottom:8px;">🌊 Ventana Grande (~1,000,000 tokens)</h3>
              <p style="font-size:.85em;margin-bottom:10px;">Puede leer "El Señor de los Anillos" completo y responder sobre el principio y el final en la misma conversación.</p>
              <div class="mbar"><div class="mfill" style="width:95%;background:linear-gradient(90deg,var(--green),#00ffc8);"></div></div>
              <p style="font-size:.7em;color:var(--muted);margin-top:4px;">Libro entero + más</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SLIDE 5 — CONTEXT ENGINEERING -->
    <div class="slide">
      <div class="glow" style="width:40%;height:55%;background:radial-gradient(circle,rgba(255,107,53,.06),transparent 70%);top:0;right:0;"></div>
      <div class="slide-content">
        <div class="snum">05 — Hablarle bien a la IA</div>
        <div class="tag tag-orange">⬡ Context Engineering · CRITICS</div>
        <div class="g2" style="align-items:start;">
          <div>
            <h2>El arte de darle<br><span class="hlo">instrucciones</span><br>perfectas</h2>
            <p style="margin-bottom:4%;">Estructurar bien tus instrucciones para que la IA haga exactamente lo que quieres. Es construir el "cerebro" personalizado de tu IA.</p>
            <div class="card ca-orange" style="padding:3%;">
              <p style="font-size:.8em;color:var(--orange);font-weight:600;margin-bottom:6px;">¿PARA QUÉ SIRVE?</p>
              <p style="font-size:.85em;">Para crear IAs personalizadas que respondan como un experto, sigan reglas de negocio, o trabajen dentro de un flujo de automatización.</p>
            </div>
          </div>
          <div class="card ca-orange" style="padding:3.5%;">
            <p style="font-family:'JetBrains Mono';font-size:.75em;font-weight:700;color:var(--orange);margin-bottom:14px;letter-spacing:2px;">CRITICS FRAMEWORK</p>
            <div class="crow">
              <div class="cletter" style="color:var(--cyan);">C</div>
              <div><h3 style="font-size:.9em;color:var(--text);">Restricciones / Reglas</h3><p style="font-size:.78em;">Límites que la IA no debe cruzar.</p></div>
            </div>
            <div class="crow">
              <div class="cletter" style="color:var(--green);">R</div>
              <div><h3 style="font-size:.9em;color:var(--text);">Rol / Alcance</h3><p style="font-size:.78em;">Quién es la IA y cuál es su propósito.</p></div>
            </div>
            <div class="crow">
              <div class="cletter" style="color:var(--purple);">I</div>
              <div><h3 style="font-size:.9em;color:var(--text);">Entradas</h3><p style="font-size:.78em;">Qué tipo de información recibirá.</p></div>
            </div>
            <div class="crow">
              <div class="cletter" style="color:var(--orange);">T</div>
              <div><h3 style="font-size:.9em;color:var(--text);">Herramientas</h3><p style="font-size:.78em;">A qué recursos externos puede acceder.</p></div>
            </div>
            <div class="crow">
              <div class="cletter" style="color:var(--cyan);">I</div>
              <div><h3 style="font-size:.9em;color:var(--text);">Instrucciones</h3><p style="font-size:.78em;">El paso a paso de su tarea.</p></div>
            </div>
            <div class="crow">
              <div class="cletter" style="color:var(--green);">C</div>
              <div><h3 style="font-size:.9em;color:var(--text);">Conclusiones / Salidas</h3><p style="font-size:.78em;">Cómo debe ser su respuesta final.</p></div>
            </div>
            <div class="crow" style="border:none;padding-bottom:0;">
              <div class="cletter" style="color:var(--purple);">S</div>
              <div><h3 style="font-size:.9em;color:var(--text);">Soluciones</h3><p style="font-size:.78em;">Cómo manejar errores o ambigüedades.</p></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SLIDE 6 — N8N -->
    <div class="slide">
      <div class="glow" style="width:40%;height:55%;background:radial-gradient(circle,rgba(167,139,250,.07),transparent 70%);bottom:0;right:5%;"></div>
      <div class="slide-content">
        <div class="snum">06 — Automatización</div>
        <div class="tag tag-purple">⬡ n8n — Automatización con IA</div>
        <div class="g2" style="align-items:start;">
          <div>
            <h2>La IA que<br><span class="hlp">ejecuta</span> tareas<br>por ti</h2>
            <p style="margin-bottom:4%;"><strong style="color:var(--purple);">n8n</strong> conecta apps, datos y modelos de IA en flujos visuales. Como un Excel, pero para automatizar procesos completos.</p>
            <div class="card ca-purple" style="padding:3%;margin-bottom:3%;">
              <h3 style="color:var(--purple);font-size:.95em;margin-bottom:8px;">¿Por qué aprender n8n primero?</h3>
              <p style="font-size:.85em;">n8n te enseña a <strong style="color:var(--text);">pensar en lógica</strong> — cómo se conectan los pasos, qué ocurre si algo falla, cómo fluyen los datos. Esa mentalidad es la base para crear Agente Workflows.</p>
            </div>
          </div>
          <div>
            <p style="font-family:'JetBrains Mono';font-size:.75em;color:var(--muted);margin-bottom:10px;">EJEMPLO DE FLUJO</p>
            <div class="card" style="padding:3%;margin-bottom:3%;overflow-x:auto;">
              <div class="n8n-flow">
                <div class="nnode tr">📧 Email<small>TRIGGER</small></div>
                <div class="narr">→</div>
                <div class="nnode ai">🤖 IA<small>ANALIZA</small></div>
                <div class="narr">→</div>
                <div class="nnode ac">📋 CRM<small>GUARDA</small></div>
                <div class="narr">→</div>
                <div class="nnode ou">✅ Slack<small>NOTIFICA</small></div>
              </div>
            </div>
            <div style="display:flex;flex-direction:column;gap:2%;">
              <div class="card" style="padding:2.5%;display:flex;gap:10px;align-items:center;">
                <span style="font-size:1.3em;">🧾</span>
                <div><p style="font-size:.85em;font-weight:600;color:var(--text);">Facturas automáticas</p><p style="font-size:.75em;">Email → extrae datos → genera factura → envía al cliente</p></div>
              </div>
              <div class="card" style="padding:2.5%;display:flex;gap:10px;align-items:center;">
                <span style="font-size:1.3em;">📱</span>
                <div><p style="font-size:.85em;font-weight:600;color:var(--text);">Redes sociales automáticas</p><p style="font-size:.75em;">IA genera contenido → revisa → publica en horario óptimo</p></div>
              </div>
              <div class="card" style="padding:2.5%;display:flex;gap:10px;align-items:center;">
                <span style="font-size:1.3em;">🎧</span>
                <div><p style="font-size:.85em;font-weight:600;color:var(--text);">Soporte al cliente 24/7</p><p style="font-size:.75em;">WhatsApp → IA entiende → responde o escala a humano</p></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SLIDE 7 — AGENTE WORKFLOWS -->
    <div class="slide">
      <div class="glow" style="width:40%;height:55%;background:radial-gradient(circle,rgba(0,255,136,.06),transparent 70%);top:5%;left:5%;"></div>
      <div class="slide-content">
        <div class="snum">07 — El siguiente nivel</div>
        <div class="tag tag-green">★ Agente Workflows</div>
        <div class="g2" style="align-items:start;">
          <div>
            <h2>Construye con<br><span class="hlg">solo texto</span>.<br>Sin código.</h2>
            <p style="margin-bottom:4%;">Con la base lógica de n8n, das el salto final: <strong style="color:var(--green)">describir lo que quieres en lenguaje natural</strong> y la IA construye y ejecuta el flujo completo.</p>
            <div style="background:var(--surface);border:1px solid rgba(0,255,136,.35);border-radius:12px;padding:3%;position:relative;">
              <p style="font-size:.75em;color:var(--green);font-family:'JetBrains Mono';margin-bottom:8px;">TÚ LE DICES A LA IA:</p>
              <p style="font-size:.9em;font-style:italic;color:var(--text);line-height:1.7;">"Cuando alguien llene mi formulario, quiero que la IA analice su perfil, le asigne un representante, envíe un email personalizado y lo registre en mi CRM."</p>
              <p style="font-size:.75em;color:var(--muted);margin-top:8px;">→ La IA construye el workflow completo.</p>
            </div>
          </div>
          <div>
            <p style="font-family:'JetBrains Mono';font-size:.75em;color:var(--muted);margin-bottom:10px;">CÓMO EVOLUCIONA TU ROL</p>
            <div style="position:relative;">
              <div class="wfstep">
                <div class="wficon" style="background:rgba(0,229,255,.1);border-color:rgba(0,229,255,.3);">📚</div>
                <div><h3 style="color:var(--cyan);font-size:.9em;">1. Aprendes los fundamentos</h3><p style="font-size:.8em;">Tokenización, context window, cómo funciona la IA.</p></div>
              </div>
              <div class="wfstep">
                <div class="wficon" style="background:rgba(167,139,250,.1);border-color:rgba(167,139,250,.3);">⚙️</div>
                <div><h3 style="color:var(--purple);font-size:.9em;">2. Construyes lógica en n8n</h3><p style="font-size:.8em;">Conectas nodos, automatizas, entiendes flujos de datos.</p></div>
              </div>
              <div class="wfstep">
                <div class="wficon" style="background:rgba(255,107,53,.1);border-color:rgba(255,107,53,.3);">🗣️</div>
                <div><h3 style="color:var(--orange);font-size:.9em;">3. Dominas Context Engineering</h3><p style="font-size:.8em;">Sabes darle instrucciones precisas con CRITICS.</p></div>
              </div>
              <div class="wfstep">
                <div class="wficon" style="background:rgba(0,255,136,.1);border-color:rgba(0,255,136,.3);">🚀</div>
                <div><h3 style="color:var(--green);font-size:.9em;">4. Creas Agente Workflows</h3><p style="font-size:.8em;">En texto plano, describes el sistema. La IA lo construye.</p></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- SLIDE 8 — RESUMEN FINAL -->
    <div class="slide">
      <div class="glow" style="width:50%;height:60%;background:radial-gradient(circle,rgba(0,255,136,.06),transparent 70%);bottom:0;right:0;"></div>
      <div class="slide-content">
        <div class="snum">08 — Resumen</div>
        <div class="tag tag-green">✓ Lo que aprendiste hoy</div>
        <h2 style="margin-bottom:3%;">Tu mapa hacia la <span class="hlg">IA</span></h2>
        <div class="g4" style="margin-bottom:2%;">
          <div class="card ca-cyan" style="text-align:center;padding:3%;">
            <div style="font-size:1.6em;margin-bottom:6px;">🤖</div>
            <h3 style="font-size:.85em;color:var(--cyan);margin-bottom:4px;">IA Generativa</h3>
            <p style="font-size:.75em;">Máquina que aprende patrones para generar contenido.</p>
          </div>
          <div class="card ca-purple" style="text-align:center;padding:3%;">
            <div style="font-size:1.6em;margin-bottom:6px;">🔤</div>
            <h3 style="font-size:.85em;color:var(--purple);margin-bottom:4px;">Tokenización</h3>
            <p style="font-size:.75em;">Cómo la IA divide y procesa el texto.</p>
          </div>
          <div class="card ca-green" style="text-align:center;padding:3%;">
            <div style="font-size:1.6em;margin-bottom:6px;">🗄️</div>
            <h3 style="font-size:.85em;color:var(--green);margin-bottom:4px;">Bases Vectoriales</h3>
            <p style="font-size:.75em;">Memoria que busca por significado.</p>
          </div>
          <div class="card ca-cyan" style="text-align:center;padding:3%;">
            <div style="font-size:1.6em;margin-bottom:6px;">🧠</div>
            <h3 style="font-size:.85em;color:var(--cyan);margin-bottom:4px;">Context Window</h3>
            <p style="font-size:.75em;">La atención de la IA en una conversación.</p>
          </div>
        </div>
        <div class="g3">
          <div class="card ca-orange" style="text-align:center;padding:3%;">
            <div style="font-size:1.6em;margin-bottom:6px;">✍️</div>
            <h3 style="font-size:.85em;color:var(--orange);margin-bottom:4px;">Context Engineering</h3>
            <p style="font-size:.75em;">Instrucciones perfectas con CRITICS.</p>
          </div>
          <div class="card ca-purple" style="text-align:center;padding:3%;">
            <div style="font-size:1.6em;margin-bottom:6px;">⚙️</div>
            <h3 style="font-size:.85em;color:var(--purple);margin-bottom:4px;">n8n</h3>
            <p style="font-size:.75em;">Automatización visual con IA para conectar apps.</p>
          </div>
          <div class="card" style="text-align:center;padding:3%;border-color:var(--green);background:rgba(0,255,136,.04);">
            <div style="font-size:1.6em;margin-bottom:6px;">🚀</div>
            <h3 style="font-size:.85em;color:var(--green);margin-bottom:4px;">Agente Workflows</h3>
            <p style="font-size:.75em;">Texto plano → IA construye y ejecuta el sistema completo.</p>
          </div>
        </div>
      </div>
    </div>

  </div><!-- /deck -->

  <div class="arr hide" id="arr-l" onclick="go(-1)">&#8592;</div>
  <div class="arr" id="arr-r" onclick="go(1)">&#8594;</div>
  <div id="dots"></div>

</div><!-- /stage -->

<script>
const TOTAL = 9;
let cur = 0, startX = 0, isDragging = false;
const deck  = document.getElementById('deck');
const stage = document.getElementById('stage');
const dotsEl= document.getElementById('dots');
const arrL  = document.getElementById('arr-l');
const arrR  = document.getElementById('arr-r');

for(let i=0;i<TOTAL;i++){
  const d = document.createElement('div');
  d.className = 'dot'+(i===0?' on':'');
  d.onclick = ()=>goTo(i);
  dotsEl.appendChild(d);
}

function resize(){
  const ww=window.innerWidth, wh=window.innerHeight;
  let w,h;
  if(ww/wh>16/9){h=wh;w=h*16/9;}else{w=ww;h=w*9/16;}
  stage.style.width=w+'px'; stage.style.height=h+'px';
  stage.style.fontSize=(w/1280*16)+'px';
}
window.addEventListener('resize',resize); resize();

function goTo(n){
  cur=Math.max(0,Math.min(TOTAL-1,n));
  deck.style.transform=`translateX(-${cur*100}%)`;
  document.querySelectorAll('.dot').forEach((d,i)=>d.classList.toggle('on',i===cur));
  arrL.classList.toggle('hide',cur===0);
  arrR.classList.toggle('hide',cur===TOTAL-1);
}
function go(d){goTo(cur+d);}

window.addEventListener('keydown',e=>{
  if(e.key==='ArrowRight'||e.key==='ArrowDown')go(1);
  if(e.key==='ArrowLeft'||e.key==='ArrowUp')go(-1);
});

stage.addEventListener('pointerdown',e=>{startX=e.clientX;isDragging=true;});
stage.addEventListener('pointerup',e=>{
  if(!isDragging)return; isDragging=false;
  const dx=e.clientX-startX;
  if(dx<-50)go(1); else if(dx>50)go(-1);
});
stage.addEventListener('pointercancel',()=>{isDragging=false;});

goTo(0);
</script>
</body>
</html>
