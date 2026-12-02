# RecebeAPI

API de recebimento inteligente de encomendas para condomínios.

> Projeto acadêmico de conclusão de curso em desenvolvimento.

## Visão geral

A RecebeAPI automatiza o registro de encomendas recebidas na portaria. A partir de uma foto da etiqueta, o serviço usa OCR para extrair os dados relevantes, associa a encomenda a uma unidade e dispara uma notificação para o morador pelo WhatsApp ou por um sistema condominial integrado.

A solução foi pensada como um serviço de API, permitindo que empresas de software condominial aproveitem o fluxo sem precisar desenvolver um aplicativo completo ou manter sua própria infraestrutura de OCR e mensageria.

## Problema

O registro manual de encomendas exige digitação, consome tempo e pode gerar erros. A falta de informação sobre a chegada e o local de armazenamento também provoca dúvidas, reclamações e risco de extravio.

## Objetivos

- Reduzir o tempo de registro de uma encomenda.
- Extrair dados de etiquetas por meio de OCR.
- Notificar o morador em tempo real.
- Informar o local exato de armazenamento.
- Integrar-se a aplicativos condominiais existentes por API e webhooks.
- Manter histórico e rastreabilidade do ciclo de vida da encomenda.

## Fluxo principal

```mermaid
flowchart LR
    A[Foto da etiqueta] --> B[Processamento OCR]
    B --> C{Confiança da leitura}
    C -->|Alta| D[Validar e registrar]
    C -->|Baixa| E[Solicitar confirmação manual]
    E --> D
    D --> F[Armazenar encomenda]
    F --> G[Notificar morador]
    G --> H[Confirmar retirada]
```

## Escopo

### Incluído

- API REST para gestão de encomendas.
- Processamento OCR de etiquetas.
- Cadastro de moradores e unidades para integração.
- Notificações via WhatsApp.
- Webhooks para eventos do domínio.
- Histórico e relatórios básicos via API.
- Autenticação por API Key.
- Documentação OpenAPI.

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
- Leituras OCR com confiança inferior a 40% exigem confirmação manual.
- Uma encomenda retirada não pode ser notificada novamente.
- Encomendas não retiradas após 48 horas podem gerar lembrete.
- O status da encomenda deve avançar sem retornar a uma etapa anterior.

## Ciclo de vida da encomenda

`REGISTRADA` -> `NOTIFICADA` -> `EM_ESPERA` -> `RETIRADA`

Também podem ocorrer os estados `EXPIRADA` e `EXTRAVIADA`, conforme as regras do domínio.

## Documentação do projeto

- [Planejamento Lean Inception](./pesquisa/1_PLANEJAMENTO_LEAN_INCEPTION.txt)
- [Planejamento DDD](./pesquisa/2_PLANEJAMENTO_DDD.txt)
- [Planejamento do TCC](./pesquisa/3_PLANEJAMENTO_TCC.txt)
- [Referências](./pesquisa/links.md)

## Status

O projeto está na etapa de planejamento e modelagem do domínio. A implementação dos contextos, endpoints, processamento OCR e integrações será realizada nas próximas etapas do TCC.

## Possíveis evoluções

A arquitetura poderá futuramente suportar outros fluxos de automação condominial, como autoleitura de medidores de água, gás e energia. Essa possibilidade não faz parte do escopo atual da RecebeAPI.
