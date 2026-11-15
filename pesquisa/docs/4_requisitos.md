# Requisitos do Projeto — RecebeAPI

## 1. Visão geral e escopo

O RecebeAPI é um serviço de backend para receber fotos de etiquetas, identificar e validar dados, registrar encomendas em condomínios e notificar os moradores. Não substitui um sistema de gestão condominial e não fornece uma interface completa de gestão.

Os três canais de entrada da foto devem levar ao mesmo fluxo de processamento e registro:

| Canal | Cliente | Autenticação e interação |
|---|---|---|
| **A — WhatsApp** | Provedor integrado | O porteiro envia a foto ao número do serviço. O sistema valida o remetente e responde no mesmo chat. |
| **B1 — PWA de referência** | Cliente web demonstrativo | O porteiro captura e envia a foto pelo navegador e pode confirmar ou corrigir a leitura. A PWA usa credencial de acesso provisionada pelo condomínio; não exige criação de conta pessoal. |
| **B2 — Aplicativo existente** | Aplicativo condominial | O cliente envia a foto à API com uma API Key e uma chamada HTTP. |

O WhatsApp também é o canal prioritário para notificar o morador. Esse envio é distinto dos webhooks de saída, que comunicam eventos do domínio aos sistemas integradores. A PWA é um cliente de demonstração e não um produto de interface condominial.

O MVP será demonstrado em ambiente controlado, sem produção nem clientes reais. Requisitos de escala de produção e metas de SLA não fazem parte do escopo atual.

## 2. Requisitos funcionais

### RF-01 — Receber e armazenar a referência da foto

- O sistema deve aceitar fotos de etiquetas em formatos comuns, incluindo JPEG e PNG.
- O sistema deve manter uma referência à imagem recebida para consulta e rastreabilidade, de acordo com a política de armazenamento definida para o MVP.
- O sistema deve informar explicitamente quando o formato ou a imagem não puderem ser processados.

### RF-02 — Ler QR Code e códigos de barras

- O sistema deve tentar ler QR Codes e códigos de barras antes do OCR no processamento do servidor.
- Quando presente e válido, o conteúdo do código deve ser usado como fonte prioritária de identificadores da encomenda, unidade, destinatário ou rastreamento.
- A ausência de código legível não deve, por si só, impedir a tentativa de OCR.
- O resultado da leitura deve permanecer associado ao processamento da imagem.

### RF-03 — Extrair dados por OCR

- O sistema deve executar OCR complementar para extrair texto da etiqueta, incluindo, quando disponível, destinatário, remetente, unidade, código de rastreamento e transportadora.
- O sistema deve registrar os campos extraídos e o indicador de confiança fornecido pelo mecanismo de leitura.
- Para aplicar as regras de validação, o indicador de confiança deve ser representado em escala documentada de 0 a 100, em que 100 representa a confiança máxima informada pelo mecanismo. Essa escala não deve ser apresentada como probabilidade de acerto sem calibração experimental.

### RF-04 — Validar leituras e solicitar confirmação

- O sistema deve verificar a consistência dos dados extraídos por código, OCR e cadastro de moradores/unidades antes do registro definitivo.
- No fluxo previsto para o MVP, confiança de OCR inferior a 40% ou divergência entre fontes que afete a identificação da encomenda deve exigir confirmação ou correção pelo porteiro.
- Se não houver código legível, o OCR pode fundamentar o registro quando os dados necessários forem suficientes, consistentes e validados.
- Se a imagem estiver ilegível ou não houver dados suficientes após a confirmação, o sistema não deve registrar uma encomenda definitiva e deve solicitar nova foto ou correção.
- A ausência de código, uma falha de OCR ou uma confirmação pendente deve ser registrada como resultado do processamento, sem resposta que indique sucesso de registro.

### RF-05 — Registrar encomenda

