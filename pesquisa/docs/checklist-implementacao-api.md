# Checklist de implementação da RecebeAPI

**Status:** planejamento; os itens abaixo ainda não foram implementados.

Este checklist detalha os primeiros passos do
[plano de implementação da API](./plano-implementacao-api-recebeapi.md).
Cada etapa deve ser validada antes de avançar para as atividades que dependem
dela. A PWA será desenvolvida separadamente e não faz parte deste checklist.

Os caminhos abaixo pressupõem que a API será iniciada em `recebeapi/` neste
repositório. Os arquivos Docker da raiz pertencem ao LaTeX e devem ser
preservados. Se a API for criada em outro repositório, os caminhos relativos
a `recebeapi/` passam a corresponder à raiz do novo repositório.

Cada item possui um identificador para facilitar a criação de tarefas no
GitHub Projects. Os itens são ações individuais, não uma estimativa de tempo.
Dentro de uma etapa, siga as dependências explícitas; etapas independentes
podem avançar em paralelo. Não marque um item como concluído sem verificá-lo.

## Diretriz obrigatória: DDD

Toda a implementação da RecebeAPI deve seguir os princípios de
*Domain-Driven Design* (DDD), desde a modelagem até os testes. Antes de
implementar regras de um contexto, registrar sua linguagem, seus limites e
suas invariantes; revisar essa modelagem conforme o projeto evoluir.

- Usar linguagem ubíqua consistente entre requisitos, código e testes.
- Modelar contextos delimitados e suas relações sem presumir que cada contexto
  seja um serviço ou contêiner separado.
- Identificar entidades, objetos de valor, agregados e eventos quando fizerem
  sentido para as regras de negócio, sem criar estruturas desnecessárias.
- Manter as regras e invariantes no domínio; casos de uso coordenam o fluxo.
  HTTP, banco, OCR e provedores ficam em adaptadores de entrada ou infraestrutura.
- Fazer as dependências apontarem para o domínio e os contratos necessários à
  aplicação, sem importar FastAPI, SQLAlchemy ou provedores no domínio.
- Testar regras do domínio independentemente de banco, rede e serviços externos;
  testar separadamente os contratos e integrações dos adaptadores.

Essa diretriz se aplica a todas as etapas, inclusive quando um item mencionar
somente um endpoint, modelo ou integração.

## Política proposta de retenção das imagens

- Para uma encomenda registrada, excluir a foto na confirmação da retirada ou
  ao completar 30 dias desde o recebimento da foto, o que ocorrer primeiro.
- Para um processamento pendente ou que falhou, excluir a foto ao completar
  30 dias desde seu recebimento, mesmo sem encomenda registrada.
- A política se aplica às cópias da foto mantidas pela solução, incluindo
  originais, versões pré-processadas e arquivos temporários. O histórico da
  encomenda não precisa ser apagado junto com a imagem; seus dados e
  metadados pessoais devem ter retenção definida separadamente.
- A exclusão deve ser automática, rastreável e sujeita a tratamento explícito
  de falhas. Backups e restaurações precisam de procedimento compatível com
  essa política, sem restaurar imagens que já deveriam ter sido excluídas.

Esta é uma decisão de projeto, não uma afirmação de que a LGPD estabelece esse
prazo. Antes de usar imagens reais, a política e eventuais obrigações legais
ou exceções devem ser validadas com o responsável pelo tratamento e
orientação jurídica.

## 0. Decisões antes de implementar

O [registro de decisões e recomendações](./decisoes-iniciais-api-recebeapi.md)
documenta o contrato de confirmação e a modelagem DDD iniciais, além de
recomendações para os demais itens. Itens parcialmente resolvidos permanecem
abertos até que suas pendências sejam concluídas.

- [ ] **0.01** Confirmar se a API ficará em `recebeapi/` ou em repositório próprio.
- [ ] **0.02** Definir onde as imagens do MVP serão armazenadas.
- [ ] **0.03** Detalhar o procedimento de exclusão, backups e eventuais
      exceções legais para a política de retenção proposta acima.
