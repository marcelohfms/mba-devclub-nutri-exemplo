# App de Nutrição — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Single-file HTML app (Alpine.js + Tailwind via CDN) que cadastra alimentos, monta refeições e calcula calorias + macros em tempo real. Demo de ~30 min para aula de MBA.

**Architecture:** 1 arquivo `index.html` standalone. Estado em Alpine.js (`x-data`), persistência em `localStorage`, estilização com Tailwind. Sem backend, sem build step. Refeições referenciam alimentos por id (live link) — editar alimento atualiza refeições.

**Tech Stack:** HTML5 + Alpine.js 3.x (CDN) + Tailwind CSS 3.x (CDN) + Google Fonts (Fraunces + Inter). Persistência em `localStorage`. Zero build system.

**Verification approach:** Verificação manual no browser após cada tarefa (não TDD automatizado). Justificativa: artefato é HTML standalone, orçamento é 30 min, configurar test runner ultrapassaria o budget. Cada task termina com "abra index.html e verifique X".

**Sobre git:** O projeto não é um repo git ainda. Os passos de `git commit` são **opcionais** — se quiser versionar, rode `git init` antes da Task 1. Caso contrário, ignore os steps de commit.

---

## File Structure

Esse plano cria **um único arquivo:**

- `index.html` — App inteiro: HTML, CSS (Tailwind + custom CSS vars), JS (Alpine.js component), dados (seed alimentos hardcoded).

Não há decomposição em múltiplos arquivos porque o spec restringe explicitamente a 1 arquivo para zero build / setup trivial.

---

## Task 1: Project setup + base shell

**Files:**
- Create: `/Users/marceloferro/pasta_aula_mba/index.html`

- [ ] **Step 1: Criar `index.html` com shell HTML5 + CDNs + paleta CSS**

Crie o arquivo `/Users/marceloferro/pasta_aula_mba/index.html` com o conteúdo:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NutriDemo</title>

  <!-- Tailwind via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Fraunces (serif) + Inter (sans) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,500;0,600;0,700;1,600;1,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Alpine.js via CDN -->
  <script defer src="https://unpkg.com/alpinejs@3.x.x/dist/cdn.min.js"></script>

  <style>
    :root {
      --bg: #fafaf7;
      --surface: #ffffff;
      --border: #e7e5e4;
      --primary: #166534;
      --primary-soft: #f0fdf4;
      --accent: #d97706;
      --text: #1c1917;
      --text-muted: #57534e;
      --bar-prot: #166534;
      --bar-carb: #d97706;
      --bar-gord: #78716c;
    }
    html, body { background: var(--bg); color: var(--text); font-family: 'Inter', system-ui, sans-serif; }
    h1, h2, h3 { font-family: 'Fraunces', Georgia, serif; }
    .serif-italic { font-family: 'Fraunces', Georgia, serif; font-style: italic; font-weight: 600; }
    .btn-primary {
      background: var(--primary); color: white; padding: 8px 16px; border-radius: 6px;
      font-weight: 500; transition: opacity 0.15s ease;
    }
    .btn-primary:hover { opacity: 0.9; }
    .btn-primary:disabled { opacity: 0.4; cursor: not-allowed; }
    .btn-ghost {
      background: white; color: var(--primary); padding: 6px 12px;
      border: 1px solid var(--primary); border-radius: 6px; font-weight: 500;
      transition: background 0.15s ease;
    }
    .btn-ghost:hover { background: var(--primary-soft); }
    .card {
      background: var(--surface); border: 1px solid var(--border);
      border-radius: 8px; padding: 12px;
    }
    .card-active { border-color: var(--primary); background: var(--primary-soft); }
    .input {
      width: 100%; padding: 8px 10px; border: 1px solid var(--border);
      border-radius: 6px; background: white; font-size: 14px;
    }
    .input:focus { outline: 2px solid var(--primary); outline-offset: -1px; border-color: transparent; }
    .badge {
      display: inline-block; padding: 2px 8px; background: #f5f5f4;
      color: var(--text-muted); border-radius: 4px; font-size: 12px; font-weight: 500;
    }
  </style>
</head>
<body>
  <main class="max-w-6xl mx-auto p-6">
    <header class="mb-6">
      <h1 class="text-3xl serif-italic" style="color: var(--primary)">NutriDemo</h1>
      <p class="text-sm" style="color: var(--text-muted)">Cadastre alimentos, monte refeições, veja calorias e macros em tempo real.</p>
    </header>

    <div id="root">Loading...</div>
  </main>
</body>
</html>
```

- [ ] **Step 2: Abrir no browser e verificar**

Abra `/Users/marceloferro/pasta_aula_mba/index.html` no navegador.

**Esperado:** Background creme `#fafaf7`. Título "NutriDemo" em fonte serifa Fraunces, cor verde escura. Subtítulo cinza em Inter. Texto "Loading..." no centro. Sem erros no console (F12).

- [ ] **Step 3: Commit (opcional, se git init foi feito)**

```bash
cd /Users/marceloferro/pasta_aula_mba && git add index.html && git commit -m "task 1: project shell with CDN deps and palette"
```

