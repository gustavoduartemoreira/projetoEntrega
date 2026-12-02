# Decisões e recomendações iniciais da RecebeAPI

**Status:** modelo inicial e contrato de planejamento, com a implementação da
API em andamento. As seções 4 e 5 registram decisões aprovadas e já
implementadas; as recomendações identificadas como pendentes não estão
aprovadas. Revisar este documento conforme os requisitos e testes evoluírem.

Este documento complementa o [checklist de implementação](./checklist-implementacao-api.md)
e o [plano da API](./plano-implementacao-api-recebeapi.md). A PWA será
desenvolvida separadamente e é um cliente externo da API.

## 1. Retenção e exclusão de imagens — item 0.03

A regra escolhida é excluir a foto na confirmação da retirada ou 30 dias após
o recebimento, o que ocorrer primeiro. Fotos de processamentos pendentes ou
com falha também devem ser excluídas em até 30 dias após o recebimento.

Procedimento inicial para orientar a implementação:

1. Registrar o instante de recebimento da foto e calcular seu vencimento.
2. Na confirmação da retirada, registrar de forma durável a necessidade de
   excluir a foto; independentemente disso, verificar automaticamente imagens
   que atingiram o vencimento.
3. Impedir o acesso à imagem quando a retirada for confirmada ou o prazo
   expirar, inclusive enquanto uma exclusão física pendente é tratada.
4. Excluir originais, versões processadas e temporários sob controle da solução.
   Registrar resultado e falhas sem gravar o conteúdo da imagem; repetir
   tentativas e alertar se a exclusão não for concluída.
5. Manter o histórico autorizado da encomenda separado da imagem. Definir
   política própria para retenção de metadados e demais dados pessoais.

O mecanismo de backups ainda precisa ser escolhido e validado: deve permitir
aplicar a política às cópias e impedir que uma restauração reintroduza fotos
que já deveriam ter sido eliminadas. Não presumir que remover a imagem do
armazenamento ativo a apaga dos backups. Definir como cumprir o prazo também
em caso de falha, indisponibilidade, replicação e restauração.

A LGPD não fixa esse prazo de 30 dias para todos os casos. Antes de usar dados
reais, o responsável pelo tratamento deve validar finalidade, base legal,
retenção de metadados, exceções e procedimento de exclusão, com orientação
jurídica. O item 0.03 permanece aberto até essas definições e a solução de
backup serem concluídas.

## 2. Contrato inicial de confirmação — item 0.11

O contrato abaixo detalha a proposta HTTP do plano e deve ser incorporado ao
OpenAPI durante a implementação. O mesmo caso de uso é compartilhado pelos
canais HTTP e WhatsApp; o adaptador de WhatsApp traduz as interações do
provedor para esse caso de uso.

1. `POST /v1/encomendas` recebe foto e unidade opcional. Se a leitura exigir
   confirmação, responde `200 OK` com `status: confirmation_required`,
   `processing_id`, motivos e campos necessários à confirmação. Não devolve
   identificador de encomenda definitiva.
2. O cliente autenticado consulta `GET /v1/processamentos/{processing_id}` para
   recuperar o estado e os dados que está autorizado a visualizar.
3. O cliente envia `POST /v1/processamentos/{processing_id}/confirmacao` com
   os campos confirmados ou corrigidos, como identificadores de unidade e
   destinatário e, quando aplicável, local de armazenamento. Uma confirmação
   sem alterações deve ser explícita. Os campos e tipos finais serão definidos
   no OpenAPI, sem permitir alteração de condomínio pela requisição.
4. A API valida autorização, estado pendente, vínculo ao condomínio,
   consistência e disponibilidade dos dados; registrar confirmação não
   dispensa a validação contra o cadastro. Se válidos, persiste encomenda,
   histórico e resolução da pendência de modo atômico e retorna
   `201 Created`, `status: registered` e identificador da encomenda.
5. Se ainda faltarem dados ou houver conflito de validação, retorna
   `422 Unprocessable Content` com campos e motivos corrigíveis, sem criar
   encomenda; a pendência permanece disponível enquanto válida. Para imagem
   ilegível que não possa ser corrigida com os dados disponíveis, solicitar
   nova foto, sem indicar sucesso.
