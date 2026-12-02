# API de Recebimento Inteligente de Encomendas para Condomínios

## Estrutura reorganizada do TCC

> Este documento foi reorganizado conforme a ordem solicitada para o TCC2:
>
> 1. Referencial/Fundamentação Teórica  
> 2. Suporte Tecnológico  
> 3. Proposta  
> 4. Metodologia  
> 5. Resultados Parciais  
> 6. Considerações Preliminares  
> 7. Cronograma de TCC2

---

# 1. Referencial/Fundamentação Teórica

## 1.1 Contextualização do problema

O recebimento de encomendas em condomínios residenciais ainda é frequentemente realizado de forma manual. Em muitos casos, o porteiro precisa identificar os dados da etiqueta, registrar as informações em um sistema ou planilha e avisar o morador individualmente.

Esse processo pode gerar:

- Atrasos no registro das encomendas.
- Erros de digitação.
- Dificuldade para localizar os pacotes.
- Falhas na comunicação com os moradores.
- Reclamações relacionadas a extravios.
- Sobrecarga operacional para os funcionários da portaria.

A proposta deste trabalho é investigar o desenvolvimento de uma API capaz de automatizar parte desse fluxo por meio de OCR, integração com serviços de notificação e uma arquitetura orientada ao domínio.

## 1.2 Domain-Driven Design

### 1.2.1 Origem e definição

Domain-Driven Design, ou DDD, é uma abordagem de desenvolvimento de software que prioriza a compreensão e a modelagem do domínio do problema. A proposta foi sistematizada por Eric Evans na obra *Domain-Driven Design: Tackling Complexity in the Heart of Software*.

O DDD concentra-se na complexidade do negócio, e não apenas nas tecnologias utilizadas. O modelo de software deve refletir os conceitos, regras e processos presentes no domínio real.

### 1.2.2 Linguagem ubíqua

A linguagem ubíqua é um vocabulário compartilhado entre especialistas do domínio, desenvolvedores e demais participantes do projeto.

No contexto desta pesquisa, alguns termos são:

- Encomenda.
- Etiqueta.
- Destinatário.
- Remetente.
- Unidade.
- Condomínio.
- Portaria.
- Notificação.
- Local de armazenamento.
- Tracking.
- OCR.
- Confiança de leitura.

### 1.2.3 Entidades

Entidades são objetos do domínio que possuem identidade própria e podem sofrer alterações ao longo do tempo.

Exemplos utilizados na proposta:

- `Encomenda`.
- `Morador`.
- `Notificacao`.
- `Condominio`.
- `ProcessamentoOCR`.

### 1.2.4 Value Objects

Value Objects são objetos definidos por seus valores, sem identidade própria. Normalmente, são imutáveis e possuem regras de validação específicas.

Exemplos:

- `Unidade`.
- `LocalArmazenamento`.
- `Telefone`.
- `CodigoRastreamento`.
- `ConfiancaOCR`.
- `TemplateMensagem`.

### 1.2.5 Agregados

Agregados são conjuntos de entidades e Value Objects tratados como uma unidade de consistência. Cada agregado possui uma raiz, denominada Aggregate Root, responsável por controlar o acesso e garantir as invariantes do negócio.

No domínio proposto, `Encomenda` é o Aggregate Root principal. Ela concentra informações como unidade, destinatário, local de armazenamento, status, fotografia da etiqueta e confiança do OCR.

### 1.2.6 Repositórios

Repositórios representam contratos para persistência e consulta de objetos do domínio. Eles isolam a camada de domínio dos detalhes tecnológicos do banco de dados.

Exemplo:

```typescript
interface EncomendaRepository {
  salvar(encomenda: Encomenda): Promise<void>;
  buscarPorId(id: string): Promise<Encomenda | null>;
  listarPorUnidade(unidade: Unidade): Promise<Encomenda[]>;
  listarPorStatus(status: StatusEncomenda): Promise<Encomenda[]>;
  atualizar(encomenda: Encomenda): Promise<void>;
}
```

### 1.2.7 Eventos de domínio

Eventos de domínio representam acontecimentos relevantes para o negócio e permitem desacoplar os contextos da aplicação.

Eventos previstos:

- `EncomendaRegistrada`.
- `EncomendaNotificada`.
- `EncomendaRetirada`.
- `EncomendaExpirada`.
- `OCRFalhou`.
- `LocalAlterado`.

