# unfuck-my-desktop

> "Seu Desktop tem 150 itens? Eu também tinha. Essa é a história de como consertei isso."

---

## O Problema

Era uma sexta-feira normal. Eu precisava encontrar um PDF. Um único PDF. Abri o Desktop e encontrei:

- **30 PDFs** (relatórios, laudos, OKRs, TCCs, currículos)
- **23 Markdowns** (análises, planos, cheatsheets, manifestos)
- **17 atalhos** (metade eu nem lembrava o que era)
- **9 PNGs** (screenshots sem nome, vitórias no Dota, "13.png")
- **9 JSONs** (dumps de API que eu jurava que tinha deletado)
- **6 scripts Python** (v1 e v2 do mesmo script, lado a lado)
- **3 executáveis** (Firefox.exe? ngrok.exe? Numa área de trabalho?)
- **Repos inteiros** (8.5 GB de código clonado direto no Desktop)
- **1 arquivo** chamado `fa1c08c2b7e314fba2f985e4b638f020.webp` (até hoje não sei o que era)

Total: **~150 itens**. Meu Desktop era o equivalente digital de uma gaveta de tralhas.

O wallpaper? Um Nissan GT-R numa floresta. Bonito, mas não dizia absolutamente nada sobre quem eu sou.

**Alguma coisa precisava mudar.**

---

## O Resultado

| Antes | Depois |
|-------|--------|
| ~150 itens soltos | 6 pastas organizadas |
| Wallpaper genérico de carro | Fractal holonômico que reflete quem eu sou |
| Zero atalhos de teclado | Tudo a 2 teclas de distância |
| Sticky Notes solto | Obsidian com captura rápida |
| "Cadê aquele arquivo?" | Everything encontra em 50ms |

---

## O Que Eu Fiz

### 1. Organizei tudo por contexto, não por tipo

O erro clássico: criar pastas por tipo de arquivo (`/PDFs`, `/Imagens`, `/Docs`). Isso te obriga a lembrar **o que** algo é antes de saber **onde** está.

A solução: organizar por **contexto de vida**.

```
Desktop/
├── dev/              # Código e repos
│   ├── superlogica/  # Trabalho
│   ├── opensource/   # Node.js core, etc.
│   ├── holonomic/    # Projetos pessoais
│   ├── side-projects/# Dota draft analyzer, etc.
│   └── sandbox/      # Experimentos descartáveis
│
├── docs/             # Documentos organizados
│   ├── superlogica/  # Arquitetura, Jira, relatórios, analytics
│   ├── ai-research/  # Pesquisas de IA/LLM
│   ├── career/       # CVs, planos, contribuições OSS
│   ├── learning/     # Livros, study guides, bootcamps
│   └── holonomic-book/ # Meu livro
│
├── personal/         # Vida pessoal
│   ├── medical/      # Laudos, consultas
│   ├── financial/    # Certificados digitais, documentos
│   ├── academic/     # TCC, trabalhos da faculdade
│   ├── business/     # Projetos de negócio
│   └── fitness/      # Treino
│
├── tools/            # Scripts e executáveis portáveis
├── archive/          # Arquivo morto (OneDrive 2023-2024)
└── obsidian-vault/   # Second brain (PARA method)
```

**A regra:** se eu preciso de algo, eu sei em qual contexto da minha vida aquilo existe. Trabalho? `docs/superlogica/`. Saúde? `personal/medical/`. Código? `dev/`. Sem pensar.

---

### 2. Instalei 5 ferramentas que mudaram tudo

Todas gratuitas. Zero desculpa pra não usar.

#### [Flow Launcher](https://www.flowlauncher.com/) - `Alt + Space`

O assassino de ícones no Desktop. Você não precisa de **nenhum** atalho na área de trabalho quando tem um launcher.

`Alt + Space` > digita o nome > Enter. VS Code, Slack, Postman, qualquer coisa. Mais rápido que procurar com o mouse. Sempre.

> **Por que não PowerToys Run?** Flow Launcher tem plugin store integrada, comunidade maior, e plugins pra Everything, Obsidian, Shell. PowerToys Run é bom, mas o Flow é melhor.

**Instalar:** `winget install Flow-Launcher.Flow-Launcher`

---

#### [Everything](https://www.voidtools.com/) - `Ctrl + Alt + E`

Se você usa o Windows Search padrão, eu sinto muito por você.

Everything indexa **todos** os seus arquivos em segundos e retorna resultados enquanto você digita. É absurdamente rápido.

