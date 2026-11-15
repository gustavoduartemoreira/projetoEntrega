# Diagrama de sequência — Registro de encomenda por foto

Para deixar o fluxo mais claro, este diagrama mostra apenas o caminho do porteiro: enviar a foto, validar a leitura, registrar e notificar. Os canais WhatsApp, PWA e aplicativo integrado são agrupados como “Canal de entrada”; a autenticação específica de cada canal foi omitida para focar no processamento principal.

```mermaid
sequenceDiagram
    actor Porteiro
    participant Canal as Canal de entrada
    participant API as RecebeAPI
    participant Leitor as Leitor de códigos e OCR
    participant Cadastro as Cadastro de moradores/unidades
    participant Banco as Persistência
    participant WhatsApp as Provedor WhatsApp
    actor Morador

    Porteiro->>Canal: Envia foto da etiqueta
    Canal->>API: Encaminha foto e unidade opcional
    API->>Leitor: Ler códigos e extrair texto
    Leitor-->>API: Dados lidos e confiança
    API->>Cadastro: Validar destinatário e unidade
    Cadastro-->>API: Resultado da validação

    opt Leitura incerta ou divergente
        API-->>Canal: Solicita confirmação ou correção
        Canal-->>Porteiro: Apresenta os dados para conferência
        Porteiro->>Canal: Confirma ou corrige os dados
        Canal->>API: Envia os dados confirmados
        API->>Cadastro: Valida os dados corrigidos
        Cadastro-->>API: Resultado da validação
    end

    alt Dados válidos e confirmados
        API->>Banco: Registra encomenda e histórico
        Banco-->>API: Confirma registro
        API->>WhatsApp: Solicita notificação com local
        WhatsApp-->>API: Resultado do envio
        WhatsApp->>Morador: Notifica chegada da encomenda
        API-->>Canal: Retorna resumo do registro
    else Dados inválidos ou imagem ilegível
        API-->>Canal: Informa que não houve registro e solicita correção ou nova foto
    end
```

O recebimento da notificação pelo morador depende do resultado informado pelo provedor. Uma falha de envio não desfaz o registro da encomenda.
