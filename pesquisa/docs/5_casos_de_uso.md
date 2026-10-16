# Casos de Uso do Projeto - RecebeAPI

## 1. Visão geral

Este documento descreve os principais casos de uso da API RecebeAPI, organizada a partir do fluxo de recebimento, validação por QR Code, barcode e OCR, notificação ao morador e gestão da retirada da encomenda.

A API atua como camada de integração do sistema. A interface com o usuário final é realizada por canais externos, como WhatsApp, aplicativo do condomínio e outros sistemas integrados. Os atores principais são:
- Porteiro
- Morador
- Desenvolvedor de aplicativo condominial
- Síndico
- Sistema externo / API cliente
- Plataforma de comunicação (WhatsApp / app do condomínio)

---

## 2. Atores

### Porteiro
- Realiza o registro da encomenda na portaria através de um canal externo, como app do condomínio ou outro sistema integrado.
- Envia a foto da etiqueta.
- Confirma dados quando o QR Code, barcode ou OCR não têm alta confiabilidade.

### Morador
- Recebe a notificação da encomenda por WhatsApp ou por outro canal externo.
- Consulta a localização da encomenda.
- Confirma ou informa retirada.

### Desenvolvedor de aplicativo condominial
- Integra o sistema via API.
- Consulta eventos e resultados de processamento.
- Implementa o fluxo no aplicativo do condomínio.

### Síndico
- Acompanha relatórios e indicadores de encomendas.
- Audita histórico de entregas.
- Avalia eficiência do processo.

### Sistema externo / API cliente
- Consome endpoints do RecebeAPI.
- Recebe webhooks e eventos de integração.

### Plataforma de comunicação (WhatsApp / app do condomínio)
- Intermedia a comunicação com o usuário final.
- Envia notificações de chegada, localização e retirada da encomenda.
- Permite que a API funcione como backend de um ecossistema de integrações.

---

## 3. Casos de uso principais

### UC-01 - Registrar encomenda por foto e identificar código da etiqueta
**Ator principal:** Porteiro  
**Descrição:** O porteiro envia uma foto da etiqueta da encomenda para o sistema. Antes do OCR, o sistema lê o QR Code ou barcode presente na etiqueta para identificar os dados da entrega.  
**Fluxo principal:**
1. O porteiro acessa o fluxo de registro.
2. Seleciona ou tira uma foto da etiqueta.
3. O sistema recebe a imagem.
4. O sistema identifica e lê o QR Code ou barcode presente.
5. O sistema extrai o identificador principal e compara com os dados cadastrados ou obtidos pela etiqueta.
6. O sistema executa o OCR complementar para validar informações textuais.
7. O sistema apresenta os dados para confirmação.
8. O sistema registra a encomenda.

**Fluxo alternativo:**
- Se o QR Code ou barcode não for legível, o sistema tenta a leitura do texto por OCR e solicita confirmação manual.
- Se a leitura tiver baixa confiabilidade, o sistema solicita confirmação manual.
- Se a imagem estiver ilegível, o sistema rejeita o registro e solicita nova tentativa.

---

### UC-02 - Ler QR Code e barcode da etiqueta
**Ator principal:** Porteiro  
**Descrição:** O sistema realiza a leitura dos códigos presentes na etiqueta para reduzir erros de digitação e acelerar o registro da encomenda.  
**Fluxo principal:**
1. O sistema analisa a imagem da etiqueta.
2. Detecta o QR Code ou o código de barras.
3. Extrai o conteúdo do código.
4. Valida o formato e a consistência do identificador.
5. Armazena o resultado da leitura para uso no processamento da encomenda.

**Resultado esperado:**
- O sistema consegue identificar o código principal da encomenda antes de processar o OCR complementar.

---

### UC-03 - Validar leitura do QR Code, barcode e OCR
**Ator principal:** Porteiro  
**Descrição:** O porteiro valida os dados extraídos da imagem quando a confiança não é suficiente ou quando há divergência entre o código e o texto.  
**Fluxo principal:**
1. O sistema apresenta os dados lidos pelo QR Code, pelo barcode e pelo OCR.
2. O porteiro verifica nome do destinatário, unidade, tracking e demais informações.
3. O porteiro corrige ou confirma os dados.
4. O sistema salva a versão final.

**Resultado esperado:**
- A encomenda segue para registro com dados confirmados e consistentes.

---

### UC-04 - Definir local de armazenamento
**Ator principal:** Porteiro  
**Descrição:** O sistema permite registrar em qual área a encomenda foi armazenada.  
**Fluxo principal:**
1. O porteiro informa o local da encomenda.
2. O sistema valida o espaço disponível ou o identificador do local.
3. O sistema salva o local associado à encomenda.

**Resultado esperado:**
- O morador recebe uma notificação informando onde a encomenda foi guardada.

---

### UC-05 - Notificar morador sobre a encomenda
**Ator principal:** Morador / Plataforma de comunicação  
**Descrição:** A API envia aviso da chegada da encomenda para o morador por meio de WhatsApp, app do condomínio ou outro canal integrado.  
**Fluxo principal:**
1. A encomenda é registrada.
2. O sistema identifica o canal preferido do morador.
3. A API dispara a notificação por WhatsApp ou envia o evento para o sistema do condomínio.
4. A plataforma externa entrega a mensagem ao morador.
5. O morador recebe as informações da entrega.

