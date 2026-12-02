2 Fundamentação teórica
Este capítulo forneceu as definições e os conceitos para a compreensão da criptografia pós-quântica, tema central deste trabalho. Inicialmente, foram abordados conceitos
de Segurança Computacional, comentando sobre os seus pilares; em seguida, sistemas distribuídos e fundamentos da criptografia. Posteriormente, foram apresentados o Protocolo
SSH, os princípios da Computação Quântica e, finalmente, a Criptografia Pós-Quântica.
O objetivo é estabelecer uma base teórica sólida para o acompanhamento e entendimento da pesquisa. Ao final, serão apresentadas as Considerações Finais.
2.1 Segurança Computacional
A segurança computacional faz referência ao conjunto de práticas, técnicas e mecanismos usados para proteger sistemas computacionais e as informações que neles circulam,
garantindo a confidencialidade, integridade e disponibilidade dos dados. Em um contexto
cada vez mais interconectado e digital, como o atual, a proteção contra acessos não autorizados, modificações indevidas ou atividades maliciosas é importante para a confiabilidade
das operações computacionais (STALLINGS, 2020).
2.1.1 Os Seis Pilares da Segurança da Informação
A segurança da informação é frequentemente descrita com base em seis pilares
fundamentais, que representam os principais objetivos que os mecanismos de proteção
visam alcançar:
• Autenticação: Consiste na verificação da identidade de usuários ou sistemas que
tentam acessar um recurso. Apenas entidades autenticadas devem ter permissão
para utilizar os serviços de um sistema (ANDERSON, 2020);
• Integridade: Garantia de que os dados não foram alterados de forma não autorizada
durante o armazenamento ou transmissão (STALLINGS, 2020);
• Sigilo (ou Confidencialidade): Representa a proteção das informações contra acessos
não autorizados. A criptografia é o principal mecanismo utilizado para assegurar o
sigilo dos dados (ANDERSON, 2020);
• Irretratabilidade (ou Não-repúdio): Objetiva que uma ação realizada por um usuário
não possa ser negada posteriormente. Este princípio é fundamental em contextos
Capítulo 2. Fundamentação teórica 16
onde a responsabilidade precisa ser atribuída de forma inequívoca (STALLINGS,
2020);
• Disponibilidade: Assegura que os serviços e dados estejam disponíveis para acesso
dos usuários autorizados sempre que necessário, protegendo os sistemas contra falhas
e ataques de negação de serviço (DoS) (ANDERSON, 2020);
• Controle de Acesso: Definição de regras e políticas que restringem quem pode acessar
quais recursos e em que condições (STALLINGS, 2020).
2.1.2 Sistemas Distribuídos
“A distributed system is one in which the failure of a computer you
didn’t even know existed can render your own computer unusable.”1
Sistemas distribuídos são ambientes computacionais compostos por múltiplos dispositivos interligados que compartilham recursos e executam tarefas colaborativamente.
Eles são definidos como um conjunto de computadores independentes que se apresentam
ao usuário como um sistema único e coerente. Cada componente (nó) de um sistema
distribuído se comunica e interage com os outros por meio de uma rede, com a intenção
de realizar um objetivo comum. Esses sistemas enfrentam desafios de segurança, visto
que a comunicação entre os nós ocorre frequentemente em redes públicas ou inseguras
(TANENBAUM; STEEN, 2007).
A proteção dos dados em tráfego entre os nós é fundamental, o que torna necessário
o uso de protocolos de comunicação seguros, como o Secure Shell (SSH) (RESCORLA,
2018). O SSH é amplamente empregado em sistemas distribuídos para assegurar conexões remotas protegidas, garantindo suporte à autenticação, criptografia e integridade
dos dados transmitidos (ANDERSON, 2020).
A comunicação segura em sistemas distribuídos é uma das preocupações da segurança computacional. Para garantir a proteção das informações que são transmitidas entre
diferentes dispositivos ou serviços, são utilizados protocolos criptográficos que asseguram autenticação, sigilo, integridade e, em alguns casos, irretratabilidade das informações
transmitidas. A criptografia, nesse contexto, é fundamental para proteger a confidencialidade e autenticidade das comunicações (STALLINGS, 2020).
2.1.3 Criptografia
A criptografia é a ciência e a prática de proteger informações, transformando os
dados de uma mensagem legível em um texto codificado, de forma que apenas partes
1 LAMPORT, Leslie. Email enviado ao quadro de avisos da Digital Equipment Corporation Systems
Research Center (DEC SRC) em 28 maio 1987. Link nº 75.
Capítulo 2. Fundamentação teórica 17
autorizadas possam ter acesso ao seu conteúdo. Dessa forma, consiste em uma ferramenta utilizada para garantir sigilo, autenticação e integridade nas comunicações e no
armazenamento de dados. No centro da criptografia estão os algoritmos criptográficos,
que consistem em procedimentos bem definidos, muitas vezes configurados por valores
secretos, usados para cifrar e decifrar informações (STALLINGS, 2020).
Esses algoritmos operam sobre unidades chamadas chaves criptográficas, que funcionam como segredos compartilhados ou privados, dependendo do esquema. A segurança
de um sistema criptográfico moderno não está na ocultação do algoritmo, mas na dificuldade de se descobrir ou derivar essas chaves a partir de informações públicas, conforme
estabelecido pelo princípio de Kerckhoffs (STALLINGS, 2020).
Existem dois grandes grupos de algoritmos criptográficos, cada um com características e aplicações distintas. O primeiro é da criptografia simétrica, que utiliza a mesma
chave tanto para a cifração quanto para a decifração dos dados. Entre os exemplos mais
conhecidos estão o AES (Advanced Encryption Standard) e o DES (Data Encryption
Standard). Esse tipo de criptografia é bastante utilizado devido ao seu alto desempenho
e eficiência computacional. Porém, um dos principais desafios relacionados a esse método
de criptografia é o gerenciamento seguro das chaves, especialmente em ambientes distribuídos, onde a troca de chaves precisa ocorrer sem comprometer a confidencialidade
(STALLINGS, 2020).
O segundo grupo é o da criptografia assimétrica, que tem como ponto de partida
um par de chaves: uma pública, usada para cifrar os dados, e uma privada, para decifrálos. Esse modelo é amplamente utilizado em sistemas de assinatura digital, autenticação e
troca segura de chaves. Entre os algoritmos mais conhecidos nesse contexto estão o RSA
e a ECC, que oferecem diferentes níveis de segurança e desempenho conforme o tamanho
das chaves e o contexto de aplicação (STALLINGS, 2020).
Dentro de criptografia ainda existem mecanismos adicionais, como as assinaturas digitais, que são utilizadas para garantir a autenticidade e integridade de mensagens.
Utilizando a criptografia assimétrica, o emissor assina a mensagem com sua chave privada, e o receptor pode verificar a assinatura utilizando a chave pública correspondente
(ANDERSON, 2020).
O encapsulamento de chave (key encapsulation mechanism — KEM) é uma técnica
utilizada para troca segura de chaves simétricas por meio de criptografia assimétrica,
sendo essencial em protocolos como TLS e SSH (RESCORLA, 2018). Tanto os algoritmos
de assinatura, quanto os de KEM são alvos de estudo em propostas de criptografia pósquântica, dada sua vulnerabilidade a ataques com computadores quânticos (STALLINGS,
2020).
Capítulo 2. Fundamentação teórica 18
2.2 Protocolo SSH
O Secure Shell (SSH) é um protocolo de rede utilizado para realizar conexões remotas seguras, muito empregado em sistemas distribuídos para administração de servidores
e transmissão de dados entre máquinas (STALLINGS, 2020).
Ele provê confidencialidade, integridade e autenticação ao estabelecer sessões seguras via canais criptografados, sendo uma alternativa robusta a protocolos mais antigos
e inseguros como Telnet e FTP (TANENBAUM; STEEN, 2007).
Em sua operação, o SSH utiliza criptografia assimétrica para troca de chaves,
criptografia simétrica para comunicação contínua e funções de hash para garantir a integridade (ANDERSON, 2020). Portanto, qualquer avanço que comprometa a criptografia
subjacente ao SSH pode colocar todo o protocolo em risco.
Com a crescente possibilidade de ataques quânticos, torna-se necessário reavaliar
os algoritmos empregados no SSH, especialmente nos componentes de assinatura digital
e encapsulamento de chave (BERNHARDT, 2019).
2.3 Computação Quântica
A computação clássica, baseada em bits que assumem os valores 0 ou 1, é limitada por arquiteturas determinísticas. A computação quântica, por outro lado, tem como
unidades básicas os qubits (quantum bits), que exploram os princípios da superposição
e entrelaçamento, oferecendo uma capacidade de processamento paralela, massivamente
superior (BERNHARDT, 2019).
Ao contrário dos bits clássicos, que podem estar em um estado definido (0 ou 1),
um qubit pode existir em uma superposição de estados, ou seja, estar simultaneamente em
0 e 1 com probabilidades diferentes. Essa propriedade fundamental permite que computadores quânticos processem múltiplas possibilidades em paralelo (BERNHARDT, 2019;
MAMATHA; DIMRI; SINHA, 2024). Além disso, o entrelaçamento (entanglement) permite que qubits sejam correlacionados de forma que o estado de um afete o estado de
outro, mesmo quando separados, amplificando ainda mais o poder computacional (BERNHARDT, 2019; MAMATHA; DIMRI; SINHA, 2024).
Operacionalmente, as transformações em qubits são realizadas por meio de gates quânticos (portas lógicas quânticas), que são operadores matemáticos representados
por matrizes unitárias. Diferentemente dos gates lógicos clássicos (AND, OR, NOT),
que operam sobre valores discretos, os gates quânticos modificam o estado de superposição dos qubits de forma contínua (BERNHARDT, 2019; MAMATHA; DIMRI; SINHA,
2024). Exemplos comuns incluem o Hadamard gate, que cria superposição, e o CNOT
(Controlled-NOT), que implementa entrelaçamento entre dois qubits.
Capítulo 2. Fundamentação teórica 19
Esse novo poder de processamento representa uma ameaça significativa à criptografia clássica. Algoritmos quânticos como o de Shor podem fatorar grandes números
inteiros de forma exponencialmente mais rápida que os métodos clássicos, comprometendo
algoritmos como RSA e ECC (BERNHARDT, 2019).
Dessa forma, a evolução da computação quântica impõe um cenário de risco para
a segurança das comunicações digitais, especialmente em protocolos que dependem da
dificuldade de certos problemas matemáticos, como o SSH.
2.4 Criptografia Pós-Quântica
A criptografia clássica, como RSA, DSA e ECC, baseia-se em problemas matemáticos que podem ser resolvidos em tempo operacional viável por computadores quânticos
(BERNHARDT, 2019). Em resposta a isso, surge a criptografia pós-quântica, cujo objetivo é desenvolver algoritmos seguros mesmo na presença de computadores quânticos
(NIST, 2023).
O período pós-quântico refere-se à era em que computadores quânticos suficientemente poderosos se tornarão realidade, podendo quebrar os padrões criptográficos atuais. Embora não haja consenso sobre quando isso ocorrerá, as evidências de progresso
contínuo em computação quântica sugerem a necessidade de uma preparação imediata
(BERNHARDT, 2019).
Nesse contexto, o NIST iniciou um processo de padronização de algoritmos resistentes a ataques quânticos (NIST, 2023), visando estabelecer alternativas seguras aos
mecanismos clássicos de assinatura digital e troca de chaves.
2.5 Algoritmos Pós-Quânticos: Falcon e HQC
Os algoritmos Falcon e HQC, integram a lista de finalistas do processo de padronização conduzido pelo NIST (National Institute of Standards and Technology, 2024).
Ambos representam abordagens distintas e complementares à criptografia pós-quântica,
o Falcon, voltado à assinatura digital, baseia-se em estruturas de reticulados. Já o HQC,
voltado ao encapsulamento de chaves, apoia-se em códigos de correção de erros. A seguir,
discutem-se seus fundamentos, estruturas internas e implicações práticas para a segurança
da informação em um cenário pós-quântico.
Com o avanço da computação quântica e a possível obsolescência dos algoritmos
clássicos, tornou-se essencial o desenvolvimento de alternativas seguras. O processo de
padronização conduzido pelo NIST identificou famílias de algoritmos com potencial para
substituir mecanismos de assinatura e encapsulamento de chaves vulneráveis a ataques
quânticos. Entre os finalistas da quarta rodada estão o Falcon e o HQC, que foram ex-
Capítulo 2. Fundamentação teórica 20
plorados neste trabalho por suas características complementares: enquanto o Falcon atua
como mecanismo de assinatura digital, o HQC implementa encapsulamento de chaves.
2.5.1 Falcon: Assinatura Baseada em Reticulados
O Falcon (Fast Fourier Lattice-based Compact Signatures over NTRU) é um algoritmo de assinatura digital baseado na estrutura de reticulados euclidianos, utilizando
como base o problema do Short Integer Solution (SIS) sobre o NTRU, que é considerado
resistente a ataques quânticos conhecidos (NIST, 2020).
Sua principal inovação é a utilização da Fast Fourier Transform (FFT) sobre
reticulados, o que permite reduzir significativamente o tamanho das assinaturas e chaves
públicas, mantendo segurança criptográfica elevada (NIST, 2020). Entre as vantagens do
Falcon, destacam-se:
• Rápida velocidade operacional (MAMATHA; DIMRI; SINHA, 2024).
• Chaves públicas pequenas (NIST, 2020).
• Eficiência razoável em verificação e geração de assinaturas (NIST, 2020).
Apesar dessas vantagens, o Falcon impõe desafios na implementação devido à
necessidade de aritmética numérica precisa e uso de algoritmos como o Gaussian sampler, que são suscetíveis a efeitos colaterais se não implementados cuidadosamente (MAMATHA; DIMRI; SINHA, 2024). Sua resistência a ataques quânticos é teórica, baseada
na dureza dos problemas de reticulados, para os quais não se conhece algoritmo quântico
eficiente (NIST, 2020; NIST, 2023).
2.5.2 HQC: Encapsulamento Baseado em Códigos
O HQC (Hamming Quasi-Cyclic) é um esquema de encapsulamento de chave baseado em “códigos de correção de erros”, mais especificamente códigos quase-cíclicos do
tipo Hamming e McEliece-like. Seu funcionamento é baseado na dificuldade de decodificação de palavras aleatórias em códigos lineares, mesmo com auxílio de computadores
quânticos (NIST, 2022).
Entre os principais atributos do HQC, destacam-se:
• Estrutura simples e relativamente fácil de implementar (NIST, 2022).
• Rápida velocidade operacional (MAMATHA; DIMRI; SINHA, 2024).
Capítulo 2. Fundamentação teórica 21
O principal trade-off do HQC está no tamanho de suas chaves e mensagens encapsuladas. Por exemplo, a versão HQC-256 requer chaves públicas com mais de 1.2 MB, o
que pode impactar sua adoção em dispositivos com recursos limitados ou protocolos com
baixa tolerância a overhead de comunicação (NIST, 2022).
Apesar disso, seu bom desempenho em segurança e implementações robustas justificam sua inclusão entre os algoritmos recomendados pelo NIST (NIST, 2023; NIST,
2022).
2.5.3 Complementaridade entre Falcon e HQC
A escolha do Falcon e do HQC como ferramentas deste trabalho não é arbitrária,
mas sim motivada por sua complementaridade prática: enquanto um fornece um mecanismo leve de assinatura digital com alta eficiência (NIST, 2020), o outro apresenta um
método robusto para troca de chaves seguras (NIST, 2022), ambos com forte fundamentação matemática e avaliação favorável no processo de padronização do NIST (National
Institute of Standards and Technology, 2024). A integração desses dois algoritmos em
protocolos como o SSH pode representar um passo importante para a preparação da
infraestrutura digital frente ao cenário pós-quântico.
2.6 Considerações Finais
Neste capítulo, foram estabelecidas as bases teóricas necessárias para o entendimento da criptografia pós-quântica e sua relevância no contexto atual de segurança
computacional.
Foram abordados os fundamentos da segurança da informação, os desafios dos
sistemas distribuídos, o funcionamento do protocolo SSH e a ameaça representada pela
computação quântica à criptografia tradicional. Além de uma breve contextualização sobre
os dois algoritmos pós-quânticos, Falcon e HQC.
22
