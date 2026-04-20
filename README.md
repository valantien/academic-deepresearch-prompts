# academic-deep-research-prompts

Prompts for deep research （openai， gemini，claude）


## Research Plan

> from: https://www.reddit.com/r/ChatGPTPro/comments/1in87ic/mastering_aipowered_research_my_guide_to_deep/


### Adaptação 1: Plano de Pesquisa e Desenho Metodológico

*Derivado do "Research Plan"*

prompt:

```
Atue como um orientador metodológico sênior. Analise as abordagens potenciais para o projeto `[TEMA OU TÍTULO DO PROJETO]` e construa um plano de pesquisa acadêmica rigoroso contendo:

1. Objetivos e Problematização:
   - Defina claramente o problema central e as questões de pesquisa (primárias e secundárias).
   - Especifique a natureza dos dados ou da literatura necessários para validação empírica ou teórica.

2. Desenho Metodológico:
   - Detalhe os procedimentos de coleta, processamento e análise de dados.
   - Justifique a escolha dos instrumentos e da abordagem (ex: `[QUALITATIVA / QUANTITATIVA / MISTA / EXPERIMENTAL / RAG]`).

3. Critérios de Rigor e Validade:
   - Estabeleça as métricas de avaliação, testes de validade e métodos de triangulação.
   - Defina os critérios de falsificabilidade ou os fatores de exclusão da pesquisa.

4. Resultados Esperados e Impacto:
   - Projete as contribuições teóricas, práticas ou computacionais esperadas.
   - Defina os próximos passos acionáveis para redação, validação com pares ou submissão a comitês.
```

### Adaptação 2: Meta-Prompt para Questionamento Científico

*Derivado do "Meta Prompt for Deep Research"*

prompt:

```
Atue como um engenheiro de prompts especialista em pesquisa científica. Crie um prompt de pesquisa profunda altamente otimizado para investigar o conceito de `[OBJETO DE ESTUDO]`, aplicando estritamente as diretrizes abaixo. Use "Chain-of-Thought" para mostrar seu raciocínio antes de entregar o prompt final.

- Escopo e Fronteira: Defina o referencial teórico base (ex: `[AUTORES OU TEORIAS FUNDAMENTAIS]`) e delimite o recorte temporal de `[ANO INICIAL]` a `[ANO FINAL]`.
- Nível de Linguagem: Exija terminologia técnica estrita da área de `[ÁREA DE CONHECIMENTO]`, sem simplificações ou jargões comerciais.
- Passos Metodológicos: Quebre a investigação em etapas lógicas (ex: 1. Busca de consenso; 2. Mapeamento de controvérsias; 3. Identificação de anomalias/lacunas).
- Formato de Saída: O output do prompt gerado deve ser estruturado em seções de um paper (Introdução, Revisão de Literatura, Discussão) com formatação em `[MARKDOWN / LATEX]`.
- Exigência de Fundamentação: O prompt final deve obrigar o modelo a citar fontes reais e verificáveis, preferencialmente indicando DOIs, e a justificar cada salto lógico ou inferência.
```

### Adaptação 3: Estado da Arte e Disputa Teórica

*Derivado da fusão entre "通用 Prompt", "Elite Analyst" e "Market Competition"*

prompt:

```
Conduza uma revisão profunda do estado da arte sobre `[TEMA DA PESQUISA]`. Sua análise deve focar na desconstrução do conhecimento e no mapeamento de correntes divergentes, no formato de um briefing executivo-acadêmico.

Instruções de execução:
- Idioma base de busca: Realize o processamento mental e a busca de dados usando material prioritariamente em inglês (papers, preprints, anais de congresso), mas escreva a síntese final em `[SEU IDIOMA]`.

Estrutura da Resposta:
1. Síntese Epistemológica: Uma definição técnica direta do estado atual do conceito, sem introduções genéricas.
2. Análise de Disputa Teórica (Competição de Ideias):
   - Correntes principais: Liste as 3 a 5 abordagens/teorias predominantes que disputam a explicação de `[FENÔMENO]`.
   - Forças e Fraquezas: Avalie as limitações ontológicas ou falhas metodológicas de cada uma.
3. Indicadores Chave: Apresente os dados estatísticos recentes, benchmarks ou resultados de experimentos de ruptura (*breakthroughs*) mais relevantes da área.
4. Identificação de Lacunas (Research Gaps): Aponte objetivamente 3 áreas sub-exploradas ou problemas em aberto que demandam investigação futura.
5. Referencial Seminal: Recomende as `[NÚMERO]` publicações acadêmicas mais críticas e recentes para fundamentação desta análise.
```
