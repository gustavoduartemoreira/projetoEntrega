# Plano de implementação da RecebeAPI

**Status:** proposta para orientar a implementação; não representa software ou
infraestrutura já implantados.

**Escopo:** API, processamento de imagens, integrações e infraestrutura de
apoio. A PWA será desenvolvida em outro repositório e consumirá a API como
cliente externo; sua implementação e seus contêineres não fazem parte deste
plano.

## 1. Objetivo e premissas

Entregar um MVP reproduzível em ambiente controlado que receba uma fotografia
de etiqueta, processe seus dados, solicite confirmação quando necessário,
registre a encomenda validada e permita consultar seu histórico e confirmar a
retirada. O fluxo será compartilhado pelos clientes HTTP e pelo adaptador de
entrada do WhatsApp.

O repositório atual contém o trabalho acadêmico e os arquivos Docker do
LaTeX, mas ainda não contém a implementação da API. Como ponto de partida,
este plano utiliza `recebeapi/` neste repositório, sem substituir o `Dockerfile`
ou o Compose existentes na raiz. Se a API for criada em repositório próprio,
`recebeapi/` corresponderá à raiz desse repositório.

O MVP não pressupõe clientes reais, produção, SLA, fila, processamento em lote
ou serviços pagos. O WhatsApp poderá ser simulado na demonstração. Lembretes,
expiração automática e relatórios permanecem como evolução pós-MVP.

## 2. Arquitetura e fluxo

```mermaid
flowchart LR
    PWA["PWA<br/>repositório separado"]
    App["Aplicativo condominial"]
    WA["Provedor de WhatsApp"]
    Proxy["Caddy<br/>HTTPS"]
    API["RecebeAPI<br/>FastAPI"]
    Read["Leitura de códigos<br/>e OCR"]
    DB[("PostgreSQL")]
    Files[("Imagens privadas")]

    PWA <-->|"HTTP / JSON"| Proxy
    App <-->|"HTTP / JSON"| Proxy
    WA <-->|"Webhook / resposta HTTP"| Proxy
    Proxy <-->|"Requisição / resposta"| API
    API <--> Read
    API <--> DB
    API <--> Files
    API -->|"Nova requisição de saída"| WA
```

O Caddy é previsto para acesso HTTPS no servidor; no desenvolvimento local, o
cliente pode acessar a API diretamente em `127.0.0.1`. O retorno HTTP passa
pelo Caddy quando a requisição entra por ele. A resposta ao webhook do
WhatsApp é distinta de uma nova requisição da API ao provedor para enviar
mensagem.

Leitura e OCR são componentes lógicos da API, não um `worker` obrigatório.
Inicialmente podem executar no processo da aplicação; a separação em worker e
o uso de fila dependem de medições e de uma decisão posterior. As imagens não
devem ficar apenas no sistema de arquivos efêmero do contêiner.

## 3. Tecnologias e versões propostas

As versões abaixo são bases de planejamento, não dependências já instaladas.
Antes da implementação, verificar compatibilidade e suporte de segurança. Fixar
versões exatas das bibliotecas e registrar um arquivo de resolução de
dependências; registrar também as versões das imagens e, para entregas
reproduzíveis, seus digests. Atualizações devem ser testadas e deliberadas.

| Componente | Base proposta | Aplicação |
|---|---|---|
| Python | 3.13, imagem oficial `python:3.13-slim` | API e processamento |
| FastAPI, Pydantic e Uvicorn | Versões exatas a definir e fixar | HTTP, validação e OpenAPI |
| SQLAlchemy, Alembic e Psycopg | Versões exatas a definir e fixar | Persistência, migrações e driver PostgreSQL |
| PostgreSQL | 16, imagem oficial; variante exata a fixar | Banco relacional |
| Tesseract | Versão de pacote e dados de idioma a definir | OCR em português, sujeito a avaliação |
| Leitor QR Code/código de barras | Biblioteca e versão a selecionar | Leitura anterior ao OCR |
| pytest e HTTPX | Versões exatas a definir e fixar | Testes |
| Docker Engine e Compose | Versões estáveis suportadas, Compose plugin v2 | Ambiente reproduzível |
| Caddy | Versão 2, imagem oficial e digest a fixar | Proxy reverso e HTTPS no servidor |
| Sistema do servidor | Ubuntu Server 24.04 LTS como opção inicial | Hospedagem futura; sujeito à escolha do ambiente |

