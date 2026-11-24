# Plano do ambiente de desenvolvimento Docker do RecebeAPI

**Status:** proposta de planejamento; ainda não implementada  
**Escopo:** ambiente local de desenvolvimento e testes do MVP

## 1. Objetivo

Definir um ambiente local reproduzível para desenvolver e testar o RecebeAPI
com a API e o banco de dados em contêineres separados, orquestrados pelo
Docker Compose. O ambiente é destinado ao desenvolvimento; não representa uma
configuração de produção.

A estrutura descrita neste plano corresponde à raiz do repositório de código
do RecebeAPI.

## 2. Arquitetura proposta

```mermaid
flowchart LR
    Dev[Desenvolvedor, navegador ou cliente HTTP]
    API[Contêiner da API<br/>FastAPI]
    DB[Contêiner do banco<br/>PostgreSQL]
    Volume[(Volume persistente)]

    Dev -->|HTTP local :8000| API
    API -->|Rede interna do Compose| DB
    DB --> Volume
```

| Componente | Responsabilidade | Configuração proposta |
|---|---|---|
| `api` | Executar a aplicação FastAPI e os testes. | Imagem construída pelo `Dockerfile`; código montado como volume para permitir recarga durante o desenvolvimento; porta publicada apenas em `127.0.0.1:8000`. |
| `db` | Persistir os dados usados pela aplicação e pelos testes de integração. | Imagem oficial PostgreSQL 16; inicialização com variáveis locais; verificação de saúde com `pg_isready`; sem publicação de porta no host por padrão. |
| `postgres_data` | Preservar dados entre reinicializações dos contêineres. | Volume nomeado pelo Compose; removido somente quando houver intenção de apagar o banco local. |

A API deve aguardar o estado saudável do banco antes de iniciar. A conexão
entre os serviços usa o nome `db` como endereço do PostgreSQL na rede interna
do Compose. Para ferramentas de administração instaladas no host, a publicação
de `5432` pode ser habilitada opcionalmente e limitada a `127.0.0.1`.

## 3. Estrutura planejada do repositório de código

```text
recebeapi/
├── Dockerfile
├── compose.yaml
├── .env.example
├── pyproject.toml
├── README.md
├── src/
│   └── recebeapi/
│       └── main.py
├── tests/
└── docs/
```

O arquivo `.env.example` documenta as variáveis necessárias. Cada ambiente
local deve usar uma cópia chamada `.env`, sem credenciais de produção. O
arquivo `.env` local não deve ser versionado.

Variáveis iniciais previstas:

| Variável | Uso |
|---|---|
| `POSTGRES_DB` | Nome do banco de desenvolvimento. |
| `POSTGRES_USER` | Usuário local do banco. |
| `POSTGRES_PASSWORD` | Senha local, exclusiva para desenvolvimento. |
| `DB_HOST` | Nome do serviço PostgreSQL na rede Compose; valor esperado: `db`. |
| `DB_PORT` | Porta interna do PostgreSQL; valor esperado: `5432`. |

## 4. Sequência de implementação

1. **Criar a base da aplicação:** estabelecer `src/recebeapi/`, `tests/`,
   `docs/` e `pyproject.toml`, incluindo as
   dependências de execução e teste.
2. **Criar os contêineres:** configurar `Dockerfile` e `compose.yaml` para a
   API e o PostgreSQL, com rede interna,
   volume persistente, variáveis por ambiente e verificação de saúde do banco.
3. **Adicionar o ponto de entrada:** implementar `main.py` e um endpoint de
   saúde que permita verificar a inicialização da API e, quando aplicável, a
   conectividade com o banco.
4. **Documentar a execução:** registrar pré-requisitos, configuração do `.env`,
   comandos de inicialização, testes, logs e encerramento.
5. **Validar a reprodução:** executar a inicialização em ambiente limpo e
   confirmar que a aplicação e os testes funcionam sem depender de serviços
   externos ou dados pessoais reais.

## 5. Operação local prevista

Na raiz do repositório, após a criação dos arquivos da aplicação, o fluxo de
uso deverá ser:

```bash
cp .env.example .env
docker compose up --build
```

Em outro terminal, os testes poderão ser executados no contêiner da API:

```bash
docker compose exec api pytest
```

Para encerrar os serviços mantendo os dados do banco:

```bash
docker compose down
```

A opção `down -v` apaga o volume do PostgreSQL e, portanto, os dados locais.
Ela não deve ser usada como procedimento rotineiro de encerramento.

## 6. Critérios de aceitação do ambiente

- A API e o banco iniciam com um único comando do Docker Compose.
- A API só é considerada pronta após o banco passar na verificação de saúde.
- O código da aplicação pode ser alterado no host sem reconstruir a imagem a
  cada mudança.
- Os dados do PostgreSQL persistem após parar e iniciar os contêineres.
- A porta da API é acessível somente pela máquina local no ambiente de
  desenvolvimento; a porta do banco não é publicada por padrão.
- As credenciais são configuradas fora do código e não são adicionadas ao
  controle de versão.
- Os comandos de inicialização e teste são documentados e reproduzíveis.

## 7. Limites e decisões pendentes

Esta proposta não configura produção, HTTPS externo, alta disponibilidade,
escala horizontal, filas ou credenciais de provedores. Esses itens não são
necessários para o ambiente local do MVP e devem ser avaliados separadamente
se o escopo mudar.

Antes de fechar a configuração, devem ser confirmados o driver de PostgreSQL
adotado pela aplicação, as dependências de sistema necessárias ao
processamento de imagens e o comportamento do endpoint de saúde. A exposição
opcional da porta do banco deve permanecer restrita a `localhost`.
