# RecebeAPI

API de recebimento inteligente de encomendas para condomínios.

> Projeto acadêmico de conclusão de curso em desenvolvimento.

## Visão geral

A RecebeAPI automatiza o registro de encomendas recebidas na portaria. A partir de uma foto da etiqueta, o serviço tenta primeiro ler QR Codes e códigos de barras e usa OCR para complementar os dados. Após validar destinatário e unidade, registra a encomenda e solicita uma notificação ao morador, prioritariamente pelo WhatsApp. A foto pode chegar por WhatsApp, pela PWA de referência ou por integração com um aplicativo condominial existente.

A solução foi pensada como um serviço de API, permitindo que empresas de software condominial aproveitem o fluxo sem precisar desenvolver um aplicativo completo ou manter sua própria infraestrutura de OCR e mensageria.

## Problema

O registro manual de encomendas exige digitação, consome tempo e pode gerar erros. A falta de informação sobre a chegada e o local de armazenamento também provoca dúvidas, reclamações e risco de extravio.

## Objetivos

- Reduzir o tempo de registro de uma encomenda.
- Identificar dados da etiqueta por QR Code, código de barras e OCR complementar.
- Notificar o morador prioritariamente pelo WhatsApp.
- Informar o local exato de armazenamento.
- Integrar-se a aplicativos condominiais existentes por API e publicar eventos por webhooks.
- Manter histórico e rastreabilidade do ciclo de vida da encomenda.

## Fluxo principal

```mermaid
flowchart LR
    A[Foto da etiqueta] --> B[Ler QR Code e código de barras]
    B --> C[Executar OCR complementar]
    C --> D{Dados suficientes, consistentes e confiáveis?}
    D -->|Não| E[Solicitar confirmação ou nova foto]
    E --> D
    D -->|Sim| F[Registrar encomenda e histórico]
    F --> G[Definir local de armazenamento]
    G --> H[Solicitar notificação ao morador]
    H --> I[Confirmar retirada]
```

## Escopo

### Incluído

- API REST para receber fotos e registrar encomendas.
- Leitura de QR Code e código de barras, com OCR complementar.
- PWA de referência para captura e envio de fotos.
- Cadastro de moradores e unidades para integração.
- Notificações via WhatsApp.
- Webhooks para eventos do domínio.
- Consulta de status e histórico via API.
- Autenticação por credencial provisionada nos canais PWA e API; remetente autorizado no WhatsApp.
- Documentação OpenAPI.

Relatórios, lembretes e expiração estão planejados para evolução após o MVP.

### Fora do escopo atual

- Aplicativo mobile para portaria.
- Interface web para usuários finais.
- Substituição de sistemas de gestão condominial.
- Controle de acesso, pagamentos ou gestão financeira.
- Integração nativa com um sistema condominial específico.

## Arquitetura

O domínio é organizado com Domain-Driven Design (DDD), separando responsabilidades em contextos delimitados:

- **Recebimento de encomendas:** contexto principal, responsável pelo ciclo de vida da encomenda.
- **Processamento de imagens:** extração e validação de dados por OCR.
- **Notificações:** entrega de mensagens por WhatsApp ou outros canais.
- **Cadastro de moradores:** identificação de destinatários e unidades.
- **Condomínio:** informações estruturais do condomínio e locais de armazenamento.
- **Relatórios:** consultas e indicadores operacionais.

A comunicação entre contextos ocorre por APIs e eventos de domínio, como `EncomendaRegistrada`, `EncomendaNotificada` e `EncomendaRetirada`.

## Regras de negócio principais

- Uma encomenda precisa ter um destinatário identificado.
- O local de armazenamento é obrigatório.
- Confiança OCR inferior a 40% ou divergência relevante entre fontes exige confirmação manual.
- Uma encomenda retirada não pode ser notificada novamente.
- Na evolução prevista, encomendas não retiradas recebem lembrete após 24 horas e expiram após 48 horas, conforme a configuração.
- O status da encomenda deve avançar sem retornar a uma etapa anterior.

## Ciclo de vida da encomenda

`REGISTRADA` -> `NOTIFICADA` -> `EM_ESPERA` -> `RETIRADA`

Também podem ocorrer os estados `EXPIRADA` e `EXTRAVIADA`, conforme as regras do domínio.

## Documentação do projeto

- [Roadmap e backlog de implementação](./roadmap-recebeapi.md)
- [Planejamento Lean Inception](./pesquisa/1_PLANEJAMENTO_LEAN_INCEPTION.txt)
- [Planejamento DDD](./pesquisa/2_PLANEJAMENTO_DDD.txt)
- [Planejamento do TCC](./pesquisa/3_PLANEJAMENTO_TCC.txt)
- [Referências](./pesquisa/links.md)

## Status

O projeto está na etapa de planejamento e modelagem do domínio. A implementação dos contextos, endpoints, processamento OCR e integrações será realizada nas próximas etapas do TCC.

## Possíveis evoluções

A arquitetura poderá futuramente suportar outros fluxos de automação condominial, como autoleitura de medidores de água, gás e energia. Essa possibilidade não faz parte do escopo atual da RecebeAPI.
