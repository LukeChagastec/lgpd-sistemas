# Template Técnico de ROPA (Registro das Operações de Tratamento — Art. 37 LGPD)

Preencha os campos com base no artefato analisado. Onde faltar evidência técnica, marque como `Não verificável / Validar com DPO`.

## 1. Identificação do Processo e Agentes
- **Nome do Sistema / Módulo:** `<Ex.: Módulo de Faturamento Web>`
- **Controlador:** `<Razão Social e CNPJ>`
- **Operadores / Suboperadores (Art. 39):** `<Ex.: AWS (hospedagem), SendGrid (e-mail transacional), Sentry (monitoramento)>`
- **Encarregado / DPO (Art. 41):** `<Nome/Contato ou Canal do Titular>`

## 2. Mapeamento do Fluxo de Dados

| Etapa / Endpoint | Dados Tratados (PII / Sensíveis) | Categoria de Titulares | Finalidade Específica (Art. 6º, I) | Base Legal Presumida (Art. 7º / 11 / 14) | Compartilhamento / Transferência Internacional (Art. 33) | Prazo de Retenção e Descarte (Art. 15 e 16) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<POST /api/...>` | `<Ex.: Nome, CPF, e-mail, IP>` | `<Ex.: Clientes B2B, analistas>` | `<Ex.: Emissão de fatura e cobrança>` | `<Ex.: Execução de contrato / Obrigação legal fiscal>` | `<Ex.: Provedor SMTP (EUA - CPCs Res. ANPD 19/2024)>` | `<Ex.: 5 anos (obrigação fiscal) + anonimização após prazo>` |

## 3. Controles Técnicos de Segurança (Art. 46)
- **Em trânsito:** `<Ex.: TLS 1.2+ / HSTS>`
- **Em repouso:** `<Ex.: Criptografia de disco/banco RDS KMS; senhas com Argon2id/bcrypt>`
- **Controle de acesso e auditoria:** `<Ex.: RBAC, validação de tenant por recurso, logs de acesso retidos por 6 meses (Marco Civil Art. 15)>`
- **Atendimento ao titular (Art. 18):** `<Como o dado é exportado, retificado ou anonimizado>`

> Não preencha este documento com dados pessoais ou segredos reais. Liste nomes de campos, não valores.
