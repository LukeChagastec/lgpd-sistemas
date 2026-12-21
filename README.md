# 🛡️ LGPD para Sistemas Web (`lgpd-sistemas-web-v2`)

Skill especializada em **engenharia de privacidade**, **auditoria técnica de código**, **arquitetura Privacy by Design** e **governança operacional** para adequação de aplicações web (backend, frontend, APIs e bancos de dados) à **LGPD (Lei nº 13.709/2018)**, regulamentos da **ANPD** e **ECA Digital (Lei nº 15.211/2025)**.

Projetada seguindo a especificação aberta de **Agent Skills** (*carregamento progressivo*, roteamento explícito e critérios objetivos de verificação), funciona com **Claude Code**, **Cursor**, **Gemini** e outros agentes compatíveis.

---

## 🎯 O que esta skill resolve

Em vez de respostas genéricas ou juridiquês desconectado do código, a `lgpd-sistemas-web-v2` atua no nível de **engenharia e arquitetura**, ajudando times de desenvolvimento a:

- **Auditar código, payloads, logs e schemas SQL/NoSQL** em busca de exposição de PII e dados sensíveis (Art. 5º, I e II).
- **Aplicar controles técnicos alinhados à base legal correta** (Art. 7º, 11 e 14) — evitando o erro clássico de exigir *opt-in* onde a base é obrigação legal ou execução de contrato.
- **Evitar armadilhas reais do cenário brasileiro (*Gotchas*):**
  - **Marco Civil da Internet (Lei nº 12.965/2014):** não manda apagar logs de acesso (6 meses, Art. 15) ou conexão (1 ano, Art. 13), mas orienta segregação segura e sanitização de PII de negócio.
  - **Anonimização vs. Pseudonimização:** barra o uso de `MD5`/`SHA-256` puro em CPF (espaço amostral de cerca de 1 bilhão de combinações) e orienta **HMAC com chave versionada (pepper)** em cofre/KMS.
  - **Retenção e Exclusão:** impede `DELETE` em cascata cego sobre registros fiscais/contábeis e alerta sobre pontos cegos (backups, índices de busca, data lakes e APM/Sentry).
- **Gerar artefatos técnicos estruturados:** relatórios de auditoria, checklists de conformidade, **ROPA** (Art. 37) e **RIPD** (Art. 38).
- **Proteger o próprio relatório:** exige **mascaramento de evidências** para que PII ou segredos encontrados no código não sejam reproduzidos em texto claro na saída.

---

## 📂 Estrutura do Pacote (Carregamento Progressivo)

O `SKILL.md` mantém o fluxo principal enxuto e faz roteamento explícito para os arquivos de referência, carregando apenas o necessário para cada demanda:

```text
lgpd-sistemas-web-v2/
├── SKILL.md                     # Fluxo principal, rubrica, gotchas e verificação pré-entrega
└── references/
    ├── base-legal.md            # Mapa de bases legais (Art. 7º, 11, 14), ANPD e ECA Digital
    ├── checklist.md             # Checklist web (Backend, Frontend, DSAR, Governança e Menores)
    ├── snippets.md              # Snippets prontos (Node/TS, Python com HMAC versionado e SQL)
    ├── ropa-template.md         # Template técnico de ROPA (Art. 37)
    └── ripd-template.md         # Template técnico de RIPD (Art. 38)
```

---

## 🔍 Padrão de Qualidade e Rigor Técnico

Para reduzir falsos positivos e evitar alucinações em auditorias automatizadas, a skill impõe:

1. **Classificação clara de achados:** distingue `Falha confirmada`, `Risco provável`, `Não verificável` (sem inflar severidade) e `Não aplicável`.
2. **Evidência concreta obrigatória:** todo achado aponta arquivo, linha, tabela, coluna ou endpoint — sempre com dados sensíveis mascarados.
3. **Entrega condicional:** perguntas pontuais recebem respostas diretas; auditorias e revisões de arquitetura recebem relatório técnico, checklist e snippets na stack do projeto.
4. **Verificação antes de responder:** checklist final automático garantindo aderência aos artigos da LGPD, respeito aos *gotchas* e sinalização explícita de pontos que exigem validação do **Encarregado (DPO) ou jurídico**.

---

## 🚀 Como Usar

### Instalação (Claude Code / Agentes compatíveis)
1. Clone ou baixe este repositório.
2. Copie a pasta `lgpd-sistemas-web-v2/` para o diretório de skills do seu agente (ex.: `.claude/skills/lgpd-sistemas-web-v2/` no projeto ou `~/.claude/skills/lgpd-sistemas-web-v2/` globalmente).

### Exemplos de Prompts
- *"Audite este controller e o schema Prisma abaixo sob a ótica da LGPD."*
- *"Preciso implementar exclusão de conta (DSAR), mas temos notas fiscais vinculadas ao usuário. Como arquitetar?"*
- *"Revise nossa configuração de cookies e SDKs de analytics/session replay no frontend."*
- *"Gere um rascunho técnico de ROPA para o módulo de faturamento descrito neste documento."*

---

## ⚖️ Aviso Importante (Fronteira Técnica vs. Jurídica)

Esta skill atua exclusivamente no nível de **engenharia e arquitetura de privacidade**. Ela não substitui parecer jurídico, revisão contratual (DPA/CPCs) nem decisões formais do **Encarregado pelo Tratamento de Dados Pessoais (DPO)**, como testes de legítimo interesse (LIA) ou comunicação formal de incidentes à ANPD.

---

## 📄 Licença

Distribuído sob a licença MIT. Sinta-se à vontade para usar, adaptar e contribuir com PRs!
