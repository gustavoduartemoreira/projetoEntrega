# Diagrama de sequência — Registro de encomenda por foto

Para deixar o fluxo mais claro, este diagrama mostra apenas o caminho principal do recebimento: enviar a foto, interpretar os dados, validar o destinatário, registrar a encomenda e notificar o morador. Os canais de entrada e os detalhes de autenticação são representados de forma agrupada.

```mermaid
sequenceDiagram
    actor Porteiro
    participant Canal as Canal/API
    participant Leitor as Leitor
    participant Cadastro as Cadastro
    participant Banco as Persistência
    participant Provedor as Provedor de WhatsApp
    actor Morador

    Porteiro->>Canal: Envia foto da etiqueta
    Canal->>Canal: Valida origem e imagem
    Canal->>Leitor: Lê códigos e executa OCR
    Leitor-->>Canal: Retorna dados e confiança
    Canal->>Cadastro: Valida destinatário e unidade
    Cadastro-->>Canal: Retorna resultado da validação
    Canal->>Banco: Persiste registro e referência da imagem
    Banco-->>Canal: Confirma o registro
    Canal->>Provedor: Solicita envio da notificação
    Provedor->>Morador: Encaminha mensagem
    Provedor-->>Canal: Retorna resultado da tentativa
    Canal-->>Porteiro: Retorna resumo do registro e da tentativa
```

O diagrama representa o caminho principal. Uma origem não autorizada, uma imagem inválida
ou dados inconsistentes interrompem o registro e exigem correção. Uma falha de
notificação não desfaz a encomenda já registrada. O retorno do provedor indica
somente o resultado que ele disponibiliza; não implica necessariamente entrega
ou leitura da mensagem pelo morador.
O diagrama representa a persistência da referência à imagem; o mecanismo e o
prazo de retenção do arquivo permanecem pendentes de decisão.