---

## Task 2: Data layer — Alpine root + seed + persistência

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (substituir `<div id="root">Loading...</div>` e adicionar script de dados)

- [ ] **Step 1: Adicionar Alpine root component com seed + localStorage**

No `index.html`, substitua:

```html
    <div id="root">Loading...</div>
  </main>
</body>
```

por:

```html
    <div x-data="nutriApp()" x-init="init()">
      <!-- conteúdo virá nas próximas tasks -->
      <p class="text-sm" style="color: var(--text-muted)">
        Estado: <span x-text="alimentos.length"></span> alimentos /
        <span x-text="refeicoes.length"></span> refeições
      </p>
    </div>
  </main>

  <script>
    const ALIMENTOS_INICIAIS = [
      { id: "a1",  nome: "Arroz cozido",         kcal: 130, prot: 2.7,  carb: 28.2, gord: 0.3 },
      { id: "a2",  nome: "Feijão carioca",       kcal: 76,  prot: 4.8,  carb: 13.6, gord: 0.5 },
      { id: "a3",  nome: "Frango grelhado",      kcal: 165, prot: 31.0, carb: 0.0,  gord: 3.6 },
      { id: "a4",  nome: "Ovo cozido",           kcal: 155, prot: 13.0, carb: 1.1,  gord: 11.0 },
      { id: "a5",  nome: "Pão francês",          kcal: 300, prot: 8.0,  carb: 58.6, gord: 3.1 },
      { id: "a6",  nome: "Banana nanica",        kcal: 92,  prot: 1.4,  carb: 23.8, gord: 0.1 },
      { id: "a7",  nome: "Maçã",                 kcal: 56,  prot: 0.3,  carb: 15.2, gord: 0.0 },
      { id: "a8",  nome: "Leite integral",       kcal: 61,  prot: 2.9,  carb: 4.3,  gord: 3.5 },
      { id: "a9",  nome: "Queijo mussarela",     kcal: 280, prot: 22.0, carb: 3.0,  gord: 20.0 },
      { id: "a10", nome: "Carne moída magra",    kcal: 215, prot: 26.5, carb: 0.0,  gord: 11.9 },
      { id: "a11", nome: "Batata cozida",        kcal: 52,  prot: 1.2,  carb: 11.9, gord: 0.0 },
      { id: "a12", nome: "Batata-doce cozida",   kcal: 77,  prot: 0.6,  carb: 18.4, gord: 0.1 },
      { id: "a13", nome: "Macarrão cozido",      kcal: 102, prot: 3.4,  carb: 19.9, gord: 1.3 },
      { id: "a14", nome: "Tomate",               kcal: 15,  prot: 1.1,  carb: 3.1,  gord: 0.2 },
      { id: "a15", nome: "Alface americana",     kcal: 11,  prot: 0.8,  carb: 1.7,  gord: 0.2 },
      { id: "a16", nome: "Brócolis cozido",      kcal: 25,  prot: 2.1,  carb: 4.0,  gord: 0.4 },
      { id: "a17", nome: "Aveia em flocos",      kcal: 394, prot: 13.9, carb: 67.0, gord: 8.5 },
      { id: "a18", nome: "Iogurte natural",      kcal: 51,  prot: 4.1,  carb: 4.7,  gord: 1.5 },
      { id: "a19", nome: "Atum em água",         kcal: 116, prot: 25.5, carb: 0.0,  gord: 0.8 },
      { id: "a20", nome: "Azeite de oliva",      kcal: 884, prot: 0.0,  carb: 0.0,  gord: 100.0 }
    ];

    function nutriApp() {
      return {
        alimentos: [],
        refeicoes: [],

        init() {
          // Load alimentos com fallback pro seed
          try {
            const raw = localStorage.getItem('nutri_alimentos');
            this.alimentos = raw ? JSON.parse(raw) : [...ALIMENTOS_INICIAIS];
          } catch (e) {
            console.warn('localStorage corrompido, usando seed:', e);
            this.alimentos = [...ALIMENTOS_INICIAIS];
          }

          // Load refeições
          try {
            const raw = localStorage.getItem('nutri_refeicoes');
            this.refeicoes = raw ? JSON.parse(raw) : [];
          } catch (e) {
            console.warn('localStorage corrompido (refeições):', e);
            this.refeicoes = [];
          }

          // Auto-persist quando muda
          this.$watch('alimentos', v => localStorage.setItem('nutri_alimentos', JSON.stringify(v)), { deep: true });
          this.$watch('refeicoes',  v => localStorage.setItem('nutri_refeicoes',  JSON.stringify(v)), { deep: true });
        }
      };
    }
  </script>
</body>
```

- [ ] **Step 2: Recarregar browser e verificar**

Recarregue `index.html`.

**Esperado:** Texto "Estado: 20 alimentos / 0 refeições". Abra DevTools → Application → Local Storage → arquivo local; deve ter `nutri_alimentos` com 20 itens e (após algum trigger) `nutri_refeicoes`. Sem erros no console.

