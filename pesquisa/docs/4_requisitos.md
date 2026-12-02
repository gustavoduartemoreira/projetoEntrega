# Requisitos do Projeto - RecebeAPI

## 1. Visão geral

Este documento consolida os requisitos da API de recebimento inteligente de encomendas para condomínios, com base no Lean Inception (versão 3, [1_lean_inception_v3.md](./1_lean_inception_v3.md)) e no plano de arquitetura DDD.

A API é a camada de integração e processamento do negócio. A interface com os usuários finais não é uma interface nativa do produto: a foto da etiqueta chega por três canais de entrada, todos levando ao mesmo caso de uso de registro, e o morador é notificado por WhatsApp.

| Canal | Descrição |
|---|---|
| **A — WhatsApp** | O porteiro envia a foto por WhatsApp, sem instalar nada, e recebe a resposta no mesmo chat. |
| **B1 — PWA de referência** | Página web instalável, usada como cliente de demonstração, com câmera, leitura de código no aparelho e confirmação em um toque. Não é um produto de interface. |
| **B2 — Aplicativo existente** | Um aplicativo condominial já em uso envia a foto por `POST /v1/encomendas`, com integração mínima (uma API Key e uma chamada HTTP). |

O sistema tem como objetivo automatizar o registro de encomendas a partir de fotos de etiquetas, extrair dados por QR Code, barcode e OCR, registrar a entrega em um fluxo de armazenamento e notificação, e integrar esse processo com aplicativos condominiais existentes e com o WhatsApp, exigindo o mínimo de esforço de quem recebe a encomenda.

---

## 2. Requisitos funcionais

### RF-01 - Recebimento de foto da etiqueta
- O sistema deve permitir que o porteiro envie uma foto da etiqueta da encomenda.
- A imagem deve ser armazenada com referência para posterior consulta.
- O sistema deve aceitar imagens em formatos comuns, como JPEG e PNG.

### RF-02 - Leitura de QR Code e barcode da etiqueta
- O sistema deve identificar automaticamente QR Codes e códigos de barras presentes na etiqueta antes de realizar o OCR.
- A leitura do QR Code ou barcode deve priorizar a extração de identificadores únicos da encomenda, unidade, destinatário ou tracking.
- O sistema deve reconhecer diferentes padrões de código, incluindo códigos lineares e matriciais, quando presentes na etiqueta.
- O sistema deve armazenar o resultado da leitura do código juntamente com a imagem original.

### RF-03 - Processamento por OCR complementar
- O sistema deve processar a imagem para extrair texto da etiqueta após a leitura do código.
- O OCR deve identificar informações complementares como destinatário, remetente, unidade, tracking e transportadora.
- O sistema deve utilizar a leitura do QR Code/barcode como insumo para confirmar, validar ou complementar os dados extraídos por OCR.
- O sistema deve calcular o nível de confiança da leitura extraída.

### RF-04 - Validação da leitura de código e OCR
- O sistema deve validar se os dados extraídos por QR Code, barcode e OCR têm nível mínimo de confiabilidade.
- Quando a confiança for baixa, o sistema deve exigir confirmação manual.
- O sistema deve preferir dados obtidos por QR Code ou barcode quando estes forem consistentes e válidos.
- O sistema deve registrar a necessidade de intervenção humana quando houver inconsistência entre o código lido e o texto reconhecido pelo OCR.
- O sistema deve rejeitar fotos ilegíveis, solicitando uma nova foto em vez de registrar dados incorretos.

### RF-05 - Registro da encomenda
- O sistema deve criar o registro da encomenda com os dados validados.
- A encomenda deve conter informações como unidade, destinatário, remetente, local de armazenamento e status.
- O sistema deve impedir o registro de encomendas com dados incompletos ou inconsistentes.
- Quando o QR Code/barcode identificar a unidade ou o destinatário, esse registro deve servir como referência para validar o fluxo de recebimento.

### RF-06 - Definição do local de armazenamento
- O sistema deve permitir o cadastro do local onde a encomenda será guardada.
- O local pode ser um armário, área de portaria, depósito ou outro espaço definido.
- O sistema deve armazenar o histórico de alteração do local de armazenamento.