- [ ] **0.04** Definir as operações permitidas por condomínio e tipo de cliente.
- [ ] **0.05** Definir emissão, proteção, rotação e revogação das API Keys,
      considerando que credenciais no navegador podem ser expostas.
- [ ] **0.06** Selecionar o leitor de QR Code e códigos de barras.
- [ ] **0.07** Selecionar o mecanismo de OCR e os dados de idioma.
- [ ] **0.08** Verificar compatibilidade e licenças das bibliotecas de leitura.
- [ ] **0.09** Definir as etiquetas de teste e seus gabaritos.
- [ ] **0.10** Definir a anonimização e as condições de uso das imagens de teste.
- [x] **0.11** Definir o contrato de confirmação e correção da leitura pendente.
- [ ] **0.12** Definir identificação de eventos, idempotência e tentativas das integrações.
- [ ] **0.13** Decidir se o provedor de WhatsApp será simulado na demonstração.
- [x] **0.14** Registrar os termos principais e seus significados na linguagem ubíqua do domínio.
- [x] **0.15** Identificar os contextos delimitados necessários ao MVP e suas
      responsabilidades.
- [x] **0.16** Mapear as relações e os contratos entre os contextos identificados.
- [x] **0.17** Identificar as regras e invariantes do registro e da retirada.
- [x] **0.18** Identificar os candidatos a entidades, objetos de valor,
      agregados e eventos, revisando-os durante a implementação.

**Conclusão:** as escolhas que bloqueiam cada atividade estão registradas antes de sua implementação. A modelagem DDD dos itens 0.14 a 0.18 deve orientar a implementação das regras de negócio; decisões sobre integrações podem avançar em paralelo à fundação quando não houver bloqueio.

## 1. Criar a estrutura inicial

- [ ] **1.01** Criar o diretório `recebeapi/` no local confirmado em 0.01.
- [ ] **1.02** Criar o pacote `recebeapi/src/recebeapi/`.
- [ ] **1.03** Criar `recebeapi/tests/`.
- [ ] **1.04** Criar `recebeapi/migrations/`.
- [ ] **1.05** Criar `recebeapi/src/recebeapi/main.py` como ponto de entrada.
- [ ] **1.06** Criar `recebeapi/pyproject.toml` com metadados e configuração
      de instalação do pacote.
- [ ] **1.07** Declarar FastAPI e servidor ASGI como dependências de execução.
- [ ] **1.08** Declarar pytest e HTTPX como dependências de teste.
- [ ] **1.09** Fixar versões compatíveis e registrar a resolução de dependências.
- [ ] **1.10** Criar `recebeapi/README.md` com objetivo e instruções iniciais.
- [ ] **1.11** Instalar o projeto em ambiente isolado e verificar a instalação.
- [ ] **1.12** Organizar o código do domínio separado dos casos de uso.
- [ ] **1.13** Organizar adaptadores HTTP e infraestrutura separados do domínio.

**Conclusão:** a estrutura existe e o projeto Python pode ser instalado de
forma reproduzível. Nenhum arquivo de configuração do LaTeX foi substituído.

## 2. Criar a API mínima

- [ ] **2.01** Inicializar a aplicação FastAPI em `main.py`.
- [ ] **2.02** Criar endpoint de vida para verificar se o processo responde.
- [ ] **2.03** Criar endpoint de prontidão separado do endpoint de vida.
- [ ] **2.04** Configurar o comando de execução pelo servidor ASGI.
- [ ] **2.05** Verificar a disponibilidade da documentação OpenAPI.
- [ ] **2.06** Testar a inicialização e a resposta dos endpoints.

**Conclusão:** a aplicação inicia e o teste da API mínima passa; a prontidão deve passar a verificar o banco quando ele for integrado.

## 3. Criar a imagem da API

