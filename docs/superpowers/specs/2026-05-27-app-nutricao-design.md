# App de Nutrição — Design

**Data:** 2026-05-27
**Contexto:** Demo de ~30 min para aula do MBA de IA do Devclub
**Status:** Validado em brainstorm

## 1. Propósito

App standalone de cadastro de alimentos e montagem de refeições, com cálculo automático de calorias e macronutrientes (proteína, carboidrato, gordura).

Serve à aula como:
- **Demo executável em ~30 min** com entrega visível ao vivo
- **Base "sem IA" deliberada** — abre gancho narrativo pra próximas aulas que adicionem IA por cima (ex: reconhecer alimento por foto, gerar refeições por restrição)
- **Vetor didático** pros conceitos: fonte única de verdade, integridade referencial, fórmula calórica (4/4/9)

## 2. Restrições

- Frontend puro. Sem backend, sem banco de dados externo, sem chamadas de IA por dentro do app.
- Persistência local via `localStorage`.
- Tempo de implementação: ~30 min (35 min com buffer).
- Audiência: alunos de MBA assistindo ao vivo via projetor.

## 3. Arquitetura

- **1 arquivo:** `index.html` standalone, sem build step.
- **Dependências via CDN no `<head>`:**
  - Alpine.js 3.x (reatividade declarativa)
  - Tailwind CSS 3.x (utility classes)
  - Google Fonts: Fraunces (serifa, headings) + Inter (sans, corpo)
- **Persistência:** `localStorage` com duas chaves — `nutri_alimentos` e `nutri_refeicoes`.
- **Seed inicial:** se `nutri_alimentos` estiver vazio no load, popula com ~20 alimentos brasileiros embutidos no JS.

## 4. Linguagem visual (Editorial Wellness)

| Token | Hex | Uso |
|-------|-----|-----|
| `bg` | `#fafaf7` | Background da página |
| `surface` | `#ffffff` | Cards e formulários |
| `border` | `#e7e5e4` | Bordas sutis |
| `primary` | `#166534` | CTAs, números de calorias, item selecionado |
| `primary-soft` | `#f0fdf4` | Fundo de item ativo |
| `accent` | `#d97706` | Destaques de carboidrato, badges |
| `text` | `#1c1917` | Texto principal |
| `text-muted` | `#57534e` | Texto secundário |
| `bar-prot` | `#166534` | Barra de proteína |
| `bar-carb` | `#d97706` | Barra de carboidrato |
| `bar-gord` | `#78716c` | Barra de gordura |

- **Headings:** `Fraunces`, peso 600, itálico ocasional pra dar tom editorial.
- **Corpo:** `Inter`, peso 400/500.
- **Cards:** borda 1px sutil + radius 8px. Sem sombra pesada.
- **Estados:** transições 150–200ms ease.

## 5. Modelo de dados

```js
// localStorage["nutri_alimentos"]
// Macros sempre por 100g (padrão de rótulo nutricional brasileiro)
[
  { id: "a1", nome: "Arroz cozido",      kcal: 130, prot: 2.7,  carb: 28.2, gord: 0.3 },
  { id: "a2", nome: "Feijão carioca",    kcal: 76,  prot: 4.8,  carb: 13.6, gord: 0.5 },
  { id: "a3", nome: "Frango grelhado",   kcal: 165, prot: 31.0, carb: 0.0,  gord: 3.6 },
  // ... ~20 itens
]

// localStorage["nutri_refeicoes"]
[
  {
    id: "r1",
    nome: "Almoço básico",
    itens: [
      { alimentoId: "a3", quantidade_g: 150 },
      { alimentoId: "a1", quantidade_g: 100 }
    ]
  }
]
```

**Decisões-chave:**
- Refeições armazenam **referências** (`alimentoId`), não snapshots. Editar um alimento atualiza todas as refeições que o usam.
- IDs gerados com `'a' + Date.now()` para alimentos e `'r' + Date.now()` para refeições (suficiente para 30-min demo).
- Macros guardados por 100g; cálculo do item é proporcional.

### Lista pré-populada (seed)

Cerca de 20 alimentos brasileiros comuns. Lista de referência (valores aproximados, podem ser refinados na implementação): Arroz cozido, Feijão carioca, Frango grelhado, Ovo cozido, Pão francês, Banana, Maçã, Leite integral, Queijo mussarela, Carne moída magra, Batata cozida, Batata-doce cozida, Macarrão cozido, Tomate, Alface, Brócolis cozido, Aveia em flocos, Iogurte natural, Atum em água, Azeite de oliva.

