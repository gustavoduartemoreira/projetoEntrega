# Histórias de Usuário — RecebeAPI

## 1. Objetivo e escopo

Este documento transforma os requisitos funcionais do RecebeAPI em histórias de usuário que podem ser organizadas como cartões de backlog. As histórias foram elaboradas a partir de [4_requisitos.md](./4_requisitos.md), dos atores e fluxos de [5_casos_de_uso.md](./5_casos_de_uso.md) e da priorização do [Lean Inception v3](./1_lean_inception_v3.md).

O RecebeAPI é um serviço de backend para receber fotos de etiquetas, identificar e validar dados, registrar encomendas e apoiar a comunicação com moradores e sistemas integradores. A PWA é um cliente de referência; o projeto não inclui um painel completo de gestão condominial.

Esta revisão divide histórias quando havia mais de um objetivo que pode ser entregue e validado separadamente. A divisão preserva a rastreabilidade dos requisitos. Os passos exclusivamente técnicos permanecem como tarefas de implementação ou critérios de aceite, não como histórias de usuário.

- **MVP:** requisitos classificados como essenciais para a demonstração, incluindo as partes prioritárias do RF-19.
- **Evolução pós-MVP:** funcionalidades que os documentos priorizam explicitamente para versões posteriores.

## 2. Como usar as histórias

Cada história utiliza o formato:

> Como **[perfil]**, quero **[objetivo]**, para **[benefício]**.

Uma história é suficientemente pequena quando seu objetivo pode ser compreendido, implementado e validado dentro de um ciclo de trabalho. Se ainda estiver grande, divida-a em partes que entreguem resultados utilizáveis ao ator. Não crie uma nova HU apenas para representar uma etapa interna, como “criar tabela” ou “implementar endpoint”; registre esse trabalho como tarefa técnica vinculada à HU.

As HUs abaixo são uma decomposição inicial do escopo conhecido, não uma estimativa de duração. Durante o planejamento, os critérios e as dependências devem ser refinados para o incremento escolhido.

## 3. Histórias essenciais para o MVP

### HU-01 — Enviar foto pela PWA

**História**

Como porteiro, quero capturar ou selecionar uma foto da etiqueta na PWA e enviá-la, para iniciar o registro da encomenda sem criar uma conta pessoal nem instalar um aplicativo.

**Critérios de aceite**

- Dada uma credencial provisionada pelo condomínio, o porteiro poderá iniciar o fluxo sem criar uma conta pessoal.
- Dada uma foto JPEG ou PNG, o sistema validará seu formato e manterá uma referência à imagem recebida.
- A PWA não aplicará compressão adicional à imagem capturada antes do envio.
- Quando a imagem ou o formato não puder ser processado, o sistema informará explicitamente a falha e não apresentará o registro como concluído.
- Quando usada fora do ambiente local, a PWA será servida por HTTPS.

**Rastreabilidade:** RF-01, RF-17; UC-01, UC-03.

### HU-02 — Enviar foto por aplicativo condominial

**História**

Como responsável por um aplicativo condominial, quero enviar uma foto à RecebeAPI por uma chamada HTTP autenticada, para integrar o registro de encomendas ao sistema existente.

**Critérios de aceite**

- Dada uma API Key válida e autorizada, o aplicativo poderá enviar uma imagem ao endpoint documentado e iniciar o fluxo comum de processamento.
- O aplicativo poderá informar a unidade junto à imagem quando esse dado estiver disponível.
- Dada uma credencial ausente, inválida ou sem permissão, a API rejeitará a solicitação sem expor dados de outro condomínio.
- A resposta indicará explicitamente se o processamento foi concluído, se aguarda confirmação ou se falhou.
- Uma resposta de confirmação pendente ou de falha não será apresentada como registro definitivo.

**Rastreabilidade:** RF-01, RF-13, RF-18; UC-01, UC-04.

### HU-03 — Receber foto pelo WhatsApp

**História**

Como porteiro autorizado, quero enviar a foto da etiqueta pelo WhatsApp e receber a resposta no mesmo chat, para iniciar o registro pelo canal que já utilizo.

**Critérios de aceite**

