---
tags: tracker
---

# Visão Semanal

---

## Saúde

```dataview
TABLE WITHOUT ID
  file.link as "Dia",
  default(agua_litros, "—") as "💧 Água (L)",
  default(sono_horas, "—") as "😴 Sono (h)",
  default(exercicio_min, "—") as "🏃 Exercício",
  choice(alimentacao_saudavel, "✅", "—") as "🥗 Alimentação",
  choice(oracao_matinal, "✅", "—") as "🙏 Oração AM",
  choice(oracao_noturna, "✅", "—") as "🌙 Oração PM"
FROM "Daily"
WHERE date AND date <= date(today) AND date >= date(today) - dur(6 d)
SORT date DESC
```

---

## Produtividade

```dataview
TABLE WITHOUT ID
  file.link as "Dia",
  default(estudo_min, "—") as "📚 Estudo",
  default(horas_trabalhadas, "—") as "💼 Trabalho",
  default(leitura_min, "—") as "📖 Leitura",
  default(curriculos_enviados, "—") as "📄 Currículos",
  choice(planejamento_feito, "✅", "—") as "📋 Planejamento"
FROM "Daily"
WHERE date AND date <= date(today) AND date >= date(today) - dur(6 d)
SORT date DESC
```

---

## Rotina

```dataview
TABLE WITHOUT ID
  file.link as "Dia",
  choice(diario_escrito, "✅", "—") as "📝 Diário",
  choice(cama_arrumada, "✅", "—") as "🛏️ Cama"
FROM "Daily"
WHERE date AND date <= date(today) AND date >= date(today) - dur(6 d)
SORT date DESC
```