**Fluxo alternativo:**
- Se não houver canal disponível, o sistema registra a falha e permite retratar a notificação.

---

### UC-06 - Consultar status da encomenda
**Ator principal:** Morador / Desenvolvedor de aplicativo / Síndico / Sistema externo  
**Descrição:** Usuários consultam o estado atual da encomenda por meio do canal que integra com a API.  
**Fluxo principal:**
1. O usuário informa o código, a unidade ou o identificador da encomenda pelo app do condomínio, WhatsApp ou sistema externo.
2. O canal repassa a solicitação para a API.
3. O sistema busca o registro.
4. O sistema retorna status, local, data e histórico de eventos.

**Resultado esperado:**
- O usuário consegue saber se a encomenda já foi recebida, notificada, retirada ou expirada.

---

### UC-07 - Confirmar retirada da encomenda
**Ator principal:** Morador / Porteiro  
**Descrição:** A retirada da encomenda é registrada após a entrega ao destinatário.  
**Fluxo principal:**
1. O morador ou porteiro informa que a encomenda foi retirada.
2. O sistema valida o status atual.
3. O sistema registra a data e a hora da retirada.
4. O sistema atualiza o status para retirada.

**Resultado esperado:**
- A encomenda deixa de figurar como pendente e não pode ser notificada novamente.

---

### UC-08 - Gerar lembrete de encomenda pendente
**Ator principal:** Sistema  
**Descrição:** O sistema identifica encomendas que não foram retiradas em prazo.  
**Fluxo principal:**
1. O sistema verifica as encomendas pendentes.
2. Compara a data de registro com o tempo limite.
3. Emite lembrete ou marca a encomenda como expirada.
4. Registra o evento no histórico.

**Resultado esperado:**
- O processo de gestão da entrega fica rastreado e auditável.

---

### UC-09 - Integrar via API e Webhook
**Ator principal:** Desenvolvedor de aplicativo condominial  
**Descrição:** O cliente integra seu sistema ao RecebeAPI usando API key e eventos via webhook.  
**Fluxo principal:**
1. O desenvolvedor cria credenciais de acesso.
2. O sistema disponibiliza documentação e endpoints.
3. O cliente consome os endpoints de registro e consulta.
4. O cliente recebe eventos por webhook.

**Resultado esperado:**
- O software do condomínio interage com o serviço sem necessidade de desenvolver OCR e infraestrutura própria.

---

### UC-10 - Gerar relatório de encomendas
**Ator principal:** Síndico  
**Descrição:** O síndico consulta indicadores do fluxo de encomendas.  
**Fluxo principal:**
1. O síndico acessa os relatórios.
2. Seleciona período, condomínio ou unidade.
3. O sistema gera relatório com entregas, retiradas, atrasos e pendências.
4. O sistema apresenta os indicadores.

**Resultado esperado:**
- O gestor consegue acompanhar o volume e a eficiência do processo.

---

### UC-11 - Consultar histórico de eventos
**Ator principal:** Síndico / Sistema externo  
**Descrição:** O usuário consulta o histórico dos eventos da encomenda.  
**Fluxo principal:**
1. O usuário acessa a encomenda ou o conjunto de registros.
2. O sistema apresenta as etapas do processamento e da logística.
3. O sistema mostra data, status e ações realizadas.

**Resultado esperado:**
- Há rastreabilidade completa para auditoria e suporte.

---

## 4. Diagrama de casos de uso resumido

```text
Porteiro          Morador         Desenvolvedor        Síndico
   |                 |                 |                 |
   |-- Leitura do QR/Barcode -->|
   |                 |                 |                 |
   |-- Registrar encomenda --->|
   |                 |                 |                 |
   |-- Validar QR/Barcode/OCR -->|
   |                 |                 |                 |
   |-- Definir local ---------->|
   |                 |                 |                 |
   |                 |-- Recebe notificação -->|
   |                 |                 |                 |
   |                 |-- Consulta status ---->|
   |                 |                 |                 |
   |-- Confirmar retirada ---->|
   |                 |                 |                 |
   |                 |                 |-- Integra API --->|
   |                 |                 |                 |
   |                 |                 |                 |-- Gera relatório -->
```

---

## 5. Casos de uso de alta relevância para o MVP

1. Ler QR Code e barcode na etiqueta.
2. Registrar encomenda por foto com validação de código.
3. Validar leitura do QR Code, barcode e OCR.
4. Definir local de armazenamento.
5. Notificar morador.
6. Confirmar retirada.
7. Consultar status da encomenda.

---

## 6. Conclusão

Os casos de uso evidenciam um fluxo principal centrado na automação do recebimento e na comunicação com o morador por canais externos. A API deve atuar como backend de integração, enquanto o WhatsApp, o app do condomínio e outros sistemas parceiros fornecem a interface com os usuários finais. A leitura de QR Code e barcode antes do OCR reduz erros, acelera o cadastro e aumenta a confiabilidade do processo, mantendo a solução integrada ao ecossistema digital do condomínio.