- [ ] **3.01** Criar `recebeapi/Dockerfile` com base Python 3.13.
- [ ] **3.02** Definir o diretório de trabalho e copiar os arquivos necessários à instalação da aplicação.
- [ ] **3.03** Instalar a aplicação e as dependências fixadas na imagem.
- [ ] **3.04** Configurar o comando de inicialização da API no contêiner.
- [ ] **3.05** Criar `recebeapi/.dockerignore`, excluindo segredos e arquivos locais desnecessários.
- [ ] **3.06** Definir um ambiente ou serviço de teste com as dependências necessárias, sem obrigá-las na imagem de produção.
- [ ] **3.07** Construir a imagem e verificar a inicialização da API.

**Conclusão:** a imagem é construída e a API inicia no contêiner sem incluir segredos ou depender de arquivos não documentados.

## 4. Criar o Compose de desenvolvimento

- [ ] **4.01** Criar `recebeapi/compose.yaml`.
- [ ] **4.02** Declarar o serviço `db` com PostgreSQL 16.
- [ ] **4.03** Configurar variáveis de inicialização do banco, sem valores
      reais versionados.
- [ ] **4.04** Criar volume nomeado para os dados do PostgreSQL.
- [ ] **4.05** Configurar `healthcheck` do banco com `pg_isready`.
- [ ] **4.06** Manter a porta do banco sem publicação no host por padrão.
- [ ] **4.07** Declarar o serviço `api` usando o Dockerfile da etapa 3.
- [ ] **4.08** Configurar `db` como endereço de banco na rede do Compose.
- [ ] **4.09** Publicar a porta da API somente em `127.0.0.1:8000`.
- [ ] **4.10** Montar o código da API e habilitar recarga no desenvolvimento.
- [ ] **4.11** Configurar a API para aguardar a saúde do banco na inicialização.

**Conclusão:** os serviços iniciam juntos, o banco não fica acessível publicamente e a API responde no endereço local documentado.

## 5. Configurar variáveis e documentar a execução

- [ ] **5.01** Criar `recebeapi/.env.example` com as variáveis do banco.
- [ ] **5.02** Documentar no mesmo arquivo as variáveis da API e dos componentes já configurados, sem segredos reais.
- [ ] **5.03** Configurar o Git para ignorar `.env` e outros arquivos com credenciais, preservando `.env.example`.
- [ ] **5.04** Verificar que arquivos de segredos estão excluídos pelo
      `.dockerignore`.
- [ ] **5.05** Documentar como preparar o `.env` local.
- [ ] **5.06** Documentar construção, inicialização e consulta de logs.
- [ ] **5.07** Documentar execução dos testes e encerramento dos serviços.
- [ ] **5.08** Explicar a preservação e o risco de remoção dos volumes.

**Conclusão:** outra pessoa consegue seguir as instruções em ambiente limpo
sem receber credenciais reais.

## 6. Validar o ambiente base

- [ ] **6.01** Preparar o ambiente local seguindo o README.
- [ ] **6.02** Construir e iniciar os serviços pelo Compose.
- [ ] **6.03** Confirmar que o banco passa no `healthcheck`.
- [ ] **6.04** Consultar os endpoints de vida e prontidão disponíveis.
- [ ] **6.05** Abrir a documentação OpenAPI no endereço local.
- [ ] **6.06** Confirmar que o PostgreSQL não tem porta publicada no host.
- [ ] **6.07** Criar dado sintético no banco para verificar o volume.
- [ ] **6.08** Reiniciar os serviços e confirmar que o dado continua presente.
- [ ] **6.09** Executar os testes existentes no ambiente documentado.

**Conclusão:** inicialização, isolamento, saúde e persistência foram
verificados. A conexão da aplicação, a prontidão dependente do banco e o
isolamento do banco de testes são completados e verificados na etapa 7.

## 7. Configurar persistência e migrações

