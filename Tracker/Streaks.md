---
tags: tracker
---

# Streaks

```dataviewjs
// ══════════════════════════════════════════════════════════
// CONFIGURAÇÃO CENTRAL DE HÁBITOS
// ══════════════════════════════════════════════════════════
const HABITS_CONFIG = {
  // Hábitos de Saúde
  agua_litros:          { label: "💧 Água",        category: "saude",   threshold: 2,    unit: "L" },
  sono_horas:           { label: "😴 Sono",        category: "saude",   threshold: 7,    unit: "h" },
  exercicio_min:        { label: "🏃 Exercício",   category: "saude",   threshold: 30,   unit: "min" },
  alimentacao_saudavel: { label: "🥗 Alimentação", category: "saude",   threshold: true },
  meditacao:            { label: "🧘 Meditação",   category: "saude",   threshold: true },

  // Produtividade
  estudo_min:           { label: "📚 Estudo",      category: "prod",    threshold: 30,   unit: "min" },
  horas_trabalhadas:    { label: "💼 Trabalho",    category: "prod",    threshold: 1,    unit: "h" },
  leitura_min:          { label: "📖 Leitura",     category: "prod",    threshold: 15,   unit: "min" },
  curriculos_enviados:  { label: "📄 Currículos",  category: "prod",    threshold: 1 },
  planejamento_feito:   { label: "📋 Planejamento",category: "prod",    threshold: true },

  // Rotina
  diario_escrito:       { label: "📝 Diário",      category: "rotina",  threshold: true },
  cama_arrumada:        { label: "🛏️ Cama",       category: "rotina",  threshold: true },
  revisao_financeira:   { label: "💰 Finanças",    category: "rotina",  threshold: true },
};

// ══════════════════════════════════════════════════════════
// HELPERS
// ══════════════════════════════════════════════════════════

const today = dv.date("today");

function getDateKey(luxonDate) {
  return luxonDate.toFormat("yyyy-MM-dd");
}

function dateMinusDays(n) {
  return today.minus({ days: n });
}

function isDone(value, threshold) {
  if (threshold === true) return value === true;
  if (typeof threshold === "number") return (value || 0) >= threshold;
  return !!value;
}

// Carrega páginas e cria mapa por data
const pages = dv.pages('"Daily"').where(p => p.date).array();
const dateMap = new Map();
pages.forEach(p => {
  const key = p.date.toFormat ? p.date.toFormat("yyyy-MM-dd") : String(p.date);
  dateMap.set(key, p);
});

// ══════════════════════════════════════════════════════════
// CÁLCULO DE STREAKS
// ══════════════════════════════════════════════════════════

function calcStreak(key, threshold) {
  let streak = 0;
  const todayKey = getDateKey(today);
  const todayPage = dateMap.get(todayKey);

  let startDay = 0;
  if (!todayPage || !isDone(todayPage[key], threshold)) {
    startDay = 1;
  }

  for (let i = startDay; i < 365; i++) {
    const targetDate = dateMinusDays(i);
    const targetKey = getDateKey(targetDate);
    const page = dateMap.get(targetKey);

    if (!page || !isDone(page[key], threshold)) break;
    streak++;
  }

  return streak;
}

// ══════════════════════════════════════════════════════════
// RENDERIZAÇÃO
// ══════════════════════════════════════════════════════════

const rows = Object.entries(HABITS_CONFIG).map(([key, cfg]) => {
  const s = calcStreak(key, cfg.threshold);
  const bar = s > 0 ? "█".repeat(Math.min(s, 20)) : "—";
  const thresholdStr = cfg.threshold === true ? "✓" : `≥${cfg.threshold}${cfg.unit || ""}`;
  return [cfg.label, thresholdStr, s, bar];
});

dv.table(["Hábito", "Meta", "Dias", "Streak"], rows);
```
