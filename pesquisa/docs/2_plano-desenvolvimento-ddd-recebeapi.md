# Plano de Desenvolvimento com DDD

## API de Recebimento Inteligente de Encomendas para Condomínios

> Documento convertido e estruturado a partir do arquivo original.

## Sumário

1. [Fundamentação DDD](#fundamentação-ddd)
2. [Arquitetura DDD](#visão-geral-da-arquitetura-ddd)
3. [Contextos delimitados](#contextos-delimitados-detalhados)
4. [Mapa de integrações](#mapa-de-contextos-e-integrações)
5. [Estrutura de pastas](#estrutura-de-pastas-ddd)
6. [Exemplos de código](#exemplos-de-código-ddd)
7. [Eventos e integrações](#eventos-e-integração-entre-contextos)
8. [Banco de dados](#banco-de-dados-ddd)
9. [Plano de sprints](#plano-de-sprints-ddd)
10. [Testes](#validações-e-testes-ddd)
11. [Checklist](#checklist-final-ddd)

---

# Fundamentação DDD

## Por que DDD para esta API?

### Complexidade de domínio

O fluxo de encomendas envolve regras de negócio complexas:

- Identificação de moradores por OCR, que pode ser incerta.
- Políticas de notificação, incluindo canais, templates e horários.
- Ciclo de vida da encomenda: registrada → notificada → retirada.
- Regras de armazenamento, como locais e capacidade.

### Linguagem ubíqua

Os principais termos do domínio são:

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

### Múltiplos contextos

Os contextos se comunicam, mas permanecem independentes:

- Recebimento de encomendas.
- Processamento de imagens — OCR.
- Notificações.
- Cadastro de moradores.
- Relatórios.
- Condomínio.

---

# Visão geral da arquitetura DDD

## Mapa de contextos delimitados

```mermaid
flowchart TD
    A[Recebimento de Encomendas<br/>Core Domain] -->|Evento| B[Notificação<br/>Supporting]
    A --> C[Processamento de Imagens / OCR<br/>Generic]
    A --> D[Cadastro de Moradores<br/>Supporting]
    B --> E[Relatórios<br/>Generic]
    D --> F[Condomínio<br/>Supporting]
```

### Classificação dos contextos

| Classificação | Contextos | Papel |
|---|---|---|
| **Core Domain** | Recebimento de Encomendas | Diferencial competitivo do produto. |
| **Supporting** | Notificação, Cadastro de Moradores e Condomínio | Suportam o domínio principal. |
| **Generic** | OCR e Relatórios | Podem ser terceirizados ou substituídos por soluções prontas. |

---

# Contextos delimitados detalhados

## 1. Recebimento de Encomendas — Core Domain

### Linguagem ubíqua

- **Encomenda:** pacote recebido na portaria.
- **Etiqueta:** dados impressos no pacote.
- **Registro:** ato de cadastrar a encomenda no sistema.
- **Local de armazenamento:** local onde o pacote foi guardado.
- **Retirada:** ato de o morador pegar a encomenda.
- **Tracking:** código de rastreamento da transportadora.

### Entidade Encomenda — Aggregate Root

#### Atributos

| Atributo | Tipo/descrição |
|---|---|
| `id` | `EncomendaId` — UUID. |
| `unidade` | `Unidade` — bloco e apartamento. |
| `destinatario` | `NomeMorador`. |
| `remetente` | `NomeRemetente`. |
| `tracking` | `CodigoRastreamento`, opcional. |
| `localArmazenamento` | `LocalArmazenamento`. |
| `status` | `StatusEncomenda`. |
| `fotoEtiqueta` | `URLFoto`. |
| `dataRegistro` | `DateTime`. |
| `dataRetirada` | `DateTime`, opcional. |
| `confiancaOCR` | `Percentual`, entre 0 e 100. |

#### Métodos

- `registrar()`.
- `notificar()`.
- `confirmarRetirada()`.
- `expirar()`.
- `atualizarLocal(LocalArmazenamento)`.

### Value Objects

#### Unidade

- `bloco: string`, por exemplo, `B`.
- `apartamento: string`, por exemplo, `302`.
- `equals(other: Unidade): boolean`.

#### LocalArmazenamento

- `area: string`, por exemplo, `Portaria`.
- `identificador: string`, por exemplo, `Armário 3`.
- `equals(other: LocalArmazenamento): boolean`.

#### CodigoRastreamento

- `valor: string`.
- `transportadora: string`, por exemplo, `Correios`.
- `isValid(): boolean`.

#### ConfiancaOCR

- `valor: number`, entre 0 e 100.
- `isValid(): boolean`.
- `isAlta(): boolean`, quando o valor é maior ou igual a 70.
- `isMedia(): boolean`, quando o valor está entre 40 e 69.
- `isBaixa(): boolean`, quando o valor é inferior a 40.

### Status da encomenda

- `REGISTRADA`.
- `NOTIFICADA`.
- `EM_ESPERA`.
- `RETIRADA`.
- `EXPIRADA`.
- `EXTRAVIADA`.

### Regras de negócio — invariantes

1. Uma encomenda só pode ser registrada se houver destinatário identificado, ou seja, um morador cadastrado.
2. O local de armazenamento é obrigatório.
3. Confiança de OCR inferior a 40% exige confirmação manual.
4. Uma encomenda retirada não pode ser notificada novamente.
5. Encomendas não retiradas geram lembrete após 24 horas e expiram após 48 horas, conforme a configuração.
6. O status só pode avançar; não pode retroceder.
7. Múltiplas encomendas para a mesma unidade podem ser agrupadas.

### Eventos de domínio

- `EncomendaRegistrada(encomendaId, unidade, dataHora)`.
- `EncomendaNotificada(encomendaId, canal, dataHora)`.
- `EncomendaRetirada(encomendaId, dataHora, assinatura)`.
- `EncomendaExpirada(encomendaId, dataExpiracao)`.
- `OCRFalhou(encomendaId, motivo, precisaIntervencao)`.
- `LocalAlterado(encomendaId, localAntigo, localNovo)`.

### Exceções de domínio

- `DestinatarioNaoEncontradoException`.
- `LocalArmazenamentoInvalidoException`.
- `EncomendaJaRetiradaException`.
- `StatusInvalidoException`.
- `OCRInvalidoException`.

## 2. Processamento de Imagens — OCR

**Classificação:** Generic.

### Linguagem ubíqua

- **Imagem:** foto da etiqueta enviada pelo porteiro.
- **Processamento:** ato de extrair texto da imagem.
- **Leitura:** dados extraídos, ou texto bruto.
- **Confiança:** grau de certeza da leitura.
- **Bounding box:** área da imagem onde o texto foi encontrado.

### Entidade ProcessamentoOCR — Aggregate Root

| Atributo | Tipo/descrição |
|---|---|
| `id` | `ProcessamentoId` — UUID. |
| `imagemOriginal` | `URLImagem`. |
| `imagemProcessada` | `URLImagem` com bounding boxes. |
| `textoExtraido` | `string`. |
| `confiancaGeral` | `number`, entre 0 e 100. |
| `dataProcessamento` | `DateTime`. |
| `status` | `StatusProcessamento`. |

### Métodos

- `processar()`.
- `extrairDados()`.
- `validarLeitura()`.
- `reprocessar()`.

### Value Objects

#### ResultadoLeitura

- `textoBruto: string`.
- `camposIdentificados: Map<string, string>`.
- `confiancaPorCampo: Map<string, number>`.

#### CamposExtraidos

- `destinatario: string`, opcional.
- `remetente: string`, opcional.
- `tracking: string`, opcional.
- `unidade: string`, opcional.
- `transportadora: string`, opcional.

### Serviço de domínio: OCR Engine

```typescript
interface OCREngine {
  processar(imagem: Imagem): ResultadoLeitura;
  extrairCampos(texto: string): CamposExtraidos;
}
```

### Implementações

- `GoogleVisionOCR` — produção.
- `TesseractOCR` — fallback ou ambiente on-premise.
- `MockOCR` — testes.

### Eventos

- `OCRProcessado(processamentoId, confianca, camposExtraidos)`.
- `OCRFalhou(processamentoId, motivo)`.
- `OCRInvalido(processamentoId, precisaIntervencaoManual)`.

### Políticas

- Confiança inferior a 40%: exigir confirmação ou correção manual dos dados necessários.
- Confiança maior ou igual a 40%: pode prosseguir sem confirmação se os dados forem suficientes, consistentes com as demais fontes e validados pelo cadastro.
- Divergência relevante entre o código, o OCR e o cadastro exige confirmação independentemente do valor de confiança.
- O indicador usado pelo domínio é normalizado para a escala de 0 a 100; a escala não representa probabilidade de acerto sem calibração.

## 3. Notificação — Supporting

### Linguagem ubíqua

- **Notificação:** mensagem enviada ao morador.
- **Canal:** meio de envio, como WhatsApp, push ou SMS.
- **Template:** modelo de mensagem.
- **Entrega:** confirmação de recebimento.
- **Lembrete:** notificação de não retirada.

### Entidade Notificacao — Aggregate Root

| Atributo | Tipo/descrição |
|---|---|
| `id` | `NotificacaoId` — UUID. |
| `encomendaId` | `EncomendaId`. |
| `destinatario` | `ContatoMorador`. |
| `canal` | `CanalNotificacao`. |
| `template` | `TemplateMensagem`. |
| `status` | `StatusNotificacao`. |
| `dataEnvio` | `DateTime`. |
| `dataEntrega` | `DateTime`, opcional. |
| `tentativas` | `number`. |

### Métodos

- `enviar()`.
- `marcarEntregue()`.
- `marcarFalha()`.
- `reenviar()`.

### Value Objects

#### CanalNotificacao

- `tipo: CanalTipo`, com `WHATSAPP`, `PUSH` ou `SMS`.
- `prioridade: number`, entre 1 e 3.
- `custo: number`.

#### TemplateMensagem

- `corpo: string`.
- `variaveis: string[]`.
- `render(dados: Map<string, any>): string`.

### Serviço de domínio: ProvedorNotificacao

```typescript
interface ProvedorNotificacao {
  enviar(notificacao: Notificacao): ResultadoEnvio;
  verificarStatus(notificacaoId: string): StatusEntrega;
}
```

### Implementações

- `WhatsAppProvedor` — Twilio ou Z-API.
- `PushProvedor` — Firebase ou OneSignal.
- `SMSProvedor` — Twilio.
- `MockProvedor` — testes.

### Políticas de notificação

- Ordem de canais: WhatsApp → Push → SMS.
- Fallback automático se o canal principal falhar.
- Máximo de três tentativas por canal.
- Lembrete automático após 24 horas sem retirada.
- Template customizável por condomínio.

## 4. Cadastro de Moradores — Supporting

### Linguagem ubíqua

- **Morador:** pessoa que reside no condomínio.
- **Unidade:** apartamento ou casa do morador.
- **Contato:** telefone ou WhatsApp do morador.
- **Condomínio:** local onde o morador reside.

### Entidade Morador — Aggregate Root

| Atributo | Tipo/descrição |
|---|---|
| `id` | `MoradorId` — UUID. |
| `nome` | `string`. |
| `unidade` | `Unidade`. |
| `telefone` | `Telefone`. |
| `email` | `string`, opcional. |
| `status` | `StatusMorador`, com `ATIVO` ou `INATIVO`. |
| `preferencias` | `PreferenciasNotificacao`. |

### Métodos

- `ativar()`.
- `inativar()`.
- `atualizarContato()`.
- `definirPreferencias()`.

### Value Objects

#### Telefone

- `ddd: string`.
- `numero: string`.
- `formatar(): string`, por exemplo, `+55 11 99999-9999`.
- `isValido(): boolean`.

#### PreferenciasNotificacao

- `canalPrimario: CanalNotificacao`.
- `canalSecundario: CanalNotificacao`.
- `horarioInicio: Time`, opcional.
- `horarioFim: Time`, opcional.

### Serviços de aplicação

- `CadastrarMorador(nome, unidade, telefone)`.
- `AtualizarMorador(moradorId, dados)`.
- `InativarMorador(moradorId)`.
- `BuscarPorUnidade(unidade)`.
- `BuscarPorNome(nomeParcial)`.

## 5. Condomínio — Supporting

### Entidade Condomínio — Aggregate Root

| Atributo | Tipo/descrição |
|---|---|
| `id` | `CondominioId` — UUID. |
| `nome` | `string`. |
| `endereco` | `Endereco`. |
| `unidades` | `Unidade[]`. |
| `locaisArmazenamento` | `LocalArmazenamento[]`. |
| `configuracao` | `ConfiguracaoCondominio`. |

### Métodos

- `adicionarUnidade()`.
- `adicionarLocalArmazenamento()`.
- `atualizarConfiguracao()`.

### ConfiguracaoCondominio — Value Object

- `templateMensagem: string`.
- `lembrete24h: boolean`.
- `lembrete48h: boolean`.
- `canalPadrao: CanalNotificacao`.
- `tempoExpiracao: number`, em horas.

---

# Mapa de contextos e integrações

## Visão completa

```mermaid
flowchart TD
    G[API Gateway REST<br/>/v1/encomendas<br/>/v1/moradores<br/>/v1/notificacoes]
    G --> R[Recebimento de Encomendas<br/>Core]
    G --> M[Cadastro de Moradores<br/>Supporting]
    G --> N[Notificação<br/>Supporting]
    R --> O[Processamento de Imagens<br/>Generic]
    R --> C[Condomínio<br/>Supporting]
    N --> P[Provedores externos<br/>WhatsApp / Push]
```

## Fluxos de integração

### 1. Recebimento → OCR

- Envia imagem.
- Recebe dados extraídos.
- Padrão: Anti-Corruption Layer — ACL.

### 2. Recebimento → Moradores

- Busca morador por unidade ou nome.
- Padrão: Domain Service.

### 3. Recebimento → Notificação

- Evento: `EncomendaRegistrada`.
- Padrão: Domain Events.

### 4. Notificação → Provedores

- Envia mensagem por canal específico.
- Padrão: Adapter — Ports & Adapters.

### 5. API → Todos os contextos

- Orquestração dos fluxos.
- Padrão: Application Services.

---

# Estrutura de pastas DDD

```text
recebe-api/
├── src/
│   ├── domain/
│   │   ├── recebimento/
│   │   │   ├── entities/
│   │   │   │   └── Encomenda.ts
│   │   │   ├── value-objects/
│   │   │   │   ├── Unidade.ts
│   │   │   │   ├── LocalArmazenamento.ts
│   │   │   │   ├── CodigoRastreamento.ts
│   │   │   │   └── ConfiancaOCR.ts
│   │   │   ├── enums/
│   │   │   │   └── StatusEncomenda.ts
│   │   │   ├── events/
│   │   │   │   ├── EncomendaRegistrada.ts
│   │   │   │   ├── EncomendaNotificada.ts
│   │   │   │   └── EncomendaRetirada.ts
│   │   │   ├── exceptions/
│   │   │   │   ├── DestinatarioNaoEncontradoException.ts
│   │   │   │   └── EncomendaJaRetiradaException.ts
│   │   │   ├── repositories/
│   │   │   │   └── EncomendaRepository.ts
│   │   │   └── services/
│   │   │       └── RecebimentoService.ts
│   │   ├── ocr/
│   │   │   ├── entities/
│   │   │   │   └── ProcessamentoOCR.ts
│   │   │   ├── value-objects/
│   │   │   │   ├── ResultadoLeitura.ts
│   │   │   │   └── CamposExtraidos.ts
│   │   │   ├── services/
│   │   │   │   └── OCREngine.ts
│   │   │   └── policies/
│   │   │       └── PoliticaConfiancaOCR.ts
│   │   ├── notificacao/
│   │   │   ├── entities/
│   │   │   │   └── Notificacao.ts
│   │   │   ├── value-objects/
│   │   │   │   ├── CanalNotificacao.ts
│   │   │   │   └── TemplateMensagem.ts
│   │   │   ├── services/
│   │   │   │   └── ProvedorNotificacao.ts
│   │   │   └── policies/
│   │   │       └── PoliticaNotificacao.ts
│   │   ├── morador/
│   │   │   ├── entities/
│   │   │   │   └── Morador.ts
│   │   │   ├── value-objects/
│   │   │   │   ├── Telefone.ts
│   │   │   │   └── PreferenciasNotificacao.ts
│   │   │   └── repositories/
│   │   │       └── MoradorRepository.ts
│   │   └── condominio/
│   │       ├── entities/
│   │       │   └── Condominio.ts
│   │       ├── value-objects/
│   │       │   └── ConfiguracaoCondominio.ts
│   │       └── repositories/
│   │           └── CondominioRepository.ts
│   ├── application/
│   │   ├── use-cases/
│   │   │   ├── recebimento/
│   │   │   │   ├── RegistrarEncomenda.ts
│   │   │   │   ├── ConfirmarRetirada.ts
│   │   │   │   ├── ListarEncomendas.ts
│   │   │   │   └── AtualizarLocal.ts
│   │   │   ├── notificacao/
│   │   │   │   ├── EnviarNotificacao.ts
│   │   │   │   └── ReenviarNotificacao.ts
│   │   │   └── morador/
│   │   │       ├── CadastrarMorador.ts
│   │   │       └── BuscarMorador.ts
│   │   ├── dtos/
│   │   │   ├── RegistrarEncomendaDTO.ts
│   │   │   ├── ConfirmarRetiradaDTO.ts
│   │   │   └── ListarEncomendasDTO.ts
│   │   ├── interfaces/
│   │   │   ├── IRecebimentoService.ts
│   │   │   ├── INotificacaoService.ts
│   │   │   └── IOCRService.ts
│   │   └── events/
│   │       ├── DomainEventHandler.ts
│   │       └── EventDispatcher.ts
│   ├── infrastructure/
│   │   ├── persistence/
│   │   │   ├── postgres/
│   │   │   │   ├── models/
│   │   │   │   │   ├── EncomendaModel.ts
│   │   │   │   │   ├── MoradorModel.ts
│   │   │   │   │   └── NotificacaoModel.ts
│   │   │   │   ├── repositories/
│   │   │   │   │   ├── PostgresEncomendaRepository.ts
│   │   │   │   │   ├── PostgresMoradorRepository.ts
│   │   │   │   │   └── PostgresNotificacaoRepository.ts
│   │   │   │   └── mappers/
│   │   │   │       ├── EncomendaMapper.ts
│   │   │   │       └── MoradorMapper.ts
│   │   │   └── redis/
│   │   │       └── CacheService.ts
│   │   ├── ocr/
│   │   │   ├── GoogleVisionOCR.ts
│   │   │   ├── TesseractOCR.ts
│   │   │   └── MockOCR.ts
│   │   ├── notificacao/
│   │   │   ├── WhatsAppProvedor.ts
│   │   │   ├── PushProvedor.ts
│   │   │   ├── SMSProvedor.ts
│   │   │   └── MockProvedor.ts
│   │   ├── http/
│   │   │   ├── controllers/
│   │   │   │   ├── EncomendaController.ts
│   │   │   │   ├── MoradorController.ts
│   │   │   │   └── NotificacaoController.ts
│   │   │   ├── middlewares/
│   │   │   │   ├── AuthMiddleware.ts
│   │   │   │   ├── RateLimitMiddleware.ts
│   │   │   │   └── ErrorHandlerMiddleware.ts
│   │   │   └── routes/
│   │   │       ├── encomenda.routes.ts
│   │   │       ├── morador.routes.ts
│   │   │       └── notificacao.routes.ts
│   │   └── config/
│   │       ├── database.ts
│   │       ├── redis.ts
│   │       └── index.ts
│   └── presentation/
│       ├── api/
│       │   ├── v1/
│       │   │   ├── encomendas.ts
│       │   │   ├── moradores.ts
│       │   │   └── notificacoes.ts
│       │   └── middleware/
│       │       ├── auth.ts
│       │       └── validation.ts
│       └── webhooks/
│           └── handlers.ts
├── tests/
│   ├── unit/
│   │   ├── domain/
│   │   │   ├── recebimento/
│   │   │   │   ├── Encomenda.spec.ts
│   │   │   │   └── Unidade.spec.ts
│   │   │   └── notificacao/
│   │   │       └── Notificacao.spec.ts
│   │   └── application/
│   │       └── use-cases/
│   │           └── RegistrarEncomenda.spec.ts
│   ├── integration/
│   │   ├── repositories/
│   │   │   └── PostgresEncomendaRepository.spec.ts
│   │   └── api/
│   │       └── encomenda.routes.spec.ts
│   └── e2e/
│       └── fluxo-completo.spec.ts
├── docs/
│   ├── api/
│   │   └── openapi.yaml
│   ├── architecture/
│   │   └── ddd-contexts.md
│   └── postman/
│       └── collection.json
├── docker-compose.yml
├── Dockerfile
├── package.json
└── tsconfig.json
```

---

# Exemplos de código DDD

## 1. Entidade Encomenda

```typescript
// src/domain/recebimento/entities/Encomenda.ts

import { Unidade } from '../value-objects/Unidade';
import { LocalArmazenamento } from '../value-objects/LocalArmazenamento';
import { CodigoRastreamento } from '../value-objects/CodigoRastreamento';
import { ConfiancaOCR } from '../value-objects/ConfiancaOCR';
import { StatusEncomenda } from '../enums/StatusEncomenda';
import { EncomendaRegistrada } from '../events/EncomendaRegistrada';
import { EncomendaRetirada } from '../events/EncomendaRetirada';
import { DestinatarioNaoEncontradoException } from '../exceptions/DestinatarioNaoEncontradoException';

export class Encomenda {
  private _id: string;
  private _unidade: Unidade;
  private _destinatario: string;
  private _remetente: string;
  private _tracking: CodigoRastreamento | null;
  private _localArmazenamento: LocalArmazenamento;
  private _status: StatusEncomenda;
  private _fotoEtiqueta: string;
  private _confiancaOCR: ConfiancaOCR;
  private _dataRegistro: Date;
  private _dataRetirada: Date | null;
  private _eventos: any[] = [];

  private constructor(
    id: string,
    unidade: Unidade,
    destinatario: string,
    remetente: string,
    tracking: CodigoRastreamento | null,
    localArmazenamento: LocalArmazenamento,
    fotoEtiqueta: string,
    confiancaOCR: ConfiancaOCR
  ) {
    this._id = id;
    this._unidade = unidade;
    this._destinatario = destinatario;
    this._remetente = remetente;
    this._tracking = tracking;
    this._localArmazenamento = localArmazenamento;
    this._fotoEtiqueta = fotoEtiqueta;
    this._confiancaOCR = confiancaOCR;
    this._status = StatusEncomenda.REGISTRADA;
    this._dataRegistro = new Date();
    this._dataRetirada = null;
  }

  public static criar(
    id: string,
    unidade: Unidade,
    destinatario: string,
    remetente: string,
    tracking: string | null,
    localArmazenamento: LocalArmazenamento,
    fotoEtiqueta: string,
    confiancaOCR: number
  ): Encomenda {
    if (!destinatario) {
      throw new DestinatarioNaoEncontradoException(
        'Destinatário é obrigatório'
      );
    }

    const codigoRastreamento = tracking
      ? new CodigoRastreamento(tracking)
      : null;

    const confianca = new ConfiancaOCR(confiancaOCR);

    const encomenda = new Encomenda(
      id,
      unidade,
      destinatario,
      remetente,
      codigoRastreamento,
      localArmazenamento,
      fotoEtiqueta,
      confianca
    );

    encomenda._eventos.push(new EncomendaRegistrada(encomenda));

    return encomenda;
  }

  public confirmarRetirada(): void {
    if (this._status === StatusEncomenda.RETIRADA) {
      throw new Error('Encomenda já foi retirada');
    }

    this._status = StatusEncomenda.RETIRADA;
    this._dataRetirada = new Date();
    this._eventos.push(new EncomendaRetirada(this));
  }

  public atualizarLocal(novoLocal: LocalArmazenamento): void {
    if (this._status === StatusEncomenda.RETIRADA) {
      throw new Error(
        'Não é possível alterar local de encomenda retirada'
      );
    }

    this._localArmazenamento = novoLocal;
  }

  public expirar(): void {
    if (this._status === StatusEncomenda.RETIRADA) {
      throw new Error('Encomenda retirada não pode expirar');
    }

    this._status = StatusEncomenda.EXPIRADA;
  }

  public requerConfirmacaoManual(): boolean {
    return this._confiancaOCR.isBaixa();
  }

  get id(): string { return this._id; }
  get unidade(): Unidade { return this._unidade; }
  get destinatario(): string { return this._destinatario; }
  get remetente(): string { return this._remetente; }
  get tracking(): CodigoRastreamento | null { return this._tracking; }
  get localArmazenamento(): LocalArmazenamento {
    return this._localArmazenamento;
  }
  get status(): StatusEncomenda { return this._status; }
  get fotoEtiqueta(): string { return this._fotoEtiqueta; }
  get confiancaOCR(): ConfiancaOCR { return this._confiancaOCR; }
  get dataRegistro(): Date { return this._dataRegistro; }
  get dataRetirada(): Date | null { return this._dataRetirada; }
  get eventos(): any[] { return this._eventos; }
}
```

## 2. Value Object Unidade

```typescript
// src/domain/recebimento/value-objects/Unidade.ts

export class Unidade {
  private _bloco: string;
  private _apartamento: string;

  constructor(bloco: string, apartamento: string) {
    this._validar(bloco, apartamento);
    this._bloco = bloco.toUpperCase();
    this._apartamento = apartamento.padStart(3, '0');
  }

  private _validar(bloco: string, apartamento: string): void {
    if (!bloco || bloco.trim().length === 0) {
      throw new Error('Bloco é obrigatório');
    }

    if (!apartamento || apartamento.trim().length === 0) {
      throw new Error('Apartamento é obrigatório');
    }
  }

  get bloco(): string { return this._bloco; }
  get apartamento(): string { return this._apartamento; }

  public equals(outra: Unidade): boolean {
    return this._bloco === outra.bloco &&
           this._apartamento === outra.apartamento;
  }

  public formatar(): string {
    return `Bloco ${this._bloco}, Apt ${this._apartamento}`;
  }

  public toString(): string {
    return `${this._bloco}-${this._apartamento}`;
  }
}
```

## 3. Interface do repositório

```typescript
// src/domain/recebimento/repositories/EncomendaRepository.ts

import { Encomenda } from '../entities/Encomenda';
import { Unidade } from '../value-objects/Unidade';
import { StatusEncomenda } from '../enums/StatusEncomenda';

export interface EncomendaRepository {
  salvar(encomenda: Encomenda): Promise<void>;
  buscarPorId(id: string): Promise<Encomenda | null>;
  listarPorUnidade(unidade: Unidade): Promise<Encomenda[]>;
  listarPorStatus(status: StatusEncomenda): Promise<Encomenda[]>;
  listarPorPeriodo(dataInicio: Date, dataFim: Date): Promise<Encomenda[]>;
  atualizar(encomenda: Encomenda): Promise<void>;
  remover(id: string): Promise<void>;
}
```

## 4. Application Service — Use Case

```typescript
// src/application/use-cases/recebimento/RegistrarEncomenda.ts

import { Encomenda } from '../../../domain/recebimento/entities/Encomenda';
import { Unidade } from '../../../domain/recebimento/value-objects/Unidade';
import { LocalArmazenamento } from '../../../domain/recebimento/value-objects/LocalArmazenamento';
import { EncomendaRepository } from '../../../domain/recebimento/repositories/EncomendaRepository';
import { MoradorRepository } from '../../../domain/morador/repositories/MoradorRepository';
import { IOCRService } from '../interfaces/IOCRService';
import { INotificacaoService } from '../interfaces/INotificacaoService';
import { RegistrarEncomendaDTO } from '../dtos/RegistrarEncomendaDTO';
import { DestinatarioNaoEncontradoException } from '../../../domain/recebimento/exceptions/DestinatarioNaoEncontradoException';

export class RegistrarEncomenda {
  constructor(
    private encomendaRepository: EncomendaRepository,
    private moradorRepository: MoradorRepository,
    private ocrService: IOCRService,
    private notificacaoService: INotificacaoService
  ) {}

  async execute(dto: RegistrarEncomendaDTO): Promise<Encomenda> {
    const resultadoOCR = await this.ocrService.processar(dto.fotoEtiqueta);

    if (resultadoOCR.confianca < 40) {
      throw new Error(
        'OCR com baixa confiança. Necessário digitação manual.'
      );
    }

    const unidade = new Unidade(dto.bloco, dto.apartamento);
    const morador = await this.moradorRepository.buscarPorUnidade(unidade);

    if (!morador) {
      throw new DestinatarioNaoEncontradoException(
        `Morador da unidade ${unidade.formatar()} não encontrado`
      );
    }

    const encomenda = Encomenda.criar(
      dto.id,
      unidade,
      morador.nome,
      resultadoOCR.remetente,
      resultadoOCR.tracking,
      new LocalArmazenamento(dto.area, dto.identificador),
      dto.fotoEtiqueta,
      resultadoOCR.confianca
    );

    await this.encomendaRepository.salvar(encomenda);

    if (encomenda.status === 'REGISTRADA') {
      await this.notificacaoService.enviarNotificacao(encomenda);
    }

    this.dispararEventos(encomenda.eventos);

    return encomenda;
  }

  private dispararEventos(eventos: any[]): void {
    eventos.forEach(evento => {
      console.log(`[Evento] ${evento.nome}`, evento.dados);
    });
  }
}
```

## 5. Implementação do repositório PostgreSQL

```typescript
// src/infrastructure/persistence/postgres/repositories/PostgresEncomendaRepository.ts

import { Encomenda } from '../../../../domain/recebimento/entities/Encomenda';
import { Unidade } from '../../../../domain/recebimento/value-objects/Unidade';
import { StatusEncomenda } from '../../../../domain/recebimento/enums/StatusEncomenda';
import { EncomendaRepository } from '../../../../domain/recebimento/repositories/EncomendaRepository';
import { EncomendaMapper } from '../mappers/EncomendaMapper';

export class PostgresEncomendaRepository implements EncomendaRepository {
  constructor(private db: any) {}

  async salvar(encomenda: Encomenda): Promise<void> {
    const model = EncomendaMapper.toModel(encomenda);

    await this.db.query(
      `INSERT INTO encomendas (
        id, unidade, destinatario, remetente, tracking,
        local_armazenamento, status, foto_etiqueta,
        confianca_ocr, data_registro
      ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10)`,
      [
        model.id,
        model.unidade,
        model.destinatario,
        model.remetente,
        model.tracking,
        model.localArmazenamento,
        model.status,
        model.fotoEtiqueta,
        model.confiancaOCR,
        model.dataRegistro
      ]
    );
  }

  async buscarPorId(id: string): Promise<Encomenda | null> {
    const result = await this.db.query(
      'SELECT * FROM encomendas WHERE id = $1',
      [id]
    );

    if (result.rows.length === 0) {
      return null;
    }

    return EncomendaMapper.toDomain(result.rows[0]);
  }

  async listarPorUnidade(unidade: Unidade): Promise<Encomenda[]> {
    const result = await this.db.query(
      'SELECT * FROM encomendas WHERE unidade = $1',
      [unidade.toString()]
    );

    return result.rows.map(EncomendaMapper.toDomain);
  }

  // Outros métodos da interface podem ser implementados aqui.
}
```

---

# Eventos e integração entre contextos

## Fluxo 1: Registro de encomenda

```text
[API] POST /v1/encomendas
    ↓
[Application] RegistrarEncomenda.execute()
    ↓
[Domain] Encomenda.criar()
    ↓ evento: EncomendaRegistrada
[Event Handler] EnviarNotificacaoHandler
    ↓
[Notificação Context] Notificacao.enviar()
    ↓
[Infrastructure] WhatsAppProvedor.enviar()
    ↓
[API] Webhook: encomenda.notificada
```

## Fluxo 2: Retirada de encomenda

```text
[API] POST /v1/encomendas/{id}/confirmar
    ↓
[Application] ConfirmarRetirada.execute()
    ↓
[Domain] Encomenda.confirmarRetirada()
    ↓ evento: EncomendaRetirada
[Event Handler] AtualizarRelatorioHandler
    ↓
[Relatórios Context] AtualizarEstatisticas
    ↓
[API] Webhook: encomenda.retirada
```

## Fluxo 3: OCR com baixa confiança

```text
[API] POST /v1/encomendas
    ↓
[OCR Context] OCR.processar()
    ↓ confiança < 40%
[Domain] Lançar OCRInvalidoException
    ↓
[API] Retornar erro com sugestão de digitação manual
    ↓
[API] POST /v1/encomendas/manual
    ↓
[Application] RegistrarEncomendaManual.execute()
```

---

# Banco de dados DDD

```sql
-- Tabela: Encomendas — Contexto: Recebimento
CREATE TABLE encomendas (
    id UUID PRIMARY KEY,
    unidade VARCHAR(10) NOT NULL,
    destinatario VARCHAR(200) NOT NULL,
    remetente VARCHAR(200) NOT NULL,
    tracking VARCHAR(50),
    local_armazenamento_area VARCHAR(100) NOT NULL,
    local_armazenamento_identificador VARCHAR(100) NOT NULL,
    status VARCHAR(20) NOT NULL,
    foto_etiqueta_url TEXT NOT NULL,
    confianca_ocr INTEGER NOT NULL,
    data_registro TIMESTAMP NOT NULL DEFAULT NOW(),
    data_retirada TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Tabela: Moradores — Contexto: Cadastro
CREATE TABLE moradores (
    id UUID PRIMARY KEY,
    condominio_id UUID NOT NULL,
    nome VARCHAR(200) NOT NULL,
    unidade VARCHAR(10) NOT NULL,
    telefone_ddd VARCHAR(3) NOT NULL,
    telefone_numero VARCHAR(10) NOT NULL,
    email VARCHAR(200),
    status VARCHAR(20) NOT NULL DEFAULT 'ATIVO',
    preferencia_canal_primario VARCHAR(20) NOT NULL DEFAULT 'WHATSAPP',
    preferencia_canal_secundario VARCHAR(20),
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Tabela: Notificações — Contexto: Notificação
CREATE TABLE notificacoes (
    id UUID PRIMARY KEY,
    encomenda_id UUID NOT NULL REFERENCES encomendas(id),
    canal VARCHAR(20) NOT NULL,
    template VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,
    data_envio TIMESTAMP NOT NULL DEFAULT NOW(),
    data_entrega TIMESTAMP,
    tentativas INTEGER NOT NULL DEFAULT 0,
    erro TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Tabela: Condomínios — Contexto: Condomínio
CREATE TABLE condominios (
    id UUID PRIMARY KEY,
    nome VARCHAR(200) NOT NULL,
    endereco_logradouro VARCHAR(200) NOT NULL,
    endereco_numero VARCHAR(10) NOT NULL,
    endereco_cidade VARCHAR(100) NOT NULL,
    endereco_estado VARCHAR(2) NOT NULL,
    config_template_mensagem TEXT,
    config_lembrete_24h BOOLEAN DEFAULT TRUE,
    config_lembrete_48h BOOLEAN DEFAULT TRUE,
    config_tempo_expiracao_horas INTEGER DEFAULT 48,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Tabela: Eventos — Event Sourcing opcional
CREATE TABLE domain_events (
    id UUID PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    aggregate_type VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

# Plano de sprints DDD

## Sprint 1 — Semanas 1–2: Fundação do domínio

### Objetivo

Estabelecer a base do domínio.

### Foco DDD

- [x] Definir a linguagem ubíqua e o glossário.
- [x] Criar entidades e Value Objects do domínio.
- [x] Implementar `Encomenda` como Aggregate Root.
- [x] Implementar `Unidade` e `LocalArmazenamento`.
- [x] Criar interfaces de repositórios.
- [x] Criar testes unitários do domínio.

### Entregáveis

- [ ] Domain layer completa, com entidades e Value Objects.
- [ ] Testes unitários passando, com mais de 90% de cobertura.
- [ ] Documentação da linguagem ubíqua.

## Sprint 2 — Semana 3: Infraestrutura e persistência

### Objetivo

Implementar persistência e infraestrutura.

### Foco DDD

- [ ] Implementar `PostgresEncomendaRepository`.
- [ ] Criar mappers entre domínio e persistência.
- [ ] Implementar OCR Engine com Google Vision.
- [ ] Criar `MockOCR` para testes.
- [ ] Configurar banco de dados com Docker.

### Entregáveis

- [ ] Repositórios funcionando.
- [ ] OCR integrado e testado.
- [ ] Banco de dados configurado.

## Sprint 3 — Semana 4: Aplicação e casos de uso

### Objetivo

Implementar casos de uso e serviços de aplicação.

### Foco DDD

- [ ] Implementar `RegistrarEncomenda`.
- [ ] Implementar `ConfirmarRetirada`.
- [ ] Implementar `ListarEncomendas`.
- [ ] Criar DTOs de entrada e saída.
- [ ] Implementar handlers de eventos de domínio.

### Entregáveis

- [ ] Casos de uso funcionais.
- [ ] DTOs definidos.
- [ ] Event handlers implementados.

## Sprint 4 — Semana 5: Notificação e integração

### Objetivo

Implementar notificações e integrações externas.

### Foco DDD

- [ ] Implementar `WhatsAppProvedor` com Twilio ou Z-API.
- [ ] Criar `Notificacao` como Aggregate Root.
- [ ] Implementar template de mensagem.
- [ ] Configurar webhooks.
- [ ] Integrar com o API Gateway.

### Entregáveis

- [ ] Notificações WhatsApp funcionando.
- [ ] Webhooks configurados.
- [ ] Templates de mensagem criados.

## Sprint 5 — Semana 6: API, testes e piloto

### Objetivo

Finalizar a API e prepará-la para produção.

### Foco DDD

- [ ] Implementar controllers HTTP.
- [ ] Criar middlewares de autenticação e rate limiting.
- [ ] Criar testes de integração.
- [ ] Criar testes E2E do fluxo completo.
- [ ] Criar documentação OpenAPI.
- [ ] Fazer deploy em staging.

### Entregáveis

- [ ] API completa e documentada.
- [ ] Testes passando, com mais de 80% de cobertura.
- [ ] Deploy em staging.
- [ ] Três clientes-piloto integrados.

---

# Validações e testes DDD

## 1. Testes de domínio — unitários

### Foco

Regras de negócio e invariantes.

### Exemplos

- `Encomenda.criar()` deve lançar erro se não houver destinatário.
- `Encomenda.confirmarRetirada()` não pode ser chamada duas vezes.
- `Unidade.formatar()` deve retornar `Bloco B, Apt 302`.
- `ConfiancaOCR.isAlta()` deve retornar `true` para valores maiores ou iguais a 70.
- `LocalArmazenamento` deve validar área e identificador.

**Ferramentas:** Jest ou Vitest.  
**Cobertura esperada:** superior a 90%.

## 2. Testes de aplicação — integração

### Foco

Orquestração e casos de uso.

### Exemplos

- `RegistrarEncomenda` deve chamar OCR, buscar o morador e salvar a encomenda.
- `ConfirmarRetirada` deve atualizar o status e disparar um evento.
- `ListarEncomendas` deve retornar encomendas por unidade.

### Mocks

- `MockOCR`, que retorna dados previsíveis.
- `MockRepository`, em memória.
- `MockNotificacao`, que não envia mensagens reais.

**Ferramenta:** Jest com mocks.  
**Cobertura esperada:** superior a 80%.

## 3. Testes de infraestrutura — integração

### Foco

Repositórios e integrações externas.

### Exemplos

- `PostgresEncomendaRepository` deve salvar e recuperar registros.
- `GoogleVisionOCR` deve processar uma imagem real.
- `WhatsAppProvedor` deve enviar uma mensagem real no sandbox.

**Ambiente:** Docker com PostgreSQL.  
**Ferramentas:** Jest e Testcontainers.

## 4. Testes E2E — fluxo completo

### Cenário

1. Executar `POST /v1/encomendas` com uma foto.
2. Verificar resposta HTTP 200.
3. Verificar se o webhook foi chamado.
4. Executar `GET /v1/encomendas?unidade=302`.
5. Executar `POST /v1/encomendas/{id}/confirmar`.
6. Verificar o status final.

**Ferramentas:** Supertest e Jest.

---

# Checklist final DDD

## Domínio

- [ ] Linguagem ubíqua documentada.
- [ ] Entidades identificadas: `Encomenda`, `Morador` e `Notificacao`.
- [ ] Value Objects criados: `Unidade` e `LocalArmazenamento`.
- [ ] Aggregates definidos, com `Encomenda` como root.
- [ ] Regras de negócio mantidas nas entidades, e não nos services.
- [ ] Eventos de domínio implementados.
- [ ] Exceções de domínio criadas.

## Arquitetura

- [ ] Contextos delimitados identificados.
- [ ] Anti-Corruption Layer configurada para OCR.
- [ ] Interfaces de repositório separadas das implementações.
- [ ] Application Services orquestrando os casos de uso.
- [ ] Infrastructure isolada do domínio.
- [ ] DTOs definidos para entrada e saída de dados.

## Qualidade

- [ ] Testes unitários do domínio, com mais de 90% de cobertura.
- [ ] Testes de integração, com mais de 80% de cobertura.
- [ ] Testes E2E do fluxo principal.
- [ ] Documentação OpenAPI.
- [ ] Coleção do Postman.
- [ ] README com instruções de execução.

## Operação

- [ ] Docker Compose configurado.
- [ ] Pipeline CI/CD com GitHub Actions.
- [ ] Monitoramento de logs e métricas.
- [ ] Rate limiting implementado.
- [ ] API Keys gerenciadas.
- [ ] Backup do banco de dados.

---

# Benefícios da abordagem DDD

Este plano fornece:

- Arquitetura clara, com cinco contextos delimitados bem definidos.
- Domínio rico, composto por entidades, Value Objects, agregados e eventos.
- Exemplos de código TypeScript utilizando padrões DDD.
- Estrutura de pastas organizada por camadas.
- Plano de sprints de seis semanas com foco em DDD.
- Estratégia abrangente de testes unitários, de integração e E2E.
- Checklist final para validação da implementação.

A abordagem DDD permite:

- **Manutenibilidade:** domínio isolado e testável.
- **Escalabilidade:** contextos independentes.
- **Flexibilidade:** possibilidade de trocar OCR, WhatsApp ou banco de dados sem afetar o domínio.
- **Comunicação:** linguagem ubíqua compartilhada entre as equipes.