- [ ] **7.01** Adicionar SQLAlchemy e Psycopg às dependências de execução.
- [ ] **7.02** Adicionar Alembic e atualizar a resolução de dependências.
- [ ] **7.03** Ler a configuração de conexão pelas variáveis de ambiente.
- [ ] **7.04** Criar a conexão da aplicação com o PostgreSQL.
- [ ] **7.05** Reportar falha de configuração ou conexão explicitamente.
- [ ] **7.06** Integrar a verificação de banco ao endpoint de prontidão.
- [ ] **7.07** Testar prontidão com banco disponível e indisponível.
- [ ] **7.08** Configurar Alembic para usar a conexão da aplicação.
- [ ] **7.09** Criar a primeira migração necessária ao esquema inicial.
- [ ] **7.10** Documentar o comando explícito de aplicação das migrações.
- [ ] **7.11** Aplicar e verificar as migrações em banco de teste vazio.
- [ ] **7.12** Configurar banco e dados de integração isolados do desenvolvimento.
- [ ] **7.13** Executar os testes de conexão e migração no banco isolado.
- [ ] **7.14** Definir as portas de persistência necessárias aos casos de uso.
- [ ] **7.15** Implementar os adaptadores PostgreSQL sem acoplar o domínio ao ORM.

**Conclusão:** o esquema pode ser criado de forma reproduzível. Migrações são executadas explicitamente, não automaticamente por cada réplica da API.

## 8. Implementar cadastro e segurança

- [ ] **8.01** Modelar condomínio e sua identificação.
- [ ] **8.02** Modelar unidade associada ao condomínio.
- [ ] **8.03** Modelar morador e sua associação à unidade.
- [ ] **8.04** Modelar porteiro e seu vínculo de autorização ao condomínio.
- [ ] **8.05** Modelar local padrão de armazenamento por condomínio.
- [ ] **8.06** Criar migrações para os cadastros definidos.
- [ ] **8.07** Implementar emissão e armazenamento protegido de API Keys
      conforme a política aprovada.
- [ ] **8.08** Implementar validação da API Key nas operações protegidas.
- [ ] **8.09** Implementar autorização por condomínio e operação.
- [ ] **8.10** Implementar revogação das credenciais conforme a política.
- [ ] **8.11** Criar operações autenticadas para manutenção do cadastro mínimo.
- [ ] **8.12** Rejeitar dados inválidos ou conflitantes sem substituir
      cadastros válidos.
- [ ] **8.13** Testar credenciais ausentes, inválidas e revogadas.
- [ ] **8.14** Testar operações não autorizadas e acesso entre condomínios.
- [ ] **8.15** Verificar que respostas e logs não expõem credenciais.
- [ ] **8.16** Testar as invariantes do cadastro no domínio, sem banco ou HTTP.

**Conclusão:** clientes acessam somente os dados e operações autorizados;
credenciais não aparecem em logs ou respostas.

## 9. Implementar recebimento e leitura de fotos

- [ ] **9.01** Definir o contrato de envio de foto e unidade opcional.
- [ ] **9.02** Criar endpoint autenticado de recebimento da foto.
- [ ] **9.03** Validar tipos JPEG/PNG e conteúdo efetivo do arquivo.
- [ ] **9.04** Aplicar limites de tamanho e condições de processamento.
- [ ] **9.05** Criar mecanismo de armazenamento privado conforme a etapa 0.
- [ ] **9.06** Registrar a referência da imagem associada ao processamento.
- [ ] **9.07** Implementar leitura de QR Code e código de barras.
- [ ] **9.08** Implementar OCR complementar com o mecanismo selecionado.
- [ ] **9.09** Garantir que a tentativa de leitura de códigos anteceda o OCR.
- [ ] **9.10** Registrar resultados e falhas de códigos e OCR separadamente.
- [ ] **9.11** Normalizar e documentar a confiança do OCR na escala 0–100,
      sem tratá-la como probabilidade calibrada.
- [ ] **9.12** Testar formatos inválidos, imagem corrompida e limites de tamanho.
- [ ] **9.13** Testar imagem legível, imagem ilegível e ausência de código.
- [ ] **9.14** Testar erro do mecanismo OCR e preservação do resultado da leitura.
- [ ] **9.15** Isolar leitores e armazenamento por contratos usados pela
      aplicação, com implementações na infraestrutura.