## 6. Layout

Estrutura em duas colunas com rodapé de refeições salvas.

```
┌──────────────────────────────────────────────────────────────┐
│  Header: NutriDemo (Fraunces)                                 │
├────────────────────────┬─────────────────────────────────────┤
│  COLUNA ESQUERDA       │  COLUNA DIREITA                     │
│  Alimentos             │  Construtor de refeição             │
│  [+ Novo alimento]     │  • Nome da refeição                 │
│  [form inline expand]  │  • Seletor alimento + qtd + [+]     │
│                        │  • Lista de itens adicionados       │
│  Lista de cards:       │  • Bloco de totais:                 │
│  • Nome                │      ⚡ kcal total                  │
│  • kcal/100g + macros  │      Barras horizontais: P / C / G  │
│  • [edit] [del]        │      (com % calórica)               │
│  ...                   │  • [Salvar refeição]                │
├────────────────────────┴─────────────────────────────────────┤
│  Refeições salvas (grid de cards com nome, kcal total,        │
│  qtd itens, [edit] [del])                                     │
└──────────────────────────────────────────────────────────────┘
```

**Responsividade:** projetado pra desktop (aula em projetor). Em telas <768px as colunas empilham, mas sem otimização específica — demo é desktop-first.

## 7. Fluxos

### 7.1 Cadastrar alimento novo
1. Click `+ Novo alimento` → form inline expande no topo da coluna esquerda.
2. Campos obrigatórios: nome (string), kcal/100g, prot/100g, carb/100g, gord/100g (todos number ≥ 0).
3. `[Salvar]` → cria objeto com id novo, prepend no array `alimentos`, persiste, fecha form.
4. `[Cancelar]` → fecha form sem salvar.

### 7.2 Editar alimento existente
1. Click `[edit]` no card → mesmo form inline abre **pré-preenchido**.
2. Estado interno: `editingAlimentoId` controla se é create vs update.
3. `[Salvar]` → substitui o item no array pelo mesmo id, persiste.
4. **Efeito colateral desejado:** todas as refeições que referenciam esse `alimentoId` recalculam automaticamente (computed properties em Alpine).

### 7.3 Deletar alimento
1. Click `[del]` → função verifica se `alimentoId` aparece em qualquer `refeicao.itens`.
2. **Em uso:** mostra mensagem inline "Esse alimento está em N refeição(ões): [nomes]. Remova de lá primeiro." Não deleta.
3. **Livre:** `confirm("Remover X?")` → splice no array, persiste.

### 7.4 Montar refeição
1. Usuário digita nome no input.
2. Seleciona alimento no dropdown + digita quantidade em gramas + click `[+]`.
3. Valida: alimento selecionado e quantidade > 0. Se falhar, botão `[+]` fica disabled.
4. Item aparece na lista; totais recalculam em tempo real.
5. Botão `[×]` em cada item remove da lista atual.

### 7.5 Salvar refeição
1. `[Salvar refeição]` habilita só se: nome não-vazio E lista de itens não-vazia.
2. Em modo create: cria objeto novo, prepend em `refeicoes`.
3. Em modo edit (carregada via `editingRefeicaoId`): substitui no array.
4. Persiste, limpa o builder.

### 7.6 Editar refeição salva
1. Click `[edit]` no card do rodapé → carrega dados no builder da direita, seta `editingRefeicaoId`.
2. Usuário ajusta e clica `[Salvar]` → atualiza.

### 7.7 Deletar refeição
1. Click `[del]` → `confirm` → splice. Sem efeito colateral.

## 8. Cálculos

Para cada item da refeição (quantidade `q_g` de um alimento):

```
kcal_item = alimento.kcal * (q_g / 100)
prot_item = alimento.prot * (q_g / 100)
carb_item = alimento.carb * (q_g / 100)
gord_item = alimento.gord * (q_g / 100)
```

Totais da refeição: soma de cada métrica entre todos os itens.

% calórica de cada macro (para as barras horizontais):

```
kcal_prot   = total_prot * 4
kcal_carb   = total_carb * 4
kcal_gord   = total_gord * 9
kcal_macros = kcal_prot + kcal_carb + kcal_gord

pct_prot = (kcal_prot / kcal_macros) * 100
pct_carb = (kcal_carb / kcal_macros) * 100
pct_gord = (kcal_gord / kcal_macros) * 100
```