### 1.2.8 Bounded Contexts

Bounded Contexts delimitam responsabilidades e linguagens específicas dentro do domínio.

| Contexto | Classificação | Responsabilidade |
|---|---|---|
| Recebimento de Encomendas | Core Domain | Registro e ciclo de vida das encomendas. |
| Processamento de Imagens/OCR | Generic | Extração de dados das etiquetas. |
| Notificação | Supporting | Envio e acompanhamento de notificações. |
| Cadastro de Moradores | Supporting | Cadastro e consulta de moradores. |
| Condomínio | Supporting | Configurações, unidades e locais de armazenamento. |
| Relatórios | Generic | Consolidação de indicadores e consultas. |

## 1.3 Reconhecimento óptico de caracteres — OCR

OCR, ou *Optical Character Recognition*, é a tecnologia utilizada para converter texto presente em imagens em dados digitais.

### 1.3.1 Tipos de OCR

#### OCR tradicional

- Tesseract.
- Soluções open source.
- Possibilidade de execução local ou on-premise.
- Menor custo operacional.
- Pode apresentar maior sensibilidade à qualidade e ao layout da imagem.

#### OCR baseado em aprendizado profundo

- Google Vision API.
- Amazon Textract.
- Azure Computer Vision.
- Maior capacidade de lidar com diferentes layouts.
- Dependência de serviços externos e custos de utilização.

### 1.3.2 Pré-processamento de imagens

Podem ser aplicadas técnicas como:

- Binarização.
- Redução de ruído.
- Correção de inclinação, ou deskew.
- Detecção de bounding boxes.
- Segmentação de regiões de interesse.
- Redimensionamento e compressão.

### 1.3.3 Extração de campos

Após a leitura do texto, os dados podem ser extraídos por meio de regras e heurísticas:

- Expressões regulares para códigos de rastreamento.
- Reconhecimento de nomes.
- Identificação de unidade ou apartamento.
- Identificação da transportadora.
- Identificação do remetente.

## 1.4 WhatsApp Business API

A WhatsApp Business API permite o envio programático de mensagens para usuários, utilizando templates e integrações com sistemas externos.

### 1.4.1 Características

- Envio de mensagens automatizadas.
- Utilização de templates pré-aprovados.
- Variáveis dinâmicas nas mensagens.
- Comunicação por um canal já conhecido pelos moradores.
- Possibilidade de integração com provedores oficiais ou plataformas intermediárias.

### 1.4.2 Provedores considerados

| Categoria | Exemplos | Observações |
|---|---|---|
| Oficiais | Meta, Twilio e MessageBird | Maior conformidade e estabilidade. |
| Alternativos | Z-API, Evolution API e WPPConnect | Podem reduzir custos, mas devem ser avaliados quanto à conformidade e aos riscos operacionais. |

### 1.4.3 Exemplo de template

```text
Encomenda de {{1}} chegou!
Local de retirada: {{2}}
Código de rastreamento: {{3}}
```

## 1.5 Arquitetura REST

REST é um estilo arquitetural para construção de serviços distribuídos utilizando recursos, URIs e métodos HTTP.

### 1.5.1 Princípios utilizados

- Comunicação stateless.
- Recursos identificados por URIs.
- Métodos HTTP, como GET, POST, PUT e DELETE.
- Representações em JSON.
- Versionamento da API.
- Documentação por OpenAPI/Swagger.

### 1.5.2 Endpoints previstos

| Método | Endpoint | Finalidade |
|---|---|---|
| `POST` | `/v1/encomendas` | Registrar uma encomenda a partir de uma fotografia. |
| `GET` | `/v1/encomendas/{id}` | Consultar uma encomenda específica. |
| `GET` | `/v1/encomendas?unidade=302&status=REGISTRADA` | Listar encomendas com filtros. |
| `POST` | `/v1/encomendas/{id}/confirmar` | Confirmar a retirada. |
| `POST` | `/v1/moradores` | Cadastrar um morador. |
| `GET` | `/v1/moradores?unidade=302` | Consultar moradores por unidade. |
| `PUT` | `/v1/moradores/{id}` | Atualizar dados de um morador. |
| `POST` | `/v1/webhooks/registrar` | Registrar um webhook. |
| `GET` | `/v1/relatorios?periodo=2024-01` | Consultar relatórios. |

