
# GameBox — Front-end

Aplicação front-end do GameBox construída com Angular. Esta branch concentra a interface web, navegação por páginas, componentes reutilizáveis e comunicação com a API REST do backend.

## Funcionalidades

- catálogo público de jogos;
- cadastro e autenticação de usuários;
- biblioteca pessoal e controle de progresso;
- listas públicas e privadas;
- avaliação de jogos;
- perfil do usuário;
- painel administrativo;
- tratamento centralizado de erros e autenticação.

## Tecnologias

- Angular 22
- TypeScript
- RxJS
- Angular Router
- npm
- Vitest

## Estrutura

```text
src/
├── app/
│   ├── components/      # Componentes reutilizáveis
│   ├── pages/           # Páginas da aplicação
│   ├── auth.guard.ts    # Proteção de rotas
│   └── app.routes.ts    # Configuração de navegação
├── environments/        # Configuração de ambiente
├── model/               # Modelos de dados
└── services/            # Comunicação com a API
```

## Pré-requisitos

- Node.js
- npm
- Backend do GameBox em execução

## Instalação e execução

```bash
npm install
npm start
```

A aplicação estará disponível em `http://localhost:4200`.

## Build

```bash
npm run build
```

Os arquivos gerados serão colocados no diretório configurado pelo Angular.

## Testes

```bash
npm test
```

## Integração com backend

A URL base da API é definida em `src/environments/environments.ts`. Verifique se ela aponta para o endereço local do backend antes de iniciar a aplicação:

```text
http://localhost:8080
```

As principais áreas integradas com o backend incluem autenticação, usuários, jogos, avaliações, listas e métricas.

## Branches

- **`main`**: documentação e backend Spring Boot.
- **`front-end`**: aplicação Angular atual.

Para voltar ao backend e à documentação geral:

```bash
git switch main
```

