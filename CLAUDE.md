# CLAUDE.md — perfectbookshelf-workspace

## O que é este repositório

Repositório central de conhecimento da Perfect BookShelf.
Não contém código de produção — contém tudo que orienta as decisões de produto,
design e desenvolvimento nos outros repositórios.

Repositórios de produção:
- perfectbookshelf-configurator → app React do configurador (Lovable)
- perfectbookshelf-theme → tema Shopify

---

## Estrutura do repositório

```
perfectbookshelf-workspace/
│
├── CLAUDE.md                          ← este arquivo
│
├── ux-references/                     ← UI/UX Pro Max skill (referência ativa)
│   └── ui-ux-pro-max/
│       ├── SKILL.md                   ← ponto de entrada do skill
│       ├── data/
│       │   ├── products.csv           ← 161 tipos de produto com regras
│       │   ├── styles.csv             ← 67 estilos visuais
│       │   ├── colors.csv             ← 161 paletas de cor
│       │   ├── typography.csv         ← 57 combinações tipográficas
│       │   ├── ux-guidelines.csv      ← 99 diretrizes de UX
│       │   ├── landing.csv            ← padrões de landing page
│       │   └── ...
│       └── scripts/
│           ├── search.py              ← motor de busca por contexto
│           └── design_system.py       ← gerador de design system
│
├── audits/                            ← análises do site
│   └── audit-2025-03.md              ← diagnóstico UX/UI completo
│
├── ab-tests/                          ← planos e resultados de A/B
│   ├── plan-v1.md                    ← plano atual com 5 testes
│   └── results/                      ← resultados após execução
│
├── docs/                              ← decisões de produto e arquitetura
│   ├── architecture.md               ← visão geral técnica
│   ├── product-decisions.md          ← decisões tomadas e motivos
│   └── brand-guidelines.md           ← guia de marca e voz
│
└── scripts/                           ← scripts utilitários
    └── run-ux-search.sh              ← atalho para buscar no UI/UX Pro Max
```

---

## Como usar o UI/UX Pro Max (ux-references/)

### Para buscar recomendações de design
```bash
python3 ux-references/ui-ux-pro-max/scripts/search.py "premium furniture ecommerce" --design-system -p "Perfect BookShelf"
```

### Para buscar por domínio específico
```bash
# Estilos visuais
python3 ux-references/ui-ux-pro-max/scripts/search.py "soft minimalism editorial" --domain style

# Tipografia
python3 ux-references/ui-ux-pro-max/scripts/search.py "elegant premium serif" --domain typography

# Paleta de cores
python3 ux-references/ui-ux-pro-max/scripts/search.py "warm natural wood tones" --domain color

# Landing page patterns
python3 ux-references/ui-ux-pro-max/scripts/search.py "furniture luxury ecommerce" --domain landing
```

### Para gerar design system completo e salvar
```bash
python3 ux-references/ui-ux-pro-max/scripts/search.py "premium home furniture US market" \
  --design-system --persist -p "Perfect BookShelf"
# Isso cria design-system/MASTER.md com cores, tipografia, padrões e anti-patterns
```

### Regras de aplicação ao tema Shopify
Quando o Claude Code trabalhar no perfectbookshelf-theme, deve:
1. Ler este CLAUDE.md primeiro
2. Executar a busca no UI/UX Pro Max para o contexto específico da tarefa
3. Aplicar as recomendações respeitando o design system já estabelecido
4. Verificar contra os anti-patterns antes de entregar

---

## Contexto do produto (ler antes de qualquer tarefa)

### O produto
Estantes modulares sob medida. Premium, sem ferramentas para montar.
Desenhadas na Bélgica, fabricadas nos EUA. Madeira certificada PEFC.
Tipos: Horizontal (rack), Vertical (bookshelf), Corner, Portal, Cathedral, U-Surround.

### O mercado
Mercado primário: Estados Unidos (mercado novo, operação em expansão).
Mercado histórico: Europa (10.000+ vendas, maioria das reviews existentes são europeias).
Ticket médio: $800–$2.500. Ciclo de venda: dias a semanas (não é impulso).

### O comprador americano
- Compra para home office, living room, under stairs, library wall
- Pesquisa antes de comprar — visita o site múltiplas vezes
- Principal barreira: sem showroom, sem devolução, produto personalizado
- Principal motivador: qualidade real, produto único, não-IKEA

### Jornada de compra atual
Homepage → Configurador ou Consulta → Checkout (Draft Order via Supabase)

### Jornada ideal (a construir)
Homepage → Quiz de qualificação → Configurador ou Consulta → Revisão → Checkout

---

## Decisões de produto já tomadas

| Decisão                        | Motivo                                              | Data       |
|-------------------------------|-----------------------------------------------------|------------|
| Manter configurador como iframe | Integração Shopify sem reescrita do tema           | 2025-03    |
| Usar Draft Orders no Shopify   | Permite produto customizado sem variante de produto | 2025-03    |
| Neat A/B Testing para testes   | Zero impacto de performance vs Google Optimize     | 2025-03    |
| Quiz antes do configurador     | Reduzir consultoria manual em ~70%                 | 2025-03    |

