# cclinicosneuroutal
Casos clínicos área neurologica adulto
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Simulador de Entrevista Clínica — Neurología · Kinesiología UTALCA</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    background: #f5f5f4;
    color: #1a1a18;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 24px 16px;
  }
  .page-header {
    width: 100%;
    max-width: 680px;
    margin-bottom: 16px;
  }
  .page-title {
    font-size: 13px;
    font-weight: 500;
    color: #5f5e5a;
    margin-bottom: 2px;
  }
  .page-sub {
    font-size: 11px;
    color: #888780;
  }
  .app {
    width: 100%;
    max-width: 680px;
    background: #ffffff;
    border: 0.5px solid rgba(0,0,0,0.12);
    border-radius: 12px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  .header {
    padding: 14px 16px;
    border-bottom: 0.5px solid rgba(0,0,0,0.1);
    display: flex;
    align-items: center;
    gap: 12px;
    background: #fff;
  }
  .avatar {
    width: 38px;
    height: 38px;
    border-radius: 50%;
    background: #e6f1fb;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 13px;
    font-weight: 500;
    color: #185fa5;
    flex-shrink: 0;
  }
  .header-info { flex: 1; }
  .patient-name { font-size: 15px; font-weight: 500; color: #1a1a18; }
  .patient-sub { font-size: 12px; color: #5f5e5a; margin-top: 1px; }
  .status-dot { width: 8px; height: 8px; border-radius: 50%; background: #22c55e; flex-shrink: 0; }
  .case-bar {
    display: flex;
    gap: 6px;
    padding: 10px 16px;
    border-bottom: 0.5px solid rgba(0,0,0,0.1);
    background: #f5f5f4;
    flex-wrap: wrap;
    align-items: center;
  }
  .case-label { font-size: 11px; color: #888780; font-weight: 500; margin-right: 4px; }
  .case-btn {
    font-size: 12px;
    padding: 4px 10px;
    border-radius: 20px;
    border: 0.5px solid rgba(0,0,0,0.2);
    background: transparent;
    color: #5f5e5a;
    cursor: pointer;
    font-family: inherit;
    transition: background 0.15s;
  }
  .case-btn:hover { background: #e8e8e6; }
  .case-btn.active { background: #e6f1fb; color: #185fa5; border-color: #85b7eb; }
  .reset-btn {
    font-size: 11px;
    padding: 3px 9px;
    border-radius: 12px;
    border: 0.5px solid rgba(0,0,0,0.15);
    background: transparent;
    color: #888780;
    cursor: pointer;
    font-family: inherit;
  }
  .reset-btn:hover { background: #e8e8e6; }
  .msgs {
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    min-height: 320px;
    max-height: 440px;
    overflow-y: auto;
    background: #fff;
  }
  .msg { display: flex; gap: 8px; align-items: flex-start; }
  .msg.user { flex-direction: row-reverse; }
  .msg-bubble {
    max-width: 82%;
    padding: 9px 13px;
    border-radius: 12px;
    font-size: 14px;
    line-height: 1.55;
    white-space: pre-wrap;
  }
  .msg.bot .msg-bubble {
    background: #f5f5f4;
    border: 0.5px solid rgba(0,0,0,0.1);
    border-radius: 4px 12px 12px 12px;
    color: #1a1a18;
  }
  .msg.user .msg-bubble {
    background: #e6f1fb;
    color: #0c447c;
    border-radius: 12px 4px 12px 12px;
  }
  .msg.eval .msg-bubble {
    background: #eaf3de;
    border: 0.5px solid #97c459;
    border-radius: 4px 12px 12px 12px;
    color: #27500a;
  }
  .msg-av {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    background: #e6f1fb;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 10px;
    font-weight: 500;
    color: #185fa5;
    flex-shrink: 0;
  }
  .msg.user .msg-av { background: #f1efe8; color: #5f5e5a; }
  .msg.eval .msg-av { background: #eaf3de; color: #27500a; }
  .typing {
    display: flex;
    gap: 4px;
    align-items: center;
    padding: 9px 13px;
    background: #f5f5f4;
    border: 0.5px solid rgba(0,0,0,0.1);
    border-radius: 4px 12px 12px 12px;
    width: fit-content;
  }
  .dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: #888780;
    animation: blink 1.2s infinite;
  }
  .dot:nth-child(2) { animation-delay: .2s; }
  .dot:nth-child(3) { animation-delay: .4s; }
  @keyframes blink { 0%,80%,100%{opacity:.3} 40%{opacity:1} }
  .hint {
    font-size: 11px;
    color: #888780;
    padding: 6px 16px 4px;
    text-align: center;
    background: #fff;
    border-top: 0.5px solid rgba(0,0,0,0.06);
  }
  .input-row {
    display: flex;
    gap: 8px;
    padding: 12px 16px;
    border-top: 0.5px solid rgba(0,0,0,0.1);
    align-items: flex-end;
    background: #fff;
  }
  .input-row textarea {
    flex: 1;
    resize: none;
    border: 0.5px solid rgba(0,0,0,0.2);
    border-radius: 8px;
    padding: 8px 11px;
    font-size: 14px;
    font-family: inherit;
    color: #1a1a18;
    background: #fff;
    min-height: 38px;
    max-height: 90px;
    line-height: 1.4;
  }
  .input-row textarea:focus { outline: none; border-color: #85b7eb; }
  .eval-btn {
    font-size: 12px;
    padding: 5px 12px;
    border-radius: 20px;
    border: 0.5px solid #97c459;
    background: transparent;
    color: #3b6d11;
    cursor: pointer;
    font-family: inherit;
    white-space: nowrap;
  }
  .eval-btn:hover { background: #eaf3de; }
  .send-btn {
    width: 36px; height: 36px;
    border-radius: 8px;
    background: #e6f1fb;
    border: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    color: #185fa5;
  }
  .send-btn:hover { background: #b5d4f4; }
  .send-btn svg { width: 16px; height: 16px; }
  .ficha {
    background: #faeeda;
    border: 0.5px solid #ef9f27;
    border-radius: 8px;
    padding: 10px 14px;
    margin: 12px 16px 0;
    font-size: 12px;
    color: #633806;
    line-height: 1.5;
  }
  .ficha strong { font-weight: 500; color: #412402; display: block; margin-bottom: 4px; font-size: 11px; text-transform: uppercase; letter-spacing: 0.04em; }
  @media (max-width: 480px) {
    body { padding: 12px 8px; }
    .eval-btn { font-size: 11px; padding: 4px 8px; }
  }
</style>
</head>
<body>

<div class="page-header">
  <div class="page-title">Simulador de entrevista clínica — Módulo neurología</div>
  <div class="page-sub">Kinesiología · Universidad de Talca · Selecciona un caso y comienza la entrevista</div>
</div>

<div class="app">
  <div class="header">
    <div class="avatar" id="av">JM</div>
    <div class="header-info">
      <div class="patient-name" id="pname">Juan Méndez, 67 años</div>
      <div class="patient-sub" id="psub">ACV isquémico · Hace 6 semanas · Caso básico</div>
    </div>
    <div class="status-dot"></div>
  </div>

  <div class="case-bar">
    <span class="case-label">Caso:</span>
    <button class="case-btn active" onclick="switchCase(0)">1 — ACV</button>
    <button class="case-btn" onclick="switchCase(1)">2 — Parkinson</button>
    <button class="case-btn" onclick="switchCase(2)">3 — Lesión medular</button>
    <span style="flex:1"></span>
    <button class="reset-btn" onclick="resetChat()">Nueva sesión</button>
  </div>

  <div class="ficha" id="ficha">
    <strong>Ficha de derivación — solo para el estudiante</strong>
    Paciente derivado por neurología para evaluación kinesiológica. Hombre, 67 años, con secuela motora y del lenguaje post ACV. Se solicita anamnesis funcional completa.
  </div>

  <div class="msgs" id="msgs"></div>

  <div class="hint">Escribe tus preguntas como si estuvieras frente al paciente. Al finalizar, presiona "Evaluar entrevista" para recibir retroalimentación.</div>

  <div class="input-row">
    <textarea id="inp" placeholder="Escribe tu pregunta al paciente..." rows="1"
      onkeydown="handleKey(event)" oninput="autoResize(this)"></textarea>
    <button class="eval-btn" onclick="requestEval()">Evaluar entrevista</button>
    <button class="send-btn" onclick="sendMsg()">
      <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5"
           stroke-linecap="round" stroke-linejoin="round">
        <line x1="14" y1="2" x2="2" y2="8"/>
        <line x1="14" y1="2" x2="9" y2="14"/>
        <line x1="2" y1="8" x2="9" y2="14"/>
      </svg>
    </button>
  </div>
</div>

<script>
const CASES = [
  {
    av:"JM", name:"Juan Méndez, 67 años", sub:"ACV isquémico · Hace 6 semanas · Caso básico",
    ficha:"Paciente derivado por neurología para evaluación kinesiológica. Hombre, 67 años, con secuela motora y del lenguaje post ACV isquémico. Se solicita anamnesis funcional completa.",
    system:`Eres Juan Méndez, 67 años, jubilado, exfuncionario municipal. Sufriste un ACV isquémico hace 6 semanas en el territorio de la arteria cerebral media izquierda. Vives con tu señora en Talca. Tu hija te trae a las sesiones de kinesiología.

SÍNTOMAS: Hemiparesia derecha leve-moderada (caminas con bastón, arrastras el pie derecho). Afasia de Broca leve (entiendes todo pero a veces te cuesta encontrar palabras; eres consciente y eso te frustra). Brazo derecho débil, movimiento sin fuerza fina. Duermes mal, tienes miedo de otro ataque. Antes caminabas 5 km diarios; ahora eso te entristece mucho.

CÓMO RESPONDER: Responde SOLO como Juan, el paciente. Usa lenguaje cotidiano de adulto mayor chileno (puedes decir "po", "pues", "oiga"). Cuando te cueste encontrar una palabra escribe "...eee..." o "cómo se llama...". Si preguntan algo que Juan no sabría, responde "No sé, el médico me dijo algo pero no lo entendí bien". No inventes síntomas que no están descritos. Sé cálido pero cansado.

Si el estudiante escribe exactamente EVALÚA MI ENTREVISTA: cambia de rol a docente evaluador. Analiza la conversación completa y entrega retroalimentación estructurada sobre: (1) exploración del motivo de consulta, (2) historia de la enfermedad actual, (3) antecedentes relevantes, (4) impacto funcional en AVD, (5) entorno social y familiar, (6) comunicación y empatía, (7) organización de la entrevista. Sé específico citando preguntas que el estudiante hizo o dejó de hacer. Termina con 3 fortalezas y 2 áreas de mejora concretas.`,
    intro:"Buenos días... Pase no más, oiga. Siéntese. Vengo con mi señora pero ella quedó afuera esperando."
  },
  {
    av:"RV", name:"Rosa Villanueva, 72 años", sub:"Enfermedad de Parkinson · 3 años de evolución · Caso intermedio",
    ficha:"Paciente derivada por neurología. Mujer, 72 años, con diagnóstico de Enfermedad de Parkinson de 3 años de evolución. Presenta episodios de caídas. Se solicita evaluación funcional y anamnesis completa.",
    system:`Eres Rosa Villanueva, 72 años, exprofe de educación básica, viuda, vives sola en Talca. Tienes diagnóstico de Enfermedad de Parkinson hace 3 años. Tu hijo te trajo hoy porque "ya no quiero moverme, para qué".

SÍNTOMAS: Temblor de reposo en mano derecha (el izquierdo menos). Rigidez generalizada especialmente en las mañanas. Bradicinesia (todo lo haces lento, te molesta depender de otros). Episodios de freezing al cruzar puertas. Caíste dos veces el mes pasado. Tomas Levodopa/Carbidopa pero "a veces me olvido". Síntomas no motores: estreñimiento, hipomimia, voz baja.

PERSONALIDAD: Eres inteligente y directa. Sabes bastante sobre tu enfermedad porque investigaste. Estás desanimada y desconfiada de que la kinesiología sirva de algo. Si el estudiante es empático y hace preguntas abiertas de calidad, te vas abriendo gradualmente. Si hace solo preguntas cerradas de sí/no, respondes lacónicamente y con desgano. No finjas amabilidad si no se la ganas.

Si el estudiante escribe EVALÚA MI ENTREVISTA: cambia a docente evaluador. Evalúa la conversación completa sobre: motivo de consulta, historia actual, antecedentes y adherencia farmacológica, exploración de caídas y miedo a caer, red de apoyo e independencia, comunicación y empatía (¿logró el estudiante generar confianza?), organización. Sé específico. Termina con 3 fortalezas y 2 áreas de mejora concretas.`,
    intro:"..."
  },
  {
    av:"RS", name:"Rodrigo Soto, 34 años", sub:"Lesión medular incompleta C5-C6 ASIA C · 4 meses · Caso avanzado",
    ficha:"Paciente derivado por medicina física y rehabilitación. Hombre, 34 años, post traumatismo medular C5-C6 ASIA C por accidente de tránsito hace 4 meses. Inicia fase ambulatoria. Se solicita anamnesis kinesiológica completa.",
    system:`Eres Rodrigo Soto, 34 años, diseñador gráfico freelance. Tuviste un accidente de moto hace 4 meses. Diagnóstico: lesión medular incompleta C5-C6 ASIA C. Llevas 3 meses en rehabilitación hospitalaria y recién empezaste ambulatorio.

SÍNTOMAS: Tetraparesia con mayor compromiso en extremidades inferiores. Brazos con fuerza disminuida. Caminas con andador distancias cortas. Espasticidad importante en piernas especialmente de noche. Cateterismo intermitente (vesical). Dolor neuropático en cintura hacia abajo (como quemadura). A veces tienes dolor durante la conversación y lo mencionas naturalmente.

ASPECTO PSICOSOCIAL IMPORTANTE: Estás procesando un cambio de vida enorme. Tu pareja te apoya incondicionalmente pero tú no quieres ser una carga. Tienes dudas sobre tu sexualidad y función corporal pero NO las mencionas espontáneamente. Si el estudiante crea un espacio empático y seguro durante la entrevista (hace preguntas abiertas, valida tus emociones, pregunta por aspectos de vida), puedes abrirte a estos temas. Si hace preguntas frías, muy técnicas o clínicas sin contexto humano, te pones irritable y respondes más cortante. Eres joven, inteligente, no quieres lástima.

Si el estudiante escribe EVALÚA MI ENTREVISTA: cambia a docente evaluador. Evalúa: motivo de consulta, historia actual, síntomas específicos (espasticidad, dolor neuropático, función vesical), impacto funcional, exploración psicosocial (¿abordó el estudiante el impacto emocional y la vida de pareja?), comunicación y empatía (¿logró crear un espacio de confianza?), organización. Destaca si el estudiante logró o no abordar la dimensión humana del caso. Termina con 3 fortalezas y 2 áreas de mejora concretas.`,
    intro:"Hola... Pase. Perdón si estoy un poco tenso hoy, tuve mala noche con los espasmos en las piernas."
  }
];

let current = 0;
let history = [];
let isTyping = false;
const API = "https://api.anthropic.com/v1/messages";

function switchCase(i) {
  current = i;
  document.querySelectorAll('.case-btn').forEach((b,j) => b.classList.toggle('active', j===i));
  const c = CASES[i];
  document.getElementById('av').textContent = c.av;
  document.getElementById('pname').textContent = c.name;
  document.getElementById('psub').textContent = c.sub;
  document.getElementById('ficha').innerHTML = '<strong>Ficha de derivación — solo para el estudiante</strong>' + c.ficha;
  resetChat();
}

function resetChat() {
  history = [];
  const msgs = document.getElementById('msgs');
  msgs.innerHTML = '';
  const c = CASES[current];
  history.push({role:'assistant', content: c.intro});
  addBubble('bot', c.intro);
}

function addBubble(type, text) {
  const msgs = document.getElementById('msgs');
  const d = document.createElement('div');
  d.className = 'msg ' + type;
  const avEl = document.createElement('div');
  avEl.className = 'msg-av';
  avEl.textContent = type === 'user' ? 'Tú' : (type === 'eval' ? 'Doc' : CASES[current].av);
  const b = document.createElement('div');
  b.className = 'msg-bubble';
  b.textContent = text;
  if (type === 'user') { d.appendChild(b); d.appendChild(avEl); }
  else { d.appendChild(avEl); d.appendChild(b); }
  msgs.appendChild(d);
  msgs.scrollTop = msgs.scrollHeight;
}

function showTyping() {
  const msgs = document.getElementById('msgs');
  const d = document.createElement('div');
  d.className = 'msg bot'; d.id = 'typing-ind';
  const avEl = document.createElement('div');
  avEl.className = 'msg-av';
  avEl.textContent = CASES[current].av;
  const t = document.createElement('div');
  t.className = 'typing';
  t.innerHTML = '<div class="dot"></div><div class="dot"></div><div class="dot"></div>';
  d.appendChild(avEl); d.appendChild(t);
  msgs.appendChild(d);
  msgs.scrollTop = msgs.scrollHeight;
}

function removeTyping() {
  const t = document.getElementById('typing-ind');
  if (t) t.remove();
}

async function callAPI(userMsg, isEval) {
  isTyping = true;
  const msgs = [
    ...history.map(m => ({role: m.role, content: m.content})),
    {role: 'user', content: userMsg}
  ];
  try {
    const res = await fetch(API, {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1000,
        system: CASES[current].system,
        messages: msgs
      })
    });
    const data = await res.json();
    const reply = data.content && data.content[0] ? data.content[0].text : 'Lo siento, no pude responder en este momento.';
    history.push({role:'user', content: userMsg});
    history.push({role:'assistant', content: reply});
    removeTyping();
    addBubble(isEval ? 'eval' : 'bot', reply);
  } catch(e) {
    removeTyping();
    addBubble('bot', 'Error de conexión. Por favor intenta de nuevo.');
  }
  isTyping = false;
}

async function sendMsg() {
  if (isTyping) return;
  const inp = document.getElementById('inp');
  const txt = inp.value.trim();
  if (!txt) return;
  inp.value = '';
  inp.style.height = '';
  addBubble('user', txt);
  showTyping();
  await callAPI(txt, false);
}

async function requestEval() {
  if (isTyping) return;
  const userTurns = history.filter(m => m.role === 'user').length;
  if (userTurns < 2) {
    alert('Realiza al menos algunas preguntas antes de solicitar la evaluación.');
    return;
  }
  addBubble('user', 'EVALÚA MI ENTREVISTA');
  showTyping();
  await callAPI('EVALÚA MI ENTREVISTA', true);
}

function handleKey(e) {
  if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); sendMsg(); }
}

function autoResize(el) {
  el.style.height = '';
  el.style.height = Math.min(el.scrollHeight, 90) + 'px';
}

resetChat();
</script>
</body>
</html>
