# Roadmap e backlog de implementação — RecebeAPI

**Status:** proposta de execução do MVP e da evolução pós-MVP

**Atualizado em:** 2026-11-19

## Objetivo e premissas

Entregar, em ambiente controlado e reproduzível, o fluxo de uma encomenda desde o recebimento da foto até a confirmação de retirada. O processamento de códigos e OCR deve ser comum aos canais WhatsApp, PWA de referência e API para aplicativo condominial.

Este roadmap consolida como fontes prioritárias `4_requisitos.md`, `historias_de_usuario.md` e `1_lean_inception_v3.md`. O plano DDD é usado como referência conceitual, não como compromisso com tecnologias ou metas que conflitem com esses documentos mais recentes. Em particular:

- Stack proposta para o MVP: Python, FastAPI, PostgreSQL, OpenCV, Tesseract, Pytest e PWA em HTML/JavaScript.
- O canal WhatsApp pode usar um adaptador simulado na demonstração; não se presume acesso a provedor ou credenciais de produção.
- O MVP não inclui clientes reais, produção, painel de gestão, filas de grande volume ou metas de SLA.
- O repositório contém atualmente documentação acadêmica e configuração Docker do LaTeX, mas ainda não a aplicação RecebeAPI. A implementação está planejada em `recebeapi/` para não sobrescrever `Dockerfile` e `docker-compose.yml` da raiz.
- As fases indicam ordem e critérios de saída, não datas. O cronograma do TCC2 ainda deve definir as datas.

## Roadmap por marcos

| Marco | Resultado verificável | Escopo |
|---|---|---|
| M0 — Decisões e base | Escopo e decisões pendentes registrados; aplicação inicia localmente com dependências reproduzíveis. | Planejamento, configuração e estrutura |
| M1 — Leitura e validação | Foto validada, leitura de códigos antes do OCR, resultados rastreáveis e confirmação quando necessária. | RF-01 a RF-04, RF-15 |
| M2 — Registro e API | Encomenda validada persiste com local e histórico; clientes autorizados registram, consultam e confirmam retirada. | RF-05, RF-06, RF-09, RF-10, RF-13, RF-18, RF-20 |
| M3 — PWA | Porteiro inicia e conclui o fluxo de demonstração pela PWA, sem conta pessoal. | RF-17 e partes prioritárias de RF-19 |
| M4 — Integrações | Notificação e webhook de entrada/saída ficam atrás de adaptadores substituíveis e têm resultado rastreável. | RF-07, RF-08, RF-16 |
| M5 — Demonstração e avaliação | Fluxos automatizados, documentação de integração e métricas do conjunto de teste disponíveis. | RF-14 e RNF-01 a RNF-08 |
| Pós-MVP | Lembretes/expiração, relatórios e lote de fotos avaliados e entregues separadamente. | RF-11, RF-12 e parte de RF-19 |

## Decisões que bloqueiam detalhes de implementação

Registrar as decisões em `recebeapi/docs/decisions.md` antes de fechar os contratos correspondentes. A documentação ainda não fixa:

1. Política e prazo de retenção das imagens, bem como o mecanismo de armazenamento no MVP.
2. Matriz de permissões por canal/operação e o provisionamento, escopo e revogação das API Keys, especialmente para a PWA demonstrativa.
3. Política de tentativas, idempotência e identificação de eventos para notificações e webhooks.
4. Biblioteca de leitura de QR Code/código de barras, a selecionar com o conjunto de imagens de teste.
5. Conjunto de etiquetas de avaliação, gabarito e cuidados de anonimização.

As escolhas não devem introduzir serviços pagos, credenciais de produção ou tratamento de dados reais como pré-requisito para a demonstração.

## Plano de implementação e tarefas

Os caminhos abaixo são destinos planejados dentro de `recebeapi/`; ainda não existem no repositório. As tarefas estão ordenadas para execução e usam os IDs de requisitos RF/RNF dos documentos de origem.

### Fase 0 — Decisões e preparação

**Plano 0.1 — Definir limites operacionais e contratos em aberto**

**Requisitos:** RF-01, RF-08, RF-13, RF-15, RF-17; RNF-03, RNF-08

- [ ] T001 [Plan:0.1] Registrar em `recebeapi/docs/decisions.md` as decisões pendentes sobre retenção de imagens, permissões/API Keys, retries/idempotência, leitor de códigos e conjunto de teste; indicar responsável e critério para fechar cada decisão.

### Fase 1 — Fundação executável

**Plano 1.1 — Criar a aplicação e ambiente local**

