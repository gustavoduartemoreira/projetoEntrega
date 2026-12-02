# Diagrama UML de componentes — Arquitetura lógica

O diagrama representa a separação proposta entre canais, aplicação, domínio e adaptadores externos. Ele é conceitual e não pressupõe que os componentes já estejam implementados como serviços independentes.

```mermaid
flowchart LR
    subgraph canais["Canais e sistemas externos"]
        whatsapp[Provedor WhatsApp]
        pwa[PWA de referência]
        app[Aplicativo condominial]
        morador[Morador]
    end

    subgraph backend["RecebeAPI"]
        api[Adaptadores de entrada<br/>REST e webhook]
        appsvc[Casos de uso<br/>Registrar, consultar, retirar]
        dominio[Domínio<br/>Encomenda e regras]
        leitor[Porta de leitura de códigos]
        ocrPort[Porta OCR]
        notPort[Porta de notificação]
        repoPort[Portas de repositório]
        eventPort[Publicador de eventos]
        codeAdapter[Adaptador QR/barcode]
        ocrAdapter[Adaptador OCR]
        notifyAdapter[Adaptador WhatsApp]
        webhookAdapter[Adaptador de webhooks de saída]
        persistence[Adaptador de persistência]
        storage[Adaptador de armazenamento de imagens]
    end

    db[(Banco de dados)]
    imageStore[(Armazenamento de imagens)]
    subscriber[Sistema integrador]

    whatsapp -->|Webhook com foto e remetente| api
    pwa -->|HTTPS: foto e dados confirmados| api
    app -->|HTTPS: foto + API Key| api
    api --> appsvc
    appsvc --> dominio
    appsvc --> leitor
    appsvc --> ocrPort
    appsvc --> repoPort
    appsvc --> notPort
    appsvc --> eventPort
    leitor --> codeAdapter
    ocrPort --> ocrAdapter
    repoPort --> persistence
    persistence --> db
    storage --> imageStore
    appsvc --> storage
    notPort --> notifyAdapter
    notifyAdapter -->|Notificação de chegada| whatsapp
    whatsapp -->|Mensagem| morador
    eventPort --> webhookAdapter
    webhookAdapter -->|Eventos de domínio| subscriber
    subscriber -->|Consultas autorizadas| api
```
