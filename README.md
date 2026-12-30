# GameBox

Aplicação web para organização e descoberta de jogos eletrônicos, desenvolvida como Projeto Integrador do 3º semestre.

O GameBox permite explorar um catálogo de jogos, criar uma biblioteca pessoal, acompanhar o progresso de cada título, publicar avaliações e organizar listas públicas ou privadas.

## Visão geral

O projeto utiliza uma API REST em Java e uma arquitetura em camadas baseada nas práticas do Spring Boot. A aplicação foi estruturada para facilitar a manutenção, a integração com aplicações front-end e a evolução de funcionalidades.

## Funcionalidades

- Catálogo público de jogos com busca por nome
- Cadastro e autenticação de usuários
- Perfis com nome, foto e biografia
- Biblioteca pessoal de jogos
- Controle de progresso:
  - Não jogado
  - Jogando
  - Quero jogar
  - Zerado
  - Platinado
  - Abandonado
- Criação de listas públicas e privadas
- Avaliações com nota e comentário
- Cálculo da nota média dos jogos
- Gerenciamento de usuários e jogos
- Métricas para o painel administrativo

## Tecnologias

- Java 21
- Spring Boot 4.1.1
- Spring Web
- Spring Data JPA
- Spring Security
- BCrypt
- Banco de dados H2
- SpringDoc OpenAPI / Swagger
- Maven
- Angular (integração planejada)

## Arquitetura

```text
com.gamebox.app
├── Config         # Configurações da aplicação e CORS
├── Controller     # Endpoints REST
├── Service        # Regras de negócio
├── Repository     # Persistência com Spring Data JPA
├── Domain         # Entidades JPA
├── Dto            # Objetos de entrada e saída da API
├── Security       # Configuração de segurança e criptografia
└── Enum           # Papéis e status dos jogos
```

## Pré-requisitos

- Java 21
- Maven 3.9 ou superior
- Git

## Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/Luife-correia/GameBox.git
cd GameBox/gamebox
```

2. Execute a aplicação:

```bash
./mvnw spring-boot:run
```

No Windows:

```bat
mvnw.cmd spring-boot:run
```

A API estará disponível em `http://localhost:8080`.

## Documentação da API

Com a aplicação em execução, a documentação interativa do Swagger pode ser acessada em:

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- Console do banco H2: `http://localhost:8080/h2-console`

## Principais endpoints

| Recurso | Caminho base | Operações principais |
|---|---|---|
| Usuários | `/usuarios` | Cadastro, login, consulta, atualização e exclusão |
| Jogos | `/jogos` | Consulta, cadastro, atualização e exclusão |
| Avaliações | `/avaliacoes` | Criação, consulta, atualização e exclusão |
| Listas de jogos | `/ListaJogos` | Criação, atualização e exclusão |
| Métricas | `/metricas` | Consulta das métricas gerais do sistema |

## Dados iniciais

O projeto possui a estrutura planejada para utilização de DataLoaders durante a inicialização da aplicação, com o objetivo de popular o ambiente H2 com usuários, jogos, listas, vínculos de biblioteca e avaliações para facilitar os testes.

## Documentação adicional

- [Escopo atualizado do projeto](ESCOPO_PROJETO_GAMEBOX.md)
- [Guia de integração Java e Angular](GUIA_INTEGRACAO_JAVA_ANGULAR_GAMEBOX.md)
- [Documentação de integração do front-end](DOCUMENTACAO_INTEGRACAO_FRONTEND_GAMEBOX.md)
- [Estudo sobre DataLoaders](DATALOADERS_ESTUDO.md)

## Equipe

Projeto desenvolvido por:

- Laura
- Luciano
- Luiz
- Michel
- Rafael

## Licença

Este projeto foi desenvolvido para fins acadêmicos como parte de um Projeto Integrador. A definição de uma licença pública ainda não foi realizada.