**Requisitos:** RNF-02, RNF-05, RNF-07

- [ ] T002 [Plan:1.1] Criar a estrutura Python em `recebeapi/src/recebeapi/`, os diretórios `recebeapi/tests/` e `recebeapi/docs/`, e a configuração de dependências em `recebeapi/pyproject.toml`.
- [ ] T003 [Plan:1.1] Configurar `recebeapi/Dockerfile`, `recebeapi/docker-compose.yml` e `recebeapi/.env.example` para iniciar FastAPI e PostgreSQL localmente sem alterar os arquivos Docker da raiz.
- [ ] T004 [Plan:1.1] Adicionar `recebeapi/src/recebeapi/main.py` e `recebeapi/src/recebeapi/api/health.py` com inicialização, verificação de saúde e encerramento explícito de falhas de configuração.
- [ ] T005 [Plan:1.1] Documentar instalação, inicialização, migrações e execução dos testes em `recebeapi/README.md`, incluindo os pré-requisitos para a demonstração local.

**Plano 1.2 — Cadastro mínimo, autenticação e isolamento**

**Requisitos:** RF-13, RF-20; RNF-03

- [ ] T006 [Plan:1.2] Criar os modelos e migrações de condomínio, unidade, morador e porteiro em `recebeapi/src/recebeapi/infrastructure/persistence/postgres/`, preservando associações por condomínio.
- [ ] T007 [Plan:1.2] Implementar autenticação por API Key e autorização por condomínio/operação em `recebeapi/src/recebeapi/api/dependencies/auth.py`; rejeitar credenciais ausentes, inválidas ou sem escopo.
- [ ] T008 [Plan:1.2] Implementar os casos de uso e contratos de integração do cadastro mínimo em `recebeapi/src/recebeapi/application/use_cases/cadastro/`, sem criar painel administrativo.
- [ ] T009 [Plan:1.2] Adicionar testes para credenciais e isolamento de dados em `recebeapi/tests/integration/test_authorization.py`; garantir que logs e respostas não revelem chaves ou dados de outro condomínio.

### Fase 2 — Foto, leitura e confirmação

**Plano 2.1 — Receber imagem e ler códigos**

**Requisitos:** RF-01, RF-02, RF-15

- [ ] T010 [Plan:2.1] Implementar validação de JPEG/PNG, limites de processamento e referência da imagem em `recebeapi/src/recebeapi/infrastructure/images/`; aplicar a política de armazenamento definida em T001.
- [ ] T011 [Plan:2.1] Implementar a porta e o adaptador de QR Code/código de barras em `recebeapi/src/recebeapi/infrastructure/code_reading/`; tentar essa leitura antes do OCR e registrar resultado ou ausência de código.
- [ ] T012 [Plan:2.1] Criar testes de unidade para formatos aceitos, imagem inválida e ausência/presença de código em `recebeapi/tests/unit/test_image_processing.py`.

**Plano 2.2 — Extrair texto e registrar confiança**

**Requisitos:** RF-03, RF-15; RNF-06

- [ ] T013 [Plan:2.2] Implementar a porta OCR e o adaptador Tesseract em `recebeapi/src/recebeapi/infrastructure/ocr/tesseract_adapter.py`, com resultados para destinatário, remetente, unidade, rastreamento e transportadora quando disponíveis.
- [ ] T014 [Plan:2.2] Normalizar a confiança do mecanismo para a escala documentada de 0 a 100 em `recebeapi/src/recebeapi/domain/processing/confidence.py`, sem tratá-la como probabilidade calibrada.
- [ ] T015 [Plan:2.2] Persistir resultados de OCR e leitura de códigos separadamente e vinculados ao processamento em `recebeapi/src/recebeapi/infrastructure/persistence/postgres/processing_repository.py`.
- [ ] T016 [Plan:2.2] Adicionar testes para OCR simulado, campos ausentes, falha do mecanismo e conversão de confiança em `recebeapi/tests/unit/test_ocr.py`.

**Plano 2.3 — Validar dados e solicitar confirmação**

**Requisitos:** RF-04, RF-15, RF-19; RNF-04