- Dada uma mensagem recebida pelo webhook do provedor, a foto poderá seguir para o fluxo comum somente após a verificação da origem e da autorização do número remetente.
- Uma origem inválida ou um número não autorizado não iniciará o registro.
- Quando a mensagem não contiver uma foto processável, o sistema responderá com uma orientação de correção, quando o canal suportar a resposta.
- O sistema responderá no mesmo chat com o resultado ou solicitará confirmação ou nova foto quando necessário.
- A integração com o provedor ficará isolada por um adaptador substituível. Nos testes do MVP, o adaptador poderá ser simulado; não se pressupõem credenciais de produção nem clientes reais.

**Rastreabilidade:** RF-16; UC-02.

### HU-04 — Ler QR Codes e códigos de barras

**História**

Como porteiro, quero que o sistema leia os códigos presentes na etiqueta, para aproveitar os identificadores impressos sem redigitá-los.

**Critérios de aceite**

- Ao processar a imagem no servidor, o sistema tentará ler QR Codes e códigos de barras antes do OCR.
- Quando um código for legível e válido, seu conteúdo será associado ao processamento e tratado como fonte prioritária de identificadores, sujeito à validação do domínio.
- Quando nenhum código for legível, o processamento continuará para a tentativa de OCR.
- A ausência de código não impedirá, por si só, a tentativa de registrar a encomenda com dados identificados e validados por outras fontes.

**Rastreabilidade:** RF-02; UC-01, UC-05.

### HU-05 — Extrair texto da etiqueta por OCR

**História**

Como porteiro, quero que o sistema extraia o texto da etiqueta, para reduzir a digitação de informações que não estão disponíveis em códigos legíveis.

**Critérios de aceite**

- Após a tentativa de leitura de códigos, o sistema executará OCR complementar na imagem.
- Quando disponíveis, os campos extraídos poderão incluir destinatário, remetente, unidade, código de rastreamento e transportadora.
- O sistema registrará os campos extraídos e o indicador de confiança informado pelo mecanismo de OCR.
- Para as regras de validação, o indicador será representado em escala documentada de 0 a 100 e não será apresentado como probabilidade de acerto sem calibração experimental.
- Falhas ou resultados de OCR ficarão associados ao processamento e registrados separadamente dos resultados de leitura de códigos.

**Rastreabilidade:** RF-03, RF-15; UC-01, UC-05.

### HU-06 — Revisar leituras incertas antes do registro

**História**

Como porteiro, quero confirmar ou corrigir os dados quando a leitura estiver incerta, para evitar que uma encomenda seja associada ao destinatário ou à unidade errados.

**Critérios de aceite**

- O sistema comparará os dados de código, OCR e cadastro de moradores e unidades antes do registro definitivo.
- Se a confiança do OCR for inferior a 40% ou houver divergência que afete a identificação da encomenda, o sistema solicitará confirmação ou correção.
- A confirmação curta estará disponível pelo canal quando ele suportar essa interação.
- Quando não houver código legível, dados de OCR suficientes, consistentes e validados poderão fundamentar o registro.
- Se a imagem estiver ilegível ou os dados permanecerem insuficientes ou inconsistentes, o sistema solicitará uma nova foto ou correção e não criará uma encomenda definitiva.
- Confirmações pendentes e falhas de leitura não serão apresentadas como registro concluído; quando houver confirmação ou correção, a ação ficará associada ao processamento com data e hora.

**Rastreabilidade:** RF-04, RF-15, RF-19 (confirmação curta e rejeição de foto ilegível); UC-01, UC-05.

### HU-07 — Registrar encomenda com dados validados

**História**

Como porteiro, quero registrar uma encomenda depois que seus dados de identificação forem validados, para manter um registro confiável do pacote recebido.

**Critérios de aceite**

- O sistema criará o registro definitivo somente quando houver destinatário, unidade e local de armazenamento validados, conforme as regras do condomínio e a HU-08.
- Quando a unidade for informada junto à foto, o sistema a usará como referência para validar ou complementar a leitura, sem dispensar as demais validações.
- O registro manterá os dados disponíveis e aplicáveis, como unidade, destinatário, remetente, código de rastreamento, estado inicial e referência à imagem.
- O sistema associará ao registro o resultado do processamento que fundamentou a identificação.
- Uma solicitação que aguarda confirmação poderá ter um identificador de processamento pendente, mas não será apresentada como encomenda definitivamente registrada.
- O sistema registrará o evento de criação com data e hora.

