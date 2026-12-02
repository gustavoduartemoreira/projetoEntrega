# Referencial Teórico(esboço)
1. Visão computacional aplicada a etiquetas de encomendas
    * O que é visão computacional
    * Aquisição de imagens a partir de foto celular
    * Pré-processamento de imagens

2. Detecção e decodificação de QR Code e código de barras
    * O que são códigos de barras e QR Codes e como funcionam;
    * Algoritmos e bibliotecas para detecção e leitura;
    * Problemas na leitura de códigos em etiquetas;

3. Reconhecimento Óptico de Caracteres (OCR)
    * Passos do OCR e o que é;
    * Motores de OCR open source e comerciais;
    * OCR aplicado a etiquetas de encomendas;
    * Pós-processamento e validação dos dados extraídos(Níveis de confiança);
    
4. Arquitetura de APIs REST e integração de sistemas
    * APIs REST;
    * Padrões de arquitetura de software;
    * Segurança de APIs;
    * Integração com sistemas condominiais e whatsapp, msg instantanea e e-mail;

5. Domain-Driven Design (DDD) e Padrões de Arquitetura de Software (Tópico Adicionado / Recomendado)
   * Origem e Princípios do Domain-Driven Design
     * Definição da Linguagem Ubíqua;
   * Elementos Táticos do DDD
     * Entidades (objetos mutáveis com identidade única, ex.: Encomenda, Morador)
     * Value Objects (objetos imutáveis definidos por valor, ex.: Unidade, LocalArmazenamento)
   * Contextos Delimitados (Bounded Contexts)
     * Divisão de responsabilidades: Core Domain (Recebimento de Encomendas), Supporting Contexts (Notificação, Cadastro de Moradores, Condomínio) e Generic Contexts (OCR, Relatórios)

6. Sistemas de gestão condominial e controle de encomendas
   * Contexto e problemas na gestão de encomendas em condomínios
   * Trabalhos relacionados em gestão codominial e controle de encomendas logísticas;
   * Posicionamento da RecebeAPI em relação ao sitemaas existentes, similares e seu diferencial;
     * Resumo dos sistemas existentes e similares;
     * Oportunidades identificadas para a RecebeAPI que não são atendidas pelos sistemas existentes;
     * Diferença do RecebeAPI e sua proposta de contribuição;

