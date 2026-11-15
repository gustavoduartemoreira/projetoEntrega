1 Introdução
O presente capítulo apresenta a Contextualização do domínio para o qual este
trabalho contribui, sendo esse a comunidade de mochileiros. Destacam-se os principais
aspectos concernentes às necessidades de um viajante independente ou mesmo de um
conjunto de viajantes que desejam planejar suas viagens com baixo custo. Na sequência,
tem-se a Justificativa para a realização desse trabalho, com o foco no desenvolvimento
de um software que auxilia os mochileiros no planejamento de suas viagens, promovendo
interações entre mochileiros, ou seja, trocas de experiências, divisão de despesas, dentre
outros, procurando obter uma comunidade de viés colaborativo entre os membros. Dentre as funcionalidades, a ideia é oferecer roteiros colaborativos, de preferência (mas, não
apenas), com o auxílio de Inteligência Artificial (IA), fóruns de discussões e sugestões de
itinerários econômicos. Subsequente à justificativa, serão apresentados os Questionamentos (Questões de Pesquisa e Desenvolvimento), os quais foram respondidos ao longo do
trabalho. Posteriormente, tem-se a especificação dos Objetivos , identificando o Objetivo
Geral e os Objetivos Específicos, no intuito de esclarecer um pouco mais sobre os anseios
e o próprio escopo desse trabalho. Por fim, será detalhada a Organização da Monografia
, explicando a estrutura dos Capítulos.
1.1 Contextualização
O turismo é uma das principais atividades econômicas em diversos países do
mundo, exercendo um papel significativo nessas nações. No Brasil, o setor representa
cerca de 7,8% do Produto Interno Bruto (PIB) nacional (GOV.BR, 2023), já em termos
globais, o ramo representa cerca de 10% do PIB mundial, gerando 13% dos empregos do
mundo (CAMARA.LEG.BR, 2023).
Segundo projeções do Conselho Mundial de Viagens e Turismo (WTTC), o turismo
deverá contribuir com US$169 bilhões (R$871,3 bilhões) para a economia do brasileira até
2033. Além disso, a entidade estima que, no mesmo período, o turismo será responsável
pela criação de 9,1 milhões de empregos (GOV.BR, 2023). Esse impacto econômico é
perceptível em camadas diversificadas de bens e serviços, como hospedagem, alimentação,
transporte e entretenimento.
Nesse cenário, é importante ressaltar as diferentes categorias de viajantes. Conforme destacado por Panosso Netto (NETTO, 2023), um visitante pode ser classificado
como excursionista, quando permanece no destino por menos de um dia; ou como turista,
quando fica pelo menos uma pernoite. Já Cohen (1988) define quatro tipos de turistas:
26 Capítulo 1. Introdução
1. O “drifter”, sendo um tipo de turista menos conectado com a indústria do turismo
de massa. Geralmente, esses viajantes buscam uma experiência autêntica e imersiva,
preferindo se hospedar com membros da comunidade local em vez de hotéis, e passar
seu tempo interagindo com os moradores locais. Eles procuram aventura e planejam
seus próprios itinerários;
2. O “explorer”, sendo semelhante ao drifter no que diz respeito a buscar novidades
ao invés do familiar. No entanto, os explorers costumam ter um pouco mais de
interação com o conforto associado à indústria do turismo, podendo viajar de forma
independente e ter uma experiência cultural imersiva. Entretanto, ao final do dia,
preferem dormir em um hotel;
3. O “individual mass tourist”, sendo um tipo de turismo que busca o que é
familiar, preferindo comidas conhecidas; se comunicar em um idioma que já domina
e, acomodações mais confortáveis e familiares, e
4. O “organized Mass Tourist”, que assim como o individual mass tourist, também busca o que é conhecido, mas geralmente faz isso como parte de um grupo
organizado. Esse tipo de turista é regularmente encontrado com guias turísticos e
participando de excursões em grupo. O Organized Mass Tourist costuma ter um
itinerário detalhado seguindo esse planejamento à risca.
Dentre esses perfis, destaca-se o mochileiro, um tipo de turista que prioriza a
independência, a flexibilidade e a economia em suas jornadas. Sua definição aproxima-se
do drifter de Cohen. No entanto, conforme Hempton (2013):
Embora haja um entendimento popular sobre o que é um mochileiro,
não existe uma definição única aceita tanto pela academia quanto pela
indústria do turismo. De forma simplificada, mochileiros podem ser definidos como turistas que viajam com mochilas, vivem com um orçamento reduzido e normalmente viajam por períodos mais longos do que
as férias convencionais. (“Although there is a broad popular understanding of what a backpacker is, there is no single definition accepted by
either academics or the tourism industry. For a working definition, at
the simplest level backpackers may initially be defined as tourists who
travel with backpacks, who live on a budget, and who normally travel for
longer periods than conventional holiday periods”) (HEMPTON, 2013,
p. 2).
Os mochileiros planejam suas viagens de forma autônoma, evitando hospedagens
luxuosas e preferindo acomodações acessíveis, além de buscarem constantemente oportunidades para barganhar serviços e produtos (CARVALHO, 2009). O mochileiro não busca
apenas explorar destinos, mas viver a cultura local de forma imersiva, conectando-se com
as tradições, histórias e pessoas. Eles estão presentes em todos os cantos do mundo, desde
os lugares mais remotos até os centros das grandes cidades, carregando consigo não apenas sua mochila física, mas uma grande bagagem de experiências e aprendizados. Para o
1.2. Justificativa 27
mochileiro, viajar vai além do deslocamento físico, é uma jornada de autoconhecimento,
onde cada estrada revela novas versões de si mesmo. Trocar o conforto pela liberdade,
viver histórias que transcendem as páginas de um livro, e compartilhar essas vivências
com outros viajantes são características intrínsecas desse estilo de vida.
Nesse contexto, surge a necessidade de uma solução tecnológica que atenda às
demandas específicas dos mochileiros, facilitando o planejamento de viagens econômicas,
promovendo a interação entre esses viajantes e estimulando uma comunidade colaborativa.
1.2 Justificativa
Conforme exposto na contextualização, o turismo é um setor extremamente plural
e dinâmico na economia global, representando cerca de 10% do PIB mundial e gerando
milhares de empregos (CAMARA.LEG.BR, 2023). Nesse contexto, o turismo de baixo
custo, comumente adotado por mochileiros, desempenha um papel essencial ao apresentar
experiências de viagem, promover intercâmbio cultural e impulsionar economias globais.
Apesar da escassez de pesquisas detalhadas sobre seus impactos econômicos, seus efeitos sociais, culturais e ambientais são inegáveis, como destaca (HEMPTON, 2013) em
Backpacker Tourism and Economic Development: Perspectives from the Less Developed
World.
Ademais, os mochileiros destacam-se por seus perfis independentes, flexíveis e
econômicos, buscando autonomia no planejamento, interação com outros viajantes e imersão cultural. No entanto, a falta de informações confiáveis sobre roteiros acessíveis representa um desafio. A ausência de uma plataforma centralizada dificulta a organização das
viagens e limita a formação de redes colaborativas entre esses viajantes.
Na atualidade, existem diversos sites e aplicativos que abordam aspectos como reserva de hospedagem, mas nenhum integra funcionalidades direcionadas para mochileiros,
como: roteiros colaborativos e sugestões de roteiros econômicos em um único ambiente.
Este trabalho visou contribuir com esse nicho ao desenvolver uma rede social que não
apenas facilite o planejamento de viagens econômicas, mas também promova uma comunidade colaborativa. Complementarmente, utilizou-se Inteligência Artificial (IA) no
projeto, permitindo a geração de rotas otimizadas com base em preferências individuais e
tendências coletivas, algo ainda pouco explorado no que compreende as viagens de baixo
custo.
A Inteligência Artificial tem sido aplicada em diferentes contextos (ex. Sistemas
de Recomendação (GOUDINHO, 2024) e sistemas de tradução automática (CARRARO,
2023).
Principalmente, nesse último contexto, há uso de Large Language Models (LLMs),
28 Capítulo 1. Introdução
sendo modelos de Inteligência Artificial que usam Aprendizado de Máquina e Aprendizado
Profundo para entender e gerar linguagem humana (MINH; WANG; LI, 2021). Esses
modelos são treinados com base em grandes quantidades de dados disponibilizados via
texto (TOPSAKAL1; AKINCI, 2023). Um maior detalhamento sobre IA será conferido
no Referencial Teórico
1.3 Questionamentos
Considerando o objetivo principal dessa dissertação, buscou-se responder às seguintes questões:
Como proporcionar uma melhor experiência de viagem aos mochileiros?
Como proporcionar uma comunidade de mochileiros colaborativa?
É possível construir um produto de software que integre um planejador de roteiros
de viagens com uma rede social?
1.4 Objetivos
Com o intuito de responder aos questionamentos apresentados anteriormente, este
trabalho buscou cumprir com o Objetivo Geral e os Objetivos Específicos detalhados nos
subtópicos a seguir.
1.4.1 Objetivo Geral
O objetivo deste trabalho é o auxílio de mochileiros no que compreende o planejamento de suas viagens, proporcionando economia, colaboração e interação entre os
viajantes.
1.4.2 Objetivos Específicos
Visando atingir o Objetivo Geral, são detalhados os Objetivos Específicos, organizados em três vieses, conforme segue:
• Objetivos Específicos de viés Teórico:
1. Análise das necessidades e desafios enfrentados por mochileiros no planejamento de viagens de baixo custo, com foco em acessibilidade, colaboração e
otimização de rotas;
2. Investigação das tecnologias existentes voltadas ao turismo de mochileiros,
identificando lacunas e oportunidades de inovação, e
1.5. Organização da Monografia 29
3. Estudo de modelos de Inteligência Artificial (LLMs) aplicáveis à geração de
sugestões de roteiros econômicos.
• Objetivos Específicos de viés Prático:
1. Desenvolvimento de um sistema que integre planejamento de rotas econômicas
com uma rede social colaborativa, e
2. Implementação de funcionalidades-chave, como um sistema de Inteligência Artificial para sugestão de roteiros econômicos e fóruns para promover uma comunidades integrada.
• Objetivos Específicos de viés Documental:
1. Documentação do processo de desenvolvimento do sistema, incluindo tecnologias e metodologias utilizadas.
1.5 Organização da Monografia
O presente trabalho de conclusão de curso está organizado em capítulos, conforme
elucidado a seguir:
• Capítulo 2 - Referencial Teórico: Fundamentação teórica do trabalho, abordando os
principais conceitos e metodologias relevantes para o tema estudado.
• Capítulo 3 - Suporte Tecnológico: Detalha as tecnologias relevantes para o desenvolvimento deste trabalho.
• Capítulo 4 - Metodologia: Expõe o plano metodológico que guiou a elaboração do
trabalho; especificando os aspectos sobre a pesquisa bibliográfica, desenvolvimento
do software e análise dos resultados.
• Capítulo 5 - LiveTravel: Descreve em detalhes o aplicativo LiveTravel desenvolvido
ao longo deste estudo.
• Capítulo 6 - Análise de Resultados: Apresenta os resultados alcançados no estudo,
tanto no processo de desenvolvimento da solução, quanto na validação com o público
alvo, e
• Capítulo 7 - Conclusão: Apresenta as considerações finais do trabalho, consolidando
os objetivos alcançados, bem como propostas para trabalhos futuros.