### RF-07 - Notificação ao morador
- O sistema deve enviar notificação ao morador sobre a chegada da encomenda.
- O canal prioritário de notificação deve ser o WhatsApp.
- O sistema deve incluir informações como unidade, local de retirada e fotos, quando necessárias.

### RF-08 - Integração por webhook
- O sistema deve disponibilizar webhooks para que clientes externos recebam notificações de eventos do domínio.
- Os eventos podem incluir registro, notificação, retirada e expiração da encomenda.
- A integração deve permitir comunicação com aplicativos condominiais já existentes.

### RF-09 - Consulta de status e histórico
- O sistema deve permitir consultar o status atual da encomenda.
- Deve existir consulta por unidade, morador, data ou código de rastreio.
- O sistema deve manter histórico de eventos e ações realizadas no ciclo de vida da encomenda.

### RF-10 - Confirmação de retirada
- O sistema deve permitir confirmar que o morador retirou a encomenda.
- A confirmação deve registrar data, hora e, quando aplicável, a assinatura ou identidade do responsável.
- A encomenda não deve poder ser notificada novamente após retirada.

### RF-11 - Lembretes e expiração
- O sistema deve gerar lembretes para encomendas pendentes após determinado tempo.
- O sistema deve marcar encomendas como expiradas quando não forem retiradas dentro do prazo estabelecido.
- O sistema deve registrar eventos de expiração para auditoria.

### RF-12 - Relatórios
- O sistema deve permitir a geração de relatórios sobre encomendas recebidas, retiradas e pendentes.
- O relatório deve suportar uso administrativo e de auditoria.
- O sistema deve manter um histórico de dados para suporte à gestão condominial.

### RF-13 - Autenticação de acesso via API Key
- O sistema deve permitir acesso por API Key para clientes integradores.
- O acesso deve ser seguro e controlado por credenciais válidas.
- O sistema deve rejeitar solicitações não autenticadas ou sem permissão.

### RF-14 - Integração com aplicativo do condomínio
- O sistema deve ser interoperável com aplicativos condominiais já existentes.
- O sistema deve oferecer endpoints ou mecanismos de integração simples e documentados.
- O sistema deve funcionar como backend de serviços e não como substituto de todo o sistema do condomínio.

### RF-15 - Armazenamento e rastreabilidade
- O sistema deve registrar a data e a hora de cada evento de negócio.
- O sistema deve manter dados suficientes para auditoria e troubleshooting.
- O sistema deve permitir rastrear cada etapa do processamento da encomenda, desde leitura do código até confirmação de retirada.

### RF-16 - Entrada da foto por WhatsApp (canal A)
- O sistema deve receber, por webhook do provedor de WhatsApp, as fotos enviadas pelo porteiro.
- O sistema deve autorizar apenas números de WhatsApp previamente cadastrados e vinculados a um condomínio, e verificar a origem do webhook.
- O sistema deve responder ao porteiro no mesmo chat com o resumo do registro ou o pedido de confirmação.
- A integração com o provedor deve ficar atrás de um adaptador, de modo que as regras de negócio não dependam dele.

### RF-17 - Cliente web de referência (PWA, canal B1)
- O sistema deve disponibilizar uma página web instalável (PWA) como cliente de demonstração, com captura pela câmera do celular sem compressão.
- A PWA deve orientar o enquadramento da etiqueta e tentar ler QR Code e código de barras no aparelho antes do envio.
- A PWA deve permitir confirmar ou corrigir a leitura em um toque.
- A PWA é um exemplo de integração e não substitui a interface do aplicativo do condomínio.

### RF-18 - Integração mínima de aplicativos existentes (canal B2)
- Um aplicativo existente deve conseguir enviar fotos com uma API Key e uma única chamada HTTP.
- A documentação deve incluir exemplos mínimos (por exemplo, `curl` e Python).

