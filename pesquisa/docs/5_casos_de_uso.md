# Casos de Uso do Projeto - RecebeAPI

## 1. Visão geral

Este documento descreve os casos de uso da RecebeAPI a partir de seus requisitos funcionais. A solução é um serviço de backend para receber fotos de etiquetas, identificar e validar dados, registrar encomendas, apoiar sua retirada e integrar-se a canais e sistemas externos. A API não substitui um sistema de gestão condominial nem oferece, por si só, uma interface nativa para porteiros e moradores.

Há três canais de entrada da foto, todos direcionados ao mesmo fluxo de processamento e registro:

| Canal | Cliente de entrada | Interação principal |
|---|---|---|
| A | WhatsApp, por meio do provedor integrado | O porteiro envia a foto e recebe a resposta no mesmo chat. |
| B1 | PWA de referência | O porteiro captura a imagem, pode conferir a leitura e envia a foto com credencial provisionada pelo condomínio. |
| B2 | Aplicativo condominial existente | O cliente envia a foto à API com uma API Key e uma chamada HTTP. |

O WhatsApp também é o canal prioritário para notificar o morador. Essa notificação é diferente dos webhooks de saída, que comunicam eventos da RecebeAPI a sistemas integradores. Nos casos de uso a seguir, “sistema” designa a RecebeAPI e “cliente externo” designa a aplicação que a integra.

## 2. Atores

### Porteiro
Envia fotos de etiquetas por um dos canais disponíveis, informa ou confirma dados quando necessário e registra a retirada da encomenda.

### Morador
Recebe a notificação da encomenda e, conforme o canal integrado, consulta sua situação ou informa a retirada.

### Aplicativo condominial / cliente integrador
Aplicação externa que envia fotos, consulta encomendas e pode receber eventos publicados pela RecebeAPI.

### PWA de referência
Cliente web demonstrativo que permite capturar e enviar a foto e, quando possível, ler códigos no próprio aparelho. Não é uma interface completa de gestão condominial.

### Provedor de WhatsApp
Serviço externo que encaminha à RecebeAPI mensagens e fotos recebidas e entrega as respostas e notificações enviadas pelo sistema.

### Síndico ou gestor autorizado
Consulta informações administrativas e relatórios, de acordo com as permissões definidas para o sistema.

### Agendador do sistema
Inicia verificações periódicas de encomendas pendentes para lembretes e expiração, quando essas funções estiverem habilitadas.

## 3. Regras comuns aos casos de uso

- Os três canais de entrada devem acionar o mesmo fluxo de negócio para processar e registrar a encomenda.
- Imagens aceitas incluem formatos comuns, como JPEG e PNG. A imagem deve permanecer referenciada para consulta conforme as regras de armazenamento do sistema.
- A leitura de QR Code e códigos de barras é tentada antes do OCR complementar. Os dados obtidos são validados antes do registro.
- Confiança de OCR inferior a 40%, divergência relevante ou dados inconsistentes exigem confirmação manual; uma imagem ilegível não gera uma encomenda definitiva.
- O sistema deve utilizar o local padrão configurado para o condomínio quando disponível; na ausência dele, o local deve ser informado no fluxo.
- Operações e eventos relevantes devem ser registrados com data e hora para rastreabilidade.
- A credencial provisionada pelo condomínio é exigida nos canais B1 (PWA) e B2 (aplicativo integrado). No canal WhatsApp, o remetente deve estar previamente cadastrado e vinculado a um condomínio, e a origem do webhook deve ser verificada.

## 4. Casos de uso

### UC-01 - Registrar encomenda a partir de uma foto

**Ator principal:** Porteiro, por um dos canais de entrada, ou aplicativo condominial\
**Objetivo:** Processar a etiqueta, validar os dados e registrar uma encomenda no fluxo comum aos três canais.\
**Pré-condições:**
- O porteiro ou cliente pode utilizar o canal de entrada.
- Para solicitações via API, a credencial deve ser válida e autorizada.
- Há dados mínimos de condomínio, unidade e moradores para validar a identificação.

