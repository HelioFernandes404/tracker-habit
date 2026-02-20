---
tags: tracker
cssclasses:
---

# Relatório Mensal

```dataviewjs
// ══════════════════════════════════════════════════════════
// CONFIGURAÇÃO
// ══════════════════════════════════════════════════════════
const HABITS_CONFIG = {
  agua_litros:          { label: "💧 Água",        threshold: 2 },
  sono_horas:           { label: "😴 Sono",        threshold: 7 },
  exercicio_min:        { label: "🏃 Exercício",   threshold: 30 },
  alimentacao_saudavel: { label: "🥗 Alimentação", threshold: true },
  oracao_matinal:       { label: "🙏 Oração AM",   threshold: true },
  oracao_noturna:       { label: "🌙 Oração PM",   threshold: true },
  estudo_min:           { label: "📚 Estudo",      threshold: 30 },
  horas_trabalhadas:    { label: "💼 Trabalho",    threshold: 1 },
  leitura_min:          { label: "📖 Leitura",     threshold: 15 },
  curriculos_enviados:  { label: "📄 Currículos",  threshold: 1 },
  planejamento_feito:   { label: "📋 Planejamento",threshold: true },
  diario_escrito:       { label: "📝 Diário",      threshold: true },
  cama_arrumada:        { label: "🛏️ Cama",       threshold: true },
};

// ══════════════════════════════════════════════════════════
// HELPERS
// ══════════════════════════════════════════════════════════

const today = dv.date("today");
const currentMonth = today.month;
const currentYear = today.year;
const daysSoFar = today.day;

function isDone(value, threshold) {
  if (threshold === true) return value === true;
  if (typeof threshold === "number") return (value || 0) >= threshold;
  return !!value;
}

// Filtra páginas do mês atual
const monthPages = dv.pages('"Daily"')
  .where(p => p.date && p.date.month === currentMonth && p.date.year === currentYear)
  .array();

// ══════════════════════════════════════════════════════════
// RENDERIZAÇÃO
// ══════════════════════════════════════════════════════════

const rows = Object.entries(HABITS_CONFIG).map(([key, cfg]) => {
  const done = monthPages.filter(p => isDone(p[key], cfg.threshold)).length;
  const pct = daysSoFar > 0 ? Math.round((done / daysSoFar) * 100) : 0;
  const filled = Math.round(pct / 10);
  const bar = "█".repeat(filled) + "░".repeat(10 - filled);

  let status = "";
  if (pct >= 80) status = "🟢";
  else if (pct >= 50) status = "🟡";
  else status = "🔴";

  return [cfg.label, `${done}/${daysSoFar}`, `${pct}%`, bar, status];
});

dv.table(["Hábito", "Cumprido", "%", "Progresso", ""], rows);
```
