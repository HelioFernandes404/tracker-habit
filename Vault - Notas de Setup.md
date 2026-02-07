---
tags: vault, setup
---

# Vault — Notas de Setup

Decisoes e observacoes feitas durante a montagem do habit tracker.

---

## Estrutura atual

```
heliofernandes_obsidian/
├── Daily/                      ← uma nota por dia (YYYY-MM-DD.md)
├── Templates/
│   └── Daily Habit.md          ← template aplicado automaticamente em novos daily notes
├── Tracker/
│   └── Dashboard.md            ← todas as views do habit tracker
├── Dataview - Referencia.md    ← sintaxe e armadilhas do Dataview
├── Vault - Notas de Setup.md   ← este arquivo
└── .obsidian/
    ├── app.json                ← config do Obsidian (Daily Notes + Templates)
    ├── types.json              ← tipos das propriedades
    └── community-plugins.json  ← plugins instalados (dataview)
```

---

## Configuracoes no app.json

O Daily Notes e o Templates precisam de duas chaves em `app.json`:

```json
{
  "dailyNotes": {
    "folder": "Daily",
    "template": "Templates/Daily Habit",
    "format": "YYYY-MM-DD"
  },
  "templatePlugin": {
    "folderLocation": "Templates"
  }
}
```

Se o template não for aplicado automaticamente ao criar um novo daily note, confirma essas configs manualmente em **Settings > Daily notes** e **Settings > Templates** dentro do Obsidian.

---

## Problemas encontrados na vault anterior

- O arquivo `Daily/2026-02-03.md.md` tinha extensao dupla (`.md.md`). Esse arquivo não é reconhecido corretamente pelo Dataview. Se quiser usar dados antigas, renomea para `.md` apenas.
- Os tipos originais no `types.json` tinham `exercicio_min` e `horas_trabalhadas` como `checkbox`. Foram mudados para `number` porque esses campos usam valores numericos no tracker.
- A pasta `Obsidianmd/` estava vazia e nao foi usada.

---

## Como funciona o fluxo diario

1. Obsidian cria `Daily/YYYY-MM-DD.md` automaticamente usando o template.
2. Abre a nota do dia — as propriedades aparecem no painel lateral como toggles e campos numericos.
3. Preenche os valores durante o dia.
4. Abre `Tracker/Dashboard.md` para ver as views atualizadas em tempo real.

---

## Plugin instalado

| Plugin | Versao | Funcao |
|---|---|---|
| Dataview | 0.5.68 | Queries e views dinamicas sobre as notas |
