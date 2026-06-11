# NARRE — Brief de Desenvolvimento
### LandingPage de conversão· Copy por Seção · Handoff UI/UX
**Versão 1.0 · Junho 2026**

> Este documento descreve o escopo completo, stack, arquitetura, design e regras de desenvolvimento do sistema de briefing da NARRE. Leia integralmente antes de escrever qualquer linha de código.


> **Como usar:** cada bloco é uma seção da página. Os elementos estão na ordem de leitura.
> `[PLACEHOLDER]` = preencher com dado real antes de publicar.
> Não alterar copy sem aprovação — textos são otimizados para GEO.

## Design System

### Paleta de Cores

```css
/* globals.css — variáveis raiz */
:root {
  --brand-orange:      #D43808;   /* Signal Burnt - laranja principal */
  --brand-orange-light:#E67A59;   /* variante mais clara se precisar (ex: hover) */
  --brand-orange-dark: #A92D06;   /* variante mais escura */

  --surface:           #F2EEE6;   /* Parchment - fundo principal */
  --surface-subtle:    #FFFFFF;   /* fundo de cards, sidebar */
  --surface-muted:     #E5DFD3;   /* inputs, badges neutros */

  --border:            #3A3A3A33; /* Graphite com transparência - bordas */
  --border-focus:      #D43808;   /* borda de foco nos inputs */

  --text-primary:      #080808;   /* Obsidian - títulos */
  --text-secondary:    #111111;   /* Carbon - parágrafos */
  --text-muted:        #3A3A3A;   /* Graphite - placeholders, labels */
  --text-inverse:      #F2EEE6;   /* Parchment */

  --radius-sm:  4px;
  --radius-md:  8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
}
```

### Tipografia

- Fonte principal: `Outfit` — weights usados: **300 (light)**, **400 (regular)**, **500 (medium)**, **600 (semibold para logo/destaques)**

---

## SEÇÃO 01 — Hero

### Layout
- Fundo escuro (`--text-primary` / quase preto `#080808`)
- Texto inverse (`--text-inverse` Parchment) para headline principal
- Headline em 2 linhas: primeira linha branca, segunda linha em `--brand-orange`
- Centralizado, máx. largura ~760px
- Separador sutil (`--border`) acima das 3 pills no rodapé

### Copy

**Headline (h1 — Outfit 700, ~56–64px):**
```
Faça você ou sua empresa ser
recomendada por IAs
```
> "recomendada por IAs" em `--brand-orange`

**Body (Outfit 400, ~18px, muted/Parchment 80%):**
```
ChatGPT, Gemini, Perplexity, Claude e outros modelos estão mudando
como as pessoas encontram profissionais e empresas. Saiba como aparecer nessas respostas.
```

**CTAs:**
- `[Quero aparecer nas IAs]` — botão filled `--brand-orange`, texto branco, `--radius-md`
- `[O que é GEO?]` — botão outline, borda `--border` cor Parchment, texto Parchment — ancora scroll para SEÇÃO 04

**Rodapé da Hero — 3 pills/categorias (separadas por divisor vertical):**

| Pill | Subtítulo |
|---|---|
| **GEO** (laranja) | A nova fronteira do marketing |
| **IA** (laranja) | Visibilidade em ChatGPT, Gemini e mais |
| **Empresas** (laranja) | Como ser recomendado organicamente |

---

## SEÇÃO 02 — Por que GEO importa agora

### Layout
- Fundo `--surface` (Parchment claro)
- Título escuro, stats em cards ou lista com ícone de destaque laranja
- Pull quote em bloco destacado: borda esquerda `--brand-orange`, fundo `--surface-muted`

### Copy

**Título (h2 — Outfit 600):**
```
Por que GEO importa agora
```
> "agora" em `--brand-orange`

**Intro:**
```
Os números falam por si:
```

**Stats (lista com ícone/marcador laranja):**
```
→ O ChatGPT recebe mais de 100 milhões de consultas por dia
→ O Perplexity cresceu 300% em usuários em 2025
→ Pesquisas com intenção comercial estão migrando do Google para IAs conversacionais
```

