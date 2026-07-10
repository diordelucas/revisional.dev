# API REST

A API é catalogada no Backstage como a entidade **`revisional-api`** (`kind: API`,
tipo `openapi`). A especificação vive em
[`revisonalweb_back-end/openapi.yaml`](https://backstage.io/docs/features/software-catalog/descriptor-format#kind-api)
e é renderizada como **Swagger UI** na aba *Definition* da API no portal.

## Grupos de endpoints

| Prefixo | Tag | Acesso |
| --- | --- | --- |
| `/api/auth` | Autenticação | Público (login/register) + autenticado |
| `/api/casos` | Casos | Autenticado (JWT) |
| `/api/configuracoes` | Configurações | `ROLE_ADMIN` |
| `/api/normas` | Normas | Autenticado |
| `/api/tenants` | Escritórios | `ROLE_SUPER_ADMIN` |
| `/api/usuarios` | Usuários | `ROLE_ADMIN` (troca de senha: qualquer papel) |

## Convenções

- **Autenticação:** header `Authorization: Bearer <jwt>`.
- **Upload assíncrono:** `POST /casos/{id}/upload` responde **202**; acompanhe por
  `GET /casos/{id}/upload/progresso`.
- **Binários:** laudos (`/relatorio/{tipo}`), pacote ZIP (`/pacote`) e documentos
  são retornados como *stream* (PDF/zip/octet-stream).

## Geração automática (opcional, recomendado)

Hoje o `openapi.yaml` é mantido **manualmente**. Para gerá-lo a partir dos
controllers e evitar divergência, avaliar o **springdoc-openapi** no back-end:

- expõe `/v3/api-docs` (o OpenAPI vivo) e `/swagger-ui.html` embutido;
- a entidade `revisional-api` pode então apontar para o endpoint gerado.

!!! note "Atenção à versão"
    O back-end usa **Spring Boot 4.1** (muito recente). É preciso validar a
    compatibilidade da versão do springdoc antes de adotar — as linhas 2.x miram
    Spring Boot 3.x.