**Rastreabilidade:** RF-05, RF-15; UC-01.

### HU-08 — Definir o local de armazenamento no recebimento

**História**

Como porteiro, quero associar um local de armazenamento à encomenda, para saber onde o pacote foi guardado.

**Critérios de aceite**

- Antes da criação definitiva da encomenda, o fluxo associará um local de armazenamento válido.
- Quando o porteiro não informar um local e houver um local padrão configurado para o condomínio, o sistema utilizará esse local.
- Quando não houver local padrão nem local informado, o sistema solicitará o local antes de concluir o registro.
- O local utilizado ficará associado à encomenda e poderá ser consultado com seus dados.

**Rastreabilidade:** RF-05, RF-06, RF-19 (local padrão); UC-01, UC-06.

### HU-09 — Alterar o local de armazenamento

**História**

Como porteiro, quero atualizar o local de armazenamento de uma encomenda, para que a informação de onde o pacote está permaneça correta.

**Critérios de aceite**

- Dada uma encomenda registrada, um ator autorizado poderá informar um novo local válido.
- O novo local passará a ser o local atual da encomenda.
- O sistema preservará o local anterior e registrará a alteração com data e hora no histórico.
- A alteração ficará associada à encomenda e disponível para consulta.

**Rastreabilidade:** RF-06, RF-08, RF-15; UC-06, UC-09, UC-12.

### HU-10 — Notificar o morador sobre a encomenda

**História**

Como morador, quero receber uma notificação com as informações necessárias para retirar minha encomenda, para saber quando ela chegou e onde está guardada.

**Critérios de aceite**

- Após o registro definitivo, o sistema solicitará o envio da notificação, prioritariamente por WhatsApp.
- A mensagem incluirá as informações necessárias à retirada, especialmente unidade e local de armazenamento.
- O sistema registrará o estado da tentativa e distinguirá solicitação de envio de entrega confirmada pelo provedor.
- Se o provedor falhar ou estiver indisponível, a encomenda continuará registrada e a falha de notificação será registrada.
- Uma encomenda já retirada não receberá uma nova notificação de chegada.
- A imagem não será incluída por padrão; seu compartilhamento dependerá de necessidade definida e autorização correspondente.

**Rastreabilidade:** RF-07, RF-10, RF-15; UC-07, UC-10.

### HU-11 — Consultar o estado atual de uma encomenda

**História**

Como solicitante autorizado, quero consultar o estado atual de uma encomenda, para saber se ela está pendente ou já foi retirada.

**Critérios de aceite**

- A API permitirá consultar o estado atual de uma encomenda.
- Quando habilitados, os filtros poderão incluir unidade, morador, período, estado ou código de rastreamento.
- Os resultados serão limitados ao condomínio e às permissões do solicitante.
- A consulta não revelará dados de outros condomínios ou registros sem autorização.

**Rastreabilidade:** RF-09, RF-13; UC-08.

### HU-12 — Consultar o histórico de uma encomenda

**História**

Como solicitante autorizado, quero consultar os eventos registrados de uma encomenda, para entender as mudanças ocorridas desde seu recebimento.

**Critérios de aceite**

- A API permitirá consultar o histórico de eventos associado a uma encomenda.
- O histórico apresentará somente etapas e ações efetivamente registradas, com data e hora quando disponíveis.
- Os resultados serão limitados ao condomínio e às permissões do solicitante.
- Eventos de processamento, confirmação, registro, alteração de local, notificação e retirada poderão ser relacionados à encomenda conforme os dados registrados.

**Rastreabilidade:** RF-09, RF-15; UC-09.

### HU-13 — Confirmar a retirada da encomenda

**História**

Como porteiro autorizado, quero confirmar a retirada da encomenda, para manter sua situação e seu histórico atualizados.

**Critérios de aceite**

- Dada uma encomenda registrada, quando um ator autorizado confirmar sua retirada, o estado será atualizado e a data e hora serão registradas.
- A identidade do responsável será registrada quando estiver disponível e seu registro for autorizado.
- O sistema rejeitará uma nova confirmação de retirada para uma encomenda já retirada.
- A retirada e seu resultado ficarão disponíveis no histórico e poderão ser publicados para os integradores habilitados.

