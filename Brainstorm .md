## 1. Título provisório

**Desenvolvimento de um aplicativo de leitura de medidores de água e gás via OCR: análise de viabilidade técnica e financeira entre solução proprietária e integração com plataformas prontas**

## 2. Definição do problema

A leitura manual de medidores em condomínios é lenta, sujeita a erro humano e depende de retrabalho para lançamento, conferência e faturamento. Há soluções de mercado que já fazem leitura por foto, trilha de auditoria e histórico, mas elas podem ser caras, pouco customizáveis ou difíceis de integrar ao ERP e ao processo interno do condomínio.[^2][^3][^1]

O problema do projeto é avaliar se vale mais a pena construir uma solução proprietária, com backend, API de OCR e app mobile, ou adotar uma plataforma já pronta e integrar seus recursos ao fluxo existente do condomínio. A decisão muda conforme o porte do condomínio, a necessidade de customização, o volume mensal de leituras e o prazo para retorno do investimento.[^4][^5]

## 3. Objetivos

### Objetivo geral

Projetar e avaliar uma solução de leitura de medidores por OCR, comparando a viabilidade técnica e financeira de desenvolvimento próprio versus integração com plataformas prontas.

### Objetivos específicos

- Levantar requisitos funcionais e não funcionais do sistema.
- Definir a arquitetura técnica com app mobile, backend e API de OCR.
- Modelar o fluxo de captura de imagem, extração da leitura, histórico fotográfico e envio ao ERP.
- Estimar custo de desenvolvimento, manutenção e operação da solução proprietária.
- Comparar a solução própria com a adoção de AcquaMind ou BRCondomínio em termos de custo, esforço de implantação e funcionalidades.[^3][^2]
- Estimar o tempo de retorno sobre investimento para condomínios pequenos e grandes.
- Identificar riscos de LGPD, segurança e falhas de reconhecimento.


## 4. Requisitos técnicos

### 4.1 App mobile

- Captura de foto do medidor.
- Pré-validação de imagem: foco, iluminação, enquadramento e distância.
- Envio assíncrono da foto para o backend.
- Exibição da leitura extraída e confirmação manual.
- Histórico fotográfico por unidade.
- Modo offline com sincronização posterior, se desejado.


### 4.2 Backend

- API REST para recepção de imagens e retorno de leitura.
- Serviço de autenticação e autorização por perfil.
- Persistência de leituras, imagens e auditoria.
- Módulo de cálculo de consumo, médias e comparação histórica.
- Integração com ERP ou sistema condominial via API ou exportação CSV/JSON.
- Fila de processamento para OCR e reprocessamento de exceções.


### 4.3 API de OCR

- Extração de dígitos em medidores analógicos e/ou digitais.
- Normalização de imagem.
- Regras de validação de leitura.
- Score de confiança para revisão humana.
- Trilhas de auditoria para cada imagem processada.


## 5. Arquitetura sugerida

Uma arquitetura mínima viável pode ter:

- **Mobile app** em Flutter ou React Native.
- **Backend** em Java/Spring Boot, Node.js ou Python/FastAPI.
- **Banco de dados** relacional para leituras, unidades e logs.
- **Armazenamento de imagens** em object storage.
- **Motor OCR** via serviço externo ou modelo próprio.
- **Painel web** para revisão e relatórios.

Para um TCC, essa arquitetura é suficientemente completa sem ficar excessivamente ampla.

## 6. Cronograma por fases

### Fase 1 — MVP

Duração sugerida: 4 a 6 semanas.

- Levantamento de requisitos.
- Protótipo de app mobile.
- API básica de upload de imagem.
- Integração inicial com OCR.
- Retorno da leitura extraída.


### Fase 2 — Testes

Duração sugerida: 3 a 4 semanas.

- Testes com diferentes condições de imagem.
- Medição de acurácia.
- Validação manual de leituras com baixa confiança.
- Testes de integração com ERP/sistema condominial.
- Testes de segurança e privacidade.


### Fase 3 — Implementação

Duração sugerida: 4 a 6 semanas.

- Persistência histórica.
- Histórico fotográfico por unidade.
- Cálculo de consumo e média.
- Geração de relatórios.
- Refinamento de UX para operação real.


## 7. Riscos

### LGPD

O sistema manipula imagens que podem conter dados pessoais, número da unidade, localização e vínculo do morador. É necessário tratar consentimento, base legal, retenção de dados, controle de acesso e política de exclusão. A arquitetura deve prever minimização de dados e rastreabilidade de acesso.

### Falhas na leitura

OCR pode errar por baixa luz, reflexo, ângulo ruim, medidor sujo ou tipos diferentes de mostrador. O projeto deve prever revisão humana por exceção, score de confiança e possibilidade de correção manual.[^1][^2]

### Risco de integração

ERP e administradoras podem ter APIs limitadas ou inexistentes, o que aumenta prazo e custo.

### Risco operacional

Se o app exigir treinamento excessivo, a adoção pode cair em condomínios pequenos ou por usuários idosos.

## 8. Recursos necessários

### Equipe mínima

- 1 desenvolvedor mobile.
- 1 desenvolvedor backend.
- 1 pessoa para UX/UI.
- 1 pessoa para testes/QA.
- 1 responsável por produto/requisitos.


### Recursos técnicos

- Repositório Git.
- Ambiente cloud ou VPS.
- Serviço OCR externo ou modelo treinado.
- Banco de dados.
- Storage para imagens.
- Ferramentas de monitoramento e logging.


### Recursos de negócio

- Acesso a imagens reais de medidores.
- Regras tarifárias do condomínio.
- Definição do fluxo de faturamento.
- Integração com ERP ou exportação padrão.


