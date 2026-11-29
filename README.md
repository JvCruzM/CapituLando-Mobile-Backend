<p align="center">
  <img src="assets/brand/capitulando-logo.png" alt="Logo do CapituLando" width="240" />
</p>

# CapituLando Mobile — Backend

API para escritores organizarem histórias, capítulos, personagens e os universos de suas obras. Desenvolvida com Express e PostgreSQL, oferece autenticação, persistência dos dados, acompanhamento de progresso e ferramentas para preservar o trabalho do autor.

Este repositório contém o **backend mobile**, em JavaScript, utilizado pelo aplicativo React Native/Expo. A API compartilha o banco de dados e as contas com o backend Spring Boot do projeto CapituLando web, quando ambos estão configurados para o mesmo ambiente.

## Equipe

| Integrante | RA |
| --- | --- |
| João Vitor Cruz de Menezes | 00000859900 |
| João Marcos Freire Macedo | 00000860074 |
| Márcio Henrique dos Santos | 00000860052 |
| Jamilly Vitória Dos Santos Silva | 00000860055 |
| Elidiane Moniky Vitória Nunes da Silva | 00000859928 |

### Divisão das responsabilidades no backend

| Integrante | Área |
| --- | --- |
| João Vitor | Estrutura da API, banco e compatibilidade com o web, raças, criaturas, itens, exportação/restauração de backups e deploy. |
| João Marcos | Autenticação, e-mails de confirmação e recuperação, perfil, preferências, JWT, Argon2, refresh tokens e RBAC. |
| Márcio | Personagens e relacionamentos, locais, organizações, regras do universo, eventos, participantes e middlewares de segurança. |
| Jamilly | Capítulos, rascunhos, persistência do espaço de escrita, controle de versões/conflitos e tratamento global de erros. |
| Elidiane Moniky | Histórias, ideias, metas e dados do painel de progresso. |

## Funcionalidades

### Conta e preferências

- Cadastro, login, confirmação de e-mail e recuperação de senha por e-mail.
- Senhas protegidas com Argon2 e autenticação com JWT.
- Sessões persistentes com refresh tokens, rotação e detecção de reutilização.
- Logout, listagem e revogação das sessões da própria conta.
- Consulta e edição de perfil, preferências e solicitação de alteração do e-mail.
- Controle de acesso pelos papéis `AUTHOR` e `ADMIN`.

### Planejamento das obras

- Criação, listagem, edição e exclusão de histórias.
- Persistência de ideias, categorias e associação opcional a uma história.
- Persistência de metas, unidades, progresso e estado de conclusão.
- Painel com indicadores e resumo das histórias do autor.

### Escrita

- Criação, consulta individual, edição e exclusão de capítulos e rascunhos.
- Armazenamento de conteúdo formatado com sanitização de HTML.
- Persistência do espaço de escrita e dos dados de recuperação.
- Controle de versão para detectar conflitos entre sessões.

### Construção do universo e backups

- CRUD de raças, criaturas, itens, locais, organizações e regras do universo.
- CRUD de personagens, relacionamentos entre personagens e vínculos com organizações.
- Eventos, participantes e dados para organização da cronologia.
- Consulta dos elementos de uma história para composição das telas do aplicativo.
- Exportação e restauração de backups em JSON, além da limpeza dos dados do autor.

### Segurança e validação

- Validação das requisições e das variáveis de ambiente com Zod.
- Verificação de propriedade: uma conta não pode consultar ou alterar os recursos de outra.
- Limitação de requisições com `express-rate-limit`.
- Cabeçalhos de segurança com Helmet e configuração de CORS.
- Tratamento global de erros com `AppError`, mensagens JSON e códigos HTTP.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Node.js e JavaScript com ES Modules | Execução da API e organização dos imports/exports. |
| Express 5 | Rotas HTTP e middlewares. |
| PostgreSQL e `pg` | Persistência, consultas parametrizadas e transações. |
| Argon2 e `jsonwebtoken` | Hash de senhas e emissão/validação de JWT. |
| Zod | Validação dos dados recebidos e da configuração do ambiente. |
| Nodemailer | Envio de e-mails por SMTP. |
| Helmet, CORS e `express-rate-limit` | Cabeçalhos de segurança, acesso por origem e limites de requisições. |
| `sanitize-html` e esbuild | Sanitização do conteúdo e geração do bundle compatível do sanitizador. |
| Node Test Runner e PGlite | Testes automatizados com PostgreSQL temporário. |
| Postman | Catálogo de requisições e demonstração de CRUD e relacionamentos. |
| Vercel e Neon | Publicação da API e hospedagem do banco PostgreSQL. |

## Integração com o aplicativo e o projeto web

