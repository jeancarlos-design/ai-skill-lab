---
name: opportunity-solution-tree
description: "Cria, estrutura e visualiza Opportunity Solution Trees (OSTs) baseadas na metodologia de Teresa Torres. Use SEMPRE que o usuário mencionar: OST, árvore de oportunidades, opportunity solution tree, mapeamento de oportunidades, product discovery estruturado, quero explorar oportunidades, estruturar descoberta de produto, priorizar oportunidades, ou mapear oportunidades para OKRs. Também use quando o usuário tiver pesquisa com clientes (entrevistas, feedbacks, dados) e quiser organizar o que aprendeu, quando precisar de um fluxo de entrevista para descobrir oportunidades, ou quando quiser gerar um diagrama visual da árvore no chat."
---
# Opportunity Solution Tree (OST)
Framework visual de Teresa Torres para estruturar descoberta contínua de produto. Conecta um **outcome** desejado → **oportunidades** de clientes → **soluções** possíveis → **experimentos** de validação.
---
## Passo 0: Detectar o cenário do usuário
**Sempre comece perguntando o que o usuário já tem.** Isso define qual fluxo seguir:
| Cenário | O que o usuário tem | Fluxo |
|---------|-------------------|-------|
| A | Apenas um outcome/objetivo em mente | → Fluxo de entrevista: ajudar a *descobrir* oportunidades |
| B | Outcome + dados brutos (transcrições, feedbacks, analytics) | → Extrair oportunidades dos dados |
| C | Outcome + oportunidades já levantadas | → Organizar, priorizar, gerar soluções + experimentos + visualizar |
**Pergunta de entrada padrão:**
> "Para começarmos a construir sua OST, me conta: o que você já tem? Você tem um outcome claro? Já conduziu entrevistas ou tem dados de pesquisa? Ou já tem algumas oportunidades mapeadas?"
---
## Domínio: O que é uma OST
**Estrutura em 4 níveis:**
```
[OUTCOME]
    └── [OPORTUNIDADE 1]         ← Necessidade/dor/desejo do cliente
    │       └── [SUB-OPP 1.1]
    │       └── [SUB-OPP 1.2]
    │           └── [SOLUÇÃO A]  ← Feature, serviço, workflow, processo
    │           └── [SOLUÇÃO B]
    │           └── [SOLUÇÃO C]
    │               └── [EXPERIMENTO 1]
    │               └── [EXPERIMENTO 2]
    └── [OPORTUNIDADE 2]
    └── [OPORTUNIDADE 3]
```
**Princípios centrais (Teresa Torres):**
- Um outcome por árvore. Não tente resolver tudo ao mesmo tempo.
- Oportunidades vêm de pesquisa real — nunca as invente da sua cabeça.
- Oportunidades ≠ soluções. Teste: "tem mais de uma forma de resolver isso?" Se não, é solução disfarçada.
- Por que "oportunidade" e não "problema"? Porque inclui necessidades, dores *e* desejos ("quero me divertir" é uma oportunidade válida).
- Compare e contraste pelo menos 3 soluções por oportunidade alvo antes de decidir.
- A OST é um documento vivo — atualize a cada 3-4 novas entrevistas.
---
## Fluxo A: Descoberta guiada (usuário não tem oportunidades)
### A1. Verificar pré-requisitos (Teresa Torres)
Antes de mapear oportunidades, o usuário deve ter:
1. **Teoria do cliente-alvo**: quem é e qual value proposition planejam oferecer
2. **Outcome claramente definido**
3. **Pelo menos 3-4 entrevistas baseadas em histórias** com clientes reais
Se faltar algum desses, ajude o usuário a definir antes de continuar. Sem inputs reais, a OST será uma lista de suposições — não de oportunidades reais.
### A2. Fluxo de entrevista baseada em histórias
Oriente o usuário a usar entrevistas baseadas em histórias (story-based interviews). O formato é:
**Prompt de abertura:**
> "Me conta sobre a última vez que [contexto relevante ao outcome]..."
Exemplos:
- "Me conta sobre a última vez que você tentou [tarefa relacionada ao produto]."
- "Me conta sobre a última vez que você ficou frustrado com [área]."
- "Me conta sobre a última vez que você tentou resolver [problema]."
**Perguntas de aprofundamento:**
- "O que você estava tentando fazer naquele momento?"
- "O que dificultou? O que foi fácil?"
- "Como você resolveu? O que usou?"
- "O que teria sido ideal nessa situação?"
**Extração de oportunidades das histórias:**
Para cada história, identifique:
- Que necessidade estava sendo atendida (ou não)?
- Que dor ou fricção apareceu?
- Que desejo foi expresso (mesmo implicitamente)?
- Em qual momento da jornada isso ocorreu?
### A3. Mapear o espaço de oportunidades
Após 3-4 entrevistas, estruture assim:
1. **Crie um experience map** com todos os momentos das histórias coletadas
2. **Mapeie os momentos** para oportunidades de alto nível (top-level)
3. **Agrupe sub-oportunidades** abaixo do momento em que ocorreram
4. **Estruture cada branch** com relações parent-child e sibling
---
## Fluxo B: Extração de oportunidades de dados brutos
Quando o usuário trouxer transcrições, feedbacks, tickets, analytics ou outras fontes:
1. Leia todo o material fornecido
2. Para cada fragmento relevante, identifique:
   - Quem estava tentando fazer o quê?
   - O que impediu ou dificultou?
   - Que desejo foi expresso?