### RF-19 - Redução de esforço do porteiro
- O sistema deve permitir definir um local de armazenamento padrão por condomínio.
- A confirmação de leituras incertas deve poder ser feita por resposta curta (por exemplo, "SIM" ou o número da unidade).
- O sistema deve aceitar um parâmetro opcional de unidade junto da foto.
- O sistema deve aceitar várias fotos em sequência e informar um resumo dos registros.

### RF-20 - Cadastro mínimo
- O sistema deve manter cadastro mínimo de porteiros autorizados, moradores e unidades, para fins de integração.

---

## 3. Requisitos não funcionais

### RNF-01 - Tempo de resposta
- O processamento da encomenda deve ocorrer em tempo adequado para uso operacional em portaria.
- O objetivo é reduzir o tempo de registro para menos de 30 segundos em cenários típicos.
- A leitura do QR Code e barcode deve ocorrer em tempo quase imediato para acelerar o fluxo.

### RNF-02 - Disponibilidade
- O sistema deve ter alta disponibilidade, com metas de SLA compatíveis com ambiente de produção.
- A solução deve ser robusta para picos de demanda em horários de maior fluxo.

### RNF-03 - Segurança
- O sistema deve proteger endpoints e dados sensíveis.
- Comunicação e autenticação devem seguir boas práticas de segurança.
- Dados de imagens e informações de moradores devem ser tratados com cuidado.

### RNF-04 - Usabilidade
- O fluxo deve ser simples para o porteiro, com poucas etapas e pouca exigência de digitação manual.
- A experiência deve priorizar rapidez e simplicidade no uso em smartphone.
- A leitura do código deve reduzir a necessidade de digitação e melhorar a velocidade do recebimento.
- A interface com o usuário final deve ser entregue por WhatsApp, pelo aplicativo do condomínio ou pela PWA de referência, que é apenas um cliente de demonstração, e não por uma interface nativa da API.
- Registrar uma encomenda deve exigir do porteiro apenas o envio da foto e, no máximo, uma confirmação curta.
- O porteiro não deve precisar instalar aplicativo, criar conta ou digitar dados.

### RNF-05 - Escalabilidade
- O sistema deve suportar aumento de volume de encomendas sem perda significativa de desempenho.
- O processamento OCR e a fila de notificações devem se adaptar a picos de uso.
- O módulo de leitura de QR Code e barcode deve ser escalável para grandes volumes.

### RNF-06 - Observabilidade
- O sistema deve permitir o acompanhamento de erros, processamento e falhas de integração.
- Logs e métricas devem apoiar manutenção e operação em produção.
- O sistema deve registrar falhas de leitura de QR Code, barcode e OCR separadamente para análise.

### RNF-07 - Documentação e integração
- O sistema deve disponibilizar documentação técnica clara para desenvolvedores integradores.
- A documentação deve facilitar a adoção por clientes e reduzir tempo de integração.

### RNF-08 - Qualidade da imagem
- O sistema deve medir o impacto da compressão de imagem sobre a leitura, comparando foto comprimida do WhatsApp, foto enviada como documento e captura pela PWA.
- A PWA deve ser servida por HTTPS, requisito dos navegadores para uso da câmera.

---

## 4. Regras de negócio relevantes

- Uma encomenda só pode ser registrada com destinatário validado ou identificável.
- A leitura de QR Code ou barcode deve ter prioridade na identificação do pacote antes do OCR complementar.
- A confiança de OCR abaixo de um limite mínimo exige confirmação manual.
- Quando o QR Code ou barcode for válido, o sistema deve preferir esse dado para validação do destinatário, unidade ou tracking.
- O status da encomenda deve evoluir em sequência lógica.
- Encomendas não retiradas em prazo definido devem gerenciar lembrete ou expiração.
- O morador deve ser notificado prioritariamente por WhatsApp, sem exigir instalação de outro aplicativo.
- Todos os canais de entrada devem usar o mesmo caso de uso de registro, de modo que as regras de negócio não dependam do canal.
- No canal A, apenas números de WhatsApp cadastrados e vinculados a um condomínio podem registrar encomendas.
- Fotos ilegíveis não geram registro; o sistema solicita nova foto.
- O sistema deve funcionar como serviço de backend e não como produto completo de gestão condominial.

