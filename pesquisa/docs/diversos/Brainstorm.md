## 1. Título provisório

**Desenvolvimento de um aplicativo de leitura de medidores de água e gás via OCR: análise de viabilidade técnica e financeira entre solução proprietária e integração com plataformas prontas**

## 2. Definição do problema

A leitura manual de medidores em condomínios é lenta, sujeita a erro humano e depende de retrabalho para lançamento, conferência e faturamento. Há soluções de mercado que já fazem leitura por foto, trilha de auditoria e histórico, mas elas podem ser caras, pouco customizáveis ou difíceis de integrar ao ERP e ao processo interno do condomínio.

O problema do projeto é avaliar se vale mais a pena construir uma solução proprietária, com backend, API de OCR e app mobile, ou adotar uma plataforma já pronta e integrar seus recursos ao fluxo existente do condomínio. A decisão muda conforme o porte do condomínio, a necessidade de customização, o volume mensal de leituras e o prazo para retorno do investimento.

## 3. Objetivos

### Objetivo geral

Projetar e avaliar uma solução de leitura de medidores por OCR, comparando a viabilidade técnica e financeira de desenvolvimento próprio versus integração com plataformas prontas.


Ajudar a resolver um problema que ocorre no meu condomínio, onde a autoleitura de gás é feita por meio de um aplicativo que exige um cadastro que pode ser complexo, apresenta falhas frequentes e gera muitas dificuldades relatadas pelos moradores, especialmente os mais idosos. Também identifiquei que o processo de recebimento de encomendas é eficiente que gera reclamações dos moradores e funcionários do condóminio.

 A proposta inicial para o trabalho é desenvolver um serviço de autoleitura de consumos (água, luz, gás) e identificação de encomendas em condomínios, exposto via API que pode ser integrado com WhatsApp, com aplicativos condominiais já existentes. A ideia é que o morador possa enviar a informação (foto do medidor) e o serviço realize o processamento, extraindo os dados relevantes, armazenando-os em banco de dados e retornando ao sistema do condomínio e ao usuário as leituras e notificações necessárias. Assim como os funcionários do condóminio tirem uma foto da etiqueta da encomenda e o sistema processe os dados.

