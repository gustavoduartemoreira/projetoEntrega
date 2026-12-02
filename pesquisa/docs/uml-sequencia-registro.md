# Diagrama UML de sequência — Registro por foto

O diagrama mostra as variantes de entrada e a sequência comum de validação. A PWA pode pré-ler códigos localmente, mas os dados enviados são novamente validados pelo backend. Se for necessária confirmação, o canal de origem mantém a interação pendente.

```mermaid
sequenceDiagram
    actor Porteiro
    participant Canal as WhatsApp / PWA / App do condomínio
    participant API as RecebeAPI
    participant Codigo as Leitor de QR/barcode
    participant OCR as Serviço OCR
    participant Cadastro as Cadastro de moradores/unidades
    participant Repo as Repositório de encomendas
    participant Notif as Adaptador de notificação
    participant Morador

    alt Canal A — WhatsApp
        Porteiro->>Canal: Envia foto
        Canal->>API: Webhook com foto e remetente
        API->>API: Validar origem do webhook e porteiro cadastrado
    else Canal B1 — PWA
        Porteiro->>Canal: Captura foto e confirma pré-leitura
        Canal->>API: Envia foto e dados opcionais
    else Canal B2 — Aplicativo existente
        Canal->>API: POST foto + API Key (+ unidade opcional)
        API->>API: Autenticar e autorizar cliente
    end

    API->>Codigo: Decodificar QR Code e códigos de barras
    Codigo-->>API: Conteúdo decodificado ou ausência de leitura
    API->>OCR: Extrair texto da etiqueta
    OCR-->>API: Campos extraídos e indicadores de confiança
    API->>Cadastro: Validar unidade e destinatário
    Cadastro-->>API: Correspondências e consistência

    alt Dados completos, consistentes e confiáveis
        API->>Repo: Persistir encomenda, imagem referenciada e eventos
        Repo-->>API: Identificador e registro criado
        API->>Notif: Solicitar notificação de chegada
        Notif->>Morador: Enviar mensagem com local de retirada
        Morador-->>Notif: Resultado de entrega (quando fornecido)
        Notif-->>API: Estado da tentativa
        API->>Repo: Registrar resultado da notificação
        API-->>Canal: Retornar resumo do registro
    else Baixa confiança, divergência ou dados incompletos
        API-->>Canal: Solicitar confirmação/correção; não finalizar registro
        Canal-->>Porteiro: Apresentar dados pendentes
        Porteiro->>Canal: Confirma ou corrige os dados
        Canal->>API: Enviar confirmação associada à solicitação pendente
        API->>Cadastro: Validar dados corrigidos
        Cadastro-->>API: Resultado da validação
        alt Confirmação válida
            API->>Repo: Persistir encomenda e histórico de confirmação
            Repo-->>API: Identificador e registro criado
            API->>Notif: Solicitar notificação de chegada
            Notif->>Morador: Enviar mensagem com local de retirada
            Notif-->>API: Estado da tentativa
            API->>Repo: Registrar resultado da notificação
            API-->>Canal: Retornar resumo do registro
        else Dados ainda inválidos
            API-->>Canal: Informar que o registro não foi concluído
        end
    end
```