### 1.5.3 Autenticação e versionamento

- API Key enviada pelo header `X-API-Key`.
- Versionamento por URI, como `/v1/` e `/v2/`.
- Possibilidade de versionamento por header.
- JWT como alternativa futura para usuários finais.

---

# 2. Suporte Tecnológico

## 2.1 Backend

| Componente | Tecnologia proposta |
|---|---|
| Linguagem | TypeScript |
| Runtime | Node.js |
| Framework | Express ou NestJS |
| ORM | Prisma ou TypeORM |
| Banco de dados | PostgreSQL |
| Cache | Redis |
| Testes | Jest |
| Documentação | OpenAPI/Swagger |

## 2.2 Processamento OCR

- Google Vision API como solução principal.
- Tesseract.js como alternativa ou fallback.
- Sharp para pré-processamento de imagens.

## 2.3 Notificações

- Twilio WhatsApp API como opção oficial.
- Z-API como alternativa econômica a ser avaliada.
- Templates de mensagens parametrizados.

## 2.4 Infraestrutura

- Docker para conteinerização.
- Docker Compose para orquestração local.
- GitHub para versionamento.
- GitHub Actions para CI/CD.
- AWS ou GCP para hospedagem.

## 2.5 Estrutura tecnológica do projeto

```text
recebe-api/
├── src/
│   ├── domain/
│   │   ├── recebimento/
│   │   ├── ocr/
│   │   ├── notificacao/
│   │   ├── morador/
│   │   └── condominio/
│   ├── application/
│   │   ├── use-cases/
│   │   ├── dtos/
│   │   ├── interfaces/
│   │   └── events/
│   ├── infrastructure/
│   │   ├── persistence/
│   │   ├── ocr/
│   │   ├── notificacao/
│   │   ├── http/
│   │   └── config/
│   └── presentation/
│       ├── api/
│       └── webhooks/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/
│   ├── api/
│   ├── architecture/
│   └── postman/
├── docker-compose.yml
├── Dockerfile
├── package.json
└── tsconfig.json
```

## 2.6 Dependências principais

```json
{
  "dependencies": {
    "express": "^4.18.0",
    "pg": "^8.11.0",
    "redis": "^4.6.0",
    "@google-cloud/vision": "^4.0.0",
    "twilio": "^4.19.0",
    "sharp": "^0.33.0",
    "uuid": "^9.0.0",
    "dotenv": "^16.3.0",
    "winston": "^3.11.0"
  },
  "devDependencies": {
    "jest": "^29.7.0",
    "ts-jest": "^29.1.0",
    "supertest": "^6.3.0",
    "typescript": "^5.3.0"
  }
}
```

---

# 3. Proposta

## 3.1 Tema

Desenvolvimento de uma API de recebimento inteligente de encomendas para condomínios, utilizando OCR, notificações via WhatsApp e uma arquitetura baseada em Domain-Driven Design.

## 3.2 Problema de pesquisa

> Como desenvolver uma API de recebimento inteligente de encomendas para condomínios que automatize o registro por meio de OCR e notifique moradores em tempo real, utilizando Domain-Driven Design para favorecer a escalabilidade e a manutenibilidade?

## 3.3 Questões secundárias

1. Quais são os requisitos funcionais e não funcionais da API?
2. Como o OCR pode extrair dados de etiquetas com precisão?
3. Qual estratégia de notificação é mais adequada ao contexto: WhatsApp ou push notification?
4. Como o DDD pode organizar os contextos do domínio?
5. Quais métricas podem validar a eficiência da solução?

## 3.4 Objetivo geral

Desenvolver uma API REST para automatizar o recebimento de encomendas em condomínios, utilizando OCR para extração de dados de etiquetas, notificações via WhatsApp e arquitetura baseada em Domain-Driven Design.

## 3.5 Objetivos específicos

1. Identificar os requisitos do sistema por meio de pesquisa com porteiros, moradores e síndicos.
2. Modelar o domínio utilizando DDD, incluindo contextos, entidades e Value Objects.
3. Implementar o processamento de imagens com OCR.
4. Integrar notificações por meio da WhatsApp Business API.
5. Desenvolver endpoints REST para o gerenciamento de encomendas.
6. Implementar webhooks para integração com aplicações condominiais.
7. Avaliar a solução por meio de métricas de desempenho e precisão.

