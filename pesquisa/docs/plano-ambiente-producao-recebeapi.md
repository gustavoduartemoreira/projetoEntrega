# Plano proposto de ambiente de produção do RecebeAPI

**Status:** arquitetura conceitual para evolução futura  
**Escopo:** operação do RecebeAPI após o MVP; não representa implantação realizada

## 1. Objetivo e limites

Este plano descreve uma possível arquitetura para operar o RecebeAPI em
produção, com separação entre aplicação, persistência de dados e serviços de
apoio. A proposta é independente de provedor de nuvem e não define capacidade,
orçamento, disponibilidade ou metas de serviço.

A produção está fora do escopo atual do MVP, que será avaliado em ambiente
controlado, sem clientes reais nem metas de SLA. Portanto, as decisões abaixo
são requisitos para uma etapa futura de projeto e não resultados de implantação
ou de testes operacionais.

## 2. Arquitetura conceitual

```mermaid
flowchart LR
    Clients[Aplicativos e canais autorizados]
    Edge[Entrada HTTPS<br/>balanceador ou gateway]
    API[Contêineres stateless<br/>API RecebeAPI]
    DB[(PostgreSQL gerenciado<br/>rede privada)]
    Store[(Armazenamento privado<br/>de imagens)]
    Secrets[Gerenciador de segredos]
    Obs[Logs, métricas e alertas]
    Providers[Provedores externos<br/>WhatsApp e webhooks]

    Clients -->|HTTPS| Edge
    Edge --> API
    API --> DB
    API --> Store
    Secrets -. credenciais .-> API
    API --> Obs
    API <-->|Integração autenticada| Providers
```

O fluxo externo deve terminar em uma entrada HTTPS. O banco e o armazenamento
de imagens não devem aceitar conexões públicas: somente os componentes
autorizados da aplicação devem acessá-los pela rede privada. A API deve ser
stateless, sem depender de arquivos locais do contêiner para manter dados
duráveis, permitindo substituir ou reiniciar instâncias sem perder registros.

## 3. Componentes e responsabilidades

| Componente | Proposta | Condições para implementação |
|---|---|---|
| Entrada HTTPS | Balanceador ou gateway gerenciado, com certificado TLS e encaminhamento apenas para a API. | Definir domínios, política TLS, limites de requisição e controles de tráfego. |
| API | Imagem versionada da aplicação executada em serviço gerenciado de contêineres. O número de instâncias e os limites de recursos devem ser definidos após medir carga. | Manter instâncias substituíveis; não armazenar arquivos ou estado de negócio no disco local. |
| Banco de dados | PostgreSQL gerenciado, acessível apenas por rede privada e com credenciais de privilégio mínimo. | Definir região, capacidade, estratégia de migração, retenção de backups e procedimento de restauração. |
| Imagens | Armazenamento de objetos privado, com criptografia e acesso restrito pela aplicação. | Aprovar finalidade, prazo de retenção, exclusão e eventual anonimização antes de receber imagens reais. |
| Segredos | Serviço de gerenciamento de segredos para credenciais de banco, API Keys e tokens de provedores. | Não inserir segredos na imagem, no repositório, em logs ou em variáveis expostas ao cliente. Planejar rotação e revogação. |
| Observabilidade | Coleta de logs, métricas de saúde e alertas operacionais. | Remover ou mascarar dados pessoais, imagens, tokens e API Keys; definir responsáveis e critérios de alerta. |
| Integrações | Adaptadores isolados para notificações e webhooks, com registro de tentativas, idempotência e falhas. | Confirmar provedores, contratos, limites de envio, proteção de webhooks e política de retentativa. |

Uma fila gerenciada para notificações ou processamento assíncrono pode ser
considerada se a avaliação demonstrar necessidade de desacoplamento ou volume
que justifique essa complexidade. Ela não é requisito da arquitetura mínima
proposta nem do MVP.

## 4. Segurança, dados e operação

- Restringir a entrada pública aos endpoints necessários e aplicar HTTPS em
  todas as comunicações externas.
- Manter banco, armazenamento de imagens e serviços administrativos em redes
  privadas; conceder acesso por identidade e privilégio mínimo.