- O sistema deve criar o registro definitivo somente após validar os dados necessários, incluindo a associação a uma unidade e a um destinatário identificado conforme as regras do condomínio.
- O registro deve conter, quando disponíveis e aplicáveis, unidade, destinatário, remetente, código de rastreamento, local de armazenamento, estado e referência à imagem.
- Uma solicitação que aguarda confirmação pode ter um identificador de processamento pendente, mas não deve ser apresentada como encomenda definitivamente registrada.
- O sistema deve registrar o estado inicial e o evento de registro da encomenda.

### RF-06 — Definir e alterar o local de armazenamento

- O sistema deve associar à encomenda um local de armazenamento válido.
- O condomínio pode configurar um local padrão, utilizado quando o porteiro não informar outro local.
- O sistema deve registrar alterações posteriores do local, preservando o local atual e o histórico da mudança.

### RF-07 — Notificar o morador

- Após o registro definitivo, o sistema deve solicitar o envio de uma notificação ao morador, prioritariamente por WhatsApp.
- A mensagem deve incluir as informações necessárias à retirada, especialmente a unidade e o local de armazenamento.
- O envio deve ser isolado por um adaptador para não acoplar as regras do domínio ao provedor.
- O sistema deve registrar o estado da tentativa de envio. Falha ou indisponibilidade do provedor não deve desfazer o registro da encomenda nem ser apresentada como entrega confirmada.
- Fotografias da encomenda não são obrigatórias na notificação; seu compartilhamento só deve ocorrer se houver necessidade definida e autorização correspondente.

### RF-08 — Publicar eventos por webhook

- O sistema deve permitir configurar endpoints de webhook para clientes integradores autorizados.
- Quando habilitado, deve publicar eventos de domínio, incluindo registro, notificação, retirada, expiração e alteração de local; falhas de OCR podem ser expostas como evento técnico, sem dados pessoais desnecessários.
- O sistema deve registrar tentativas e resultados de entrega dos webhooks. A política de retentativa e identificação de eventos deve ser documentada.
- Webhooks de saída não substituem o webhook de entrada usado pelo provedor de WhatsApp.

### RF-09 — Consultar status e histórico

- O sistema deve permitir consultar o estado atual da encomenda e seu histórico de eventos por endpoints da API.
- As consultas podem usar filtros por unidade, morador, período, estado ou código de rastreamento.
- O sistema deve limitar os resultados aos dados do condomínio e às permissões do solicitante, sem revelar registros de terceiros não autorizados.
- O histórico deve apresentar apenas etapas e ações efetivamente registradas.

### RF-10 — Confirmar retirada

- O sistema deve permitir que um ator autorizado confirme a retirada por um canal habilitado.
- A confirmação deve atualizar o estado da encomenda e registrar data e hora; a identidade do responsável deve ser registrada quando disponível e autorizada.
- Uma encomenda já retirada não deve receber nova confirmação de retirada nem uma nova notificação de chegada.

### RF-11 — Lembrar ou expirar encomenda pendente

- O sistema deve identificar encomendas não retiradas conforme a política de prazos configurada.
- A política de referência prevê lembrete após 24 horas sem retirada e expiração após 48 horas; os prazos podem ser configurados por condomínio.
- O sistema deve registrar lembretes, transições para expirada e falhas de notificação no histórico.
- Esta funcionalidade está planejada para evolução após o MVP.

### RF-12 — Gerar relatórios

- O sistema deve fornecer, por API e para solicitantes autorizados, relatórios de encomendas recebidas, retiradas e pendentes com filtros definidos.
- O relatório deve apoiar consultas administrativas e auditoria, sem pressupor uma interface ou dashboard.
- Relatórios estão planejados para evolução após o MVP.

### RF-13 — Autenticar e autorizar clientes por API Key

- O sistema deve exigir credencial válida nas chamadas autenticadas à API.
- Clientes devem ter acesso somente às operações e aos dados autorizados para o condomínio associado à credencial.
- Solicitações sem credencial válida ou sem autorização devem ser rejeitadas.
- API Keys são usadas nos canais B1 e B2; o canal A utiliza validação do webhook do provedor e autorização do número de WhatsApp cadastrado.