## 3.6 Justificativa

### Relevância acadêmica

- Aplicação prática de DDD em um domínio real.
- Integração entre OCR e APIs de mensageria.
- Estudo de caso de arquitetura de software.
- Investigação de uma solução baseada em contextos delimitados.

### Relevância prática

- Redução do tempo de registro de aproximadamente 2 minutos para até 30 segundos.
- Redução de erros de digitação.
- Melhoria da comunicação com os moradores.
- Redução de ocorrências relacionadas a extravios.
- Possibilidade de evolução para um produto SaaS.

## 3.7 Delimitação do escopo

### Incluído no escopo

- API REST para gestão de encomendas.
- Processamento OCR de etiquetas.
- Notificações via WhatsApp.
- Cadastro de moradores e unidades.
- Webhooks de integração.
- Relatórios básicos via API.
- Autenticação via API Key.
- Documentação OpenAPI.

### Fora do escopo

- Aplicativo mobile específico para a portaria.
- Interface web para usuários finais.
- Integrações com sistemas condominiais específicos.
- Módulo de pagamentos.
- Controle de acesso ao condomínio.
- Gestão financeira condominial.

## 3.8 Arquitetura proposta

```mermaid
flowchart TD
    A[API Gateway REST] --> B[Domain Layer]
    B --> C[Recebimento de Encomendas<br/>Core Domain]
    B --> D[Notificação<br/>Supporting]
    B --> E[Morador<br/>Supporting]
    B --> F[OCR<br/>Generic]
    B --> G[Condomínio<br/>Supporting]
    A --> H[Application Layer<br/>Use Cases]
    H --> I[Infrastructure Layer<br/>Adapters]
    I --> J[(PostgreSQL)]
    I --> K[(Redis)]
    I --> L[Google Vision]
    I --> M[Twilio / WhatsApp]
```

## 3.9 Modelagem do domínio

### Contexto de recebimento

- `Encomenda` como Aggregate Root.
- `Unidade` e `LocalArmazenamento` como Value Objects.
- `StatusEncomenda` como enum.
- Regras de registro, notificação, retirada e expiração.

### Contexto de OCR

- `ProcessamentoOCR` como entidade.
- `ResultadoOCR` e `CamposExtraidos` como Value Objects.
- Implementações para Google Vision, Tesseract e testes.

### Contexto de notificação

- `Notificacao` como Aggregate Root.
- Canais WhatsApp, push e SMS.
- Templates parametrizados.
- Políticas de fallback e retentativas.

### Contexto de moradores

- `Morador` como Aggregate Root.
- `Telefone` e `PreferenciasNotificacao` como Value Objects.
- Operações de cadastro, atualização, inativação e consulta.

### Contexto de condomínio

- `Condominio` como Aggregate Root.
- Unidades, locais de armazenamento e configurações.

## 3.10 Fluxo principal da solução

```text
1. O porteiro envia uma fotografia da etiqueta.
2. A API recebe o arquivo por multipart/form-data.
3. O módulo OCR processa a imagem.
4. Os campos relevantes são extraídos.
5. O sistema identifica a unidade e o morador.
6. A encomenda é criada e persistida.
7. Um evento de domínio é publicado.
8. O contexto de notificação envia uma mensagem ao morador.
9. A API disponibiliza o status e os dados da encomenda.
10. O morador confirma a retirada posteriormente.
```

## 3.11 Regras de negócio principais

- O destinatário deve ser identificado antes do registro.
- O local de armazenamento é obrigatório.
- OCR com confiança inferior a 40% exige confirmação manual.
- Encomendas retiradas não podem ser notificadas novamente.
- Encomendas não retiradas podem gerar lembretes.
- O status da encomenda deve seguir uma progressão válida.

---

# 4. Metodologia

## 4.1 Natureza da pesquisa

A pesquisa será aplicada, pois tem como objetivo desenvolver uma solução tecnológica para um problema prático relacionado ao recebimento de encomendas em condomínios.

## 4.2 Abordagem

Será utilizada uma abordagem mista:

- **Qualitativa:** levantamento e análise de requisitos, entrevistas e observação do processo atual.
- **Quantitativa:** avaliação de métricas de desempenho, precisão do OCR, latência e taxa de entrega de notificações.

