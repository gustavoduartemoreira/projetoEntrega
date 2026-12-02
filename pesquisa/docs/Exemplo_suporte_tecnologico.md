3 Suporte Tecnológico
Este capítulo apresenta as ferramentas tecnológicas que foram utilizadas no desenvolvimento da pesquisa, tanto em suas fases de documentação quanto de experimentação
prática. A escolha dessas ferramentas foi fundamental para garantir a replicabilidade e a
organização do trabalho científico.
A seção Ferramentas de Apoio Geral aborda as ferramentas de apoio geral utilizadas ao longo do projeto, como plataformas de escrita científica, versionamento de
documentos e hospedagem de repositórios. Em seguida, a seção Ferramentas de Desenvolvimento detalha os recursos empregados na implementação e testes técnicos da proposta,
incluindo ambiente operacional e linguagem de programação. Por fim, a seção Resumo do
Capítulo apresenta um resumo das ferramentas utilizadas, consolidando as informações
de maneira sistemática para consulta futura.
3.1 Ferramentas de Apoio Geral
Nesta seção são descritas as principais ferramentas utilizadas para o suporte à redação, versionamento e gerenciamento do projeto, não diretamente vinculadas à execução
dos experimentos.
3.1.1 Overleaf
O Overleaf é uma plataforma colaborativa de edição em LATEX, acessível diretamente por navegador, que integra compilação automática, sincronização em nuvem e um
conjunto de recursos voltados à redação científica. A escolha por essa plataforma deve-se à
sua capacidade de eliminar a necessidade de configurações locais complexas, facilitando a
organização do projeto e garantindo consistência tipográfica ao longo de todo o desenvolvimento. Além disso, o Overleaf oferece suporte a pacotes avançados, histórico de versões,
visualização instantânea de erros de compilação e facilidade na integração com serviços
externos, como GitHub e GitLab. Tais características tornam o ambiente adequado para
projetos que requerem escrita estruturada e múltiplas revisões técnicas (Overleaf, 2025).
3.1.2 latexdiff
O latexdiff é uma ferramenta especializada na comparação entre diferentes versões
de arquivos escritos em LATEX. O programa processa dois documentos e gera automaticamente uma versão anotada, destacando inserções, exclusões e alterações estruturais.
Esse mecanismo auxilia revisões acadêmicas ao permitir que mudanças sejam avaliadas
Capítulo 3. Suporte Tecnológico 23
com precisão, especialmente em fases avançadas da redação em que o volume de texto já
é significativo. Neste trabalho, o latexdiff foi essencial para acompanhar a evolução da
monografia, documentando modificações de forma objetiva e reduzindo riscos de perda de
conteúdo durante edições extensas (SCHARRER, 2024).
3.1.3 GitHub
O GitHub atua como plataforma de hospedagem e distribuição de projetos de
código aberto, oferecendo um ecossistema completo que inclui controle de versão, rastreamento de issues, documentação integrada, ferramentas de integração contínua e visualização detalhada do histórico de desenvolvimento. No contexto desta monografia, foi
utilizado como fonte oficial para obtenção da liboqs, biblioteca mantida pelo projeto Open
Quantum Safe (OQS).
Além de hospedar as implementações dos algoritmos Falcon e HQC, o GitHub
disponibiliza documentação técnica, exemplos práticos, páginas de referência e discussões
da comunidade, materiais essenciais para compreender a estrutura interna da biblioteca,
identificar dependências e assegurar a compatibilidade da integração com a libssh.
Além disso, o GitHub também abriga o repositório que concentra a implementação da solução desenvolvida neste trabalho (RODRIGUES, 2025). Esse repositório foi
configurado com dois submodules, um mirror da libssh, de onde os mecanismos de encapsulamento e assinatura pós-quânticos foram integrados e o repositório oficial da liboqs,
assegurando que as versões mais recentes das primitivas criptográficas estejam disponíveis
e alinhadas ao ambiente de desenvolvimento. Essa organização modular permite manter
a rastreabilidade das modificações, facilitar atualizações e preservar a integridade das
dependências externas.
3.2 Ferramentas de Desenvolvimento
Esta seção descreve os principais recursos tecnológicos utilizados no desenvolvimento técnico e nos testes do projeto, incluindo o sistema operacional, o ambiente de
contêineres, a linguagem de programação e ferramentas auxiliares de automação.
3.2.1 Ubuntu
As atividades de desenvolvimento, compilação e testes foram conduzidas no Ubuntu
24.04 LTS, distribuição GNU/Linux amplamente adotada em ambientes profissionais e
acadêmicos. A escolha se justifica por sua estabilidade, suporte prolongado e amplo ecossistema de pacotes, especialmente relevante para bibliotecas de baixo nível e ferramentas
criptográficas. A integração com utilitários como build-essential, cmake, pkg-config e
Capítulo 3. Suporte Tecnológico 24
outros elementos essenciais para a compilação da libssh e da liboqs foi direta e confiável.
O sistema também oferece compatibilidade nativa com ferramentas de contêinerização,
como o Docker, facilitando a criação de ambientes isolados (Canonical Ltd., 2025).
3.2.2 Linguagem C
A linguagem C constitui a base da implementação tanto da libssh quanto da
liboqs (The libssh Project, 2005; Open Quantum Safe Project, 2018). Sua adoção é
justificada pelo elevado desempenho, acesso direto à memória e interoperabilidade com
bibliotecas de sistema, características essenciais para o desenvolvimento de primitivas
criptográficas e mecanismos de autenticação de baixo nível. A compreensão das estruturas internas da libssh, como rotinas de autenticação, buffers, operações de handshake e
módulos de key exchange, exige domínio de C e de seus padrões de gerenciamento de memória. Além disso, a integração das funções pós-quânticas fornecidas pela liboqs requer
cuidado rigoroso com ponteiros, tamanhos de chave e tratamento de erros, características
típicas dessa linguagem (KERNIGHAN; RITCHIE, 1988).
3.2.3 Docker e Docker Compose
O Docker é uma plataforma de contêinerização que permite empacotar aplicações e
suas dependências em containers isolados e leves. Um container é uma unidade autônoma
que inclui código, tempo de execução, ferramentas de sistema e bibliotecas, garantindo
que a aplicação funcione de forma consistente em diferentes ambientes. O Docker foi
empregado para isolar ambientes de execução e reproduzir cenários de teste de maneira
controlada. Um container independente foi utilizado para configurar o servidor SSH.
O Docker Compose, por sua vez, simplificou o gerenciamento de múltiplos serviços
simultâneos, volumes e parâmetros de inicialização. Essa abordagem reduziu significativamente o tempo de configuração, possibilitou experimentação rápida e assegurou que
diferentes versões das bibliotecas pudessem ser testadas de forma determinística (Docker,
Inc., 2025).
3.2.4 Bash
O Bash (“Bourne-Again Shell”) é um interpretador de linha de comando e linguagem de script que funciona como interface para interação com o sistema operacional. Ele
permite automatizar sequências de comandos complexas por meio de scripts, facilitando
repetição de tarefas, processamento de dados e gerenciamento de fluxos de trabalho (ROBBINS; BEEBE, 2016). No contexto deste trabalho, o Bash foi utilizado para automatizar
operações de compilação, manipulação de dependências, execução de testes e configuração
de containers. Scripts de Bash foram essenciais para repetir procedimentos de construção
Capítulo 3. Suporte Tecnológico 25
da libssh com e sem as modificações pós-quânticas, além de validar o funcionamento
das primitivas da liboqs por meio de rotinas de teste. A linguagem também facilitou
a criação de pipelines locais que executavam sequências de comandos críticas, reduzindo
erros humanos e padronizando o processo de experimentação.
3.2.5 YAML
O YAML (“YAML Ain’t Markup Language”) é uma linguagem de marcação leve
e legível projetada para representar dados estruturados de forma simples. Sua sintaxe
utiliza recuação e caracteres mínimos, tornando-a acessível tanto para humanos quanto
para parsers automáticos. O YAML foi empregado principalmente na configuração do
Docker Compose, servindo como linguagem de marcação para definir serviços, redes, volumes e políticas de inicialização. A legibilidade e simplicidade da sintaxe foram relevantes
para manter a documentação do ambiente clara, especialmente em cenários que exigiam
múltiplos containers executando versões específicas da libssh e da liboqs. A definição
declarativa em YAML também facilitou o versionamento dessas configurações via Git, assegurando que as modificações de ambiente fossem rastreáveis e reproduzíveis (BEN-KIKI;
EVANS; DOTNET, 2021).
3.2.6 liboqs
A liboqs desempenhou papel central neste trabalho, fornecendo implementações
de algoritmos criptográficos resistentes a ataques quânticos, incluindo Falcon e HQC,
ambos padronizados ou em processo avançado de padronização pelo NIST. A biblioteca
disponibiliza uma API em C estruturada de forma modular, contemplando algoritmos
de assinatura digital, mecanismos de encapsulamento de chaves e rotinas auxiliares de
suporte.
No contexto desta monografia, a liboqs foi utilizada como fonte oficial para integrar os algoritmos pós-quânticos ao fluxo de autenticação SSH. Seu repositório no GitHub
contém documentação detalhada, exemplos de uso, testes de referência e discussões técnicas, elementos fundamentais para compreender a arquitetura interna e implementar
corretamente as extensões na libssh. Além disso, o repositório que manteve a solução
desenvolvida neste trabalho possui como submódulos tanto o espelho da libssh quanto a
própria liboqs, assegurando que todo o ambiente de desenvolvimento permaneça autossuficiente, versionado e reproduzível (Open Quantum Safe Project, 2018; GitHub, Inc.,
2025).
Capítulo 3. Suporte Tecnológico 26
3.3 Resumo do Capítulo
Neste capítulo foram descritas as principais ferramentas utilizadas no desenvolvimento deste trabalho, organizadas em dois grupos: ferramentas de apoio geral e ferramentas de desenvolvimento. A primeira categoria incluiu plataformas como Overleaf,
GitHub, GitLab e latexdiff, que deram suporte à escrita e ao gerenciamento do projeto.
Já a segunda categoria abordou elementos técnicos essenciais à implementação, como o
sistema operacional Ubuntu, a linguagem C, o Docker e a liboqs, que permitiram realizar
a integração prática dos algoritmos pós-quânticos na libssh.