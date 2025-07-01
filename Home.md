# Projeto Sistema de Gerenciamento Escolar Infantil - UniFaat

## Orientado por:
- [**Alexandre Tavares**](https://github.com/AleTavares)
- [**Luan Tavares**](https://github.com/luan-tavares)
- **Gustavo Tavares**

### O que é este projeto:

Este é o projeto do curso de Análise e Desenvolvimento de Software do Campus de Atibaia da UniFaat, ele é para evoluir ao longo do curso sendo a primeira fase de desenvolvimento no primeiro semestre de 2025 e a final ao fim do primeiro de 2026. A primeira parte do projeto se consiste do backend do projeto.

Nele é para ser desenvolvido um sistema de gerenciamento escolar em que seja possível gerenciar notas, projetos, turmas, pagamentos e presença com segurança, integridade e disponibilidade.

### O que está sendo utilizado no projeto:

- Docker
- PostgreSQL
- Node.js
- NGINX
- Swagger (Documentação da API)
> Dependencias do Node.js:
>-  Axios, Bcrypt, Chalk, Express, Dotenv, Cli-table, JsonWebToken, Sequelize ORM

## Pré-requisitos de sistema

- Docker e Docker compose [Download Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Git [Download Git](https://git-scm.com/downloads)
- Node.js [Download Node](https://www.nodejs.tech/pt-br/download)
>- (**necessário para desenvolvimento. Na inicialização por docker ele é instalado no container**)
- Insomnia Rest [Download Insomnia](https://insomnia.rest/download)
>- (**Usado somente para testar as rotas do app usando o Insomnia.yaml encontrado na pasta Docs-**)

***

## Organização das pastas:

- APP- (Contém toda a lógica do projeto e os arquivos dockerfile e dockercompose).
>- app nela contém: Os middlewares, models e controllers para as interações do backend.
>- bootstrap estão arquivos inicialização com objetos globais utilizados em toda a lógica do backend
>- Core e docs nessas pasta estão os arquivos para a geração do swagger
>- config contém a configuração do Sequelize ORM.
>- routes nela é feita a definição das rotas da api.
>- pasta docker e arquivo docker-compose.yaml. Na pasta docker é contido os docker files do node e nginx, a pasta postgres(a criação do container dele é definida no docker-compose.yaml) é usada para ter os arquivos de inicialização do banco de dados e inserções para testes do app, docker-compose.yaml é feita a orquestração da rede de containers do sistema.
- Docs- (Contém arquivos para documentação do projeto)
>- MER-DER esta pasta contém arquivos para ilustrar os relacionamentos no banco de dados.
>- Insomnia.yaml é utilizado com o Insomnia Rest feito para testar as rotas do sistema porém deve ser usado com o Insomnia Rest.