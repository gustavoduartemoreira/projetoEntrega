---
titulo: Lean Inception — RecebeAPI
versao: 3.0
data: 2026-10-23
status: rascunho para revisão
# substitui: 1_lean_inception_revisado.md (v2); origem: 1_lean_inception.md (v1)
---

# Lean Inception — RecebeAPI (v3)

## API de Recebimento Inteligente de Encomendas para Condomínios

> Terceira versão do documento, mantida em arquivo separado para comparação. [1_lean_inception.md](./1_lean_inception.md) (v1) e [1_lean_inception_revisado.md](./1_lean_inception_revisado.md) (v2) não foram alterados.
>
> **Convenções para geração gráfica:** todo elemento visual está em Mermaid ou em tabela de colunas fixas; cada figura tem um identificador (`FIG-xx`) e uma legenda; personas, funcionalidades, métricas e riscos têm IDs estáveis (`P-xx`, `F-xx`, `M-xx`, `R-xx`) que podem ser cruzados com [4_requisitos.md](./4_requisitos.md).

## Sumário

1. [O que mudou](#1-o-que-mudou)
2. [Dia 1 – Alinhamento e definição](#2-dia-1--alinhamento-e-definição)
3. [Dia 2 – Personas e jornadas](#3-dia-2--personas-e-jornadas)
4. [Dia 3 – Funcionalidades e priorização](#4-dia-3--funcionalidades-e-priorização)
5. [Dia 4 – MVP e sequenciador](#5-dia-4--mvp-e-sequenciador)
6. [Dia 5 – Validação, métricas e plano](#6-dia-5--validação-métricas-e-plano)
7. [Canvas final](#7-canvas-final)
8. [Riscos e decisões em aberto](#8-riscos-e-decisões-em-aberto)
9. [Guia de geração gráfica](#9-guia-de-geração-gráfica)

---

# 1. O que mudou

| Tema | v1 (original) | v2 (revisada) | v3 (esta versão) |
|---|---|---|---|
| Entrada da foto | Aplicativo; WhatsApp como fluxo alternativo | Dois canais: WhatsApp e API | Três formas: WhatsApp (A), PWA de referência (B1) e aplicativo existente (B2), todas no mesmo caso de uso |
| Interface do porteiro | Fora do escopo | Fora do escopo | PWA mínima como **cliente de demonstração**, sem virar produto |
| Redução de esforço | Não tratada | Princípios gerais | Mecanismos explícitos: local padrão, confirmação curta, lote de fotos, rejeição de foto ruim |
| Qualidade da foto | Não tratada | Risco citado | Foto como "documento" no WhatsApp; captura sem compressão e leitura de código no aparelho na PWA |
| Elementos visuais | Diagramas de texto | Dois diagramas Mermaid | Dez figuras Mermaid com IDs e legendas, e tabelas padronizadas |
| Rastreabilidade | Nenhuma | Nenhuma | IDs estáveis (P, F, M, R) |
| Stack, equipe, prazo, métricas | Node/Python, equipe de 4, 6 semanas | Python, 1 pessoa, MVP local | Mantido da v2; PWA acrescentada ao suporte tecnológico |

---

# 2. Dia 1 – Alinhamento e definição

## 2.1 Visão do produto

> Para **condomínios e empresas de software de gestão condominial**, o **RecebeAPI** é um **serviço de API REST** que **lê a etiqueta de uma encomenda a partir de uma foto, registra a encomenda e notifica o morador**. Quem recebe a encomenda só precisa **tirar uma foto** e enviá-la por **WhatsApp**, por uma **página web instalável (PWA)** ou pelo **aplicativo do condomínio** que já usa.
>
> Diferente do registro manual em planilhas ou de aplicativos que exigem digitação, o produto extrai os dados da etiqueta automaticamente e pede confirmação humana apenas quando a leitura é pouco confiável.

| Item | Definição |
|---|---|
| **Para** | Porteiros e condomínios; empresas de software condominial que desejam oferecer o recurso |
| **Que** | Precisam registrar encomendas com o mínimo de digitação e de obstáculos |
| **O produto** | RecebeAPI |
| **É um** | Serviço de API REST |
| **Que** | Recebe a foto por três canais, lê QR Code, código de barras e texto, registra e notifica |
| **Diferente de** | Digitação manual, planilhas e aplicativos que exigem instalação ou treinamento |
| **Nosso produto** | Uma foto basta; integrar um aplicativo existente exige poucas linhas de código |

## 2.2 O produto é / não é / faz / não faz

| É | Não é |
|---|---|
| API REST de backend | Produto com interface própria para o usuário final |
| Serviço de leitura de etiquetas (QR Code, código de barras e OCR) | Sistema de gestão condominial ou ERP |
| Emissor de webhooks de eventos do domínio | Serviço próprio de mensageria |
| Integrador com WhatsApp (entrada e saída) | Sistema de controle de acesso ou segurança |
| Fornecedor de um **cliente web de referência** (PWA) para demonstração | Aplicativo mobile nativo |

| Faz | Não faz |
|---|---|
| Recebe a foto por WhatsApp, PWA ou chamada de API | Oferece painel ou interface de relatórios |
| Autoriza o porteiro por número de WhatsApp, token da PWA ou API Key | Controla finanças ou pagamentos |
| Lê códigos e extrai dados por OCR, com nível de confiança | Substitui o porteiro |
| Pede confirmação curta quando a leitura é incerta e recusa foto ilegível | Envia e-mails ou SMS no escopo atual |
| Registra a encomenda e o local de armazenamento | Integra nativamente com um sistema condominial específico |
| Notifica o morador e emite webhooks | |
| Mantém histórico, relatórios básicos e cadastro mínimo de moradores e unidades | |

## 2.3 Mapa de contexto

```mermaid
flowchart LR
    subgraph Entradas["Canais de entrada"]
        A["A: WhatsApp<br/>(porteiro)"]
        B1["B1: PWA de referência<br/>(porteiro)"]
        B2["B2: Aplicativo do condomínio<br/>(integração)"]
    end
    API["RecebeAPI<br/>caso de uso único de registro"]
    subgraph Saidas["Saídas"]
        N["Notificação do morador<br/>(WhatsApp)"]
        WH["Webhooks<br/>(aplicativos integrados)"]
    end
    DB[("PostgreSQL")]
    A --> API
    B1 --> API
    B2 --> API
    API --> DB
    API --> N
    API --> WH
```

*FIG-01 — Contexto do sistema: três canais de entrada convergem para um único caso de uso de registro.*

---

# 3. Dia 2 – Personas e jornadas

## 3.1 Personas

As personas são hipóteses de trabalho, não validadas em entrevistas; isso é um limite do trabalho.

| ID | Persona | Papel | Dores principais | Necessidades principais |
|---|---|---|---|---|
| P-01 | Desenvolvedor de aplicativo condominial | Cliente direto | OCR próprio é caro; integrar WhatsApp é burocrático; pouco prazo | Um endpoint, uma API Key, documentação OpenAPI, webhooks |
| P-02 | Porteiro | Usuário indireto | Digitar etiquetas, erros e moradores perguntando se chegou | Tirar uma foto e enviar, sem instalar nada; resposta curta; poucos toques |
| P-03 | Morador | Usuário final | Não saber se a encomenda chegou nem onde está | Aviso no WhatsApp com unidade e local de retirada |
| P-04 | Síndico | Decisor | Extravios, processos manuais, dificuldade de auditar | Histórico auditável e relatório de pendências |

## 3.2 Jornadas

### Jornada do porteiro (P-02)

```mermaid
journey
    title Jornada do porteiro ao receber uma encomenda
    section Receber
      Recebe o pacote do entregador: 3: Porteiro
      Fotografa a etiqueta: 5: Porteiro
    section Registrar
      Envia a foto (WhatsApp, PWA ou app): 5: Porteiro
      Recebe o resumo da leitura: 4: Porteiro
      Confirma com SIM ou corrige a unidade: 4: Porteiro
    section Guardar
      Guarda no local padrão: 4: Porteiro
      Morador é avisado automaticamente: 5: Porteiro, Morador
```

*FIG-02 — Jornada do porteiro; a nota (1–5) indica a satisfação esperada em cada etapa.*

### Jornada do cliente desenvolvedor (P-01)

| Etapa | Descrição | Meta de esforço |
|---|---|---|
| Descoberta | Consulta a documentação OpenAPI | — |
| Teste | Obtém uma API Key e envia uma foto com `curl` | Menos de 15 minutos |
| Integração | Adiciona um botão que chama `POST /v1/encomendas` | Uma chamada HTTP |
| Operação | Registra webhooks e acompanha falhas de leitura | Opcional |

Exemplo mínimo de integração (Canal B2):

```bash
curl -X POST https://api.exemplo.com/v1/encomendas \
  -H "X-API-Key: $CHAVE" \
  -F "foto=@etiqueta.jpg"
```

```python
import requests

resposta = requests.post(
    "https://api.exemplo.com/v1/encomendas",
    headers={"X-API-Key": CHAVE},
    files={"foto": open("etiqueta.jpg", "rb")},
)
print(resposta.json())
```

## 3.3 Canais de entrada

| Canal | Quem usa | Instalação | Qualidade da foto | Confirmação | Observações |
|---|---|---|---|---|---|
| **A — WhatsApp** | Porteiro | Nenhuma | Média: o WhatsApp comprime; enviar como "documento" preserva a qualidade | Resposta curta no chat | Depende de provedor, credenciais e custos |
| **B1 — PWA de referência** | Porteiro | Nenhuma (abre pelo navegador; instalável na tela inicial) | Alta: captura direta pela câmera, sem compressão | Botão "Confirmar" | Exige HTTPS e permissão de câmera; cliente de demonstração |
| **B2 — Aplicativo existente** | Porteiro, via app do condomínio | Nenhuma adicional | Definida pelo aplicativo | Definida pelo aplicativo, usando a API | Integração mínima: uma API Key e uma chamada HTTP |

### Canal A — WhatsApp

Pré-requisito: o condomínio cadastra o número do porteiro e o local de armazenamento padrão.

```mermaid
sequenceDiagram
    participant P as Porteiro
    participant W as WhatsApp
    participant API as RecebeAPI
    participant M as Morador
    P->>W: Envia a foto da etiqueta
    W->>API: Webhook de mensagem recebida
    API->>API: Autoriza o número, lê códigos e executa OCR
    alt Confiança baixa ou divergência
        API->>W: "Unidade 302? Responda SIM ou informe a unidade"
        W->>P: Pedido de confirmação
        P->>W: SIM
        W->>API: Webhook com a resposta
    else Foto ilegível
        API->>W: "Não consegui ler. Tente outra foto"
    end
    API->>API: Registra a encomenda no local padrão
    API->>W: Resumo ao porteiro e aviso ao morador
    W->>M: Encomenda chegou, local de retirada
```

*FIG-03 — Canal A: porteiro envia a foto por WhatsApp.*

### Canal B1 — PWA de referência

```mermaid
sequenceDiagram
    participant P as Porteiro
    participant PWA as PWA no celular
    participant API as RecebeAPI
    P->>PWA: Toca em "Fotografar"
    PWA->>PWA: Captura com enquadramento guiado e tenta ler QR Code/código de barras
    PWA->>API: POST /v1/encomendas (foto e código lido)
    API->>API: Valida o código e executa OCR complementar
    API-->>PWA: Dados lidos e indicador requer_confirmacao
    P->>PWA: Toca em "Confirmar" (ou corrige a unidade)
    PWA->>API: POST /v1/encomendas/{id}/confirmar-leitura
    API-->>PWA: Registrada, com local de armazenamento
```

*FIG-04 — Canal B1: PWA com câmera, leitura de código no aparelho e confirmação em um toque.*

Telas da PWA (escopo mínimo, apenas demonstração):

| Tela | Conteúdo |
|---|---|
| Fotografar | Visor da câmera com moldura para a etiqueta e botão grande |
| Confirmar | Dados lidos (unidade, destinatário, remetente), botões "Confirmar" e "Corrigir" |
| Resultado | "Registrada na unidade 302, local: Armário 3" e botão "Próxima encomenda" |

### Canal B2 — Aplicativo existente

```mermaid
sequenceDiagram
    participant P as Porteiro
    participant A as Aplicativo do condomínio
    participant API as RecebeAPI
    participant W as WhatsApp
    participant M as Morador
    P->>A: Toca em "Registrar encomenda" e fotografa
    A->>API: POST /v1/encomendas (foto, X-API-Key)
    API-->>A: Dados lidos e requer_confirmacao
    A->>API: POST /v1/encomendas/{id}/confirmar-leitura (se necessário)
    API-->>A: Webhook encomenda.registrada
    API->>W: Solicita notificação
    W->>M: Aviso de encomenda
```

*FIG-05 — Canal B2: aplicativo condominial existente envia a foto por API.*

## 3.4 Mecanismos para reduzir o esforço

| ID | Mecanismo | Efeito para o porteiro |
|---|---|---|
| F-20 | Local de armazenamento padrão por condomínio | Elimina uma pergunta por encomenda |
| F-21 | Confirmação curta (SIM ou número da unidade) | Resposta de uma palavra |
| F-22 | Várias fotos em sequência, com resumo ao final | Registra um lote sem esperar cada resposta |
| F-23 | Rejeição de foto ilegível ("tente outra foto") | Evita registro errado e retrabalho |
| F-24 | Parâmetro opcional `unidade` junto da foto | Dispensa a leitura quando o destinatário já é conhecido |
| F-25 | Enquadramento guiado e leitura de código no aparelho (PWA) | Melhora a qualidade da entrada |

## 3.5 Decisão de confiança

```mermaid
flowchart TD
    A["Foto recebida"] --> B{"QR Code ou<br/>código de barras lido?"}
    B -- Sim --> C{"Dados do código<br/>válidos e consistentes?"}
    B -- Não --> D["Executa OCR"]
    C -- Sim --> E["Usa os dados do código<br/>e confirma com OCR, se disponível"]
    C -- Não --> D
    D --> F{"Confiança do OCR<br/>maior ou igual a 40%?"}
    F -- Sim --> G{"Divergência entre<br/>código e OCR?"}
    F -- Não --> H["Solicita confirmação manual"]
    G -- Sim --> H
    G -- Não --> I["Registra a encomenda"]
    E --> G
    H --> J{"Confirmada ou<br/>corrigida?"}
    J -- Sim --> I
    J -- Foto ilegível --> K["Pede nova foto"]
```

*FIG-06 — Regras de leitura: o código tem prioridade; confiança abaixo de 40% ou divergência exigem confirmação.*

## 3.6 API: endpoints e eventos

| Endpoint | Canal | Função |
|---|---|---|
| `POST /v1/canais/whatsapp/webhook` | A | Recebe mensagens e fotos do WhatsApp |
| `POST /v1/encomendas` | B1, B2 | Recebe a foto, lê códigos e OCR e registra a encomenda |
| `POST /v1/encomendas/{id}/confirmar-leitura` | B1, B2 | Confirma ou corrige leituras de baixa confiança |
| `POST /v1/encomendas/{id}/confirmar-retirada` | B1, B2 | Registra a retirada |
| `GET /v1/encomendas` | B2 | Lista com filtros por unidade, morador, data, status e tracking |
| `GET /v1/encomendas/{id}` | B2 | Consulta a encomenda e seu histórico |
| `POST /v1/webhooks` | B2 | Registra a URL e os eventos desejados |

**Eventos de webhook:** `encomenda.registrada`, `encomenda.notificada`, `encomenda.retirada`, `encomenda.expirada`, `encomenda.local_alterado` e `ocr.falhou`.

**Autenticação:** API Key (`X-API-Key`) nos canais B1 e B2; número de WhatsApp previamente cadastrado, com verificação da origem do webhook, no canal A. A PWA usa uma API Key de uso restrito entregue ao porteiro pelo condomínio, por link.

---

# 4. Dia 3 – Funcionalidades e priorização

## 4.1 Catálogo de funcionalidades

| ID | Área | Funcionalidade | Requisito relacionado |
|---|---|---|---|
| F-01 | Leitura | Receber e armazenar foto (JPEG e PNG) | RF-01 |
| F-02 | Leitura | Ler QR Code e código de barras | RF-02 |
| F-03 | Leitura | OCR com nível de confiança | RF-03 |
| F-04 | Leitura | Validação e confirmação manual | RF-04 |
| F-05 | Registro | Registrar a encomenda e o ciclo de vida | RF-05 |
| F-06 | Registro | Local de armazenamento com histórico | RF-06 |
| F-07 | Notificação | Notificar o morador via WhatsApp | RF-07 |
| F-08 | Integração | Webhooks com novas tentativas | RF-08 |
| F-09 | Consulta | Status, histórico e filtros | RF-09 |
| F-10 | Registro | Confirmação de retirada | RF-10 |
| F-11 | Notificação | Lembrete após 24 horas e expiração em 48 horas | RF-11 |
| F-12 | Relatórios | Recebidas, retiradas e pendentes | RF-12 |
| F-13 | Segurança | API Key e logs de requisições | RF-13 |
| F-14 | Integração | Documentação OpenAPI | RF-14 |
| F-15 | Canal | Entrada da foto por WhatsApp (canal A) | — |
| F-16 | Canal | PWA de referência (canal B1) | — |
| F-17 | Canal | Cadastro mínimo de porteiros, moradores e unidades | — |
| F-18 | Leitura | Correspondência aproximada de nomes | — |
| F-19 | Plataforma | Processamento assíncrono por fila | — |
| F-20 a F-25 | Esforço | Mecanismos da seção 3.4 | — |
| F-30 | Evolução | Sandbox, SDKs, painel, notificação em lote, SMS | — |

## 4.2 Classificação

| Essencial — MVP | Importante — V2 | Desejável — V3+ |
|---|---|---|
| F-01 a F-10, F-13, F-14 | F-11 Lembrete e expiração | F-30 Sandbox, SDKs, painel, lote, SMS |
| F-15 Entrada por WhatsApp (adaptador simulado) | F-12 Relatórios | Integração nativa com sistemas |
| F-16 PWA de referência | F-18 Correspondência aproximada | Auditoria avançada |
| F-17 Cadastro mínimo | F-19 Processamento assíncrono | |
| F-20, F-21, F-23, F-24 | F-22 Lote de fotos; F-25 Enquadramento guiado | |

---

# 5. Dia 4 – MVP e sequenciador

## 5.1 Sequenciador

```mermaid
quadrantChart
    title Sequenciador de funcionalidades
    x-axis Baixo esforço --> Alto esforço
    y-axis Baixo impacto --> Alto impacto
    quadrant-1 Fazer em seguida
    quadrant-2 Fazer primeiro
    quadrant-3 Fazer depois
    quadrant-4 Não fazer agora
    "F-01 Foto": [0.15, 0.9]
    "F-02 Códigos": [0.3, 0.88]
    "F-03 OCR": [0.4, 0.92]
    "F-05 Registro": [0.25, 0.8]
    "F-13 API Key": [0.2, 0.7]
    "F-04 Confirmação": [0.45, 0.78]
    "F-16 PWA": [0.55, 0.7]
    "F-15 WhatsApp": [0.7, 0.8]
    "F-08 Webhooks": [0.5, 0.65]
    "F-11 Lembrete": [0.4, 0.4]
    "F-12 Relatórios": [0.35, 0.35]
    "F-18 Nomes": [0.6, 0.45]
    "F-19 Fila": [0.8, 0.5]
    "F-30 Painel e SMS": [0.9, 0.2]
```

*FIG-07 — Sequenciador: impacto para o porteiro versus esforço de implementação (valores qualitativos, definidos pelo autor).*

| Ordem | Funcionalidades |
|---|---|
| 1 | F-01, F-02, F-03, F-05, F-13, F-17 |
| 2 | F-04, F-20, F-21, F-23, F-24, F-16, F-10, F-09 |
| 3 | F-15 (adaptador simulado), F-07, F-08, F-14 |
| 4 | F-11, F-12, F-18 |
| Não agora | F-19, F-22, F-25, F-30 |

## 5.2 Canvas do MVP

| Item | Definição |
|---|---|
| **Nome** | RecebeAPI MVP |
| **Objetivo** | Demonstrar o fluxo completo: foto → leitura → validação → registro → notificação → retirada, pelos três canais |
| **Ambiente** | Execução local com Docker Compose; sem produção nem clientes reais |
| **Stack** | Python, FastAPI, PostgreSQL, OpenCV, Tesseract; PWA em HTML e JavaScript |
| **Prazo** | Conforme o cronograma do TCC2 |
| **Entregas** | API, PWA de referência, exemplos de integração (`curl` e Python), adaptador de WhatsApp simulado, documentação OpenAPI e conjunto de imagens de teste |
| **Fora do MVP** | Painel, SDKs, filas, SMS, lote em produção, precificação, multi-tenancy e integração nativa |

A PWA é um **cliente de demonstração**: valida a experiência do porteiro e serve de exemplo para quem integra, mas a interface de usuário final continua fora do escopo do produto.

## 5.3 Exemplo de integração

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
  "confianca_ocr": 85,
  "requer_confirmacao": false,
  "local_armazenamento": "Armário 3"
}
```

## 5.4 Ciclo de vida da encomenda

```mermaid
stateDiagram-v2
    [*] --> REGISTRADA
    REGISTRADA --> NOTIFICADA: morador notificado
    NOTIFICADA --> EM_ESPERA: aguardando retirada
    EM_ESPERA --> RETIRADA: retirada confirmada
    EM_ESPERA --> EXPIRADA: prazo de 48 horas sem retirada
    EM_ESPERA --> EXTRAVIADA: não localizada
    RETIRADA --> [*]
    EXPIRADA --> [*]
    EXTRAVIADA --> [*]
```

*FIG-08 — Estados da encomenda; o status avança sem retornar a etapa anterior.*

---

# 6. Dia 5 – Validação, métricas e plano

## 6.1 Métricas

| ID | Categoria | Métrica | Como medir |
|---|---|---|---|
| M-01 | Qualidade | Acerto por campo (destinatário, unidade, tracking) | Gabarito do conjunto de imagens |
| M-02 | Qualidade | Taxa de leituras com confirmação manual | Contagem nos testes |
| M-03 | Qualidade | Taxa de morador identificado incorretamente | Gabarito |
| M-04 | Desempenho | Tempo entre o envio da foto e o registro (meta: menos de 30 s) | Testes de integração |
| M-05 | Esforço | Ações do porteiro por encomenda (meta: a foto e, no máximo, uma confirmação) | Contagem nos fluxos dos canais A e B1 |
| M-06 | Esforço | Passos e linhas de código para integrar o canal B2 | Exemplo de cliente |
| M-07 | Qualidade | Diferença de acerto entre foto do WhatsApp (comprimida), WhatsApp como documento e PWA | Mesmo conjunto de etiquetas enviado pelos três meios |
| M-08 | Confiabilidade | Regras de negócio cobertas por testes | Relatório do Pytest |

Os valores-alvo de acerto serão fixados após um teste exploratório com as imagens. Métricas de negócio (receita, churn, CAC, NPS) estão fora da avaliação do TCC.

## 6.2 Plano de ação

```mermaid
gantt
    title Ordem das etapas (datas definidas no cronograma do TCC2)
    dateFormat X
    axisFormat %s
    section Base
    Fundação (Docker, FastAPI, PostgreSQL, domínio) :a1, 0, 2
    Leitura da etiqueta (códigos, OCR, imagens de teste) :a2, 2, 4
    section Núcleo
    Registro, ciclo de vida e consultas (canal B2) :a3, 4, 6
    PWA de referência (canal B1) :a4, 6, 8
    section Integrações
    WhatsApp e webhooks (canal A) :a5, 8, 10
    section Fechamento
    Testes e medição das métricas :a6, 10, 12
    Resultados e redação do TCC :a7, 12, 14
```

*FIG-09 — Sequência de etapas; a escala é relativa (unidades de tempo), não datas.*

| Etapa | Entregas |
|---|---|
| 1. Fundação | Repositório, Docker Compose, FastAPI, PostgreSQL, API Key, OpenAPI e modelo de domínio |
| 2. Leitura da etiqueta | Pré-processamento, leitura de códigos, OCR, confiança e imagens de teste |
| 3. Registro e consulta | Agregado `Encomenda`, ciclo de vida, local de armazenamento e API (canal B2) |
| 4. PWA | Captura, confirmação em um toque e leitura de código no aparelho (canal B1) |
| 5. WhatsApp e webhooks | Adaptador, confirmação por resposta curta, webhooks com novas tentativas |
| 6. Validação | Testes automatizados e métricas M-01 a M-08 |
| 7. Documentação | Resultados, limitações e redação do TCC |

---

# 7. Canvas final

| Bloco | Conteúdo |
|---|---|
| **Visão** | API REST que lê etiquetas, registra encomendas e notifica moradores a partir de uma foto |
| **Personas** | P-01 desenvolvedor, P-02 porteiro, P-03 morador, P-04 síndico |
| **Canais de entrada** | A: WhatsApp; B1: PWA de referência; B2: aplicativo existente |
| **Núcleo** | Caso de uso único de registro, leitura por código e OCR, confirmação curta, webhooks |
| **Redução de esforço** | Local padrão, confirmação curta, lote, rejeição de foto ruim, parâmetro de unidade |
| **Stack** | Python, FastAPI, PostgreSQL, OpenCV, Tesseract, Pytest, Docker; PWA em HTML e JavaScript |
| **Arquitetura** | Domain-Driven Design, com OCR e mensageria atrás de interfaces |
| **Avaliação** | Imagens de teste, métricas M-01 a M-08 e fluxo demonstrado nos três canais |
| **Evoluções** | Sandbox, SDKs, filas, painel, modelo de negócio e novas automações condominiais |

---

# 8. Riscos e decisões em aberto

| ID | Risco ou decisão | Mitigação |
|---|---|---|
| R-01 | Poucas imagens de etiquetas; dados pessoais | Reunir ou produzir etiquetas simuladas, anonimizadas |
| R-02 | Baixo desempenho do Tesseract em fotos ruins | Confirmação manual, rejeição de foto ilegível e pré-processamento |
| R-03 | WhatsApp depende de provedor, credenciais, aprovação de modelos e custos | Adaptador simulado no MVP; escolha do provedor em aberto |
| R-04 | Compressão de fotos no WhatsApp reduz a qualidade | Orientar o envio como documento; medir em M-07 |
| R-05 | Números autorizados no canal A | Cadastro de porteiros por condomínio; recusa de remetentes desconhecidos |
| R-06 | PWA exige HTTPS e permissão de câmera; comportamento varia entre navegadores | Testar em Chrome e Safari móveis; documentar limites |
| R-07 | Chave de API embutida na PWA pode vazar | Chave de uso restrito e revogável, por condomínio |
| R-08 | Escolha entre `pyzbar` e `zxing-cpp` | Teste comparativo com as imagens |
| R-09 | Personas não validadas | Consulta curta a porteiros ou síndicos, se houver tempo |
| R-10 | LGPD: fotos e dados de moradores | Minimizar dados, restringir acesso e definir retenção |

---

# 9. Guia de geração gráfica

| Elemento | Formato | Como gerar |
|---|---|---|
| Figuras FIG-01 a FIG-09 | Blocos `mermaid` | Renderizar com `mmdc` (Mermaid CLI) para SVG ou PNG, ou visualizar no GitHub e no VS Code; no TCC, incluir como figura com a legenda em itálico logo abaixo |
| Canvas e quadros | Tabelas de colunas fixas | Converter para quadro em \LaTeX{} ou para slide |
| Catálogos (P, F, M, R) | Tabelas com ID estável | Importar como CSV ou JSON para gerar gráficos por script e cruzar com `4_requisitos.md` |
| Metadados | Cabeçalho YAML | Usar em ferramentas de publicação (por exemplo, Pandoc) |

Exemplo de geração das figuras:

```bash
npx -p @mermaid-js/mermaid-cli mmdc -i 1_lean_inception_v3.md -o figuras/fig.svg
```

Observação: o `mmdc` renderiza todos os blocos Mermaid de um arquivo Markdown em arquivos numerados. Se algum diagrama não renderizar em uma versão antiga do Mermaid (o `quadrantChart` e o `journey` exigem versões recentes), mova-o para um arquivo `.mmd` separado.
