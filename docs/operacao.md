# Operação (build / run / deploy)

## Back-end (em `revisonalweb_back-end/`)

```bash
./mvnw clean package     # compila e gera o WAR
./mvnw spring-boot:run   # dev, porta 8080
./mvnw test              # suíte de testes
```

## Front-end (em `revisional_front-end/`)

```bash
npm install
npm start                # dev server; proxy /api → localhost:8080
npm run build            # build de produção
```

## Variáveis de ambiente principais

| Variável | Propósito |
| --- | --- |
| `JWT_SECRET` | Assinatura dos tokens de sessão. |
| `SPRING_DATASOURCE_URL` | URL JDBC do PostgreSQL. |
| `SPRING_DATASOURCE_USERNAME` / `_PASSWORD` | Credenciais do banco. |
| `CONFIG_ENC_SECRET` | Chave para cifrar a API key da IA (AES-GCM). |
| `MINIO_ENDPOINT` / `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` / `MINIO_BUCKET` | Armazenamento de documentos. |
| `OPENROUTER_API_KEY` | IA de extração (opcional; sem ela, só regex/OCR). |
| `OCR_LANG` / `OCR_DPI` / `OCR_MAX_PAGINAS` | Parâmetros do Tesseract. |

!!! danger "Produção"
    Os defaults de `JWT_SECRET`, senha do banco e `CONFIG_ENC_SECRET` no
    `application.properties` são **apenas para desenvolvimento**. Em produção,
    defina todos por variável de ambiente — um `JWT_SECRET` default vazado permite
    forjar login.

## Deploy (Docker + GitHub Actions)

Push/merge em `main` dispara `.github/workflows/deploy.yml`, que via SSH numa VPS
faz `git pull` e sobe os containers (`docker/docker-compose.prod.yml`):

- **postgres:16**, **minio**, **backend** (Tomcat 11 + Tesseract, WAR como `ROOT.war`),
- **frontend** (build React servido por nginx),
- **apache-proxy** (reverse proxy SSL 80/443: `/api/`→backend, `/`→frontend),
- **certbot** (Let's Encrypt).

## Git Flow

- `develop` — branch de trabalho/integração.
- `main` — produção (protegida; merge só via Pull Request).

!!! warning "Divergência atual"
    O repositório local está na branch `master`, sem remoto configurado. Alinhar
    com o fluxo `develop`/`main` documentado antes de automatizar o deploy.
