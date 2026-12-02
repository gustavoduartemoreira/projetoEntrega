# Diagrama Entidade-Relacionamento — RecebeAPI

O DER abaixo é um **modelo lógico inicial** derivado dos requisitos e do plano de domínio. Ele não deve ser interpretado como esquema de banco já implementado. Chaves, cardinalidades, campos obrigatórios, retenção e políticas de acesso precisam ser confirmados durante o projeto do banco.

```mermaid
erDiagram
    CONDOMINIO {
        uuid id PK
        string nome
        string configuracao
        datetime criado_em
    }

    UNIDADE {
        uuid id PK
        uuid condominio_id FK
        string bloco
        string identificacao
        boolean ativa
    }

    MORADOR {
        uuid id PK
        string nome
        string telefone
        string email
        string status
    }

    MORADOR_UNIDADE {
        uuid morador_id PK, FK
        uuid unidade_id PK, FK
        datetime vinculado_em
        datetime encerrado_em
    }

    PORTEIRO {
        uuid id PK
        uuid condominio_id FK
        string nome
        string telefone
        boolean ativo
    }

    LOCAL_ARMAZENAMENTO {
        uuid id PK
        uuid condominio_id FK
        string area
        string identificador
        boolean padrao
        boolean ativo
    }

    ENCOMENDA {
        uuid id PK
        uuid unidade_id FK
        uuid morador_id FK
        uuid porteiro_id FK
        uuid local_atual_id FK
        string remetente
        string codigo_rastreamento
        string transportadora
        string status
        datetime recebida_em
        datetime retirada_em
        datetime criada_em
    }

    PROCESSAMENTO_IMAGEM {
        uuid id PK
        uuid encomenda_id FK
        string referencia_imagem
        string resultado_codigo
        string texto_extraido
        decimal confianca
        string status
        datetime processado_em
    }

    NOTIFICACAO {
        uuid id PK
        uuid encomenda_id FK
        uuid morador_id FK
        string canal
        string status
        datetime criada_em
        datetime entregue_em
    }

    TENTATIVA_NOTIFICACAO {
        uuid id PK
        uuid notificacao_id FK
        int numero_tentativa
        string resultado
        string identificador_provedor
        datetime tentada_em
    }

    EVENTO_ENCOMENDA {
        uuid id PK
        uuid encomenda_id FK
        string tipo
        string detalhes
        datetime ocorrido_em
    }

    CLIENTE_API {
        uuid id PK
        uuid condominio_id FK
        string nome
        string chave_hash
        boolean ativo
        datetime criada_em
    }

    ASSINATURA_WEBHOOK {
        uuid id PK
        uuid cliente_api_id FK
        string endpoint
        string eventos
        boolean ativo
    }

    ENTREGA_WEBHOOK {
        uuid id PK
        uuid assinatura_id FK
        uuid evento_id FK
        string status
        int tentativas
        datetime ultima_tentativa_em
    }

    CONDOMINIO ||--|{ UNIDADE : possui
    CONDOMINIO ||--o{ PORTEIRO : autoriza
    CONDOMINIO ||--o{ LOCAL_ARMAZENAMENTO : configura
    CONDOMINIO ||--o{ CLIENTE_API : integra
    MORADOR ||--o{ MORADOR_UNIDADE : vincula
    UNIDADE ||--o{ MORADOR_UNIDADE : associa
    UNIDADE ||--o{ ENCOMENDA : recebe
    MORADOR ||--o{ ENCOMENDA : destinatario
    PORTEIRO o|--o{ ENCOMENDA : registra
    LOCAL_ARMAZENAMENTO o|--o{ ENCOMENDA : local_atual
    ENCOMENDA ||--|{ PROCESSAMENTO_IMAGEM : processada_em
    ENCOMENDA ||--o{ NOTIFICACAO : gera
    MORADOR ||--o{ NOTIFICACAO : recebe
    NOTIFICACAO ||--o{ TENTATIVA_NOTIFICACAO : possui
    ENCOMENDA ||--|{ EVENTO_ENCOMENDA : registra
    CLIENTE_API ||--o{ ASSINATURA_WEBHOOK : configura
    ASSINATURA_WEBHOOK ||--o{ ENTREGA_WEBHOOK : recebe
    EVENTO_ENCOMENDA ||--o{ ENTREGA_WEBHOOK : publica
```

## Decisões e pontos de validação

- `MORADOR_UNIDADE` permite representar vínculos de moradores com unidades ao longo do tempo. Se o domínio limitar cada morador a uma única unidade, o relacionamento pode ser simplificado.
- `ENCOMENDA.morador_id` guarda o destinatário validado no momento do registro, enquanto `unidade_id` preserva a unidade associada. As regras para encomendas sem destinatário identificado devem ser resolvidas antes de permitir persistência definitiva.
- `PROCESSAMENTO_IMAGEM` armazena referência à imagem, resultados de código/OCR e confiança; o conteúdo binário pode ficar em armazenamento de objetos, não necessariamente no banco relacional.
- `EVENTO_ENCOMENDA` dá suporte à consulta do histórico. A estrutura de `detalhes` precisa ser definida (por exemplo, JSON com esquema versionado) antes de implementação.
- `CLIENTE_API.chave_hash` representa o armazenamento de uma credencial protegida; a chave em texto puro não deve ser persistida.
- `ASSINATURA_WEBHOOK` e `ENTREGA_WEBHOOK` atendem à integração de saída prevista para evolução. A entrega deve poder ser repetida sem duplicar efeitos no consumidor.
- Os atributos de dados pessoais devem ser limitados ao necessário e sujeitos às políticas de acesso e retenção definidas para o sistema.