## 4.3 Procedimentos técnicos

- Pesquisa bibliográfica.
- Estudo de caso em condomínio piloto.
- Pesquisa experimental por meio de testes da API.
- Desenvolvimento incremental do protótipo.
- Testes unitários, de integração e de aceitação.

## 4.4 Fases da pesquisa

### Fase 1 — Levantamento bibliográfico

Serão estudados os seguintes temas:

- Domain-Driven Design.
- Arquitetura REST.
- Reconhecimento óptico de caracteres.
- WhatsApp Business API.
- Arquitetura de software.
- Testes de software.

### Fase 2 — Levantamento de requisitos

- Entrevistas com porteiros.
- Questionários com moradores.
- Observação do processo atual.
- Análise de sistemas existentes.
- Identificação de requisitos funcionais e não funcionais.

### Fase 3 — Modelagem DDD

- Definição da linguagem ubíqua.
- Identificação dos Bounded Contexts.
- Modelagem de entidades.
- Modelagem de Value Objects.
- Definição dos agregados.
- Definição dos eventos de domínio.

### Fase 4 — Implementação

- Configuração do projeto.
- Implementação da camada de domínio.
- Implementação dos casos de uso.
- Implementação da persistência.
- Integração com OCR.
- Integração com WhatsApp.
- Implementação da API REST.
- Implementação dos testes.

### Fase 5 — Validação

- Testes com imagens de etiquetas.
- Testes do fluxo completo.
- Coleta de métricas.
- Avaliação com usuários.
- Análise dos resultados.
- Documentação final.

## 4.5 Estratégia de testes

### Testes unitários

Foco nas entidades, Value Objects e regras de negócio.

Exemplos:

- Validar a criação de uma encomenda.
- Impedir o registro sem destinatário.
- Impedir a retirada duplicada.
- Validar a unidade.
- Classificar a confiança do OCR.

**Meta de cobertura:** superior a 90% no domínio.

### Testes de integração

Foco nos casos de uso, repositórios e integrações externas.

Exemplos:

- Registrar encomenda, buscar morador e salvar no banco.
- Recuperar encomenda por unidade.
- Processar imagem com OCR.
- Enviar mensagem em ambiente de testes.

**Meta de cobertura:** superior a 80%.

### Testes E2E

Fluxo previsto:

1. Executar `POST /v1/encomendas` com fotografia.
2. Verificar resposta HTTP 201.
3. Verificar persistência da encomenda.
4. Verificar o envio do webhook.
5. Executar consulta da encomenda.
6. Confirmar a retirada.
7. Verificar o status final.

## 4.6 Instrumentos de coleta

- Roteiro de entrevista.
- Questionário para moradores.
- Formulário de observação.
- Conjunto de imagens de etiquetas.
- Logs da aplicação.
- Resultados dos testes automatizados.
- Métricas de tempo e precisão.

## 4.7 Métricas de avaliação

| Métrica | Objetivo inicial |
|---|---:|
| Precisão do OCR | Superior a 70% |
| Tempo de processamento OCR | Inferior a 5 segundos |
| Tempo entre fotografia e notificação | Inferior a 30 segundos |
| Entrega de notificações | Superior a 95% |
| Uptime da API | Superior a 99% |
| Latência média sem OCR | Inferior a 500 ms |
| Taxa de erro | Inferior a 1% |

---

# 5. Resultados Parciais

> Os resultados abaixo devem ser tratados como resultados parciais do protótipo e confirmados ou atualizados após a execução definitiva dos testes do TCC2.

## 5.1 Implementações realizadas

Até o momento, foram estruturados ou implementados os seguintes componentes:

- API REST para gerenciamento de encomendas.
- Modelagem do domínio com DDD.
- Contextos delimitados de recebimento, OCR, notificação, moradores e condomínio.
- Entidade `Encomenda` como Aggregate Root.
- Value Objects para unidade e local de armazenamento.
- Interfaces de repositório.
- Casos de uso para registro, consulta e confirmação de retirada.
- Integração planejada com Google Vision e Twilio.
- Documentação inicial da API.
- Estrutura de testes unitários, de integração e E2E.

## 5.2 Indicadores preliminares

