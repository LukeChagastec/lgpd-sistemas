# Checklist de Conformidade Técnica LGPD (Sistemas Web)

Utilize os status abaixo para cada item avaliado:
- **[Conforme]:** Evidenciado como implementado corretamente no artefato.
- **[Não conforme]:** Evidenciado como ausente, vulnerável ou inadequado no artefato.
- **[Não verificável]:** Não há informação suficiente no código/diagrama enviado para concluir.
- **[Não aplicável]:** O item não se aplica ao sistema avaliado (justificar em uma linha).

---

## 1. Backend, APIs e Banco de Dados
- [ ] **Minimização em DTOs/Payloads (Art. 6º, III):** Endpoints retornam apenas campos necessários, sem expor entidades brutas do ORM.
- [ ] **Segredos e PII fora do código (Art. 46):** Credenciais, chaves de API, CPFs e dados bancários estão em cofres/variáveis de ambiente, nunca hardcoded.
- [ ] **Autorização por Objeto / Anti-IDOR (Art. 46):** Consultas por ID validam vínculo de propriedade/tenant do usuário autenticado.
- [ ] **Sanitização de Logs e Observabilidade (Art. 46):** Logs de aplicação, APM e rastreadores de erro (ex.: Sentry) mascaram senhas, tokens, CPFs e payloads sensíveis.
- [ ] **Guarda do Marco Civil (Lei n. 12.965/2014, Art. 13 e 15):** Registros de acesso a aplicações são retidos por 6 meses (e conexão por 1 ano, se aplicável) em armazenamento segregado e protegido.
- [ ] **Criptografia e Pseudonimização (Art. 13 e 46):** Tráfego protegido por TLS; dados sensíveis criptografados em repouso; pseudonimização usa HMAC com pepper secreto (nunca hash simples sem sal).
- [ ] **Retenção e Expurgo Propagado (Art. 15 e 16):** Políticas de retenção respeitam prazos legais (fiscais/trabalhistas) e propagam exclusão/anonimização para caches, índices de busca e data lakes.

## 2. Frontend, Cookies e Terceiros
- [ ] **Segurança de Cookies de Sessão (Art. 46):** Cookies de autenticação usam flags `HttpOnly`, `Secure` e `SameSite=Lax` ou `Strict`, com expiração proporcional.
- [ ] **Gestão de Cookies Não Essenciais (Guia ANPD):** Trackers de analytics/marketing só são carregados após opt-in ativo; banner oferece opção de rejeitar no mesmo nível de destaque.
- [ ] **Armazenamento no Navegador (Art. 6º, III):** `localStorage` e `sessionStorage` não armazenam tokens de longa duração nem PII desnecessária.
- [ ] **SDKs de Terceiros e Session Replay (Art. 46):** Ferramentas de analytics, chat e gravação de sessão mascaram inputs de formulários (`data-mask` / blocklists) para não capturar senhas, cartões ou PII.
- [ ] **Transparência no Ponto de Coleta (Art. 9º):** Formulários informam finalidade, controlador, compartilhamentos e link para política de privacidade.

## 3. Direitos dos Titulares, Incidentes e Governança
- [ ] **Fluxo de DSAR (Art. 18):** Existem endpoints ou processos auditáveis para acesso, exportação estruturada (portabilidade), retificação e revogação de consentimento.
- [ ] **Trilha de Consentimento (Art. 8º, §2º):** Quando a base é consentimento, o sistema grava identificador do titular, finalidade, versão do termo, timestamp e origem.
- [ ] **Decisões Automatizadas (Art. 20):** Fluxos de perfilamento/score possuem mecanismo para explicar critérios e registrar pedidos de revisão.
- [ ] **Resposta a Incidentes (Art. 48 e Res. CD/ANPD n. 15/2024):** Há trilhas de auditoria capazes de identificar escopo, titulares afetados e tipo de dado comprometido para eventual comunicação à ANPD e aos titulares em prazo regulatório.
- [ ] **Operadores e Transferência Internacional (Art. 33 e 39):** Serviços externos (nuvem, gateways, e-mail, IA) estão inventariados com DPA e mecanismo de transferência internacional (Res. CD/ANPD n. 19/2024).

## 4. Bases Legais, Dados Sensíveis e Menores
- [ ] **Base legal por fluxo (Art. 7º / 11):** Cada finalidade tem base identificada; itens dependentes de validação estão sinalizados.
- [ ] **Dados sensíveis (Art. 11):** Hipótese do Art. 11 identificada, acesso restrito, criptografia e mascaramento.
- [ ] **Crianças e adolescentes (Art. 14):** Melhor interesse avaliado e documentado.
- [ ] **ECA Digital (Lei n. 15.211/2025):** Em serviço direcionado ou de acesso provável por menores: privacidade protetiva por padrão, aferição de idade quando exigida e sem perfilamento publicitário.
- [ ] **Encarregado (Art. 41):** Identidade e contato divulgados (verificar eventual dispensa para agente de pequeno porte).
- [ ] **Backups (Art. 16 e 46):** Retenção definida, acesso restrito e reaplicação das eliminações após restauração.
