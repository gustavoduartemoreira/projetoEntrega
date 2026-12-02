# Lean Inception — RecebeAPI (versão revisada)

## API de Recebimento Inteligente de Encomendas para Condomínios

> Versão revisada de [1_lean_inception.md](./1_lean_inception.md), mantida em arquivo separado para comparação. A versão original não foi alterada.
>
> A revisão alinha o documento ao escopo do TCC: desenvolvimento individual, stack Python, leitura de QR Code, código de barras e OCR, e dois canais de entrada da foto com o mínimo de esforço para o porteiro (WhatsApp direto ou aplicativo condominial integrado).

## Sumário

1. [O que mudou em relação à versão original](#o-que-mudou-em-relação-à-versão-original)
2. [Dia 1 – Alinhamento e definição](#dia-1--alinhamento-e-definição)
3. [Dia 2 – Personas e jornadas](#dia-2--personas-e-jornadas)
4. [Dia 3 – Funcionalidades e priorização](#dia-3--funcionalidades-e-priorização)
5. [Dia 4 – MVP e sequenciador](#dia-4--mvp-e-sequenciador)
6. [Dia 5 – Validação e métricas](#dia-5--validação-e-métricas)
7. [Canvas final](#canvas-final)
8. [Premissas, riscos e decisões em aberto](#premissas-riscos-e-decisões-em-aberto)

---

# O que mudou em relação à versão original

| Tema | Versão original | Versão revisada | Motivo |
|---|---|---|---|
| Stack | Node.js ou Python; Express ou FastAPI; PostgreSQL ou MongoDB | Python, FastAPI e PostgreSQL | Alinhar ao capítulo de suporte tecnológico. |
| Equipe | Backend, DevOps, redator técnico e gerente de produto | Um desenvolvedor, com orientação acadêmica | O TCC é individual. |
| Prazo | MVP em 6 semanas, com produção e 3 clientes-piloto | MVP demonstrável em ambiente controlado, validado com imagens de teste | Clientes reais e produção não cabem no escopo acadêmico. |
| Leitura da etiqueta | Somente OCR | QR Code e código de barras antes do OCR, com OCR complementar | Conforme os requisitos RF-02 a RF-04. |
| Tipo de API | REST/GraphQL | REST | O escopo define API REST. |
| Cadastro de moradores | "Não faz cadastro" e também "cadastro via API opcional" | Cadastro mínimo de moradores e unidades via API, para integração | Contradição interna; o escopo do projeto inclui o cadastro. |
| Canais de entrada | Fluxo principal pelo aplicativo; WhatsApp como fluxo alternativo pouco detalhado | Dois canais equivalentes, ambos com o mínimo de obstáculos: (A) o porteiro envia a foto por WhatsApp; (B) um aplicativo condominial existente envia a foto à API com implementação mínima | Reflete a ideia central: reduzir a barreira de entrada para o registro. |
| WhatsApp | Canal de notificação e fluxo alternativo | Integração externa usada para receber a foto do porteiro e notificar o morador, atrás de um adaptador | Mantém as regras de negócio independentes do provedor. |
| Provedores | Google Vision, Twilio e Z-API como escolhas do MVP | Tesseract como padrão; provedores atrás de interfaces | Reduz custo e dependência de credenciais. |
| Negócio | Precificação, MRR, LTV, CAC e churn | Movido para "evoluções futuras" | Não é objeto de avaliação do TCC. |
| Métricas | Metas de uptime, NPS e clientes sem como medir | Metas mensuráveis com um conjunto de imagens de teste | Torna a validação verificável. |
| Eventos de webhook | Sem o evento de local alterado | Eventos alinhados ao modelo de domínio | Consistência com o plano DDD. |

---

# Dia 1 – Alinhamento e definição

## Atividade 1: Visão do produto

> Para **condomínios e empresas de software de gestão condominial**, o **RecebeAPI** é um **serviço de API REST** que **lê a etiqueta de uma encomenda a partir de uma foto, registra a encomenda e notifica o morador**. A foto pode chegar de duas formas, ambas com o mínimo de esforço: o porteiro a envia por WhatsApp, sem instalar nada, ou um aplicativo condominial existente a envia à API com uma integração simples.
>
> Diferente do registro manual em planilhas ou de aplicativos que exigem digitação, o produto extrai os dados da etiqueta automaticamente e pede confirmação humana apenas quando a leitura é pouco confiável.

| Item | Definição |
|---|---|
| **Para** | Porteiros e condomínios; empresas de software condominial que desejam oferecer o recurso |
| **Que** | Precisam agilizar o recebimento e o registro de encomendas com o mínimo de obstáculos |
| **O produto** | RecebeAPI |
| **É um** | Serviço de API REST |
| **Que** | Recebe a foto por WhatsApp ou por integração, lê QR Code, código de barras e texto da etiqueta, registra a encomenda e notifica o morador |
| **Diferente de** | Digitação manual, planilhas e aplicativos que exigem instalação ou treinamento |
| **Nosso produto** | O porteiro só envia uma foto; a integração com aplicativos existentes exige poucas linhas de código |

## Atividade 2: O produto é/não é e faz/não faz

| O produto é | O produto não é |
|---|---|
| API REST de backend | Aplicativo mobile ou interface web para usuário final |
| Serviço de leitura de etiquetas (QR Code, código de barras e OCR) | Sistema de gestão condominial ou ERP |
| Emissor de webhooks de eventos do domínio | Serviço próprio de mensageria |
| Integrador com WhatsApp, para receber fotos e enviar notificações | Sistema de controle de acesso ou segurança |

| O produto faz | O produto não faz |
|---|---|
| Recebe a foto da etiqueta por WhatsApp ou por chamada de API | Fornece interface de portaria ou de relatórios |
| Identifica o porteiro e o condomínio pelo número de WhatsApp ou pela API Key | |
| Armazena a foto da etiqueta | |
| Lê códigos e extrai dados por OCR, com nível de confiança | Controla finanças ou pagamentos |
| Exige confirmação manual quando a confiança é baixa | Substitui o porteiro |
| Registra a encomenda e o local de armazenamento | Envia e-mails ou SMS no escopo atual |
| Notifica o morador e emite webhooks | Integra nativamente com um sistema condominial específico |
| Mantém histórico e relatórios básicos via API | |
| Autentica por API Key | |
| Mantém cadastro mínimo de moradores e unidades para integração | |

---

# Dia 2 – Personas e jornadas

## Atividade 3: Personas

As personas são hipóteses de trabalho, usadas para orientar requisitos. Não foram validadas em entrevistas; isso é um limite do trabalho.

### Persona 1 — Desenvolvedor de aplicativo condominial (cliente direto)

| Característica | Descrição |
|---|---|
| **Perfil** | Equipe pequena de uma empresa de software condominial |
| **Dores** | Desenvolver OCR próprio é caro; integrar com o WhatsApp é burocrático; há pouco prazo para novos módulos |
| **Necessidades** | Enviar fotos à API com o mínimo de implementação (um único endpoint e uma API Key), documentação clara (OpenAPI), webhooks e ambiente de testes |
| **Critérios de decisão** | Tempo de integração baixo e documentação em português |

### Persona 2 — Porteiro (usuário indireto)

| Característica | Descrição |
|---|---|
| **Perfil** | Recebe dezenas de encomendas por dia, com picos de movimento; usa celular com habilidade tecnológica média |
| **Dores** | Digitar etiquetas, erros de digitação e moradores perguntando se a encomenda chegou |
| **Necessidades** | Enviar uma foto pelo WhatsApp, que já usa, ou pelo aplicativo que já conhece, sem instalar nada e sem digitar; receber uma resposta curta com o resultado ou o pedido de confirmação |

### Persona 3 — Morador (usuário final)

| Característica | Descrição |
|---|---|
| **Perfil** | Usa WhatsApp e não quer instalar outro aplicativo |
| **Dores** | Não saber se a encomenda chegou nem onde está guardada; risco de extravio |
| **Necessidades** | Ser avisado pelo canal que já usa, com unidade e local de retirada |

### Persona 4 — Síndico (decisor)

| Característica | Descrição |
|---|---|
| **Perfil** | Responsável por reclamações e pela comunicação com moradores |
| **Dores** | Extravios, processos manuais e dificuldade de auditar |
| **Necessidades** | Histórico auditável e relatório de encomendas recebidas, retiradas e pendentes |

## Atividade 4: Jornadas

### Jornada 1 — Integração do cliente desenvolvedor

| Etapa | Descrição |
|---|---|
| **Descoberta** | Encontra a API e consulta a documentação OpenAPI |
| **Teste** | Obtém uma API Key de teste e envia fotos de exemplo |
| **Integração** | Registra a URL de webhook e integra o envio de fotos ao aplicativo |
| **Operação** | Acompanha eventos, falhas de leitura e histórico |

### Jornada 2 — Fluxo da encomenda

Há dois canais de entrada. Ambos chegam ao mesmo caso de uso de registro, de modo que as regras de negócio não dependem do canal.

#### Canal A — Porteiro envia a foto por WhatsApp

Pré-requisito: o condomínio cadastra o número de WhatsApp do porteiro e o local de armazenamento padrão. Depois disso, o porteiro só envia a foto.

```mermaid
sequenceDiagram
    participant P as Porteiro
    participant W as WhatsApp (integração)
    participant API as RecebeAPI
    participant M as Morador

    P->>W: Envia a foto da etiqueta
    W->>API: Webhook de mensagem recebida
    API->>API: Autoriza o número, lê códigos e executa OCR
    alt Confiança baixa ou dados inconsistentes
        API->>W: Pede confirmação (ex.: "Unidade 302? Responda SIM ou informe a unidade")
        W->>P: Mensagem de confirmação
        P->>W: Responde com a confirmação
        W->>API: Webhook com a resposta
    end
    API->>API: Identifica a unidade e registra a encomenda
    API->>W: Resposta ao porteiro e aviso ao morador
    W->>P: "Registrada: unidade 302"
    W->>M: Aviso de encomenda e local de retirada
```

#### Canal B — Aplicativo condominial existente envia a foto

Pré-requisito: o aplicativo possui uma API Key. A integração mínima é uma única chamada HTTP com a foto.

```mermaid
sequenceDiagram
    participant P as Porteiro
    participant A as Aplicativo do condomínio
    participant API as RecebeAPI
    participant W as WhatsApp (integração)
    participant M as Morador

    P->>A: Tira foto da etiqueta
    A->>API: POST /v1/encomendas (foto)
    API->>API: Lê QR Code/código de barras e executa OCR
    alt Confiança baixa ou dados inconsistentes
        API-->>A: Resposta com requer_confirmacao e dados lidos
        A->>API: POST /v1/encomendas/{id}/confirmar-leitura
    end
    API-->>A: Webhook encomenda.registrada
    API->>W: Solicita notificação
    W->>M: Aviso de encomenda e local de retirada
```

#### Princípios para reduzir obstáculos

- O porteiro não precisa instalar aplicativo, criar conta nem digitar dados.
- A confirmação, quando necessária, é uma resposta curta no próprio canal.
- A integração do aplicativo existente exige apenas uma API Key e uma chamada HTTP; os webhooks são opcionais.
- Um parâmetro opcional, como a unidade, pode ser enviado junto à foto para dispensar a leitura quando o porteiro já souber o destinatário.

### Jornada 3 — Endpoints e eventos

| Endpoint | Função |
|---|---|
| `POST /v1/canais/whatsapp/webhook` | Recebe mensagens e fotos do WhatsApp (Canal A) |
| `POST /v1/encomendas` | Recebe a foto de um aplicativo integrado (Canal B), lê códigos e OCR e registra a encomenda |
| `POST /v1/encomendas/{id}/confirmar-leitura` | Confirma ou corrige dados de leituras de baixa confiança |
| `POST /v1/encomendas/{id}/confirmar-retirada` | Registra a retirada |
| `GET /v1/encomendas` | Lista com filtros por unidade, morador, data, status e tracking |
| `GET /v1/encomendas/{id}` | Consulta a encomenda e seu histórico |
| `POST /v1/webhooks` | Registra a URL e os eventos desejados |

**Eventos de webhook:** `encomenda.registrada`, `encomenda.notificada`, `encomenda.retirada`, `encomenda.expirada`, `encomenda.local_alterado` e `ocr.falhou`.

**Autenticação:** API Key por cliente, enviada no cabeçalho `X-API-Key`, para o Canal B. No Canal A, a autorização é feita pelo número de WhatsApp do porteiro previamente cadastrado, além da verificação da origem do webhook.

---

# Dia 3 – Funcionalidades e priorização

## Atividade 5: Brainstorm por área

| Área | Funcionalidades |
|---|---|
| **Leitura da etiqueta** | Foto em JPEG e PNG; leitura de QR Code e código de barras; OCR de destinatário, remetente, unidade e tracking; nível de confiança; confirmação manual |
| **Identificação do morador** | Busca por unidade; busca por nome; cadastro mínimo de moradores e unidades; correspondência aproximada de nomes |
| **Registro** | Local de armazenamento com histórico; ciclo de vida da encomenda; impedimento de registros incompletos |
| **Notificação** | WhatsApp; modelo de mensagem; lembrete após 48 horas; expiração |
| **Canais de entrada** | Recebimento da foto por WhatsApp; recebimento por API de aplicativo existente; confirmação por resposta curta; cadastro do número do porteiro |
| **Integração** | Webhooks com novas tentativas; documentação OpenAPI; ambiente de teste |
| **Relatórios** | Encomendas recebidas, retiradas e pendentes por período |
| **Segurança** | API Key; HTTPS; cuidados com dados pessoais (LGPD); logs de acesso |
| **Evoluções** | Processamento assíncrono por fila; SDKs; painel do cliente; notificação em lote; SMS |

## Atividade 6: Classificação

| Essencial — MVP | Importante — V2 | Desejável — V3+ |
|---|---|---|
| Receber e armazenar a foto | Correspondência aproximada de nomes | Painel do cliente |
| Leitura de QR Code e código de barras | Lembrete e expiração em 48 horas | Notificação em lote |
| OCR com confiança e confirmação manual | Relatórios via API | SMS |
| Busca por unidade e cadastro mínimo | Processamento assíncrono | SDKs |
| Registro com local de armazenamento | Limite de requisições | Exportação em CSV |
| Entrada da foto por WhatsApp (Canal A) | Ambiente de teste (sandbox) | Auditoria avançada |
| Notificação do morador via WhatsApp | Modelo de mensagem personalizável | Integração nativa com sistemas específicos |
| Entrada da foto por API (Canal B) e webhooks básicos | | |
| Confirmação de retirada | | |
| API Key e logs de requisições | | |

---

# Dia 4 – MVP e sequenciador

## Atividade 7: Sequenciador

| Prioridade | Funcionalidades |
|---|---|
| **1. Fazer primeiro** | Foto, leitura de códigos, OCR, busca por unidade, registro, API Key, logs |
| **2. Fazer em seguida** | Entrada por API (Canal B), confirmação manual, webhooks, confirmação de retirada, consultas |
| **2b. Em seguida, com adaptador simulado** | Entrada e notificação por WhatsApp (Canal A) |
| **3. Fazer depois** | Lembrete e expiração, relatórios, correspondência aproximada |
| **4. Não fazer agora** | Painel, SMS, SDKs, filas, notificação em lote |

## Atividade 8: Definição do MVP

| Item | Definição |
|---|---|
| **Nome** | RecebeAPI MVP |
| **Objetivo** | Demonstrar o fluxo completo: foto → leitura → validação → registro → notificação → retirada |
| **Ambiente** | Execução local com Docker Compose; sem produção nem clientes reais |
| **Stack** | Python, FastAPI, PostgreSQL, OpenCV e Tesseract |
| **Prazo** | Conforme o cronograma do TCC2 |

### Escopo do MVP

- Dois canais de entrada: o Canal B (API com API Key) e o Canal A (webhook do WhatsApp), ambos usando o mesmo caso de uso de registro.
- Endpoints de registro, consulta, confirmação de leitura, confirmação de retirada e webhooks.
- Leitura de código antes do OCR; dados do código têm prioridade quando consistentes.
- Confirmação manual quando a confiança for inferior a 40%, ou quando houver divergência entre código e OCR, solicitada no próprio canal de origem.
- Cadastro mínimo de porteiros autorizados (número de WhatsApp), moradores e unidades.
- Adaptador de WhatsApp para receber fotos e enviar mensagens, com implementação simulada nos testes automatizados; a validação com um provedor real depende de credenciais.
- Histórico de eventos e logs de requisições.
- Documentação OpenAPI.

### Fora do MVP

Painel do cliente, SDKs, filas, SMS, notificação em lote, precificação, multi-tenancy e integração nativa com sistemas condominiais.

### Critérios de sucesso do MVP

Medidos com um conjunto de imagens de etiquetas reais ou simuladas, definido antes dos testes:

- Taxa de campos corretos no OCR, registrada por campo.
- Percentual de leituras que exigem confirmação manual.
- Tempo entre o envio da foto e o registro, com meta inferior a 30 segundos em cenário típico.
- Esforço do porteiro: número de ações para registrar uma encomenda (meta: enviar a foto e, no máximo, uma resposta de confirmação).
- Esforço de integração: número de linhas e passos para um aplicativo existente enviar uma foto, demonstrado com um exemplo de cliente.
- Todas as regras de negócio principais cobertas por testes automatizados.
- Fluxo completo demonstrado de ponta a ponta.

Os valores-alvo de acerto serão fixados após um teste exploratório com as imagens, para não partir de números sem base.

## Exemplo de integração

```http
POST /v1/encomendas
X-API-Key: <chave>
Content-Type: multipart/form-data
```

```json
{
  "id": "enc_123abc",
  "status": "REGISTRADA",
  "fonte_dados": "qrcode",
  "dados_extraidos": {
    "destinatario": "ANA OLIVEIRA",
    "remetente": "AMAZON",
    "tracking": "BR123456789",
    "unidade": "302"
  },
  "confianca_ocr": 0.85,
  "requer_confirmacao": false
}
```

O status segue o ciclo de vida do domínio: `REGISTRADA`, `NOTIFICADA`, `EM_ESPERA` e `RETIRADA`, além de `EXPIRADA` e `EXTRAVIADA`.

---

# Dia 5 – Validação e métricas

## Atividade 9: Métricas

| Categoria | Métrica | Forma de medir |
|---|---|---|
| **Qualidade da leitura** | Acerto por campo (destinatário, unidade, tracking) | Comparação com o gabarito do conjunto de imagens |
| | Taxa de leituras com confirmação manual | Contagem nos testes |
| | Taxa de morador identificado incorretamente | Comparação com o gabarito |
| **Desempenho** | Tempo entre foto e registro | Medição nos testes de integração |
| **Confiabilidade** | Regras de negócio cobertas por testes | Relatório do Pytest |
| | Notificações e webhooks emitidos corretamente | Testes com adaptadores simulados |
| **Esforço do usuário** | Ações do porteiro por encomenda (Canal A) | Contagem no fluxo simulado |
| **Integração** | Passos e linhas de código para integrar o Canal B, usando a documentação OpenAPI | Exemplo de cliente e teste em ambiente local |

Métricas de negócio (receita recorrente, churn, CAC, NPS) ficam fora da avaliação do TCC.

## Atividade 10: Plano de ação

O detalhamento de datas segue o cronograma do TCC2. A ordem proposta é:

| Etapa | Entregas |
|---|---|
| **1. Fundação** | Repositório, Docker Compose, FastAPI, PostgreSQL, API Key, OpenAPI e modelo de domínio |
| **2. Leitura da etiqueta** | Pré-processamento, leitura de códigos, OCR, confiança e conjunto de imagens de teste |
| **3. Registro e consulta** | Agregado `Encomenda`, ciclo de vida, local de armazenamento, consultas e Canal B (API) |
| **4. WhatsApp e webhooks** | Adaptador de WhatsApp (Canal A, entrada e notificação), confirmação por resposta curta, webhooks com novas tentativas e eventos de domínio |
| **5. Validação** | Testes automatizados, medição das métricas e ajustes |
| **6. Documentação** | Resultados, limitações e redação do TCC |

---

# Canvas final

| Bloco | Conteúdo |
|---|---|
| **Visão** | API REST que lê etiquetas de encomendas, registra e notifica moradores, com entrada da foto pelo mínimo de passos |
| **Personas** | Desenvolvedor de aplicativo condominial, porteiro, morador e síndico |
| **Canais de entrada** | A: porteiro envia a foto por WhatsApp; B: aplicativo condominial existente envia a foto por API |
| **Núcleo** | Caso de uso único de registro, `POST /v1/encomendas`, webhook do WhatsApp, consultas, confirmações e API Key |
| **Leitura** | QR Code, código de barras e OCR com confiança |
| **Integrações** | WhatsApp (entrada e notificação); aplicativos condominiais via API e webhooks |
| **Stack** | Python, FastAPI, PostgreSQL, OpenCV, Tesseract, Pytest e Docker |
| **Arquitetura** | Domain-Driven Design, com OCR e mensageria atrás de interfaces |
| **Avaliação** | Imagens de teste, testes automatizados e fluxo demonstrado |
| **Evoluções futuras** | Sandbox, SDKs, filas, painel, modelo de negócio e novas automações condominiais |

---

# Premissas, riscos e decisões em aberto

| Item | Observação |
|---|---|
| **Imagens de teste** | É preciso reunir ou produzir etiquetas representativas, cuidando de dados pessoais. |
| **Qualidade do OCR** | O Tesseract pode ter baixo desempenho em fotos ruins; a confirmação manual é a mitigação prevista. |
| **WhatsApp** | Receber fotos e responder mensagens depende de provedor, credenciais, aprovação de modelos de mensagem e custos. O MVP usa adaptador simulado; a escolha do provedor (API oficial ou intermediário) fica em aberto. |
| **Identificação do porteiro** | No Canal A, é preciso cadastrar os números autorizados e vinculá-los a um condomínio, para evitar registros de remetentes desconhecidos. |
| **Fotos ruins** | Fotos enviadas por WhatsApp são comprimidas, o que pode reduzir a qualidade da leitura; deve ser medido nos testes. |
| **Biblioteca de códigos** | A escolha entre `pyzbar` e `zxing-cpp` depende de testes. |
| **Personas** | São hipóteses; podem ser validadas com uma consulta curta a porteiros ou síndicos, se houver tempo. |
| **LGPD** | O tratamento de fotos e dados de moradores exige cuidados mesmo no protótipo. |