> **Dica de reset:** se quiser zerar pra testar do zero, no console: `localStorage.clear(); location.reload();`

- [ ] **Step 3: Commit (opcional)**

```bash
git add index.html && git commit -m "task 2: alpine data layer with seed and localStorage"
```

---

## Task 3: Layout esqueleto — 2 colunas + rodapé

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (substituir o conteúdo interno de `x-data="nutriApp()"`)

- [ ] **Step 1: Substituir o conteúdo placeholder pelas 3 seções**

No `index.html`, dentro de `<div x-data="nutriApp()" x-init="init()">`, substitua o `<p>` de estado por:

```html
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">

        <!-- COLUNA ESQUERDA: Alimentos -->
        <section>
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-2xl serif-italic" style="color: var(--primary)">Alimentos</h2>
            <button class="btn-primary text-sm">+ Novo alimento</button>
          </div>
          <div class="space-y-2">
            <p class="text-sm" style="color: var(--text-muted)">Lista de alimentos virá aqui (Task 4)</p>
          </div>
        </section>

        <!-- COLUNA DIREITA: Construtor de refeição -->
        <section>
          <h2 class="text-2xl serif-italic mb-3" style="color: var(--primary)">Nova refeição</h2>
          <div class="card">
            <p class="text-sm" style="color: var(--text-muted)">Construtor virá aqui (Task 6)</p>
          </div>
        </section>

      </div>

      <!-- RODAPÉ: Refeições salvas -->
      <section class="mt-8">
        <h2 class="text-2xl serif-italic mb-3" style="color: var(--primary)">Refeições salvas</h2>
        <p class="text-sm" style="color: var(--text-muted)">Refeições virão aqui (Task 8)</p>
      </section>
```

- [ ] **Step 2: Verificar no browser**

Recarregue. **Esperado:** 2 colunas lado a lado (em telas ≥1024px), título "Alimentos" à esquerda com botão verde "+ Novo alimento", título "Nova refeição" à direita com card placeholder. Abaixo, seção "Refeições salvas". Layout limpo, espaçado.

- [ ] **Step 3: Commit (opcional)**

```bash
git add index.html && git commit -m "task 3: 2-column layout skeleton"
```

---

## Task 4: Renderizar lista de alimentos

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (substituir o placeholder dentro de `<section>` da coluna esquerda)

- [ ] **Step 1: Substituir placeholder pelo `x-for` dos alimentos**

Substitua:

```html
          <div class="space-y-2">
            <p class="text-sm" style="color: var(--text-muted)">Lista de alimentos virá aqui (Task 4)</p>
          </div>
```

por:

```html
          <div class="space-y-2 max-h-[600px] overflow-y-auto pr-1">
            <template x-for="alimento in alimentos" :key="alimento.id">
              <div class="card flex items-start justify-between gap-3">
                <div class="flex-1 min-w-0">
                  <div class="font-semibold" x-text="alimento.nome"></div>
                  <div class="text-sm mt-1" style="color: var(--text-muted)">
                    <span x-text="alimento.kcal"></span> kcal
                    <span class="ml-1 badge">por 100g</span>
                  </div>
                  <div class="text-xs mt-1" style="color: var(--text-muted)">
                    P: <span x-text="alimento.prot"></span>g •
                    C: <span x-text="alimento.carb"></span>g •
                    G: <span x-text="alimento.gord"></span>g
                  </div>
                </div>
                <!-- botões editar/deletar virão na Task 9 -->
              </div>
            </template>
            <template x-if="alimentos.length === 0">
              <p class="text-sm italic" style="color: var(--text-muted)">Nenhum alimento cadastrado ainda.</p>
            </template>
          </div>
```

- [ ] **Step 2: Verificar no browser**

Recarregue. **Esperado:** 20 cards de alimentos visíveis na coluna esquerda. Cada card mostra nome (bold), "X kcal por 100g", e linha menor com "P: ... C: ... G: ...". Coluna rolavel se passar dos 600px.

- [ ] **Step 3: Commit (opcional)**

```bash
git add index.html && git commit -m "task 4: render alimentos list"
```

---

## Task 5: Form cadastrar alimento (inline expansível)

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (estender state + adicionar form acima da lista)

- [ ] **Step 1: Estender o state com estado do form**

No objeto retornado por `nutriApp()`, depois de `refeicoes: [],` e antes de `init()`, adicione:

```js
        // Form de cadastro/edição de alimento
        showAlimentoForm: false,
        editingAlimentoId: null,
        novoAlimento: { nome: '', kcal: '', prot: '', carb: '', gord: '' },

        abrirFormNovo() {
          this.editingAlimentoId = null;
          this.novoAlimento = { nome: '', kcal: '', prot: '', carb: '', gord: '' };
          this.showAlimentoForm = true;
        },

        cancelarForm() {
          this.showAlimentoForm = false;
          this.editingAlimentoId = null;
        },

        salvarAlimento() {
          const a = this.novoAlimento;
          if (!a.nome.trim()) return;
          const novo = {
            id: this.editingAlimentoId || ('a' + Date.now()),
            nome: a.nome.trim(),
            kcal: Number(a.kcal) || 0,
            prot: Number(a.prot) || 0,
            carb: Number(a.carb) || 0,
            gord: Number(a.gord) || 0
          };
          if (this.editingAlimentoId) {
            const i = this.alimentos.findIndex(x => x.id === this.editingAlimentoId);
            if (i !== -1) this.alimentos.splice(i, 1, novo);
          } else {
            this.alimentos.unshift(novo);
          }
          this.cancelarForm();
        }
```