**Rastreabilidade:** RF-08, RF-10, RF-15; UC-10, UC-12.

### HU-14 — Receber eventos da RecebeAPI por webhook

**História**

Como cliente integrador autorizado, quero receber eventos da RecebeAPI por webhook, para atualizar meu sistema quando houver mudanças relevantes nas encomendas.

**Critérios de aceite**

- Um cliente autorizado poderá configurar um endpoint de webhook.
- Quando habilitados, eventos de registro, notificação, retirada e alteração de local poderão ser publicados; eventos de expiração serão aplicáveis quando essa evolução estiver habilitada.
- Falhas de OCR poderão ser comunicadas como evento técnico sem dados pessoais desnecessários.
- O sistema registrará tentativas e resultados de entrega, e documentará a política de retentativa e identificação de eventos.
- O webhook de saída será tratado separadamente do webhook de entrada do provedor de WhatsApp.

**Rastreabilidade:** RF-08, RF-15; UC-12.

### HU-15 — Manter moradores e unidades

**História**

Como responsável autorizado pelo condomínio, quero integrar e atualizar os dados de moradores e unidades, para permitir a validação do destinatário durante o registro da encomenda.

**Critérios de aceite**

- Um mecanismo autenticado permitirá enviar ou atualizar os dados mínimos de moradores e unidades necessários à identificação.
- O sistema validará os dados e a autorização do solicitante antes de aplicar alterações.
- Dados inválidos, incompletos ou conflitantes não substituirão cadastros válidos sem validação.
- Os dados ficarão disponíveis para a validação nos fluxos autorizados.
- A funcionalidade não pressupõe uma interface administrativa completa.

**Rastreabilidade:** RF-13, RF-20; UC-15.

### HU-16 — Manter porteiros autorizados

**História**

Como responsável autorizado pelo condomínio, quero integrar e atualizar os dados dos porteiros autorizados, para permitir o uso controlado dos canais de recebimento.

**Critérios de aceite**

- Um mecanismo autenticado permitirá cadastrar ou atualizar os dados mínimos dos porteiros necessários à autorização.
- No canal WhatsApp, somente números cadastrados e vinculados a um condomínio poderão iniciar o registro.
- Dados inválidos ou conflitantes não substituirão um cadastro válido sem validação.
- As alterações serão aplicadas e consultadas somente por operações autorizadas.
- A funcionalidade não pressupõe uma interface administrativa completa.

**Rastreabilidade:** RF-13, RF-16, RF-20; UC-02, UC-15.

### HU-17 — Consultar a documentação de integração

**História**

Como desenvolvedor de um aplicativo condominial, quero consultar a documentação dos endpoints e exemplos de integração, para enviar fotos e interpretar corretamente as respostas da API.

**Critérios de aceite**

- A documentação descreverá endpoints, contratos de dados, autenticação, respostas, erros e fluxos que aguardam confirmação.
- A documentação estará disponível preferencialmente em formato OpenAPI.
- Haverá exemplos mínimos de envio de foto em `curl` e Python.
- Os exemplos permitirão distinguir registro concluído, confirmação pendente e falha.

**Rastreabilidade:** RF-14, RF-18; UC-04.

## 4. Histórias de evolução pós-MVP

### HU-18 — Enviar lembrete de encomenda pendente

**História**

Como morador, quero receber um lembrete se minha encomenda continuar pendente, para não esquecer de retirá-la.

**Prioridade:** Evolução pós-MVP.

**Critérios de aceite**

- O sistema identificará encomendas ainda não retiradas conforme a política de prazos configurada.
- Na política de referência, será enviado um lembrete após 24 horas sem retirada; o prazo poderá ser configurado por condomínio.
- O sistema registrará o lembrete e o resultado da notificação no histórico.
- Uma encomenda retirada não receberá lembrete de pendência.

**Rastreabilidade:** RF-08, RF-11, RF-15; UC-11, UC-12.

### HU-19 — Expirar encomenda não retirada

**História**

Como responsável pelo condomínio, quero que encomendas não retiradas sejam marcadas como expiradas conforme a política configurada, para distinguir pendências antigas das encomendas ainda aguardadas.

