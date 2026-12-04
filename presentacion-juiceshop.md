---
marp: true
theme: default
paginate: true
size: 16:9
author: Msc. Danilo Anatoli Mercado Oudalova
style: |
  :root {
    --bg: #0D1117;
    --bg2: #161B22;
    --term: #010409;
    --line: #30363D;
    --neon: #39FF14;
    --green: #00C853;
    --blue: #00B4D8;
    --text: #E6EDF3;
    --muted: #8B949E;
    --mono: 'JetBrains Mono', 'Fira Code', 'SFMono-Regular', Consolas, 'Liberation Mono', monospace;
    --sans: 'Inter', 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
  }

  section {
    background: #0D1117;
    color: #E6EDF3;
    background-color: var(--bg);
    background-image:
      radial-gradient(circle at 92% 4%, rgba(57,255,20,.07), transparent 34%),
      radial-gradient(circle at 4% 96%, rgba(0,180,216,.06), transparent 32%),
      linear-gradient(rgba(139,148,158,.045) 1px, transparent 1px),
      linear-gradient(90deg, rgba(139,148,158,.045) 1px, transparent 1px);
    background-size: 100% 100%, 100% 100%, 42px 42px, 42px 42px;
    font-family: var(--sans);
    font-size: 24px;
    line-height: 1.45;
    padding: 46px 64px 58px;
    box-sizing: border-box;
    --marp-shiki-foreground: #E6EDF3;
    --marp-shiki-background: #010409;
    --marp-shiki-token-string: #00C853;
    --marp-shiki-token-comment: #8B949E;
    --marp-shiki-token-keyword: #00B4D8;
    --marp-shiki-token-constant: #39FF14;
    --marp-shiki-token-function: #00B4D8;
    --marp-shiki-token-parameter: #E6EDF3;
    --marp-shiki-token-punctuation: #E6EDF3;
  }

  section::after {
    content: '[ ' attr(data-marpit-pagination) ' ]';
    position: absolute;
    right: 30px;
    bottom: 18px;
    left: auto;
    padding: 0;
    color: var(--muted);
    font: 600 11px var(--mono) !important;
    letter-spacing: .12em;
  }

  h1, h2, h3, h4 {
    font-family: var(--mono);
    color: var(--text);
    line-height: 1.14;
    letter-spacing: -.02em;
    margin: 0 0 12px;
  }

  h1 { font-size: 2.15em; font-weight: 700; }
  h2 { font-size: 1.75em; font-weight: 700; }
  h1::before, h2::before { content: '# '; color: var(--neon); }
  h3 {
    font-size: .82em;
    font-weight: 700;
    letter-spacing: .1em;
    text-transform: uppercase;
    color: var(--neon);
    margin: 0 0 10px;
  }

  p { margin: 8px 0; }
  ul { margin: 8px 0; padding-left: 1.1em; }
  li { margin: 5px 0; }
  li::marker { color: var(--green); }
  strong, b, .neon { color: var(--neon); }
  em { color: var(--blue); }
  code { font-family: var(--mono); font-size: .85em; }

  pre {
    position: relative;
    font-family: var(--mono);
    font-size: 15px;
    line-height: 1.6;
    background: var(--term);
    color: var(--text);
    border: 1px solid var(--line);
    border-left: 3px solid var(--green);
    border-radius: 8px;
    padding: 16px 18px;
    margin: 0;
    box-shadow: 0 10px 26px rgba(0,0,0,.35);
  }
  pre code { display: block; background: none; padding: 0; font-size: 1em; }
  .hljs-comment { color: var(--muted); font-style: italic; }
  .hljs-string { color: var(--green); }
  .hljs-keyword, .hljs-built_in, .hljs-number { color: var(--blue); }
  .hljs-variable, .hljs-params { color: var(--neon); }

  .kicker {
    display: flex;
    align-items: center;
    gap: 12px;
    font: 600 11px var(--mono);
    letter-spacing: .18em;
    text-transform: uppercase;
    color: var(--muted);
    margin: 0 0 16px;
  }
  .kicker .idx { color: var(--neon); }
  .kicker::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(90deg, var(--line), transparent);
  }

  .cols { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
  .cols.three { grid-template-columns: repeat(3, 1fr); }
  .cols.four { grid-template-columns: repeat(4, 1fr); }
  .card {
    background: linear-gradient(180deg, rgba(22,27,34,.96), rgba(13,17,23,.72));
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 16px 18px;
    box-shadow: 0 8px 22px rgba(0,0,0,.22);
  }
  .card.accent { border-top: 2px solid var(--neon); }
  .card.blue { border-top: 2px solid var(--blue); }
  .card.muted-card { border-top: 2px solid var(--muted); }
  .card.muted-card h3 { color: var(--muted); }
  .card p { font-size: 15px; color: var(--muted); margin: 6px 0 0; }

  .item { display: flex; gap: 10px; align-items: flex-start; font-size: 16px; margin: 9px 0; }
  .item .mark { flex: 0 0 auto; font: 700 16px var(--mono); color: var(--neon); }
  .item.no, .item.no .mark { color: var(--muted); }

  .quote {
    border-left: 3px solid var(--neon);
    background: rgba(57,255,20,.05);
    padding: 14px 20px;
    font-size: 17px;
    line-height: 1.45;
  }
  .quote.big {
    font-family: var(--mono);
    font-size: 1.3em;
    font-weight: 700;
    line-height: 1.4;
    border-left-width: 4px;
    padding: 18px 24px;
  }

  .callout {
    display: flex;
    gap: 12px;
    align-items: flex-start;
    background: rgba(0,180,216,.07);
    border: 1px solid rgba(0,180,216,.3);
    border-left: 3px solid var(--blue);
    border-radius: 6px;
    padding: 12px 16px;
    font-size: 15px;
    line-height: 1.45;
  }
  .callout .ico { flex: 0 0 auto; font: 700 15px var(--mono); color: var(--blue); }
  .callout.green {
    background: rgba(57,255,20,.05);
    border-color: rgba(57,255,20,.3);
    border-left-color: var(--neon);
  }
  .callout.green .ico { color: var(--neon); }

  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; align-items: start; }
  .terminal pre { padding-top: 40px; }
  .terminal pre::before {
    content: '●  ●  ●     bash — ~/hackpoint';
    position: absolute;
    top: 0; left: 0; right: 0;
    background: var(--bg2);
    border-bottom: 1px solid var(--line);
    font: 11px var(--mono);
    letter-spacing: .08em;
    color: var(--muted);
    padding: 8px 13px;
  }
  .terminal .out-line { font: 14px var(--mono); color: var(--green); margin-top: 12px; }

  .mini-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
  .mini { background: var(--bg2); border: 1px solid var(--line); border-radius: 7px; padding: 13px 15px; }
  .mini .label, .snip .label { font: 700 10px var(--mono); letter-spacing: .12em; color: var(--neon); }
  .mini code, .snip code {
    display: block;
    font-family: var(--mono);
    font-size: 13px;
    color: var(--text);
    background: var(--term);
    border: 1px solid var(--line);
    border-radius: 4px;
    padding: 8px 10px;
    margin: 8px 0;
    white-space: nowrap;
    overflow: hidden;
  }
  .mini p, .snip p { font-size: 13px; color: var(--muted); margin: 0; line-height: 1.35; }

  .flow { display: flex; align-items: stretch; gap: 7px; }
  .flow.short { width: 76%; margin-left: auto; margin-right: auto; }
  .node {
    flex: 1; min-width: 0; text-align: center;
    background: var(--bg2);
    border: 1px solid var(--line);
    border-top: 2px solid var(--green);
    border-radius: 6px;
    padding: 12px 8px;
  }
  .node .n { display: block; font: 700 10px var(--mono); letter-spacing: .12em; color: var(--neon); }
  .node .t { display: block; font: 600 15px var(--mono); color: var(--text); margin-top: 6px; }
  .node .s { display: block; font-size: 12px; color: var(--muted); margin-top: 5px; line-height: 1.3; }
  .arrow { align-self: center; font: 700 18px var(--mono); color: var(--green); }
  .flow-down { text-align: center; font: 700 16px var(--mono); color: var(--green); margin: 7px 0; }

  .net { display: flex; align-items: center; gap: 12px; margin: 14px 0 8px; }
  .net .box {
    flex: 0 0 200px; text-align: center;
    background: var(--bg2);
    border: 1px solid var(--line);
    border-top: 2px solid var(--green);
    border-radius: 6px;
    padding: 10px;
    font: 600 14px var(--mono);
    color: var(--text);
  }
  .net .box span { display: block; font: 12px var(--sans); color: var(--muted); margin-top: 4px; }
  .net .wire { flex: 1; text-align: center; font: 700 13px var(--mono); color: var(--blue); }

  .codes { display: grid; grid-template-columns: repeat(2, 1fr); gap: 7px 16px; }
  .cr { display: flex; gap: 9px; align-items: center; font-size: 14px; }
  .cr b { font: 700 14px var(--mono); color: var(--green); min-width: 32px; }
  .cr.b b { color: var(--blue); }
  .cr.m b { color: var(--muted); }
  .cr.hi { background: rgba(0,180,216,.08); border-radius: 4px; padding: 2px 6px; }

  .snippets { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
  .snip { background: var(--bg2); border: 1px solid var(--line); border-left: 2px solid var(--blue); border-radius: 6px; padding: 11px 14px; }
  .snip code { border: 0; margin: 6px 0; padding: 6px 8px; }

  .lab-flow { display: flex; align-items: center; gap: 12px; }
  .lab-box {
    flex: 1; text-align: center;
    background: var(--bg2);
    border: 1px solid var(--line);
    border-top: 2px solid var(--blue);
    border-radius: 8px;
    padding: 20px 12px;
  }
  .lab-box .ico { font: 700 26px var(--mono); color: var(--neon); }
  .lab-box .t { display: block; font: 600 16px var(--mono); margin-top: 10px; }
  .lab-box .s { display: block; font-size: 13px; color: var(--muted); margin-top: 6px; }

  .path { display: flex; align-items: flex-end; gap: 12px; height: 310px; margin-top: 16px; }
  .stage {
    position: relative; flex: 1;
    border: 1px solid var(--line);
    border-top: 2px solid var(--blue);
    border-radius: 8px 8px 0 0;
    background: linear-gradient(180deg, rgba(0,180,216,.10), rgba(22,27,34,.85));
    padding: 14px;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
  }
  .stage:nth-child(1) { height: 48%; }
  .stage:nth-child(2) { height: 64%; }
  .stage:nth-child(3) { height: 80%; }
  .stage:nth-child(4) { height: 100%; }
  .stage::after { content: '↗'; position: absolute; top: -20px; right: 4px; font: 700 16px var(--mono); color: var(--green); }
  .stage .phase { font: 700 10px var(--mono); letter-spacing: .12em; color: var(--neon); margin-bottom: 8px; }
  .stage ul { margin: 0; padding-left: 16px; font-size: 13px; line-height: 1.45; color: var(--text); }

  .checks { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px 24px; margin: 16px 0 22px; }
  .checks .item { margin: 0; }

  section.cover { padding-top: 58px; }
  .cover-grid { display: grid; grid-template-columns: 1.65fr .75fr; gap: 28px; align-items: center; margin-top: 26px; }
  .cover h1 { font-size: 2.15em; margin: 14px 0 16px; }
  .cover .sub { font-size: 18px; color: var(--muted); max-width: 640px; line-height: 1.5; }
  .prompt { font: 14px var(--mono); color: var(--muted); }
  .prompt .out { color: var(--green); }
  .meta { display: flex; gap: 10px; flex-wrap: wrap; margin-top: 24px; }
  .tag {
    display: inline-block;
    font: 600 11px var(--mono);
    letter-spacing: .1em;
    text-transform: uppercase;
    padding: 5px 11px;
    border: 1px solid var(--line);
    border-radius: 999px;
    color: var(--muted);
    background: rgba(22,27,34,.8);
  }
  .tag.neon { color: var(--neon); border-color: rgba(57,255,20,.4); }
  .tag.blue { color: var(--blue); border-color: rgba(0,180,216,.4); }
  .status-card { background: var(--term); border: 1px solid var(--line); border-radius: 8px; overflow: hidden; box-shadow: 0 12px 30px rgba(0,0,0,.35); }
  .status-card .bar { background: var(--bg2); border-bottom: 1px solid var(--line); padding: 10px 13px; font: 700 10px var(--mono); letter-spacing: .14em; color: var(--muted); }
  .status { padding: 9px 14px; font: 13px var(--mono); color: var(--muted); border-bottom: 1px dashed rgba(48,54,61,.8); }
  .status .ok { color: var(--neon); }
  .cursor { padding: 12px 14px; font: 700 18px var(--mono); color: var(--neon); }

  section.demo .demo-title { font: 700 3em var(--mono); color: var(--neon); letter-spacing: -.03em; margin: 36px 0 30px; }
  .demo-steps { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px 34px; max-width: 940px; }
  .step { display: flex; gap: 12px; font: 15px var(--mono); color: var(--muted); }
  .step b { color: var(--neon); font-weight: 700; }
  .demo-prompt { margin-top: 28px; font: 14px var(--mono); color: var(--muted); }

  section.thanks { text-align: center; }
  .thanks .big-title { font: 700 3em var(--mono); color: var(--neon); letter-spacing: -.03em; margin: 34px 0 10px; }
  .thanks .subtitle { font-size: 20px; color: var(--muted); }
  .thanks .meta { justify-content: center; }
  .ask {
    display: inline-block;
    margin-top: 36px;
    font: 700 22px var(--mono);
    color: var(--text);
    background: var(--bg2);
    border: 1px solid var(--line);
    border-top: 2px solid var(--blue);
    border-radius: 8px;
    padding: 14px 34px;
  }
  .eof { margin-top: 26px; font: 600 11px var(--mono); letter-spacing: .2em; color: var(--muted); }

  .mt1 { margin-top: 12px; }
  .mt2 { margin-top: 20px; }
  .caption { text-align: center; font-size: 14px; color: var(--muted); }
  /* Correccion: en Marp la clase esta en la propia <section> */
  section.thanks .big-title { font: 700 3em var(--mono); color: var(--neon); letter-spacing: -.03em; margin: 22px 0 6px; }
  section.thanks .subtitle { font-size: 20px; color: var(--muted); }
  section.thanks .meta { justify-content: center; }
  section.thanks .ask { margin-top: 24px; }
---

<!-- _class: cover -->

<div class="kicker"><span class="idx">~/hackpoint</span> taller · nivel introductorio</div>

<div class="cover-grid">
<div>
<div class="prompt">$ whoami <span class="out">→ Msc. Danilo Anatoli Mercado Oudalova</span></div>
<h1>Hackea tu propia tienda<br><span class="neon">con OWASP Juice Shop</span></h1>
<p class="sub">Laboratorio de pentesting local con Docker: de la instalación a tus primeros tres retos.</p>
<div class="meta">
<span class="tag neon">Msc. Danilo Anatoli Mercado Oudalova</span>
<span class="tag blue">HackPoint</span>
<span class="tag">demo en vivo</span>
</div>
</div>
<div class="status-card">
<div class="bar">SISTEMA / CHECKLIST</div>
<div class="status"><span class="ok">[ OK ]</span> entorno local</div>
<div class="status"><span class="ok">[ OK ]</span> permisos propios</div>
<div class="status"><span class="ok">[ OK ]</span> puerto solo localhost</div>
<div class="status"><span class="ok">[ OK ]</span> uso educativo</div>
<div class="cursor">&gt; _</div>
</div>
</div>

<!--
Preséntate y deja clara la regla del curso: solo atacamos sistemas propios o con autorización por escrito. Pregunta quién ha usado Docker antes; no es necesario.
-->

---

<div class="kicker"><span class="idx">02</span> misión</div>

## Objetivo

<div class="checks">
<div class="item"><span class="mark">✓</span><span>Montar un <strong>laboratorio local</strong> con Docker.</span></div>
<div class="item"><span class="mark">✓</span><span>Entender Juice Shop y el OWASP Top 10.</span></div>
<div class="item"><span class="mark">✓</span><span>Resolver tres retos de dificultad baja.</span></div>
<div class="item"><span class="mark">✓</span><span>Explicar cada fallo y su corrección.</span></div>
<div class="item"><span class="mark">✓</span><span>Practicar de forma ética y legal.</span></div>
</div>

<div class="quote big">"No basta con explotar un fallo:<br><span class="neon">hay que saber corregirlo</span>."</div>

<!--
Insiste en que el objetivo no es "romper cosas", sino entender por qué se rompen y cómo evitarlo.
-->

---

<div class="kicker"><span class="idx">03</span> definición</div>

## ¿Qué es OWASP Juice Shop?

<div class="cols four mt2">
<div class="card accent"><h3>01</h3><p>Tienda online vulnerable a propósito.</p></div>
<div class="card accent"><h3>02</h3><p>Angular, Node.js y SQLite, como una aplicación real.</p></div>
<div class="card accent"><h3>03</h3><p>Más de 100 retos, de 1 a 6 estrellas.</p></div>
<div class="card accent"><h3>04</h3><p>Detecta solo cuándo resuelves un reto.</p></div>
</div>

<div class="callout green mt2">
<span class="ico">✓</span>
<span>Sirve para practicar riesgos del <strong>OWASP Top 10:2025</strong>, la lista de referencia en seguridad web.</span>
</div>

<!--
OWASP es una fundación sin ánimo de lucro dedicada a la seguridad del software. Las categorías internas de Juice Shop no coinciden una a una con el Top 10.
-->

---

<div class="kicker"><span class="idx">04</span> laboratorio</div>

## Arquitectura del laboratorio

<div class="lab-flow mt2">
<div class="lab-box"><span class="ico">&gt;_</span><span class="t">Navegador</span><span class="s">en tu equipo</span></div>
<div class="arrow">→</div>
<div class="lab-box"><span class="ico">:3000</span><span class="t">127.0.0.1</span><span class="s">solo localhost</span></div>
<div class="arrow">→</div>
<div class="lab-box"><span class="ico">▣</span><span class="t">juice-shop</span><span class="s">Node.js + SQLite</span></div>
</div>

<div class="meta mt2">
<span class="tag blue">bkimminich/juice-shop:v20.5.0</span>
<span class="tag blue">healthcheck</span>
<span class="tag blue">restart: unless-stopped</span>
</div>

<div class="callout mt2">
<span class="ico">!</span>
<span>No hay acceso de entrada desde la red, pero el contenedor <strong>sí puede salir a internet</strong>.</span>
</div>

<!--
Imagen es la plantilla; contenedor es la copia en ejecución. Localhost solo limita quién puede entrar. Para más aislamiento, una máquina virtual.
-->

---

<div class="kicker"><span class="idx">05</span> en vivo</div>

## Demo: instalación y arranque

<div class="two-col mt2">
<div class="card">
<div class="item"><span class="mark">01</span><span>Instalar Docker Desktop (Windows/macOS) o Docker Engine (Linux).</span></div>
<div class="item"><span class="mark">02</span><span>Validar y levantar el laboratorio.</span></div>
<div class="item"><span class="mark">03</span><span>Esperar el estado <strong>healthy</strong>.</span></div>
<div class="item"><span class="mark">04</span><span>Comprobar el puerto en 127.0.0.1.</span></div>
<div class="item"><span class="mark">05</span><span>Abrir http://127.0.0.1:3000</span></div>
</div>
<div class="terminal">

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose logs --tail 40
```

<div class="out-line">127.0.0.1:3000-&gt;3000/tcp (healthy)</div>
</div>
</div>

<!--
Descarga la imagen antes de clase con "docker compose pull" para no depender de la red. Los avisos de ALCHEMY_API_KEY y del puerto 11434 en los logs son normales. Si el puerto está ocupado, usa 127.0.0.1:3001:3000.
-->

---

<div class="kicker"><span class="idx">06</span> reto 1 · ★</div>

## Encontrar el Score Board

<div class="flow mt2">
<div class="node"><span class="n">01</span><span class="t">Observar</span><span class="s">no hay enlace visible</span></div>
<div class="arrow">→</div>
<div class="node"><span class="n">02</span><span class="t">F12</span><span class="s">herramientas de desarrollador</span></div>
<div class="arrow">→</div>
<div class="node"><span class="n">03</span><span class="t">main.js</span><span class="s">Sources / Depurador</span></div>
<div class="arrow">→</div>
<div class="node"><span class="n">04</span><span class="t">Rutas</span><span class="s">buscar la página oculta</span></div>
</div>

<div class="quote big mt2">Ocultar <span class="neon">no es</span> proteger.</div>

<div class="caption mt2">Todo lo que llega al navegador lo puede leer el usuario.</div>

<!--
Da unos minutos antes de revelar la solución: buscar "score-board" en main.js y visitar http://127.0.0.1:3000/#/score-board. Muestra el aviso de retos deshabilitados en Docker.
-->

---

<div class="kicker"><span class="idx">07</span> reto 2 · ★</div>

## DOM XSS en el buscador

```html
<iframe src="javascript:alert(`xss`)">
```

<div class="cols mt2">
<div class="card accent">
<h3>DOM XSS</h3>
<div class="item"><span class="mark">›</span><span>El término buscado se inserta como HTML.</span></div>
<div class="item"><span class="mark">›</span><span>El código se salta el saneado de Angular.</span></div>
<div class="item"><span class="mark">›</span><span>Falla el JavaScript del <strong>navegador</strong>.</span></div>
</div>
<div class="card muted-card">
<h3>XSS reflejado</h3>
<div class="item"><span class="mark">›</span><span>El <em>servidor</em> devuelve el payload.</span></div>
<div class="item"><span class="mark">›</span><span>Reto deshabilitado en Docker (v20.5.0).</span></div>
</div>
</div>

<!--
Antes del payload, busca <b>hola</b> y muestra que sale en negrita. Impacto: un enlace malicioso puede robar el token de sesión de la víctima. El reflejado de Juice Shop está en el seguimiento de pedidos y en Docker el servidor sanea el identificador; no desactives el modo seguro.
-->

---

<div class="kicker"><span class="idx">08</span> reto 3 · ★★</div>

## Inyección SQL en el login

```sql
' OR 1=1--
```

```sql
SELECT * FROM Users WHERE email = '' OR 1=1--' AND password = '...'
```

<div class="mini-grid mt2">
<div class="mini"><div class="label">CIERRE</div><code>'</code><p>Cierra el texto del email.</p></div>
<div class="mini"><div class="label">CONDICIÓN</div><code>OR 1=1</code><p>Siempre es verdadera.</p></div>
<div class="mini"><div class="label">COMENTARIO</div><code>--</code><p>Anula la comprobación de contraseña.</p></div>
</div>

<div class="callout mt2">
<span class="ico">!</span>
<span>Resultado: acceso como <strong>admin@juice-sh.op</strong> sin conocer su contraseña.</span>
</div>

<!--
Escribe primero solo una comilla y revisa el error en la pestaña Network. El payload va en el email; en la contraseña, cualquier cosa. La consulta mostrada está abreviada.
-->

---

<div class="kicker"><span class="idx">09</span> defensa</div>

## Mitigaciones

<div class="snippets mt2">
<div class="snip"><div class="label">SQL INJECTION</div><code>bind: { email, password }</code><p>Consultas parametrizadas en Sequelize.</p></div>
<div class="snip"><div class="label">XSS</div><code>{{ searchValue }}</code><p>Mostrar como texto; no usar bypassSecurityTrustHtml.</p></div>
<div class="snip"><div class="label">DEFENSA EN PROFUNDIDAD</div><code>Content-Security-Policy · HttpOnly</code><p>Limitar el impacto si algo falla.</p></div>
<div class="snip"><div class="label">CONTROL DE ACCESO</div><code>autorización en el servidor</code><p>Nunca confiar en ocultar la interfaz.</p></div>
<div class="snip"><div class="label">CONTRASEÑAS</div><code>Argon2 / bcrypt + 2FA</code><p>Juice Shop usa MD5: no lo imites.</p></div>
</div>

<!--
Relaciona: SQLi y XSS pertenecen a A05 Inyección; el control de acceso a A01; MD5 a A04 Fallos criptográficos. Validar la entrada ayuda, pero no sustituye a parametrizar ni a escapar la salida.
-->

---

<div class="kicker"><span class="idx">10</span> reglas</div>

## Buenas prácticas del laboratorio

<div class="cols mt2">
<div class="card accent">
<h3>✓ Hacer</h3>
<div class="item"><span class="mark">✓</span><span>Atacar solo con autorización.</span></div>
<div class="item"><span class="mark">✓</span><span>Limpiar al terminar.</span></div>
</div>
<div class="card muted-card">
<h3>✕ Evitar</h3>
<div class="item no"><span class="mark">✕</span><span>Exponer la app a internet o a la red local.</span></div>
<div class="item no"><span class="mark">✕</span><span>Usar túneles o redirección de puertos.</span></div>
<div class="item no"><span class="mark">✕</span><span>Usar contraseñas o datos reales.</span></div>
</div>
</div>

<div class="terminal mt2">

```bash
docker compose down -v
```

</div>

<!--
El laboratorio no usa volúmenes. El progreso queda en una cookie del navegador: para empezar de cero, borra también los datos del sitio 127.0.0.1.
-->

---

<div class="kicker"><span class="idx">11</span> resumen</div>

## Conclusiones

<div class="checks">
<div class="item"><span class="mark">✓</span><span>Un archivo Compose da un laboratorio reproducible.</span></div>
<div class="item"><span class="mark">✓</span><span>El código del cliente es visible para el usuario.</span></div>
<div class="item"><span class="mark">✓</span><span>Nunca confíes en los datos de entrada.</span></div>
<div class="item"><span class="mark">✓</span><span>Corregir vale tanto como explotar.</span></div>
<div class="item"><span class="mark">✓</span><span>Documenta prueba, impacto y solución.</span></div>
</div>

<div class="quote big">"Primero entiende, después explota,<br><span class="neon">y siempre propón la corrección</span>."</div>

<!--
Ronda final: cada estudiante explica con sus palabras una vulnerabilidad y su corrección.
-->

---

<!-- _class: thanks -->

<div class="kicker"><span class="idx">EOF</span> recursos / cierre</div>

<div class="big-title">THANKS FOR HACKING!</div>
<div class="subtitle">Tarea: tres retos más de ★ y un mini informe.</div>

<div class="cols mt2">
<div class="card blue"><h3>Proyecto</h3><p>owasp.org/www-project-juice-shop</p></div>
<div class="card blue"><h3>Guía oficial</h3><p>pwning.owasp-juice.shop</p></div>
<div class="card blue"><h3>OWASP Top 10</h3><p>owasp.org/Top10/2025/es</p></div>
<div class="card blue"><h3>Cheat Sheets</h3><p>cheatsheetseries.owasp.org</p></div>
</div>

<div class="meta">
<span class="tag neon">Msc. Danilo Anatoli Mercado Oudalova</span>
<span class="tag blue">HackPoint</span>
</div>

<div class="ask">¿Preguntas?</div>
<div class="eof">[ FIN DEL ARCHIVO ]</div>

<!--
Sugiere Confidential Document, Error Handling y Zero Stars. Recuerda detener el laboratorio antes de salir.
-->
