# Diagrama UML de casos de uso — RecebeAPI

Este diagrama apresenta os principais atores e funcionalidades da RecebeAPI. Os canais A, B1 e B2 são formas diferentes de iniciar o mesmo caso de uso de registro. O sistema é representado como backend; não pressupõe uma interface nativa de gestão condominial.

```mermaid
flowchart LR
    porteiro([Porteiro])
    morador([Morador])
    integrador([Aplicativo condominial / cliente integrador])
    gestor([Síndico / gestor autorizado])
    provedor([Provedor de WhatsApp])
    agendador([Agendador])

    subgraph api["RecebeAPI"]
        registrar([Registrar encomenda por foto])
        confirmar([Confirmar ou corrigir leitura])
        local([Definir ou alterar local])
        notificar([Notificar morador])
        consultar([Consultar status])
        historico([Consultar histórico])
        retirada([Confirmar retirada])
        webhook([Publicar evento por webhook])
        relatorio([Gerar relatório])
        lembrete([Lembrar ou expirar pendência])
        cadastro([Manter cadastro mínimo])
        processar([Ler códigos e executar OCR])
    end

    porteiro --- registrar
    porteiro --- confirmar
    porteiro --- local
    porteiro --- retirada
    morador --- notificar
    morador --- consultar
    morador --- retirada
    integrador --- registrar
    integrador --- consultar
    integrador --- historico
    integrador --- webhook
    integrador --- cadastro
    gestor --- consultar
    gestor --- historico
    gestor --- relatorio
    provedor --- registrar
    provedor --- notificar
    agendador --- lembrete

    registrar -. "<<include>>" .-> processar
    registrar -. "<<extend>>: quando houver baixa confiança" .-> confirmar
    registrar -. "<<include>>" .-> local
    registrar -. "<<include>>" .-> notificar
    retirada -. "<<include>>" .-> historico
    lembrete -. "<<include>>" .-> historico
```

**Observação:** o diagrama representa funcionalidades previstas nos requisitos. Webhooks, relatórios, lembretes e expiração estão planejados para evolução e podem não fazer parte do MVP.