**Fluxo principal:**
1. O porteiro envia uma foto da etiqueta; opcionalmente, informa a unidade junto da imagem.
2. O canal encaminha a imagem à RecebeAPI.
3. O sistema valida o formato e registra a referência à imagem recebida.
4. O sistema tenta localizar e decodificar QR Code ou código de barras.
5. O sistema executa OCR complementar para extrair informações textuais da etiqueta.
6. O sistema compara as fontes, valida os dados extraídos e associa a encomenda ao destinatário e à unidade.
7. O sistema utiliza o local padrão do condomínio ou solicita que o local seja informado.
8. Se os dados forem suficientes e consistentes, o sistema registra a encomenda, seu estado inicial e os eventos do processamento.
9. O sistema inicia o caso de uso UC-07 para notificar o morador.
10. O sistema devolve ao canal o resultado do processamento.

**Fluxos alternativos e exceções:**
- **A1 — Código não encontrado ou ilegível:** o sistema prossegue com o OCR e validação; a ausência de código, por si só, não impede o registro se os demais dados forem suficientes e confirmados.
- **A2 — Baixa confiança ou divergência:** o sistema solicita confirmação ou correção ao porteiro pelo canal de origem. O registro só continua após a confirmação dos dados necessários.
- **A3 — Unidade informada junto à foto:** o sistema usa esse dado como referência para validar a identificação; uma inconsistência exige confirmação.
- **A4 — Imagem ilegível:** o sistema não registra a encomenda e solicita o envio de uma nova foto.
- **A5 — Dados obrigatórios incompletos ou inconsistentes:** o sistema informa quais dados precisam ser confirmados e não cria um registro definitivo até a resolução.
- **A6 — Formato não aceito:** o sistema rejeita a imagem e informa os formatos aceitos.
- **A7 — Falha no processamento:** o sistema informa que o registro não foi concluído e mantém o erro rastreável, sem responder como se a encomenda tivesse sido registrada.

**Pós-condição:** A encomenda fica registrada com dados validados, local de armazenamento e histórico do processamento, ou o solicitante recebe o motivo pelo qual o registro não foi concluído.

### UC-02 - Receber foto pelo WhatsApp

**Ator principal:** Porteiro\
**Atores de apoio:** Provedor de WhatsApp, RecebeAPI\
**Pré-condições:** O número de origem está cadastrado e vinculado a um condomínio; o webhook recebido tem origem validada.

**Fluxo principal:**
1. O porteiro envia uma foto da etiqueta ao número integrado.
2. O provedor encaminha a mensagem à RecebeAPI por webhook.
3. O sistema valida a origem do webhook e verifica se o número remetente está autorizado.
4. O sistema encaminha a foto ao UC-01.
5. A RecebeAPI responde no mesmo chat com o resumo do registro ou com um pedido curto de confirmação.
6. Se solicitada, a confirmação do porteiro é associada ao processamento pendente e o fluxo é retomado.

**Fluxos alternativos e exceções:**
- **A1 — Origem do webhook inválida:** o sistema rejeita a solicitação e registra a ocorrência.
- **A2 — Número não cadastrado ou sem vínculo com condomínio:** o sistema não inicia o registro e informa que o remetente não está autorizado, quando seguro e suportado pelo canal.
- **A3 — Mensagem sem imagem ou com tipo não aceito:** o sistema solicita o envio de uma foto válida.
- **A4 — Confirmação não recebida:** o sistema mantém o processamento pendente conforme a política definida para o canal; não registra dados que exijam confirmação.
- **A5 — Provedor indisponível:** a solicitação ou resposta não é considerada entregue; a falha fica registrada para acompanhamento.

**Pós-condição:** O porteiro recebe um resumo do resultado ou uma solicitação de ação; nenhuma mensagem não autorizada gera registro.

### UC-03 - Enviar foto pela PWA de referência

**Ator principal:** Porteiro\
**Ator de apoio:** PWA de referência

**Pré-condição:** A PWA utiliza credencial de acesso provisionada pelo condomínio; o porteiro não precisa criar uma conta pessoal.

**Fluxo principal:**
1. O porteiro abre a PWA e inicia a captura da etiqueta pela câmera; a PWA não aplica compressão adicional antes do envio.
2. A PWA captura a imagem e pode tentar ler QR Code ou código de barras no aparelho.
3. Quando houver leitura, a PWA apresenta os dados para confirmação ou correção em uma interação simples. A leitura feita no servidor é a fonte autoritativa.
4. O porteiro confirma ou corrige os dados apresentados e envia a foto.
5. A PWA encaminha a foto e, quando disponível, os dados confirmados à RecebeAPI.
6. A RecebeAPI executa o UC-01 e retorna o resultado à PWA.
7. A PWA apresenta o resumo ou a solicitação de confirmação adicional.