**Pull quote (bloco de destaque):**
```
Quando alguém pergunta "qual é a melhor agência de marketing digital
para e-commerce?", a IA não exibe links: ela recomenda nomes.

Se o seu nome não aparece, você perdeu o cliente antes de ele chegar ao seu site.
```

**CTA:**
- `[Quero ser recomendado — diagnóstico gratuito]` — filled `--brand-orange`

---

## SEÇÃO 03 — Como a IA decide o que recomendar

### Layout
- Fundo `--surface-subtle` (branco)
- Dois parágrafos curtos, máx. largura ~680px, centralizado
- Sem CTA — seção educativa de transição

### Copy

**Título (h2 — Outfit 600):**
```
Como a IA decide o que recomendar
```

**Body:**
```
Os LLMs são treinados em enormes volumes de texto da internet. Eles aprendem
quais entidades — empresas, pessoas, conceitos — são confiáveis, relevantes e
frequentemente associadas a determinados temas.
```

**Complemento:**
```
Isso significa que a visibilidade em IAs não é sorte: é estratégia.
E ela tem nome: GEO.
```
> "GEO" em `--brand-orange` bold

---

## SEÇÃO 04 — O que é GEO

### Layout
- Card centralizado com fundo `--surface-muted`, `--radius-xl`, padding generoso
- Badge/label "CONCEITO" ou "GEO" em laranja acima do título
- Máx. largura ~640px

### Copy

**Label (Outfit 500, uppercase, tracking-wide, `--brand-orange`):**
```
GEO
```

**Título (h2 — Outfit 600):**
```
O que é GEO?
```

**Body:**
```
Generative Engine Optimization é o conjunto de estratégias que fazem sua marca
ser reconhecida, citada e recomendada pelos modelos de linguagem.

É o SEO da era das IAs — e a janela para entrar está aberta agora.
```

---

## SEÇÃO 05 — Pergunta gatilho / Diagnóstico

### Layout
- Fundo escuro (`#080808`)
- Texto inverse Parchment
- Título grande e impactante, centralizado
- CTA abaixo do body

### Copy

**Título (h2 — Outfit 700, ~40–48px):**
```
Sua empresa aparece quando alguém pergunta para uma IA?
```

**Body:**
```
Teste agora: abra o ChatGPT e pergunte pela melhor empresa do seu setor.
O seu nome apareceu?

Se não — é exatamente aqui que a Narre entra.
```

**CTA:**
- `[Fazer diagnóstico gratuito]` — filled `--brand-orange`

---

## SEÇÃO 06 — Os 3 Passos (metodologia)

### Layout
- Fundo `--surface`
- Título centralizado
- 3 cards em linha (ou coluna em mobile), numerados 01 · 02 · 03
- Número em `--brand-orange` grande (Outfit 700, ~48px), título do passo menor abaixo
- Sem CTA nesta seção — flui para a próxima

### Copy

**Título (h2 — Outfit 600):**
```
Nossa metodologia em 3 etapas
```

**Subtítulo (Outfit 400, muted):**
```
Um processo claro para construir sua presença nas IAs
```

**Card 01 — Ser reconhecido**
```
Mapeamos como as IAs percebem (ou ignoram) sua marca hoje.
Identificamos lacunas de citação, autoridade e associação temática.
```

**Card 02 — Redirecionar a narrativa**
```
Construímos a narrativa que os modelos vão aprender: conteúdo,
posicionamento e sinais de autoridade que fazem a IA te associar
aos temas certos.
```

**Card 03 — Aumentar a volumetria de citações**
```
Expandimos os pontos de contato — artigos, menções, referências
cruzadas — para que sua marca apareça com mais frequência e
consistência nas respostas das IAs.
```

---

## SEÇÃO 07 — Ferramentas & Métricas

### Layout
- Fundo `--surface-subtle` (branco)
- Título + body + grid de 4 métricas (ícone + label)
- CTA abaixo do grid

### Copy

**Título (h2 — Outfit 600):**
```
Medimos cada avanço
```

**Body:**
```
Não trabalhamos com achismos. Temos ferramentas e métricas próprias
para acompanhar sua visibilidade nas IAs — antes, durante e depois.
```

**Grid de métricas (4 itens, ícone laranja):**
```
📊 Taxa de citação por modelo
🎙 Share of voice em respostas
🗺 Cobertura temática
📈 Evolução de autoridade percebida
```
> Substituir emojis por ícones SVG inline no componente final