**Prioridade:** Evolução pós-MVP.

**Critérios de aceite**

- O sistema identificará encomendas não retiradas conforme a política de expiração configurada.
- Na política de referência, a expiração ocorrerá após 48 horas sem retirada; o prazo poderá ser configurado por condomínio.
- A mudança para expirada e seu horário serão registrados no histórico.
- Uma encomenda retirada não será marcada como expirada.
- O evento de expiração poderá ser publicado aos integradores habilitados.

**Rastreabilidade:** RF-08, RF-11, RF-15; UC-11, UC-12.

### HU-20 — Gerar relatórios de encomendas

**História**

Como solicitante administrativo autorizado, quero obter pela API relatórios de encomendas recebidas, retiradas e pendentes, para apoiar consultas administrativas e auditoria.

**Prioridade:** Evolução pós-MVP.

**Critérios de aceite**

- A API fornecerá relatórios de encomendas recebidas, retiradas e pendentes.
- O solicitante poderá aplicar os filtros definidos para a consulta.
- Os dados retornados respeitarão a autorização e o escopo do condomínio.
- A funcionalidade não pressupõe a criação de um dashboard ou painel.

**Rastreabilidade:** RF-12, RF-13; UC-13.

### HU-21 — Processar várias fotos em sequência

**História**

Como porteiro, quero enviar várias fotos em sequência e receber um resultado para cada uma, para reduzir o esforço ao registrar várias encomendas.

**Prioridade:** Evolução pós-MVP.

**Critérios de aceite**

- O sistema processará cada imagem como uma solicitação identificável.
- O resultado informará individualmente se cada processamento foi concluído, aguarda confirmação ou falhou.
- A falha ou pendência de uma imagem não será apresentada como sucesso para as demais.
- Cada encomenda definitivamente registrada manterá seus próprios dados e histórico.

**Rastreabilidade:** RF-19 (várias fotos em sequência); UC-14.

## 5. Requisitos transversais para o backlog

Os pontos abaixo devem ser considerados nos critérios ou tarefas técnicas das histórias relacionadas. Não são histórias isoladas porque descrevem qualidades e restrições aplicáveis ao produto.

| Requisito | Aplicação no backlog |
|---|---|
| RNF-01 — Tempo de resposta | Validar em testes que cenários típicos de registro automático concluam em menos de 30 segundos. Separar medições de fluxos que aguardam confirmação ou dependem de serviços externos indisponíveis. |
| RNF-02 — Ambiente do MVP | Manter execução reproduzível em ambiente controlado; não assumir SLA nem disponibilidade de produção. |
| RNF-03 — Segurança de acesso e dados | Usar HTTPS fora do ambiente local; proteger credenciais; autenticar e autorizar por canal, condomínio e operação; validar arquivos e origem dos webhooks; restringir acesso a imagens e dados pessoais. |
| RNF-04 — Usabilidade e esforço | Nos fluxos A e B1, permitir iniciar o fluxo enviando ou capturando a foto e, quando necessário, fazer no máximo uma confirmação curta. Não exigir conta pessoal nem instalação de aplicativo pelo porteiro. |
| RNF-05 — Escalabilidade | Limitar a avaliação do MVP ao volume de demonstração e testes; escala de produção e filas de grande volume ficam fora do escopo atual. |
| RNF-06 — Observabilidade e diagnóstico | Registrar resultados de leitura de código e OCR separadamente e diagnosticar falhas sem expor API Keys, dados pessoais desnecessários ou conteúdo integral das imagens em logs. |
| RNF-07 — Documentação e integração | Garantir que o desenvolvedor consiga compreender os endpoints e executar um exemplo mínimo de envio de foto; avaliar o esforço de integração B2 conforme a métrica definida. |
| RNF-08 — Avaliação da leitura e imagem | Avaliar com etiquetas de gabarito conhecido o acerto por campo, a taxa de confirmação manual e a taxa de identificação incorreta; descrever o conjunto de imagens e as condições testadas sem generalizar além delas. |

## 6. Matriz de rastreabilidade