6. Uma pendência resolvida, expirada ou inacessível não pode criar outra
   encomenda. Repetição ou concorrência deve resultar em, no máximo, um
   registro definitivo; um processamento já resolvido retorna `409 Conflict`,
   e o cliente autorizado pode consultar seu estado. Credenciais inválidas ou
   insuficientes recebem resposta de autorização apropriada, sem divulgar dados
   de outro condomínio.

Os dados retornados devem limitar-se ao necessário para confirmar ou corrigir
a leitura; respostas e logs não incluem API Keys nem conteúdo integral da
imagem. A notificação ao morador é um fluxo posterior e sua falha não altera o
resultado do registro.

## 3. Modelo inicial DDD — itens 0.14 a 0.18

Este modelo é uma referência inicial para implementação, não um esquema físico
nem uma decisão de criar múltiplos serviços. Evoluções como expiração da
encomenda e relatórios não são pressupostas no MVP.

### Linguagem ubíqua

| Termo | Significado |
|---|---|
| Condomínio | Limite de cadastro, autorização e isolamento dos dados. |
| Unidade | Unidade vinculada ao condomínio e à qual a encomenda se destina. |
| Morador | Pessoa cadastrada que pode ser identificada como destinatária. |
| Porteiro | Pessoa autorizada a iniciar ou confirmar o recebimento por canal habilitado. |
| Processamento de imagem | Tentativa identificada de leitura e validação de uma foto, inclusive quando pendente ou falha. |
| Leitura | Resultado de código ou OCR; confiança de OCR é um indicador em escala de 0 a 100, não probabilidade calibrada. |
| Confirmação | Ação autorizada de confirmar ou corrigir dados ainda não validados. |
| Encomenda | Registro definitivo criado somente após a validação da unidade e do destinatário. |
| Local de armazenamento | Local válido onde a encomenda física aguarda retirada. |
| Retirada | Ação autorizada que registra a entrega da encomenda e encerra sua disponibilidade. |
| Notificação | Tentativa de informar o morador; aceite, entrega e leitura são resultados distintos. |

### Contextos e relações

| Contexto inicial | Responsabilidade | Relação principal |
|---|---|---|
| Recebimento de encomendas | Validar e registrar encomenda, local, histórico e retirada. | Coordena os demais contextos por contratos. |
| Cadastro e autorização | Manter condomínio, unidades, moradores, porteiros e permissões. | Fornece identificação e autorização ao recebimento. |
| Processamento de imagens | Validar foto e produzir resultados separados de código e OCR. | Fornece leituras ao recebimento; não decide sozinho o registro. |
| Notificações e integrações | Solicitar notificações e entregar eventos a provedores e integradores. | Reage aos resultados do recebimento, registrando tentativas. |

O processamento pendente existe mesmo sem encomenda e, portanto, não deve
depender da existência de uma encomenda definitiva. Os limites e nomes desses
contextos são hipóteses iniciais a revisar durante a modelagem.

### Invariantes de negócio

- Registro definitivo exige unidade e destinatário validados no condomínio
  autorizado, além de local de armazenamento válido.
- Códigos são tentados antes do OCR; ausência de código não impede OCR.
  Confiança abaixo de 40 ou divergência relevante exige confirmação.
- Processamento pendente, imagem ilegível ou dados insuficientes não são
  apresentados como encomenda registrada.
- Confirmação ou correção não elimina a validação final; concorrência e
  repetição não devem criar registros duplicados a partir da mesma pendência.
- Retirada é confirmada apenas uma vez; encomenda retirada não retorna a
  pendente nem recebe nova notificação de chegada.
- Falha de notificação não desfaz o registro, e aceite de provedor não prova
  entrega ou leitura.
- A exclusão da foto segue a política da seção 1, independentemente do ciclo
  de vida da encomenda.

### Candidatos de modelagem

| Elemento | Candidatos e limites iniciais |
|---|---|
| Agregados | `Encomenda`, para transições e local atual; `ProcessamentoImagem`, para estado, leituras e confirmação antes do registro. Cada um tem identidade própria. |
| Entidades | Condomínio, unidade, morador, porteiro, notificação e evento de histórico; sua posição nos agregados de cadastro e notificação ainda precisa ser validada. |
| Objetos de valor | Identificador de condomínio, referência de unidade, local de armazenamento, código de rastreamento e confiança OCR, quando suas regras justificarem. |
| Eventos | Encomenda registrada, local alterado, retirada confirmada, leitura concluída e resultado de notificação. Eventos de integração devem ter contrato próprio e não expor dados desnecessários. |