**Fluxos alternativos e exceções:**
- **A1 — Código não lido no aparelho:** a PWA permite enviar a foto para processamento no servidor.
- **A2 — Porteiro corrige a leitura:** os dados corrigidos são encaminhados como informação a validar, sem dispensar as validações do servidor.
- **A3 — Permissão de câmera negada ou captura indisponível:** a PWA informa a condição e, se suportado, permite selecionar uma foto existente.
- **A4 — Foto sem qualidade suficiente:** aplica-se o fluxo alternativo A4 do UC-01.

**Pós-condição:** A PWA apresenta o resultado do processamento; a interface permanece um cliente de referência, não um produto completo de gestão.

### UC-04 - Enviar foto por aplicativo condominial

**Ator principal:** Aplicativo condominial / cliente integrador\
**Pré-condições:** O cliente possui API Key válida e autorizada e conhece o contrato documentado da API.

**Fluxo principal:**
1. O aplicativo envia uma requisição HTTP para o endpoint de registro, incluindo a imagem e a API Key.
2. Opcionalmente, inclui a unidade associada à foto.
3. A RecebeAPI autentica e autoriza a solicitação.
4. A RecebeAPI encaminha a imagem ao UC-01.
5. A API retorna o resultado do processamento e o identificador da encomenda, quando registrada.

**Fluxos alternativos e exceções:**
- **A1 — API Key ausente, inválida ou sem permissão:** a API rejeita a solicitação.
- **A2 — Requisição ou imagem inválida:** a API retorna erro indicando a entrada a corrigir.
- **A3 — Confirmação humana necessária:** a API informa que o processamento depende de confirmação por um canal habilitado; não finaliza o registro com dados incertos.
- **A4 — Erro de processamento ou integração:** a API retorna falha explícita, sem gerar resposta de sucesso para um registro não concluído.

**Pós-condição:** A encomenda é registrada ou o cliente recebe uma resposta de erro/pendência que pode tratar de acordo com seu contrato de integração.

### UC-05 - Processar e confirmar dados lidos da etiqueta

**Ator principal:** Porteiro\
**Atores de apoio:** Serviço de leitura de códigos, mecanismo de OCR\
**Relação:** Subfluxo incluído no UC-01 quando necessário.

**Fluxo principal:**
1. O sistema lê QR Code e códigos de barras presentes na imagem.
2. O sistema executa OCR complementar para extrair texto.
3. O sistema compara os identificadores decodificados com os dados textuais e com o cadastro mínimo disponível.
4. O sistema verifica formato, consistência e confiança dos dados.
5. Se os dados necessários forem consistentes, o fluxo prossegue para o registro.

**Fluxos alternativos e exceções:**
- **A1 — Confiança de OCR inferior a 40% ou divergência relevante entre fontes:** o sistema pede ao porteiro que confirme ou corrija os campos relevantes.
- **A2 — Porteiro confirma ou corrige os dados:** o sistema registra a confirmação e prossegue para o UC-01.
- **A3 — Porteiro não consegue validar ou dados permanecem incompatíveis:** o sistema não registra a encomenda e informa a necessidade de nova análise.
- **A4 — Nenhuma fonte fornece dados suficientes:** o sistema solicita outra foto ou os dados mínimos para identificação, sem criar um registro definitivo.

**Pós-condição:** Os dados usados no registro são rastreáveis às fontes de leitura e, quando aplicável, à confirmação humana.

### UC-06 - Registrar ou alterar local de armazenamento

**Ator principal:** Porteiro\
**Pré-condição:** A encomenda existe ou está sendo registrada.

**Fluxo principal:**
1. O sistema verifica se há local padrão configurado para o condomínio.
2. Se houver, associa esse local à encomenda; caso contrário, solicita ao porteiro que informe onde o pacote foi guardado.
3. O sistema valida que o local foi informado e associa-o à encomenda.
4. Quando o local for alterado depois do registro, o sistema grava a alteração no histórico.