| Requisito | História(s) |
|---|---|
| RF-01 | HU-01, HU-02, HU-03 |
| RF-02 | HU-04 |
| RF-03 | HU-05 |
| RF-04 | HU-06 |
| RF-05 | HU-07, HU-08 |
| RF-06 | HU-08, HU-09 |
| RF-07 | HU-10 |
| RF-08 | HU-09, HU-13, HU-14, HU-18, HU-19 |
| RF-09 | HU-11, HU-12 |
| RF-10 | HU-10, HU-13 |
| RF-11 | HU-18, HU-19 |
| RF-12 | HU-20 |
| RF-13 | HU-02, HU-11, HU-12, HU-15, HU-16, HU-20 |
| RF-14 | HU-17 |
| RF-15 | HU-04 a HU-14, HU-18, HU-19 |
| RF-16 | HU-03, HU-16 |
| RF-17 | HU-01 |
| RF-18 | HU-02, HU-17 |
| RF-19 | HU-02, HU-06, HU-07, HU-08, HU-21 |
| RF-20 | HU-15, HU-16 |

## 7. Resultado da revisão e próximos passos

As divisões principais desta revisão foram:

| História anterior | Decomposição nesta versão | Motivo |
|---|---|---|
| HU-04 — leitura de códigos e OCR | HU-04 — leitura de códigos; HU-05 — OCR | São fontes de leitura diferentes, com regras e resultados verificáveis separadamente. |
| HU-06 — registro e local | HU-07 — registro; HU-08 — local inicial; HU-09 — alteração do local | Criar a encomenda, atribuir seu local inicial e alterar esse local são resultados distintos. |
| HU-08 — situação e histórico | HU-11 — estado atual; HU-12 — histórico | Cada consulta responde a uma pergunta diferente e pode ser validada separadamente. |
| HU-11 — cadastro mínimo | HU-15 — moradores/unidades; HU-16 — porteiros | Um cadastro sustenta a identificação do destinatário; o outro controla quem pode iniciar operações. |
| HU-13 — lembrete e expiração | HU-18 — lembrete; HU-19 — expiração | São eventos, prazos e resultados de negócio diferentes, embora dependam da política de encomendas pendentes. |

As histórias de entrada por PWA, aplicativo condominial e WhatsApp permanecem separadas porque representam canais e integrações distintos. A extração automática e a validação humana também permanecem em histórias próprias. As histórias menores podem ser planejadas em sequência, mas continuam entregando resultados funcionais; detalhes de implementação interna devem ser tarefas vinculadas a elas.

### Dependências sugeridas

| História | Depende de | Razão |
|---|---|---|
| HU-06 — Revisar leituras incertas | HU-04, HU-05 e HU-15 | A revisão compara código, OCR e cadastro de moradores/unidades. |
| HU-07 — Registrar encomenda | HU-06, HU-08 e HU-15 | O registro exige dados de identificação validados, local de armazenamento e cadastro de moradores/unidades. |
| HU-03 — Receber foto pelo WhatsApp | HU-16 | A autorização do remetente depende do cadastro de porteiros autorizados. |
| HU-09 — Alterar local | HU-07 | A alteração pressupõe uma encomenda registrada. |
| HU-10 — Notificar morador | HU-07 | A notificação só é solicitada após o registro definitivo. |
| HU-11 e HU-12 — Consultar estado e histórico | HU-07 | As consultas requerem encomendas e eventos registrados. |
| HU-13 — Confirmar retirada | HU-07 | A retirada pressupõe uma encomenda registrada. |
| HU-18 e HU-19 — Lembrete e expiração | HU-07 e HU-13 | A política opera sobre encomendas registradas e precisa distinguir as já retiradas. |

Antes de estimar ou iniciar cada HU:

- confirmar o canal, o perfil autorizado e as permissões envolvidos;
- validar se os critérios cobrem o fluxo de sucesso e as falhas relevantes;
- registrar dependências entre HUs que bloqueiam a entrega de outra;
- refinar políticas ainda abertas nos requisitos, como retentativas, perfis de acesso, retenção de imagens e mecanismo de manutenção cadastral;
- manter RNFs como critérios ou tarefas aplicáveis às histórias, em vez de duplicá-los como HUs.

As HUs não são tarefas nem estimativas de duração. A equipe pode dividi-las novamente se não couberem em um ciclo, desde que cada parte preserve um resultado utilizável para o ator.