**Edge case do cálculo:** quando `total_kcal == 0` (refeição vazia), evitar divisão por zero — exibir todos os macros como 0% e zerar as barras.

**Nota didática (opcional, recomendado):** `kcal_macros` (calculado pela soma 4/4/9) pode divergir levemente de `total_kcal` (calculado pelos kcal/100g declarados). Se a diferença for >2%, mostrar tooltip explicando que isso é arredondamento dos rótulos nutricionais — vira gancho de aula. Pode ser cortado se ficar apertado.

## 9. Edge cases e validações

| Caso | Comportamento |
|------|---------------|
| Quantidade vazia ou 0 ao adicionar item | Botão `[+]` disabled |
| Alimento não selecionado ao adicionar | Botão `[+]` disabled |
| Refeição sem nome | Botão `[Salvar refeição]` disabled |
| Refeição sem itens | Botão `[Salvar refeição]` disabled |
| Deletar alimento em uso | Bloqueado com mensagem listando refeições |
| Cadastrar alimento com macro negativo | Validação HTML5 (`min="0"`) impede |
| `localStorage` corrompido (JSON.parse falha) | Fallback pro seed inicial + `console.warn`. Sem crash. |
| Refeição vazia (total_kcal = 0) | Barras zeradas, sem divisão por zero |

## 10. Plano de execução (~30 min)

Sequência sugerida pra você cumprir ao vivo. Estimativas conservadoras.

| Fase | Tempo | Entregável |
|------|-------|------------|
| 0. Setup | 2min | `index.html`, Tailwind + Alpine via CDN, Fraunces + Inter via Google Fonts, CSS vars com paleta |
| 1. Dados + seed | 3min | Array `alimentosIniciais` (~20 itens), load do `localStorage` com fallback pro seed |
| 2. Layout esqueleto | 3min | Header + 2 colunas + rodapé. Sem interatividade ainda |
| 3. Listar alimentos | 3min | `x-for` renderizando os cards na coluna esquerda |
| 4. Form cadastrar alimento | 4min | Form inline expansível, validação, append no array |
| 5. Builder de refeição | 5min | Dropdown + qtd, lista de itens, botão remover item |
| 6. Cálculos + totais numéricos | 4min | Computed properties, exibição de kcal total e gramas de macros |
| 7. Barras de macros | 3min | Cálculo de % calórica, render das 3 barras com `:style` |
| 8. Salvar refeição + listar | 2min | Push no array, render dos cards de rodapé |
| 9. Editar/deletar (full CRUD) | 4min | Botões, modo edit, bloqueio do delete em uso |
| 10. Polimento visual | 2min | Refino de espaçamento, hover states |

**Total estimado: 35min**, com 5 min de buffer já incluídos.

**Primeiro candidato a corte se atrasar:** Fase 9 (editar). Bloquear delete em uso é simples; editar exige estado `editingId` que adiciona complexidade. Em emergência, manter só create + delete.

## 11. Decisões registradas (com motivação)

- **Stack Alpine.js + Tailwind via CDN:** zero build, reatividade declarativa, sintaxe legível pra alunos olharem o código depois.
- **Modelo Alimentos + Refeições (sem dia/histórico):** escopo de 30 min, fluxo linear, exatamente o que o enunciado pediu.
- **Só gramas como unidade:** modelo matemático trivial (regra de três), demo precisa, sem tabela de conversão.
- **Macros por 100g:** padrão de rótulos nutricionais brasileiros, familiar pro aluno.
- **localStorage com seed fallback:** sobrevive a reload acidental no meio da demo, e dá reset fácil via DevTools.
- **Referência viva (não snapshot):** editar alimento atualiza refeições; ensina conceito de "fonte única de verdade".
- **Bloquear delete em uso (não cascata):** comportamento previsível, gancho didático sobre integridade referencial.
- **Catálogo pré-populado (~20 itens):** demo não queima tempo digitando macros, parece produto real.
- **Layout 2 colunas com totais ao vivo:** principal "wow moment" — barras animam conforme aluno vê.
- **Estilo Editorial Wellness:** combina com tema (saúde/comida), distinguível de UI genérica de SaaS.

## 12. Fora de escopo (explicitamente)

- Conceito de dia / consumo diário / metas
- Medidas caseiras (colher, xícara, unidade)
- Histórico ou trends
- Múltiplos usuários ou autenticação
- Backend, API, sincronização
- Qualquer chamada a serviço de IA
- Mobile-first (desktop-first pra projetor)
- Fibra, sódio, micronutrientes
- Importar/exportar dados