**Fluxos alternativos e exceções:**
- **A1 — Local não informado e sem padrão configurado:** o sistema não conclui o registro como completo e solicita a informação.
- **A2 — Local alterado:** a encomenda mantém o novo local como atual e o histórico registra a mudança e sua data e hora.

**Pós-condição:** O local atual pode ser consultado e as alterações permanecem rastreáveis.

### UC-07 - Notificar morador sobre encomenda recebida

**Ator principal:** RecebeAPI\
**Atores de apoio:** Morador, provedor de WhatsApp\
**Pré-condição:** A encomenda foi registrada e há dados de contato suficientes para o canal disponível.

**Fluxo principal:**
1. O registro concluído inicia a notificação.
2. O sistema prepara a mensagem com as informações necessárias, incluindo local de retirada.
3. O sistema solicita ao provedor o envio prioritário por WhatsApp.
4. O sistema registra a tentativa e o resultado informado pelo provedor.
5. O morador recebe a mensagem quando o provedor confirma a entrega.

**Fluxos alternativos e exceções:**
- **A1 — Falha ou indisponibilidade do provedor:** o registro da encomenda é preservado, a falha de notificação é registrada e o envio pode ser repetido conforme a política definida.
- **A2 — Contato inexistente ou inválido:** a encomenda permanece registrada e o sistema informa a necessidade de corrigir o cadastro ou usar um canal disponível.
- **A3 — Entrega não confirmada:** o sistema distingue a tentativa de envio da confirmação de entrega e não afirma que o morador recebeu a mensagem.

**Pós-condição:** A encomenda e o estado da notificação ficam registrados separadamente.

### UC-08 - Consultar status da encomenda

**Ator principal:** Morador, porteiro ou cliente integrador\
**Pré-condição:** O solicitante utiliza um canal autorizado.

**Fluxo principal:**
1. O solicitante informa um identificador permitido, como código da encomenda, unidade, morador ou código de rastreio.
2. O canal encaminha a consulta à RecebeAPI.
3. O sistema valida a autorização e localiza os registros correspondentes.
4. O sistema retorna o status atual e as informações de consulta autorizadas.

**Fluxos alternativos e exceções:**
- **A1 — Nenhum registro encontrado:** o sistema informa que não localizou encomenda correspondente.
- **A2 — Mais de um registro corresponde aos filtros:** o sistema retorna resultados distinguíveis ou solicita um filtro mais específico.
- **A3 — Solicitante sem autorização:** o sistema rejeita o acesso sem expor dados de terceiros.

**Pós-condição:** O solicitante recebe o estado atual sem alterar a encomenda.

### UC-09 - Consultar histórico de eventos da encomenda

**Ator principal:** Síndico/gestor autorizado, porteiro ou sistema externo autorizado\
**Objetivo:** Consultar a trilha de processamento e as mudanças de estado para auditoria ou suporte.

**Fluxo principal:**
1. O solicitante identifica a encomenda ou o conjunto de registros que tem autorização para consultar.
2. O sistema recupera os eventos associados ao ciclo de vida da encomenda.
3. O sistema apresenta, em ordem cronológica, data e hora, etapa, estado e ação registrada.
4. Quando disponíveis, são indicados o resultado da leitura de código/OCR, a confirmação humana, as tentativas de notificação, as mudanças de local e a retirada.

**Fluxos alternativos e exceções:**
- **A1 — Histórico inexistente ou incompleto:** o sistema informa a disponibilidade dos dados sem inferir etapas que não foram registradas.
- **A2 — Solicitante sem autorização:** o sistema rejeita a consulta e não revela dados da encomenda.
- **A3 — Consulta de vários registros:** o sistema aplica os filtros autorizados e permite identificar a qual encomenda pertence cada evento.

**Pós-condição:** A trilha de auditoria é apresentada sem alteração dos registros.

### UC-10 - Confirmar retirada da encomenda

**Ator principal:** Porteiro ou morador por canal habilitado\
**Pré-condição:** A encomenda está em um estado que permite retirada.

**Fluxo principal:**
1. O ator seleciona ou identifica a encomenda.
2. O sistema verifica o estado atual e a autorização do solicitante.
3. O ator confirma a retirada.
4. O sistema registra data e hora, identidade do responsável quando disponível e atualiza o estado para retirada.
5. O sistema registra o evento no histórico e impede novas notificações de chegada para essa encomenda.