- [ ] T017 [Plan:2.3] Implementar a política de consistência entre código, OCR, unidade e cadastro em `recebeapi/src/recebeapi/domain/processing/validation_policy.py`, exigindo confirmação para confiança abaixo de 40% ou divergência relevante.
- [ ] T018 [Plan:2.3] Implementar estados explícitos de processamento concluído, confirmação pendente e falha em `recebeapi/src/recebeapi/domain/processing/processing_status.py`; impedir registro definitivo com dados insuficientes ou não confirmados.
- [ ] T019 [Plan:2.3] Criar o caso de uso de confirmar/corrigir leitura em `recebeapi/src/recebeapi/application/use_cases/confirm_processing.py`, registrando ação e horário e aceitando unidade opcional.
- [ ] T020 [Plan:2.3] Cobrir leitura incerta, ausência de código, foto ilegível, correção, nova foto e ausência de registro definitivo em `recebeapi/tests/unit/test_validation_policy.py`.

### Fase 3 — Registro, ciclo de vida e canal B2

**Plano 3.1 — Persistir encomenda e regras do domínio**

**Requisitos:** RF-05, RF-06, RF-10, RF-15, RF-20

- [ ] T021 [Plan:3.1] Implementar a entidade e as transições válidas de encomenda em `recebeapi/src/recebeapi/domain/packages/package.py`, exigindo unidade e destinatário validados antes do registro definitivo.
- [ ] T022 [Plan:3.1] Implementar local padrão, alteração de local e histórico em `recebeapi/src/recebeapi/domain/packages/storage_location.py` e `recebeapi/src/recebeapi/application/use_cases/update_storage_location.py`.
- [ ] T023 [Plan:3.1] Implementar repositórios e migrações de encomenda/eventos em `recebeapi/src/recebeapi/infrastructure/persistence/postgres/package_repository.py`, preservando os eventos e resultados que levaram ao registro.
- [ ] T024 [Plan:3.1] Criar o caso de uso de registro em `recebeapi/src/recebeapi/application/use_cases/register_package.py`; iniciar estado e evento apenas depois da validação final.

**Plano 3.2 — Disponibilizar API autenticada para integração**

**Requisitos:** RF-09, RF-13, RF-14, RF-18; RNF-03, RNF-07

- [ ] T025 [HU-02] [Plan:3.2] Criar `POST /v1/encomendas` em `recebeapi/src/recebeapi/api/v1/packages.py` para receber foto e unidade opcional, reutilizar o fluxo comum e responder com resultado explícito de registro, pendência ou falha.
- [ ] T026 [HU-11, HU-12] [Plan:3.2] Criar endpoints autenticados de consulta de status e histórico em `recebeapi/src/recebeapi/api/v1/packages.py`, com filtros documentados e restrição ao condomínio autorizado.
- [ ] T027 [HU-13] [Plan:3.2] Criar endpoint de confirmação de retirada em `recebeapi/src/recebeapi/api/v1/packages.py`, registrando data/hora e impedindo nova retirada ou notificação de chegada para encomenda já retirada.
- [ ] T028 [Plan:3.2] Publicar eventos de domínio e resultados de processamento em `recebeapi/src/recebeapi/domain/events/` e `recebeapi/src/recebeapi/application/events/`, sem incluir dados pessoais ou conteúdo integral da imagem desnecessariamente.
- [ ] T029 [Plan:3.2] Adicionar testes de integração para envio, consulta, histórico, autorização por condomínio e retirada repetida em `recebeapi/tests/integration/test_packages_api.py`.

### Fase 4 — PWA de referência (canal B1)

**Plano 4.1 — Capturar, enviar e confirmar pela PWA**

**Requisitos:** RF-01, RF-04, RF-13, RF-17, RF-19; RNF-03, RNF-04

- [ ] T030 [HU-01] [Plan:4.1] Criar `recebeapi/pwa/index.html`, `recebeapi/pwa/app.js` e `recebeapi/pwa/styles.css` para selecionar/capturar foto e enviar à API sem compressão adicional.
- [ ] T031 [HU-01] [Plan:4.1] Implementar apresentação de sucesso, confirmação pendente, falha e pedido de nova foto em `recebeapi/pwa/app.js`; permitir confirmar/corrigir a leitura sem criar conta pessoal.
- [ ] T032 [Plan:4.1] Restringir a credencial demonstrativa e documentar HTTPS, permissões de câmera, escopo e revogação em `recebeapi/pwa/README.md`; não disponibilizar chave irrestrita nem credencial de produção no cliente.
- [ ] T033 [Plan:4.1] Validar captura, ausência de compressão da imagem original e fluxo de confirmação em `recebeapi/tests/e2e/test_pwa_flow.py`.

### Fase 5 — Notificações e webhooks

**Plano 5.1 — Adaptadores de WhatsApp de entrada e saída**

**Requisitos:** RF-07, RF-16; RNF-03, RNF-04

