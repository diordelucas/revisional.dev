# Arquitetura

## Stack (estado real do código)

- **Java 17 (LTS)**, **Spring Boot 4.1.0**, empacotamento **WAR** (Tomcat externo).
- **PostgreSQL** + **Flyway** (migrações `V1`..`V5`).
- **Spring Security + JWT** (`com.auth0:java-jwt`) — autenticação stateless.
- **PDFBox 3** (texto de PDF) + **Tess4J 5** (OCR Tesseract) + **OpenPDF 2** (geração de laudos).
- **MinIO** (armazenamento de documentos, compatível com S3).
- **Lombok**; build via **Maven** (`mvnw`).
- Front-end: **React 19**, **React Router 7**, **Material UI v7**, **SweetAlert2**, **Axios**.

## Camadas do back-end (Clean Architecture)

```
controller/  → endpoints REST (não têm regra de negócio)
service/     → lógica isolada (cálculo, OCR, BCB, PDF) — NÃO conhece banco nem HTTP
repository/  → Spring Data JPA
model/       → entidades JPA
dto/         → objetos de transporte / composições salvas como JSONB
config/      → configs globais e ParametrosSistema (sem números mágicos)
security/    → filtros JWT, contexto de tenant, hash de senha (BCrypt)
util/        → formatação pt-BR para PDF
```

Pacote base: `br.com.mpgsistemas.revisionalweb.api`.

### Regra de isolamento

Um *service* recebe um DTO, aplica as fórmulas e devolve um DTO. Ele **não acessa
banco nem HTTP**. Isso mantém o motor de cálculo testável e reproduzível — requisito
para valor pericial.

## Modelagem de dados

- **Relacional:** `Tenant` (1:N) `Usuario` (1:N) `CasoRevisional`; o caso tem
  (1:N) `UploadDocumento` e `EventoAuditoria`.
- **JSONB:** DTOs complexos (`DadosContrato`, `ResultadoCalculo`, `ReferenciaMercado`)
  são serializados em uma coluna JSON (`@JdbcTypeCode(SqlTypes.JSON)`) — evita
  explosão de tabelas. **JSONB** é o tipo JSON binário e indexável do PostgreSQL.

## Fluxo de um caso

```
criar caso → upload documento (202) → extração OCR+IA em background
   → conferência do operador (aplicar candidatos) → analisar
   → auditoria (score/matriz) → laudos PDF / pacote ZIP
```

O upload devolve **202 Accepted** e a extração pesada segue assíncrona; o front
acompanha por *polling* em `GET /casos/{id}/upload/progresso`.