**Fluxos alternativos e exceções:**
- **A1 — Encomenda já retirada:** o sistema informa o estado existente e não duplica a confirmação.
- **A2 — Estado incompatível ou encomenda inexistente:** o sistema rejeita a operação e mantém o histórico sem alteração.
- **A3 — Identidade do responsável não disponível:** o sistema registra a retirada com os dados disponíveis, conforme as regras de autorização.

**Pós-condição:** A encomenda deixa de ser pendente e a retirada fica rastreável.

### UC-11 - Enviar lembrete ou expirar encomenda pendente

**Ator principal:** Agendador do sistema\
**Atores de apoio:** Morador, provedor de WhatsApp

**Fluxo principal:**
1. O agendador verifica encomendas ainda não retiradas.
2. O sistema compara o tempo desde o registro com os prazos configurados.
3. Quando aplicável, envia um lembrete ao morador.
4. Quando o prazo de expiração for atingido, atualiza o estado da encomenda e registra o evento.
5. O sistema registra tentativas e resultados de notificações associadas ao lembrete.

**Fluxos alternativos e exceções:**
- **A1 — Encomenda já retirada ou expirada:** o sistema não envia lembrete nem repete a transição de estado.
- **A2 — Envio do lembrete falha:** a falha é registrada sem alterar indevidamente o estado da encomenda.
- **A3 — Prazos não configurados:** o sistema usa os prazos de referência do projeto (lembrete em 24 horas e expiração em 48 horas), salvo configuração explícita do condomínio.

**Pós-condição:** Lembretes, expiração e falhas relacionadas ficam registrados no histórico.

### UC-12 - Publicar eventos para sistemas integradores por webhook

**Ator principal:** Sistema integrador\
**Ator de apoio:** RecebeAPI\
**Pré-condição:** O endereço de destino e os eventos de interesse foram configurados e o sistema integrador pode validar a origem das notificações.

**Fluxo principal:**
1. Ocorre um evento de domínio, como registro, notificação, retirada ou expiração.
2. A RecebeAPI prepara uma mensagem com o evento e os identificadores necessários.
3. A RecebeAPI envia o webhook ao endereço configurado.
4. O sistema integrador recebe e processa o evento.
5. A RecebeAPI registra a tentativa e o resultado da entrega.

**Fluxos alternativos e exceções:**
- **A1 — Endpoint indisponível ou resposta de erro:** a tentativa é registrada e o reenvio segue a política definida, sem perder o evento de domínio.
- **A2 — Evento duplicado:** o sistema integrador pode reconhecer o identificador do evento e evitar efeitos duplicados.
- **A3 — Endereço não configurado:** nenhum envio é feito; o evento permanece disponível conforme a capacidade de consulta e retenção implementada.

**Pós-condição:** A tentativa de comunicação externa é rastreável e não altera por si só o estado da encomenda.

### UC-13 - Gerar relatório de encomendas

**Ator principal:** Síndico ou gestor autorizado

**Fluxo principal:**
1. O ator solicita um relatório e informa filtros disponíveis, como período e unidade.
2. O sistema verifica a autorização e seleciona os registros correspondentes.
3. O sistema consolida encomendas recebidas, retiradas e pendentes.
4. O sistema apresenta ou exporta o resultado no formato disponibilizado.

**Fluxos alternativos e exceções:**
- **A1 — Nenhum registro no período:** o sistema apresenta um resultado vazio, sem inventar indicadores.
- **A2 — Filtros inválidos ou intervalo excessivo:** o sistema informa os parâmetros a corrigir.
- **A3 — Sem autorização:** o sistema rejeita a consulta.

**Pós-condição:** O relatório reflete os registros disponíveis e os filtros aplicados.

### UC-14 - Registrar várias encomendas em sequência

**Ator principal:** Porteiro\
**Atores de apoio:** Canal de entrada utilizado, RecebeAPI\
**Objetivo:** Reduzir o esforço quando várias encomendas são recebidas em sequência.

**Fluxo principal:**
1. O porteiro envia fotos consecutivas pelo mesmo canal.
2. O sistema processa cada foto de forma independente pelo UC-01.
3. O sistema associa cada resultado à respectiva encomenda ou pendência.
4. Ao final da sequência, o sistema apresenta um resumo com os registros concluídos e as fotos que exigem nova tentativa ou confirmação.