```
okr ext:pdf          > todos os PDFs com "okr" no nome
dm:today             > tudo que modifiquei hoje
auth0 path:docs      > "auth0" só dentro de docs/
size:>100mb          > achando o que tá comendo seu SSD
```

**Instalar:** `winget install voidtools.Everything`

---

#### [PowerToys](https://github.com/microsoft/PowerToys) - Vários atalhos

Canivete suíço da Microsoft. Uns 30 módulos, mas esses são os que eu realmente uso:

| Módulo | Atalho | O que faz |
|--------|--------|-----------|
| **FancyZones** | `Shift` + arrastar | Divide a tela em zonas customizadas |
| **Color Picker** | `Win + Shift + C` | Pega qualquer cor na tela (HEX, RGB, HSL) |
| **Peek** | `Ctrl + Space` | Preview de arquivo sem abrir (PDFs, imagens, código) |
| **Always On Top** | `Win + Ctrl + T` | Fixa janela no topo |
| **Text Extractor** | `Win + Shift + T` | OCR: extrai texto de qualquer lugar da tela |
| **File Locksmith** | Clique direito | Mostra quem tá travando o arquivo |
| **Advanced Paste** | `Win + Shift + V` | Cola como texto puro, JSON, Markdown |

**Instalar:** `winget install Microsoft.PowerToys`

---

#### [Ditto](https://ditto-cp.sourceforge.io/) - `Ctrl + Alt + V`

Histórico de clipboard ilimitado. Tudo que você copia fica salvo e pesquisável.

Copiou um trecho de código há 30 minutos e depois copiou outra coisa? Abre o Ditto, busca, cola. Simples.

O `Win + V` nativo do Windows tem limite de 25 itens. O Ditto não tem limite.

**Instalar:** `winget install Ditto.Ditto`

---

#### [EarTrumpet](https://eartrumpet.app/)

Controle de volume **por app**. Baixa o Slack sem mexer na música. Muta o Chrome mas mantém o terminal com som.

Clica no ícone de volume na system tray e ele substitui o mixer nativo com algo que realmente funciona.

**Instalar:** `winget install File-New-Project.EarTrumpet`

---

### 3. Criei atalhos consistentes

Todas as ferramentas seguem o mesmo padrão: `Ctrl + Alt + letra`.