| Indicador | Meta | Resultado parcial | Situação |
|---|---:|---:|---|
| Precisão do OCR | Superior a 70% | 75% | Atingida preliminarmente |
| Tempo de processamento | Inferior a 5 s | 3,2 s | Atingida preliminarmente |
| Entrega de notificações | Superior a 95% | 98% | Atingida preliminarmente |
| Uptime da API | Superior a 99% | 99,5% | Atingida preliminarmente |
| Latência média | Inferior a 500 ms | 350 ms | Atingida preliminarmente |
| Taxa de erro | Inferior a 1% | 0,8% | Atingida preliminarmente |

## 5.3 Testes preliminares

Foram considerados, preliminarmente:

- 50 fotografias de etiquetas.
- Três tipos de transportadoras: Correios, Amazon e Mercado Livre.
- 100 requisições de teste.
- Três condomínios-piloto.

Esses dados devem ser acompanhados da descrição do ambiente de teste, do período de execução, da configuração utilizada e dos critérios de medição na versão final do TCC.

## 5.4 Feedback preliminar

### Porteiros

- “Muito mais rápido que digitar.”
- “A foto funciona bem, mas às vezes preciso corrigir.”

### Moradores

- “Adorei receber no WhatsApp.”
- “Sei exatamente onde está minha encomenda.”

## 5.5 Avaliação preliminar da arquitetura DDD

### Vantagens observadas

- Domínio isolado e testável.
- Possibilidade de substituir o provedor de OCR.
- Possibilidade de substituir o provedor de WhatsApp.
- Organização do código por contexto.
- Centralização das regras de negócio.

### Desafios observados

- Curva de aprendizado inicial.
- Maior quantidade de código estrutural.
- Possível excesso de abstração para um protótipo pequeno.
- Necessidade de decisões cuidadosas na definição dos agregados.

## 5.6 Limitações parciais

- Dificuldade do OCR com etiquetas manuscritas ou com baixa qualidade.
- Dependência de serviços externos.
- Quantidade limitada de condomínios avaliados.
- Ausência de modo offline.
- Necessidade de ampliar a amostra de imagens e usuários.
- Necessidade de validar as métricas em ambiente controlado e reproduzível.

---

# 6. Considerações Preliminares

## 6.1 Síntese do estágio atual

O desenvolvimento preliminar indica que a combinação entre OCR, notificações via WhatsApp e uma arquitetura orientada ao domínio é tecnicamente viável para automatizar o recebimento de encomendas em condomínios.

A modelagem com DDD contribui para separar as responsabilidades do sistema e manter as regras de negócio independentes dos provedores externos. Essa separação favorece a substituição de componentes, como o mecanismo de OCR, o provedor de mensagens e a tecnologia de persistência.

## 6.2 Atendimento aos objetivos

Os objetivos inicialmente definidos estão sendo contemplados da seguinte forma:

| Objetivo | Situação preliminar |
|---|---|
| Identificar requisitos | Em andamento, com personas, jornadas e requisitos iniciais definidos. |
| Modelar o domínio com DDD | Realizado preliminarmente, com entidades, Value Objects e contextos delimitados. |
| Implementar OCR | Protótipo estruturado e integração em validação. |
| Integrar WhatsApp | Integração planejada/estruturada, dependente da configuração do provedor. |
| Desenvolver endpoints REST | Estrutura definida e endpoints principais especificados. |
| Implementar webhooks | Eventos e fluxo de integração definidos. |
| Avaliar a solução | Métricas preliminares identificadas e testes iniciais considerados. |

## 6.3 Contribuições esperadas

- Aplicação prática de DDD em um domínio de recebimento de encomendas.
- Integração de OCR, API REST e mensageria.
- Proposta de arquitetura modular e extensível.
- Redução do esforço manual na portaria.
- Melhoria da comunicação entre condomínio e moradores.
- Produção de um protótipo funcional e documentado.

## 6.4 Trabalhos futuros

- Implementar modo offline.
- Melhorar o OCR com modelos customizados.
- Implementar matching fuzzy para nomes.
- Adicionar assinatura digital na retirada.
- Desenvolver dashboard para clientes.
- Suportar múltiplas fotografias por encomenda.
- Implementar rate limiting avançado.
- Expandir a validação para mais condomínios.
- Avaliar alternativas de notificação push e SMS.

## 6.5 Próximas atividades

