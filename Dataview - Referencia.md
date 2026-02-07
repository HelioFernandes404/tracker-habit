---
tags: referencia, dataview
---

# Dataview — Referencia de Sintaxe

Notas coletadas durante o uso do plugin Dataview (v0.5.68). Inclui sintaxe correta e erros comuns que parecem óbvios mas quebram silenciosamente.

---

## Datas no DQL

A função `date()` aceita palavras-chave, não strings livres:

| Sintaxe | Significa |
|---|---|
| `date(today)` | Hoje |
| `date(tomorrow)` | Amanhã |
| `date(yesterday)` | Ontem |
| `date(som)` | Início do mês atual |
| `date(eom)` | Fim do mês atual |
| `date(sow)` | Início da semana atual |
| `date(eow)` | Fim da semana atual |
| `date(soy)` | Início do ano atual |
| `date(eoy)` | Fim do ano atual |
| `date(2026-02-04)` | Data específica (ISO) |

**Erro comum:** usar `now` sozinho não funciona no DQL. Use `date(today)`.

---

## Duracoes no DQL

A função é `dur()`, não `duration()`. Aceita abreviações ou nomes por extenso:

| Sintaxe | Significa |
|---|---|
| `dur(7 d)` | 7 dias |
| `dur(3 days)` | 3 dias |
| `dur(1 h)` | 1 hora |
| `dur(30 m)` | 30 minutos |
| `dur(1 h, 30 m)` | 1 hora e 30 minutos |

**Erro comum:** `duration("7d")` não existe. `7d` sozinho sem função também não funciona.

---

## Aritmetica de Datas

Para filtrar por intervalo relativo, combina `date()` com `dur()`:

```
-- Correto
WHERE date >= date(today) - dur(7 d)

-- Errado (ambas as versoes quebram)
WHERE date >= now - duration("7d")
WHERE date >= now - 7d
```

---

## DataviewJS — dv.pages()

A funcao `dv.pages()` interpreta o argumento como uma expressao de fonte Dataview, não como um caminho de pasta simples. Nomes de pasta precisam de aspas duplas dentro da string:

```javascript
// Correto — aspas duplas dentro de aspas simples
const pages = dv.pages('"Daily"');

// Errado — quebra com "Failed to parse query in pagePaths"
const pages = dv.pages("Daily");
```

Tags funcionam sem essa complexidade:

```javascript
// Tags passam diretamente
const pages = dv.pages("#minha-tag");
```

---

## DataviewJS — Datas

Datas do frontmatter são objetos Luxon (tem `.toISODate()`, `.month`, `.year`). Mas `luxon` como global NÃO funciona no Dataview 0.5.68. Use `new Date()` do JavaScript nativo para gerar datas de referencia:

```javascript
// Gerar string ISO de uma data relativa ao hoje
function isoDateDaysAgo(n) {
    const d = new Date();
    d.setDate(d.getDate() - n);
    return d.toISOString().split('T')[0]; // "2026-02-04"
}

// Hoje e uma semana atrás
const hoje = isoDateDaysAgo(0);        // "2026-02-04"
const semanaAtras = isoDateDaysAgo(7); // "2026-01-28"

// Mês e ano atual (getMonth é 0-indexed, soma 1)
const mes = new Date().getMonth() + 1;  // 2
const ano = new Date().getFullYear();   // 2026
const dia = new Date().getDate();       // 4

// Filtrar paginas do mes atual (p.date é Luxon, .month é 1-indexed)
const paginas = dv.pages('"Daily"').filter(p =>
    p.date && p.date.month === mes && p.date.year === ano
);
```

**Erro comum:** usar `luxon.DateTime.now()` diretamente quebra com `ReferenceError: luxon is not defined`.

---

## Tipos de Propriedades (types.json)

O arquivo `.obsidian/types.json` define como o Obsidian interpreta cada propriedade no painel de Properties. Tipos disponiveis:

| Tipo | Uso |
|---|---|
| `number` | Campos numericos (agua, minutos, horas) |
| `checkbox` | Verdadeiro/falso (aparece como toggle) |
| `date` | Campos de data |
| `text` | Texto livre |
| `multitext` | Lista de texto |

Exemplo do projeto:

```json
{
  "types": {
    "date": "date",
    "agua_litros": "number",
    "exercicio_min": "number",
    "alimentacao_saudavel": "checkbox"
  }
}
```

**Atencao:** se um campo for definido como `checkbox` mas você usar valores numericos, o Dataview não vai agregar corretamente. Define o tipo certo no types.json.