- Separar ambientes de desenvolvimento, teste e produção, com credenciais,
  bancos e dados distintos.
- Validar arquivos recebidos e armazenar imagens sem torná-las públicas.
  Definir e documentar prazo de retenção e exclusão antes de utilizar dados
  reais.
- Não registrar em logs credenciais, conteúdo integral das imagens ou dados
  pessoais que não sejam necessários ao diagnóstico.
- Monitorar disponibilidade dos componentes, erros de processamento,
  conexões ao banco e resultados de notificações e webhooks, sem afirmar metas
  de SLA antes de defini-las.
- Manter backups automatizados do banco e testar periodicamente a restauração.
  Cópias de segurança não substituem a política de retenção e exclusão.

## 5. Entrega e recuperação

1. Construir uma imagem imutável da API em integração contínua.
2. Executar testes automatizados e verificações de dependências antes de
   publicar a imagem em um registro privado.
3. Implantar primeiro em ambiente de homologação, usando configuração e dados
   não produtivos.
4. Executar migrações de banco de forma explícita e compatível com a versão da
   aplicação em implantação.
5. Promover a versão aprovada para produção com procedimento documentado de
   reversão da aplicação e recuperação do banco.
6. Monitorar a implantação e registrar a versão, as migrações e os resultados
   das verificações de saúde.

O modo de implantação, a estratégia de atualização sem interrupção e as metas
de recuperação devem ser escolhidos de acordo com o provedor e com os
requisitos operacionais que ainda precisam ser levantados. Não se presume
orquestração por Kubernetes; uma plataforma gerenciada mais simples deve ser
preferida se atender aos requisitos confirmados.

## 6. Etapas para tornar a proposta executável

1. Definir o volume esperado, os canais que serão efetivamente habilitados e
   os requisitos de disponibilidade e recuperação.
2. Selecionar provedor e região considerando custo, privacidade, suporte a
   PostgreSQL, armazenamento de objetos, gestão de segredos e observabilidade.
3. Aprovar políticas de acesso, retenção e exclusão de imagens e dados de
   moradores.
4. Definir contratos e credenciais dos provedores externos e como as API Keys
   serão provisionadas, rotacionadas e revogadas.
5. Implementar infraestrutura e pipeline de entrega em ambiente de
   homologação, com segregação de segredos e dados.
6. Validar restauração de backup, atualização e reversão, segurança de acesso,
   logs e comportamento das integrações.
7. Só então decidir se há evidências e condições para uma implantação real,
   com critérios de aceite e responsáveis definidos.

## 7. Decisões ainda abertas

Antes de qualquer implantação, ainda será necessário definir:

- provedor de nuvem, região e orçamento;
- volume esperado, concorrência e requisitos de disponibilidade;
- metas de recuperação de dados e de serviço, incluindo RPO e RTO, se
  aplicáveis;
- armazenamento e prazo de retenção das imagens, incluindo exclusão;
- política de API Keys e identidades de serviço;
- provedor de WhatsApp, endpoints de webhook e tratamento de falhas;
- requisitos de privacidade, auditoria, monitoramento e resposta a incidentes.

Sem essas definições, não é possível estimar custo, capacidade, disponibilidade
ou conformidade da solução. A arquitetura acima deve ser tratada como direção
para análise futura, não como compromisso de produção.

## 8. Critérios para uma futura validação

Uma futura avaliação de produção deverá demonstrar, no mínimo, que:

- apenas tráfego HTTPS autorizado alcança a API;
- banco, imagens e segredos não ficam expostos publicamente;
- reiniciar ou substituir instâncias da API não causa perda de dados;
- backups podem ser restaurados dentro das metas que vierem a ser aprovadas;
- credenciais podem ser revogadas e rotacionadas sem alteração do código;
- falhas de provedores são registradas sem produzir confirmações falsas de
  envio;
- logs e alertas permitem diagnóstico sem exposição desnecessária de dados;
- custos, capacidade e metas operacionais foram definidos e medidos no
  ambiente escolhido.

Até que essas verificações sejam realizadas, a arquitetura permanece uma
proposta conceitual.
