# DER mínimo para o MVP — RecebeAPI

Este documento apresenta uma proposta mínima de banco relacional para o
funcionamento essencial do MVP. Ele não é um esquema implementado.

O modelo evita tabelas específicas de evolução, como lembretes, relatórios,
assinaturas de webhook e histórico separado de locais. Informações de
processamento, registro, alteração de estado e entrega são reduzidas às
entidades necessárias às consultas e regras básicas.

```mermaid
erDiagram
    CONDOMINIO {
        bigint id PK
        string nome
    }

    UNIDADE {
        bigint id PK
        bigint condominio_id FK
        string identificacao
    }

    MORADOR {
        bigint id PK
        bigint unidade_id FK
        string nome
        string telefone
    }

    PORTEIRO {
        bigint id PK
        bigint condominio_id FK
        string nome
        boolean ativo
    }

    LOCAL_ARMAZENAMENTO {
        bigint id PK
        bigint condominio_id FK
        string nome
        boolean padrao
    }

    PROCESSAMENTO_IMAGEM {
        bigint id PK
        bigint condominio_id FK
        bigint unidade_informada_id FK
        string referencia_imagem
        string dados_lidos
        smallint confianca
        string status
        datetime criado_em
    }

    ENCOMENDA {
        bigint id PK
        bigint processamento_id FK
        bigint unidade_id FK
        bigint morador_id FK
        bigint porteiro_id FK
        bigint local_id FK
        string remetente
        string codigo_rastreamento
        string status
        datetime recebida_em
        datetime retirada_em
    }

    EVENTO {
        bigint id PK
        bigint encomenda_id FK
        bigint porteiro_id FK
        string tipo
        string descricao
        datetime ocorrido_em
    }

    NOTIFICACAO {
        bigint id PK
        bigint encomenda_id FK
        string canal
        string status
        datetime criada_em
        datetime enviada_em
    }

    CLIENTE_API {
        bigint id PK
        bigint condominio_id FK
        string nome
        string chave_hash
        boolean ativo
    }

    CONDOMINIO ||--o{ UNIDADE : possui
    CONDOMINIO ||--o{ PORTEIRO : autoriza
    CONDOMINIO ||--o{ LOCAL_ARMAZENAMENTO : configura
    CONDOMINIO ||--o{ CLIENTE_API : integra
    CONDOMINIO ||--o{ PROCESSAMENTO_IMAGEM : recebe
    UNIDADE ||--o{ MORADOR : abriga
    UNIDADE o|--o{ PROCESSAMENTO_IMAGEM : informa
    PROCESSAMENTO_IMAGEM o|--o| ENCOMENDA : origina
    UNIDADE ||--o{ ENCOMENDA : recebe
    MORADOR o|--o{ ENCOMENDA : destinatario
    PORTEIRO o|--o{ ENCOMENDA : registra
    LOCAL_ARMAZENAMENTO o|--o{ ENCOMENDA : armazenada
    ENCOMENDA ||--o{ EVENTO : possui
    PORTEIRO o|--o{ EVENTO : executa
    ENCOMENDA ||--o{ NOTIFICACAO : gera
```

## Entidades do mínimo

| Entidade | Finalidade no MVP |
|---|---|
| `CONDOMINIO` | Limita dados e credenciais ao condomínio correto. |
| `UNIDADE` | Identifica o destino da encomenda. |
| `MORADOR` | Identifica o destinatário e seu telefone. |
| `PORTEIRO` | Identifica quem registra ou confirma ações. |
| `LOCAL_ARMAZENAMENTO` | Define o local atual e o local padrão. |
| `PROCESSAMENTO_IMAGEM` | Guarda referência e resultado da leitura, inclusive fotos rejeitadas ou pendentes. |
| `ENCOMENDA` | Representa somente registros definitivamente validados. |
| `EVENTO` | Mantém o histórico de registro, leitura, confirmação, alteração de local e retirada. |
| `NOTIFICACAO` | Registra uma solicitação de envio e seu estado conhecido. |
| `CLIENTE_API` | Autentica PWA e aplicativos integradores por API Key. |

## Campos que são necessários

Somente os campos usados pelas regras do MVP foram mantidos:

- Identificadores e chaves estrangeiras;
- Nome e identificação administrativa;
- Unidade, destinatário e telefone necessários ao cadastro mínimo;
- Referência da imagem, dados lidos e confiança;
- Status da encomenda, processamento e notificação;
- Datas de recebimento, retirada e evento;
- Hash da API Key, sem armazenar a chave em texto puro.

Os nomes dos campos podem ser adaptados ao padrão do PostgreSQL, por exemplo
`id`, `created_at`, `received_at` e `status`. O campo `dados_lidos` pode ser
JSON ou dois campos separados para código e texto extraído. O JSON reduz
tabelas, mas deve ter um esquema versionado.

## Decisões importantes

- `PROCESSAMENTO_IMAGEM` não é dependente de `ENCOMENDA`: uma foto pode ser
  ilegível ou aguardando confirmação sem gerar um registro definitivo.
- Quando o processamento é válido, `ENCOMENDA.processamento_id` associa o
  registro à leitura que o originou.
- `ENCOMENDA.morador_id` pode ser nulo durante o MVP, mas a regra de negócio
  deve impedir que um registro definitivo seja concluído sem destinatário
  identificado, conforme os dados confirmados pelo condomínio.
- Alterações de local são registradas pelo tipo e pela descrição em `EVENTO`;
  não é necessário duplicar esse histórico em uma tabela própria.
- A imagem binária não precisa ficar no banco. `referencia_imagem` aponta para
  armazenamento privado.
- `NOTIFICACAO.status` guarda o resultado conhecido. Falhas do provedor não
  alteram o status da encomenda.
- A relação de morar em unidades é simplificada como `MORADOR.unidade_id`.
  Históricos de mudança de unidade ou um morador em várias unidades exigiriam
  uma tabela adicional.
- Webhooks, lembretes, expiração configurável e relatórios ficam fora deste
  modelo mínimo e podem ser adicionados em uma evolução posterior.