- [ ] **9.16** Registrar a data e hora de recebimento da foto para calcular o
      prazo máximo de 30 dias.
- [ ] **9.17** Implementar exclusão automática no vencimento, inclusive para
      processamentos pendentes ou com falha.
- [ ] **9.18** Excluir as cópias originais, pré-processadas e temporárias
      conforme a política aprovada.
- [ ] **9.19** Registrar o resultado da exclusão sem armazenar conteúdo da
      imagem; sinalizar falhas e permitir nova tentativa.
- [ ] **9.20** Testar vencimento de fotos pendentes e com falha, ausência de
      exclusão antecipada e falha seguida de nova tentativa.

**Conclusão:** a ausência de código não impede a tentativa de OCR; falhas são informadas sem apresentar registro de encomenda como concluído.

## 10. Implementar validação e encomendas

- [ ] **10.01** Definir estados e identificador do processamento de imagem.
- [ ] **10.02** Validar unidade e destinatário contra o cadastro do condomínio.
- [ ] **10.03** Detectar divergência relevante entre as fontes de leitura.
- [ ] **10.04** Exigir confirmação para confiança inferior a 40 ou divergência relevante.
- [ ] **10.05** Persistir o processamento pendente sem criar encomenda definitiva.
- [ ] **10.06** Criar operação autenticada para confirmar ou corrigir a leitura.
- [ ] **10.07** Validar novamente os dados após a confirmação ou correção.
- [ ] **10.08** Modelar encomenda e suas transições de estado válidas.
- [ ] **10.09** Criar migrações para encomendas, processamento e histórico.
- [ ] **10.10** Registrar encomenda somente com unidade e destinatário validados.
- [ ] **10.11** Associar o local informado ou o local padrão válido.
- [ ] **10.12** Registrar o evento inicial e a referência ao processamento.
- [ ] **10.13** Criar consulta autorizada de encomenda e histórico.
- [ ] **10.14** Criar operação de alteração de local preservando o histórico.
- [ ] **10.15** Criar operação de confirmação de retirada.
- [ ] **10.16** Impedir retirada repetida e nova notificação de chegada após a retirada.
- [ ] **10.17** Testar sucesso, baixa confiança, divergência e confirmação.
- [ ] **10.18** Testar correção insuficiente e ausência de registro definitivo.
- [ ] **10.19** Testar transições, alteração de local e retirada repetida.
- [ ] **10.20** Testar isolamento das consultas e alterações entre condomínios.
- [ ] **10.21** Implementar as invariantes de registro e retirada no domínio, preservando os limites dos agregados identificados.
- [ ] **10.22** Organizar registro, confirmação e retirada como casos de uso que coordenam domínio e portas necessárias.
- [ ] **10.23** Testar as invariantes e transições do domínio sem banco, HTTP ou provedores externos.
- [ ] **10.24** Acionar a exclusão da foto na confirmação da retirada quando
      ela ocorrer antes do prazo de 30 dias.
- [ ] **10.25** Testar retirada antes do vencimento e vencimento antes da
      retirada, preservando o histórico autorizado da encomenda.

**Conclusão:** registro, confirmação pendente e falha são resultados
distintos; nenhuma encomenda definitiva é criada com dados não validados.

## 11. Implementar integrações