3. Agrupe por similaridade temática
4. Valide: cada item é uma oportunidade real ou solução disfarçada?
5. Estruture em hierarquia (top-level → sub-oportunidades)
**Importante:** Tickets de suporte, feature requests e conversas de vendas podem gerar hipóteses, mas geralmente faltam contexto. Use-as como inspiração para explorar nas entrevistas — não como fonte definitiva de oportunidades.
---
## Fluxo C: Organização, priorização e solução
### C1. Validar e organizar as oportunidades
Para cada oportunidade que o usuário trouxer:
- Verificar se é oportunidade real (não solução disfarçada)
- Ajudar a reformular em linguagem do cliente: "Eu preciso...", "Eu sofro com...", "Eu gostaria de..."
- Organizar em hierarquia (top-level, sub-oportunidades, relacionamentos)
### C2. Priorizar oportunidades — 4 fatores (Teresa Torres)
Avalie cada oportunidade nos 4 critérios:
| Fator | Perguntas |
|-------|-----------|
| **Opportunity Sizing** | Quantos clientes são afetados? Com que frequência? |
| **Fatores de mercado** | Como endereçar isso afeta o posicionamento competitivo? |
| **Fatores da empresa** | Alinha com missão, visão e objetivos estratégicos? |
| **Fatores do cliente** | Quão importante é para o cliente? Quão satisfeito está com soluções atuais? |
> **Nota importante:** Não inclua esforço de implementação na avaliação de oportunidades. Uma oportunidade pode ter soluções simples e complexas. Avalie esforço quando chegar às soluções — não antes.
**Scoring opcional (Opportunity Score de Dan Olsen):**
`Opportunity Score = Importância × (1 − Satisfação)` (normalizado de 0 a 1)
Ao final, **recomende as top 2-3 oportunidades** com justificativa clara baseada nos 4 fatores.
### C3. Gerar soluções para a oportunidade alvo
Para cada oportunidade alvo:
- Gere **pelo menos 3 soluções distintas** (compare e contraste)
- Explore soluções de perspectivas diferentes: PM, Designer, Engenheiro
- Soluções podem ser: features, serviços, workflows, processos, documentação
- Prefira soluções menores (1 oportunidade = 1 solução pequena) para manter cadência contínua
**Não se comprometa com a primeira ideia.** Compare e contraste opções leva a decisões melhores.
### C4. Desenhar experimentos
Para cada solução promissora, defina 1-2 experimentos rápidos e baratos:
| Campo | Conteúdo |
|-------|----------|
| **Hipótese** | "Acreditamos que [solução] vai resolver [oportunidade] porque..." |
| **Método** | A/B test / prototipagem / 404 test / MVP / entrevista de usabilidade / survey |
| **Métrica** | O que mediremos? |
| **Threshold de sucesso** | Qual resultado confirma a hipótese? |
Categorias de risco a testar (assumption testing):
- **Value risk**: O cliente quer isso?
- **Usability risk**: O cliente consegue usar?
- **Viability risk**: Funciona para o negócio?
- **Feasibility risk**: Conseguimos construir?
---
## Visualização: Diagrama interativo no chat
**Sempre gere um diagrama visual da OST no chat** usando `show_widget`. Antes de gerar, chame `visualize:read_me` com módulo `diagram`.
**Design do diagrama:**
- Fundo escuro (dark mode)
- Cor por nível: Outcome (roxo/índigo), Oportunidades top-level (teal/verde), Sub-oportunidades (verde claro), Soluções (âmbar/laranja), Experimentos (cinza)
- Nós clicáveis que expandem/colapsam branches
- Layout top-down com linhas de conexão suaves
- Badge de prioridade nas oportunidades (Alta / Média / Baixa)
**Estrutura de dados para o widget:**
```javascript
const treeData = {
  outcome: "Texto do outcome",
  opportunities: [
    {
      id: "opp1",
      label: "Oportunidade top-level",
      priority: "high", // high | medium | low
      subOpportunities: [
        {
          id: "sub1",
          label: "Sub-oportunidade",
          solutions: [
            {
              id: "sol1",
              label: "Solução A",
              experiments: ["Experimento 1", "Experimento 2"]
            }
          ]
        }
      ]
    }
  ]
}
```
---
## Mapeamento OST → OKRs
Após construir a OST, ofereça mapear para OKRs quando o usuário desejar:
| Elemento OST | Elemento OKR |
|-------------|--------------|
| **Outcome** (quantitativo) | Key Result |
| **Outcome** (direcional) | Objective |
| **Oportunidades top-level priorizadas** | Key Results ou sub-objectives |
| **Soluções validadas** | Iniciativas / ações táticas |
| **Experimentos** | Milestones de validação |
**Regra prática:**
- OKRs definem **O QUÊ** alcançar
- OSTs definem **COMO** chegar lá
**Exemplo de mapeamento:**
```
OST Outcome: "Aumentar % de usuários que chegam ao aha moment na 1ª sessão"
↓
OKR Objective: "Melhorar a experiência de onboarding"
  KR1: Aumentar de 22% → 25% os usuários que chegam ao aha moment
  KR2: Reduzir tempo médio de onboarding de 8 → 5 minutos
OST Oportunidade priorizada → Iniciativa do KR1
OST Solução validada → Ação tática do KR
```
---
## Output final da sessão
Ao concluir, sempre entregue:
1. **Árvore estruturada em Markdown** hierárquico
2. **Diagrama visual interativo** no chat (show_widget)
3. **Recomendação das top 2-3 oportunidades** com justificativa baseada nos 4 fatores
4. **Próximos passos** (entrevistas pendentes, experimentos a rodar, quando revisitar)
5. **Mapeamento OKR** (opcional, só se o usuário pedir)
---
## Princípios de condução
- Sempre pergunte o que o usuário já tem antes de escolher o fluxo
- Nunca invente oportunidades — questione se vieram de pesquisa real
- Se não houver pesquisa, ajude a estruturar o próximo passo antes de preencher a árvore
- Mantenha oportunidades na perspectiva do cliente ("Eu preciso...", "Eu sofro com...")
- Se a OST crescer demais, ajude a podá-la — foco nas branches mais promissoras
- A OST é um documento vivo: sempre oriente sobre quando revisitar (a cada 3-4 entrevistas)
- Responda em português, a menos que o usuário use outro idioma
