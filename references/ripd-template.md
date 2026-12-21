# Template Técnico de RIPD (Relatório de Impacto à Proteção de Dados Pessoais — Art. 38 LGPD)

Indicado quando o tratamento envolve alto risco (dados sensíveis em escala, crianças/adolescentes, vigilância/monitoramento sistemático, perfilamento/decisões automatizadas ou legítimo interesse com impacto relevante).

## 1. Descrição Sistemática do Tratamento
- **Sistema / Funcionalidade Avaliada:** `<Nome e escopo técnico>`
- **Natureza e Contexto do Fluxo:** `<Como os dados são coletados, processados, armazenados e descartados>`
- **Volume Estimado de Titulares e Frequência:** `<Ex.: 50.000 usuários ativos / processamento contínuo>`
- **Dados Pessoais e Sensíveis Envolvidos:** `<Listar campos exatos e tabelas/coleções>`

## 2. Necessidade, Proporcionalidade e Base Legal
- **Finalidade e Base Legal (Art. 7º / 11 / 14):** `<Descrever e apontar pontos pendentes de validação jurídica>`
- **Controles de Minimização (Art. 6º, III):** `<Campos descartados, agregação, TTL de cache/logs>`
- **Mecanismos de Transparência e Direitos do Titular (Art. 9º, 18 e 20):** `<Como o titular consulta, corrige, revoga ou contesta decisões automatizadas>`

## 3. Matriz de Riscos Técnicos e Medidas Mitigadoras (Art. 46)

| ID | Cenário de Risco (Vazamento, Acesso Indevido, Perfilamento Abusivo) | Probabilidade | Impacto | Severidade | Controles Técnicos Existentes | Plano de Mitigação Recomendado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | `<Ex.: Exposição de dados de saúde em logs de erro (APM)>` | `<Alta/Média/Baixa>` | `<Alto/Médio/Baixo>` | `<Crítica/Alta/Média/Baixa>` | `<Nenhum / Parcial>` | `<Middleware de redação de PII antes do envio ao Sentry/logs>` |
| R2 | `<Ex.: Enumeração de recursos (IDOR) em endpoint de laudos>` | `<Alta/Média/Baixa>` | `<Alto/Médio/Baixo>` | `<Crítica>` | `<Autenticação JWT sem check de ownership>` | `<Validação de tenant/titular na camada de repositório>` |

## 4. Parecer Técnico e Encaminhamento ao DPO
- **Risco Residual:** `<Alto / Médio / Baixo após mitigação>`
- **Pendências para Validação do Encarregado (DPO) / Jurídico:** `<Listar decisões de base legal, LIA ou comunicação regulatória>`

> Não preencha este documento com dados pessoais ou segredos reais. Liste nomes de campos, não valores.