- [ ] **Step 2: Conectar o botão "+ Novo alimento" e adicionar form inline**

Na coluna esquerda, substitua:

```html
            <button class="btn-primary text-sm">+ Novo alimento</button>
          </div>
          <div class="space-y-2 max-h-[600px] overflow-y-auto pr-1">
```

por:

```html
            <button class="btn-primary text-sm" @click="abrirFormNovo()" x-show="!showAlimentoForm">+ Novo alimento</button>
          </div>

          <!-- Form de cadastro/edição inline -->
          <div x-show="showAlimentoForm" class="card mb-3" x-transition>
            <h3 class="font-semibold mb-2" x-text="editingAlimentoId ? 'Editar alimento' : 'Novo alimento'"></h3>
            <div class="space-y-2">
              <input class="input" type="text" placeholder="Nome (ex: Frango grelhado)" x-model="novoAlimento.nome" />
              <div class="grid grid-cols-4 gap-2">
                <input class="input" type="number" min="0" step="0.1" placeholder="kcal/100g" x-model="novoAlimento.kcal" />
                <input class="input" type="number" min="0" step="0.1" placeholder="Prot g" x-model="novoAlimento.prot" />
                <input class="input" type="number" min="0" step="0.1" placeholder="Carb g" x-model="novoAlimento.carb" />
                <input class="input" type="number" min="0" step="0.1" placeholder="Gord g" x-model="novoAlimento.gord" />
              </div>
              <div class="flex gap-2 pt-1">
                <button class="btn-primary text-sm" @click="salvarAlimento()" :disabled="!novoAlimento.nome.trim()">Salvar</button>
                <button class="btn-ghost text-sm" @click="cancelarForm()">Cancelar</button>
              </div>
            </div>
          </div>

          <div class="space-y-2 max-h-[600px] overflow-y-auto pr-1">
```

- [ ] **Step 3: Verificar no browser**

Recarregue. **Esperado:**
1. Clica em "+ Novo alimento" → o botão desaparece e o form aparece com 5 campos.
2. Preenche "Pasta de amendoim", 588 kcal, 25 prot, 20 carb, 50 gord → clica Salvar.
3. Form fecha, botão "+ Novo alimento" volta, "Pasta de amendoim" aparece no TOPO da lista.
4. Recarrega a página → "Pasta de amendoim" ainda lá (persistiu no localStorage).
5. Clicar "+ Novo alimento" sem nome → botão "Salvar" disabled.

- [ ] **Step 4: Commit (opcional)**

```bash
git add index.html && git commit -m "task 5: inline form to create alimento"
```

---

## Task 6: Construtor de refeição — adicionar/remover itens

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (estender state + substituir placeholder da coluna direita)

- [ ] **Step 1: Estender o state com estado do builder**

No objeto de `nutriApp()`, depois do `salvarAlimento() { ... }`, adicione (cuide com a vírgula entre métodos):

```js
        ,
        // Builder de refeição
        editingRefeicaoId: null,
        nomeRefeicao: '',
        itensRefeicao: [], // { alimentoId, quantidade_g }
        alimentoSelecionadoId: '',
        quantidadeNova: '',

        adicionarItemRefeicao() {
          const q = Number(this.quantidadeNova);
          if (!this.alimentoSelecionadoId || !(q > 0)) return;
          this.itensRefeicao.push({
            alimentoId: this.alimentoSelecionadoId,
            quantidade_g: q
          });
          this.alimentoSelecionadoId = '';
          this.quantidadeNova = '';
        },

        removerItemRefeicao(index) {
          this.itensRefeicao.splice(index, 1);
        },

        nomeAlimento(id) {
          const a = this.alimentos.find(x => x.id === id);
          return a ? a.nome : '(removido)';
        },

        kcalItem(item) {
          const a = this.alimentos.find(x => x.id === item.alimentoId);
          if (!a) return 0;
          return (a.kcal * item.quantidade_g) / 100;
        }
```

- [ ] **Step 2: Substituir placeholder da coluna direita pelo builder**

Substitua:

```html
          <div class="card">
            <p class="text-sm" style="color: var(--text-muted)">Construtor virá aqui (Task 6)</p>
          </div>
```

por:

```html
          <div class="card space-y-4">

            <input class="input" type="text" placeholder="Nome da refeição (ex: Almoço básico)" x-model="nomeRefeicao" />

            <!-- Seletor de item -->
            <div class="grid grid-cols-[1fr,100px,auto] gap-2 items-center">
              <select class="input" x-model="alimentoSelecionadoId">
                <option value="">Selecione um alimento...</option>
                <template x-for="alimento in alimentos" :key="alimento.id">
                  <option :value="alimento.id" x-text="alimento.nome"></option>
                </template>
              </select>
              <input class="input" type="number" min="0" step="1" placeholder="gramas" x-model="quantidadeNova" />
              <button class="btn-primary text-sm" @click="adicionarItemRefeicao()" :disabled="!alimentoSelecionadoId || !(Number(quantidadeNova) > 0)">+</button>
            </div>

            <!-- Lista de itens da refeição -->
            <div x-show="itensRefeicao.length > 0" class="space-y-1.5">
              <h3 class="text-sm font-semibold" style="color: var(--text-muted)">Itens</h3>
              <template x-for="(item, idx) in itensRefeicao" :key="idx">
                <div class="flex items-center justify-between py-1.5 px-3 rounded" style="background: #fafaf7">
                  <div class="text-sm">
                    <span x-text="nomeAlimento(item.alimentoId)"></span>
                    <span style="color: var(--text-muted)" x-text="`${item.quantidade_g}g`"></span>
                  </div>
                  <div class="flex items-center gap-3">
                    <span class="text-sm font-semibold" x-text="`${kcalItem(item).toFixed(0)} kcal`"></span>
                    <button class="text-sm" style="color: var(--text-muted)" @click="removerItemRefeicao(idx)">×</button>
                  </div>
                </div>
              </template>
            </div>

            <p x-show="itensRefeicao.length === 0" class="text-sm italic" style="color: var(--text-muted)">
              Selecione um alimento e quantidade pra começar.
            </p>

            <!-- Bloco de totais virá na Task 7 -->
            <!-- Botão Salvar refeição virá na Task 8 -->

          </div>
```

- [ ] **Step 3: Verificar no browser**

Recarregue. **Esperado:**
1. Coluna direita mostra: input de nome, dropdown com os 20 alimentos, input de gramas, botão `+`.
2. Selecione "Frango grelhado", digite "150", clique `+`.
3. Item aparece: "Frango grelhado 150g — 248 kcal" (165 × 1.5 = 247.5 → 248).
4. Adicione "Arroz cozido" 100g → "Arroz cozido 100g — 130 kcal".
5. Clica no `×` ao lado de um item → item some.
6. Sem item selecionado ou quantidade ≤ 0 → botão `+` disabled.

- [ ] **Step 4: Commit (opcional)**

```bash
git add index.html && git commit -m "task 6: meal builder with add/remove items"
```

---

## Task 7: Cálculos + totais + barras de macros

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (adicionar computed methods + bloco de totais)

- [ ] **Step 1: Adicionar métodos de cálculo de totais**

No objeto de `nutriApp()`, depois de `kcalItem(item) { ... }`, adicione:

```js
        ,
        totalKcal() {
          return this.itensRefeicao.reduce((s, item) => s + this.kcalItem(item), 0);
        },

        totalMacro(macro) {
          // macro: 'prot' | 'carb' | 'gord'
          return this.itensRefeicao.reduce((s, item) => {
            const a = this.alimentos.find(x => x.id === item.alimentoId);
            if (!a) return s;
            return s + (a[macro] * item.quantidade_g) / 100;
          }, 0);
        },

        pctMacro(macro) {
          // % calórica do macro no total de kcal-macros (4/4/9)
          const prot = this.totalMacro('prot') * 4;
          const carb = this.totalMacro('carb') * 4;
          const gord = this.totalMacro('gord') * 9;
          const total = prot + carb + gord;
          if (total === 0) return 0;
          const val = macro === 'prot' ? prot : macro === 'carb' ? carb : gord;
          return (val / total) * 100;
        }
```

- [ ] **Step 2: Adicionar bloco de totais no card do builder**

No card da coluna direita, no comentário `<!-- Bloco de totais virá na Task 7 -->`, substitua por:

```html
            <!-- Bloco de totais -->
            <div x-show="itensRefeicao.length > 0" class="pt-3 border-t" style="border-color: var(--border)">
              <div class="flex items-baseline gap-2 mb-3">
                <span class="text-4xl font-bold serif-italic" style="color: var(--primary)" x-text="totalKcal().toFixed(0)"></span>
                <span class="text-lg" style="color: var(--text-muted)">kcal</span>
              </div>

              <div class="space-y-2">
                <!-- Proteína -->
                <div>
                  <div class="flex justify-between text-sm mb-1">
                    <span>Proteína <span style="color: var(--text-muted)" x-text="`${totalMacro('prot').toFixed(1)}g`"></span></span>
                    <span class="font-medium" x-text="`${pctMacro('prot').toFixed(0)}%`"></span>
                  </div>
                  <div class="w-full h-2 rounded-full overflow-hidden" style="background: var(--border)">
                    <div class="h-full rounded-full transition-all duration-300" :style="`width: ${pctMacro('prot')}%; background: var(--bar-prot)`"></div>
                  </div>
                </div>
                <!-- Carboidrato -->
                <div>
                  <div class="flex justify-between text-sm mb-1">
                    <span>Carboidrato <span style="color: var(--text-muted)" x-text="`${totalMacro('carb').toFixed(1)}g`"></span></span>
                    <span class="font-medium" x-text="`${pctMacro('carb').toFixed(0)}%`"></span>
                  </div>
                  <div class="w-full h-2 rounded-full overflow-hidden" style="background: var(--border)">
                    <div class="h-full rounded-full transition-all duration-300" :style="`width: ${pctMacro('carb')}%; background: var(--bar-carb)`"></div>
                  </div>
                </div>
                <!-- Gordura -->
                <div>
                  <div class="flex justify-between text-sm mb-1">
                    <span>Gordura <span style="color: var(--text-muted)" x-text="`${totalMacro('gord').toFixed(1)}g`"></span></span>
                    <span class="font-medium" x-text="`${pctMacro('gord').toFixed(0)}%`"></span>
                  </div>
                  <div class="w-full h-2 rounded-full overflow-hidden" style="background: var(--border)">
                    <div class="h-full rounded-full transition-all duration-300" :style="`width: ${pctMacro('gord')}%; background: var(--bar-gord)`"></div>
                  </div>
                </div>
              </div>
            </div>
```