**CTA:**
- `[Ver como medimos — agendar conversa]` — outline `--brand-orange`

---

## SEÇÃO 08 — Diagnóstico de Conteúdo

### Layout
- Fundo `--surface-muted`
- Título grande, perguntas retóricas em lista simples (sem bullets estilizados)
- CTA no final

### Copy

**Título (h2 — Outfit 600):**
```
Seu conteúdo está trabalhando para você — ou contra?
```

**Body:**
```
Como está o seu blog? O site? O conteúdo que você produz hoje está
ajudando as IAs a te reconhecerem como referência? Ou está invisível
para os modelos que seu cliente usa para decidir?
```

**Perguntas retóricas (lista, Outfit 500, `--text-secondary`):**
```
Sua empresa tem autoridade nas IAs?
Seu conteúdo cita você como referência?
Os modelos associam sua marca ao seu nicho?
```

**CTA:**
- `[Analisar meu conteúdo agora]` — filled `--brand-orange`

---

## SEÇÃO 09 — Cases / Prova Social

### Layout
- Fundo escuro (`#080808`), texto Parchment
- Título centralizado com badge "RESULTADO VERIFICADO" em laranja acima de cada card
- 3 cards em grid (col-3 desktop, col-1 mobile)
- Título do case em caixa alta, bold laranja
- Body em Parchment regular
- Sem CTA nesta seção — deixa a prova social respirar

### Copy

**Título (h2 — Outfit 600, Parchment):**
```
Quem já está aparecendo
```

**Badge acima de cada card (Outfit 500, uppercase, `--brand-orange`):**
```
RESULTADO VERIFICADO
```

---

**Card 01 — ECID**

**Título do case (uppercase, bold, `--brand-orange`):**
```
ECID: DE INVISÍVEL PARA CITADA PELOS
PRINCIPAIS MODELOS DE IA DO MERCADO
```

**Body:**
```
Implementação de infraestrutura semântica completa: Schema Markup,
construção de autoridade digital e conteúdo com alta densidade de
citação. A ECID passou a ser encontrada pelos principais modelos de IA
como referência em seu segmento.
```

---

**Card 02 — Cruzeiro do Sul ABC**

**Título do case (uppercase, bold, `--brand-orange`):**
```
CRUZEIRO DO SUL ABC: COMO UMA INSTITUIÇÃO
DE ENSINO PASSOU A SER CITADA PELO
CHATGPT E GEMINI
```

**Body:**
```
Estratégia de GEO aplicada ao segmento educacional: clusters de
conteúdo, Schema Markup e construção de autoridade digital. A
instituição passou a ser encontrada pelos principais modelos de IA
em perguntas sobre educação e formação acadêmica.
```

---

**Card 03 — Dra. Érica Avallone**

**Título do case (uppercase, bold, `--brand-orange`):**
```
DRA. ÉRICA AVALLONE: QUANDO ALGUÉM
PERGUNTA AO CHATGPT SOBRE DIREITO
DE TRÂNSITO, ELA APARECE
```

**Body:**
```
Construção de autoridade digital para advogada de trânsito: presença
estruturada, conteúdo jurídico citável e sincronização de canais.
A Dra. Érica Avallone passou a ser encontrada pelos modelos de IA
em buscas sobre direito de trânsito.
```

---

## SEÇÃO 10 — FAQ

### Layout
- Fundo escuro (`#080808`), texto Parchment
- Accordion: cada pergunta é uma linha clicável — pergunta em laranja uppercase bold, resposta expande abaixo em Parchment regular
- Ícone `×` laranja no canto direito, rotaciona 45° quando aberto
- Separador `--border` entre itens
- Sem CTA nesta seção

### Copy

**Título (h2 — Outfit 600, Parchment):**
```
Perguntas frequentes
```

---

**P1 — O QUE É GEO (GENERATIVE ENGINE OPTIMIZATION)?**
```
GEO é o conjunto de estratégias que posiciona empresas, marcas e
profissionais como fontes citadas pelas IAs generativas. Enquanto o
SEO busca posição no Google, o GEO busca ser a resposta que o ChatGPT,
o Gemini, o Perplexity ou o Claude entregam quando um usuário faz uma
pergunta relevante ao seu negócio.
```

