# Mapa de Base Legal e Controles Técnicos (LGPD)

Use esta referência para evitar o viés de exigir consentimento (opt-in) em tratamentos amparados por outras bases legais.

## 1. Dados Pessoais Gerais (Art. 7º)

| Cenário / Finalidade Web | Base Legal Provável | Exige Opt-in? | Controle Técnico Adequado |
| :--- | :--- | :--- | :--- |
| Emissão de NF-e, faturas fiscais, guarda de logs de acesso (Marco Civil Art. 15: 6 meses) | **Obrigação legal ou regulatória** (Art. 7º, II) | **Não** | Bloquear exclusão durante o prazo legal (Art. 16, I); segregar acesso; exibir aviso de transparência. |
| Cadastro para entrega de produto, cobrança de serviço contratado, autenticação de conta | **Execução de contrato** (Art. 7º, V) | **Não** | Coletar apenas campos estritamente necessários; permitir encerramento da conta após fim do vínculo. |
| Prevenção a fraude, segurança da informação, logs técnicos de auditoria | **Legítimo interesse** (Art. 7º, IX) ou **Obrigação legal** | **Não** (exige opt-out/oposição e LIA) | Minimizar dados; aplicar retenção curta; documentar teste de balanceamento (LIA) com DPO. |
| Comunicação sobre produtos próprios a clientes ativos | **Legítimo interesse** (Art. 7º, IX) ou **Consentimento**: avaliar com DPO | Depende da base | Com legítimo interesse: LIA documentada e oposição fácil. Não apontar falta de opt-in como falha confirmada. |
| Marketing a não clientes (e-mail/SMS), cookies não essenciais e publicidade | **Consentimento** (Art. 7º, I), como regra | **Sim** | Checkbox desmarcado por padrão; granularidade por finalidade; trilha auditável e revogação fácil (Art. 8º, §5º). |
| Cobrança de inadimplentes e análise de crédito | **Proteção ao crédito** (Art. 7º, X) | **Não** | Restringir compartilhamento a birôs/operadores autorizados e garantir direito de retificação. |

## 2. Dados Pessoais Sensíveis (Art. 11)

- **Não se aplicam** legítimo interesse, execução de contrato genérica nem proteção ao crédito. Usar apenas as hipóteses do Art. 11.
- **Consentimento específico e destacado (Art. 11, I):** Exige aceite separado das demais cláusulas para finalidades específicas (ex.: biometria para conveniência de login).
- **Sem consentimento (Art. 11, II):** Aplicável apenas quando indispensável para obrigação legal, políticas públicas, exercício regular de direitos, proteção da vida, tutela da saúde ou garantia da prevenção à fraude e à segurança do titular nos processos de identificação e autenticação em sistemas eletrônicos (Art. 11, II, "g" — ex.: antifraude biométrico).
- **Controle técnico:** Criptografia forte em repouso (KMS/HSM), segregação de tabela/schema, mascaramento em UI/logs e revisão de acesso privilegiado.

## 3. Crianças e Adolescentes (Art. 14)

- **Bases legais:** o Enunciado CD/ANPD n. 1/2023 admite qualquer hipótese do Art. 7º ou do Art. 11, desde que prevaleça o melhor interesse, avaliado no caso concreto. **Ausência de consentimento parental, por si só, não é falha.**
- **Quando a base for consentimento e o titular for criança (até 12 anos incompletos):** consentimento específico e em destaque de um dos pais ou responsável (Art. 14, §1º), com esforço razoável de verificação (Art. 14, §5º).
- **Sempre:** documentar a avaliação do melhor interesse, informar em linguagem acessível (Art. 14, §6º) e validar a base com o DPO.
- **ECA Digital (Lei n. 15.211/2025, vigente desde 17/03/2026):** aplica-se a serviços direcionados a menores de 18 anos ou de **acesso provável** por eles. Verificar:
  - privacidade no modelo mais protetivo por padrão (Art. 7º);
  - aferição de idade confiável; autodeclaração é vedada para conteúdo, produto ou serviço proibido a menores (Art. 9º e Arts. 10 a 15);
  - ausência de perfilamento para publicidade comercial dirigida a esse público.

## 4. Decisões Automatizadas e Perfilamento (Art. 20)

- Sempre que um algoritmo tomar decisão que afete interesses do titular (score de crédito, bloqueio automático de conta, precificação dinâmica personalizada, triagem de currículo), o sistema deve prever:
  - Flag/log dos critérios principais utilizados;
  - Fluxo operacional para solicitação de revisão da decisão (Art. 20, caput).

## 5. Transferência Internacional e Regulamentos ANPD

- **Transferência Internacional (Art. 33 e Resolução CD/ANPD n. 19/2024):** Uso de nuvem, CDN, SaaS ou APIs hospedadas fora do Brasil exige mapeamento do país de destino e adoção de Cláusulas-Padrão Contratuais (CPCs) ou outro mecanismo aprovado pela ANPD.
- **Guia Orientativo de Cookies da ANPD:** Banners devem oferecer botão de rejeição no mesmo nível visual do botão de aceitação (sem dark patterns) e bloquear trackers não essenciais antes da escolha.