- [ ] **Step 3: Verificar no browser**

Recarregue. Monte uma refeição: Frango 150g + Arroz 100g.

**Esperado:**
- Número grande de calorias: **378 kcal** (248+130).
- Barra Proteína: ~49g, ~52%.
- Barra Carboidrato: ~28g, ~30%.
- Barra Gordura: ~6g, ~17-18%.
- **Animação:** ao mudar quantidade ou adicionar/remover item, as barras crescem/encolhem suavemente (transição 300ms). Esse é o "wow moment" da demo.

- [ ] **Step 4: Commit (opcional)**

```bash
git add index.html && git commit -m "task 7: live totals and macro bars with % calórica"
```

---

## Task 8: Salvar refeição + listar no rodapé

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (estender state + botão Salvar + rodapé)

- [ ] **Step 1: Adicionar métodos de save/clear do builder**

No objeto de `nutriApp()`, depois de `pctMacro(macro) { ... }`, adicione:

```js
        ,
        salvarRefeicao() {
          if (!this.nomeRefeicao.trim() || this.itensRefeicao.length === 0) return;
          const nova = {
            id: this.editingRefeicaoId || ('r' + Date.now()),
            nome: this.nomeRefeicao.trim(),
            itens: this.itensRefeicao.map(i => ({ ...i }))
          };
          if (this.editingRefeicaoId) {
            const i = this.refeicoes.findIndex(x => x.id === this.editingRefeicaoId);
            if (i !== -1) this.refeicoes.splice(i, 1, nova);
          } else {
            this.refeicoes.unshift(nova);
          }
          this.limparBuilder();
        },

        limparBuilder() {
          this.editingRefeicaoId = null;
          this.nomeRefeicao = '';
          this.itensRefeicao = [];
          this.alimentoSelecionadoId = '';
          this.quantidadeNova = '';
        },

        kcalRefeicao(ref) {
          return ref.itens.reduce((s, item) => {
            const a = this.alimentos.find(x => x.id === item.alimentoId);
            return a ? s + (a.kcal * item.quantidade_g) / 100 : s;
          }, 0);
        }
```

- [ ] **Step 2: Adicionar botão "Salvar refeição" no card do builder**

No final do card do builder (depois do bloco de totais, antes do `</div>` que fecha o card), no comentário `<!-- Botão Salvar refeição virá na Task 8 -->`, substitua por:

```html
            <!-- Botão Salvar refeição -->
            <div class="pt-2 flex gap-2">
              <button class="btn-primary"
                      @click="salvarRefeicao()"
                      :disabled="!nomeRefeicao.trim() || itensRefeicao.length === 0">
                <span x-text="editingRefeicaoId ? 'Atualizar refeição' : 'Salvar refeição'"></span>
              </button>
              <button class="btn-ghost" @click="limparBuilder()" x-show="itensRefeicao.length > 0 || nomeRefeicao">
                Limpar
              </button>
            </div>
```

- [ ] **Step 3: Substituir o placeholder da seção de refeições salvas**

No final do `<main>`, substitua:

```html
      <section class="mt-8">
        <h2 class="text-2xl serif-italic mb-3" style="color: var(--primary)">Refeições salvas</h2>
        <p class="text-sm" style="color: var(--text-muted)">Refeições virão aqui (Task 8)</p>
      </section>
```

por:

```html
      <section class="mt-8">
        <h2 class="text-2xl serif-italic mb-3" style="color: var(--primary)">Refeições salvas</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
          <template x-for="ref in refeicoes" :key="ref.id">
            <div class="card">
              <div class="font-semibold" x-text="ref.nome"></div>
              <div class="text-sm mt-1" style="color: var(--text-muted)">
                <span x-text="kcalRefeicao(ref).toFixed(0)"></span> kcal •
                <span x-text="ref.itens.length"></span> item(ns)
              </div>
              <!-- botões editar/deletar virão na Task 10 -->
            </div>
          </template>
          <template x-if="refeicoes.length === 0">
            <p class="text-sm italic" style="color: var(--text-muted)">Nenhuma refeição salva.</p>
          </template>
        </div>
      </section>
```