### RF-14 — Documentar a API para integração

- O sistema deve disponibilizar documentação técnica dos endpoints e contratos de dados, preferencialmente no formato OpenAPI.
- A documentação deve indicar autenticação, entradas, respostas, erros e fluxos que exigem confirmação.
- Devem ser incluídos exemplos mínimos de integração em `curl` e Python.

### RF-15 — Manter rastreabilidade

- O sistema deve registrar data e hora dos eventos relevantes, incluindo recebimento da foto, leituras, confirmação humana, registro, mudanças de local, notificações e retirada.
- O sistema deve permitir relacionar cada encomenda às etapas e resultados que levaram ao registro.
- Informações sensíveis, credenciais e conteúdo integral de imagens ou mensagens não devem ser incluídos em logs operacionais sem necessidade justificada.

### RF-16 — Receber foto pelo WhatsApp (canal A)

- O sistema deve receber mensagens e fotos por webhook do provedor de WhatsApp.
- O sistema deve verificar a origem do webhook e aceitar registros apenas de números previamente cadastrados e vinculados a um condomínio.
- O sistema deve responder no mesmo chat com o resumo do resultado ou com pedido curto de confirmação/nova foto.
- A integração deve ficar atrás de um adaptador substituível.

### RF-17 — Disponibilizar PWA de referência (canal B1)

- O projeto deve disponibilizar uma PWA de demonstração para capturar e enviar a foto e apresentar o resultado da leitura para confirmação ou correção.
- A PWA não deve aplicar compressão adicional à imagem capturada antes do envio.
- A PWA deve usar HTTPS quando servida fora de ambiente local, para permitir acesso à câmera nos navegadores compatíveis.
- As chamadas da PWA à API devem usar uma credencial provisionada pelo condomínio e com acesso restrito; não deve ser exigida criação de conta pessoal pelo porteiro.
- A leitura executada no cliente pode auxiliar o fluxo, mas o servidor deve validar os dados antes do registro definitivo.
- A PWA é um cliente de referência; painel de gestão e enquadramento guiado avançado não fazem parte do MVP.

### RF-18 — Integrar aplicativo condominial existente (canal B2)

- Um aplicativo condominial deve conseguir enviar uma foto por uma chamada HTTP autenticada com API Key.
- A integração mínima deve usar o endpoint documentado de recebimento da foto e informar a unidade quando disponível.
- O sistema deve devolver resultado explícito de registro concluído, confirmação pendente ou falha.

### RF-19 — Reduzir o esforço do porteiro

| Mecanismo | Requisito | Prioridade |
|---|---|---|
| Local padrão por condomínio | Usar local configurado quando o porteiro não indicar outro. | MVP |
| Confirmação curta | Permitir confirmação ou correção com resposta simples no canal, quando suportado. | MVP |
| Unidade junto da foto | Aceitar unidade como dado opcional para validar ou complementar a leitura. | MVP |
| Rejeição de foto ilegível | Solicitar nova foto sem criar registro definitivo. | MVP; detalhado em RF-04 |
| Várias fotos em sequência | Processar cada imagem e apresentar resumo individual dos resultados. | Evolução; não obrigatório no MVP |

### RF-20 — Manter cadastro mínimo

- O sistema deve permitir a integração dos dados mínimos de porteiros autorizados, moradores e unidades necessários à identificação e à autorização por condomínio.
- O cadastro deve ser mantido por mecanismo autenticado de integração; não se pressupõe uma interface administrativa completa.
- Dados inválidos ou conflitantes não devem substituir cadastros válidos sem validação.

## 3. Requisitos não funcionais

### RNF-01 — Tempo de resposta

- Em cenários típicos de registro automático, o tempo entre o recebimento da foto pelo serviço e a criação do registro definitivo deve ser inferior a 30 segundos, conforme a meta M-04.
- O tempo deve ser medido em testes de integração com conjunto de imagens definido. Fluxos que aguardam confirmação humana e indisponibilidades de serviços externos devem ser reportados separadamente.

