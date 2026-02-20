---
tags: tracker
---
# 📚 Dashboard de Estudos

```dataviewjs
// Últimas sessões com IA
const sessions = dv.pages('"estudos/IA Sessions"')
    .sort(p => p.data, 'desc')
    .slice(0, 10);

dv.header(2, "🤖 Últimas Sessões com IA");
if (sessions.length > 0) {
    dv.table(
        ["Assunto", "Área", "Data", "Status"],
        sessions.map(p => [p.file.link, p.area, p.data, p.status])
    );
} else {
    dv.paragraph("*Nenhuma sessão criada ainda. Use o template IA Instructor Session para começar!*");
}

// Notas por status
const notas = dv.pages('"estudos/Notas"');
dv.header(2, "📊 Notas por Status");
if (notas.length > 0) {
    const statusCount = {};
    notas.forEach(n => {
        const s = n.status || "sem status";
        statusCount[s] = (statusCount[s] || 0) + 1;
    });
    Object.entries(statusCount).forEach(([k, v]) => {
        dv.paragraph(`**${k}**: ${v} notas`);
    });
} else {
    dv.paragraph("*Nenhuma nota de estudo criada ainda.*");
}

// Tempo estudado esta semana (das dailies)
const weekAgo = dv.date("today") - dv.duration("7 days");
const dailies = dv.pages('"Daily"').where(p => p.date >= weekAgo);
const totalEstudo = dailies.values.reduce((sum, p) => sum + (p.estudo_min || 0), 0);
dv.header(2, `⏱️ Tempo Estudado (7 dias): ${totalEstudo} min`);
```

## 🗺️ Maps of Content

```dataview
TABLE area, data_criacao
FROM "estudos/MOC"
WHERE tags = "moc"
SORT data_criacao DESC
```