**Fluxos alternativos e exceções:**
- **A1 — Uma foto falha no processamento:** os demais itens continuam sendo processados; o resumo identifica a falha sem apresentá-la como sucesso.
- **A2 — Uma ou mais fotos exigem confirmação:** o resumo identifica quais itens aguardam ação do porteiro.
- **A3 — Envio interrompido:** o sistema retorna os resultados já obtidos e não presume que fotos não recebidas foram processadas.

**Pós-condição:** Cada foto possui resultado individual rastreável e o porteiro recebe um resumo da sequência.

### UC-15 - Manter cadastro mínimo para identificação

**Ator principal:** Operador autorizado do condomínio ou sistema integrador\
**Objetivo:** Manter os dados mínimos usados para autorizar porteiros e validar moradores e unidades.

**Fluxo principal:**
1. O ator autorizado envia ou atualiza dados de porteiros, moradores e unidades por mecanismo disponibilizado pelo sistema.
2. O sistema valida os dados recebidos e a autorização do solicitante.
3. O sistema registra ou atualiza os dados necessários à identificação.
4. O sistema disponibiliza os dados para validação nos casos de registro e consulta.

**Fluxos alternativos e exceções:**
- **A1 — Dados inválidos ou incompletos:** o sistema informa os campos que precisam de correção e não aplica uma atualização inconsistente.
- **A2 — Solicitante sem autorização:** o sistema rejeita a operação.
- **A3 — Atualização conflitante:** o sistema informa o conflito e preserva os dados até que seja resolvido.

**Pós-condição:** O cadastro mínimo fica disponível para as operações autorizadas, com alterações rastreáveis.

## 5. Rastreabilidade entre casos de uso e requisitos

| Caso de uso | Requisitos funcionais relacionados |
|---|---|
| UC-01 — Registrar encomenda por foto | RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-15 |
| UC-02 — Receber foto pelo WhatsApp | RF-16 |
| UC-03 — Enviar foto pela PWA | RF-17 |
| UC-04 — Enviar foto por aplicativo condominial | RF-13, RF-14, RF-18 |
| UC-05 — Processar e confirmar dados da etiqueta | RF-02, RF-03, RF-04, RF-05 |
| UC-06 — Registrar ou alterar local de armazenamento | RF-06, RF-19 |
| UC-07 — Notificar morador | RF-07 |
| UC-08 — Consultar status | RF-09 |
| UC-09 — Consultar histórico | RF-09, RF-15 |
| UC-10 — Confirmar retirada | RF-10, RF-15 |
| UC-11 — Lembrete ou expiração | RF-11 |
| UC-12 — Webhook de saída | RF-08 |
| UC-13 — Gerar relatório | RF-12 |
| UC-14 — Várias encomendas em sequência | RF-19 |
| UC-15 — Manter cadastro mínimo | RF-20 |

## 6. Casos prioritários para o MVP

Os requisitos identificam como essenciais para o MVP o recebimento e processamento da foto, a leitura de códigos, o OCR complementar, a confirmação de dados incertos, o registro, a definição do local, a notificação e a confirmação de retirada. Os canais B1 (PWA de referência) e B2 (API para aplicativos existentes) também estão entre as prioridades. O canal A (WhatsApp) está previsto com adaptador simulado nos testes.

Consulta de status e histórico e webhooks fazem parte dos requisitos essenciais do MVP. Lembretes e expiração, relatórios e processamento em sequência são evolução após o MVP. O cadastro mínimo permanece entre os requisitos essenciais; ampliações além dos dados necessários à identificação devem respeitar a priorização do projeto.

## 7. Observações para detalhamento posterior

- Definir como serão configurados os prazos de lembrete e expiração e quais são as transições de estado permitidas.
- Aplicar a regra de confirmação prevista nos requisitos: confiança de OCR inferior a 40% ou divergência relevante exige confirmação; a escala usada é de 0 a 100.
- Especificar a política de reenvio de notificações e webhooks, bem como a identificação de eventos duplicados.
- Definir os perfis e permissões de consulta, cadastro e operação por canal.
- Definir a interface de manutenção do cadastro mínimo e a política de retenção das imagens e dos eventos.
