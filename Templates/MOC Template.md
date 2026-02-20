---
area:
tags: [moc]
data_criacao: <% tp.date.now("YYYY-MM-DD") %>
---

# 🗺️ MOC: <% tp.file.title %>

## 🎯 Objetivo desta Área
*Por que estou estudando isso?*

## 📊 Status Geral
```dataview
TABLE status, data
FROM "estudos/Notas"
WHERE area = this.area
SORT data DESC
```

## 🌳 Tópicos Principais
*Organize os conceitos em hierarquia lógica*

### Fundamentos
- [[]]

### Intermediário
- [[]]

### Avançado
- [[]]

## 🤖 Sessões com IA
```dataview
LIST
FROM "estudos/IA Sessions"
WHERE area = this.area
SORT data DESC
```

## 📖 Fontes
-
