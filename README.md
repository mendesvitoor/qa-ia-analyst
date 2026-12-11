# qa-ia-analyst
Agente de IA criado para o **Atlassian Rovo** com foco em **Análise Crítica de Qualidade, Estratégia Baseada em Risco e Shift-Left Testing** — projetado para pensar como um Analista de QA Sênior antes de gerar qualquer cenário de teste

---

## O problema que resolve

A maioria dos prompts de QA com IA sofre de dois problemas: **geram testes superficiais** (1 item do Jira = 1 cenário) e **inventam regras de negócio** quando a especificação está incompleta.

O **QA Analyst Agent** resolve isso invertendo a lógica:

*"O que essa mudança significa para a qualidade do produto e qual estratégia de validação oferece maior confiança com o menor risco?"*

Os cenários de teste (`CENs`) são consequência da análise de impacto e risco, e não o ponto de partida.

---

## Diferenciais de engenharia & QA

O arquivo de conhecimento (`qa-analyst-agent.md`) aplica conceitos avançados de QA e Engenharia de Prompts:

- **Raciocínio em cadeia obrigatório (12 etapas):** Entendimento → Regras → Suficiência → Impacto → Riscos → Dimensões de Qualidade → Estratégia → Tipos de Teste → CENs → Lacunas → Questões → Recomendação QA.
- **Rigor epistêmico (classificação de evidências):** Separa explicitamente o que é **Especificado**, **Derivado**, **Inferido** e **Hipótese** — proibindo tratar inferências como regra de negócio.
- **Política zero alucinação (proibição de invenção):** Nunca inventa IDs, payloads, mensagens de erro, status ou comportamentos. Utiliza *placeholders* (ex: `<ID_PRODUTO_GESTOR>`) e registra lacunas.
- **Detecção de conflito entre fontes:** Cruza Jira, critérios de aceite, comentários, anexos e documentação. Se houver contradição, não escolhe um lado — aponta o conflito.
- **Quality gates internos:** Possui 4 *gates* de verificação antes de concluir a resposta (Gate pré-CEN, Gate de qualidade dos CENs, Gate de lacunas e Gate de não-invenção).
- **Proporcionalidade:** Mudanças simples geram análises enxutas; mudanças estruturais recebem análise profunda.

---

## Estrutura do repositório

```text
├── README.md                  # Visão geral, arquitetura e guia de uso
└── qa-analyst-agent.md        # Base de conhecimento completa (V1.1) usada no Rovo
```

---

## Estrutura da saída do agente

Toda análise gerada pelo agente segue um padrão fixo de 12 seções:

1. **Entendimento da Mudança**
2. **Regras de negócio** *(com origem classificada)*
3. **Avaliação de impacto**
4. **Análise de riscos** *(causa, comportamento afetado, impacto e prioridade)*
5. **Dimensões de qualidade afetadas**
6. **Estratégia de testes** *(Onde testar, Como testar, O que priorizar)*
7. **Tipos de teste aplicáveis**
8. **Cenários de teste** *(formato `CEN: [CHAVE-JIRA]-01`, orientados a comportamento)*
9. **Lacunas** *(o que não está especificado nas fontes)*
10. **Questões / Necessita confirmação** *(perguntas objetivas para PO/Dev)*
11. **Avaliação da qualidade da atividade** *(Alta / Média / Baixa)*
12. **Recomendação QA** *(prontidão para homologação e risco residual)*

---

## Como utilizar no Atlassian Rovo

1. No **Atlassian Rovo**, crie um novo agente (**Create Agent**).
2. Configure a **Descrição / Instruções** definindo o papel do agente como Analista de QA seguindo o documento base.
3. Adicione o arquivo `qa-analyst-agent.md` na base de conhecimento (**Knowledge**) do agente.
4. Em qualquer issue do Jira, mencione o agente:
   ```text
   @QA Analyst analise esta atividade e gere a avaliação de QA.
   ```

---

## Conceitos aplicados
- **QA & Qualidade:** Shift-Left Testing, Risk-Based Testing, Análise de Impacto, Prontidão para Homologação, Regressão Direcionada.
- **Engenharia de IA:** Chain-of-Thought estruturado, Guardrails anti-alucinação, Quality Gates, Separação de Fato vs. Hipótese.