As transições exatas de estado e os limites transacionais devem ser
confirmados durante a implementação. O modelo conceitual anterior em
[uml-classes-dominio.md](./uml-classes-dominio.md) precisa ser revisto quanto
à composição de processamento e encomenda: um processamento pendente não
pode depender da existência da encomenda.

## 4. Credenciais e autorização — itens 0.04 e 0.05

**Aprovado em 2026-12-02.** Implementado na RecebeAPI (perfis de chave,
validade, rotação, registro de uso, CORS e autoria das ações).

**0.04 — Operações por tipo de cliente.** Cada API Key pertence a um único
condomínio e a um único cliente e recebe só as permissões do seu perfil:

| Perfil | Cliente | Permissões |
|---|---|---|
| `pwa` | PWA de referência (B1), uma chave por aparelho ou portaria | `processamento` |
| `aplicativo` | Aplicativo condominial que envia fotos (B2) | `processamento` |
| `cadastro` | Integração que mantém o cadastro mínimo (síndico ou sistema de gestão) | `cadastro`, `consulta` |
| `consulta` | Consulta e relatórios do síndico ou gestor | `consulta` |

- `cadastro` e `processamento` nunca ficam na mesma chave.
- `processamento` permite enviar fotos, confirmar leituras, alterar o local,
  registrar a retirada e ler processamentos, encomendas e locais de
  armazenamento; não permite ler unidades, moradores nem porteiros.
- O canal WhatsApp (A) não usa API Key: valida a origem do webhook e o número
  do porteiro ativo e age como `processamento` do condomínio desse porteiro.
- Criar condomínios e emitir, listar, rotacionar ou revogar chaves é feito só
  pelo operador no terminal do servidor; não há rota HTTP para isso.
- Pendente para a etapa 11: uma consulta "moradores da unidade" (ID e nome),
  com `processamento`, para corrigir leituras na PWA e no WhatsApp.

**0.05 — Ciclo de vida das chaves.**

- Segredo aleatório de 256 bits, exibido só na emissão; o banco guarda apenas
  seu SHA-256, comparado em tempo constante. Hash lento não é necessário para
  segredos aleatórios desse tamanho.
- Envio somente no cabeçalho `X-API-Key`; a chave não aparece em respostas,
  logs nem na listagem.
- Validade opcional; o perfil `pwa` vence em 90 dias por padrão. Chave vencida
  ou revogada é recusada na requisição seguinte.
- Rotação sem pausa: a nova chave mantém nome, perfil e permissões, e a
  anterior vale até ser revogada (ou é revogada na hora, se vazou).
- Registro da criação e do último uso (no máximo uma gravação por hora) e da
  chave que executou cada ação no histórico (RF-15).
- CORS restrito às origens configuradas da PWA, desligado por padrão.
- Limite de tentativas de autenticação no proxy reverso, na implantação
  (etapa 13).

**Risco residual.** A chave da PWA fica no navegador e pode ser copiada por
quem acessa o aparelho ou por uma falha na própria PWA. As mitigações são a
permissão mínima, o vencimento, uma chave por aparelho e a informação da chave
na configuração do aparelho, nunca no código da PWA. Antes de uso real, avaliar
o pareamento de aparelhos por código temporário. Login individual do porteiro
na PWA fica fora do MVP (RF-17).

## 5. Leitura da etiqueta — itens 0.06 a 0.08

**Aprovado em 2026-12-02.** Implementado na RecebeAPI como adaptadores das
portas `LeitorCodigos` e `MotorOCR`, escolhidos por variáveis de ambiente.

**Princípio.** A leitura é local: a foto não sai do servidor. Um leitor de
reserva externo (por exemplo, um modelo com visão) é previsto como ponto de
extensão, desativado por padrão, e só pode ser ativado após avaliação de LGPD,
pois receberia fotos com dados pessoais.

**0.06 — Códigos.** zxing-cpp 3.2.0.post1 lê QR Code, Data Matrix, PDF417 e
códigos de barras lineares (Code 128, EAN etc.), inclusive vários na mesma foto,
girados ou invertidos. Distribuído como wheel binária, sem dependências Python
adicionais.

**0.07 — OCR.** Tesseract 5.5.0 com os dados `por` do Debian
(`tesseract-ocr-por` 4.1.0), executado como processo separado, com tempo
limite de 20 s e no máximo uma execução por núcleo. Antes da leitura, o Pillow
13.0.0 decodifica a foto (recusando arquivos corrompidos e acima de 50
megapixels), aplica a orientação EXIF, converte para tons de cinza e reduz o
maior lado a 3000 px. A confiança é a média das confianças das palavras,
ponderada pelo número de caracteres, na escala de 0 a 100.