### RNF-02 — Ambiente e disponibilidade do MVP

- O MVP deve ser executável em ambiente controlado e reproduzível, conforme a configuração definida para demonstração e testes.
- Não há meta de SLA, disponibilidade de produção ou atendimento a clientes reais definida neste trabalho.

### RNF-03 — Segurança de acesso e dados

- As chamadas da API e da PWA fora de ambiente local devem usar HTTPS.
- Credenciais devem ser protegidas e não podem ser devolvidas em respostas ou registradas em logs.
- O sistema deve aplicar autenticação e autorização por canal, condomínio e operação, bem como validar a origem dos webhooks recebidos.
- Arquivos recebidos devem ser validados quanto ao tipo e às condições de processamento antes de serem aceitos.
- Dados de moradores e imagens devem ser acessíveis apenas a operações autorizadas e tratados conforme finalidade e necessidade.

### RNF-04 — Usabilidade e esforço

- Nos fluxos A e B1, o porteiro deve conseguir iniciar o registro enviando/capturando a foto e, quando necessário, realizar no máximo uma confirmação curta, conforme M-05.
- O porteiro não deve precisar criar uma conta pessoal nem instalar um aplicativo adicional.
- A credencial exigida nos canais autenticados deve ser provisionada pelo condomínio; a existência dessa credencial não deve ser confundida com criação de conta pessoal.

### RNF-05 — Escalabilidade

- O MVP deve ser avaliado apenas no volume necessário à demonstração e ao conjunto de testes.
- Escala para grandes volumes, filas de processamento e metas de produção ficam fora do MVP e devem ser avaliadas em evolução futura.

### RNF-06 — Observabilidade e diagnóstico

- O sistema deve registrar resultados de leitura de código e OCR separadamente, além de falhas de processamento, notificações e webhooks.
- Logs e métricas devem apoiar diagnóstico sem expor API Keys, dados pessoais desnecessários ou conteúdo integral de imagens.
- A cobertura das regras de negócio por testes deve ser reportada conforme M-08.

### RNF-07 — Documentação e integração

- A documentação da API deve permitir que um desenvolvedor compreenda os endpoints e execute um exemplo mínimo de envio de foto.
- O esforço de integração do canal B2 deve ser avaliado pelo exemplo de cliente definido em M-06.

### RNF-08 — Avaliação da qualidade da leitura e da imagem

- A avaliação deve usar um conjunto de etiquetas com gabarito conhecido e informar o acerto por campo (destinatário, unidade e rastreamento), a taxa de confirmação manual e a taxa de identificação incorreta, conforme M-01 a M-03.
- O impacto da qualidade de imagem deve ser comparado usando as mesmas etiquetas capturadas/enviadas por WhatsApp como foto, WhatsApp como documento e PWA, conforme M-07.
- Os resultados devem descrever o conjunto de imagens e as condições de teste; não devem generalizar para imagens ou ambientes não avaliados.

## 4. Regras de negócio

- Uma encomenda só pode ser registrada definitivamente quando houver destinatário e unidade validados conforme o cadastro do condomínio.
- QR Code e códigos de barras são lidos antes do OCR no servidor; quando válidos e consistentes, são fontes prioritárias de identificadores.
- Confiança OCR inferior a 40% ou divergência relevante entre fontes exige confirmação humana antes do registro definitivo.
- Uma encomenda retirada não pode voltar a estado pendente nem receber nova notificação de chegada.
- Os estados devem seguir transições válidas do ciclo de vida; falha de notificação não significa falha de registro.
- Um código não legível não impede automaticamente o registro se os demais dados forem identificados e validados.
- Foto ilegível ou dados não confirmados não geram encomenda definitiva.
- Todos os canais de entrada usam o mesmo fluxo de negócio.
- No canal A, apenas remetentes cadastrados e associados a um condomínio podem iniciar registros; nos canais B1 e B2, exige-se credencial provisionada e autorizada.
- O morador deve ser notificado prioritariamente por WhatsApp, sem exigir instalação de novo aplicativo.
- O serviço é backend de integração e não substitui o porteiro ou um sistema completo de gestão condominial.

