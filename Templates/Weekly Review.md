---
date: <% tp.date.now("YYYY-MM-DD") %>
week: <% tp.date.now("YYYY-[W]WW") %>
type: weekly-review
tags: review
---

# Semana <% tp.date.now("WW/YYYY") %>

## Resumo da Semana

**Período:** <% tp.date.now("DD/MM", -7) %> a <% tp.date.now("DD/MM") %>

### Destaques Positivos

<% tp.file.cursor(1) %>

### Desafios Enfrentados

-

### Lições Aprendidas

-

---

## Progresso dos Hábitos

```dataview
TABLE WITHOUT ID
  file.link as "Dia",
  agua_litros as "💧",
  exercicio_min as "🏃",
  sono_horas as "😴",
  estudo_min as "📚"
FROM "Daily"
WHERE date >= date(this.date) - dur(7 days)
SORT date DESC
```

---

## Metas para Próxima Semana

### Hábitos

- [ ]

### Projetos

- [ ]

### Desenvolvimento Pessoal

- [ ]

---

## Notas Adicionais

<% tp.file.cursor(2) %>