---

## Auditoria UX/UI — Resumo (março 2025)

### Crítico (corrigir esta semana)
- Announcement bar diz "sold across Europe" — contradiz mercado US
- 4 variações de CTA incluindo typo "Customize Your Now"
- Typo "Absolutly!" no FAQ — página de confiança

### Conversão (próximo sprint)
- Nomes de produto são dimensões técnicas, não aspiracionais
- "Tax excluded" em todo card de produto — tom frio desnecessário
- B2B ("Project Atelier") enterrado no rodapé — alto potencial
- Sem âncora de preço above the fold

### UX / Fluxo
- Configurador → direto ao checkout, pulando carrinho (Draft Order correto, mas sem step de revisão)
- "Discover" vs "Find out More" na nav — ninguém entende a diferença
- Reviews são europeias — sem prova social americana
- Prazo "21 business days" mencionado uma vez e desaparece

### Funcionando bem
- História do produto (Belgium design + US made)
- Blog "Intentional Design" — estratégia de conteúdo certa
- 57 reviews com detalhes reais
- FAQ cobre as objeções corretas (kids, pets, tools, warranty)

---

## Plano de A/B Tests — v1 (março 2025)

Ferramenta: Neat A/B Testing ($49/mês)
Monitoramento: Lucky Orange ($18/mês) para gravação de sessão

### Cronograma

Semana 1:
- Setup GA4 com eventos customizados (configurator_checkout_click, etc.)
- Lançar Teste 2: hero com âncora de preço
- Email para 57 reviewers pedindo foto de ambiente

Semana 2:
- Lançar Teste 5: parcelamento visível nos produtos
- Executar correções críticas (não são testes — são fixes)
- Iniciar build do quiz (Teste 1)

Semana 3:
- Analisar Teste 2 — decidir e implementar vencedor
- Lançar Teste 3: reviews com foto de ambiente
- Publicar configurador Lovable (após correções)

Semana 4:
- Lançar Teste 1: jornada via quiz vs configurador direto
- Lançar Teste 4: naming aspiracional vs dimensões técnicas
- Analisar Teste 5

### Testes (prioridade decrescente)

1. Jornada — quiz vs configurador direto
   Hipótese: quiz → mais conversões
   Métrica: checkout iniciado

2. Hero — com âncora de preço vs sem
   Hipótese: "from $448" qualifica visitante e reduz bounce
   Métrica: bounce rate + tempo na página

3. Prova social — reviews com foto vs só texto
   Hipótese: foto de ambiente real reduz risco percebido
   Métrica: scroll depth + tempo na seção de reviews

4. Naming — aspiracional vs técnico
   Hipótese: "The Foundation" converte mais que "Horizontal 50" x 26 1/4""
   Métrica: add-to-cart rate

5. Parcelamento — visível vs escondido
   Hipótese: "12x $183/mês" aumenta conversão em produtos >$1.000
   Métrica: checkout completo em tickets altos

---

## Estratégia de escala da consultoria

Problema: produto de alto valor exige assistência para converter,
mas consultoria humana não escala.

Solução em 3 camadas:

Camada 1 — Quiz de qualificação (reduz ~70% das consultas)
  Cliente passa por 3 perguntas → recebe recomendação automática
  → só vai para consultoria se quiser ajuste fino

Camada 2 — Assistente IA no configurador (futuro)
  Cliente descreve o espaço em texto → sistema sugere configuração
  Viável com API Anthropic integrada ao configurador Lovable

Camada 3 — Conteúdo que elimina objeções (já em andamento)
  Blog "Intentional Design" + FAQ + vídeo de montagem
  Reviews com foto de ambiente real (UGC)

---

## Arquitetura técnica

```
[Shopify Theme]
    └── página /products/customize-your-shelf
            └── <iframe src="[configurador-vercel]">
                    └── React App (Lovable)
                            └── createShopifyCheckout()
                                    └── Supabase Edge Function
                                            └── Shopify Admin API
                                                    └── Draft Order
                                                            └── Invoice URL
                                                                    └── Shopify Checkout
```

Ponto de falha atual: window.open() em iframe → corrigido no configurador.
Ponto de atenção: Invoice URL abre checkout diferente do checkout padrão Shopify.
Ponto de melhoria: Preview image armazenada no Vercel blob — migrar para CDN próprio.

---

## Scripts utilitários

### Busca rápida no UI/UX Pro Max
Criar scripts/run-ux-search.sh:
```bash
#!/bin/bash
# Uso: ./scripts/run-ux-search.sh "query" [--domain style|typography|color|landing]
python3 ux-references/ui-ux-pro-max/scripts/search.py "$@"
```

### Gerar design system e salvar
```bash
python3 ux-references/ui-ux-pro-max/scripts/search.py \
  "premium furniture home decor US ecommerce" \
  --design-system --persist -p "Perfect BookShelf"
```
