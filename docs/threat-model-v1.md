# Threat Model v1 — VAmPI (Fase 0)

## Escopo e Ativos
- **Aplicação:** VAmPI (API REST em Python/Flask rodando em container Docker).
- **Ativos críticos:** credenciais de usuários (e-mail/senha), tokens JWT, privilégios administrativos (`admin`), registros de livros (`secret_content`) e integridade do banco de dados.

## Pontos de Entrada (Superfície de Ataque)
- Autenticação e cadastro: `POST /users/v1/register`, `POST /users/v1/login`, `GET /me`
- Gestão de contas: `GET /users/v1`, `GET /users/v1/_debug`, `GET/DELETE /users/v1/{username}`, `PUT /users/v1/{username}/email`, `PUT /users/v1/{username}/password`
- Recursos e manutenção: `GET/POST /books/v1`, `GET /books/v1/{book_title}`, `GET /createdb`

## 5 Principais Ameaças Iniciais

| # | Ameaça | Endpoint(s) | Categoria (OWASP API) | Mitigação planejada no lab |
|---|---|---|---|---|
| 1 | Exposição de dados sensíveis em rota de debug | `GET /users/v1/_debug` | API3 / API9 | Remover/bloquear rota de debug em produção; validar com DAST (Fase 4). |
| 2 | Mass Assignment (auto-promoção para admin) | `POST /users/v1/register` | API3:2023 | Allowlist explícita de campos aceitos no cadastro; revisar em code review (Fase 2/4). |
| 3 | BOLA / BFLA (alterar ou deletar conta de outro usuário) | `PUT .../email`, `PUT .../password`, `DELETE /users/v1/{username}` | API1 / API5 | Validar ownership via subject do JWT no servidor; regra custom Semgrep (Fase 2). |
| 4 | Quebra de autenticação / SQL Injection | `POST /users/v1/login`, `GET /users/v1/{username}` | API2 / Injection | Queries parametrizadas, JWT seguro e rate limiting; SAST no PR (Fase 2). |
| 5 | Reset não autenticado do banco de dados (DoS/destruição) | `GET /createdb` | API5:2023 | Remover endpoint administrativo da API pública ou exigir autenticação forte. |