## 9. Viabilidade técnica: próprio vs pronto

| Critério | Solução proprietária | AcquaMind / BRCondomínio |
| :-- | :-- | :-- |
| Complexidade de implementação | Alta | Baixa a média |
| Tempo para entrar em operação | Maior | Menor |
| Customização de fluxo | Alta | Média |
| Integração com ERP | Depende do projeto | Pode já existir ou exigir adaptação |
| Histórico fotográfico | Precisa ser implementado | Já aparece como recurso em soluções de mercado [^2][^3] |
| OCR e revisão por exceção | Você define | Geralmente já vem pronto [^2] |
| Manutenção contínua | Você assume | Fornecedor assume boa parte |
| Risco técnico | Maior | Menor |

Conclusão técnica: se o objetivo é **construir um produto novo, pesquisar arquitetura e demonstrar domínio de engenharia**, a solução própria é melhor para TCC. Se o objetivo é **reduzir tempo de implantação real**, a solução pronta é mais eficiente.[^2][^3][^1]

## 10. Viabilidade financeira

### Solução proprietária

Faixas públicas de mercado para software com IA/OCR no Brasil indicam algo entre **R\$ 60 mil e R\$ 180 mil** para automação de documentos/OCR, com projetos maiores podendo subir bastante conforme integrações, conformidade e operação contínua. Além disso, há custo recorrente de manutenção, hospedagem, suporte e uso de APIs.[^4]

### Soluções prontas

- O BRCondomínio informa planos a partir de **R\$ 89/mês**, com leitura de consumo por IA e outras funções de gestão, além de cobrança bancária integrada.[^6][^3]
- O AcquaMind se posiciona como SaaS completo para captura, interpretação, validação, cálculo e relatórios, com redução estimada de esforço manual de 60% a 80%.[^2]


### Comparativo prático

- **Proprietário**: investimento inicial alto, mas pode valer a pena se houver escala, necessidade forte de customização e integração específica.
- **Pronto**: investimento inicial baixo, implantação mais rápida, menor risco técnico e manutenção terceirizada.


## 11. ROI por porte do condomínio

### Condomínio pequeno

Em condomínios pequenos, o custo por unidade pesa mais no rateio e a mensalidade pode demorar mais para se justificar. Soluções prontas tendem a ter ROI mais rápido porque o condomínio evita um investimento inicial alto e já entra com operação funcional.[^5]

### Condomínio grande

Em condomínios grandes, o ganho por automação cresce muito: menos tempo manual, menos erro, mais escala e melhor rastreabilidade. Aqui, uma solução proprietária pode fazer sentido se o volume justificar e se houver necessidade de integração profunda com ERP e processos internos.[^5][^2]

### Estimativa de payback

- **Pequeno porte**: ROI mais rápido com SaaS pronto; solução própria tende a demorar mais para se pagar.
- **Grande porte**: solução própria pode se pagar em médio prazo se substituir muito trabalho manual e integrações avulsas.
- Como referência de mercado, projetos de software com IA buscam payback de **6 a 24 meses**, dependendo do custo atual do processo e do volume de automação.[^4]


## 12. Recomendação final

Para um **TCC**, a proposta mais forte é desenvolver um **MVP proprietário** e fazer uma análise comparativa com AcquaMind e BRCondomínio. Isso permite demonstrar engenharia de software de ponta a ponta e, ao mesmo tempo, justificar por que uma solução pronta pode ser melhor para implantação imediata em alguns condomínios.[^3][^1][^2]

Se você quiser, eu posso transformar isso em:

1. **formato ABNT**, com linguagem acadêmica formal;
2. **documento pronto para entregar ao orientador**;
3. **versão com cronograma em tabela e orçamento estimado por perfil de equipe**.
<span style="display:none">[^10][^11][^12][^13][^14][^15][^7][^8][^9]</span>

<div align="center">⁂</div>

[^1]: https://repositorio.ucs.br/xmlui/handle/11338/1554

[^2]: https://hydrix.com.br/

[^3]: https://play.google.com/store/apps/details?id=br.com.brcondominio.brc\&hl=pt_BR

[^4]: https://allogic.com.br/blog/blog-allogic-2/quanto-custa-desenvolver-software-com-ia-no-brasil/

[^5]: https://base.ohub.com.br/condo/gestao-sindico/ferramentas-de-gestao/artigos/custo-e-modelo-de-cobranca-de-apps

[^6]: https://www.brcondominio.com.br/

[^7]: https://www.arsesp.sp.gov.br/Documentosgerais/Projeto 208 COMGÁS Resumo Técnico do Projeto NOVO.pdf

[^8]: https://openlibrary.telkomuniversity.ac.id/pustaka/91592/penerapan-optical-character-recognition-untuk-pembacaan-meter-air-br-optical-character-recognition-application-for-water-meter-reading.html

[^9]: https://www.brcondominio.com.br/planos

[^10]: https://www.home.brcondominio.com.br/post/qual-o-sistema-de-gestao-ideal-para-o-seu-condominio

[^11]: https://www.youtube.com/watch?v=qLnmmc0umnM

[^12]: https://www.academia.edu/104619052/Implementação_de_um_aplicativo_m%C3%B3vel_App_para_leitura_de_medidores_de_%C3%A1gua_e_energia_baseado_em_vis%C3%A3o_computacional

[^13]: https://techsy.io/pt/resources/tools/custom-software-cost-calculator

[^14]: https://brcondos.com.br/administracao-de-condominio/

[^15]: https://cloud.google.com/use-cases/ocr?hl=pt-BR