- [ ] T034 [HU-03, HU-10] [Plan:5.1] Criar portas de notificação e adaptador simulado em `recebeapi/src/recebeapi/infrastructure/notifications/`; solicitar envio após registro, incluindo unidade e local quando disponíveis.
- [ ] T035 [HU-03] [Plan:5.1] Criar adaptador de entrada e endpoint de webhook do provedor em `recebeapi/src/recebeapi/api/webhooks/whatsapp.py`; validar origem e número autorizado antes de iniciar o fluxo comum.
- [ ] T036 [Plan:5.1] Registrar tentativas e falhas de notificação sem desfazer o registro da encomenda nem reportar entrega como confirmada em `recebeapi/src/recebeapi/application/use_cases/notify_resident.py`.
- [ ] T037 [Plan:5.1] Testar remetente não autorizado, resposta no mesmo chat, falha do provedor e independência do registro em `recebeapi/tests/integration/test_whatsapp_adapter.py`.

**Plano 5.2 — Webhooks de saída para integradores**

**Requisitos:** RF-08, RF-15; RNF-03, RNF-06

- [ ] T038 [HU-14] [Plan:5.2] Implementar configuração e envio de webhooks de saída em `recebeapi/src/recebeapi/infrastructure/webhooks/`, cobrindo registro, notificação, retirada e alteração de local.
- [ ] T039 [HU-14] [Plan:5.2] Aplicar em `recebeapi/src/recebeapi/infrastructure/webhooks/delivery.py` a política de tentativas, idempotência e identificação definida em T001, registrando resultado sem dados pessoais desnecessários.
- [ ] T040 [Plan:5.2] Testar entrega, falha, repetição e payload de webhook em `recebeapi/tests/integration/test_webhook_delivery.py`.

### Fase 6 — Validação, documentação e demonstração

**Plano 6.1 — Verificar jornadas, segurança e métricas**

**Requisitos:** RF-01 a RF-10, RF-13, RF-15 a RF-20; RNF-01 a RNF-06, RNF-08

- [ ] T041 [Plan:6.1] Implementar testes E2E em `recebeapi/tests/e2e/test_package_lifecycle.py` para os canais B2 e PWA e o adaptador simulado A, cobrindo foto, leitura, confirmação, registro, notificação e retirada.
- [ ] T042 [Plan:6.1] Criar conjunto controlado e anonimizado com gabarito em `recebeapi/tests/fixtures/labels/` e relatório reproduzível em `recebeapi/docs/evaluation.md` para M-01, M-02, M-03, M-07 e M-08.
- [ ] T043 [Plan:6.1] Medir em `recebeapi/tests/performance/test_registration_time.py` o tempo de registro automático com as imagens definidas; verificar a meta inferior a 30 segundos e reportar separadamente confirmação humana e indisponibilidade externa.
- [ ] T044 [Plan:6.1] Revisar logs e testes de segurança em `recebeapi/tests/integration/test_security_and_logging.py` para confirmar que credenciais, dados de outros condomínios e conteúdo integral de imagem não são expostos.

**Plano 6.2 — Publicar contrato e fechar a demonstração**

**Requisitos:** RF-14, RF-18; RNF-02, RNF-07

- [ ] T045 [Plan:6.2] Publicar o contrato OpenAPI em `recebeapi/docs/openapi.yaml`, incluindo autenticação, entradas, respostas, erros e resultado de confirmação pendente.
- [ ] T046 [Plan:6.2] Criar exemplos executáveis de integração em `recebeapi/examples/curl/` e `recebeapi/examples/python/`, cobrindo envio de foto e interpretação dos resultados.
- [ ] T047 [Plan:6.2] Validar o roteiro de demonstração reproduzível em `recebeapi/docs/demo.md`, com passos para subir os serviços, preparar cadastro e executar cada canal sem clientes ou credenciais reais.
- [ ] T048 [Plan:6.2] Consolidar resultados, limitações, condições do conjunto de teste e decisões não resolvidas em `pesquisa/docs/resultados-avaliacao-recebeapi.md`, sem generalizar a qualidade da leitura além das imagens avaliadas.

### Fase 7 — Evolução pós-MVP

**Plano 7.1 — Entregas explicitamente fora do MVP**

**Requisitos:** RF-11, RF-12, RF-19 (várias fotos); RNF-05