| Atalho | App | Lógica |
|--------|-----|--------|
| `Ctrl + Alt + T` | [Windows Terminal](https://github.com/microsoft/terminal) | **T**erminal |
| `Ctrl + Alt + E` | [Everything](https://www.voidtools.com/) | **E**verything |
| `Ctrl + Alt + V` | [Ditto](https://ditto-cp.sourceforge.io/) | Colar com histórico (**V** de paste) |
| `Alt + Space` | [Flow Launcher](https://www.flowlauncher.com/) | Abrir qualquer coisa |
| `Win + Shift + C` | Color Picker ([PowerToys](https://github.com/microsoft/PowerToys)) | **C**or |
| `Win + Shift + T` | Text Extractor ([PowerToys](https://github.com/microsoft/PowerToys)) | **T**exto (OCR) |
| `Win + Ctrl + T` | Always On Top ([PowerToys](https://github.com/microsoft/PowerToys)) | **T**opo |

A consistência importa. Quando todos os atalhos seguem um padrão, você não precisa memorizar, você deduz.

---

### 4. Troquei o wallpaper por algo com significado

O Nissan GT-R era bonito. Mas meu Desktop não é uma revista de carros.

Eu escrevi [um livro](https://github.com/Felipeness/the-whole-and-the-part) sobre sistemas holonômicos, a ideia de que cada parte contém o todo, e o todo emerge das partes. Fractais, auto-similaridade, emergência.

Então troquei por um wallpaper que representa isso: uma espiral geométrica recursiva onde cada camada contém o mesmo padrão em escala menor. Dourado sobre navy escuro.

Quando alguém vê minha tela, entende que ali senta um arquiteto de sistemas, não um fã de carros.

Montei uma [coleção de 13 wallpapers](wallpapers/) com temas que fazem sentido pra quem pensa em sistemas:

| Tema | Arquivo |
|------|---------|
| Espiral recursiva dourada | `holonomic-fractal-spiral.jpg` |
| Rede neural cósmica | `fractal-emergence-teal.jpg` |
| Sacred geometry (sol/lua) | `sacred-geometry-celestial-sun-moon.png` |
| Eclipse minimalista | `sacred-geometry-moon-eclipse-minimal.jpg` |
| Line art geométrico | `sacred-geometry-line-art-shapes.jpg` |
| Túnel geométrico neon | `geometric-dark-neon-tunnel.jpg` |
| Mandelbrot deep zoom (20K!) | `mandelbrot-navy-gold.jpg` |
| Nebulosa fractal | `cosmic-nebula-fractal.png` |
| Murmuration (starlings) | `murmuration-emergence.jpg` |
| Micélio bioluminescente | `mycelium-bioluminescent.jpg` |
| Penrose tiling | `penrose-tiling-dark.jpg` |
| Kintsugi (reparo dourado) | `kintsugi-golden-repair.jpg` |
| Topologia de rede | `network-topology-dark.jpg` |

---

### 5. Otimizei a taskbar

Pequenas mudanças que fazem diferença:

- **Alinhamento à esquerda** - ícones não mudam de posição quando add/remove pins
- **Widgets desativados** - são ruído de notícia, não produtividade
- **Chat desativado** - já tenho Slack
- **Task View desativado** - uso `Win+Tab` quando preciso
- **Busca como ícone** - a barra completa desperdiça espaço (uso Flow Launcher)

---

### 6. Reestruturei meu [Obsidian](https://obsidian.md/)

Antes: 20 notas jogadas numa pasta com nome errado (`Obidian`).

Depois: vault estruturado com o [método PARA](https://fortelabs.com/blog/para/) + templates prontos.

```
obsidian-vault/
├── 000-Inbox/        # Captura rápida (substitui Sticky Notes)
├── 100-Projects/     # Projetos com prazo
├── 200-Areas/        # Responsabilidades contínuas
│   ├── architecture/ # ADRs, decisões técnicas
│   └── team-leadership/ # Brag document
├── 300-Resources/    # Material de referência
│   └── patterns/     # Design patterns, code smells
├── 400-Archive/      # Concluído/inativo
├── Daily/            # Daily notes
└── Templates/        # ADR, meeting, project, pattern, daily
```

**Plugins essenciais que instalei:**
- [QuickAdd](https://github.com/chhoumann/quickadd) - captura rápida via hotkey global (substitui Sticky Notes)
- [Dataview](https://github.com/blacksmithgu/obsidian-dataview) - query engine pro vault
- [Templater](https://github.com/SilentVoid13/Templater) - templates dinâmicos com JavaScript
- [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) - visualização de daily notes
- [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) - diagramas dentro do Obsidian
- [Obsidian Git](https://github.com/Vinzent03/obsidian-git) - backup automático

---

## Instalação Rápida

Se quiser replicar tudo de uma vez:

```powershell
# Ferramentas essenciais
winget install Microsoft.PowerToys
winget install voidtools.Everything
winget install Flow-Launcher.Flow-Launcher
winget install Ditto.Ditto
winget install File-New-Project.EarTrumpet

# Criar estrutura de pastas (adapte pro seu contexto)
mkdir dev, docs, personal, tools, archive
```

Depois configure os atalhos:
1. **[Flow Launcher](https://www.flowlauncher.com/)**: já vem com `Alt + Space`
2. **[Everything](https://www.voidtools.com/)**: Options > Keyboard > New Window Hotkey > `Ctrl+Alt+E`
3. **[Ditto](https://ditto-cp.sourceforge.io/)**: System tray > Options > Keyboard Shortcuts > `Ctrl+Alt+V`
4. **Terminal**: Crie um shortcut do `wt.exe` no Start Menu com hotkey `Ctrl+Alt+T`

---

## Links úteis

- [Flow Launcher](https://www.flowlauncher.com/) - Launcher universal
- [Everything](https://www.voidtools.com/) - Busca instantânea de arquivos
- [PowerToys](https://github.com/microsoft/PowerToys) - Canivete suíço da Microsoft
- [Ditto](https://ditto-cp.sourceforge.io/) - Clipboard manager
- [EarTrumpet](https://eartrumpet.app/) - Volume por app
- [Obsidian](https://obsidian.md/) - Second brain em Markdown
- [Método PARA](https://fortelabs.com/blog/para/) - Organização de conhecimento
- [The Whole and the Part](https://github.com/Felipeness/the-whole-and-the-part) - Meu livro sobre arquitetura holonômica

---

## Quem sou eu

**Felipe** - Solution Architect / Staff Engineer com 10+ anos de experiência. TypeScript, NestJS, React, Go. Contribuidor do [Node.js core](https://github.com/nodejs/node). Autor de [The Whole and the Part](https://github.com/Felipeness/the-whole-and-the-part), um livro sobre arquitetura holonômica.

Se esse repo te ajudou, deixa uma star. Se seu Desktop tem 150+ itens, não se sinta mal. O meu também tinha.

---

## License

MIT - use, adapte, compartilhe. Seu Desktop merece.