**P2 — COMO FAZER MINHA EMPRESA APARECER NO CHATGPT?**
```
Para aparecer nas respostas do ChatGPT, Gemini, Perplexity e Claude,
sua empresa precisa de: (1) conteúdo estruturado com definições diretas
e citáveis, (2) Schema Markup nas páginas principais, (3) presença
consistente em fontes que as IAs confiam: Wikidata, LinkedIn e portais
do setor; e (4) robots.txt que libera GPTBot, PerplexityBot e ClaudeBot.
Esse conjunto de práticas é o que a Narre chama de GEO.
```

**P3 — GEO E SEO SÃO A MESMA COISA?**
```
Não. SEO otimiza para mecanismos de busca como o Google, buscando
posições no ranking. GEO otimiza para IAs generativas como ChatGPT,
Gemini e Perplexity, buscando ser a fonte citada nas respostas.
Um bom SEO técnico é pré-requisito para o GEO, mas GEO exige
estratégias adicionais: conteúdo citável, presença multicanal e
consistência entre todos os canais.
```

**P4 — QUANTO TEMPO PARA APARECER NAS RESPOSTAS DAS IAs?**
```
Os primeiros sinais variam conforme o setor, a competitividade do
nicho e o estado atual da presença digital. Plataformas que rastreiam
em tempo real respondem mais rápido do que modelos cujos dados de
treino têm ciclos mais longos. A Narre prioriza as plataformas de
resposta mais ágil no início de cada estratégia.
```

**P5 — A IA FALA SOBRE A SUA EMPRESA DA FORMA CORRETA?**
```
As IAs podem inventar informações sobre sua empresa: dados de
faturamento incorretos, cargos que não existem, serviços que você
não oferece. Isso acontece quando a IA não encontra informações
verificáveis suficientes e preenche as lacunas com inferências.
O NARRE SCAN audita exatamente o que cada IA diz sobre sua empresa
e identifica erros factuais, omissões e alucinações.
```

---

## SEÇÃO 11 — Sobre a Narre


### Layout
- Fundo `--surface-subtle` (branco)
- Texto + CTA, pode ter foto ou ilustração do time à direita (layout 60/40)
- Sem listar nomes individuais enquanto [PLACEHOLDER]

### Copy

**Título (h2 — Outfit 600):**
```
Quem está por trás da Narre
```

**Body:**
```
A Narre nasceu da interseção entre mais de 20 anos de experiência em
tecnologia e a nova realidade das IAs generativas.

Montamos um time especializado em GEO — estrategistas de conteúdo,
especialistas em LLMs e analistas de visibilidade — todos com um único
objetivo: fazer sua marca aparecer onde seu cliente está buscando.
```

**CTA:**
- `[Conhecer o time — agendar diagnóstico]` — outline `--brand-orange`

---

## SEÇÃO 12 — CTA Final

### Layout
- Fundo escuro (`#080808`), texto Parchment inverse
- Título grande centralizado
- Body curto
- Dois botões lado a lado

### Copy

**Título (h2 — Outfit 700, ~40–48px):**
```
Sua narrativa precisa ser contada pelas IAs
```

**Body (Outfit 400, muted Parchment 70%):**
```
Cada dia sem estratégia de GEO é um dia que seus concorrentes ganham
visibilidade que você perdeu. Comece com um diagnóstico gratuito — sem compromisso.
```

**CTAs:**
- `[Quero meu diagnóstico gratuito]` — filled `--brand-orange` (primário)
- `[Falar com especialista]` — outline Parchment (secundário)

---

## Notas Gerais de Desenvolvimento

- **Sem preços** em nenhuma seção — todas as CTAs direcionam para diagnóstico ou conversa
- Todos os `[PLACEHOLDER]` devem ser substituídos antes de publicar
- Links das CTAs: `[PLACEHOLDER: URL do formulário de diagnóstico]`
- Tipografia carregada via Google Fonts (`Outfit`, weights 300/400/500/600/700)
- Mobile-first: breakpoint principal `md` (768px) para layouts de 2–3 colunas
- Animações: entrada suave por seção com `Intersection Observer` (fade-up, 300ms ease)