As dependências de sistema do OCR e do leitor devem ser instaladas
explicitamente na imagem da API. Escolher as bibliotecas após testar
compatibilidade, licenças e resultados com etiquetas do conjunto de avaliação.
Não há dependência de Node.js para a API.

## 4. Estrutura inicial prevista

```text
recebeapi/
├── src/recebeapi/
│   ├── api/                 # HTTP, autenticação e schemas
│   ├── application/         # casos de uso e portas
│   ├── domain/              # regras e entidades
│   ├── infrastructure/      # banco, imagens, OCR e integrações
│   └── main.py
├── tests/
├── migrations/
├── deploy/                  # configuração futura para servidor
├── Dockerfile
├── compose.yaml             # desenvolvimento
├── .dockerignore
├── .env.example
├── pyproject.toml
└── README.md
```

Os nomes e a granularidade podem ser ajustados durante a implementação. O
domínio não deve depender diretamente de FastAPI, PostgreSQL, OCR ou de um
provedor específico.

## 5. Ambiente local com contêineres

| Serviço/recurso | Configuração proposta |
|---|---|
| `api` | Imagem Python própria, código montado para desenvolvimento, recarga local e publicação em `127.0.0.1:8000`. |
| `db` | PostgreSQL com `pg_isready`, volume nomeado e sem porta pública por padrão. A API usa `db:5432` na rede do Compose. |
| Imagens | Armazenamento privado persistente para o MVP, após definir retenção e exclusão; não expor diretamente como arquivos públicos. |
| Caddy | Opcional localmente; necessário apenas quando se validar o caminho HTTPS do servidor. |

O Compose deve aguardar a saúde do banco para iniciar a API. A aplicação deve
expor verificação de vida e prontidão, distinguindo processo ativo de
dependências necessárias disponíveis; uma falha posterior do banco também
precisa ser reportada. Rodar migrações de modo explícito, não em cada réplica
da API. Testes de integração devem usar banco e dados isolados, sem compartilhar
o banco de desenvolvimento.

Documentar em `.env.example` os nomes das variáveis de banco, aplicação,
armazenamento e integrações, sem segredos reais. Ignorar `.env` e outros
arquivos de credenciais no Git e no contexto da imagem. Usar dados sintéticos
ou anonimizados em testes.

**Fluxo previsto**, após criação dos arquivos e definição dos comandos no
projeto:

```bash
cd recebeapi
cp .env.example .env
# Preencher .env com valores exclusivos do ambiente local.
docker compose up --build -d
docker compose exec api alembic upgrade head
docker compose exec api pytest
docker compose down
```

O comando de testes pressupõe que as dependências de teste estejam presentes
no serviço ou em um serviço dedicado; definir isso no Compose. `down` preserva
os volumes. Remover volumes apaga dados e não deve fazer parte do fluxo
rotineiro.

## 6. Contrato HTTP inicial

Os caminhos e códigos abaixo são propostas a confirmar na definição do
contrato OpenAPI. O canal de cliente autenticado pode enviar foto e unidade
opcional em `multipart/form-data` para `POST /v1/encomendas`.

| Resultado | Resposta proposta | Significado |
|---|---|---|
| Registrada | `201 Created`, `status: registered`, identificador da encomenda | Registro definitivo persistido. |
| Confirmação necessária | `200 OK`, `status: confirmation_required`, identificador do processamento | Leitura avaliada, mas nenhuma encomenda definitiva foi criada. |
| Imagem ilegível ou dados insuficientes | `422 Unprocessable Content`, `status: failed` | Solicitar nova foto ou correção, conforme o caso. |
| Requisição inválida | `400`, `413` ou `415`, conforme a causa | Entrada malformada, tamanho excedido ou tipo não aceito. |
| Autenticação/autorização | `401` ou `403`, conforme a causa | Credencial ausente/inválida ou operação não permitida. |
| Falha de infraestrutura | `5xx` apropriado | Erro explícito, sem apresentar sucesso ou divulgar detalhes internos. |