## 5. Priorização

| Prioridade | Requisitos |
|---|---|
| **Essenciais para o MVP** | RF-01 a RF-10; RF-13 a RF-18; RF-19 (local padrão, confirmação curta, unidade opcional e rejeição de foto ilegível); RF-20. O canal A pode usar adaptador simulado nos testes. |
| **Evolução após o MVP** | RF-11 (lembretes e expiração); RF-12 (relatórios); RF-19 (várias fotos em sequência). |
| **Fora do escopo atual** | Dashboard, SDKs, SMS, filas de produção, suporte a grandes volumes, produção com clientes reais e gestão condominial completa. |

## 6. Rastreabilidade com o Lean Inception v3

Os requisitos derivam do [Lean Inception v3](./1_lean_inception_v3.md). Os identificadores P-xx, F-xx e M-xx referem-se às personas, funcionalidades e métricas desse documento.

| Requisito | Funcionalidade | Persona principal | Observação |
|---|---|---|---|
| RF-01 | F-01 | P-02 | Recebimento e referência da foto |
| RF-02 | F-02 | P-02 | QR Code e código de barras |
| RF-03 | F-03 | P-02 | OCR e indicador de confiança |
| RF-04 | F-04, F-23 | P-02 | Validação, confirmação e rejeição de foto ilegível |
| RF-05 | F-05 | P-02, P-04 | Registro e ciclo de vida |
| RF-06 | F-06, F-20 | P-02 | Local e local padrão |
| RF-07 | F-07 | P-03 | Notificação por WhatsApp |
| RF-08 | F-08 | P-01 | Webhooks de saída |
| RF-09 | F-09 | P-04 | Consulta, status e histórico |
| RF-10 | F-10 | P-02, P-03 | Confirmação de retirada |
| RF-11 | F-11 | P-03, P-04 | Lembrete e expiração |
| RF-12 | F-12 | P-04 | Relatórios |
| RF-13 | F-13 | P-01 | API Key e autorização |
| RF-14 | F-14 | P-01 | Documentação OpenAPI e exemplos |
| RF-15 | F-05, F-09, F-13 | P-01, P-04 | Rastreabilidade e diagnóstico |
| RF-16 | F-15 | P-02 | Canal A |
| RF-17 | F-16 | P-02 | PWA de referência; F-25 (enquadramento guiado e leitura local) não é obrigatório no MVP |
| RF-18 | F-14 | P-01 | Canal B2 |
| RF-19 | F-20 a F-24 | P-02 | Redução de esforço, com prioridade explicitada acima |
| RF-20 | F-17 | P-01 | Cadastro mínimo |

As métricas M-01, M-02, M-03 e M-07 relacionam-se ao RNF-08; M-04 ao RNF-01; M-05 ao RNF-04; M-06 ao RNF-07; e M-08 ao RNF-06.

## 7. Decisões de coerência e pontos ainda abertos

- A priorização segue o Lean Inception v3: webhooks e consulta de histórico são essenciais; relatórios, lembretes/expiração e processamento de várias fotos ficam para evolução.
- A leitura executada no servidor é a fonte autoritativa. Leitura de código no cliente pode auxiliar, mas não é obrigatória no MVP; enquadramento guiado avançado fica fora do MVP.
- O limiar adotado é confiança de OCR abaixo de 40% ou divergência relevante, situações que exigem confirmação. A escala do indicador é de 0 a 100.
- Os prazos de referência são lembrete após 24 horas e expiração após 48 horas, ambos configuráveis.
- A medição do RNF-08 compara os canais definidos na métrica M-07. O canal B2 pode ter qualidade variável conforme o aplicativo integrador e deve ser avaliado separadamente se incluído no experimento.
