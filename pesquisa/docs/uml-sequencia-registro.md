# Diagrama de sequência — Registro de encomenda por foto

Para deixar o fluxo mais claro, este diagrama mostra apenas o caminho principal do recebimento: enviar a foto, interpretar os dados, validar o destinatário, registrar a encomenda e notificar o morador. Os canais de entrada e os detalhes de autenticação são representados de forma agrupada.

```mermaid
sequenceDiagram
    actor Porteiro
    participant Canal as Canal/API
    participant Leitor as Leitor
    participant Cadastro as Cadastro
    participant Banco as Persistência
    actor Morador

    Porteiro->>Canal: Envia foto da etiqueta
    Canal->>Canal: Valida origem e imagem
    Canal->>Leitor: Lê códigos e executa OCR
    Leitor-->>Canal: Retorna dados e confiança
    Canal->>Cadastro: Valida destinatário e unidade
    Cadastro-->>Canal: Retorna resultado da validação
    Canal->>Banco: Armazena imagem e registra encomenda
    Banco-->>Canal: Confirma o registro
    Canal->>Morador: Solicita notificação da chegada
    Morador-->>Canal: Retorna resultado da notificação
    Canal-->>Porteiro: Retorna resumo do atendimento
```

O diagrama representa o caminho principal. Uma origem não autorizada, uma imagem inválida
ou dados inconsistentes interrompem o registro e exigem correção. Uma falha de
notificação não desfaz a encomenda já registrada.