- [ ] T049 [Plan:7.1] Implementar lembrete configurável após 24 horas e expiração após 48 horas, com histórico e testes, somente após aprovar regras e política de agendamento.
- [ ] T050 [Plan:7.1] Implementar relatórios autorizados de encomendas recebidas, retiradas e pendentes com filtros em uma evolução separada.
- [ ] T051 [Plan:7.1] Implementar envio de várias fotos em sequência com resultado individual por imagem; manter o fluxo comum de processamento.
- [ ] T052 [Plan:7.1] Avaliar correspondência aproximada de nomes e processamento assíncrono em tarefas de descoberta; não introduzir fila ou complexidade de escala no MVP.

## Critérios de conclusão do MVP

- O mesmo fluxo de negócio serve os três canais; o adaptador A pode ser simulado.
- Foto ilegível, falha de OCR e confirmação pendente nunca são apresentadas como encomenda definitivamente registrada.
- O registro exige destinatário e unidade validados; local, estado e eventos relevantes ficam rastreáveis.
- Falha de notificação não desfaz registro; uma encomenda retirada não recebe nova confirmação nem nova notificação de chegada.
- Credenciais e consultas são limitadas por condomínio, operação e canal.
- A aplicação e os testes são reproduzíveis localmente, e o contrato OpenAPI e exemplos permitem executar a integração B2.
- Métricas M-01 a M-08 são reportadas com método, conjunto e condições de teste; metas não definidas nos documentos não são inventadas.

## Matriz de rastreabilidade

| Requisito | Plano(s) | Evidência planejada |
|---|---|---|
| RF-01 | 2.1, 4.1 | Validação e referência de imagem; envio por API/PWA |
| RF-02 | 2.1 | Leitura de QR Code/barcode antes do OCR |
| RF-03 | 2.2 | Adaptador OCR, campos e confiança 0–100 |
| RF-04 | 2.3 | Política de validação, confirmação e rejeição |
| RF-05 | 3.1 | Caso de uso e persistência de registro definitivo |
| RF-06 | 3.1 | Local padrão, alterações e histórico |
| RF-07 | 5.1 | Adaptador e tentativa de notificação |
| RF-08 | 5.2 | Webhooks de saída, tentativas e resultados |
| RF-09 | 3.2 | Consulta de status, filtros e histórico autorizado |
| RF-10 | 3.2 | Confirmação de retirada e transição válida |
| RF-11 | 7.1 | Lembrete e expiração configuráveis |
| RF-12 | 7.1 | Relatórios autorizados |
| RF-13 | 1.2, 3.2 | API Key e autorização por condomínio/operação |
| RF-14 | 1.1, 3.2, 6.2 | OpenAPI e exemplos `curl`/Python |
| RF-15 | 2.1, 2.2, 2.3, 3.1, 5.2, 6.1 | Resultados associados, eventos, logs e testes |
| RF-16 | 5.1 | Webhook de entrada e remetente autorizado |
| RF-17 | 4.1 | PWA de referência, HTTPS e captura sem compressão adicional |
| RF-18 | 3.2, 6.2 | Endpoint e exemplo autenticado para aplicativo existente |
| RF-19 | 2.3, 3.1, 4.1, 7.1 | Confirmação curta, unidade opcional, local padrão, nova foto e lote pós-MVP |
| RF-20 | 1.2, 3.1 | Cadastro mínimo de moradores, unidades e porteiros |
| RNF-01 | 6.1 | Medição do registro automático inferior a 30 segundos |
| RNF-02 | 1.1, 6.2 | Execução local reproduzível, sem promessa de SLA |
| RNF-03 | 1.2, 3.2, 4.1, 5.1, 5.2, 6.1 | Autorização, HTTPS, validação de arquivo e proteção de dados |
| RNF-04 | 2.3, 4.1, 5.1 | Fluxo por foto e no máximo uma confirmação curta quando aplicável |
| RNF-05 | 1.1, 6.1, 7.1 | Avaliação restrita à demonstração; escala de produção fora do MVP |
| RNF-06 | 2.2, 3.1, 5.2, 6.1 | Logs e resultados sem credenciais ou dados desnecessários |
| RNF-07 | 1.1, 3.2, 6.2 | OpenAPI, exemplos e instruções de execução |
| RNF-08 | 6.1 | Avaliação por campo, confirmação, identificação incorreta e canal |

## Fontes

- [Requisitos do projeto](./4_requisitos.md)
- [Histórias de usuário](./historias_de_usuario.md)
- [Lean Inception v3](./1_lean_inception_v3.md)
- [Plano de desenvolvimento com DDD](./2_plano-desenvolvimento-ddd-recebeapi.md)
- [Casos de uso](./5_casos_de_uso.md)
- [Diagrama de componentes](./uml-componentes.md)
- [Modelo conceitual de domínio](./uml-classes-dominio.md)
