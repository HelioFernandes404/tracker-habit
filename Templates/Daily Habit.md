---
date: <% tp.date.now("YYYY-MM-DD") %>
agua_litros: 0
exercicio_min: 0
sono_horas: 0
alimentacao_saudavel: false
oracao_matinal: false
oracao_noturna: false
estudo_min: 0
horas_trabalhadas: 0
leitura_min: 0
curriculos_enviados: 0
planejamento_feito: false
diario_escrito: false
cama_arrumada: false
tags: [daily]
cssclasses: [daily, <% tp.date.now("dddd") %>, page-manila]
---

## 📋 TO-DO DO DIA
- [ ] <% tp.file.cursor(1) %>

> [!abstract]+ 🎓 ESTUDOS DE HOJE
> **Assunto estudado:**
> **Notas linkadas:**
> **Tempo:** `=this.estudo_min` min
> **Link para nota de estudo:**
>
> ### Sessões de IA do dia
> ```dataview
> LIST
> FROM "estudos/IA Sessions"
> WHERE data = this.file.name
> ```

> [!note]+ 📖 STANDUP PESSOAL
> **Ontem fiz:**
> **Hoje vou fazer:**
> **Bloqueios:**

> [!tip]+ 📝 NOTAS LIVRES
>
