# Diagrama UML de classes — Modelo conceitual

Modelo conceitual do domínio RecebeAPI. Ele descreve entidades e associações relevantes, não classes de infraestrutura nem o esquema físico do banco.

```mermaid
classDiagram
    class Condominio {
        +UUID id
        +string nome
        +configuracao
    }

    class Unidade {
        +UUID id
        +string identificacao
        +string bloco
    }

    class Morador {
        +UUID id
        +string nome
        +string telefone
        +StatusMorador status
    }

    class Porteiro {
        +UUID id
        +string nome
        +string telefone
        +boolean ativo
    }

    class Encomenda {
        +UUID id
        +string remetente
        +string codigoRastreamento
        +StatusEncomenda status
        +datetime recebidaEm
        +datetime retiradaEm
        +registrar()
        +confirmarRetirada()
        +atualizarLocal()
        +expirar()
    }

    class LocalArmazenamento {
        +UUID id
        +string area
        +string identificador
        +boolean ativo
    }

    class ProcessamentoImagem {
        +UUID id
        +string referenciaImagem
        +string codigoDecodificado
        +string textoExtraido
        +decimal confianca
        +StatusProcessamento status
        +datetime processadoEm
    }

    class Notificacao {
        +UUID id
        +Canal canal
        +StatusNotificacao status
        +datetime criadaEm
        +datetime entregueEm
    }

    class EventoEncomenda {
        +UUID id
        +string tipo
        +datetime ocorridoEm
        +string detalhes
    }

    Condominio "1" --> "1..*" Unidade : organiza
    Condominio "1" --> "0..*" Porteiro : autoriza
    Condominio "1" --> "0..*" LocalArmazenamento : configura
    Unidade "0..*" -- "0..*" Morador : vínculo de residência
    Unidade "1" --> "0..*" Encomenda : destinatária
    Morador "1" --> "0..*" Encomenda : destinatário validado
    Porteiro "0..1" --> "0..*" Encomenda : registra
    LocalArmazenamento "1" --> "0..*" Encomenda : localização atual
    Encomenda "1" *-- "1..*" ProcessamentoImagem : leituras
    Encomenda "1" *-- "0..*" Notificacao : comunicações
    Encomenda "1" *-- "1..*" EventoEncomenda : histórico
    Morador "1" --> "0..*" Notificacao : recebe
```

**Observação:** atributos, cardinalidades e vínculo de moradores com unidades devem ser confirmados com as regras finais de cadastro. `ProcessamentoImagem` representa os resultados de leitura associados ao pacote; a imagem pode ser guardada em armazenamento externo, mantendo-se aqui sua referência.
