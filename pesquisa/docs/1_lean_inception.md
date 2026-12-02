# LEAN INCEPTION COMPLETO

## API de Recebimento Inteligente de Encomendas para Condomínios

> Documento convertido a partir do arquivo original `paste.txt`.

## Sumário

1. [Dia 1 – Alinhamento e definição](#dia-1--alinhamento-e-definição)
2. [Dia 2 – Personas e jornadas](#dia-2--personas-e-jornadas)
3. [Dia 3 – Funcionalidades e priorização](#dia-3--funcionalidades-e-priorização)
4. [Dia 4 – MVP e sequenciador](#dia-4--mvp-e-sequenciador)
5. [Dia 5 – Validação e métricas](#dia-5--validação-e-métricas)
6. [Canvas final](#canvas-final-do-lean-inception-api)
7. [Próximos passos](#próximos-passos-imediatos)

---

# Dia 1 – Alinhamento e definição

## Atividade 1: Visão do produto

### Template preenchido

> Para **empresas de software de gestão condominial e condomínios**, o **RecebeAPI** é um **serviço de API (SaaS)** que **processa fotos de etiquetas de encomendas via OCR e orquestra o registro e a notificação dos moradores**, integrando-se a aplicativos condominiais existentes ou ao WhatsApp para notificar o morador sobre o local exato da entrega.
>
> Diferente de sistemas manuais de registro em planilhas ou aplicativos que exigem digitação, nosso produto automatiza todo o fluxo de recebimento, reduzindo o tempo de registro para menos de 30 segundos e eliminando erros de digitação.

### Canvas da visão

| Item | Definição |
|---|---|
| **Para** | Empresas de software condominial, síndicos e porteiros |
| **Que** | Precisam otimizar o recebimento e o registro de encomendas em condomínios residenciais e comerciais |
| **O produto** | RecebeAPI |
| **É um** | Serviço de API — Backend as a Service |
| **Que** | Processa fotos de etiquetas via OCR, registra encomendas e dispara notificações via WhatsApp ou push |
| **Diferente de** | Digitação manual, planilhas e aplicativos monolíticos |
| **Nosso produto** | Automatiza o fluxo, integra-se a qualquer aplicativo e notifica via WhatsApp, sem necessidade de instalar outro aplicativo |

## Atividade 2: O produto é/não é e faz/não faz

### O produto é

- API REST/GraphQL.
- Serviço de backend.
- Microserviço de OCR.
- Webhook de notificações.
- Plataforma SaaS.
- Integração com WhatsApp.
- Serviço de processamento de imagens.

### O produto não é

- Aplicativo mobile.
- Sistema completo de gestão condominial.
- Frontend para o usuário final.
- Banco de dados de condomínios.
- Serviço de mensageria próprio.
- Sistema de segurança.
- ERP condominial.

### O produto faz

- Recebe foto da etiqueta.
- Extrai dados via OCR.
- Registra a encomenda.
- Notifica via WhatsApp.
- Disponibiliza webhooks para integração.
- Armazena histórico.
- Gera relatórios via API.
- Realiza autenticação via API Key.
- Retorna dados estruturados em JSON.

### O produto não faz

- Fornece interface para o usuário final.
- Realiza cadastro de moradores; consome esses dados de sistemas existentes.
- Faz gestão de acesso ao condomínio.
- Controla finanças.
- Substitui o porteiro.
- Envia e-mails, pois o foco é WhatsApp.
- Disponibiliza interface de relatórios.
- Fornece aplicativo para portaria; integra-se ao aplicativo existente.

---

# Dia 2 – Personas e jornadas

## Atividade 3: Personas detalhadas

### Persona 1 – Desenvolvedor de aplicativo condominial

**Cliente direto**

| Característica | Descrição |
|---|---|
| **Nome** | TechCond Solutions |
| **Contato** | Rafael Martins — CTO |
| **Idade da empresa** | 5 anos no mercado |
| **Portfólio** | 50 condomínios clientes |
| **Stack** | Node.js, React e PostgreSQL |
| **Equipe** | 3 desenvolvedores |

#### Dores

- Clientes pedem um módulo de encomendas, mas não querem pagar caro.
- Desenvolver OCR próprio é complexo e demorado.
- Integrar com a WhatsApp Business API é burocrático.
- Manter a infraestrutura de processamento de imagens é custoso.
- Há pouco prazo para entregar novas funcionalidades.

#### Necessidades

- API simples de integrar, com documentação clara e SDK.
- Custo previsível, por requisição ou mensalidade.
- Alta disponibilidade, com SLA de 99,9%.
- Webhooks para notificar eventos.
- Sandbox para testes gratuitos.

#### Critérios de decisão

- Preço por encomenda processada inferior a R$ 0,50.
- Tempo de integração inferior a 2 dias.
- Documentação em português.
- Suporte técnico responsivo.
- Casos de sucesso comprovados.

### Persona 2 – Porteiro

**Usuário indireto**

| Característica | Descrição |
|---|---|
| **Nome** | Carlos Silva |
| **Idade** | 45 anos |
| **Cargo** | Porteiro-chefe |
| **Tempo no cargo** | 8 anos |
| **Dispositivo** | Samsung Galaxy A32 — Android 13 |
| **Habilidade tecnológica** | Média; usa WhatsApp e Facebook |

#### Rotina diária

- Recebe de 50 a 80 encomendas por dia.
- Usa o aplicativo atual do condomínio, se existir.
- Os picos de entregas ocorrem entre 10h e 14h e entre 17h e 19h.
- Trabalha em turnos de 12 horas.

#### Dores

- Digitar manualmente cada etiqueta.
- Erros de digitação que geram reclamações.
- Moradores ligando para perguntar se a encomenda chegou.
- Necessidade de trocar de aplicativo para cada função.
- Sistemas lentos ou que travam.

#### Necessidades

- Tirar uma foto e concluir a operação, com no máximo dois toques.
- Confirmação rápida dos dados lidos.
- Notificação automática para o morador.
- Funcionamento rápido mesmo com internet ruim.
- Integração com o aplicativo que já utiliza.

#### Frases típicas

- “Se tiver que digitar, não serve.”
- “O app do condomínio já é confuso, quero algo simples.”
- “Prefiro usar o WhatsApp mesmo.”

### Persona 3 – Morador

**Usuário final**

| Característica | Descrição |
|---|---|
| **Nome** | Ana Oliveira |
| **Idade** | 32 anos |
| **Unidade** | Bloco B, apartamento 302 |
| **Dispositivo** | iPhone 14 — iOS 17 |
| **Aplicativos utilizados** | WhatsApp e aplicativo do condomínio, se existir |

#### Dores

- Não saber se a encomenda chegou.
- Não querer instalar mais um aplicativo.
- Ter que ligar para a portaria para perguntar.
- Risco de extravio da encomenda.
- Não saber onde a encomenda foi guardada.

#### Necessidades

- Receber a notificação no próprio WhatsApp.
- Ver a foto da encomenda.
- Saber exatamente onde retirar.
- Confirmar a retirada sem instalar nada.
- Ter histórico de entregas, opcionalmente.

#### Frases típicas

- “Se for no WhatsApp, perfeito!”
- “Não quero instalar mais app nenhum.”
- “Só quero saber quando chega e onde está.”

### Persona 4 – Síndico

**Decisor de compra**

| Característica | Descrição |
|---|---|
| **Nome** | Roberto Santos |
| **Idade** | 52 anos |
| **Experiência** | 6 anos como síndico |
| **Tipo** | Síndico profissional; administra 3 condomínios |

#### Dores

- Reclamações de extravio de encomendas.
- Processos manuais e planilhas.
- Dificuldade de auditar o que aconteceu.
- Moradores insatisfeitos com a comunicação.

#### Necessidades

- Relatório mensal de encomendas.
- Histórico auditável para resolver disputas.
- Integração com o sistema que já utiliza.
- Redução de custos operacionais.
- Aumento da satisfação dos moradores.

#### Objeções típicas

- “Já temos um sistema, por que mudar?”
- “Quanto custa por mês?”
- “Funciona com o app que já usamos?”

## Atividade 4: Mapa de jornada

### Jornada 1: Integração do cliente desenvolvedor

| Etapa | Descrição | Tempo estimado |
|---|---|---:|
| **Descoberta** | Encontra a API no marketplace ou no site | 1 hora |
| **Teste** | Cria uma conta sandbox gratuita e testa com fotos de exemplo | 2 horas |
| **Integração** | Usa SDK/API para integrar ao aplicativo do condomínio, com documentação clara | 2 dias |
| **Produção** | Coloca a solução em produção com condomínios reais e monitora uso e métricas | Contínuo |

#### Pontos de contato

- Site institucional.
- Documentação técnica.
- Coleção do Postman.
- SDKs para Node.js, Python e outras linguagens.
- Suporte via Slack ou WhatsApp.

### Jornada 2: Fluxo da encomenda

```text
Porteiro                 Aplicativo                 API                  Morador
   │                         │                       │                      │
   │  Tira foto              │                       │                      │
   ├────────────────────────>│                       │                      │
   │                         │ Envia foto            │                      │
   │                         ├──────────────────────>│                      │
   │                         │                       │ Processa via OCR     │
   │                         │                       │ Valida dados         │
   │                         │                       │ Busca morador        │
   │                         │                       │ Registra encomenda   │
   │                         │                       │ Dispara webhook      │
   │                         │                       ├─────────────────────>│
   │                         │                       │ Notificação          │
```

**Endpoint principal:** `POST /v1/encomendas` com `multipart/form-data`.

**Resultado esperado:** da foto à notificação em menos de 30 segundos.

#### Fluxo alternativo: WhatsApp direto

```text
Porteiro              WhatsApp Business               API                 Morador
   │                         │                         │                     │
   │ Envia foto para o bot  │                         │                     │
   ├────────────────────────>│                         │                     │
   │                         │ Recebe foto             │                     │
   │                         ├────────────────────────>│                     │
   │                         │                         │ Processa via webhook │
   │                         │                         ├────────────────────>│
   │                         │                         │ Notifica no WhatsApp│
```

#### Por que WhatsApp?

- A maioria dos moradores já utiliza o aplicativo.
- Não é necessário instalar outro aplicativo.
- A comunicação é bidirecional; o morador pode responder.
- As notificações são mais visíveis do que notificações push.

### Jornada 3: API Endpoints

#### Endpoints principais

| Método e endpoint | Função |
|---|---|
| `POST /v1/encomendas` | Recebe a foto da etiqueta, processa OCR, identifica o morador, registra a encomenda e dispara um webhook. |
| `POST /v1/encomendas/confirmar` | Recebe o ID da encomenda e a confirmação; atualiza e retorna o status. |
| `GET /v1/encomendas?unidade=302` | Lista encomendas utilizando filtros de unidade, data e status. |
| `POST /v1/webhooks/registrar` | Registra a URL do webhook e os eventos desejados. |

#### Eventos de webhook

- `encomenda.registrada`.
- `encomenda.notificada`.
- `encomenda.retirada`.
- `encomenda.expirada` — não retirada em 48 horas.
- `ocr.falhou` — requer intervenção manual.

#### Autenticação e limites

- API Key por cliente, enviada no header `X-API-Key`.
- Rate limiting de 100 requisições por minuto por chave.
- Sandbox key para testes, com limite de 100 requisições por dia.

---

# Dia 3 – Funcionalidades e priorização

## Atividade 5: Brainstorm de funcionalidades

### Processamento de imagem

- Recebimento de foto via `multipart/form-data`.
- OCR para extrair dados da etiqueta.
- Suporte a JPEG, PNG e HEIC.
- Compressão de imagem para otimizar o processamento.
- Detecção da etiqueta na foto, com bounding box.
- Extração de nome, tracking, remetente e unidade.
- Retorno do nível de confiança do OCR.
- Fallback para transcrição manual.

### Identificação do morador

- Busca por nome na base do condomínio.
- Busca por unidade ou apartamento.
- Integração com sistemas condominiais via API.
- Cadastro de moradores via API, opcionalmente.
- Matching fuzzy para tolerar erros de OCR.

### Notificações

- Envio de WhatsApp por API oficial ou provedores.
- Template de mensagem personalizável.
- Push notification via integração com aplicativo.
- Notificação em lote.
- Lembretes de não retirada após 24 ou 48 horas.
- Confirmação de leitura.

### Integração

- Webhooks para eventos.
- SDKs para Node.js, Python e PHP.
- Documentação OpenAPI/Swagger.
- Coleção do Postman.
- Ambiente sandbox.
- Logs de integração.

### Relatórios e analytics

- Endpoints de relatórios por período.
- Métricas de uso, requisições e erros.
- Webhook de relatório mensal.
- Exportação em CSV e JSON.
- Dashboard do cliente.

### Segurança

- API Key por cliente.
- Criptografia de dados em trânsito com TLS.
- Criptografia em repouso com AES-256.
- Conformidade com a LGPD.
- Rate limiting.
- Auditoria de acessos.

### Performance

- Processamento OCR em menos de 5 segundos.
- Disponibilidade de 99,9%.
- Escalabilidade horizontal.
- Cache de respostas.
- Processamento assíncrono por fila.

## Atividade 6: Revisão e classificação

| Essencial — MVP | Importante — V2 | Desejável — V3+ |
|---|---|---|
| Receber foto | Matching fuzzy | Dashboard do cliente |
| OCR básico | Lembrete de 48 horas | Notificação em lote |
| Extrair nome | SDKs prontos | Detecção de bounding box |
| Extrair tracking | Relatórios via API | Confirmação de leitura |
| Busca por unidade | Processamento assíncrono | Auditoria avançada |
| Notificação via WhatsApp | Rate limiting | Exportação CSV |
| Webhooks básicos | Sandbox | Push via integração |
| API Key | Template customizável | Cache de respostas |
| Log de requisições | Integração com sistemas externos | Fallback SMS |

### Justificativas

- Foto, OCR e WhatsApp formam o núcleo do serviço e resolvem o problema central.
- Matching fuzzy é uma melhoria pós-MVP para reduzir erros de OCR.
- SDKs facilitam a adoção após a validação manual da API.
- Dashboard é um portal do cliente que pode ser desenvolvido após a consolidação da API.
- Fallback por SMS atende casos de uso específicos, como moradores idosos.

---

# Dia 4 – MVP e sequenciador

## Atividade 7: Sequenciador de funcionalidades

### Fazer primeiro — alto impacto e baixo esforço

- Receber foto.
- OCR básico.
- Extrair nome.
- Buscar unidade.
- Notificar via WhatsApp.
- Implementar webhook.
- Implementar API Key.
- Registrar logs.

### Fazer em seguida — alto impacto e alto esforço

- Matching fuzzy.
- Lembrete de 48 horas.
- SDK Node.js.
- SDK Python.
- Relatórios via API.
- Processamento assíncrono.
- Sandbox.
- Template customizável.

### Fazer depois — baixo impacto e baixo esforço

- Rate limiting.
- Notificação em lote.
- Integração com sistemas externos.
- Conformidade formal com a LGPD.

### Não fazer agora — baixo impacto e alto esforço

- Dashboard do cliente.
- Detecção de bounding box.
- Confirmação de leitura.
- Auditoria avançada.
- Exportação CSV.
- Push via integração.
- Cache de respostas.
- Fallback SMS.

## Atividade 8: Definição do MVP

### Canvas do MVP

| Item | Definição |
|---|---|
| **Nome** | RecebeAPI MVP |
| **Tempo estimado** | 6 semanas |
| **Modelo** | SaaS — assinatura mais cobrança por uso |

### Escopo do MVP

#### Endpoints disponíveis

| Endpoint | Descrição |
|---|---|
| `POST /v1/auth/token` | Autenticação e geração de API Key. |
| `POST /v1/encomendas` | Recebe foto, processa OCR e registra encomenda. Parâmetros: foto em multipart e unidade opcional. Retorna JSON com dados extraídos e ID da encomenda. |
| `GET /v1/encomendas/{id}` | Consulta uma encomenda específica. |
| `GET /v1/encomendas?unidade={unidade}&status={status}` | Lista encomendas com filtros. |
| `POST /v1/encomendas/{id}/notificar` | Dispara manualmente uma notificação via WhatsApp. |
| `POST /v1/encomendas/{id}/confirmar` | Confirma a retirada da encomenda. |
| `POST /v1/webhooks/registrar` | Registra a URL para receber eventos. |
| `GET /v1/relatorios?periodo={periodo}` | Retorna relatório básico de encomendas. |

#### Eventos de webhook disponíveis

- `encomenda.registrada`.
- `encomenda.notificada`.
- `encomenda.retirada`.
- `ocr.falhou`.

#### Processamento

- OCR com Google Vision API ou Tesseract.
- Extração de nome, tracking e remetente.
- Confiança do OCR em escala de 0 a 100.
- Tempo de resposta inferior a 5 segundos.

#### Notificação

- WhatsApp via Twilio, Z-API ou Evolution API.
- Template básico de mensagem.
- Fallback para webhook, permitindo que o cliente decida o canal.

#### Segurança

- API Key por cliente.
- HTTPS/TLS.
- Logs de requisições.
- Sanitização de dados.

### Fora do MVP — V2+

- Matching fuzzy avançado.
- SDKs prontos.
- Dashboard do cliente.
- Processamento assíncrono.
- Rate limiting avançado.
- Multi-tenancy complexo.
- Integração com sistemas condominiais.

### Critérios de sucesso do MVP

- Precisão do OCR superior a 70%.
- Tempo de resposta inferior a 5 segundos.
- 100% das notificações entregues.
- Três clientes-piloto integrados.
- Mil encomendas processadas no primeiro mês.
- Uptime superior a 99%.

## Exemplo de integração

### Request

```http
POST /v1/encomendas
X-API-Key: sk_live_abc123...
Content-Type: multipart/form-data
```

```text
foto: [arquivo da etiqueta]
unidade: "302" (opcional)
```

### Response — 200 OK

```json
{
  "id": "enc_123abc",
  "status": "registrada",
  "dados_extraidos": {
    "destinatario": "ANA OLIVEIRA",
    "remetente": "AMAZON",
    "tracking": "BR123456789",
    "unidade": "302",
    "confianca_ocr": 0.85
  },
  "notificacao": {
    "canal": "whatsapp",
    "status": "enviada",
    "enviada_em": "2024-01-15T14:30:00Z"
  },
  "webhooks_disparados": [
    "encomenda.registrada",
    "encomenda.notificada"
  ]
}
```

### Mensagem WhatsApp recebida pelo morador

> 📦 **Encomenda Recebida**
>
> Remetente: **Amazon**  
> Destinatário: **Ana Oliveira**  
> Tracking: **BR123456789**  
> Local: **Armário 3 — Portaria**
>
> Retire na portaria apresentando este aviso.
>
> `[Botão: Confirmar Retirada]`

### Exemplo de webhook

`POST /seu-webhook`

```json
{
  "evento": "encomenda.registrada",
  "data": "2024-01-15T14:30:00Z",
  "encomenda": {
    "id": "enc_123abc",
    "unidade": "302",
    "destinatario": "ANA OLIVEIRA",
    "remetente": "AMAZON",
    "tracking": "BR123456789",
    "local_armazenamento": "Armário 3"
  }
}
```

---

# Dia 5 – Validação e métricas

## Atividade 9: Métricas de sucesso

### North Star Metric

> Número de encomendas processadas com sucesso por mês.

### Métricas técnicas

- Uptime superior a 99,9%.
- Latência média inferior a 500 ms, sem OCR.
- Latência com OCR inferior a 5 segundos.
- Taxa de erro inferior a 1%.
- Throughput de 100 requisições por minuto por cliente.

### Métricas de qualidade

- Precisão do OCR superior a 70% inicialmente e superior a 85% na V2.
- Taxa de falsos positivos, com morador incorreto, inferior a 5%.
- Entrega de notificações superior a 95%.
- Tempo médio entre foto e notificação inferior a 30 segundos.

### Métricas de negócio

- MRR — Receita Recorrente Mensal: R$ X.
- Clientes ativos: 3 no piloto e 20 em 6 meses.
- Encomendas processadas por mês: 1.000 no piloto e 50.000 em 6 meses.
- Churn mensal inferior a 5%.
- LTV do cliente: R$ Y.
- CAC — Custo de Aquisição de Cliente: R$ Z.

### Métricas de adoção

- Tempo de integração inferior a 2 dias.
- Mais de 80% dos clientes concluem a integração.
- Mais de 50 requisições por cliente na sandbox.
- Mais de 100 visualizações mensais da documentação.

### Métricas de satisfação

- NPS do cliente desenvolvedor superior a 50.
- NPS do usuário final, o morador, superior a 60.
- Tempo de resposta do suporte inferior a 4 horas.
- CSAT do suporte superior a 4,5/5.

### Métricas de custo

- Custo por encomenda processada inferior a R$ 0,30.
- Custo de infraestrutura de aproximadamente R$ 500 por mês.
- Margem bruta superior a 70%.
- Payback do cliente inferior a 3 meses.

## Atividade 10: Plano de ação

### Roadmap de implementação

#### Semanas 1–2: Fundação da API

- Configurar o projeto com Node.js/Python e Express/FastAPI.
- Estruturar o banco de dados com PostgreSQL/MongoDB.
- Implementar autenticação com API Key.
- Criar endpoint de health check.
- Configurar logging e monitoramento.
- Criar documentação inicial com OpenAPI/Swagger.

#### Semanas 3–4: Core do produto — OCR e notificação

- Integrar com a Google Vision API para OCR.
- Implementar `POST /v1/encomendas`.
- Extrair dados da etiqueta.
- Integrar com WhatsApp usando Twilio ou Z-API.
- Criar o template inicial de mensagem.
- Implementar endpoints de consulta.
- Criar testes unitários.

#### Semana 5: Webhooks e integração

- Implementar o sistema de webhooks.
- Criar endpoint de registro de webhook.
- Implementar retry em caso de falha.
- Registrar logs de eventos.
- Criar coleção do Postman.
- Completar a documentação.

#### Semana 6: Piloto e validação

- Criar sandbox para testes.
- Integrar três clientes-piloto.
- Coletar feedback.
- Ajustar a performance.
- Fazer deploy em produção.
- Configurar monitoramento e alertas.

#### Pós-MVP — semanas 7–12

- Implementar matching fuzzy para nomes.
- Criar SDKs para Node.js, Python e PHP.
- Desenvolver dashboard do cliente.
- Implementar processamento assíncrono.
- Adicionar rate limiting avançado.
- Integrar sistemas condominiais.
- Expandir para 20 condomínios.

### Responsabilidades

- Backend Developer: uma pessoa, Node.js/Python.
- DevOps: dedicação parcial, AWS/GCP.
- Technical Writer: dedicação parcial, documentação.
- Product Manager: dedicação parcial.

### Infraestrutura estimada

- Cloud AWS/GCP: R$ 300–500 por mês.
- Google Vision API: R$ 0,10 por 1.000 leituras.
- WhatsApp API: R$ 0,10–0,50 por mensagem, dependendo do provedor.
- Banco de dados: R$ 100–200 por mês.

### Modelo de precificação inicial

| Plano | Preço | Limite |
|---|---:|---|
| **Starter** | R$ 99/mês | Até 500 encomendas |
| **Pro** | R$ 299/mês | Até 2.000 encomendas |
| **Enterprise** | Sob consulta | Acima de 2.000 encomendas |

- Custo adicional por encomenda: R$ 0,20.

---

# Canvas final do Lean Inception — API

## Visão

API de processamento de etiquetas de encomendas via OCR, com notificação via WhatsApp e integração com aplicativos condominiais.

## Personas

- Desenvolvedor de aplicativo condominial — cliente direto.
- Porteiro — usuário indireto via aplicativo.
- Morador — recebe a notificação pelo WhatsApp.
- Síndico — decisor de compra.

## Core da API

- `POST /v1/encomendas`: foto → OCR → registro → notificação.
- `GET /v1/encomendas`: consulta.
- Webhooks para eventos.
- API Key para autenticação.

## Canais de notificação

- WhatsApp como canal principal, sem necessidade de instalar aplicativo.
- Push notification via integração com aplicativos existentes.

## Integrações

- Aplicativos condominiais existentes via API/Webhooks.
- WhatsApp Business API para notificações.
- Sistemas de gestão condominial como possibilidade futura.

## Modelo de negócio

- SaaS, com assinatura mensal mais cobrança por uso.
- Planos Starter, Pro e Enterprise.
- Meta de margem bruta superior a 70%.

## Timeline

- MVP em 6 semanas.
- Três clientes-piloto.
- Expansão para 20 condomínios em 6 meses.

## Métricas-chave

- Encomendas processadas por mês.
- Precisão do OCR superior a 70%.
- Uptime superior a 99,9%.
- Churn inferior a 5%.

---

# Próximos passos imediatos

## Semana 1

- [ ] Definir a stack tecnológica: Node.js ou Python.
- [ ] Criar repositório no GitHub/GitLab.
- [ ] Configurar o ambiente de desenvolvimento.
- [ ] Escolher o provedor de OCR: Google Vision ou Tesseract.
- [ ] Escolher o provedor de WhatsApp: Twilio ou Z-API.

## Semana 2

- [ ] Implementar autenticação com API Key.
- [ ] Criar endpoint de health check.
- [ ] Estruturar o banco de dados.
- [ ] Testar OCR com fotos reais de etiquetas.

## Semana 3

- [ ] Implementar `POST /v1/encomendas`.
- [ ] Integrar WhatsApp.
- [ ] Criar template de mensagem.
- [ ] Testar o fluxo completo.

## Semana 4

- [ ] Implementar webhooks.
- [ ] Documentar a API com OpenAPI.
- [ ] Criar coleção do Postman.
- [ ] Preparar a sandbox.

## Semanas 5–6

- [ ] Recrutar três clientes-piloto.
- [ ] Coletar feedback.
- [ ] Ajustar a performance.
- [ ] Lançar em produção.

---

# Considerações finais

Este Lean Inception fornece um guia detalhado para desenvolver a API de Recebimento Inteligente de Encomendas, com foco em:

- Visão clara: API como serviço, e não aplicativo.
- Personas bem definidas: desenvolvedor, porteiro, morador e síndico.
- MVP enxuto: foto → OCR → registro → WhatsApp.
- Integração flexível: aplicativos existentes via API/Webhooks ou WhatsApp direto.
- Métricas técnicas e de negócio claras.
- Roadmap realista de 6 semanas para o MVP.

O principal diferencial do produto é a flexibilidade de integração: ele pode ser utilizado por aplicativos condominiais existentes ou diretamente via WhatsApp, sem exigir que o usuário final instale outro aplicativo.