**0.08 — Licenças e compatibilidade** (verificadas na imagem Docker da API,
Python 3.13 e Debian trixie):

| Componente | Versão | Licença |
|---|---|---|
| zxing-cpp | 3.2.0.post1 | Apache-2.0 |
| Tesseract (`tesseract-ocr`, `libtesseract5`) | 5.5.0 | Apache-2.0 |
| Dados de idioma (`tesseract-ocr-por`) | 4.1.0 | Apache-2.0 |
| Leptonica (`libleptonica6`, dependência do Tesseract) | 1.84.1 | BSD de 2 cláusulas |
| Pillow | 13.0.0 | MIT-CMU |

Todas permitem uso comercial e redistribuição. A imagem da API passou de cerca
de 276 MB para 459 MB com o Tesseract. As versões Python estão fixadas em
`pyproject.toml` e `requirements-lock.txt`; os pacotes do Debian seguem a
imagem base fixada por digest e não têm versão própria fixada.

**Alternativas avaliadas.**

| Alternativa | Motivo para não adotar agora |
|---|---|
| pyzbar (ZBar) | Não lê Data Matrix, comum em etiquetas de transportadoras. |
| PaddleOCR, EasyOCR | Dependem de frameworks de aprendizado profundo pesados (PaddlePaddle, PyTorch), com imagem e consumo de memória muito maiores para o MVP. |
| Indra OCR | Código Apache-2.0, mas os pesos usam licença OpenRAIL-M modificada, com restrição por receita, e o português não é listado explicitamente. Pode ser comparado depois pela mesma porta `MotorOCR`. |
| Serviço externo (modelo com visão) | Envia fotos com dados pessoais a terceiros; fica como reserva desativada até avaliação de LGPD. |

**Pendências.** A qualidade da leitura só foi verificada com etiquetas geradas
nos testes. O limiar de confiança e as regras do interpretador devem ser
calibrados com o conjunto de etiquetas anonimizadas (0.09 e 0.10). Texto de
cabeça para baixo sem orientação EXIF não é lido pelo OCR, embora os códigos
sejam; a detecção de orientação do Tesseract pode ser avaliada nessa calibração.

## 6. Recomendações para as demais decisões

Estas recomendações são pontos de partida, **não aprovações nem resultados de
teste**. Manter os itens correspondentes do checklist abertos até que suas
condições sejam satisfeitas.

| Item | Recomendação e pendência |
|---|---|
| **0.01** | Iniciar em `recebeapi/` neste repositório, preservando o Docker do LaTeX; confirmar se a API terá repositório próprio. |
| **0.02** | Preferir armazenamento de objetos privado com metadados e referência no PostgreSQL; definir provedor, custos e implementação local. `bytea` é alternativa simples para MVP, não escolha já aprovada. |
| **0.04** | Aprovado; ver a seção 4. |
| **0.05** | Aprovado; ver a seção 4. |
| **0.06** | Aprovado; ver a seção 5. |
| **0.07** | Aprovado; ver a seção 5. |
| **0.08** | Aprovado; ver a seção 5. |
| **0.09** | Preparar conjunto com gabarito por campo e imagens de qualidade variada; definir tamanho e seleção antes da avaliação. Comparar as mesmas etiquetas nas condições previstas de WhatsApp e PWA. |
| **0.10** | Usar etiquetas sintéticas ou devidamente anonimizadas e sem credenciais ou dados pessoais reais desnecessários; validar origem, autorização e risco residual de reidentificação. |
| **0.12** | Usar identificador estável por evento, registrar tentativas e aplicar retentativa limitada com atraso crescente; projetar consumidores para repetição. Definir limites, janela de idempotência e tratamento de falha permanente antes de implementar. |
| **0.13** | Usar adaptador de WhatsApp simulado na demonstração, sem credenciais reais; isso não comprova integração nem entrega por um provedor real. |

## 7. Referências

- [Requisitos e regras de negócio](./4_requisitos.md).
- [Plano de desenvolvimento DDD](./2_plano-desenvolvimento-ddd-recebeapi.md).
- [Componentes propostos](./uml-componentes.md).
- [Modelo conceitual de domínio](./uml-classes-dominio.md).