Se no futuro o processamento for realmente assíncrono, `202 Accepted` poderá
indicar trabalho aceito **ainda em processamento**, com identificador e
consulta de estado. Não usar `202` como sinônimo automático de confirmação
humana pendente após o processamento.

O [contrato inicial de confirmação](./decisoes-iniciais-api-recebeapi.md#2-contrato-inicial-de-confirmação--item-011)
detalha os endpoints de consulta e confirmação de um processamento pendente.
Definir também endpoints autenticados para consultar encomendas e histórico,
atualizar local e confirmar retirada. Respostas devem expor apenas dados autorizados do
condomínio; API Keys, conteúdo integral da imagem e detalhes internos de erro
não devem aparecer no retorno nem nos logs.

O OpenAPI deve documentar schemas, autenticação, estados, erros e exemplos
executáveis em `curl` e Python. Para a PWA separada, configurar CORS somente
para origens autorizadas quando necessário e definir como uma credencial
restrita será provisionada, protegida, rotacionada e revogada. Uma chave
embutida em código público de navegador não é secreta.

## 7. Etapas de implementação

Cada etapa termina com testes e critérios de aceite; os caminhos são sugestões
e não implicam que os arquivos já existam.

### Etapa 0 — Fechar decisões que bloqueiam o MVP

- [ ] Confirmar localização da API e escolhas de bibliotecas e versões.
- [ ] Definir política de retenção, exclusão e armazenamento privado das fotos.
- [ ] Definir permissões por condomínio e operação, provisionamento e revogação
      das API Keys, inclusive para clientes executados em navegador.
- [ ] Definir conjunto de etiquetas com gabarito e regras de anonimização.
- [ ] Definir contrato de confirmação, política de idempotência e tentativas
      de notificações e webhooks, e se o provedor será simulado.

**Aceite:** decisões necessárias à primeira entrega registradas; pontos ainda
abertos têm responsável e não são tratados como implementados.

### Etapa 1 — Fundação e Docker

- [ ] Criar projeto Python, Dockerfile, Compose, `.env.example` e README.
- [ ] Iniciar FastAPI e PostgreSQL, com saúde, rede interna e volume persistente.
- [ ] Configurar dependências fixadas, migrações, testes e logs sem segredos.
- [ ] Documentar execução em ambiente limpo, migrações e teste isolado.

**Aceite:** serviços iniciam conforme documentado; API responde localmente,
banco não é público, migrações executam e dados persistem após reinicialização.

### Etapa 2 — Cadastro e proteção de acesso

- [ ] Modelar condomínio, unidade, morador, porteiro e local padrão.
- [ ] Implementar cadastro mínimo autenticado e migrações correspondentes.
- [ ] Implementar API Keys com autorização por condomínio e operação.
- [ ] Testar credenciais inválidas e isolamento entre condomínios.

**Aceite:** cliente autorizado acessa apenas as operações e dados permitidos;
cadastros inválidos ou conflitantes não substituem dados válidos sem validação.

### Etapa 3 — Foto, leitura e validação

- [ ] Validar formato e conteúdo JPEG/PNG, tamanho e limites de processamento.
- [ ] Armazenar a referência da foto conforme a política aprovada.
- [ ] Ler QR Code/código de barras antes do OCR; executar OCR complementar.
- [ ] Registrar leituras e falhas separadamente, com confiança em escala 0–100,
      sem apresentá-la como probabilidade calibrada.
- [ ] Exigir confirmação quando a confiança for inferior a 40 ou houver
      divergência relevante; validar a identificação contra o cadastro.

**Aceite:** ausência de código não impede OCR; baixa confiança, divergência,
imagem ilegível ou dados insuficientes não resultam em registro definitivo.

### Etapa 4 — Encomendas e API

- [ ] Implementar processamento pendente, confirmação/correção e registro
      definitivo apenas com unidade e destinatário validados.
- [ ] Persistir estado, local de armazenamento e eventos relevantes.
- [ ] Implementar consultas autorizadas, alteração de local e retirada.
- [ ] Publicar contratos OpenAPI e exemplos de integração para clientes
      externos, incluindo a PWA em outro repositório.

**Aceite:** os três resultados da tabela de contrato são distinguíveis; o
histórico é rastreável, e retirada repetida ou nova notificação de chegada de
encomenda retirada são rejeitadas.

### Etapa 5 — Notificações e webhooks

- [ ] Criar portas e adaptadores para WhatsApp e webhook de entrada, com
      simulação para testes e demonstração.
- [ ] Validar origem do webhook e autorização do número remetente.
- [ ] Solicitar notificação após o registro; registrar tentativas e resultados.
- [ ] Implementar webhooks de saída autorizados, com identificação de eventos,
      tentativas e idempotência conforme a política aprovada.
- [ ] Restringir destinos e acesso a dados dos webhooks de saída; tratar falhas
      sem expor segredos ou informações pessoais desnecessárias.

**Aceite:** falha de envio não desfaz a encomenda; aceite pelo provedor não é
apresentado como entrega ou leitura. Entrada e saída seguem contratos distintos.

### Etapa 6 — Testes e demonstração

- [ ] Testar o fluxo completo de API, confirmação, retirada e integrações
      simuladas, incluindo erros e isolamento entre condomínios.
- [ ] Avaliar acerto por campo, confirmação manual e identificação incorreta
      em imagens com gabarito; registrar condições e denominadores.
- [ ] Medir o registro automático do recebimento integral da foto à
      persistência, verificando a meta inferior a 30 segundos; apresentar
      separadamente a espera humana e falhas externas.
- [ ] Documentar resultados, limitações, versões, exemplos e roteiro de
      demonstração em ambiente limpo.
- [ ] Integrar com a PWA externa quando disponível; validar o contrato sem
      incluir sua implementação neste repositório da API.

**Aceite:** demonstração reproduzível e resultados reportados sem extrapolar
além do conjunto testado. Uma simulação não comprova entrega de mensagem real.

## 8. Preparação futura para servidor

Produção está fora do MVP. A topologia abaixo é uma opção para um servidor
Linux único, diferente da alternativa gerenciada descrita no plano de produção;
a escolha depende de orçamento, volume, disponibilidade e recuperação.

1. Definir servidor e região, domínio, responsáveis, orçamento, capacidade,
   retenção, acesso e metas de recuperação. Não dimensionar recursos sem
   medir o processamento de imagens.
2. Em homologação, instalar Docker e Compose suportados e configurar Caddy,
   API e PostgreSQL com imagens versionadas; não montar código do host nem
   habilitar recarga de desenvolvimento.
3. Liberar externamente apenas `80` e `443` para o proxy e acesso SSH
   restrito por chave. Apontar DNS ao servidor e validar emissão e renovação
   do certificado; não publicar PostgreSQL ou porta interna da API.
4. Proteger segredos fora do Git e da imagem, aplicar privilégio mínimo,
   atualização de segurança e política de rotação de credenciais.
5. Persistir banco e imagens em armazenamento privado. Automatizar backups de
   **ambos**, protegidos e fora do servidor, e testar restauração conjunta,
   incluindo referências entre banco e imagens.
6. Criar pipeline de testes e construção de imagem imutável; executar
   migrações explicitamente e documentar implantação, verificação de saúde e
   rollback compatível com a versão do banco.
7. Configurar logs, métricas e alertas sem dados sensíveis; testar falhas,
   recuperação, acesso HTTPS e integrações antes de qualquer uso real.

Um volume Docker não é backup. HTTPS e um servidor único, por si só, não
garantem alta disponibilidade, recuperação ou conformidade com requisitos de
privacidade.

## 9. Referências e precedência

- [Requisitos do projeto](./4_requisitos.md).
- [Roadmap e backlog existentes](./roadmap-recebeapi.md).
- [Ambiente local Docker](./plano-ambiente-desenvolvimento-docker.md).
- [Plano conceitual de produção](./plano-ambiente-producao-recebeapi.md).
- [Componentes e fronteiras do domínio](./uml-componentes.md).
- [Diagrama de sequência de registro](./uml-sequencia-registro.md).

Este plano consolida as decisões da conversa para a implementação da **API**.
Em particular, substitui para este escopo os caminhos e tarefas da PWA dentro
de `recebeapi/` presentes no roadmap anterior: a PWA permanece como cliente
externo e será desenvolvida separadamente. Os requisitos funcionais continuam
sendo referência para o comportamento da API; detalhes ainda não decididos
devem ser resolvidos antes da respectiva implementação.
