# Requisitos do Projeto - RecebeAPI

## 1. Visão geral

Este documento consolida os requisitos da API de recebimento inteligente de encomendas para condomínios, com base na documentação de Lean Inception e no plano de arquitetura DDD.

A API é a camada de integração e processamento do negócio. A interface direta com os usuários finais não é uma interface web nativa do produto; ela ocorre por meio de canais externos, como WhatsApp, aplicativo do condomínio já existente ou outras integrações de software. O papel da API é receber dados de foto, processar OCR, validar códigos, registrar a encomenda, disparar notificações e expor eventos para integrações externas.

O sistema tem como objetivo automatizar o registro de encomendas a partir de fotos de etiquetas, extrair dados por QR Code, barcode e OCR, registrar a entrega em um fluxo de armazenamento e notificação, e integrar esse processo com aplicativos condominiais existentes e com o WhatsApp.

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
- A interface com o usuário final deve ser entregue por WhatsApp, app do condomínio ou outros canais de integração, não por uma interface nativa da API.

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

---

## 4. Regras de negócio relevantes

- Uma encomenda só pode ser registrada com destinatário validado ou identificável.
- A leitura de QR Code ou barcode deve ter prioridade na identificação do pacote antes do OCR complementar.
- A confiança de OCR abaixo de um limite mínimo exige confirmação manual.
- Quando o QR Code ou barcode for válido, o sistema deve preferir esse dado para validação do destinatário, unidade ou tracking.
- O status da encomenda deve evoluir em sequência lógica.
- Encomendas não retiradas em prazo definido devem gerenciar lembrete ou expiração.
- O morador deve ser notificado prioritariamente por WhatsApp, sem exigir instalação de outro aplicativo.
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

### Importantes para evolução
- Webhooks e integrações externas.
- Relatórios e histórico.
- Lembretes e expiração.
- Dashboard analítico.
- Suporte a múltiplos condomínios e unidades.

---

## 6. Conclusão

Os requisitos levantados indicam um sistema focado em automação operacional, integração simples e baixa fricção para o porteiro e para o morador. O maior diferencial do produto está na combinação entre leitura de QR Code e barcode, OCR, registro inteligente da encomenda e notificação imediata, reduzindo tempo, erros e retrabalho.

A API deve funcionar como backend de integração, enquanto o WhatsApp, o aplicativo do condomínio e outros sistemas parceiros entregam a interface com os usuários finais e consumam os serviços do sistema de forma integrada.

---

## 3. Requisitos não funcionais

### RNF-01 - Tempo de resposta
- O processamento da encomenda deve ocorrer em tempo adequado para uso operacional em portaria.
- O objetivo é reduzir o tempo de registro para menos de 30 segundos em cenários típicos.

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

### RNF-05 - Escalabilidade
- O sistema deve suportar aumento de volume de encomendas sem perda significativa de desempenho.
- O processamento OCR e a fila de notificações devem se adaptar a picos de uso.

### RNF-06 - Observabilidade
- O sistema deve permitir o acompanhamento de erros, processamento e falhas de integração.
- Logs e métricas devem apoiar manutenção e operação em produção.

### RNF-07 - Documentação e integração
- O sistema deve disponibilizar documentação técnica clara para desenvolvedores integradores.
- A documentação deve facilitar a adoção por clientes e reduzir tempo de integração.

---

## 4. Regras de negócio relevantes

- Uma encomenda só pode ser registrada com destinatário validado ou identificável.
- A confiança de OCR abaixo de um limite mínimo exige confirmação manual.
- O status da encomenda deve evoluir em sequência lógica.
- Encomendas não retiradas em prazo definido devem gerenciar lembrete ou expiração.
- O morador deve ser notificado prioritariamente por WhatsApp, sem exigir instalação de outro aplicativo.
- O sistema deve funcionar como serviço de backend e não como produto completo de gestão condominial.

---

## 5. Prioridade de requisitos

### Essenciais para o MVP
- Receber foto da etiqueta.
- Extrair dados via OCR.
- Validar dados com baixa confiança.
- Registrar encomenda.
- Definir local de armazenamento.
- Notificar morador.
- Confirmar retirada.

### Importantes para evolução
- Webhooks e integrações externas.
- Relatórios e histórico.
- Lembretes e expiração.
- Dashboard analítico.
- Suporte a múltiplos condomínios e unidades.

---

## 6. Conclusão

Os requisitos levantados indicam um sistema focado em automação operacional, integração simples e baixa fricção para o porteiro e para o morador. O maior diferencial do produto está na combinação entre OCR, registro inteligente da encomenda e notificação imediata, reduzindo tempo, erros e retrabalho.
