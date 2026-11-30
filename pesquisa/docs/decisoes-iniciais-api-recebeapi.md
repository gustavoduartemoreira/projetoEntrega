# Decisões e recomendações iniciais da RecebeAPI

**Status:** modelo inicial e contrato de planejamento; a aplicação ainda não
foi implementada. As recomendações identificadas como pendentes não estão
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

## 4. Recomendações para as demais decisões

Estas recomendações são pontos de partida, **não aprovações nem resultados de
teste**. Manter os itens correspondentes do checklist abertos até que suas
condições sejam satisfeitas.

| Item | Recomendação e pendência |
|---|---|
| **0.01** | Iniciar em `recebeapi/` neste repositório, preservando o Docker do LaTeX; confirmar se a API terá repositório próprio. |
| **0.02** | Preferir armazenamento de objetos privado com metadados e referência no PostgreSQL; definir provedor, custos e implementação local. `bytea` é alternativa simples para MVP, não escolha já aprovada. |
| **0.04** | Começar com menor privilégio: credenciais por condomínio e operação; cadastro, processamento e consulta devem ter permissões distintas. Aprovar matriz por tipo de cliente. |
| **0.05** | Emitir chaves aleatórias individuais, guardar apenas verificador seguro, mostrar o segredo somente na emissão e permitir rotação e revogação. A credencial da PWA no navegador pode ser copiada; avaliar um mecanismo adequado e seus riscos antes do uso real. |
| **0.06** | Avaliar ZXing-C++ e alternativas para QR Code e códigos de barras com as etiquetas disponíveis; escolher somente após medir leitura, compatibilidade e licença. |
| **0.07** | Avaliar Tesseract com idioma português, sujeito a compatibilidade, desempenho e qualidade da leitura. |
| **0.08** | Verificar licenças de bibliotecas, dependências nativas e dados de idioma das versões selecionadas; registrar evidências antes de fixá-las. |
| **0.09** | Preparar conjunto com gabarito por campo e imagens de qualidade variada; definir tamanho e seleção antes da avaliação. Comparar as mesmas etiquetas nas condições previstas de WhatsApp e PWA. |
| **0.10** | Usar etiquetas sintéticas ou devidamente anonimizadas e sem credenciais ou dados pessoais reais desnecessários; validar origem, autorização e risco residual de reidentificação. |
| **0.12** | Usar identificador estável por evento, registrar tentativas e aplicar retentativa limitada com atraso crescente; projetar consumidores para repetição. Definir limites, janela de idempotência e tratamento de falha permanente antes de implementar. |
| **0.13** | Usar adaptador de WhatsApp simulado na demonstração, sem credenciais reais; isso não comprova integração nem entrega por um provedor real. |

## 5. Referências

- [Requisitos e regras de negócio](./4_requisitos.md).
- [Plano de desenvolvimento DDD](./2_plano-desenvolvimento-ddd-recebeapi.md).
- [Componentes propostos](./uml-componentes.md).
- [Modelo conceitual de domínio](./uml-classes-dominio.md).