O [frontend mobile](https://github.com/JvCruzM/CapituLando-Mobile) acessa esta API por HTTP. A API aplica as regras de negócio, valida a sessão e consulta o PostgreSQL; o aplicativo não se conecta diretamente ao banco.

Quando o Express e o Spring Boot utilizam o mesmo banco, a conta e os registros persistidos podem ser utilizados tanto no mobile quanto no web. As alterações precisam ser carregadas novamente pelo cliente para aparecer em outra sessão. Ambientes ligados a branches diferentes do Neon possuem dados independentes.

As migrations do banco compartilhado são mantidas no backend Spring Boot. Para preparar um banco novo, aplique as migrations daquele projeto, incluindo a V9 para a persistência relacional de ideias e metas. Não é necessário repetir uma migration já aplicada no mesmo banco. Os arquivos SQL de `tests/` são fixtures de teste e não devem ser usados para preparar o banco publicado.

Ideias e metas utilizam as tabelas `ideas` e `goals`, embora as URLs mantenham o contrato `/api/workspace/ideas` e `/api/workspace/goals`. As demais seções do workspace guardam os dados de interface e escrita previstos por seus contratos.

Os e-mails enviados por esta API apontam para as páginas `/confirmar-email` e `/redefinir-senha` do endereço definido em `FRONTEND_URL`, com o parâmetro `source=mobile`. O frontend web precisa encaminhar essas operações para a API mobile correspondente. Após concluir o procedimento no navegador, o usuário retorna manualmente ao aplicativo.

## Como executar

### Pré-requisitos

- Node.js **22.13.0 ou superior**.
- npm e Git.
- PostgreSQL acessível, com as migrations compartilhadas aplicadas.
- Servidor SMTP disponível para testar cadastro, confirmação e recuperação de senha.
- Frontend web com as páginas de confirmação e recuperação para concluir os fluxos pelos links dos e-mails.

### Instalação

```sh
git clone https://github.com/JvCruzM/CapituLando-Mobile-Backend.git
cd CapituLando-Mobile-Backend
npm ci
```

O `postinstall` executa `npm run build:sanitizer`, que gera o bundle do sanitizador em `dist/`. Esse conteúdo é gerado na instalação e não precisa ser versionado.

### Configuração do ambiente

Copie [.env.example](.env.example) para `.env` na raiz do projeto. No PowerShell:

```powershell
Copy-Item .env.example .env
```

Preencha a conexão PostgreSQL, uma chave JWT própria e os dados do SMTP. As variáveis são verificadas ao iniciar a API.

| Variável | Descrição |
| --- | --- |
| `NODE_ENV` | Ambiente de execução: `development`, `test` ou `production`. O padrão é `development`. |
| `HOST` | Endereço de escuta do servidor local. Padrão: `0.0.0.0`. |
| `PORT` | Porta do servidor local. Padrão: `3000`. |
| `DATABASE_URL` | Conexão PostgreSQL do ambiente escolhido. |
| `CORS_ORIGINS` | Origens web permitidas, separadas por vírgula, sem caminhos nem barra final. |
| `JWT_SECRET` | Chave para assinatura dos tokens, com pelo menos 32 caracteres. |
| `JWT_ISSUER` | Identificador do emissor dos tokens. Padrão: `capitulando-mobile-api`. |
| `ACCESS_TOKEN_SECONDS` | Validade do access token, em segundos. Padrão: `900`. |
| `REFRESH_SESSION_DAYS` | Duração da sessão com refresh token, em dias. Padrão: `30`. |
| `FRONTEND_URL` | URL do frontend web responsável por abrir os links enviados por e-mail. |
| `SMTP_HOST` | Endereço do servidor de e-mail. |
| `SMTP_PORT` | Porta SMTP. O modelo local utiliza `1025`. |
| `SMTP_SECURE` | `true` para TLS desde a conexão; `false` para conexão sem TLS inicial, com STARTTLS conforme o servidor. |
| `SMTP_USER` | Usuário de autenticação do SMTP, quando exigido. |
| `SMTP_PASSWORD` | Senha ou credencial do SMTP. |
| `MAIL_FROM` | Remetente autorizado pelo provedor de e-mail. O valor `capitulando@localhost.test` é para uso local. |

O `.env` é ignorado pelo Git; somente o modelo `.env.example` deve ser versionado. Credenciais de banco, SMTP e a chave JWT pertencem ao backend e não devem ser colocadas no frontend nem nos arquivos Postman publicados.

### Iniciar o servidor

```sh
npm run dev
```

Com a porta padrão, a API fica disponível em `http://localhost:3000`. Para executar sem observar alterações nos arquivos, use `npm start`.

Confira a rota de saúde:

```http
GET http://localhost:3000/health
```

```json
{
  "status": "ok",
  "service": "capitulando-mobile-api"
}
```

Essa rota confirma que a API iniciou e responde HTTP. Para verificar também banco e autenticação, faça login com uma conta confirmada e consulte uma rota protegida.

### Comandos disponíveis

| Comando | Finalidade |
| --- | --- |
| `npm run dev` | Inicia a API com reinício ao alterar arquivos e leitura do `.env`. |
| `npm start` | Inicia a API com leitura do `.env`. |
| `npm test` | Executa os testes automatizados. |
| `npm run build:sanitizer` | Gera o bundle do sanitizador; também é executado pelo `postinstall`. |

## Rotas principais

As rotas dos dados do autor exigem o cabeçalho `Authorization: Bearer <accessToken>`. Saúde, cadastro, login, confirmação/recuperação e renovação possuem os acessos públicos necessários aos seus fluxos; a renovação exige um refresh token válido.

| Recurso | Métodos e caminhos |
| --- | --- |
| Saúde | `GET /health` |
| Cadastro e login | `POST /api/auth/register`, `POST /api/auth/login` |
| Confirmação de e-mail | `POST /api/auth/verify-email`, `POST /api/auth/resend-verification` |
| Recuperação de senha | `POST /api/auth/forgot-password`, `POST /api/auth/reset-password` |
| Conta e sessão | `GET /api/auth/me`, `POST /api/auth/refresh`, `POST /api/auth/logout` |
| Alteração de e-mail | `POST /api/auth/change-email` |
| Sessões | `GET /api/sessions`, `DELETE /api/sessions/:sessionId` |
| Estatísticas de sessões | `GET /api/sessions/stats`, exclusivo de `ADMIN` |
| Perfil e configurações | `GET/PUT /api/profile`, `GET/PUT /api/profile/settings` |
| Histórias | `GET/POST /api/stories`, `PUT/DELETE /api/stories/:storyId` |
| Universo da história | `GET /api/universe/stories`, `GET /api/universe/stories/:storyId` |
| Elementos do universo | `GET/POST /api/stories/:storyId/{recurso}`, `GET/PUT/DELETE /api/stories/:storyId/{recurso}/:id` |
| Participantes de eventos | `GET/POST /api/stories/:storyId/event-characters`, `DELETE /api/stories/:storyId/event-characters/:id` |
| Capítulos e rascunhos | `GET/POST /api/writing/stories/:storyId/items`, `GET/PUT/DELETE /api/writing/stories/:storyId/items/:itemId` |
| Workspace de escrita | `GET/PUT /api/writing/workspace` |
| Ideias e metas | `GET/PUT /api/workspace/ideas`, `GET/PUT /api/workspace/goals` |
| Painel | `GET /api/dashboard` |
| Backup | `GET/POST/DELETE /api/backup` |

Na linha de elementos do universo, substitua `{recurso}` por `races`, `creatures`, `items`, `locations`, `organizations`, `world-rules`, `characters`, `events`, `character-relationships` ou `character-organizations`. Os nomes dos parâmetros de ID variam por recurso; consulte as requisições Postman para os corpos e exemplos completos.

Os relacionamentos utilizam URLs compostas. Por exemplo, `/api/stories/:storyId/character-relationships` associa personagens da história, enquanto `/api/stories/:storyId/character-organizations` vincula personagens a organizações da mesma história. A API verifica tanto a propriedade da história quanto a validade dos vínculos.

As respostas utilizam códigos HTTP conforme a operação, como `200` para consultas/edições, `201` para criação de recursos, `202` para cadastro aceito e `204` para exclusão/logout. Validação, ausência de autenticação, falta de permissão, recurso inexistente e conflito podem retornar `400`, `401`, `403`, `404` e `409`.

## Verificações do projeto

```sh
npm test
```

Os testes verificam autenticação, envio de e-mails com transporte simulado, autorização, isolamento entre contas, histórias, escrita, versões, backups, painel, enciclopédia e execução das coleções Postman. Os testes de integração utilizam PGlite em banco temporário, sem acessar o banco configurado no `.env` e sem enviar e-mails reais.

`tests/auth-schema.sql` e `tests/project-schema.sql` preparam os esquemas de teste. `tests/schema.js` é o helper compartilhado das suítes que usam o esquema completo. Opcionalmente, `TEST_MIGRATIONS_DIR` permite apontar as suítes compatíveis para o diretório de migrations Flyway do backend web.

Complemente os testes automatizados pela validação do ambiente publicado:

1. Consultar `/health` e conferir o funcionamento do login e de uma rota com acesso protegido.
2. Cadastrar uma conta, confirmar o e-mail, recuperar a senha e validar os links no navegador.
3. Renovar a sessão, fazer logout e confirmar que o token encerrado não acessa os dados.
4. Criar, consultar, editar e excluir entidades e seus relacionamentos pelo Postman.
5. Utilizar duas contas para verificar que uma não acessa ou altera os dados da outra.
6. Salvar ideias e metas, validar revisões e conferir a persistência nas tabelas específicas.
7. Editar um capítulo em duas sessões e verificar a resposta de conflito de versão.
8. Exportar e restaurar um backup em uma conta de testes.

### Testes pelo Postman

| Arquivo | Uso |
| --- | --- |
| [Coleção completa da API](postman/CapituLando-API.postman_collection.json) | Catálogo para executar requisições individualmente. |
| [Coleção para o vídeo](postman/CapituLando-Video.postman_collection.json) | Sequência de CRUD de quatro entidades, dois relacionamentos, logout e proteção da sessão. |
| [Ambiente Vercel](postman/CapituLando-Vercel.postman_environment.json) | Modelo de variáveis para a API publicada, sem credenciais preenchidas. |

Importe os arquivos e selecione o ambiente. Confira `baseUrl` e preencha `email` e `password` com uma conta de testes confirmada. Os scripts capturam tokens e IDs automaticamente. Para validar o isolamento entre contas, o catálogo também utiliza `otherEmail` e `otherPassword`.

Execute as seis pastas da coleção de vídeo na ordem. Ao executar pastas separadamente no Runner, habilite **Keep variable values** para preservar as variáveis entre execuções. O roteiro cria e exclui suas próprias amostras, identificadas por variáveis `video...`; não substitua esses IDs por registros permanentes.

Não execute o catálogo completo de uma vez: ele contém operações independentes, tokens de e-mail manuais, exclusões e logout. Crie os recursos necessários, teste os vínculos e remova primeiro os relacionamentos. Para ideias e metas, consulte a revisão antes de salvar; em caso de `409`, carregue a versão atual antes de tentar novamente.

Os arquivos versionados devem permanecer sem senhas e tokens pessoais. Não publique um export do ambiente preenchido com credenciais.

## Publicação e ambiente de avaliação

A entrada HTTP para publicação está em `src/app.js`, que exporta a aplicação Express inicializada. `src/server.js` inicia a escuta utilizada na execução local.

Na Vercel, configure as variáveis do backend no projeto, incluindo `NODE_ENV=production`, `DATABASE_URL`, `JWT_SECRET`, configuração de e-mail, `FRONTEND_URL` e as origens web permitidas. A instalação precisa executar o `postinstall` para gerar o sanitizador. `HOST` e `PORT` são usados pela execução local.

O ambiente de avaliação utiliza uma API separada ligada à branch **`avaliacao-backend`** do Neon. Confira o endereço no arquivo de ambiente do Postman. A conexão com a branch é definida por `DATABASE_URL`, e não por `NODE_ENV`. Os testes manuais e as exclusões da demonstração devem utilizar essa API de avaliação.

Mantenha pelo menos dois registros de cada entidade e relacionamento pré-cadastrados para a apresentação, separados das amostras temporárias do vídeo. O professor utiliza a URL da API e uma conta de demonstração; não precisa das credenciais do PostgreSQL.

## Organização do repositório

```text
assets/brand/           Logo e identidade visual
src/
  app.js                Aplicação Express inicializada para publicação
  create-app.js         Composição dos routers e middlewares
  server.js             Inicialização do servidor local
  config/               Validação das variáveis de ambiente
  database/             Conexão PostgreSQL e transações
  modules/              Funcionalidades organizadas por domínio
    auth/               Autenticação e tokens
    profile/            Perfil e preferências
    sessions/           Consulta e revogação de sessões
    stories/            Histórias
    writing/            Capítulos, rascunhos e workspace de escrita
    workspace/          Ideias, metas e seções persistidas
    dashboard/          Indicadores de progresso
    backups/            Exportação, restauração e limpeza
    ...                 Personagens, universo, eventos e relacionamentos
  shared/
    errors/             Classe AppError
    middlewares/        Autenticação, segurança e tratamento de erros
    utils/              Utilitários de criptografia
postman/                Coleções e ambiente para testar a API
tests/                  Testes automatizados e fixtures SQL
scripts/                Geração do bundle do sanitizador
.env.example            Modelo da configuração local
```

Os arquivos `index.js` de módulos, middlewares, erros e banco centralizam os exports públicos, aplicando o **Barrel Pattern**. A composição da aplicação importa as fábricas dos routers pelo barrel de módulos.

## Licença

Este projeto utiliza a licença [MIT](LICENSE).
