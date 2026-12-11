# fabriciorj85.github.io
Portifólio de Consultoria em Engenharia Elétrica
<!DOCTYPE html>
<html lang="pt-BR" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fabricio Oecksler | Consultoria em Confiabilidade Elétrica Industrial</title>
<meta name="description" content="Consultoria especializada em padronização elétrica, plano diretor de instalações e automação, mitigação de risco de arco elétrico e visibilidade de produção em tempo real. Mais de 20 anos de vivência em campo.">
<style>
/* Skip artifact shell — fixed styles served beside every artifact.
   Tokens, utilities and components (basecoat 1.0 markup, no CDN); artifacts
   override --accent for their own identity. */
:root {
  color-scheme: light dark;
  --accent: #2563eb;
  --accent-contrast: #ffffff;
  --accent-text: color-mix(in srgb, var(--accent) 72%, #000);
  --bg: #f8f9fb;
  --surface: #ffffff;
  --text: #14171f;
  --text-muted: #5b6472;
  --border: rgba(20, 23, 31, 0.10);
  --radius: 10px;
  --shadow: 0 1px 3px rgba(20, 23, 31, 0.08);
  --space: 16px;
  --success: #0a7a35;
  --danger: #c0262d;
  --warning: #8a5300;
}
/* Theme resolution. Without data-theme the viewer's system preference decides,
   as it always did. With it, the artifact's own choice wins in BOTH directions:
   a page that hardcodes one palette must not be handed the opposite set of
   tokens by the machine it happens to be opened on. The dark values appear
   twice because a media query cannot be folded into a selector list.
   The attribute sits inside :where() so these blocks keep the specificity of a
   bare :root — the page's own <style> is linked after this file and must go on
   overriding any token it wants, exactly as it could before. */
@media (prefers-color-scheme: dark) {
  :root:where(:not([data-theme="light"])) {
    --accent-text: color-mix(in srgb, var(--accent) 78%, #fff);
    --bg: #101318;
    --surface: #181c23;
    --text: #eef1f6;
    --text-muted: #9aa4b2;
    --border: rgba(238, 241, 246, 0.12);
    --shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
    --success: #4ade80;
    --danger: #f87171;
    --warning: #fbbf24;
  }
}
:root:where([data-theme="dark"]) {
  color-scheme: dark;
  --accent-text: color-mix(in srgb, var(--accent) 78%, #fff);
  --bg: #101318;
  --surface: #181c23;
  --text: #eef1f6;
  --text-muted: #9aa4b2;
  --border: rgba(238, 241, 246, 0.12);
  --shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
  --success: #4ade80;
  --danger: #f87171;
  --warning: #fbbf24;
}
:root:where([data-theme="light"]) { color-scheme: light; }
/* Pages generated before the shell had its own components still link the
   basecoat CDN, which reads its own tokens and switches theme only on a
   .dark class. Bridged to the shell's, whatever of it those pages use takes
   the page's accent and follows the declared theme. Its --accent token is a
   hover tint, renamed in its theme as --color-accent; the shell's --accent is
   the brand colour, so the tint is derived from it here. */
:root {
  --background: var(--bg);
  --foreground: var(--text);
  --card: var(--surface);
  --card-foreground: var(--text);
  --popover: var(--surface);
  --popover-foreground: var(--text);
  --primary: var(--accent);
  --primary-foreground: var(--accent-contrast);
  --secondary: color-mix(in srgb, var(--text) 7%, var(--surface));
  --secondary-foreground: var(--text);
  --muted: color-mix(in srgb, var(--text) 5%, var(--surface));
  --muted-foreground: var(--text-muted);
  --color-accent: color-mix(in srgb, var(--accent) 12%, var(--surface));
  --color-accent-foreground: var(--text);
  --destructive: var(--danger);
  --input: var(--border);
  --ring: var(--accent);
}
* { box-sizing: border-box; }
/* The reset the pages were written against: they all linked basecoat, which
   ships Tailwind's. Its components now live here, so the reset does too. */
*, ::before, ::after, ::backdrop { margin: 0; padding: 0; border: 0 solid; }
/* Preflight's rule too: without it a component class that sets display
   (.alert, .card, .btn…) beats the hidden attribute and shows the element. */
[hidden]:where(:not([hidden="until-found"])) { display: none !important; }
.hidden { display: none !important; }
h1, h2, h3, h4, h5, h6 { font-size: inherit; font-weight: inherit; }
a { color: inherit; text-decoration: inherit; }
b, strong { font-weight: bolder; }
ol, ul, menu { list-style: none; }
svg, video, canvas, iframe { display: block; vertical-align: middle; }
button, input, select, textarea { color: inherit; background-color: transparent; border-radius: 0; }
table { border-collapse: collapse; }
hr { height: 0; color: inherit; border-top-width: 1px; }
html, body { margin: 0; padding: 0; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  line-height: 1.55;
  -webkit-font-smoothing: antialiased;
}
img { max-width: 100%; display: block; }

.shell-container { max-width: 1100px; margin: 0 auto; padding: 0 20px; }
.shell-section { padding: calc(var(--space) * 2) 0; }
.shell-grid { display: grid; gap: var(--space); grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); }
.shell-toolbar { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; margin-bottom: var(--space); }
.shell-footer { padding: 24px 0 40px; color: var(--text-muted); font-size: 13px; }

.shell-hero { padding: calc(var(--space) * 3) 0 calc(var(--space) * 2); }
.shell-hero h1 { font-size: clamp(26px, 4vw, 40px); line-height: 1.15; margin: 0 0 10px; text-wrap: balance; }
.shell-hero p { color: var(--text-muted); max-width: 60ch; margin: 0; }

.panel {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: var(--space);
}

.kpi { display: flex; flex-direction: column; gap: 4px; }
.kpi .kpi-value { font-size: clamp(22px, 2.3vw, 28px); font-weight: 650; line-height: 1.1; overflow-wrap: anywhere; font-variant-numeric: tabular-nums; }
.kpi .kpi-label { font-size: 13px; color: var(--text-muted); }
.kpi .kpi-delta { font-size: 12.5px; font-weight: 600; }
.kpi .kpi-delta.up { color: var(--success); }
.kpi .kpi-delta.down { color: var(--danger); }

table.shell-table { border-collapse: collapse; width: 100%; font-size: 14px; }
table.shell-table th {
  text-align: left; font-size: 11.5px; letter-spacing: 0.05em; text-transform: uppercase;
  color: var(--text-muted); font-weight: 600;
}
table.shell-table th, table.shell-table td { padding: 9px 12px 9px 0; border-bottom: 1px solid var(--border); }
table.shell-table td.num, table.shell-table th.num { text-align: right; font-variant-numeric: tabular-nums; }
table.shell-table tbody tr:hover { background: color-mix(in srgb, var(--accent) 6%, transparent); }

.chart-box { width: 100%; min-height: 220px; }
.chart-box svg { width: 100%; height: auto; display: block; }
.chart-legend { display: flex; flex-wrap: wrap; justify-content: center; gap: 6px 16px; margin-top: 12px; font-size: 12.5px; color: var(--text-muted); }
.chart-legend span { display: inline-flex; align-items: center; gap: 6px; }
.chart-legend i { width: 9px; height: 9px; border-radius: 50%; display: inline-block; }
.chart-legend b { color: var(--text); font-weight: 600; font-variant-numeric: tabular-nums; }

.muted { color: var(--text-muted); }
.accent { color: var(--accent-text); }
.shell-badge, .eyebrow {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: 12px; font-weight: 600; padding: 3px 10px; border-radius: 999px;
  background: color-mix(in srgb, var(--accent) 12%, transparent); color: var(--accent-text);
}
/* A pill keeps its content width inside flex and grid columns, which would
   otherwise stretch it across the card; a centred parent still centres it. */
.shell-badge, .eyebrow, .badge { width: fit-content; max-width: 100%; }

@media (prefers-reduced-motion: no-preference) {
  .shell-fade { animation: shell-fade 400ms ease both; }
  @keyframes shell-fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }
}

/* Layout and type utilities: what the pages kept spelling in style="".
   Spacing and type sizes follow Tailwind's scale; there is no Tailwind. */
.row { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; }
.stack { display: flex; flex-direction: column; gap: var(--space); }
.between { justify-content: space-between; }
.grow { flex: 1 1 0; min-width: 0; }
.cols-2, .cols-3, .cols-4, .cols-5 { display: grid; gap: var(--space); grid-template-columns: minmax(0, 1fr); }
@media (min-width: 720px) {
  .cols-2, .cols-4 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .cols-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .cols-5 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
@media (min-width: 1000px) { .cols-4 { grid-template-columns: repeat(4, minmax(0, 1fr)); } }
@media (min-width: 1100px) { .cols-5 { grid-template-columns: repeat(5, minmax(0, 1fr)); } }
.gap-1 { gap: 4px; } .gap-2 { gap: 8px; } .gap-3 { gap: 12px; } .gap-4 { gap: 16px; } .gap-6 { gap: 24px; }
.m-0 { margin: 0; }
.mt-1 { margin-top: 4px; } .mt-2 { margin-top: 8px; } .mt-3 { margin-top: 12px; } .mt-4 { margin-top: 16px; } .mt-6 { margin-top: 24px; }
.mb-1 { margin-bottom: 4px; } .mb-2 { margin-bottom: 8px; } .mb-3 { margin-bottom: 12px; } .mb-4 { margin-bottom: 16px; } .mb-6 { margin-bottom: 24px; }
.p-2 { padding: 8px; } .p-3 { padding: 12px; } .p-4 { padding: 16px; } .p-6 { padding: 24px; }
.text-xs { font-size: 12px; } .text-sm { font-size: 14px; } .text-base { font-size: 16px; }
.text-lg { font-size: 18px; } .text-xl { font-size: 20px; line-height: 1.35; }
.text-2xl { font-size: 24px; line-height: 1.25; } .text-3xl { font-size: 30px; line-height: 1.2; }
.font-medium { font-weight: 500; } .font-semibold { font-weight: 600; } .font-bold { font-weight: 700; }
.text-right { text-align: right; } .text-center { text-align: center; }
.nowrap { white-space: nowrap; }
.truncate { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.mono { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-variant-numeric: tabular-nums; }
.w-full { width: 100%; }
.text-success { color: var(--success); } .text-danger { color: var(--danger); } .text-warning { color: var(--warning); }

/* Components, with basecoat 1.0 markup (variants and sizes are data
   attributes) and the shell tokens, so a page needs neither component CSS
   nor a CSS framework. An older page that also links basecoat gets these
   rules after it, over the same properties. */
button, input, select, textarea { font: inherit; }
input[type="checkbox"], input[type="radio"] { accent-color: var(--accent); }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }

.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 6px;
  height: 36px; padding: 0 14px; border: 1px solid transparent; border-radius: calc(var(--radius) - 2px);
  background: var(--accent); color: var(--accent-contrast);
  font-size: 14px; font-weight: 500; line-height: 1; white-space: nowrap; text-decoration: none; cursor: pointer;
  transition: background-color 150ms ease, border-color 150ms ease, color 150ms ease;
}
.btn:hover { background: color-mix(in srgb, var(--accent) 86%, #000); }
.btn:disabled, .btn[aria-disabled="true"] { opacity: 0.5; pointer-events: none; }
.btn[data-variant="secondary"] { background: color-mix(in srgb, var(--text) 8%, var(--surface)); color: var(--text); }
.btn[data-variant="secondary"]:hover { background: color-mix(in srgb, var(--text) 14%, var(--surface)); }
.btn[data-variant="outline"] { background: var(--surface); color: var(--text); border-color: var(--border); }
.btn[data-variant="ghost"] { background: transparent; color: var(--text); }
.btn[data-variant="outline"]:hover, .btn[data-variant="ghost"]:hover { background: color-mix(in srgb, var(--accent) 10%, var(--surface)); }
.btn[data-variant="destructive"] { background: var(--danger); color: var(--bg); }
.btn[data-variant="destructive"]:hover { background: color-mix(in srgb, var(--danger) 86%, var(--text)); }
.btn[data-variant="link"] { height: auto; padding: 0; background: none; color: var(--accent-text); text-decoration: underline; text-underline-offset: 3px; }
.btn[data-size="sm"] { height: 30px; padding: 0 10px; font-size: 13px; }
.btn[data-size="lg"] { height: 42px; padding: 0 20px; font-size: 15px; }
.btn[data-size="icon"] { width: 36px; padding: 0; }

.badge {
  display: inline-flex; align-items: center; gap: 4px; padding: 2px 8px;
  border: 1px solid transparent; border-radius: 999px; background: var(--accent); color: var(--accent-contrast);
  font-size: 12px; font-weight: 600; line-height: 1.5; white-space: nowrap;
}
.badge[data-variant="secondary"] { background: color-mix(in srgb, var(--text) 8%, var(--surface)); color: var(--text); }
.badge[data-variant="outline"] { background: transparent; color: var(--text); border-color: var(--border); }
.badge[data-variant="destructive"] { background: color-mix(in srgb, var(--danger) 14%, var(--surface)); color: var(--danger); }

.alert {
  display: grid; gap: 4px; padding: 12px 16px; border: 1px solid var(--border); border-radius: var(--radius);
  background: var(--surface); color: var(--text); font-size: 14px;
}
.alert h2, .alert h3 { margin: 0; font-size: 14px; font-weight: 600; }
.alert p, .alert section { margin: 0; color: var(--text-muted); }
.alert[data-variant="destructive"] { border-color: color-mix(in srgb, var(--danger) 45%, var(--border)); background: color-mix(in srgb, var(--danger) 7%, var(--surface)); color: var(--danger); }

.card {
  display: flex; flex-direction: column; gap: 16px; padding: 20px 0;
  border: 1px solid var(--border); border-radius: calc(var(--radius) + 2px);
  background: var(--surface); color: var(--text); box-shadow: var(--shadow);
}
.card > header, .card > section, .card > footer { padding: 0 20px; }
.card > header { display: grid; gap: 4px; }
.card > header h2, .card > header h3 { margin: 0; font-size: 16px; font-weight: 600; line-height: 1.3; }
.card > header p { margin: 0; color: var(--text-muted); font-size: 14px; }
.card > footer { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }

.input {
  width: 100%; min-height: 36px; padding: 6px 12px; border: 1px solid var(--border); border-radius: calc(var(--radius) - 2px);
  background: var(--surface); color: var(--text); font-size: 14px;
}
textarea.input { min-height: 84px; resize: vertical; }
.input::placeholder { color: var(--text-muted); }
.input:focus { outline: none; border-color: var(--accent); box-shadow: 0 0 0 3px color-mix(in srgb, var(--accent) 25%, transparent); }
.field { display: grid; gap: 6px; }
.field label { font-size: 14px; font-weight: 500; }
.field [role="alert"] { color: var(--danger); font-size: 13px; }

dialog.dialog {
  width: min(520px, calc(100vw - 32px)); max-height: calc(100vh - 32px); margin: auto; padding: 0;
  border: 1px solid var(--border); border-radius: calc(var(--radius) + 4px);
  background: var(--surface); color: var(--text); box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
}
dialog.dialog::backdrop { background: rgba(0, 0, 0, 0.5); }
dialog.dialog > div { display: grid; gap: 16px; padding: 24px; }
dialog.dialog header { display: grid; gap: 4px; }
dialog.dialog header h2 { margin: 0; font-size: 18px; font-weight: 600; }
dialog.dialog header p { margin: 0; color: var(--text-muted); font-size: 14px; }
dialog.dialog footer { display: flex; flex-wrap: wrap; justify-content: flex-end; gap: 8px; }

.tabs { display: grid; gap: 12px; }
.tabs > [role="tablist"] {
  display: inline-flex; gap: 4px; width: fit-content; max-width: 100%; padding: 4px; overflow-x: auto;
  border-radius: var(--radius); background: color-mix(in srgb, var(--text) 6%, var(--surface));
}
.tabs [role="tab"] {
  padding: 6px 12px; border: 0; border-radius: calc(var(--radius) - 4px); background: transparent;
  color: var(--text-muted); font-size: 14px; font-weight: 500; white-space: nowrap; cursor: pointer;
}
.tabs [role="tab"][aria-selected="true"] { background: var(--surface); color: var(--text); box-shadow: var(--shadow); }
.tabs [role="tabpanel"][hidden] { display: none; }

.accordion > details { border-bottom: 1px solid var(--border); }
.accordion > details > summary {
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  padding: 14px 0; font-weight: 500; list-style: none; cursor: pointer;
}
.accordion > details > summary::-webkit-details-marker { display: none; }
.accordion > details > summary::after { content: "+"; color: var(--text-muted); font-size: 18px; line-height: 1; }
.accordion > details[open] > summary::after { content: "\2212"; }
.accordion > details > :not(summary) { margin: 0 0 14px; color: var(--text-muted); }

.toaster {
  position: fixed; right: 16px; bottom: 16px; z-index: 50; display: flex; flex-direction: column-reverse; gap: 8px;
  width: min(360px, calc(100vw - 32px)); pointer-events: none;
}
.toaster .toast { pointer-events: auto; transition: opacity 200ms ease, transform 200ms ease; }
.toaster .toast[aria-hidden="true"] { opacity: 0; transform: translateY(8px); }
.toaster .toast-content {
  padding: 12px 14px; border: 1px solid var(--border); border-radius: var(--radius);
  background: var(--surface); color: var(--text); box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12); font-size: 13px;
}
.toaster .toast-content h2 { margin: 0 0 2px; font-size: 14px; font-weight: 600; }
.toaster .toast-content p { margin: 0; color: var(--text-muted); }

/* skipUI building blocks. */
.skip-table-search { max-width: 320px; margin-bottom: 12px; }
.skip-table-wrap { overflow-x: auto; }
table.shell-table th[data-sort] { cursor: pointer; user-select: none; }
table.shell-table th[aria-sort="ascending"]::after { content: " \25B2"; font-size: 9px; }
table.shell-table th[aria-sort="descending"]::after { content: " \25BC"; font-size: 9px; }
table.shell-table td.skip-table-empty { color: var(--text-muted); text-align: center; padding: 24px 0; }
.skip-pager { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; margin-top: 12px; font-size: 13px; color: var(--text-muted); }
.toaster .toast[data-type="success"] .toast-content { border-left: 3px solid var(--success); }
.toaster .toast[data-type="error"] .toast-content { border-left: 3px solid var(--danger); }

</style>
<script>
/* Skip artifact shell — fixed helpers served beside every artifact. */
(function () {
  "use strict";

  var fmt = {
    num: function (v, opts) { return new Intl.NumberFormat("pt-BR", opts || {}).format(v); },
    brl: function (v) { return new Intl.NumberFormat("pt-BR", { style: "currency", currency: "BRL" }).format(v); },
    pct: function (v) { return new Intl.NumberFormat("pt-BR", { style: "percent", maximumFractionDigits: 1 }).format(v); },
    compact: function (v) { return new Intl.NumberFormat("pt-BR", { notation: "compact", maximumFractionDigits: 1 }).format(v); },
    brlCompact: function (v) { return new Intl.NumberFormat("pt-BR", { style: "currency", currency: "BRL", notation: "compact", maximumFractionDigits: 1 }).format(v); }
  };

  // axisLabels formats the five y-axis ticks in the unit the chart declared
  // (percent, BRL or plain numbers), compact so long values never clip, with
  // the fewest decimals that still print every tick exactly (1,5 mi, not 2 mi).
  function axisLabels(format, ticks) {
    function at(digits) {
      var opts = { notation: "compact", maximumFractionDigits: digits };
      if (format === "pct") opts = { style: "percent", maximumFractionDigits: digits };
      else if (format === "brl") opts = { style: "currency", currency: "BRL", notation: "compact", maximumFractionDigits: digits };
      var nf = new Intl.NumberFormat("pt-BR", opts);
      return ticks.map(function (t) { return nf.format(t); });
    }
    for (var digits = 0; digits < 2; digits++) {
      if (at(digits).join("|") === at(digits + 1).join("|")) return at(digits);
    }
    return at(2);
  }

  // yAxisPad formats the ticks and measures the left padding they need from
  // the longest one; drawYAxis then draws the grid and the labels.
  function yAxisPad(format, max) {
    var labels = axisLabels(format, [0, max / 4, max / 2, (max * 3) / 4, max]);
    var longest = labels.reduce(function (m, l) { return Math.max(m, l.length); }, 0);
    return { labels: labels, padL: Math.max(40, Math.round(longest * 6.2) + 14) };
  }
  function drawYAxis(svg, axis, W, padR, padT, plotH) {
    for (var g = 0; g <= 4; g++) {
      var gy = padT + plotH - (plotH * g) / 4;
      svg.appendChild(svgEl("line", { x1: axis.padL, y1: gy, x2: W - padR, y2: gy, stroke: "currentColor", "stroke-opacity": 0.08 }));
      var lbl = svgEl("text", { x: axis.padL - 8, y: gy + 4, "text-anchor": "end", "font-size": 10, fill: mutedColor() });
      lbl.textContent = axis.labels[g];
      svg.appendChild(lbl);
    }
  }

  // xLabelStep: show every k-th category label so labels never overlap, and
  // always the last one (counted back from the end).
  function xLabelStep(labels, step) {
    var longest = labels.reduce(function (m, l) { return Math.max(m, String(l).length); }, 0);
    return Math.max(1, Math.ceil((longest * 6.4 + 8) / Math.max(step, 1)));
  }
  function drawXLabel(svg, text, x, y, W, edgeGuard) {
    var anchor = "middle";
    var half = String(text).length * 3.2;
    if (edgeGuard && x - half < 4) anchor = "start";
    if (edgeGuard && x + half > W - 4) anchor = "end";
    var tx = svgEl("text", { x: x, y: y, "text-anchor": anchor, "font-size": 11, fill: mutedColor() });
    tx.textContent = text;
    svg.appendChild(tx);
  }
  // categoryLines fits a bar's category name in its slot: one line, two lines
  // split at a space, or cut with "…". A bar without its name can't be read, so
  // categories are never skipped; null when the slot is too narrow for that.
  function categoryLines(text, slot) {
    var fit = Math.floor((slot - 6) / 6.4);
    var s = String(text);
    if (fit < 4) return null;
    if (s.length <= fit) return [s];
    var cut = function (t) { return t.length <= fit ? t : t.slice(0, fit - 1).trimEnd() + "…"; };
    var best = -1;
    for (var i = 0; i < s.length; i++) {
      if (s[i] === " " && (best < 0 || Math.abs(s.length / 2 - i) < Math.abs(s.length / 2 - best))) best = i;
    }
    if (best < 0) return [cut(s)];
    return [cut(s.slice(0, best)), cut(s.slice(best + 1))];
  }
  function legend(el, items) {
    var box = document.createElement("div");
    box.className = "chart-legend";
    items.forEach(function (it) {
      var row = document.createElement("span");
      var dot = document.createElement("i");
      dot.style.background = it.color;
      row.appendChild(dot);
      row.appendChild(document.createTextNode((it.label || "") + (it.value ? " " : "")));
      if (it.value) {
        var v = document.createElement("b");
        v.textContent = it.value;
        row.appendChild(v);
      }
      box.appendChild(row);
    });
    resolve(el).appendChild(box);
  }
  var seriesPalette = ["#1baf7a", "#eda100", "#e34948", "#4a3aa7", "#e87ba4", "#0ea5b7"];

  // format accepts a function OR one of the fmt names ("num" | "brl" | "pct").
  // A page's function may return nothing or throw: the chart prints its
  // number instead of taking the rest of the page script down with it.
  function coerceFormat(spec) {
    if (typeof spec === "function") {
      return function (v) {
        try {
          var out = spec(v);
          return out == null ? "" : String(out);
        } catch (e) {
          return fmt.num(v);
        }
      };
    }
    if (typeof spec === "string" && fmt[spec]) return fmt[spec];
    return function (v) { return fmt.num(v); };
  }

  function accent() {
    return getComputedStyle(document.documentElement).getPropertyValue("--accent").trim() || "#2563eb";
  }
  function mutedColor() {
    return getComputedStyle(document.documentElement).getPropertyValue("--text-muted").trim() || "#5b6472";
  }
  function svgEl(tag, attrs) {
    var el = document.createElementNS("http://www.w3.org/2000/svg", tag);
    for (var k in attrs) el.setAttribute(k, attrs[k]);
    return el;
  }
  function frame(el, w, h) {
    var svg = svgEl("svg", { viewBox: "0 0 " + w + " " + h, role: "img" });
    el = resolve(el);
    el.innerHTML = "";
    el.appendChild(svg);
    return svg;
  }

  // maxOf guards the axis scale: empty values would give -Infinity (truthy,
  // so "|| 1" can't catch it) and a non-positive max would flip the chart.
  // finite reads a chart value as a number, 0 when it is not one (NaN,
  // Infinity, a stray string), so one bad value cannot blank the axis.
  function finite(v) {
    var n = +v;
    return isFinite(n) ? n : 0;
  }

  function maxOf(values) {
    var m = values.length ? Math.max.apply(null, values.map(finite)) : 0;
    return m > 0 ? m : 1;
  }

  // labelsFor pads or trims the category names to the n points drawn: pages
  // pass labels and values of different lengths, and one throw here loses
  // every section the page renders after the chart.
  function labelsFor(cfg, n) {
    var out = [];
    for (var i = 0; i < n; i++) out.push(cfg.labels && cfg.labels[i] != null ? String(cfg.labels[i]) : "");
    return out;
  }

  // niceMax rounds the scale up so the four grid steps land on round values
  // (1, 1.5, 2, 2.5, 3, 4, 5, 6 or 8 × 10^k) and the tick labels read exactly.
  function niceMax(max) {
    var raw = max / 4;
    var mag = Math.pow(10, Math.floor(Math.log10(raw)));
    var res = raw / mag;
    var steps = [1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10];
    var nice = steps.filter(function (s) { return s >= res - 1e-9; })[0];
    return nice * mag * 4;
  }

  // bar(el, {labels:[], values:[], color?, format?}) — vertical bar chart.
  function bar(el, cfg) {
    var W = 640, H = 280, padB = 30, padT = 12, padR = 12;
    var max = niceMax(maxOf(cfg.values));
    var axis = yAxisPad(cfg.format, max);
    var svg = frame(el, W, H);
    var n = cfg.values.length;
    var labels = labelsFor(cfg, n);
    var plotW = W - axis.padL - padR;
    var step = plotW / n, bw = Math.min(step * 0.62, 64);
    var names = labels.map(function (l) { return categoryLines(l, step); });
    var named = names.every(Boolean);
    if (named && names.some(function (l) { return l.length > 1; })) padB = 42;
    var plotH = H - padT - padB;
    var color = cfg.color || accent();
    var f = coerceFormat(cfg.format);
    var every = xLabelStep(labels, step);
    drawYAxis(svg, axis, W, padR, padT, plotH);
    cfg.values.forEach(function (v, i) {
      var bh = Math.max(0, (finite(v) / max) * plotH);
      var x = axis.padL + i * step + (step - bw) / 2;
      var y = padT + plotH - bh;
      var r = svgEl("rect", { x: x, y: y, width: bw, height: bh, rx: 4, fill: (cfg.colors && cfg.colors[i]) || color });
      var t = svgEl("title", {});
      t.textContent = labels[i] + ": " + f(v);
      r.appendChild(t);
      svg.appendChild(r);
      if (named) {
        names[i].forEach(function (text, li) {
          drawXLabel(svg, text, x + bw / 2, padT + plotH + 18 + li * 13, W, false);
        });
      } else if ((n - 1 - i) % every === 0) {
        drawXLabel(svg, labels[i], x + bw / 2, H - 10, W, false);
      }
    });
  }

  // line(el, {labels:[], values:[] | series:[{label, values, color?}], color?, format?})
  // — one line, or several series on one scale with a legend under the chart.
  function line(el, cfg) {
    var W = 640, H = 280, padB = 30, padT = 12, padR = 16;
    var series = cfg.series && cfg.series.length
      ? cfg.series
      : [{ label: "", values: cfg.values || [], color: cfg.color }];
    var all = [];
    series.forEach(function (s) { all = all.concat(s.values || []); });
    var max = niceMax(maxOf(all));
    var axis = yAxisPad(cfg.format, max);
    var svg = frame(el, W, H);
    var n = series.reduce(function (m, s) { return Math.max(m, (s.values || []).length); }, 0);
    var labels = labelsFor(cfg, n);
    var plotW = W - axis.padL - padR, plotH = H - padT - padB;
    var f = coerceFormat(cfg.format);
    drawYAxis(svg, axis, W, padR, padT, plotH);
    var xs = labels.map(function (_, i) { return axis.padL + (n === 1 ? plotW / 2 : (plotW * i) / (n - 1)); });
    var every = xLabelStep(labels, n > 1 ? plotW / (n - 1) : plotW);
    labels.forEach(function (label, i) {
      if ((n - 1 - i) % every === 0) drawXLabel(svg, label, xs[i], H - 10, W, true);
    });
    var colors = series.map(function (s, si) {
      return s.color || (si === 0 ? (cfg.color || accent()) : seriesPalette[(si - 1) % seriesPalette.length]);
    });
    series.forEach(function (s, si) {
      var color = colors[si];
      var pts = (s.values || []).map(function (v, i) { return [xs[i], padT + plotH - (finite(v) / max) * plotH]; });
      var d = pts.map(function (p, i) { return (i ? "L" : "M") + p[0].toFixed(1) + " " + p[1].toFixed(1); }).join(" ");
      svg.appendChild(svgEl("path", { d: d, fill: "none", stroke: color, "stroke-width": 2, "stroke-linejoin": "round" }));
      pts.forEach(function (p, i) {
        var c = svgEl("circle", { cx: p[0], cy: p[1], r: 3.5, fill: color });
        var t = svgEl("title", {});
        t.textContent = (s.label ? s.label + " · " : "") + labels[i] + ": " + f(s.values[i]);
        c.appendChild(t);
        svg.appendChild(c);
      });
    });
    if (series.length > 1) {
      legend(el, series.map(function (s, si) { return { label: s.label, color: colors[si] }; }));
    }
  }

  // donut(el, {labels:[], values:[], colors?, format?, center?, centerLabel?, legend?})
  // — donut with a short total in the centre (compact, in the declared unit)
  // and, with legend: true, the labels and shares listed under it.
  function donut(el, cfg) {
    var W = 320, H = 280, cx = W / 2, cy = H / 2, R = 92, r = 58;
    var svg = frame(el, W, H);
    // At 100% of a wide container the donut outgrows the height pages give
    // the box and spills over the next section: keep it at its own size.
    svg.style.maxWidth = W + "px";
    svg.style.margin = "0 auto";
    var values = cfg.values.map(finite);
    var labels = labelsFor(cfg, values.length);
    var sum = values.reduce(function (a, b) { return a + b; }, 0);
    var total = sum || 1;
    var palette = cfg.colors || [accent()].concat(seriesPalette);
    // The hover keeps the full value; the centre has room for a short one.
    var full = coerceFormat(cfg.format);
    var short = typeof cfg.format === "function" ? full : cfg.format === "brl" ? fmt.brlCompact : fmt.compact;
    var a0 = -Math.PI / 2;
    values.forEach(function (v, i) {
      var a1 = a0 + (v / total) * Math.PI * 2;
      var large = a1 - a0 > Math.PI ? 1 : 0;
      var p = ["M", cx + R * Math.cos(a0), cy + R * Math.sin(a0),
        "A", R, R, 0, large, 1, cx + R * Math.cos(a1), cy + R * Math.sin(a1),
        "L", cx + r * Math.cos(a1), cy + r * Math.sin(a1),
        "A", r, r, 0, large, 0, cx + r * Math.cos(a0), cy + r * Math.sin(a0), "Z"].join(" ");
      var path = svgEl("path", { d: p, fill: palette[i % palette.length] });
      var t = svgEl("title", {});
      t.textContent = labels[i] + ": " + full(v) + " (" + fmt.pct(v / total) + ")";
      path.appendChild(t);
      svg.appendChild(path);
      a0 = a1;
    });
    // A share chart has no total worth printing: without its own centre text
    // the caption alone takes the middle.
    var text = cfg.center != null ? String(cfg.center) : (cfg.format === "pct" ? "" : short(sum));
    if (text) {
      var size = text.length > 9 ? 14 : text.length > 7 ? 17 : 20;
      var center = svgEl("text", { x: cx, y: cfg.centerLabel ? cy + 1 : cy + 6, "text-anchor": "middle", "font-size": size, "font-weight": 650, fill: "currentColor" });
      center.textContent = text;
      svg.appendChild(center);
    }
    if (cfg.centerLabel) {
      var cap = svgEl("text", { x: cx, y: text ? cy + 19 : cy + 5, "text-anchor": "middle", "font-size": 11, fill: mutedColor() });
      cap.textContent = cfg.centerLabel;
      svg.appendChild(cap);
    }
    if (cfg.legend) {
      legend(el, labels.map(function (label, i) {
        return { label: label, color: palette[i % palette.length], value: fmt.pct(values[i] / total) };
      }));
    }
  }

  // ---- Page building blocks: what dashboards and small systems kept
  // re-implementing — a searchable sortable table, a KPI row, tabs, toasts,
  // dialogs, saved state and mock data. Every call is opt-in, so a page that
  // brings its own versions keeps them.

  function resolve(target) {
    return typeof target === "string" ? document.querySelector(target) : target;
  }

  function node(tag, className, text) {
    var el = document.createElement(tag);
    if (className) el.className = className;
    if (text != null) el.textContent = text;
    return el;
  }

  function isNumberColumn(col) {
    return col.align === "right" || col.format === "num" || col.format === "brl" || col.format === "pct";
  }

  function cellText(col, row) {
    var value = row[col.key];
    if (value == null) return "";
    return col.format ? coerceFormat(col.format)(value) : String(value);
  }

  function compareValues(a, b) {
    if (typeof a === "number" && typeof b === "number") return a - b;
    return String(a == null ? "" : a).localeCompare(String(b == null ? "" : b), "pt-BR", { numeric: true });
  }

  // table(el, {columns, rows, search?, pageSize?, empty?, onRowClick?}) — a
  // table.shell-table with sortable headers, an optional search box and
  // pager. A column is {key, label, format?, align?, sortable? (true),
  // render?(value, row) returning a Node (data set as text); a returned string
  // is written with innerHTML, so only for fixed markup with no data}. Plain
  // values are always set as text.
  // Returns {setRows, rows}.
  function table(target, cfg) {
    var root = resolve(target);
    var cols = cfg.columns || [];
    var pageSize = cfg.pageSize || 0;
    var state = { rows: (cfg.rows || []).slice(), query: "", key: null, dir: 1, page: 0 };
    root.innerHTML = "";
    if (cfg.search) {
      var search = node("input", "input skip-table-search");
      search.type = "search";
      search.placeholder = typeof cfg.search === "string" ? cfg.search : "Buscar…";
      search.setAttribute("aria-label", search.placeholder);
      search.addEventListener("input", function () {
        state.query = search.value.trim().toLowerCase();
        state.page = 0;
        draw();
      });
      root.appendChild(search);
    }
    var tableEl = node("table", "shell-table");
    var headRow = node("tr");
    var heads = cols.map(function (col) {
      var th = node("th", isNumberColumn(col) ? "num" : "", col.label == null ? col.key : col.label);
      th.scope = "col";
      if (col.sortable !== false) {
        var toggle = function () {
          state.dir = state.key === col.key ? -state.dir : 1;
          state.key = col.key;
          draw();
        };
        th.setAttribute("data-sort", col.key);
        th.tabIndex = 0;
        th.addEventListener("click", toggle);
        th.addEventListener("keydown", function (e) {
          if (e.key === "Enter" || e.key === " ") { e.preventDefault(); toggle(); }
        });
      }
      headRow.appendChild(th);
      return th;
    });
    var thead = node("thead");
    var tbody = node("tbody");
    var wrap = node("div", "skip-table-wrap");
    var pager = node("div", "skip-pager");
    thead.appendChild(headRow);
    tableEl.appendChild(thead);
    tableEl.appendChild(tbody);
    wrap.appendChild(tableEl);
    root.appendChild(wrap);
    if (pageSize) root.appendChild(pager);

    function visibleRows() {
      var rows = state.rows;
      if (state.query) {
        rows = rows.filter(function (row) {
          return cols.some(function (col) { return cellText(col, row).toLowerCase().indexOf(state.query) >= 0; });
        });
      }
      if (state.key) {
        var key = state.key, dir = state.dir;
        rows = rows.slice().sort(function (a, b) { return dir * compareValues(a[key], b[key]); });
      }
      return rows;
    }

    function drawRow(row) {
      var tr = node("tr");
      cols.forEach(function (col) {
        var td = node("td", isNumberColumn(col) ? "num" : "");
        if (!col.render) {
          td.textContent = cellText(col, row);
        } else {
          var content = col.render(row[col.key], row);
          if (content instanceof Node) td.appendChild(content);
          else td.innerHTML = content == null ? "" : String(content);
        }
        tr.appendChild(td);
      });
      // The row stays a row (no role) and takes focus, so a keyboard reaches
      // the same action; keys pressed on a control inside a cell are its own.
      if (cfg.onRowClick) {
        tr.style.cursor = "pointer";
        tr.tabIndex = 0;
        tr.addEventListener("click", function () { cfg.onRowClick(row); });
        tr.addEventListener("keydown", function (e) {
          if (e.target !== tr || (e.key !== "Enter" && e.key !== " ")) return;
          e.preventDefault();
          cfg.onRowClick(row);
        });
      }
      return tr;
    }

    function pagerButton(label, disabled, step) {
      var button = node("button", "btn", label);
      button.type = "button";
      button.setAttribute("data-variant", "outline");
      button.setAttribute("data-size", "sm");
      button.disabled = disabled;
      button.addEventListener("click", function () { state.page += step; draw(); });
      return button;
    }

    function draw() {
      var rows = visibleRows();
      heads.forEach(function (th, i) {
        if (cols[i].key === state.key) th.setAttribute("aria-sort", state.dir > 0 ? "ascending" : "descending");
        else th.removeAttribute("aria-sort");
      });
      var pages = pageSize ? Math.max(1, Math.ceil(rows.length / pageSize)) : 1;
      state.page = Math.min(state.page, pages - 1);
      var shown = pageSize ? rows.slice(state.page * pageSize, (state.page + 1) * pageSize) : rows;
      tbody.innerHTML = "";
      if (!shown.length) {
        var empty = node("td", "skip-table-empty", cfg.empty || "Nenhum registro encontrado.");
        empty.colSpan = cols.length;
        tbody.appendChild(node("tr")).appendChild(empty);
      }
      shown.forEach(function (row) { tbody.appendChild(drawRow(row)); });
      if (!pageSize) return;
      pager.innerHTML = "";
      var from = rows.length ? state.page * pageSize + 1 : 0;
      pager.appendChild(node("span", "", from + "–" + Math.min(rows.length, (state.page + 1) * pageSize) + " de " + rows.length));
      var nav = node("div", "row gap-2");
      nav.appendChild(pagerButton("Anterior", state.page === 0, -1));
      nav.appendChild(pagerButton("Próxima", state.page >= pages - 1, 1));
      pager.appendChild(nav);
    }

    draw();
    return {
      setRows: function (rows) { state.rows = rows.slice(); draw(); },
      rows: visibleRows
    };
  }

  // kpis(el, [{label, value, format?, delta?, hint?}]) — KPI cards in a
  // responsive grid; delta is a fraction (0.12 renders as ▲ 12%).
  function kpis(target, items) {
    var root = resolve(target);
    root.innerHTML = "";
    root.classList.add("shell-grid");
    items.forEach(function (item) {
      var card = node("div", "panel kpi");
      card.appendChild(node("span", "kpi-label", item.label));
      // Large money values go compact ("R$ 27,5 mi"): the full amount does
      // not fit a KPI card at four per row.
      var kpiFormat = item.format === "brl" && Math.abs(item.value) >= 1e6 ? fmt.brlCompact : (item.format ? coerceFormat(item.format) : null);
      card.appendChild(node("span", "kpi-value", kpiFormat ? kpiFormat(item.value) : String(item.value)));
      if (typeof item.delta === "number") {
        var up = item.delta >= 0;
        card.appendChild(node("span", "kpi-delta " + (up ? "up" : "down"), (up ? "▲ " : "▼ ") + fmt.pct(Math.abs(item.delta))));
      }
      if (item.hint) card.appendChild(node("span", "kpi-label", item.hint));
      root.appendChild(card);
    });
  }

  // badge(text, variant?) — a .badge node for table cells and lists;
  // variant is "secondary" | "outline" | "destructive" (default: primary).
  function badge(text, variant) {
    var el = node("span", "badge", text);
    if (variant) el.setAttribute("data-variant", variant);
    return el;
  }

  // tabs(el) — wires one .tabs block: [role=tab] buttons inside
  // [role=tablist], each with aria-controls naming its [role=tabpanel].
  function tabs(target) {
    var root = resolve(target);
    var buttons = Array.prototype.slice.call(root.querySelectorAll('[role="tab"]'));
    function select(chosen) {
      buttons.forEach(function (b) {
        var on = b === chosen;
        b.setAttribute("aria-selected", on ? "true" : "false");
        b.tabIndex = on ? 0 : -1;
        var panel = document.getElementById(b.getAttribute("aria-controls"));
        if (panel) panel.hidden = !on;
      });
    }
    buttons.forEach(function (b, i) {
      b.addEventListener("click", function () { select(b); });
      b.addEventListener("keydown", function (e) {
        var step = e.key === "ArrowRight" ? 1 : e.key === "ArrowLeft" ? -1 : 0;
        if (!step) return;
        var next = buttons[(i + step + buttons.length) % buttons.length];
        next.focus();
        select(next);
      });
    });
    select(buttons.filter(function (b) { return b.getAttribute("aria-selected") === "true"; })[0] || buttons[0]);
  }

  // toast(message, {type?: "success" | "error", title?, duration?}) — a
  // .toast in a shared .toaster at the bottom of the page.
  function toast(message, opts) {
    opts = opts || {};
    var toaster = document.querySelector(".toaster") || document.body.appendChild(node("div", "toaster"));
    var item = node("div", "toast");
    item.setAttribute("role", opts.type === "error" ? "alert" : "status");
    item.setAttribute("aria-hidden", "true");
    if (opts.type) item.setAttribute("data-type", opts.type);
    var content = node("div", "toast-content");
    var section = node("section");
    if (opts.title) section.appendChild(node("h2", "", opts.title));
    section.appendChild(node("p", "", message));
    content.appendChild(section);
    item.appendChild(content);
    toaster.appendChild(item);
    requestAnimationFrame(function () { item.setAttribute("aria-hidden", "false"); });
    setTimeout(function () {
      item.setAttribute("aria-hidden", "true");
      setTimeout(function () { item.remove(); }, 400);
    }, opts.duration || 3000);
  }

  // Dialogs are native <dialog class="dialog">: a [data-dialog-open="id"]
  // anywhere opens one, a [data-dialog-close] inside closes it, and a click on
  // its backdrop closes it too. Plain dialog.showModal()/close() still work.
  document.addEventListener("click", function (e) {
    var target = e.target;
    if (!(target instanceof Element)) return;
    var opener = target.closest("[data-dialog-open]");
    if (opener) {
      var dialog = document.getElementById(opener.getAttribute("data-dialog-open"));
      if (dialog && dialog.showModal && !dialog.open) dialog.showModal();
      return;
    }
    var closer = target.closest("[data-dialog-close]");
    if (closer && closer.closest("dialog")) {
      closer.closest("dialog").close();
      return;
    }
    if (target.tagName === "DIALOG" && target.classList.contains("dialog") && target.open) target.close();
  });

  // store(key, fallback) — JSON state in localStorage that never throws (a
  // private window or a full quota falls back to memory): {get, set, update}.
  function store(key, fallback) {
    var memory;
    // Set while the last write did not reach localStorage: what is stored
    // there is older than memory until a write goes through again.
    var unsaved = false;
    var initial = function () { return fallback === undefined ? undefined : JSON.parse(JSON.stringify(fallback)); };
    function get() {
      if (!unsaved) {
        try {
          var raw = localStorage.getItem(key);
          if (raw != null) return JSON.parse(raw);
        } catch (e) { /* storage unavailable: memory below */ }
      }
      return memory !== undefined ? memory : initial();
    }
    function set(value) {
      memory = value;
      try {
        localStorage.setItem(key, JSON.stringify(value));
        unsaved = false;
      } catch (e) {
        unsaved = true;
      }
      return value;
    }
    return { get: get, set: set, update: function (fn) { return set(fn(get())); } };
  }

  // mock — seeded random data, so a page asks for 90 days of numbers in one
  // line instead of writing them out; the same seed gives the same data.
  var FIRST = ["Ana", "Bruno", "Carla", "Diego", "Eduarda", "Felipe", "Gabriela", "Henrique", "Isabela", "João",
    "Larissa", "Marcos", "Natália", "Otávio", "Paula", "Rafael", "Sofia", "Thiago", "Vanessa", "Lucas"];
  var LAST = ["Silva", "Santos", "Oliveira", "Souza", "Pereira", "Costa", "Rodrigues", "Almeida", "Nascimento", "Lima",
    "Araújo", "Fernandes", "Carvalho", "Gomes", "Martins", "Rocha", "Ribeiro", "Barbosa"];
  var INITIALS = "ABCDEFGHIJLMNOPRSTV".split("");
  var CITIES = ["São Paulo, SP", "Rio de Janeiro, RJ", "Belo Horizonte, MG", "Curitiba, PR", "Porto Alegre, RS",
    "Salvador, BA", "Recife, PE", "Fortaleza, CE", "Brasília, DF", "Goiânia, GO", "Campinas, SP", "Florianópolis, SC",
    "Manaus, AM", "Belém, PA", "Vitória, ES", "Natal, RN"];

  function createMock(seed) {
    var state = seed >>> 0;
    var names = 0;
    function random() {
      state = (state + 0x6d2b79f5) >>> 0;
      var t = state;
      t = Math.imul(t ^ (t >>> 15), t | 1);
      t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
      return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
    }
    function int(min, max) { return min + Math.floor(random() * (max - min + 1)); }
    function pick(list) { return list[Math.floor(random() * list.length)]; }
    var mock = {
      seed: function (value) { state = value >>> 0; names = 0; return mock; },
      random: random,
      int: int,
      float: function (min, max, decimals) {
        var factor = Math.pow(10, decimals == null ? 2 : decimals);
        return Math.round((min + random() * (max - min)) * factor) / factor;
      },
      pick: pick,
      chance: function (p) { return random() < p; },
      // There are 360 first/last pairs. A page that draws until the name is
      // new (do { … } while (used.has(name))) froze the tab past them, so
      // later draws widen the space: a second surname after 200 (6,480), a
      // middle initial after 4,000.
      name: function () {
        names++;
        var middle = names > 4000 ? pick(INITIALS) + ". " : "";
        return pick(FIRST) + " " + middle + (names > 200 ? pick(LAST) + " " : "") + pick(LAST);
      },
      city: function () { return pick(CITIES); },
      // series(n, {start, trend, noise, min, decimals}) — a walk: each value
      // moves by trend (fraction per step) plus up to ±noise of itself.
      series: function (n, opts) {
        opts = opts || {};
        var value = opts.start == null ? 100 : opts.start;
        var factor = Math.pow(10, opts.decimals || 0);
        var out = [];
        for (var i = 0; i < n; i++) {
          out.push(Math.max(opts.min == null ? 0 : opts.min, Math.round(value * factor) / factor));
          value = value * (1 + (opts.trend || 0)) * (1 + (random() * 2 - 1) * (opts.noise == null ? 0.08 : opts.noise));
        }
        return out;
      },
      // dates(n, {end?, step?: "day" | "week" | "month"}) — ISO dates
      // (YYYY-MM-DD), oldest first, ending at end (default: today).
      dates: function (n, opts) {
        opts = opts || {};
        var end = opts.end ? new Date(opts.end) : new Date();
        var out = [];
        for (var i = n - 1; i >= 0; i--) {
          var d = new Date(end.getTime());
          if (opts.step === "month") d.setMonth(d.getMonth() - i);
          else d.setDate(d.getDate() - i * (opts.step === "week" ? 7 : 1));
          out.push(d.toISOString().slice(0, 10));
        }
        return out;
      },
      // rows(n, spec) — n objects; each spec value is a function(i), a list
      // to pick from, or a constant.
      rows: function (n, spec) {
        var out = [];
        for (var i = 0; i < n; i++) {
          var row = {};
          for (var key in spec) {
            var value = spec[key];
            row[key] = typeof value === "function" ? value(i) : Array.isArray(value) ? pick(value) : value;
          }
          out.push(row);
        }
        return out;
      }
    };
    return mock;
  }

  window.skipShell = { fmt: fmt };
  window.skipChart = { bar: bar, line: line, donut: donut };
  window.skipUI = { table: table, kpis: kpis, badge: badge, tabs: tabs, toast: toast };
  window.skipStore = store;
  window.skipMock = createMock(20261022);
})();

</script>
<style>
:root {
--accent: #00A651;
--accent-text: #007a3b;
--accent-contrast: #ffffff;
--navy: #003366;
--navy-deep: #00224a;
--ink: #1a1a1a;
--grey-bg: #f3f5f8;
--line: #dfe5ec;
}
html { scroll-behavior: smooth; }
body {
color: var(--ink);
background: #fff;
font-size: 18px;
line-height: 1.6;
-webkit-font-smoothing: antialiased;
}
h1, h2, h3 { font-weight: 700; color: var(--ink); line-height: 1.2; }
h1 { font-size: 32px; letter-spacing: -0.02em; }
h2 { font-size: 34px; letter-spacing: -0.015em; }
h3 { font-size: 19px; }
@media (min-width: 768px) {
h1 { font-size: 48px; }
h2 { font-size: 40px; }
}
section { padding: 88px 0; position: relative; }
.section-head { max-width: 760px; margin: 0 auto 56px; text-align: center; }
.section-head p { font-size: 18px; color: #4a5560; margin-top: 14px; }
.eyebrow-navy {
display: inline-block;
padding: 6px 14px;
border-radius: 999px;
background: rgba(0,51,102,0.08);
color: var(--navy);
font-size: 13px;
font-weight: 600;
letter-spacing: 0.04em;
text-transform: uppercase;
margin-bottom: 16px;
}
.on-dark .eyebrow-navy { background: rgba(255,255,255,0.12); color: #cfe3f7; }

/* Navbar */
.nav {
position: fixed; top: 0; left: 0; right: 0; z-index: 100;
background: rgba(255,255,255,0.96);
backdrop-filter: blur(8px);
border-bottom: 1px solid var(--line);
transition: box-shadow .25s ease;
}
.nav.scrolled { box-shadow: 0 4px 18px rgba(0,30,70,0.08); }
.nav-inner { height: 70px; display: flex; align-items: center; justify-content: space-between; }
.brand { display: flex; align-items: center; gap: 10px; text-decoration: none; color: var(--navy); font-weight: 700; font-size: 16px; }
.brand-mark {
width: 38px; height: 38px; border-radius: 9px;
background: linear-gradient(135deg, var(--navy), #0059a8);
color: #fff; display: grid; place-items: center; font-size: 15px; font-weight: 700;
}
.nav-links { display: none; gap: 26px; list-style: none; margin: 0; padding: 0; }
.nav-links a { color: #33404d; text-decoration: none; font-size: 15px; font-weight: 500; transition: color .2s; }
.nav-links a:hover, .nav-links a:focus-visible { color: var(--navy); }
.language-switch { display: flex; align-items: center; gap: 4px; }
.language-switch button {
background: transparent; border: 1px solid transparent; border-radius: 7px; padding: 7px 8px;
color: #33404d; font: inherit; font-size: 13px; font-weight: 600; cursor: pointer;
}
.language-switch button:hover, .language-switch button[aria-pressed="true"] {
background: rgba(0,51,102,0.08); border-color: rgba(0,51,102,0.16); color: var(--navy);
}
.language-switch button:focus-visible { outline: 2px solid var(--navy); outline-offset: 2px; }
.nav-toggle {
background: none; border: 1px solid var(--line); border-radius: 8px;
width: 42px; height: 42px; display: grid; place-items: center; cursor: pointer; color: var(--navy);
}
.nav-toggle:focus-visible { outline: 2px solid var(--navy); outline-offset: 2px; }
.mobile-menu {
display: none; position: absolute; top: 70px; left: 0; right: 0;
background: #fff; border-bottom: 1px solid var(--line); padding: 12px 20px 20px;
}
.mobile-menu.open { display: block; }
.mobile-menu a { display: block; padding: 12px 0; color: var(--ink); text-decoration: none; border-bottom: 1px solid var(--line); font-size: 17px; }
@media (min-width: 992px) {
.nav-links { display: flex; }
.nav-toggle { display: none; }
}
@media (max-width: 480px) {
.nav-inner { gap: 6px; }
.brand { gap: 6px; font-size: 14px; white-space: nowrap; }
.brand-mark { width: 34px; height: 34px; }
.language-switch { gap: 1px; }
.language-switch button { padding: 6px 5px; font-size: 12px; }
.nav-toggle { flex: 0 0 38px; width: 38px; height: 38px; }
}

/* Buttons */
.btn-cta {
display: inline-flex; align-items: center; justify-content: center; gap: 10px;
background: var(--accent); color: #fff; border: none; border-radius: 10px;
padding: 16px 26px; font-size: 17px; font-weight: 600; cursor: pointer; text-decoration: none;
box-shadow: 0 8px 20px rgba(0,166,81,0.28); transition: transform .2s, background .2s, box-shadow .2s;
}
.btn-cta:hover { background: #009247; transform: translateY(-2px); box-shadow: 0 12px 26px rgba(0,166,81,0.34); }
.btn-cta:focus-visible { outline: 3px solid #fff; outline-offset: 3px; }
.btn-outline-light {
display: inline-flex; align-items: center; justify-content: center; gap: 10px;
background: transparent; color: #fff; border: 2px solid rgba(255,255,255,0.7); border-radius: 10px;
padding: 14px 24px; font-size: 17px; font-weight: 600; cursor: pointer; text-decoration: none; transition: background .2s, border-color .2s;
}
.btn-outline-light:hover { background: rgba(255,255,255,0.1); border-color: #fff; }
.btn-outline-light:focus-visible { outline: 3px solid #fff; outline-offset: 3px; }

/* Hero */
.hero {
padding: 150px 0 110px;
color: #fff;
background:
linear-gradient(160deg, rgba(0,34,74,0.96) 0%, rgba(0,51,102,0.94) 55%, rgba(0,74,140,0.92) 100%);
overflow: hidden;
}
.hero::before {
content: ""; position: absolute; inset: 0; pointer-events: none;
background-image:
linear-gradient(rgba(255,255,255,0.05) 1px, transparent 1px),
linear-gradient(90deg, rgba(255,255,255,0.05) 1px, transparent 1px);
background-size: 48px 48px;
mask-image: radial-gradient(ellipse at 70% 30%, #000 30%, transparent 75%);
}
.hero .container { position: relative; z-index: 1; }
.hero h1 { color: #fff; max-width: 820px; }
.hero .lead { font-size: 19px; color: #d6e4f2; max-width: 740px; margin-top: 22px; }
.hero-ctas { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 36px; }
.hero-proof {
margin-top: 56px; padding-top: 26px; border-top: 1px solid rgba(255,255,255,0.18);
font-size: 15px; color: #bcd2e8; display: flex; flex-wrap: wrap; gap: 10px 22px; align-items: center;
}
.hero-proof strong { color: #fff; font-weight: 600; }
.hero-pill {
display: inline-flex; align-items: center; gap: 8px; padding: 7px 14px; border-radius: 999px;
background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); font-size: 14px; color: #e4eef8; margin-bottom: 22px;
}
.hero-pill .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--accent); box-shadow: 0 0 8px var(--accent); }
.hero-visual {
margin-top: 56px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px;
}
.hero-stat {
background: rgba(255,255,255,0.07); border: 1px solid rgba(255,255,255,0.14);
border-radius: 14px; padding: 20px 18px;
}
.hero-stat .v { font-size: 30px; font-weight: 700; color: #fff; }
.hero-stat .l { font-size: 14px; color: #bcd2e8; margin-top: 4px; }
@media (min-width: 768px) {
.hero { padding: 180px 0 130px; }
.hero-visual { grid-template-columns: repeat(4, 1fr); }
}

/* Cards */
.card-grid { display: grid; gap: 22px; grid-template-columns: 1fr; }
@media (min-width: 640px) { .card-grid.cols-2 { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 992px) {
.card-grid.cols-3 { grid-template-columns: repeat(3, 1fr); }
.card-grid.cols-4 { grid-template-columns: repeat(4, 1fr); }
}
.x-card {
background: #fff; border: 1px solid var(--line); border-radius: 14px;
padding: 30px 26px; box-shadow: 0 2px 10px rgba(0,30,70,0.04);
transition: transform .25s ease, box-shadow .25s ease, border-color .25s;
display: flex; flex-direction: column; gap: 12px;
}
.x-card:hover { transform: translateY(-4px); box-shadow: 0 14px 30px rgba(0,30,70,0.10); border-color: #c9d6e4; }
.x-card p { color: #4a5560; font-size: 16px; margin: 0; }
.icon-tile {
width: 52px; height: 52px; border-radius: 12px;
background: rgba(0,51,102,0.07); color: var(--navy);
display: grid; place-items: center; flex-shrink: 0;
}
.icon-tile svg { width: 26px; height: 26px; }
.icon-tile.green { background: rgba(0,166,81,0.1); color: #007a3b; }
.grey-section { background: var(--grey-bg); }

/* Metodologia */
.navy-section { background: linear-gradient(160deg, var(--navy-deep), var(--navy)); color: #fff; }
.navy-section h2 { color: #fff; }
.navy-section .section-head p { color: #cfe0f1; }
.steps { display: grid; gap: 22px; grid-template-columns: 1fr; counter-reset: step; }
@media (min-width: 900px) { .steps { grid-template-columns: repeat(3, 1fr); } }
.step {
background: #fff; color: var(--ink); border-radius: 16px; padding: 34px 28px; position: relative;
box-shadow: 0 12px 30px rgba(0,0,0,0.18);
}
.step-num {
width: 46px; height: 46px; border-radius: 50%; background: var(--accent); color: #fff;
display: grid; place-items: center; font-weight: 700; font-size: 18px; margin-bottom: 18px;
}
.step h3 { margin-bottom: 10px; }
.step p { color: #4a5560; font-size: 16px; margin: 0; }
.reinforce {
margin-top: 40px; text-align: center; color: #d6e4f2; font-size: 17px;
display: flex; justify-content: center; align-items: center; gap: 10px; flex-wrap: wrap;
}
.reinforce strong { color: #fff; }

/* Segmentos */
.seg-grid { display: grid; gap: 16px; grid-template-columns: 1fr; }
@media (min-width: 640px) { .seg-grid { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 992px) { .seg-grid { grid-template-columns: repeat(3, 1fr); } }
.seg-item {
display: flex; align-items: center; gap: 16px; background: #fff; border: 1px solid var(--line);
border-radius: 12px; padding: 20px 22px; font-size: 17px; font-weight: 500; color: var(--ink);
transition: border-color .2s, box-shadow .2s;
}
.seg-item:hover { border-color: var(--navy); box-shadow: 0 6px 16px rgba(0,30,70,0.08); }
.seg-item .icon-tile { width: 44px; height: 44px; }
.seg-item .icon-tile svg { width: 22px; height: 22px; }
.seg-caption { margin-top: 22px; text-align: center; color: #4a5560; font-size: 15px; }

/* Sobre */
.about-grid { display: grid; gap: 48px; grid-template-columns: 1fr; align-items: center; }
@media (min-width: 900px) { .about-grid { grid-template-columns: 0.85fr 1.15fr; } }
.about-visual {
background: linear-gradient(150deg, var(--navy) 0%, #00507f 100%);
border-radius: 20px; padding: 44px 32px; color: #fff; position: relative; overflow: hidden;
min-height: 380px; display: flex; flex-direction: column; justify-content: space-between;
}
.about-visual::after {
content: ""; position: absolute; right: -60px; bottom: -60px; width: 260px; height: 260px;
border: 40px solid rgba(255,255,255,0.05); border-radius: 50%;
}
.monogram { font-size: 42px; font-weight: 700; letter-spacing: -0.04em; line-height: 1; }
.about-visual .role { font-size: 15px; color: #cfe0f1; margin-top: 10px; }
.about-tags { display: flex; flex-wrap: wrap; gap: 8px; position: relative; z-index: 1; }
.about-tags span {
padding: 6px 12px; border-radius: 999px; background: rgba(255,255,255,0.12); font-size: 13px; color: #e4eef8;
}
.about-text p { font-size: 17px; color: #33404d; margin: 0 0 18px; }
.differential {
margin-top: 26px; padding: 22px 24px; border-left: 4px solid var(--accent);
background: #f1f8f4; border-radius: 0 12px 12px 0; color: var(--ink); font-size: 17px;
}
.differential strong { color: #0b5a33; }
.contact-row { display: flex; flex-wrap: wrap; gap: 12px 22px; margin-top: 26px; font-size: 16px; }
.contact-row a { color: var(--navy); text-decoration: none; font-weight: 600; display: inline-flex; gap: 8px; align-items: center; }
.contact-row a:hover, .contact-row a:focus-visible { text-decoration: underline; }

/* Cases */
.case-card { display: flex; flex-direction: column; gap: 14px; }
.case-tag {
align-self: flex-start; padding: 5px 12px; border-radius: 999px; font-size: 12px; font-weight: 700;
letter-spacing: 0.05em; text-transform: uppercase;
}
.case-tag.brown { background: rgba(0,51,102,0.09); color: var(--navy); }
.case-tag.green { background: rgba(0,166,81,0.12); color: #007a3b; }
.case-card h3 { font-size: 18px; }
.case-card p { color: #4a5560; font-size: 16px; margin: 0; }
.case-meta { font-size: 14px; color: #6b7682; margin-top: auto; padding-top: 12px; border-top: 1px solid var(--line); }

/* Form */
.form-section {
background: linear-gradient(160deg, var(--navy-deep) 0%, var(--navy) 60%, #005a8f 100%);
color: #fff;
}
.form-section h2 { color: #fff; }
.form-section .section-head p { color: #d1e2f2; }
.form-card {
background: #fff; color: var(--ink); border-radius: 18px; padding: 36px 28px;
max-width: 780px; margin: 0 auto; box-shadow: 0 24px 60px rgba(0,0,0,0.3);
}
@media (min-width: 640px) { .form-card { padding: 46px 44px; } }
.form-grid { display: grid; gap: 18px; grid-template-columns: 1fr; }
@media (min-width: 640px) { .form-grid { grid-template-columns: 1fr 1fr; } .form-grid .full { grid-column: 1 / -1; } }
.field { display: flex; flex-direction: column; gap: 7px; }
.field label { font-size: 15px; font-weight: 600; color: var(--ink); }
.field input, .field select, .field textarea {
font: inherit; font-size: 16px; color: var(--ink); background: #fff;
border: 1px solid #c4cfdb; border-radius: 9px; padding: 12px 14px; width: 100%;
transition: border-color .2s, box-shadow .2s;
}
.field textarea { min-height: 120px; resize: vertical; }
.field input:focus-visible, .field select:focus-visible, .field textarea:focus-visible {
outline: none; border-color: var(--navy); box-shadow: 0 0 0 3px rgba(0,51,102,0.18);
}
.field input:user-invalid, .field select:user-invalid, .field textarea:user-invalid { border-color: #b42318; }
.helper { font-size: 13px; color: #5b6673; }
.form-actions { display: flex; flex-wrap: wrap; gap: 14px; align-items: center; justify-content: space-between; margin-top: 8px; }
.form-actions .btn-cta { width: 100%; }
@media (min-width: 640px) { .form-actions .btn-cta { width: auto; } }
.alt-link { color: var(--navy); font-weight: 600; font-size: 15px; text-decoration: underline; }
.success-box {
display: none; margin-top: 22px; padding: 16px 18px; border-radius: 10px;
background: #ecf9f1; border: 1px solid #b6e6cb; color: #0b5a33; font-size: 15px;
}
.success-box.show { display: block; }
.form-contacts {
margin-top: 34px; display: grid; gap: 14px; grid-template-columns: 1fr; text-align: center;
}
@media (min-width: 640px) { .form-contacts { grid-template-columns: repeat(3, 1fr); } }
.form-contacts a {
color: #fff; text-decoration: none; font-size: 16px; font-weight: 500;
padding: 14px; border: 1px solid rgba(255,255,255,0.2); border-radius: 10px; background: rgba(255,255,255,0.05);
}
.form-contacts a:hover, .form-contacts a:focus-visible { background: rgba(255,255,255,0.12); }

/* Footer */
footer.site-footer { background: #001f3f; color: #b7c8da; padding: 60px 0 36px; font-size: 15px; }
.foot-grid { display: grid; gap: 30px; grid-template-columns: 1fr; }
@media (min-width: 768px) { .foot-grid { grid-template-columns: 2fr 1fr 1fr; } }
.site-footer h4 { color: #fff; font-size: 16px; margin: 0 0 12px; }
.site-footer a { color: #cfe0f1; text-decoration: none; display: block; margin-bottom: 8px; }
.site-footer a:hover, .site-footer a:focus-visible { color: #fff; text-decoration: underline; }
.foot-bottom {
margin-top: 40px; padding-top: 22px; border-top: 1px solid rgba(255,255,255,0.12);
font-size: 14px; color: #8ea6bf;
}

/* WhatsApp float */
.wa-float {
position: fixed; right: 20px; bottom: 20px; z-index: 120;
width: 60px; height: 60px; border-radius: 50%; background: #25d366; color: #fff;
display: grid; place-items: center; box-shadow: 0 10px 24px rgba(0,0,0,0.25);
transition: transform .2s; text-decoration: none;
}
.wa-float:hover { transform: scale(1.07); }
.wa-float:focus-visible { outline: 3px solid var(--navy); outline-offset: 3px; }
.wa-float svg { width: 32px; height: 32px; }

/* Fade in */
.reveal { opacity: 0; transform: translateY(18px); transition: opacity .7s ease, transform .7s ease; }
.reveal.visible { opacity: 1; transform: none; }
@media (prefers-reduced-motion: reduce) {
.reveal { opacity: 1; transform: none; transition: none; }
html { scroll-behavior: auto; }
}
</style>
</head>
<body>

<!-- Navbar -->
<header class="nav" id="nav">
<div class="container nav-inner">
<a href="#inicio" class="brand" aria-label="Fabricio Oecksler, página inicial">
<span class="brand-mark" aria-hidden="true">FO</span>
<span>Fabricio Oecksler</span>
</a>
<ul class="nav-links">
<li><a href="#dores">Desafios da indústria</a></li>
<li><a href="#solucoes">Soluções</a></li>
<li><a href="#metodologia">Metodologia</a></li>
<li><a href="#segmentos">Segmentos</a></li>
<li><a href="#sobre">Sobre</a></li>
<li><a href="#cases">Cases</a></li>
<li><a href="#contato">Contato</a></li>
</ul>
<div class="language-switch" role="group" aria-label="Selecionar idioma">
<button type="button" lang="pt-BR" data-language="pt-BR" aria-label="Português (Brasil)" aria-pressed="true">PT</button>
<button type="button" lang="en" data-language="en" aria-label="Inglês" aria-pressed="false">EN</button>
<button type="button" lang="es" data-language="es" aria-label="Espanhol" aria-pressed="false">ES</button>
</div>
<button class="nav-toggle" id="navToggle" aria-label="Abrir menu de navegação" aria-expanded="false" aria-controls="mobileMenu">
<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
</button>
</div>
<nav class="mobile-menu" id="mobileMenu" aria-label="Menu mobile">
<a href="#dores">Dores</a>
<a href="#solucoes">Soluções</a>
<a href="#metodologia">Metodologia</a>
<a href="#segmentos">Segmentos</a>
<a href="#sobre">Sobre</a>
<a href="#cases">Cases</a>
<a href="#contato">Contato</a>
</nav>
</header>

<main>
<!-- Hero -->
<section class="hero on-dark" id="inicio">
<div class="container">
<span class="hero-pill"><span class="dot" aria-hidden="true"></span>Consultoria em confiabilidade elétrica industrial</span>
<h1>Aumente a confiabilidade elétrica da sua planta e reduza custos operacionais</h1>
<p class="lead">Consultoria especializada em padronização elétrica, plano diretor de instalações e automação, mitigação de risco de arco elétrico e visibilidade de produção em tempo real. Mais de 20 anos de vivência em campo, projetos greenfield e brownfield.</p>
<div class="hero-ctas">
<a href="#contato" class="btn-cta">Fazer cadastro e avaliar meu desafio</a>
<a href="https://wa.me/5547999730140?text=Ol%C3%A1%2C%20Fabricio.%20Gostaria%20de%20avaliar%20um%20desafio%20el%C3%A9trico%20na%20minha%20planta." class="btn-outline-light" target="_blank" rel="noopener" aria-label="Falar com Fabricio no WhatsApp em nova aba">
<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.5 3.5A11.8 11.8 0 0 0 12 0C5.4 0 .1 5.3.1 11.9c0 2.1.5 4.1 1.5 5.9L0 24l6.3-1.6a11.9 11.9 0 0 0 5.7 1.5c6.6 0 11.9-5.3 11.9-11.9 0-3.2-1.2-6.2-3.4-8.5zM12 21.8c-1.8 0-3.5-.5-5-1.4l-.4-.2-3.7 1 1-3.6-.2-.4c-1-1.6-1.5-3.4-1.5-5.3C2.2 6.4 6.5 2.1 12 2.1c2.9 0 5.6 1.1 7.6 3.2a10.6 10.6 0 0 1 3.1 7.6c0 5.5-4.4 9.9-9.7 9.9zm5.4-7.4c-.3-.1-1.7-.8-2-.9-.3-.1-.5-.1-.7.1-.2.3-.8.9-.9 1.1-.2.2-.3.2-.6.1-.3-.1-1.2-.4-2.3-1.4-.9-.8-1.4-1.7-1.6-2-.2-.3 0-.5.1-.6l.4-.5c.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5l-.9-2.2c-.2-.6-.5-.5-.7-.5h-.6c-.2 0-.5.1-.8.4-.3.3-1 1-1 2.5s1.1 2.9 1.2 3.1c.1.2 2.1 3.2 5.1 4.5.7.3 1.3.5 1.7.6.7.2 1.3.2 1.8.1.6-.1 1.7-.7 2-1.4.2-.7.2-1.3.2-1.4-.1-.2-.3-.3-.6-.4z"/></svg>
Falar no WhatsApp
</a>
</div>
<div class="hero-proof">
<span>Siemens • WEG • Schneider Electric</span>
<span aria-hidden="true">|</span>
<span>Etanol, soja, proteína animal, química, cimento e manufatura</span>
</div>
<div class="hero-visual" role="list" aria-label="Indicadores de experiência">
<div class="hero-stat" role="listitem"><div class="v">20+</div><div class="l">anos de vivência em campo</div></div>
<div class="hero-stat" role="listitem"><div class="v">MT/BT</div><div class="l">média e baixa tensão</div></div>
<div class="hero-stat" role="listitem"><div class="v">Greenfield</div><div class="l">e brownfield</div></div>
<div class="hero-stat" role="listitem"><div class="v">TCO</div><div class="l">decisões orientadas a custo total</div></div>
</div>
</div>
</section>

<!-- Dores -->
<section class="grey-section" id="dores">
<div class="container">
<div class="section-head reveal">
<span class="eyebrow-navy">Diagnóstico</span>
<h2>Se algum destes cenários parece familiar, o problema não é falta de esforço — é falta de método</h2>
</div>
<div class="card-grid cols-3">
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="11" cy="11" r="7"/><line x1="21" y1="21" x2="16" y2="16"/></svg></div>
<h3>Não sabe por onde começar</h3>
<p>A instalação elétrica cresceu sem critério ao longo dos anos e hoje ninguém sabe qual é o real estado da planta.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 1v22M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg></div>
<h3>Altos custos de honorários de engenharia tradicional</h3>
<p>Projetos longos, caros e desconectados da realidade operacional da fábrica.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 3.6-7 8-7s8 3 8 7"/></svg></div>
<h3>Engenheiros sem vivência suficiente</h3>
<p>Profissionais com teoria, mas sem prática de campo em plantas reais e em operação.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg></div>
<h3>Altos custos de parada de produção</h3>
<p>Cada minuto de linha parada consome margem que não volta.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 3v18h18"/><path d="M7 15l4-4 3 3 5-6"/></svg></div>
<h3>Dificuldade de priorizar decisões por falta de KPIs corretos</h3>
<p>Investimentos decididos por percepção, não por dado.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 2L3 6v6c0 5 3.8 9.4 9 10 5.2-.6 9-5 9-10V6l-9-4z"/><path d="M9 12l2 2 4-4"/></svg></div>
<h3>Riscos operacionais por falta de padronização</h3>
<p>Elétrica e automação sem padrão geram retrabalho, acidentes e arco elétrico.</p>
</article>
</div>
</div>
</section>

<!-- Soluções -->
<section id="solucoes">
<div class="container">
<div class="section-head reveal">
<span class="eyebrow-navy">Soluções</span>
<h2>Como eu apoio cada um desses desafios</h2>
<p>Soluções construídas a partir de mais de 20 anos de experiência em plantas industriais reais.</p>
</div>
<div class="card-grid cols-4">
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg></div>
<h3>Confiabilidade de instalações elétricas de média e baixa tensão</h3>
<p>Diagnóstico do estado real dos ativos e plano de ação priorizado por criticidade.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="18" height="18" rx="2"/><line x1="3" y1="9" x2="21" y2="9"/><line x1="9" y1="21" x2="9" y2="9"/></svg></div>
<h3>Padronização e plano diretor de instalações elétricas</h3>
<p>Um documento único que orienta expansões, substituições e investimentos dos próximos anos.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="4" y="2" width="16" height="20" rx="2"/><circle cx="9" cy="8" r="1.5"/><circle cx="15" cy="8" r="1.5"/><line x1="8" y1="14" x2="16" y2="14"/><line x1="8" y1="18" x2="16" y2="18"/></svg></div>
<h3>Painéis elétricos de baixa e média tensão</h3>
<p>Especificação, padronização e modernização de quadros, CCMs e painéis de distribuição.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="2" y="3" width="8" height="8" rx="1"/><rect x="14" y="3" width="8" height="8" rx="1"/><rect x="8" y="13" width="8" height="8" rx="1"/><path d="M6 11v2h12v-2"/></svg></div>
<h3>Plano diretor de automação</h3>
<p>Arquitetura de automação coerente com o processo, sem ilhas de automação isoladas.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 2L3 6v6c0 5 3.8 9.4 9 10 5.2-.6 9-5 9-10V6l-9-4z"/><line x1="12" y1="9" x2="12" y2="13"/><circle cx="12" cy="16" r=".5"/></svg></div>
<h3>Plano de mitigação de riscos de arco elétrico</h3>
<p>Avaliação de exposição, estudo e medidas de redução de energia incidente.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 3v18h18"/><path d="M7 14l3-3 3 2 5-6"/></svg></div>
<h3>Redução de custos operacionais com soluções de alta performance elétrica</h3>
<p>Eficiência energética e decisões de CAPEX orientadas a TCO.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="2" y="4" width="20" height="13" rx="2"/><path d="M8 21h8M12 17v4"/><path d="M6 10l3-2 3 3 4-4"/></svg></div>
<h3>Aumento de visibilidade de produção em tempo real</h3>
<p>Dados contextualizados do chão de fábrica para decisão rápida e correta.</p>
</article>
<article class="x-card reveal">
<div class="icon-tile" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><ellipse cx="12" cy="12" rx="4" ry="9"/><line x1="3" y1="12" x2="21" y2="12"/></svg></div>
<h3>Visão 360° aplicada à indústria</h3>
<p>Integração entre elétrica, automação e processo: a decisão deixa de ser isolada e passa a considerar o impacto no resultado da planta.</p>
</article>
</div>
</div>
</section>

<!-- Metodologia -->
<section class="navy-section on-dark" id="metodologia">
<div class="container">
<div class="section-head reveal">
<span class="eyebrow-navy">Processo</span>
<h2>Uma metodologia simples, transparente e sem desperdício de tempo</h2>
</div>
<div class="steps">
<div class="step reveal">
<div class="step-num" aria-hidden="true">1</div>
<h3>Cadastro inicial</h3>
<p>Você descreve a empresa e o desafio proposto em poucos minutos.</p>
</div>
<div class="step reveal">
<div class="step-num" aria-hidden="true">2</div>
<h3>Avaliação de aderência</h3>
<p>Eu retorno com posicionamento claro sobre aderência ou não da consultoria ao seu caso. Sem venda forçada.</p>
</div>
<div class="step reveal">
<div class="step-num" aria-hidden="true">3</div>
<h3>Assessment e plano de consultoria</h3>
<p>Entrevista de assessment inicial e estruturação do plano com concepção, prazo e métricas definidas.</p>
</div>
</div>
<p class="reinforce reveal"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#00A651" stroke-width="2" aria-hidden="true"><path d="M20 6L9 17l-5-5"/></svg> <span>Se o seu caso não for aderente, você recebe essa resposta com transparência.</span></p>
</div>
</section>

<!-- Segmentos -->
<section class="grey-section" id="segmentos">
<div class="container">
<div class="section-head reveal">
<span class="eyebrow-navy">Setores</span>
<h2>Experiência em segmentos industriais diversos</h2>
<p>Atuação em plantas de processo contínuo, com alta exigência de disponibilidade elétrica.</p>
</div>
<div class="seg-grid">
<div class="seg-item reveal"><span class="icon-tile green" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 22V12M12 12C12 7 8 4 4 4c0 5 3 8 8 8zM12 12c0-5 4-8 8-8-0 5-3 8-8 8z"/></svg></span>Usinas de etanol de cana</div>
<div class="seg-item reveal"><span class="icon-tile green" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 22V12M12 12C12 7 8 4 4 4c0 5 3 8 8 8zM12 12c0-5 4-8 8-8-0 5-3 8-8 8z"/></svg></span>Usinas de etanol de milho</div>
<div class="seg-item reveal"><span class="icon-tile green" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="3"/></svg></span>Plantas de esmagamento de soja</div>
<div class="seg-item reveal"><span class="icon-tile green" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 20V10l5 3V10l5 3V6h6v14z"/></svg></span>Indústrias de proteína animal</div>
<div class="seg-item reveal"><span class="icon-tile green" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M9 3h6M10 3v6L4 19a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2l-6-10V3"/></svg></span>Indústrias químicas</div>
<div class="seg-item reveal"><span class="icon-tile green" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 21h18M5 21V9l5 3V9l5 3V5h4v16"/></svg></span>Indústrias cimenteiras</div>
<div class="seg-item reveal"><span class="icon-tile green" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M5 5l2 2M17 17l2 2M5 19l2-2M17 7l2-2"/></svg></span>Manufatura em geral</div>
</div>
<p class="seg-caption reveal">Plantas de grande porte e unidades em expansão, com ou sem parada programada.</p>
</div>
</section>

<!-- Sobre -->
<section id="sobre">
<div class="container">
<div class="about-grid">
<div class="about-visual reveal" aria-hidden="true">
<div>
<div class="monogram">Fabricio Oecksler</div>
<div class="role">Engenheiro Eletricista • Especialista em Sistemas Elétricos</div>
</div>
<div class="about-tags">
<span>Projetos greenfield</span>
<span>Projetos brownfield</span>
<span>Confiabilidade</span>
<span>Arco elétrico</span>
<span>Custo Total de Aquisição - TCO</span>
</div>
</div>
<div class="about-text">
<span class="eyebrow-navy">Sobre</span>
<h2 class="reveal">Mais de 20 anos de campo, projetos e negócios na indústria</h2>
<p class="reveal">Engenheiro Eletricista com especialização em Sistemas de Potência. Iniciei a carreira como Engenheiro de Projetos, atuando em distribuição elétrica, cogeração e proteção de sistemas. Evoluí para a área comercial técnica, com passagens por WEG, Schneider Electric e hoje como Engenheiro de Desenvolvimento de Negócios na Siemens, promovendo estratégias de infraestrutura elétrica inteligente.</p>
<p class="reveal">Ao longo dessa trajetória participei de projetos greenfield e brownfield em usinas de etanol, esmagamento de soja, proteína animal, química, cimento e manufatura — do estudo inicial à entrega em operação.</p>
<div class="differential reveal"><strong>Meu diferencial:</strong> alio a visão de engenharia de campo à visão de negócio. Isso significa decisões de investimento elétrico justificadas por Custo Total de Aquisição - TCO, confiabilidade e impacto real na produção.</div>
<div class="contact-row reveal">
<a href="mailto:fabriciooecksler@gmail.com">fabriciooecksler@gmail.com</a>
<a href="tel:+5547999730140">+55 47 99973-0140</a>
<a href="https://www.linkedin.com/in/fabriciovendas" target="_blank" rel="noopener" aria-label="Perfil do LinkedIn de Fabricio Oecksler, em nova aba">LinkedIn</a>
</div>
</div>
</div>
</div>
</section>

<!-- Cases -->
<section class="grey-section" id="cases">
<div class="container">
<div class="section-head reveal">
<span class="eyebrow-navy">Resultados</span>
<h2>Cases de referência</h2>
<p>Projetos reais de eletrificação e automação em plantas industriais.</p>
</div>
<div class="card-grid cols-3">
<article class="x-card case-card reveal">
<span class="case-tag brown">Brownfield</span>
<h3>Debottlenecking em planta de mineração de minério de ferro</h3>
<p>Atuação como especialista de vendas em soluções de eletrificação Siemens para projeto de aumento de produção.</p>
<div class="case-meta">Mineração • Aumento de capacidade</div>
</article>
<article class="x-card case-card reveal">
<span class="case-tag green">Greenfield</span>
<h3>Usina de etanol de milho no Paraná</h3>
<p>E-Houses equipados com Sivacon S8, painéis de distribuição de baixa tensão (MDBs) e CCMs.</p>
<div class="case-meta">Etanol de milho • E-Houses e MDBs</div>
</article>
<article class="x-card case-card reveal">
<span class="case-tag brown">Brownfield</span>
<h3>Expansão de terminal de grãos em porto</h3>
<p>Orquestração de vendas para entrega de soluções completas em distribuição elétrica e automação.</p>
<div class="case-meta">Terminal portuário • Distribuição e automação</div>
</article>
<article class="x-card case-card reveal">
<span class="case-tag green">Greenfield</span>
<h3>Planta de esmagamento de soja</h3>
<p>Infraestrutura elétrica completa para planta greenfield.</p>
<div class="case-meta">Esmagamento de soja • Infraestrutura completa</div>
</article>
<article class="x-card case-card reveal">
<span class="case-tag brown">Brownfield</span>
<h3>Adição de sistema de cogeração de 37,5 MVA</h3>
<p>João Pinheiro/MG (2016) — turbogerador e sistemas elétricos e de automação para adição de cogeração em usina sucroenergética.</p>
<div class="case-meta">Sucroenergético • 2016 • 37,5 MVA</div>
</article>
</div>
</div>
</section>

<!-- Formulário -->
<section class="form-section on-dark" id="contato">
<div class="container">
<div class="section-head reveal">
<span class="eyebrow-navy">Contato</span>
<h2>Cadastre seu desafio e receba o posicionamento de aderência</h2>
<p>Preencha os campos abaixo. A resposta traz uma avaliação inicial de aderência e os próximos passos.</p>
</div>
<form class="form-card reveal" id="leadForm" novalidate>
<div class="form-grid">
<div class="field">
<label for="f-nome">Nome</label>
<input id="f-nome" name="nome" type="text" autocomplete="name" required placeholder="Ex.: Ricardo Almeida">
<span class="helper">Seu nome completo.</span>
</div>
<div class="field">
<label for="f-email">E-mail</label>
<input id="f-email" name="email" type="email" autocomplete="email" required placeholder="voce@empresa.com.br">
<span class="helper">Usaremos para enviar a avaliação.</span>
</div>
<div class="field">
<label for="f-empresa">Empresa</label>
<input id="f-empresa" name="empresa" type="text" autocomplete="organization" required placeholder="Ex.: Usina Vale Verde S.A.">
<span class="helper">Razão social ou nome fantasia da planta.</span>
</div>
<div class="field">
<label for="f-cargo">Cargo</label>
<input id="f-cargo" name="cargo" type="text" autocomplete="organization-title" required placeholder="Ex.: Gerente de Manutenção">
<span class="helper">Seu cargo atual na operação.</span>
</div>
<div class="field full">
<label for="f-segmento">Segmento industrial</label>
<select id="f-segmento" name="segmento" required>
<option value="">Selecione um segmento</option>
<option>Usinas de etanol de cana</option>
<option>Usinas de etanol de milho</option>
<option>Esmagamento de soja</option>
<option>Proteína animal</option>
<option>Indústria química</option>
<option>Indústria cimenteira</option>
<option>Manufatura em geral</option>
<option>Outro segmento</option>
</select>
<span class="helper">Escolha o setor que mais se aproxima da sua planta.</span>
</div>
<div class="field full">
<label for="f-desafio">Desafio principal</label>
<textarea id="f-desafio" name="desafio" required placeholder="Ex.: Quadros de média tensão com mais de 20 anos, paradas não programadas frequentes e nenhum estudo de arco elétrico atualizado."></textarea>
<span class="helper">Descreva o problema elétrico ou de automação em poucas linhas.</span>
</div>
</div>
<div class="form-actions">
<button type="submit" class="btn-cta" id="submitBtn" aria-describedby="formStatus">Enviar cadastro</button>
<a href="mailto:fabriciooecksler@gmail.com" class="alt-link" id="mailAlt">prefiro enviar por e-mail</a>
</div>
<div class="success-box" id="formStatus" role="status" aria-live="polite">Cadastro preparado! Uma nova aba do WhatsApp foi aberta com seus dados. Responderei com a avaliação de aderência em breve.</div>
</form>
<div class="form-contacts reveal">
<a href="https://wa.me/5547999730140" target="_blank" rel="noopener" aria-label="WhatsApp +55 47 99973-0140 em nova aba">WhatsApp +55 47 99973-0140</a>
<a href="mailto:fabriciooecksler@gmail.com" aria-label="Enviar e-mail para fabriciooecksler@gmail.com">fabriciooecksler@gmail.com</a>
<a href="https://www.linkedin.com/in/fabriciovendas" target="_blank" rel="noopener" aria-label="LinkedIn de Fabricio Oecksler em nova aba">LinkedIn</a>
</div>
</div>
</section>
</main>

<!-- Rodapé -->
<footer class="site-footer">
<div class="container">
<div class="foot-grid">
<div>
<h4>Fabricio Oecksler</h4>
<p style="margin:0;color:#b7c8da;">Engenheiro Eletricista • Consultor em Confiabilidade de Instalações Elétricas Industriais de Média e Baixa Tensão.</p>
</div>
<div>
<h4>Contatos</h4>
<a href="mailto:fabriciooecksler@gmail.com">fabriciooecksler@gmail.com</a>
<a href="tel:+5547999730140">+55 47 99973-0140</a>
<a href="https://www.linkedin.com/in/fabriciovendas" target="_blank" rel="noopener">LinkedIn</a>
</div>
<div>
<h4>Navegação</h4>
<a href="#dores">Dores</a>
<a href="#solucoes">Soluções</a>
<a href="#metodologia">Metodologia</a>
<a href="#cases">Cases</a>
<a href="#contato">Contato</a>
</div>
</div>
<div class="foot-bottom">© 2026 Fabricio Oecksler — Consultoria em Confiabilidade Elétrica Industrial</div>
</div>
</footer>

<!-- WhatsApp flutuante -->
<a href="https://wa.me/5547999730140?text=Ol%C3%A1%2C%20Fabricio.%20Quero%20falar%20sobre%20confiabilidade%20el%C3%A9trica%20na%20minha%20planta." class="wa-float" target="_blank" rel="noopener" aria-label="Conversar no WhatsApp com Fabricio Oecksler, em nova aba">
<svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.5 3.5A11.8 11.8 0 0 0 12 0C5.4 0 .1 5.3.1 11.9c0 2.1.5 4.1 1.5 5.9L0 24l6.3-1.6a11.9 11.9 0 0 0 5.7 1.5c6.6 0 11.9-5.3 11.9-11.9 0-3.2-1.2-6.2-3.4-8.5zM12 21.8c-1.8 0-3.5-.5-5-1.4l-.4-.2-3.7 1 1-3.6-.2-.4c-1-1.6-1.5-3.4-1.5-5.3C2.2 6.4 6.5 2.1 12 2.1c2.9 0 5.6 1.1 7.6 3.2a10.6 10.6 0 0 1 3.1 7.6c0 5.5-4.4 9.9-9.7 9.9zm5.4-7.4c-.3-.1-1.7-.8-2-.9-.3-.1-.5-.1-.7.1-.2.3-.8.9-.9 1.1-.2.2-.3.2-.6.1-.3-.1-1.2-.4-2.3-1.4-.9-.8-1.4-1.7-1.6-2-.2-.3 0-.5.1-.6l.4-.5c.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5l-.9-2.2c-.2-.6-.5-.5-.7-.5h-.6c-.2 0-.5.1-.8.4-.3.3-1 1-1 2.5s1.1 2.9 1.2 3.1c.1.2 2.1 3.2 5.1 4.5.7.3 1.3.5 1.7.6.7.2 1.3.2 1.8.1.6-.1 1.7-.7 2-1.4.2-.7.2-1.3.2-1.4-.1-.2-.3-.3-.6-.4z"/></svg>
</a>

<script>
(function () {
var languages = {
  "pt-BR": {
    index: 0, title: "Fabricio Oecksler | Consultoria em Confiabilidade Elétrica Industrial",
    description: "Consultoria especializada em padronização elétrica, plano diretor de instalações e automação, mitigação de risco de arco elétrico e visibilidade de produção em tempo real. Mais de 20 anos de vivência em campo.",
    menu: "Menu mobile", group: "Selecionar idioma", open: "Abrir menu de navegação", close: "Fechar menu de navegação",
    greeting: "Olá, Fabricio! Quero avaliar meu desafio.", toast: "Cadastro preparado para envio pelo WhatsApp.", toastTitle: "Tudo certo",
    subject: "Avaliação de desafio elétrico", name: "Nome", email: "E-mail", company: "Empresa", role: "Cargo",
    segment: "Segmento", challenge: "Desafio principal"
  },
  en: {
    index: 1, title: "Fabricio Oecksler | Industrial Electrical Reliability Consulting",
    description: "Consulting in electrical standardization, electrical and automation master plans, arc-flash risk mitigation, and real-time production visibility. Over 20 years of hands-on experience.",
    menu: "Mobile menu", group: "Select language", open: "Open navigation menu", close: "Close navigation menu",
    greeting: "Hello, Fabricio! I would like to discuss my challenge.", toast: "Your details are ready to send via WhatsApp.", toastTitle: "All set",
    subject: "Electrical challenge assessment", name: "Name", email: "Email", company: "Company", role: "Job title",
    segment: "Industry", challenge: "Main challenge"
  },
  es: {
    index: 2, title: "Fabricio Oecksler | Consultoría en Confiabilidad Eléctrica Industrial",
    description: "Consultoría especializada en estandarización eléctrica, plan maestro de instalaciones y automatización, mitigación del riesgo de arco eléctrico y visibilidad de la producción en tiempo real. Más de 20 años de experiencia en campo.",
    menu: "Menú móvil", group: "Seleccionar idioma", open: "Abrir menú de navegación", close: "Cerrar menú de navegación",
    greeting: "¡Hola, Fabricio! Quiero evaluar mi desafío.", toast: "El registro está listo para enviarse por WhatsApp.", toastTitle: "Todo listo",
    subject: "Evaluación de desafío eléctrico", name: "Nombre", email: "Correo electrónico", company: "Empresa", role: "Cargo",
    segment: "Sector", challenge: "Desafío principal"
  }
};
var copy = {
  "Fabricio Oecksler, página inicial": ["Fabricio Oecksler, página inicial", "Fabricio Oecksler, home page", "Fabricio Oecksler, página de inicio"],
  "Desafios da indústria": ["Desafios da indústria", "Industry challenges", "Desafíos de la industria"],
  "Soluções": ["Soluções", "Solutions", "Soluciones"],
  "Metodologia": ["Metodologia", "Methodology", "Metodología"],
  "Segmentos": ["Segmentos", "Industries", "Sectores"],
  "Sobre": ["Sobre", "About", "Acerca de"],
  "Cases": ["Cases", "Case studies", "Casos"],
  "Contato": ["Contato", "Contact", "Contacto"],
  "Abrir menu de navegação": ["Abrir menu de navegação", "Open navigation menu", "Abrir menú de navegación"],
  "Dores": ["Dores", "Challenges", "Desafíos"],
  "Consultoria em confiabilidade elétrica industrial": ["Consultoria em confiabilidade elétrica industrial", "Industrial electrical reliability consulting", "Consultoría en confiabilidad eléctrica industrial"],
  "Aumente a confiabilidade elétrica da sua planta e reduza custos operacionais": ["Aumente a confiabilidade elétrica da sua planta e reduza custos operacionais", "Improve your plant's electrical reliability and reduce operating costs", "Aumente la confiabilidad eléctrica de su planta y reduzca los costos operativos"],
  "Consultoria especializada em padronização elétrica, plano diretor de instalações e automação, mitigação de risco de arco elétrico e visibilidade de produção em tempo real. Mais de 20 anos de vivência em campo, projetos greenfield e brownfield.": ["Consultoria especializada em padronização elétrica, plano diretor de instalações e automação, mitigação de risco de arco elétrico e visibilidade de produção em tempo real. Mais de 20 anos de vivência em campo, projetos greenfield e brownfield.", "Consulting in electrical standardization, electrical and automation master plans, arc-flash risk mitigation, and real-time production visibility. Over 20 years of hands-on experience in greenfield and brownfield projects.", "Consultoría especializada en estandarización eléctrica, planes maestros de instalaciones y automatización, mitigación del riesgo de arco eléctrico y visibilidad de la producción en tiempo real. Más de 20 años de experiencia en proyectos greenfield y brownfield."],
  "Fazer cadastro e avaliar meu desafio": ["Fazer cadastro e avaliar meu desafio", "Submit my details and assess my challenge", "Registrarme y evaluar mi desafío"],
  "Falar com Fabricio no WhatsApp em nova aba": ["Falar com Fabricio no WhatsApp em nova aba", "Contact Fabricio on WhatsApp in a new tab", "Contactar a Fabricio por WhatsApp en una nueva pestaña"],
  "Falar no WhatsApp": ["Falar no WhatsApp", "Chat on WhatsApp", "Hablar por WhatsApp"],
  "Siemens • WEG • Schneider Electric": ["Siemens • WEG • Schneider Electric", "Siemens • WEG • Schneider Electric", "Siemens • WEG • Schneider Electric"],
  "Etanol, soja, proteína animal, química, cimento e manufatura": ["Etanol, soja, proteína animal, química, cimento e manufatura", "Ethanol, soy, animal protein, chemicals, cement, and manufacturing", "Etanol, soja, proteína animal, química, cemento y manufactura"],
  "Indicadores de experiência": ["Indicadores de experiência", "Experience highlights", "Indicadores de experiencia"],
  "anos de vivência em campo": ["anos de vivência em campo", "years of hands-on experience", "años de experiencia en campo"],
  "média e baixa tensão": ["média e baixa tensão", "medium and low voltage", "media y baja tensión"],
  "e brownfield": ["e brownfield", "and brownfield", "y brownfield"],
  "decisões orientadas a custo total": ["decisões orientadas a custo total", "decisions guided by total cost", "decisiones orientadas al costo total"],
  "Diagnóstico": ["Diagnóstico", "Assessment", "Diagnóstico"],
  "Se algum destes cenários parece familiar, o problema não é falta de esforço — é falta de método": ["Se algum destes cenários parece familiar, o problema não é falta de esforço — é falta de método", "If any of these scenarios feels familiar, the problem isn't a lack of effort—it's a lack of method", "Si alguno de estos escenarios le resulta familiar, el problema no es la falta de esfuerzo, sino la falta de método"],
  "Não sabe por onde começar": ["Não sabe por onde começar", "Not sure where to start", "No sabe por dónde empezar"],
  "A instalação elétrica cresceu sem critério ao longo dos anos e hoje ninguém sabe qual é o real estado da planta.": ["A instalação elétrica cresceu sem critério ao longo dos anos e hoje ninguém sabe qual é o real estado da planta.", "The electrical installation grew without a plan over the years, and no one knows the plant's actual condition today.", "La instalación eléctrica creció sin planificación y hoy nadie conoce el estado real de la planta."],
  "Altos custos de honorários de engenharia tradicional": ["Altos custos de honorários de engenharia tradicional", "High traditional engineering fees", "Altos costos de los honorarios de ingeniería tradicional"],
  "Projetos longos, caros e desconectados da realidade operacional da fábrica.": ["Projetos longos, caros e desconectados da realidade operacional da fábrica.", "Projects that are lengthy, expensive, and disconnected from the factory's operational reality.", "Proyectos largos, costosos y desconectados de la realidad operativa de la planta."],
  "Engenheiros sem vivência suficiente": ["Engenheiros sem vivência suficiente", "Engineers without enough hands-on experience", "Ingenieros sin suficiente experiencia práctica"],
  "Profissionais com teoria, mas sem prática de campo em plantas reais e em operação.": ["Profissionais com teoria, mas sem prática de campo em plantas reais e em operação.", "Professionals with theoretical knowledge but no field experience in real, operating plants.", "Profesionales con conocimientos teóricos, pero sin experiencia en plantas reales en operación."],
  "Altos custos de parada de produção": ["Altos custos de parada de produção", "High production downtime costs", "Altos costos por paradas de producción"],
  "Cada minuto de linha parada consome margem que não volta.": ["Cada minuto de linha parada consome margem que não volta.", "Every minute of line downtime consumes margin that cannot be recovered.", "Cada minuto de línea parada consume un margen que no se recupera."],
  "Dificuldade de priorizar decisões por falta de KPIs corretos": ["Dificuldade de priorizar decisões por falta de KPIs corretos", "Difficulty prioritizing decisions without the right KPIs", "Dificultad para priorizar decisiones por falta de los KPI adecuados"],
  "Investimentos decididos por percepção, não por dado.": ["Investimentos decididos por percepção, não por dado.", "Investments driven by perception, not data.", "Inversiones decididas por percepción, no por datos."],
  "Riscos operacionais por falta de padronização": ["Riscos operacionais por falta de padronização", "Operational risks caused by a lack of standardization", "Riesgos operativos por falta de estandarización"],
  "Elétrica e automação sem padrão geram retrabalho, acidentes e arco elétrico.": ["Elétrica e automação sem padrão geram retrabalho, acidentes e arco elétrico.", "Unstandardized electrical and automation systems lead to rework, accidents, and arc-flash hazards.", "La falta de estándares eléctricos y de automatización genera retrabajo, accidentes y arco eléctrico."],
  "Como eu apoio cada um desses desafios": ["Como eu apoio cada um desses desafios", "How I help address these challenges", "Cómo ayudo a resolver estos desafíos"],
  "Soluções construídas a partir de mais de 20 anos de experiência em plantas industriais reais.": ["Soluções construídas a partir de mais de 20 anos de experiência em plantas industriais reais.", "Solutions built on more than 20 years of experience in real industrial plants.", "Soluciones basadas en más de 20 años de experiencia en plantas industriales reales."],
  "Confiabilidade de instalações elétricas de média e baixa tensão": ["Confiabilidade de instalações elétricas de média e baixa tensão", "Reliability of medium- and low-voltage electrical installations", "Confiabilidad de instalaciones eléctricas de media y baja tensión"],
  "Diagnóstico do estado real dos ativos e plano de ação priorizado por criticidade.": ["Diagnóstico do estado real dos ativos e plano de ação priorizado por criticidade.", "Assessment of actual asset condition and an action plan prioritized by criticality.", "Diagnóstico del estado real de los activos y plan de acción priorizado según criticidad."],
  "Padronização e plano diretor de instalações elétricas": ["Padronização e plano diretor de instalações elétricas", "Electrical installation standards and master plan", "Estandarización y plan maestro de instalaciones eléctricas"],
  "Um documento único que orienta expansões, substituições e investimentos dos próximos anos.": ["Um documento único que orienta expansões, substituições e investimentos dos próximos anos.", "A single document guiding expansions, replacements, and investments for the years ahead.", "Un documento único que guía las ampliaciones, sustituciones e inversiones de los próximos años."],
  "Painéis elétricos de baixa e média tensão": ["Painéis elétricos de baixa e média tensão", "Low- and medium-voltage electrical panels", "Tableros eléctricos de baja y media tensión"],
  "Especificação, padronização e modernização de quadros, CCMs e painéis de distribuição.": ["Especificação, padronização e modernização de quadros, CCMs e painéis de distribuição.", "Specification, standardization, and modernization of switchboards, motor control centers, and distribution panels.", "Especificación, estandarización y modernización de cuadros, centros de control de motores y tableros de distribución."],
  "Plano diretor de automação": ["Plano diretor de automação", "Automation master plan", "Plan maestro de automatización"],
  "Arquitetura de automação coerente com o processo, sem ilhas de automação isoladas.": ["Arquitetura de automação coerente com o processo, sem ilhas de automação isoladas.", "An automation architecture aligned with the process, without isolated automation islands.", "Arquitectura de automatización coherente con el proceso, sin islas de automatización aisladas."],
  "Plano de mitigação de riscos de arco elétrico": ["Plano de mitigação de riscos de arco elétrico", "Arc-flash risk mitigation plan", "Plan de mitigación de riesgos de arco eléctrico"],
  "Avaliação de exposição, estudo e medidas de redução de energia incidente.": ["Avaliação de exposição, estudo e medidas de redução de energia incidente.", "Exposure assessment, studies, and measures to reduce incident energy.", "Evaluación de exposición, estudio y medidas para reducir la energía incidente."],
  "Redução de custos operacionais com soluções de alta performance elétrica": ["Redução de custos operacionais com soluções de alta performance elétrica", "Lower operating costs through high-performance electrical solutions", "Reducción de costos operativos con soluciones eléctricas de alto rendimiento"],
  "Eficiência energética e decisões de CAPEX orientadas a TCO.": ["Eficiência energética e decisões de CAPEX orientadas a TCO.", "Energy efficiency and CAPEX decisions guided by TCO.", "Eficiencia energética y decisiones de CAPEX orientadas al TCO."],
  "Aumento de visibilidade de produção em tempo real": ["Aumento de visibilidade de produção em tempo real", "Greater real-time production visibility", "Mayor visibilidad de la producción en tiempo real"],
  "Dados contextualizados do chão de fábrica para decisão rápida e correta.": ["Dados contextualizados do chão de fábrica para decisão rápida e correta.", "Contextualized shop-floor data for fast, informed decisions.", "Datos contextualizados de planta para tomar decisiones rápidas y acertadas."],
  "Visão 360° aplicada à indústria": ["Visão 360° aplicada à indústria", "A 360° view of industry", "Visión 360° aplicada a la industria"],
  "Integração entre elétrica, automação e processo: a decisão deixa de ser isolada e passa a considerar o impacto no resultado da planta.": ["Integração entre elétrica, automação e processo: a decisão deixa de ser isolada e passa a considerar o impacto no resultado da planta.", "Integrating electrical systems, automation, and process operations so decisions account for their impact on plant performance.", "Integración de los sistemas eléctricos, la automatización y el proceso para que las decisiones consideren su impacto en los resultados de la planta."],
  "Processo": ["Processo", "Process", "Proceso"],
  "Uma metodologia simples, transparente e sem desperdício de tempo": ["Uma metodologia simples, transparente e sem desperdício de tempo", "A simple, transparent methodology that respects your time", "Una metodología sencilla y transparente, sin perder tiempo"],
  "Cadastro inicial": ["Cadastro inicial", "Initial inquiry", "Registro inicial"],
  "Você descreve a empresa e o desafio proposto em poucos minutos.": ["Você descreve a empresa e o desafio proposto em poucos minutos.", "Describe your company and challenge in just a few minutes.", "Describa la empresa y el desafío en pocos minutos."],
  "Avaliação de aderência": ["Avaliação de aderência", "Fit assessment", "Evaluación de adecuación"],
  "Eu retorno com posicionamento claro sobre aderência ou não da consultoria ao seu caso. Sem venda forçada.": ["Eu retorno com posicionamento claro sobre aderência ou não da consultoria ao seu caso. Sem venda forçada.", "I will clearly explain whether the consulting service is a fit for your situation. No hard sell.", "Le responderé con claridad si la consultoría se ajusta a su caso. Sin presión de venta."],
  "Assessment e plano de consultoria": ["Assessment e plano de consultoria", "Assessment and consulting plan", "Evaluación y plan de consultoría"],
  "Entrevista de assessment inicial e estruturação do plano com concepção, prazo e métricas definidas.": ["Entrevista de assessment inicial e estruturação do plano com concepção, prazo e métricas definidas.", "An initial assessment interview and a structured plan with a defined scope, timeline, and metrics.", "Entrevista inicial de evaluación y estructuración del plan con alcance, plazo e indicadores definidos."],
  "Se o seu caso não for aderente, você recebe essa resposta com transparência.": ["Se o seu caso não for aderente, você recebe essa resposta com transparência.", "If your situation isn't a fit, you'll receive a clear and transparent response.", "Si su caso no se ajusta, recibirá una respuesta con transparencia"],  
  "Setores": ["Setores", "Industries", "Sectores"],
  "Experiência em segmentos industriais diversos": ["Experiência em segmentos industriais diversos", "Experience across diverse industrial sectors", "Experiencia en diversos sectores industriales"],
  "Atuação em plantas de processo contínuo, com alta exigência de disponibilidade elétrica.": ["Atuação em plantas de processo contínuo, com alta exigência de disponibilidade elétrica.", "Work in continuous-process plants with demanding electrical availability requirements.", "Experiencia en plantas de proceso continuo con altas exigencias de disponibilidad eléctrica."],
  "Usinas de etanol de cana": ["Usinas de etanol de cana", "Sugarcane ethanol plants", "Plantas de etanol de caña"],
  "Usinas de etanol de milho": ["Usinas de etanol de milho", "Corn ethanol plants", "Plantas de etanol de maíz"],
  "Plantas de esmagamento de soja": ["Plantas de esmagamento de soja", "Soybean crushing plants", "Plantas de procesamiento de soja"],
  "Indústrias de proteína animal": ["Indústrias de proteína animal", "Animal protein industries", "Industrias de proteína animal"],
  "Indústrias químicas": ["Indústrias químicas", "Chemical industries", "Industrias químicas"],
  "Indústrias cimenteiras": ["Indústrias cimenteiras", "Cement plants", "Industrias cementeras"],
  "Manufatura em geral": ["Manufatura em geral", "General manufacturing", "Manufactura en general"],
  "Plantas de grande porte e unidades em expansão, com ou sem parada programada.": ["Plantas de grande porte e unidades em expansão, com ou sem parada programada.", "Large-scale plants and expanding facilities, with or without a scheduled shutdown.", "Plantas de gran tamaño y unidades en expansión, con o sin parada programada."],
  "Engenheiro Eletricista • Especialista em Sistemas Elétricos": ["Engenheiro Eletricista • Especialista em Sistemas Elétricos", "Electrical Engineer • Electrical Systems Specialist", "Ingeniero Electricista • Especialista en Sistemas Eléctricos"],
  "Projetos greenfield": ["Projetos greenfield", "Greenfield projects", "Proyectos greenfield"],
  "Projetos brownfield": ["Projetos brownfield", "Brownfield projects", "Proyectos brownfield"],
  "Confiabilidade": ["Confiabilidade", "Reliability", "Confiabilidad"],
  "Arco elétrico": ["Arco elétrico", "Arc flash", "Arco eléctrico"],
  "Custo Total de Aquisição - TCO": ["Custo Total de Aquisição - TCO", "Total Cost of Ownership (TCO)", "Costo Total de Propiedad (TCO)"],
  "Mais de 20 anos de campo, projetos e negócios na indústria": ["Mais de 20 anos de campo, projetos e negócios na indústria", "Over 20 years in industrial fieldwork, projects, and business", "Más de 20 años de experiencia en campo, proyectos y negocios industriales"],
  "Engenheiro Eletricista com especialização em Sistemas de Potência. Iniciei a carreira como Engenheiro de Projetos, atuando em distribuição elétrica, cogeração e proteção de sistemas. Evoluí para a área comercial técnica, com passagens por WEG, Schneider Electric e hoje como Engenheiro de Desenvolvimento de Negócios na Siemens, promovendo estratégias de infraestrutura elétrica inteligente.": ["Engenheiro Eletricista com especialização em Sistemas de Potência. Iniciei a carreira como Engenheiro de Projetos, atuando em distribuição elétrica, cogeração e proteção de sistemas. Evoluí para a área comercial técnica, com passagens por WEG, Schneider Electric e hoje como Engenheiro de Desenvolvimento de Negócios na Siemens, promovendo estratégias de infraestrutura elétrica inteligente.", "I am an Electrical Engineer specializing in Power Systems. I began my career as a Project Engineer, working in power distribution, cogeneration, and system protection. I moved into technical sales, working at WEG and Schneider Electric, and now serve as a Business Development Engineer at Siemens, advancing intelligent electrical infrastructure strategies.", "Soy Ingeniero Electricista especializado en Sistemas de Potencia. Comencé mi carrera como Ingeniero de Proyectos, trabajando en distribución eléctrica, cogeneración y protección de sistemas. Luego pasé al área comercial técnica, con experiencia en WEG y Schneider Electric, y actualmente soy Ingeniero de Desarrollo de Negocios en Siemens, impulsando estrategias de infraestructura eléctrica inteligente."],
  "Ao longo dessa trajetória participei de projetos greenfield e brownfield em usinas de etanol, esmagamento de soja, proteína animal, química, cimento e manufatura — do estudo inicial à entrega em operação.": ["Ao longo dessa trajetória participei de projetos greenfield e brownfield em usinas de etanol, esmagamento de soja, proteína animal, química, cimento e manufatura — do estudo inicial à entrega em operação.", "Throughout my career, I have contributed to greenfield and brownfield projects in ethanol, soybean crushing, animal protein, chemical, cement, and manufacturing plants—from initial studies through operational handover.", "A lo largo de mi trayectoria participé en proyectos greenfield y brownfield en plantas de etanol, procesamiento de soja, proteína animal, química, cemento y manufactura, desde los estudios iniciales hasta la puesta en operación."],
  "<strong>Meu diferencial:</strong> alio a visão de engenharia de campo à visão de negócio. Isso significa decisões de investimento elétrico justificadas por Custo Total de Aquisição - TCO, confiabilidade e impacto real na produção.": ["<strong>Meu diferencial:</strong> alio a visão de engenharia de campo à visão de negócio. Isso significa decisões de investimento elétrico justificadas por Custo Total de Aquisição - TCO, confiabilidade e impacto real na produção.", "<strong>What sets me apart:</strong> I combine field engineering insight with business perspective. That means electrical investment decisions are justified by total cost of ownership (TCO), reliability, and real production impact.", "<strong>Mi factor diferencial:</strong> combino la perspectiva de la ingeniería de campo con la visión de negocio. Esto significa justificar las inversiones eléctricas por el costo total de propiedad (TCO), la confiabilidad y el impacto real en la producción."],
  "Perfil do LinkedIn de Fabricio Oecksler, em nova aba": ["Perfil do LinkedIn de Fabricio Oecksler, em nova aba", "Fabricio Oecksler's LinkedIn profile, in a new tab", "Perfil de LinkedIn de Fabricio Oecksler, en una nueva pestaña"],
  "Resultados": ["Resultados", "Results", "Resultados"],
  "Cases de referência": ["Cases de referência", "Selected case studies", "Casos destacados"],
  "Projetos reais de eletrificação e automação em plantas industriais.": ["Projetos reais de eletrificação e automação em plantas industriais.", "Real-world electrification and automation projects in industrial plants.", "Proyectos reales de electrificación y automatización en plantas industriales."],
  "Debottlenecking em planta de mineração de minério de ferro": ["Debottlenecking em planta de mineração de minério de ferro", "Debottlenecking at an iron ore mine", "Eliminación de cuellos de botella en una planta de minería de hierro"],
  "Atuação como especialista de vendas em soluções de eletrificação Siemens para projeto de aumento de produção.": ["Atuação como especialista de vendas em soluções de eletrificação Siemens para projeto de aumento de produção.", "Sales specialist for Siemens electrification solutions on a production expansion project.", "Participación como especialista de ventas en soluciones de electrificación de Siemens para un proyecto de aumento de producción."],
  "Mineração • Aumento de capacidade": ["Mineração • Aumento de capacidade", "Mining • Capacity expansion", "Minería • Aumento de capacidad"],
  "Usina de etanol de milho no Paraná": ["Usina de etanol de milho no Paraná", "Corn ethanol plant in Paraná", "Planta de etanol de maíz en Paraná"],
  "E-Houses equipados com Sivacon S8, painéis de distribuição de baixa tensão (MDBs) e CCMs.": ["E-Houses equipados com Sivacon S8, painéis de distribuição de baixa tensão (MDBs) e CCMs.", "E-Houses equipped with Sivacon S8, low-voltage main distribution boards (MDBs), and motor control centers.", "E-Houses equipados con Sivacon S8, tableros principales de baja tensión (MDB) y centros de control de motores."],
  "Etanol de milho • E-Houses e MDBs": ["Etanol de milho • E-Houses e MDBs", "Corn ethanol • E-Houses and MDBs", "Etanol de maíz • E-Houses y MDB"],
  "Expansão de terminal de grãos em porto": ["Expansão de terminal de grãos em porto", "Grain terminal expansion at a port", "Ampliación de una terminal portuaria de granos"],
  "Orquestração de vendas para entrega de soluções completas em distribuição elétrica e automação.": ["Orquestração de vendas para entrega de soluções completas em distribuição elétrica e automação.", "Sales coordination to deliver complete electrical distribution and automation solutions.", "Coordinación de ventas para entregar soluciones integrales de distribución eléctrica y automatización."],
  "Terminal portuário • Distribuição e automação": ["Terminal portuário • Distribuição e automação", "Port terminal • Distribution and automation", "Terminal portuaria • Distribución y automatización"],
  "Planta de esmagamento de soja": ["Planta de esmagamento de soja", "Soybean crushing plant", "Planta de procesamiento de soja"],
  "Infraestrutura elétrica completa para planta greenfield.": ["Infraestrutura elétrica completa para planta greenfield.", "Complete electrical infrastructure for a greenfield plant.", "Infraestructura eléctrica completa para una planta greenfield."],
  "Esmagamento de soja • Infraestrutura completa": ["Esmagamento de soja • Infraestrutura completa", "Soybean crushing • Complete infrastructure", "Procesamiento de soja • Infraestructura completa"],
  "Adição de sistema de cogeração de 37,5 MVA": ["Adição de sistema de cogeração de 37,5 MVA", "Addition of a 37.5 MVA cogeneration system", "Incorporación de un sistema de cogeneración de 37,5 MVA"],
  "João Pinheiro/MG (2016) — turbogerador e sistemas elétricos e de automação para adição de cogeração em usina sucroenergética.": ["João Pinheiro/MG (2016) — turbogerador e sistemas elétricos e de automação para adição de cogeração em usina sucroenergética.", "João Pinheiro, Brazil (2016)—turbogenerator and electrical and automation systems for a cogeneration addition at a sugar-energy plant.", "João Pinheiro, Brasil (2016): turbogenerador y sistemas eléctricos y de automatización para incorporar cogeneración en una planta sucroenergética."],
  "Sucroenergético • 2016 • 37,5 MVA": ["Sucroenergético • 2016 • 37,5 MVA", "Sugar-energy • 2016 • 37.5 MVA", "Sucroenergético • 2016 • 37,5 MVA"],
  "Cadastre seu desafio e receba o posicionamento de aderência": ["Cadastre seu desafio e receba o posicionamento de aderência", "Describe your challenge and receive a fit assessment", "Registre su desafío y reciba una evaluación de adecuación"],
  "Preencha os campos abaixo. A resposta traz uma avaliação inicial de aderência e os próximos passos.": ["Preencha os campos abaixo. A resposta traz uma avaliação inicial de aderência e os próximos passos.", "Complete the fields below to receive an initial fit assessment and recommended next steps.", "Complete los campos a continuación para recibir una evaluación inicial y los próximos pasos."],
  "Nome": ["Nome", "Name", "Nombre"],
  "Ex.: Ricardo Almeida": ["Ex.: Ricardo Almeida", "E.g., John Smith", "Ej.: Ricardo Almeida"],
  "Seu nome completo.": ["Seu nome completo.", "Your full name.", "Su nombre completo."],
  "E-mail": ["E-mail", "Email", "Correo electrónico"],
  "voce@empresa.com.br": ["voce@empresa.com.br", "you@company.com", "usted@empresa.com"],
  "Usaremos para enviar a avaliação.": ["Usaremos para enviar a avaliação.", "We'll use this to send your assessment.", "Lo usaremos para enviarle la evaluación."],
  "Empresa": ["Empresa", "Company", "Empresa"],
  "Ex.: Usina Vale Verde S.A.": ["Ex.: Usina Vale Verde S.A.", "E.g., Green Valley Plant", "Ej.: Planta Valle Verde S.A."],
  "Razão social ou nome fantasia da planta.": ["Razão social ou nome fantasia da planta.", "Registered or trade name of the plant.", "Razón social o nombre comercial de la planta."],
  "Cargo": ["Cargo", "Job title", "Cargo"],
  "Ex.: Gerente de Manutenção": ["Ex.: Gerente de Manutenção", "E.g., Maintenance Manager", "Ej.: Gerente de Mantenimiento"],
  "Seu cargo atual na operação.": ["Seu cargo atual na operação.", "Your current role in the operation.", "Su cargo actual en la operación."],
  "Segmento industrial": ["Segmento industrial", "Industry sector", "Sector industrial"],
  "Selecione um segmento": ["Selecione um segmento", "Select an industry", "Seleccione un sector"],
  "Esmagamento de soja": ["Esmagamento de soja", "Soybean crushing", "Procesamiento de soja"],
  "Proteína animal": ["Proteína animal", "Animal protein", "Proteína animal"],
  "Indústria química": ["Indústria química", "Chemical industry", "Industria química"],
  "Indústria cimenteira": ["Indústria cimenteira", "Cement industry", "Industria cementera"],
  "Outro segmento": ["Outro segmento", "Other industry", "Otro sector"],
  "Escolha o setor que mais se aproxima da sua planta.": ["Escolha o setor que mais se aproxima da sua planta.", "Choose the industry that best matches your plant.", "Elija el sector que mejor se ajuste a su planta."],
  "Desafio principal": ["Desafio principal", "Main challenge", "Desafío principal"],
  "Ex.: Quadros de média tensão com mais de 20 anos, paradas não programadas frequentes e nenhum estudo de arco elétrico atualizado.": ["Ex.: Quadros de média tensão com mais de 20 anos, paradas não programadas frequentes e nenhum estudo de arco elétrico atualizado.", "E.g., Medium-voltage switchgear over 20 years old, frequent unplanned shutdowns, and no up-to-date arc-flash study.", "Ej.: Tableros de media tensión con más de 20 años, paradas no programadas frecuentes y sin un estudio actualizado de arco eléctrico."],
  "Descreva o problema elétrico ou de automação em poucas linhas.": ["Descreva o problema elétrico ou de automação em poucas linhas.", "Briefly describe the electrical or automation issue.", "Describa brevemente el problema eléctrico o de automatización."],
  "Enviar cadastro": ["Enviar cadastro", "Submit details", "Enviar registro"],
  "prefiro enviar por e-mail": ["prefiro enviar por e-mail", "I prefer to send this by email", "prefiero enviarlo por correo electrónico"],
  "Cadastro preparado! Uma nova aba do WhatsApp foi aberta com seus dados. Responderei com a avaliação de aderência em breve.": ["Cadastro preparado! Uma nova aba do WhatsApp foi aberta com seus dados. Responderei com a avaliação de aderência em breve.", "Your details are ready! WhatsApp opened in a new tab with your information. I'll get back to you with a fit assessment soon.", "¡Registro preparado! Se abrió una nueva pestaña de WhatsApp con sus datos. Pronto le responderé con la evaluación de adecuación."],
  "Enviar e-mail para fabriciooecksler@gmail.com": ["Enviar e-mail para fabriciooecksler@gmail.com", "Email fabriciooecksler@gmail.com", "Enviar correo a fabriciooecksler@gmail.com"],
  "LinkedIn de Fabricio Oecksler em nova aba": ["LinkedIn de Fabricio Oecksler em nova aba", "Fabricio Oecksler on LinkedIn in a new tab", "LinkedIn de Fabricio Oecksler en una nueva pestaña"],
  "Contatos": ["Contatos", "Contact details", "Contacto"],
  "Navegação": ["Navegação", "Navigation", "Navegación"],
  "© 2026 Fabricio Oecksler — Consultoria em Confiabilidade Elétrica Industrial": ["© 2026 Fabricio Oecksler — Consultoria em Confiabilidade Elétrica Industrial", "© 2026 Fabricio Oecksler — Industrial Electrical Reliability Consulting", "© 2026 Fabricio Oecksler — Consultoría en Confiabilidad Eléctrica Industrial"],
  "Engenheiro Eletricista • Consultor em Confiabilidade de Instalações Elétricas Industriais de Média e Baixa Tensão.": ["Engenheiro Eletricista • Consultor em Confiabilidade de Instalações Elétricas Industriais de Média e Baixa Tensão.", "Electrical Engineer • Reliability Consultant for Industrial Medium- and Low-Voltage Installations.", "Ingeniero Electricista • Consultor en Confiabilidad de Instalaciones Eléctricas Industriales de Media y Baja Tensión."],
  "Conversar no WhatsApp com Fabricio Oecksler, em nova aba": ["Conversar no WhatsApp com Fabricio Oecksler, em nova aba", "Chat with Fabricio Oecksler on WhatsApp in a new tab", "Conversar con Fabricio Oecksler por WhatsApp en una nueva pestaña"]
};
var attributes = {
  "aria-label": {
    "Fabricio Oecksler, página inicial": copy["Fabricio Oecksler, página inicial"],
    "Abrir menu de navegação": copy["Abrir menu de navegação"],
    "Menu mobile": ["Menu mobile", "Mobile menu", "Menú móvil"],
    "Indicadores de experiência": copy["Indicadores de experiência"],
    "Perfil do LinkedIn de Fabricio Oecksler, em nova aba": copy["Perfil do LinkedIn de Fabricio Oecksler, em nova aba"],
    "WhatsApp +55 47 99973-0140 em nova aba": ["WhatsApp +55 47 99973-0140 em nova aba", "WhatsApp +55 47 99973-0140 in a new tab", "WhatsApp +55 47 99973-0140 en una nueva pestaña"],
    "Enviar e-mail para fabriciooecksler@gmail.com": copy["Enviar e-mail para fabriciooecksler@gmail.com"],
    "LinkedIn de Fabricio Oecksler em nova aba": copy["LinkedIn de Fabricio Oecksler em nova aba"],
    "Conversar no WhatsApp com Fabricio Oecksler, em nova aba": copy["Conversar no WhatsApp com Fabricio Oecksler, em nova aba"],
    "Falar com Fabricio no WhatsApp em nova aba": copy["Falar com Fabricio no WhatsApp em nova aba"]
  },
  placeholder: {
    "Ex.: Ricardo Almeida": copy["Ex.: Ricardo Almeida"],
    "voce@empresa.com.br": copy["voce@empresa.com.br"],
    "Ex.: Usina Vale Verde S.A.": copy["Ex.: Usina Vale Verde S.A."],
    "Ex.: Gerente de Manutenção": copy["Ex.: Gerente de Manutenção"],
    "Ex.: Quadros de média tensão com mais de 20 anos, paradas não programadas frequentes e nenhum estudo de arco elétrico atualizado.": copy["Ex.: Quadros de média tensão com mais de 20 anos, paradas não programadas frequentes e nenhum estudo de arco elétrico atualizado."]
  }
};
var originals = new WeakMap();
var originalAttributes = new WeakMap();
var locale = "pt-BR";

function applyLanguage(next) {
  var setting = languages[next] ? languages[next] : languages["pt-BR"];
  locale = languages[next] ? next : "pt-BR";
  var walker = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
  var textNode;
  while ((textNode = walker.nextNode())) {
    if (!originals.has(textNode)) originals.set(textNode, textNode.nodeValue);
    var source = originals.get(textNode);
    var trimmed = source.trim();
    var translation = copy[trimmed];
    if (!translation) continue;
    var start = source.match(/^\s*/)[0];
    var end = source.match(/\s*$/)[0];
    textNode.nodeValue = start + translation[setting.index] + end;
  }
  document.documentElement.lang = locale;
  document.title = setting.title;
  var description = document.querySelector('meta[name="description"]');
  if (description) description.content = setting.description;

  document.querySelectorAll("[aria-label], [placeholder]").forEach(function (element) {
    var saved = originalAttributes.get(element) || {};
    ["aria-label", "placeholder"].forEach(function (name) {
      if (!element.hasAttribute(name)) return;
      if (!Object.prototype.hasOwnProperty.call(saved, name)) saved[name] = element.getAttribute(name);
      var source = saved[name];
      var translation = attributes[name] && attributes[name][source];
      if (translation) element.setAttribute(name, translation[setting.index]);
    });
    originalAttributes.set(element, saved);
  });
  document.querySelectorAll(".language-switch").forEach(function (group) {
    group.setAttribute("aria-label", setting.group);
  });
  document.querySelectorAll(".language-switch button").forEach(function (button) {
    button.setAttribute("aria-pressed", button.getAttribute("data-language") === locale ? "true" : "false");
    var code = button.getAttribute("data-language");
    button.setAttribute("aria-label", code === "pt-BR" ? "Português (Brasil)" : code === "en" ? "English" : "Español");
  });
  var heroWhatsapp = document.querySelector(".hero-ctas a[href^='https://wa.me']");
  var floatingWhatsapp = document.querySelector(".wa-float");
  var whatsappText = {
    "pt-BR": ["Olá, Fabricio. Gostaria de avaliar um desafio elétrico na minha planta.", "Olá, Fabricio. Quero falar sobre confiabilidade elétrica na minha planta."],
    en: ["Hello, Fabricio. I would like to discuss an electrical challenge at my plant.", "Hello, Fabricio. I would like to discuss electrical reliability at my plant."],
    es: ["Hola, Fabricio. Me gustaría evaluar un desafío eléctrico en mi planta.", "Hola, Fabricio. Quiero hablar sobre confiabilidad eléctrica en mi planta."]
  }[locale];
  if (heroWhatsapp) heroWhatsapp.href = "https://wa.me/5547999730140?text=" + encodeURIComponent(whatsappText[0]);
  if (floatingWhatsapp) floatingWhatsapp.href = "https://wa.me/5547999730140?text=" + encodeURIComponent(whatsappText[1]);
}

window.siteLanguageMessages = languages;
Object.keys(languages).forEach(function (language) {
  var button = document.querySelector('.language-switch button[data-language="' + language + '"]');
  if (button) button.addEventListener("click", function () {
    applyLanguage(language);
    try {
      localStorage.setItem("site-language", language);
    } catch (error) {
      console.warn("Não foi possível salvar a preferência de idioma neste navegador.", error);
    }
  });
});
var savedLanguage = "pt-BR";
try {
  var storedLanguage = localStorage.getItem("site-language");
  if (languages[storedLanguage]) savedLanguage = storedLanguage;
} catch (error) {
  console.warn("Não foi possível ler a preferência de idioma neste navegador.", error);
}
applyLanguage(savedLanguage);
window.siteLocale = locale;
document.querySelectorAll(".language-switch button").forEach(function (button) {
  button.addEventListener("click", function () { window.siteLocale = locale; });
});
})();
</script>
<script>
document.addEventListener('DOMContentLoaded', function () {
// Navbar shadow on scroll
var nav = document.getElementById('nav');
window.addEventListener('scroll', function () {
nav.classList.toggle('scrolled', window.scrollY > 10);
}, { passive: true });

// Mobile menu
var toggle = document.getElementById('navToggle');
var menu = document.getElementById('mobileMenu');
toggle.addEventListener('click', function () {
var open = menu.classList.toggle('open');
toggle.setAttribute('aria-expanded', String(open));
toggle.setAttribute('aria-label', open ? window.siteLanguageMessages[window.siteLocale].close : window.siteLanguageMessages[window.siteLocale].open);
});
menu.querySelectorAll('a').forEach(function (a) {
a.addEventListener('click', function () {
menu.classList.remove('open');
toggle.setAttribute('aria-expanded', 'false');
});
});

// Fade-in on scroll
var items = document.querySelectorAll('.reveal');
if ('IntersectionObserver' in window) {
var io = new IntersectionObserver(function (entries) {
entries.forEach(function (entry) {
if (entry.isIntersecting) {
entry.target.classList.add('visible');
io.unobserve(entry.target);
}
});
}, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });
items.forEach(function (i) { io.observe(i); });
} else {
items.forEach(function (i) { i.classList.add('visible'); });
}

// Lead form -> WhatsApp
var form = document.getElementById('leadForm');
var status = document.getElementById('formStatus');
function buildMessage(data) {
var labels = window.siteLanguageMessages[window.siteLocale];
return labels.greeting + '\n' +
labels.name + ': ' + data.nome + '\n' +
labels.email + ': ' + data.email + '\n' +
labels.company + ': ' + data.empresa + '\n' +
labels.role + ': ' + data.cargo + '\n' +
labels.segment + ': ' + data.segmento + '\n' +
labels.challenge + ': ' + data.desafio;
}
function readData() {
return {
nome: form.nome.value.trim(),
email: form.email.value.trim(),
empresa: form.empresa.value.trim(),
cargo: form.cargo.value.trim(),
segmento: form.segmento.value,
desafio: form.desafio.value.trim()
};
}
function validate() {
var ok = true;
Array.prototype.forEach.call(form.querySelectorAll('[required]'), function (f) {
if (!f.value.trim() || (f.type === 'email' && !f.checkValidity())) {
ok = false;
}
});
return ok;
}
form.addEventListener('submit', function (e) {
e.preventDefault();
if (!validate()) {
status.classList.remove('show');
form.reportValidity();
return;
}
var data = readData();
var url = 'https://wa.me/5547999730140?text=' + encodeURIComponent(buildMessage(data));
window.open(url, '_blank', 'noopener');
status.classList.add('show');
if (window.skipUI && window.skipUI.toast) {
var messages = window.siteLanguageMessages[window.siteLocale];
window.skipUI.toast(messages.toast, { type: 'success', title: messages.toastTitle });
}
});

// Alternative e-mail with same content
var mailAlt = document.getElementById('mailAlt');
mailAlt.addEventListener('click', function (e) {
e.preventDefault();
var data = readData();
var subject = encodeURIComponent(window.siteLanguageMessages[window.siteLocale].subject + ' — ' + (data.empresa || 'Novo cadastro'));
var body = encodeURIComponent(buildMessage(data));
window.location.href = 'mailto:fabriciooecksler@gmail.com?subject=' + subject + '&body=' + body;
});
});
</script>
</body>
</html>