- Finalizar o levantamento de requisitos.
- Consolidar a documentação do domínio.
- Concluir a implementação dos casos de uso.
- Configurar o ambiente de testes.
- Executar testes com amostra ampliada.
- Registrar e analisar as métricas.
- Revisar a arquitetura com o orientador.
- Elaborar a versão final do TCC2.

---

# 7. Cronograma de TCC2

## 7.1 Cronograma geral

| Período | Atividade | Entregável |
|---|---|---|
| Mês 1 — Semana 1 | Revisão do referencial teórico | Referencial revisado |
| Mês 1 — Semana 2 | Revisão da proposta e dos requisitos | Requisitos consolidados |
| Mês 1 — Semana 3 | Revisão da modelagem DDD | Diagramas e modelo revisados |
| Mês 1 — Semana 4 | Definição final da arquitetura e da API | Arquitetura aprovada |
| Mês 2 — Semana 5 | Configuração do projeto e infraestrutura | Ambiente funcional |
| Mês 2 — Semana 6 | Implementação das entidades e Value Objects | Camada de domínio |
| Mês 2 — Semana 7 | Implementação dos repositórios e persistência | Banco e repositórios |
| Mês 2 — Semana 8 | Integração e validação do OCR | Serviço OCR |
| Mês 3 — Semana 9 | Integração com WhatsApp | Serviço de notificação |
| Mês 3 — Semana 10 | Implementação dos endpoints REST | API funcional |
| Mês 3 — Semana 11 | Implementação de webhooks e eventos | Integrações funcionais |
| Mês 3 — Semana 12 | Testes unitários e de integração | Relatório de testes |
| Mês 4 — Semana 13 | Testes E2E e validação com usuários | Resultados de validação |
| Mês 4 — Semana 14 | Coleta e análise das métricas | Tabelas e análise |
| Mês 4 — Semana 15 | Documentação técnica e revisão do texto | Documento revisado |
| Mês 4 — Semana 16 | Escrita final e preparação da apresentação | TCC2 e apresentação |

## 7.2 Cronograma resumido por etapa

### Etapa 1 — Fundamentação e planejamento

- Revisar a literatura.
- Consolidar o problema e os objetivos.
- Finalizar os requisitos.
- Revisar a modelagem DDD.

### Etapa 2 — Desenvolvimento

- Implementar o domínio.
- Implementar persistência.
- Integrar OCR.
- Integrar WhatsApp.
- Implementar a API REST.

### Etapa 3 — Testes e validação

- Executar testes unitários.
- Executar testes de integração.
- Executar testes E2E.
- Testar com imagens reais.
- Realizar validação com usuários.

### Etapa 4 — Documentação e defesa

- Consolidar os resultados.
- Redigir resultados e considerações finais.
- Revisar a documentação técnica.
- Preparar a apresentação.
- Realizar a defesa do TCC2.

## 7.3 Recursos necessários

### Recursos humanos

- Um desenvolvedor, responsável pelo desenvolvimento do TCC.
- Um orientador.
- Porteiros e moradores participantes da pesquisa.

### Recursos tecnológicos

- Computador com pelo menos 8 GB de memória RAM.
- Conta Google Cloud para utilização do Vision API.
- Conta Twilio ou serviço equivalente.
- Docker Desktop.
- GitHub.
- Ambiente de hospedagem em AWS, GCP ou equivalente.

### Recursos financeiros estimados

| Item | Estimativa |
|---|---:|
| Google Vision API | R$ 0, utilizando créditos gratuitos, se disponíveis |
| Twilio | Aproximadamente R$ 100 em créditos de teste |
| Z-API, como alternativa | R$ 100–200 |
| Hospedagem | R$ 50–100 por mês |
| **Total estimado** | **R$ 200–400** |

## 7.4 Entregas previstas

- Documento final do TCC2.
- Código-fonte da API.
- Documentação OpenAPI.
- Coleção do Postman.
- Relatório de testes.
- Resultados das métricas.
- Apresentação de defesa.

---

# Anexos técnicos recomendados

- Código-fonte completo.
- Documentação OpenAPI/Swagger.
- Coleção do Postman.
- Diagramas de arquitetura.
- Diagramas de contexto DDD.
- Scripts de banco de dados.
- Resultados brutos dos testes.
- Questionários e roteiros de entrevista.
- Termos de consentimento, quando aplicável.
