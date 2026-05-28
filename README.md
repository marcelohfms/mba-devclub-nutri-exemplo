# NutriDemo — App de Nutrição (MBA Devclub)

Demo de aula do MBA de IA do Devclub: cadastro de alimentos, montagem de refeições e cálculo automático de calorias e macronutrientes (proteína, carboidrato, gordura).

App standalone em um único arquivo HTML — **zero build, zero servidor, zero banco**. Tudo roda no navegador.

## Como rodar

Você só precisa de um navegador moderno (Chrome, Firefox, Safari, Edge — qualquer versão dos últimos 3 anos serve).

### Opção 1: duplo clique

1. Clone o repo (ou baixe como ZIP):
   ```bash
   git clone https://github.com/marcelohfms/mba-devclub-nutri-exemplo.git
   cd mba-devclub-nutri-exemplo
   ```
2. Dê duplo clique no arquivo `index.html`. O navegador abre direto.

### Opção 2: via terminal

**macOS:**
```bash
open index.html
```

**Linux:**
```bash
xdg-open index.html
```

**Windows (PowerShell):**
```powershell
Invoke-Item index.html
# ou simplesmente:
.\index.html
```

**Windows (cmd.exe):**
```cmd
start index.html
```

### Opção 3: servidor local (opcional)

Se preferir servir via HTTP (alguns navegadores reclamam de `file://` com módulos):

**macOS / Linux:**
```bash
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

**Windows (PowerShell ou cmd.exe):**
```powershell
python -m http.server 8000
# depois acesse http://localhost:8000
```

> Se o comando `python` não for reconhecido no Windows, instale o Python pela Microsoft Store ou em [python.org](https://www.python.org/downloads/). Alternativa: `py -m http.server 8000`.

Não é necessário pra esse projeto — `file://` funciona porque tudo carrega via CDN.

## O que tem dentro

- 20 alimentos brasileiros pré-cadastrados (arroz, feijão, frango, ovo, pão francês, etc.)
- Cadastro/edição/remoção de alimentos
- Construtor de refeição com cálculo de calorias e macros **ao vivo** conforme você ajusta quantidades
- Barras horizontais com % calórica de cada macro (proteína/carbo/gordura)
- Persistência local via `localStorage` (sobrevive a reloads)
- Refeições salvas listadas no rodapé, editáveis
- Totalizador de **todas as refeições** com gráfico de rosca (SVG puro)
- Bloqueio de delete de alimento em uso (integridade referencial)

## Stack

- HTML5 + JavaScript puro
- [Alpine.js 3.x](https://alpinejs.dev/) para reatividade declarativa (via CDN)
- [Tailwind CSS 3.x](https://tailwindcss.com/) para estilização (via CDN)
- [Google Fonts](https://fonts.google.com/): Fraunces (serifa) + Inter (sans)
- Persistência: `localStorage` (chaves `nutri_alimentos` e `nutri_refeicoes`)

Tudo carregado via CDN. Não há `node_modules`, não há build, não há servidor.

## Reset / Estado limpo

Pra voltar ao estado inicial (20 alimentos seed, zero refeições), abra o console do navegador (F12) e rode:

```javascript
localStorage.clear();
location.reload();
```

## Estrutura do projeto

```
.
├── index.html                   # App inteiro (HTML + JS + CSS)
├── README.md                    # Este arquivo
└── docs/
    └── superpowers/
        ├── specs/               # Design doc validado
        └── plans/               # Plano de implementação task-by-task
```

## Contexto da aula

Esse app foi pensado como demo **propositalmente sem IA**, pra servir de base nas próximas aulas que adicionam IA por cima (ex: reconhecer alimento por foto, gerar refeições por restrição alimentar, validar coerência nutricional).
