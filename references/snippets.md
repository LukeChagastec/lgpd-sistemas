# Snippets de Engenharia de Privacidade (LGPD)

## 1. Sanitização de Logs (Node.js / TypeScript)

Rede de proteção, não substitui registrar apenas campos permitidos. Não detecta nome ou endereço em texto livre.

```typescript
const SENSITIVE = [
  "password", "senha", "token", "secret", "authorization", "cookie", "apikey",
  "cpf", "cnpj", "cartao", "cardnumber", "cvv", "email", "telefone", "phone"
];

const isSensitive = (key: string): boolean => {
  const k = key.toLowerCase().replace(/[^a-z0-9]/g, "");
  return SENSITIVE.some((s) => k.includes(s));
};

const maskText = (v: string): string =>
  v
    .replace(/Bearer\s+[\w.~+\/=-]+/gi, "Bearer [REDACTED]")
    .replace(/[\w.%+-]+@[\w.-]+\.[A-Za-z]{2,}/g, "[EMAIL]")
    .replace(/\b(?:\d[ -]?){13,18}\d\b/g, "[NUMERO]")
    .replace(/\b\d{3}\.?\d{3}\.?\d{3}-?\d{2}\b/g, "[CPF]");

export function sanitizeLogPayload(input: unknown, path = new WeakSet<object>()): unknown {
  if (typeof input === "string") return maskText(input);
  if (typeof input === "number" || typeof input === "bigint") {
    return /^(\d{11}|\d{14,19})$/.test(String(input)) ? "[NUMERO]" : input;
  }
  if (!input || typeof input !== "object") return input;
  if (input instanceof Date) return Number.isNaN(input.getTime()) ? "[DATA INVALIDA]" : input.toISOString();
  if (ArrayBuffer.isView(input) || input instanceof ArrayBuffer) return "[BINARIO]";
  if (path.has(input)) return "[CIRCULAR]";

  path.add(input);
  let out: unknown;
  if (Array.isArray(input) || input instanceof Set) {
    out = Array.from(input, (v) => sanitizeLogPayload(v, path));
  } else {
    const entries: [unknown, unknown][] =
      input instanceof Map ? Array.from(input) : Object.entries(input);
    if (input instanceof Error) {
      entries.push(["name", input.name], ["message", input.message], ["stack", input.stack]);
    }
    out = Object.fromEntries(
      entries.map(([k, v]) => [
        maskText(String(k)),
        isSensitive(String(k)) ? "[REDACTED]" : sanitizeLogPayload(v, path),
      ])
    );
  }
  path.delete(input);
  return out;
}
```

## 2. Pseudonimização com HMAC e Versão de Chave (Python)
O resultado continua sendo dado pessoal. Obtenha as chaves de um cofre/KMS (aqui injetadas por variável de ambiente). Ao rotacionar, busque pelas versões ativas ou recalcule a partir do valor original protegido; não apague a chave antiga antes da migração.

```python
import hashlib
import hmac
import os


def _valid_cpf(d: str) -> bool:
    if len(d) != 11 or d == d[0] * 11:
        return False
    for n in (9, 10):
        total = sum(int(d[i]) * (n + 1 - i) for i in range(n))
        if (total * 10) % 11 % 10 != int(d[n]):
            return False
    return True


def pseudonymize_cpf(cpf: str, version: str | None = None) -> str:
    digits = "".join(c for c in cpf if c in "0123456789")
    if not _valid_cpf(digits):
        raise ValueError("CPF invalido")
    version = version or os.environ["LGPD_PSEUDONYM_KEY_VERSION"]
    key = os.environ[f"LGPD_PSEUDONYM_KEY_{version}"].encode("utf-8")
    if len(key) < 32:
        raise ValueError("Chave HMAC curta")
    mac = hmac.new(key, digits.encode("utf-8"), hashlib.sha256).hexdigest()
    return f"{version}:{mac}"
```

## 3. Consentimento e Eliminação de Dados Cadastrais (SQL / PostgreSQL)

```sql
-- Trilha de consentimento (Art. 8º, §2º)
CREATE TABLE privacy_consent_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    purpose VARCHAR(80) NOT NULL,
    granted BOOLEAN NOT NULL,
    policy_version VARCHAR(32) NOT NULL,
    source VARCHAR(64) NOT NULL,
    ip_hash VARCHAR(80),                   -- HMAC; dado pessoal, anulável no expurgo
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Para trilha só de inclusão, conceda à role da aplicação apenas INSERT e SELECT.
```

```sql
-- Remove identificadores diretos sem quebrar registros fiscais (Art. 16).
-- ATENÇÃO: isoladamente NÃO é anonimização (Art. 12). id e vínculos permanecem.
BEGIN;
UPDATE users
SET full_name = 'TITULAR REMOVIDO',
    email = CONCAT('removido_', id, '@invalid.local'),
    cpf_encrypted = NULL,
    cpf_hmac = NULL,
    phone = NULL,
    anonymized_at = NOW()
WHERE id = $1 AND anonymized_at IS NULL;

UPDATE privacy_consent_log SET ip_hash = NULL WHERE user_id = $1;
COMMIT;
```

Antes de declarar anonimização, verifique pedidos, anexos, texto livre, logs, índices, caches, data lake e backups. O prazo de guarda da prova de consentimento deve ser validado com o DPO.

## 4. Cookie de Sessão Seguro (Express / TypeScript)

```typescript
res.cookie("sid", sessionToken, {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  maxAge: 1000 * 60 * 60 * 2, // 2 horas
  path: "/",
});
```

## 5. Anti-IDOR e DTO (TypeScript)

```typescript
interface Order { id: string; status: string; total: number }
interface Db { query(sql: string, params: string[]): Promise<{ rows: Order[] }> }
interface Auth { userId: string; tenantId: string }

const toOrderDto = ({ id, status, total }: Order) => ({ id, status, total });

// auth vem da sessão validada no servidor, nunca do body ou da query
export async function getOrder(db: Db, auth: Auth, orderId: string) {
  const { rows } = await db.query(
    "SELECT id, status, total FROM orders WHERE id = $1 AND tenant_id = $2 AND owner_id = $3",
    [orderId, auth.tenantId, auth.userId]
  );
  return rows[0] ? toOrderDto(rows[0]) : null; // responder 404
}
```

## 6. DSAR: Acesso e Pedido de Eliminação (Art. 18)

Exemplo mínimo: a exportação deve abranger todas as fontes do inventário de dados. Exigir autenticação, proteção CSRF, limite de requisições e trilha de auditoria.

```typescript
interface DsarDb { query(sql: string, params: string[]): Promise<{ rows: unknown[] }> }

export async function exportMyData(db: DsarDb, userId: string) {
  const profile = await db.query("SELECT full_name, email, phone FROM users WHERE id = $1", [userId]);
  const consents = await db.query(
    "SELECT purpose, granted, policy_version, source, created_at FROM privacy_consent_log WHERE user_id = $1",
    [userId]
  );
  return { generatedAt: new Date().toISOString(), profile: profile.rows[0] ?? null, consents: consents.rows };
}

// Registra o pedido. A eliminação é executada depois de avaliar as guardas do Art. 16.
export async function requestDeletion(db: DsarDb, userId: string) {
  await db.query("INSERT INTO dsar_requests (user_id, type, status) VALUES ($1, 'deletion', 'open')", [userId]);
}
```
