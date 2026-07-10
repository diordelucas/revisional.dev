# Multi-tenancy e segurança

## Multi-tenancy (discriminator)

Um **tenant** é um escritório/empresa. O isolamento é por coluna `tenant_id`, via
Hibernate `@TenantId`, nas entidades de negócio (`CasoRevisional`,
`UploadDocumento`, `EventoAuditoria`, `ConfiguracaoSistema`). O Hibernate **filtra
automaticamente** todo SELECT/UPDATE/DELETE e preenche o INSERT com o tenant da
requisição.

- `Usuario` referencia `Tenant` por FK, mas **não** tem `@TenantId` de propósito:
  o login é *cross-tenant* (acha o usuário por CPF/e-mail/OAB globalmente e só então
  resolve o tenant).
- O **JWT** carrega o claim `tenant_id`. O `SecurityFilter` popula/limpa o
  `TenantContext` (um `ThreadLocal`) por requisição; o `TenantIdentifierResolver`
  alimenta o Hibernate.

### Papéis (roles)

| Papel | Poder |
| --- | --- |
| `ROLE_SUPER_ADMIN` | Plataforma (MPG). Enxerga todos os escritórios; gerencia tenants. |
| `ROLE_ADMIN` | Dono do escritório. Gerencia membros e configurações. |
| `ROLE_AUDITOR` | Opera casos. |
| `ROLE_VISUALIZADOR` | Somente leitura (GET). |

O `SUPER_ADMIN` roda numa "sessão root" do Hibernate: o filtro de tenant é
desligado nos SELECTs (mas os INSERTs continuam no tenant próprio).

### Onboarding

- **Registro público** (`POST /api/auth/register`) só cria **escritório novo**
  (tenant + 1º usuário `ADMIN`). Nome/CNPJ já existente ⇒ `409`.
- **Membros extras** entram por **convite do admin** (`POST /api/usuarios`) com
  senha temporária e `forcar_troca_senha` (troca obrigatória no 1º login).

## Autenticação (JWT stateless)

- **Token:** `java-jwt` (HMAC256, issuer `revisional-api`, validade 2h).
- **Login flexível:** por e-mail, CPF **ou** OAB.
- **Sessão única:** coluna `token_ativo` — só o último token vale. Login com sessão
  ativa ⇒ `409`; reenviar com `?force=true`.
- **Lockout:** 5 tentativas falhas ⇒ conta bloqueada por 30 min (`403`).
- **Refresh deslizante:** `POST /api/auth/refresh` renova o token antes de expirar.
- **Senhas:** hash **BCrypt**.

!!! warning "LGPD"
    Nunca logar `cliente_cpf` nem valores financeiros reais em exceções. Segredos
    (`JWT_SECRET`, chave da IA) vêm de variáveis de ambiente e a chave da IA é
    gravada **cifrada** (AES-GCM) — nunca retornada em claro.