- [ ] **Step 4: Verificar no browser**

Recarregue. Monte "Almoço teste" com Frango 150g + Arroz 100g. Clique "Salvar refeição".

**Esperado:**
- Card "Almoço teste — 378 kcal — 2 item(ns)" aparece na seção de baixo.
- Builder limpa (volta ao estado vazio).
- Recarrega → refeição persiste.
- Tenta salvar sem nome ou sem itens → botão "Salvar refeição" disabled.

- [ ] **Step 5: Commit (opcional)**

```bash
git add index.html && git commit -m "task 8: save meal and render saved meals grid"
```

---

## Task 9: Editar alimento + bloquear delete em uso

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (adicionar métodos + botões nos cards de alimento)

- [ ] **Step 1: Adicionar métodos de editar/deletar alimento**

No objeto de `nutriApp()`, depois de `kcalRefeicao(ref) { ... }`, adicione:

```js
        ,
        editarAlimento(id) {
          const a = this.alimentos.find(x => x.id === id);
          if (!a) return;
          this.editingAlimentoId = id;
          this.novoAlimento = {
            nome: a.nome, kcal: a.kcal, prot: a.prot, carb: a.carb, gord: a.gord
          };
          this.showAlimentoForm = true;
        },

        refeicoesQueUsam(alimentoId) {
          return this.refeicoes.filter(r => r.itens.some(i => i.alimentoId === alimentoId));
        },

        deletarAlimento(id) {
          const emUso = this.refeicoesQueUsam(id);
          if (emUso.length > 0) {
            alert(`Não dá pra remover: esse alimento está em ${emUso.length} refeição(ões):\n\n${emUso.map(r => '• ' + r.nome).join('\n')}\n\nRemova de lá primeiro.`);
            return;
          }
          const a = this.alimentos.find(x => x.id === id);
          if (!confirm(`Remover "${a?.nome}"?`)) return;
          this.alimentos = this.alimentos.filter(x => x.id !== id);
        }
```

- [ ] **Step 2: Adicionar botões editar/deletar nos cards de alimento**

No `<template x-for="alimento in alimentos">` (Task 4), depois do `</div>` que fecha `flex-1 min-w-0` e antes do `</div>` que fecha o card, substitua o comentário `<!-- botões editar/deletar virão na Task 9 -->` por:

```html
                <div class="flex flex-col gap-1 shrink-0">
                  <button class="text-xs px-2 py-1 rounded hover:bg-stone-100" style="color: var(--text-muted)" @click="editarAlimento(alimento.id)">editar</button>
                  <button class="text-xs px-2 py-1 rounded hover:bg-stone-100" style="color: var(--text-muted)" @click="deletarAlimento(alimento.id)">deletar</button>
                </div>
```

- [ ] **Step 3: Verificar no browser**

Recarregue.

**Esperado:**
1. Cada card de alimento agora tem botões "editar" e "deletar" à direita.
2. Clique "editar" no Arroz → form expande pré-preenchido com "Arroz cozido", 130, 2.7, 28.2, 0.3. Título do form muda pra "Editar alimento".
3. Mude kcal pra 200 → Salvar → card do Arroz atualiza pra "200 kcal". Se você tiver uma refeição salva com Arroz, **os kcal dela atualizam automaticamente** ao recalcular.
4. Crie uma refeição com Frango → tente deletar Frango → alert aparece "Não dá pra remover... está em 1 refeição".
5. Tente deletar um alimento que não está em refeição alguma → confirm → remove.

- [ ] **Step 4: Commit (opcional)**

```bash
git add index.html && git commit -m "task 9: edit and delete alimento (with use-blocking)"
```

---

## Task 10: Editar/Deletar refeição salva + polish final

**Files:**
- Modify: `/Users/marceloferro/pasta_aula_mba/index.html` (métodos + botões nos cards de refeição salva)

- [ ] **Step 1: Adicionar métodos de editar/deletar refeição**

No objeto de `nutriApp()`, depois de `deletarAlimento(id) { ... }`, adicione:

```js
        ,
        editarRefeicao(id) {
          const r = this.refeicoes.find(x => x.id === id);
          if (!r) return;
          this.editingRefeicaoId = id;
          this.nomeRefeicao = r.nome;
          this.itensRefeicao = r.itens.map(i => ({ ...i }));
          // Scroll suave pro topo
          window.scrollTo({ top: 0, behavior: 'smooth' });
        },

        deletarRefeicao(id) {
          const r = this.refeicoes.find(x => x.id === id);
          if (!confirm(`Remover refeição "${r?.nome}"?`)) return;
          this.refeicoes = this.refeicoes.filter(x => x.id !== id);
        }
```

- [ ] **Step 2: Adicionar botões nos cards de refeição salva**

No `<template x-for="ref in refeicoes">`, depois do `<div class="text-sm mt-1">...</div>`, antes do `</div>` que fecha o card, substitua o comentário `<!-- botões editar/deletar virão na Task 10 -->` por:

