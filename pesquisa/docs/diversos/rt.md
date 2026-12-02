Fundamentação teórica
A crescente digitalização da gestão condominial tem transformado processos antes baseados em registros manuais em fluxos automatizados, especialmente no controle de encomendas. Soluções comerciais já permitem que porteiros registrem pacotes por meio de fotos de etiquetas, utilizem inteligência artificial para identificar o morador e disparem notificações instantâneas via aplicativos e WhatsApp, reduzindo o uso de cadernos de papel e o risco de extravio. Nesse contexto, a RecebeAPI se insere como um serviço especializado de API que automatiza o registro de encomendas na portaria, utilizando processamento de imagens via OCR, regras de negócio específicas e integração com aplicações condominiais.

A fundamentação teórica deste projeto combina conceitos de gestão de encomendas em condomínios, Domain-Driven Design (DDD), arquitetura de APIs REST e API-as-a-product, processamento de imagens por OCR e notificações automatizadas via mensageria, articulando-os de modo a dar suporte à modelagem e implementação da RecebeAPI.

Gestão de encomendas em condomínios
O aumento do volume de entregas em condomínios residenciais, impulsionado pelo comércio eletrônico, tornou o controle de encomendas um ponto crítico na operação de portarias. Modelos tradicionais, baseados em registros manuais em cadernos ou planilhas e comunicação verbal com os moradores, tendem a gerar filas, maior esforço do pessoal da portaria, dificuldade de rastreio e conflitos em caso de extravio ou dúvidas sobre retirada.

Diversos sistemas condominiais modernos passaram a oferecer módulos específicos de gestão de encomendas, permitindo que o porteiro registre a chegada de um pacote, associe a unidade destinatária, anexe fotos e colete assinatura digital no momento da retirada. Em soluções mais avançadas, o processo é automatizado com o uso de inteligência artificial: basta tirar uma foto da etiqueta da encomenda e o sistema identifica automaticamente nome do destinatário, número da unidade e demais dados relevantes, disparando uma notificação instantânea ao morador.

Essa evolução tecnológica mostra que o domínio de recebimento de encomendas em condomínios possui características próprias — alto fluxo de pacotes, demanda por rastreabilidade, necessidade de transparência para o morador e integração com outros módulos de gestão condominial — que justificam o uso de abordagens específicas de modelagem de software. A RecebeAPI se posiciona como um componente de automação inserido nesse cenário, focado em expor essas capacidades via APIs reutilizáveis em diferentes sistemas.

Engenharia de software orientada a domínio (DDD)
O projeto RecebeAPI é fundamentado nos princípios de Domain-Driven Design (DDD), abordagem proposta por Eric Evans para tratar a complexidade de software a partir de uma modelagem centrada no domínio. O DDD enfatiza o uso de uma linguagem ubíqua compartilhada entre equipe técnica e especialistas de negócio, a definição de modelos ricos com entidades, objetos de valor e agregados, e a delimitação de contextos (bounded contexts) que isolam partes do domínio com regras próprias.

Obras clássicas e contemporâneas em DDD destacam que domínios complexos se beneficiam da divisão em contextos delimitados, cada um com seu modelo e suas fronteiras bem definidas. Vaughn Vernon, por exemplo, discute como implementar DDD em arquiteturas modernas, conectando padrões estratégicos (bounded contexts, context maps) e táticos (aggregates, repositories, domain events) em serviços distribuídos. Livros recentes focados em APIs, como RESTful API Design Patterns and Best Practices e Crafting Great APIs with Domain-Driven Design, mostram como alinhar o desenho de recursos de API com os domínios de negócio, evitando que APIs se tornem apenas interfaces CRUD genéricas.

No caso da RecebeAPI, o domínio condominial é decomposto em contextos como:

Recebimento de encomendas: ciclo de vida da encomenda, do registro à retirada.

Processamento de imagens: extração de texto de etiquetas por OCR.

Notificações: envio de avisos ao morador por WhatsApp ou canais integrados.

Cadastro de moradores e unidades: identificação dos destinatários.

Condomínio: estrutura de blocos, unidades e locais de armazenamento.

Relatórios: histórico e indicadores operacionais.

Essa separação segue a lógica de bounded contexts, permitindo que regras de negócio e modelos sejam coerentes dentro de cada contexto, com comunicação entre eles via APIs e eventos de domínio como EncomendaRegistrada, EncomendaNotificada e EncomendaRetirada. Essa visão teórica orienta diretamente a modelagem interna da RecebeAPI.

Arquitetura de APIs REST e API-as-a-product
Além de DDD, a RecebeAPI se fundamenta em boas práticas de arquitetura de APIs REST e na visão de API como produto (API-as-a-product), que vêm sendo destacadas em livros e materiais técnicos recentes. Nesse enfoque, APIs deixam de ser apenas detalhes de integração e passam a ser tratadas como produtos com público-alvo definido, ciclo de vida próprio, valor de negócio e experiência de consumo que devem ser cuidadosamente projetados.

Referências em design de APIs descrevem padrões para:

Organização de recursos com URLs claras e hierárquicas.

Uso consistente de métodos HTTP (GET, POST, PUT, DELETE) e códigos de resposta adequados.

Modelagem de contratos e esquemas de dados com OpenAPI e JSON Schema.

Estratégias de versionamento e gerenciamento de mudanças sem quebrar consumidores.

Esses materiais enfatizam também a combinação de APIs síncronas (REST) com mecanismos assíncronos (webhooks, filas de mensagens) para construir fluxos robustos e reativos. A RecebeAPI adota essa abordagem ao expor recursos como /encomendas, /moradores e /unidades, bem como webhooks para eventos como encomenda_registrada e encomenda_retirada, permitindo que sistemas condominiais recebam atualizações em tempo real.

Ao tratar a RecebeAPI como um produto especializado, a fundamentação teórica em API-as-a-product reforça decisões como: foco em um problema bem definido (gestão de encomendas), documentação clara, gestão de chave de API para autenticação e planejamento de evolução futura sem ruptura de integrações existentes.

Processamento de imagens e OCR
O núcleo tecnológico da RecebeAPI está no processamento de imagens via OCR (Reconhecimento Óptico de Caracteres), técnica que permite extrair texto de imagens de documentos, etiquetas, recibos e formulários. Documentações de serviços de nuvem, como Azure AI Vision e plataformas de “Document Understanding”, descrevem como o OCR detecta regiões de texto em uma imagem, desenha caixas delimitadoras e reconhece caracteres impressos ou manuscritos, retornando o conteúdo em formato estruturado.

Esses serviços costumam fornecer não apenas o texto, mas também uma pontuação de confiança associada à leitura de cada palavra ou bloco, indicando quão seguro o modelo está daquele resultado. Pontuações altas sugerem que o texto foi corretamente reconhecido, enquanto valores baixos indicam que pode haver erros, recomendando validação humana. APIs comerciais de OCR orientadas a documentos de negócio, como notas fiscais e recibos, exploram esse mecanismo para permitir que sistemas automatizem grande parte do trabalho, deixando casos de baixa confiança para conferência manual.

No contexto da RecebeAPI, essa fundamentação teórica embasa a regra de negócio que exige confirmação manual quando a confiança da leitura é inferior a 40%. Ao estabelecer um limiar de confiança, o sistema evita o envio de notificações com informações potencialmente incorretas, reduzindo o risco de erro de destinatário e extravio de encomendas. Assim, a combinação entre OCR e regras de negócio baseadas em confiança torna a automação mais segura e alinhada às exigências de rastreabilidade do domínio condominial.

Notificações automatizadas e mensageria
Outro pilar da fundamentação teórica da RecebeAPI é o uso de notificações automatizadas e mensageria, especialmente por canais como WhatsApp e sistemas condominiais integrados. Soluções existentes demonstram que a capacidade de informar o morador imediatamente sobre a chegada de uma encomenda, com foto da etiqueta, código de rastreio e localização do pacote, melhora a experiência dos residentes e diminui o trabalho da portaria.

Literatura de design de APIs e arquitetura orientada a eventos destaca que fluxos de negócio modernos se beneficiam da integração entre APIs síncronas de gestão (para cadastrar encomendas, moradores e unidades) e canais assíncronos para notificação e propagação de eventos. Webhooks, filas de mensagens e integrações com APIs de comunicação são apontados como mecanismos essenciais para construir sistemas reativos, que respondem a eventos como “encomenda registrada” ou “encomenda retirada” enviando mensagens e atualizando interfaces externas.

Com base nessa fundamentação, a RecebeAPI incorpora um contexto de notificações, responsável por orquestrar o envio de mensagens de chegada, lembretes de retirada e confirmação de entrega, garantindo que toda mudança de status seja acompanhada por um rastro comunicacional claro. Isso reforça o objetivo de manter histórico e rastreabilidade do ciclo de vida da encomenda.

Síntese teórica aplicada ao projeto
A fundamentação teórica apresentada mostra que o projeto RecebeAPI se apoia em um conjunto coerente de conceitos:

O domínio de gestão de encomendas em condomínios já é atendido por soluções que usam IA, OCR e notificações para substituir o caderno manual e organizar o fluxo de entregas.

O Domain-Driven Design oferece uma abordagem adequada para lidar com as diferentes responsabilidades envolvidas (recebimento, processamento de imagem, notificações, cadastro, condomínio, relatórios), por meio de bounded contexts e eventos de domínio.

A literatura de APIs REST e API-as-a-product orienta o desenho de uma API especializada, com recursos e contratos claros, pensada como produto integrável a diversos sistemas condominiais existentes.

As descrições técnicas de OCR em serviços de nuvem e APIs de documentos fornecem os fundamentos necessários para extrair texto de etiquetas de encomendas, com uso de pontuação de confiança para reger o fluxo de confirmação manual.

Conceitos de mensageria e arquitetura orientada a eventos explicam como combinações de APIs síncronas e notificações assíncronas podem oferecer uma experiência em tempo real aos moradores e ao pessoal da portaria.