---

## 5. Prioridade de requisitos

### Essenciais para o MVP
- Receber foto da etiqueta.
- Ler QR Code e barcode da etiqueta.
- Extrair dados via OCR complementar.
- Validar dados com baixa confiança.
- Registrar encomenda.
- Definir local de armazenamento.
- Notificar morador.
- Confirmar retirada.
- Entrada da foto por API (canal B2) e pela PWA de referência (canal B1).
- Entrada da foto por WhatsApp (canal A), com adaptador simulado nos testes.
- Cadastro mínimo de porteiros, moradores e unidades.
- Mecanismos de redução de esforço: local padrão, confirmação curta, parâmetro de unidade e rejeição de foto ilegível.

### Importantes para evolução
- Webhooks e integrações externas.
- Relatórios e histórico.
- Lembretes e expiração.
- Várias fotos em sequência com resumo.
- Dashboard analítico.
- Suporte a múltiplos condomínios e unidades.

---

## 6. Conclusão

Os requisitos levantados indicam um sistema focado em automação operacional, integração simples e baixa fricção para o porteiro e para o morador. O maior diferencial do produto está na combinação entre leitura de QR Code e barcode, OCR, registro inteligente da encomenda e notificação imediata, reduzindo tempo, erros e retrabalho.

A API deve funcionar como backend de integração. O WhatsApp, o aplicativo do condomínio e a PWA de referência são os canais pelos quais a foto chega, e o WhatsApp também entrega a notificação ao morador.

---

## 7. Rastreabilidade com o Lean Inception

Os requisitos derivam do Lean Inception ([1_lean_inception_v3.md](./1_lean_inception_v3.md)), que reúne a visão do produto, as personas (P-01 a P-04), as jornadas, o MVP, as métricas (M-01 a M-08) e os riscos (R-01 a R-10). Os identificadores das funcionalidades (F-xx) seguem a tabela abaixo.

| Requisito | Funcionalidade (Lean Inception) | Persona | Observação |
|---|---|---|---|
| RF-01 | F-01 | P-02 | Foto da etiqueta |
| RF-02 | F-02 | P-02 | QR Code e código de barras |
| RF-03 | F-03 | P-02 | OCR e confiança |
| RF-04 | F-04, F-23 | P-02 | Confirmação manual e rejeição de foto ilegível |
| RF-05 | F-05 | P-02, P-04 | Registro e ciclo de vida |
| RF-06 | F-06, F-20 | P-02 | Local de armazenamento e local padrão |
| RF-07 | F-07 | P-03 | Notificação por WhatsApp |
| RF-08 | F-08 | P-01 | Webhooks |
| RF-09 | F-09 | P-04 | Consulta e histórico |
| RF-10 | F-10 | P-03 | Confirmação de retirada |
| RF-11 | F-11 | P-03, P-04 | Lembrete e expiração |
| RF-12 | F-12 | P-04 | Relatórios |
| RF-13 | F-13 | P-01 | API Key |
| RF-14 | F-14 | P-01 | Documentação OpenAPI |
| RF-15 | F-05, F-09 | P-04 | Rastreabilidade |
| RF-16 | F-15 | P-02 | Canal A |
| RF-17 | F-16, F-25 | P-02 | Canal B1 |
| RF-18 | F-14 | P-01 | Canal B2 |
| RF-19 | F-20 a F-24 | P-02 | Redução de esforço |
| RF-20 | F-17 | P-01 | Cadastro mínimo |

As métricas de validação definidas no Lean Inception se relacionam aos requisitos não funcionais: M-01 a M-03 (qualidade da leitura), M-04 (RNF-01), M-05 e M-06 (RNF-04), M-07 (RNF-08) e M-08 (cobertura de regras de negócio por testes).

Os diagramas do fluxo de cada canal, da decisão de confiança e do ciclo de vida da encomenda estão no Lean Inception (FIG-03 a FIG-06 e FIG-08).