- [ ] **11.01** Definir a interface de entrada de mensagens do WhatsApp.
- [ ] **11.02** Definir a interface de envio de notificações.
- [ ] **11.03** Implementar adaptador simulado para testes e demonstração.
- [ ] **11.04** Criar endpoint de webhook de entrada do provedor selecionado.
- [ ] **11.05** Validar autenticidade e origem do webhook conforme o provedor.
- [ ] **11.06** Autorizar o número remetente e identificar seu condomínio.
- [ ] **11.07** Encaminhar a foto recebida ao fluxo comum de processamento.
- [ ] **11.08** Retornar o resultado ou pedido de confirmação no canal previsto.
- [ ] **11.09** Solicitar notificação ao morador após o registro definitivo.
- [ ] **11.10** Registrar tentativas, estados e erros sem expor dados desnecessários.
- [ ] **11.11** Criar configuração autorizada de destinos de webhook de saída.
- [ ] **11.12** Restringir destinos de saída conforme a política de segurança.
- [ ] **11.13** Publicar eventos previstos com identificador e dados autorizados.
- [ ] **11.14** Aplicar a política definida de tentativas e idempotência.
- [ ] **11.15** Testar webhook inválido e remetente não autorizado.
- [ ] **11.16** Testar falha de envio sem desfazer o registro da encomenda.
- [ ] **11.17** Testar repetição, falhas e registro das entregas de webhooks.
- [ ] **11.18** Testar os contratos dos adaptadores sem alterar as regras do domínio para cada provedor.

**Conclusão:** falhas de notificação não desfazem registros; aceite pelo
provedor não é apresentado como entrega confirmada.

## 12. Documentar e avaliar o MVP

- [ ] **12.01** Documentar entradas e autenticação no OpenAPI.
- [ ] **12.02** Documentar estados, respostas, confirmação e erros no OpenAPI.
- [ ] **12.03** Criar exemplo de envio e interpretação do resultado em `curl`.
- [ ] **12.04** Criar exemplo equivalente em Python.
- [ ] **12.05** Testar o fluxo completo de registro automático e retirada.
- [ ] **12.06** Testar confirmação humana e falha de processamento.
- [ ] **12.07** Testar o fluxo com os adaptadores simulados.
- [ ] **12.08** Medir acerto por campo, confirmação manual e identificação
      incorreta no conjunto com gabarito.
- [ ] **12.09** Medir o tempo de registro automático nas condições definidas.
- [ ] **12.10** Registrar denominadores, versões, condições e limitações dos testes.
- [ ] **12.11** Documentar roteiro de demonstração em ambiente limpo.
- [ ] **12.12** Executar o roteiro documentado e registrar seus resultados.
- [ ] **12.13** Validar o contrato com a PWA externa quando ela estiver disponível.
- [ ] **12.14** Revisar os limites entre domínio, aplicação e adaptadores e
      verificar que o domínio não depende das tecnologias externas.

**Conclusão:** demonstração e testes são reproduzíveis; a meta de registro
automático inferior a 30 segundos é verificada nas condições definidas, com
espera humana e falhas externas reportadas separadamente.

## 13. Preparar implantação futura no servidor

Esta etapa não faz parte da entrega do MVP em ambiente controlado.

- [ ] **13.01** Definir servidor, região, orçamento e responsáveis.
- [ ] **13.02** Definir domínio, volume esperado e metas de recuperação.
- [ ] **13.03** Criar configuração de homologação com Caddy, API e banco privado.
- [ ] **13.04** Apontar DNS e validar emissão e renovação do certificado HTTPS.
- [ ] **13.05** Restringir portas públicas e proteger SSH por chave.
- [ ] **13.06** Fornecer segredos fora do Git e das imagens dos contêineres.
- [ ] **13.07** Configurar backup externo protegido do banco.
- [ ] **13.08** Configurar backup externo protegido das imagens.
- [ ] **13.09** Testar restauração conjunta do banco e das imagens.
- [ ] **13.10** Documentar implantação e migrações explícitas.
- [ ] **13.11** Configurar monitoramento e alertas sem dados sensíveis.
- [ ] **13.12** Documentar e testar rollback compatível com as migrações.
- [ ] **13.13** Definir e testar retenção e exclusão das imagens nos backups,
      considerando o prazo máximo e as obrigações legais aplicáveis.
- [ ] **13.14** Testar que uma restauração não torna novamente acessíveis
      imagens já sujeitas à exclusão.

**Conclusão:** a homologação demonstra os procedimentos de acesso, entrega e recuperação definidos; ela não implica que produção esteja aprovada.