```html
              <div class="flex gap-2 mt-2 pt-2 border-t" style="border-color: var(--border)">
                <button class="text-xs px-2 py-1 rounded hover:bg-stone-100" style="color: var(--text-muted)" @click="editarRefeicao(ref.id)">editar</button>
                <button class="text-xs px-2 py-1 rounded hover:bg-stone-100" style="color: var(--text-muted)" @click="deletarRefeicao(ref.id)">deletar</button>
              </div>
```

- [ ] **Step 3: Polish final — empty state e ajuste do botão "+ Novo alimento"**

Verifique:
- Catálogo vazio: já tem o `<template x-if="alimentos.length === 0">` da Task 4.
- Refeições vazias: já tem o `<template x-if="refeicoes.length === 0">` da Task 8.

Adicione no `<style>` do `<head>` (não há substituição necessária se já tem o estilo do `.input:focus`):

```css
    /* Reduced motion */
    @media (prefers-reduced-motion: reduce) {
      .transition-all { transition: none !important; }
    }
```

- [ ] **Step 4: Verificar no browser — fluxo completo de demo**

Recarregue. Faça o fluxo de demo end-to-end:

1. **Cadastrar 1 alimento novo:** "Pasta de amendoim", 588, 25, 20, 50 → Salvar. ✓ Aparece no topo.
2. **Montar refeição:** "Café reforçado" com Pão francês 50g + Pasta de amendoim 20g + Banana 100g → adiciona cada um. ✓ Totais atualizam ao vivo, barras animam.
3. **Salvar refeição:** vê no rodapé.
4. **Editar alimento existente:** edita Pão francês kcal de 300 pra 320. ✓ Vê na refeição salva o kcal recalcular (Pão 50g de 150 vira 160).
5. **Tentar deletar alimento em uso:** alert bloqueia.
6. **Editar refeição:** clica editar na refeição salva, builder carrega, scroll vai pro topo. Muda quantidade de banana pra 150g → Atualizar. Refeição no rodapé reflete.
7. **Deletar refeição:** confirm → some.
8. **Reload:** tudo persiste exceto o que foi deletado.

- [ ] **Step 5: Commit final (opcional)**

```bash
git add index.html && git commit -m "task 10: edit/delete refeição + polish"
```

---

## Self-Review

**1. Spec coverage**

| Spec section | Coberta em |
|---|---|
| §3 Arquitetura (1 arquivo, Alpine+Tailwind CDN, localStorage) | Task 1, 2 |
| §4 Visual (paleta Editorial Wellness, fontes) | Task 1 |
| §5 Modelo de dados (alimentos, refeições, IDs, referência viva) | Task 2 (seed) + Task 5/8 (CRUD) |
| §6 Layout (2 colunas + rodapé) | Task 3 |
| §7.1 Cadastrar alimento | Task 5 |
| §7.2 Editar alimento (live link) | Task 9 |
| §7.3 Deletar alimento (bloqueio em uso) | Task 9 |
| §7.4 Montar refeição | Task 6 |
| §7.5 Salvar refeição | Task 8 |
| §7.6 Editar refeição | Task 10 |
| §7.7 Deletar refeição | Task 10 |
| §8 Cálculos (kcal, macros, % calórica) | Task 7 |
| §9 Edge cases | Task 5/6/7/8/9 (botões disabled, divisão por zero, localStorage corrompido em Task 2) |

Cobertura completa. Nota didática opcional (kcal_macros vs total_kcal mostrar tooltip se divergente >2%) **não foi implementada** — fica como extensão se sobrar tempo, conforme spec marcava como opcional.

**2. Placeholder scan**

Sem `TBD`, `TODO`, ou "implementar depois". Cada step tem código completo. Único item explicitamente opcional: nota didática mencionada em §8 (não bloqueia entrega).

**3. Type consistency**

- IDs: `alimento.id`, `refeicao.id` — string, consistente em todas as tasks.
- Methods: `salvarAlimento`, `editarAlimento`, `deletarAlimento`, `salvarRefeicao`, `editarRefeicao`, `deletarRefeicao`, `limparBuilder`, `nomeAlimento`, `kcalItem`, `totalKcal`, `totalMacro`, `pctMacro`, `kcalRefeicao`, `refeicoesQueUsam`, `abrirFormNovo`, `cancelarForm`, `adicionarItemRefeicao`, `removerItemRefeicao` — usados consistentemente.
- Estado: `editingAlimentoId`, `editingRefeicaoId`, `showAlimentoForm` — consistentes.

OK, sem inconsistências.

---

## Plano de fallback (se atrasar)

Se durante a implementação você passar de 30 min, corte nesta ordem:
1. **Task 10 (editar/deletar refeição)** — deixa só Salvar + Deletar.
2. **Task 9 parcial** — corta editar alimento, mantém só deletar (com bloqueio em uso).
3. **Última opção:** corta as barras de macros animadas (Task 7) e mostra só números. Mas isso tira o "wow moment", então **mantenha as barras** mesmo se cortar editing.
