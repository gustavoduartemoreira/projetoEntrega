# Revisão do documento do TCC

**Data da revisão:** 23 de novembro de 2026

**Escopo:** arquivos em `latex/editaveis`, sua inclusão em `latex/tcc.tex`,
bibliografia, artefatos de pesquisa relacionados e quadro de projeto.

**Objetivo:** identificar lacunas, inconsistências e melhorias antes da entrega,
sem modificar o texto do TCC.

Esta revisão examina o estado atual dos arquivos, incluindo alterações ainda não
confirmadas no Git. Os itens abaixo são recomendações, não correções já aplicadas.
O trabalho apresenta resultados de planejamento, não resultados experimentais;
essa distinção é um ponto positivo que deve ser preservado.

## Prioridade imediata

### 1. Completar título, resumo, abstract e dados da entrega

- **Evidência:** [`01_informacoes.tex:6`](../../latex/editaveis/01_informacoes.tex#L6)
  contém título e palavras-chave de exemplo; também há nomes de membros da
  banca e CDU genéricos. [`06_resumo.tex:1`](../../latex/editaveis/06_resumo.tex#L1)
  não contém resumo do trabalho, apenas instruções comentadas e palavras-chave
  do modelo. [`07_abstract.tex:3`](../../latex/editaveis/07_abstract.tex#L3)
  contém texto e palavras-chave de exemplo.
- **Impacto:** elementos visíveis do documento não identificam nem sintetizam a
  pesquisa. A ficha catalográfica usa os dados informados nesse arquivo.
- **Recomendação:** definir o título e as palavras-chave com o orientador;
  redigir resumo em português com problema, objetivo, método, resultados
  preliminares e conclusão compatíveis com o estágio do projeto; elaborar o
  abstract correspondente. Verificar os dados da ficha, banca e aprovação com as
  orientações institucionais antes de preenchê-los.

### 2. Escrever a conclusão efetiva

- **Evidência:** [`16_conclusao.tex:1`](../../latex/editaveis/16_conclusao.tex#L1)
  abre o capítulo, mas o restante está comentado e contém instruções do modelo.
- **Impacto:** o texto compilado não sintetiza as contribuições nem explicita
  limites, respostas parciais às questões e próximos passos.
- **Recomendação:** redigir conclusão apropriada à etapa atual: o que foi
  definido, o que permanece como hipótese, limitações do planejamento e o que
  será implementado e avaliado no TCC2. Não apresentar metas ou funcionalidades
  previstas como resultados alcançados.

### 3. Conciliar o escopo do MVP entre proposta e resultados

- **Evidência:** [`13_propostadetrabalho.tex:41`](../../latex/editaveis/13_propostadetrabalho.tex#L41)
  inclui relatórios básicos no escopo, enquanto
  [`15_resultados.tex:392`](../../latex/editaveis/15_resultados.tex#L392)
  e [`4_requisitos.md:127`](4_requisitos.md#L127) os situam após o MVP.
  O quadro da proposta também apresenta RF-11, RF-12 e várias fotos em RF-19
  sem indicar a prioridade pós-MVP.
- **Impacto:** não está claro para o leitor o que precisa ser entregue no TCC2.
- **Recomendação:** separar explicitamente escopo do produto, escopo do MVP e
  evolução posterior; marcar a prioridade dos requisitos no quadro e manter o
  mesmo recorte na introdução, nos resultados, no cronograma e na conclusão.
  Se houver mudança de decisão, atualizá-la também na documentação de pesquisa.

### 4. Alinhar requisitos não funcionais e critérios de aceite

- **Evidência:** [`13_propostadetrabalho.tex:143`](../../latex/editaveis/13_propostadetrabalho.tex#L143)
  exige alta disponibilidade e robustez em pico, e a linha 146 menciona
  escalabilidade e fila de notificações. Em contraste,
  [`4_requisitos.md:158`](4_requisitos.md#L158) e
  [`4_requisitos.md:186`](4_requisitos.md#L186) restringem o MVP a execução e
  avaliação em ambiente controlado, sem SLA ou filas de produção. RNF-08 no
  capítulo também junta compressão e HTTPS, enquanto a documentação separa
  qualidade da leitura e segurança.
- **Impacto:** os critérios de conclusão e a expectativa de infraestrutura
  mudam conforme a seção consultada.
- **Recomendação:** usar definições consistentes para os mesmos IDs, distinguir
  exigências do MVP de metas futuras e acrescentar critérios verificáveis,
  inclusive condições e limites da meta de 30 segundos. Evitar afirmar que
  características de produção foram demonstradas pelo protótipo.

### 5. Detalhar o método de avaliação e a ligação com as questões de pesquisa

- **Evidência:** as questões estão em
  [`10_introducao.tex:25`](../../latex/editaveis/10_introducao.tex#L25);
  [`14_metodologia.tex:58`](../../latex/editaveis/14_metodologia.tex#L58)
  prevê testes e medidas de forma genérica;
  [`15_resultados.tex:378`](../../latex/editaveis/15_resultados.tex#L378)
  descreve parte da futura avaliação. As métricas M-01 a M-08 aparecem no
  [Lean Inception](1_lean_inception_v3.md#L449), mas não são todas definidas
  no texto da monografia.
- **Impacto:** outra pessoa ainda não conseguiria reproduzir o ensaio ou saber
  quais evidências responderiam a cada questão.
- **Recomendação:** incluir uma matriz questão → procedimento → métrica →
  evidência. Definir origem e quantidade planejada de etiquetas, critérios de
  seleção, anonimização, gabarito, condições de captura e compressão; fórmulas
  e denominadores das taxas; tratamento de campos ausentes, falhas e pendências;
  e condições de repetição. Documentar versões, ambiente e limitações. Para
  QP2, propor uma verificação concreta de isolamento/substituição de adaptadores.
  Para QP4, definir uma referência de comparação do esforço e um indicador de
  comunicação; registrar que uma simulação não comprova entrega ao morador.
  Quando alguma decisão ainda estiver pendente, apresentá-la como pendente.

### 6. Corrigir o sentido da notificação no diagrama de sequência

- **Evidência:** em
  [`15_resultados.tex:93`](../../latex/editaveis/15_resultados.tex#L93),
  o canal solicita notificação diretamente ao morador e recebe dele o
  “Resultado da notificação”. Já
  [`4_requisitos.md:80`](4_requisitos.md#L80) atribui a tentativa e seu
  resultado a um adaptador/provedor.
- **Impacto:** a figura pode sugerir que o morador confirma tecnicamente a
  entrega ou que o envio equivale ao recebimento. Isso contradiz a cautela
  expressa no texto sobre falhas do provedor.
- **Recomendação:** representar o provedor ou adaptador como participante:
  API solicita envio, provedor retorna o resultado disponível e, quando
  aplicável, encaminha a mensagem ao morador. Distinguir tentativa, aceitação,
  entrega e leitura conforme o contrato efetivamente escolhido; não prometer
  confirmações que o provedor não disponibilize. Atualizar a versão Mermaid
  correspondente.

### 7. Corrigir referência ao quadro de acompanhamento

- **Evidência:** a metodologia aponta para o
  [projeto 2](https://github.com/users/gustavoduartemoreira/projects/2/views/1)
  em [`14_metodologia.tex:6`](../../latex/editaveis/14_metodologia.tex#L6) e
  linha 64. Na consulta desta revisão, o projeto 2 não tinha itens; o
  [projeto 3](https://github.com/users/gustavoduartemoreira/projects/3/views/1)
  continha as demandas usadas no cronograma. O projeto 3 apresenta os estados
  `Backlog`, `Ready`, `In progress`, `In review` e `Done`, diferentes dos nomes
  descritos nas linhas 15–19 da metodologia.
- **Impacto:** o leitor pode acessar um quadro vazio ou não conseguir relacionar
  os estados descritos ao acompanhamento real. O projeto 3 é privado, portanto
  seu conteúdo pode não estar acessível à banca.
- **Recomendação:** confirmar qual quadro é oficial, corrigir os links e os
  estados ou explicar sua equivalência. Disponibilizar uma versão consultável
  do planejamento e, se necessário, exportar um registro datado no repositório
  ou apêndice sem expor informações indevidas.

### 8. Confirmar a data do TCC2 e tornar o cronograma exequível

- **Evidência:** o gráfico e a tabela de
  [`15_resultados.tex:299`](../../latex/editaveis/15_resultados.tex#L299)
  posicionam a entrega em maio de 2027, explicitamente como previsão. A tabela
  também concentra testes integrados, avaliação, documentação e entrega nesse
  mês; a fundamentação da duração ou disponibilidade semanal não é apresentada.
- **Impacto:** o marco pode divergir do calendário institucional e não deixa
  tempo explícito para revisão pelo orientador, ajustes ou eventuais atrasos.
- **Recomendação:** confirmar datas oficiais e tempo disponível; incluir marcos
  de redação, revisão, correções, demonstração e submissão, além de margem para
  riscos e dependências. Harmonizar gráfico e tabela e indicar que as datas são
  estimativas, não status de conclusão.

## Melhorias de conteúdo e coerência

### 9. Harmonizar a arquitetura e as dependências do domínio

- **Evidência:** a figura de
  [`11_fundamentacaoteorica.tex:118`](../../latex/editaveis/11_fundamentacaoteorica.tex#L118)
  é apresentada como proposta do RecebeAPI e mostra domínio dependendo de
  infraestrutura na linha 130. O texto da linha 139 diferencia esse desenho da
  proposta com domínio independente; o capítulo de suporte também prevê
  isolamento de infraestrutura.
- **Impacto:** apesar da ressalva, duas figuras propostas para o mesmo sistema
  podem induzir interpretações opostas sobre a direção das dependências de código.
- **Recomendação:** identificar claramente a primeira figura como exemplo
  conceitual clássico, se esse for seu propósito, ou redesenhar a proposta com
  contratos e inversão de dependência. Diferenciar interação em tempo de execução
  de dependência de código, sem atribuir automaticamente uma única arquitetura
  obrigatória ao DDD.

### 10. Evidenciar a modelagem de domínio anunciada

- **Evidência:** a metodologia prevê contextos, entidades, objetos de valor e
  eventos em [`14_metodologia.tex:56`](../../latex/editaveis/14_metodologia.tex#L56);
  a fundamentação discute o domínio, mas os blocos táticos e estratégicos em
  [`11_fundamentacaoteorica.tex:209`](../../latex/editaveis/11_fundamentacaoteorica.tex#L209)
  estão comentados. Os diagramas de domínio estão na pasta de pesquisa, não
  necessariamente no documento compilado.
- **Impacto:** a aplicação concreta de DDD e sua relação com QP2 ficam pouco
  demonstradas.
- **Recomendação:** apresentar um modelo proporcional ao estágio do trabalho:
  conceitos principais, limites e relações, invariantes de registro/retirada,
  responsabilidades dos componentes e justificativa das escolhas. Referenciar
  os artefatos de apoio e distinguir proposta de implementação concluída.

### 11. Explicitar o fundamento e a unidade do limiar de confiança

- **Evidência:** [`15_resultados.tex:25`](../../latex/editaveis/15_resultados.tex#L25)
  fixa confiança inferior a 40%; a fundamentação informa confiança por palavra
  em [`11_fundamentacaoteorica.tex:80`](../../latex/editaveis/11_fundamentacaoteorica.tex#L80).
  Os requisitos explicam que a escala não é probabilidade calibrada, mas não
  justificam experimentalmente o limiar.
- **Impacto:** permanece indefinido como passar da confiança por palavra para
  campos ou para o registro e por que 40 foi escolhido.
- **Recomendação:** identificar o valor como regra inicial de projeto, não
  acurácia garantida; definir agregação, campos relevantes e tratamento de
  confiança ausente. Planejar comparação de limiares com gabarito e riscos de
  identificação incorreta.

### 12. Definir o que o código da etiqueta realmente permite identificar

- **Evidência:** [`11_fundamentacaoteorica.tex:55`](../../latex/editaveis/11_fundamentacaoteorica.tex#L55)
  reconhece que um código pode não conter destinatário ou unidade, mas
  [`13_propostadetrabalho.tex:112`](../../latex/editaveis/13_propostadetrabalho.tex#L112)
  resume a leitura sem especificar fontes, formatos ou consulta de cadastro.
  O exemplo dos Correios menciona Data Matrix na linha 11, enquanto os requisitos
  nomeiam QR Code e códigos de barras sem esclarecer se essa simbologia entra
  no MVP.
- **Impacto:** leitores podem presumir que todo identificador codificado é
  suficiente para localizar o destinatário.
- **Recomendação:** definir quais simbologias e conteúdos serão aceitos, como
  serão interpretados e ligados ao cadastro e o que ocorre quando o código
  contém somente rastreamento, está ausente ou é inválido. Explicitar se Data
  Matrix será suportado ou se é apenas exemplo contextual.

### 13. Uniformizar canais, escopo de notificação e armazenamento de imagens

- **Evidência:** a introdução menciona notificação “por WhatsApp ou pelo
  aplicativo do condomínio” em
  [`10_introducao.tex:39`](../../latex/editaveis/10_introducao.tex#L39);
  a proposta restringe a notificação ao WhatsApp em
  [`13_propostadetrabalho.tex:38`](../../latex/editaveis/13_propostadetrabalho.tex#L38).
  A figura de sequência coloca armazenamento de imagem e registro juntos em
  [`15_resultados.tex:89`](../../latex/editaveis/15_resultados.tex#L89),
  enquanto [`uml-atividade-registro.md`](uml-atividade-registro.md) guarda a
  referência antes da leitura e a política de armazenamento permanece aberta.
- **Impacto:** não é claro se webhook equivale a uma notificação ao morador,
  quando a foto é mantida ou o que acontece com imagens inválidas e pendentes.
- **Recomendação:** definir WhatsApp como canal direto e explicar, se aplicável,
  que eventos por webhook permitem ao aplicativo implementar sua própria
  notificação. Diferenciar arquivo, referência e registro definitivo; alinhar
  os diagramas após definir retenção e tratamento das falhas.

### 14. Esclarecer credenciais, privacidade e limites do ambiente local

- **Evidência:** [`11_fundamentacaoteorica.tex:100`](../../latex/editaveis/11_fundamentacaoteorica.tex#L100)
  menciona tokens e API Keys em frase incompleta; a política de credenciais
  da PWA e retenção de imagens ainda está em aberto em
  [`15_resultados.tex:39`](../../latex/editaveis/15_resultados.tex#L39).
  O projeto usa imagens de etiquetas e dados pessoais.
- **Impacto:** não se sabe como a credencial do navegador será provisionada,
  limitada e revogada, nem como serão protegidos os dados de avaliação.
- **Recomendação:** registrar decisões sobre credenciais por canal, escopo por
  condomínio, autorização, acesso ao armazenamento, retenção e exclusão,
  anonimização e dados de teste. Tratar LGPD como requisito a analisar, sem
  presumir conformidade apenas pelo uso de HTTPS. Validar as decisões adequadas
  ao contexto institucional e à demonstração.

### 15. Completar a revisão de trabalhos relacionados

- **Evidência:** a seção ativa de
  [`11_fundamentacaoteorica.tex:285`](../../latex/editaveis/11_fundamentacaoteorica.tex#L285)
  compara duas soluções comerciais com base em informações dos fornecedores;
  a subseção de estudos acadêmicos está comentada na linha 296. Um artigo
  relacionado é citado na fundamentação, mas não há comparação metodológica
  detalhada na seção de trabalhos relacionados.
- **Impacto:** a lacuna e a contribuição acadêmica ficam apoiadas principalmente
  em descrições comerciais, sem comparação sistemática com pesquisas relevantes.
- **Recomendação:** buscar e ler trabalhos acadêmicos pertinentes; para cada
  um, comparar problema, dados, método, avaliação, resultados e limitações com
  a proposta. Documentar os critérios de seleção. Distinguir afirmações de
  fornecedores de evidência independente e não atribuir resultados a textos não
  consultados integralmente.

### 16. Dar suporte verificável aos resultados de planejamento

- **Evidência:** [`15_resultados.tex:30`](../../latex/editaveis/15_resultados.tex#L30)
  declara 28 requisitos, 14 itens do plano, 52 tarefas e 100% de cobertura.
  O [roadmap](roadmap-recebeapi.md) contém tarefas e uma matriz, mas o texto da
  monografia não informa como os valores foram calculados nem oferece uma
  ligação direta à matriz e ao quadro consultado.
- **Impacto:** a afirmação não é facilmente auditável e pode ser confundida
  com cobertura de implementação ou testes.
- **Recomendação:** citar a versão/data da fonte, definir “item do plano”,
  numerador e denominador da cobertura e disponibilizar a matriz. Explicar
  que ela mede rastreabilidade documental, não correção, implementação ou
  completude dos requisitos. A rastreabilidade antiga em
  [`17_apendices.tex`](../../latex/editaveis/17_apendices.tex) não está incluída
  no documento e deve ser conferida antes de ser reutilizada.

### 17. Ajustar os objetivos e evitar promessas absolutas

- **Evidência:** QP2 pede separar “todas” as regras e substituir ferramentas
  “sem interferir” no núcleo em
  [`10_introducao.tex:26`](../../latex/editaveis/10_introducao.tex#L26).
  O objetivo específico da linha 48 também menciona investigar ferramentas de
  inteligência artificial sem explicitar qual investigação ou avaliação está
  prevista no plano.
- **Impacto:** a redação cria metas difíceis de demonstrar por um único
  protótipo e pode expandir o escopo além do Tesseract e dos componentes previstos.
- **Recomendação:** formular QP2 em termos de isolamento e substituição dos
  componentes efetivamente avaliados; definir o papel da inteligência artificial
  na pesquisa técnica ou justificar sua exclusão do objetivo. Delimitar
  critérios de resposta às quatro questões.

### 18. Revisar a descrição das tecnologias e versões

- **Evidência:** [`12_suporteTecnologico.tex:38`](../../latex/editaveis/12_suporteTecnologico.tex#L38)
  fala em entidades e objetos de valor imutáveis como se já estivessem
  implementados; na linha 66 sugere substituição do OCR sem impacto nas regras
  como garantia. O quadro da linha 105 chama ferramentas de utilizadas e a
  célula de versão do FastAPI repete “FastAPI” em vez de um número. O suporte
  de testes automatizados está comentado nas linhas 72–74.
- **Impacto:** escolhas planejadas parecem resultados já verificados; versões
  e dependências não estão associadas a um ambiente reproduzível.
- **Recomendação:** usar tempo verbal de proposta, distinguir entidades
  mutáveis de objetos de valor quando pertinente, registrar versões realmente
  escolhidas ou “a definir” e incluir as ferramentas de teste efetivamente
  planejadas. Afirmar substituibilidade como objetivo a verificar, não garantia.

### 19. Diferenciar validação das personas e uso de IA

- **Evidência:** [`14_metodologia.tex:34`](../../latex/editaveis/14_metodologia.tex#L34)
  informa auxílio de IA para personas, jornadas e funcionalidades; o
  [Lean Inception](1_lean_inception_v3.md#L113) declara que personas são
  hipóteses não validadas em entrevistas.
- **Impacto:** a descrição do processo não permite distinguir artefatos
  gerados, revisados e validados com usuários ou especialistas.
- **Recomendação:** descrever o papel das ferramentas, como as sugestões
  foram revisadas e quais limitações permanecem; identificar personas e jornadas
  como hipóteses enquanto não houver validação. Caso sejam feitas entrevistas
  ou testes com pessoas, planejar consentimento e avaliação das exigências
  institucionais aplicáveis.

### 20. Conferir a integridade e a apresentação das referências

- **Evidência:** as fontes estão em
  [`bibliografia.bib`](../../latex/bibliografia.bib), e o texto usa imagens de
  etiquetas em [`11_fundamentacaoteorica.tex:22`](../../latex/editaveis/11_fundamentacaoteorica.tex#L22)
  e linha 34. O quadro de ferramentas mistura referências na bibliografia,
  links e notas de rodapé em
  [`12_suporteTecnologico.tex:105`](../../latex/editaveis/12_suporteTecnologico.tex#L105).
- **Impacto:** metadados, acesso às fontes, credibilidade das páginas comerciais,
  atribuição e legibilidade das referências precisam de conferência antes da
  entrega. A revisão não verificou integralmente cada obra ou licença de imagem.
- **Recomendação:** conferir diretamente obras citadas, dados bibliográficos,
  edições, datas de acesso e correspondência entre afirmação e fonte; verificar
  direitos e atribuição das imagens e normas institucionais aplicáveis. Padronizar
  o tratamento das fontes no quadro e no texto. Não afirmar que uma obra foi
  examinada integralmente sem tê-la consultado.

## Apresentação e revisão textual

### 21. Revisar figuras, tabelas e compilação

- **Evidência:** o registro de compilação existente
  [`tcc.log`](../../latex/tcc.log) aponta caixas horizontais excedidas na
  introdução, no quadro de ferramentas e em rótulos de figuras; também pede
  nova execução para estabilizar referências e paginação. A figura de produção
  em [`15_resultados.tex:219`](../../latex/editaveis/15_resultados.tex#L219)
  coloca componentes próximos e usa setas em ambas as direções.
- **Impacto:** há risco de conteúdo avançar sobre margens ou de rótulos ficarem
  pequenos e sobrepostos. Avisos de paginação podem afetar referências e a ficha.
- **Recomendação:** recompilar no ambiente LaTeX previsto até estabilizar as
  referências e inspecionar o PDF completo, especialmente os quadros longos, os
  diagramas e as páginas com avisos. Ajustar tamanhos, posicionamento e quebras
  conforme necessário; confirmar se a tabela de requisitos cabe na página.
  Os avisos citados são do registro existente, não de uma compilação nova feita
  nesta revisão.

### 22. Revisar redação e consistência terminológica

- **Evidência:** exemplos incluem “o o domínio” e “as considerações as sobre as
  etapadas” em [`10_introducao.tex:26`](../../latex/editaveis/10_introducao.tex#L26)
  e linha 68; “Quando o uma encomenda” em
  [`11_fundamentacaoteorica.tex:9`](../../latex/editaveis/11_fundamentacaoteorica.tex#L9);
  uma pergunta de pesquisa gramaticalmente incompleta em
  [`13_propostadetrabalho.tex:12`](../../latex/editaveis/13_propostadetrabalho.tex#L12);
  e a frase sobre tokens e API Keys citada no item 14.
- **Impacto:** erros e frases longas dificultam a leitura e obscurecem a
  pergunta central do trabalho.
- **Recomendação:** fazer revisão integral de concordância, pontuação e
  repetições; uniformizar termos como porteiro/pessoa porteira, API Key,
  QR Code, registro e notificação. Evitar afirmações categóricas sem fonte,
  como a transferência universal de responsabilidade pela encomenda: delimitar
  o contexto e fundamentar a afirmação ou reformulá-la.

### 23. Conferir listas, elementos opcionais e identificação do estágio

- **Evidência:** [`08_abreviaturas.tex`](../../latex/editaveis/08_abreviaturas.tex)
  não reúne todas as siglas presentes no texto, como MVP, LGPD e PSP. A folha
  de aprovação é incluída por [`tcc.tex:20`](../../latex/tcc.tex#L20) e o
  modelo em [`07_folhaDeAprovacao.tex:17`](../../latex/fixos/07_folhaDeAprovacao.tex#L17)
  afirma “Trabalho aprovado”, embora os dados da banca sejam genéricos. A data
  de aprovação em `01_informacoes.tex` deve ser confirmada.
- **Impacto:** listas podem ficar incompletas e o documento pode declarar uma
  situação de aprovação ainda não confirmada.
- **Recomendação:** revisar as siglas efetivamente usadas e consultar as regras
  da instituição sobre os elementos exigidos em cada etapa. Preencher dados reais
  somente após confirmação; não inventar aprovação, banca ou data.

## Arquivos fora da compilação

[`tcc.tex`](../../latex/tcc.tex) não inclui atualmente errata, dedicatória,
agradecimentos, epígrafe, lista de símbolos, apêndices ou anexos. Esses
arquivos foram examinados, mas seu conteúdo de exemplo não é apontado como
defeito do PDF enquanto permanecer excluído. Antes de ativar qualquer um,
revisar seu conteúdo e sua necessidade segundo as orientações institucionais.
Em particular, o apêndice de rastreabilidade deve ser atualizado e conferido
antes de voltar a ser incluído.

## Plano de verificação ponto a ponto

Marcar um item como concluído somente quando a alteração estiver no documento
ou houver uma decisão registrada e verificável. Confirmações ainda pendentes
devem continuar identificadas como pendentes; não substituir falta de evidência
por uma suposição.

### Etapa 1 — Decisões e escopo

- [ ] **1. Elementos de identificação:** confirmar título, palavras-chave,
  resumo, abstract, ficha, banca e dados institucionais; conferir se resumo e
  abstract descrevem o mesmo estágio e resultados.
- [x] **3. Escopo do MVP:** conferir uma única definição de escopo em proposta,
  requisitos, resultados, cronograma e conclusão; identificar requisitos
  posteriores ao MVP.
- [ ] **8. Cronograma:** confrontar marcos com o calendário oficial do TCC2 e
  verificar se há tempo explícito para revisão, correções e contingência.
- [ ] **7. Quadro de acompanhamento:** abrir o link citado sem depender de
  acesso privado, conferir nomes dos estados e garantir que a descrição e o
  registro do planejamento correspondam ao quadro oficial.

### Etapa 2 — Coerência dos requisitos e da solução

- [ ] **4. Requisitos não funcionais:** comparar IDs e definições entre
  monografia e requisitos; verificar critérios mensuráveis, condições de
  avaliação e limites da meta de 30 segundos, separando MVP de produção.
- [x] **6. Notificação no diagrama:** conferir participantes e setas na figura e
  na fonte Mermaid; distinguir solicitação, aceitação, entrega e leitura sem
  atribuir ao morador a confirmação técnica do provedor.
- [x] **9. Arquitetura:** identificar se cada figura é conceitual ou proposta;
  conferir direção das dependências de código e separar isso das interações em
  tempo de execução.
- [ ] **11. Limiar de confiança:** explicitar unidade, agregação e tratamento de
  valor ausente; identificar o limiar como decisão inicial e descrever como
  será avaliado, sem tratá-lo como acurácia comprovada.
- [ ] **12. Código da etiqueta:** enumerar simbologias/conteúdos aceitos e
  verificar o fluxo para código ausente, inválido ou sem identificador do
  destinatário.
- [x] **13. Canais e imagens:** conferir que introdução, proposta, requisitos e
  diagramas distinguem canal direto, webhook, arquivo, referência e registro;
  verificar que retenção e falhas estejam definidas ou marcadas como pendentes.
- [ ] **14. Credenciais e privacidade:** localizar decisões sobre autorização,
  escopo, provisionamento/revogação, acesso, retenção/exclusão e anonimização;
  conferir que limitações e pendências estejam explícitas.

### Etapa 3 — Método, fundamentação e evidências

- [ ] **5. Avaliação:** preencher uma matriz questão de pesquisa → procedimento
  → métrica → evidência; verificar se dados, seleção, gabarito, condições,
  fórmulas, falhas, repetição, ambiente e limitações permitem reproduzir o
  ensaio. Conferir também os procedimentos propostos para QP2 e QP4.
- [x] **10. Modelo de domínio:** verificar se conceitos, relações, invariantes e
  responsabilidades anunciados na metodologia aparecem no texto ou em artefato
  referenciado, identificados como proposta ou implementação conforme o caso.
- [ ] **15. Trabalhos relacionados:** conferir critérios de seleção e uma
  comparação acadêmica baseada em fontes efetivamente consultadas; distinguir
  evidência independente de material de fornecedores.
- [x] **16. Resultados de planejamento:** reproduzir os números declarados a
  partir de fonte datada; conferir definições, denominadores e matriz de
  rastreabilidade, deixando claro que cobertura documental não é cobertura de
  implementação ou testes.
- [x] **17. Objetivos e questões:** procurar termos absolutos e verificar se
  cada objetivo e questão tem critério de resposta compatível com o escopo;
  esclarecer o papel da IA ou justificar sua retirada.
- [x] **18. Tecnologias:** conferir nomes, versões e status de uso; ajustar
  afirmações de implementação e substituibilidade para não apresentar planos
  como resultados verificados.
- [x] **19. Personas e IA:** verificar se o texto distingue conteúdo sugerido
  por ferramentas, revisão humana e validação com pessoas; manter hipóteses
  identificadas como não validadas quando aplicável.
- [ ] **20. Referências e imagens:** conferir cada citação e seus metadados
  contra a fonte consultada; verificar atribuição, licença e padrão institucional
  das imagens e das referências em quadros.

### Etapa 4 — Fechamento e apresentação

- [x] **2. Conclusão:** conferir se sintetiza somente o que foi realizado,
  explicita limitações e pendências e separa próximos passos de resultados.
- [ ] **22. Redação:** fazer leitura integral para corrigir gramática,
  pontuação, repetições e inconsistências terminológicas; conferir os exemplos
  apontados no item.
- [ ] **23. Elementos pré-textuais:** verificar siglas usadas, elementos
  exigidos para esta etapa e dados de aprovação; não manter banca, data ou
  aprovação sem confirmação.
- [ ] **21. Compilação e PDF:** recompilar até estabilizar referências e
  paginação; conferir visualmente o PDF completo, com atenção a margens,
  tabelas, diagramas, rótulos e quebras de página.

Ao final, revisar novamente os itens dependentes de decisões do orientador ou
da instituição e atualizar este plano com o estado e a evidência correspondente.

**Estado após aplicação parcial do plano:** 24 de novembro de 2026. Permanecem
pendentes a confirmação dos dados institucionais e da folha de aprovação, o
calendário oficial do TCC2, o quadro oficial e sua acessibilidade, o suporte a
Data Matrix, as políticas de retenção e credenciais, a integração com provedor
real e a consulta integral de trabalhos acadêmicos relacionados. Esses itens
não foram preenchidos por suposição.

## Limites desta revisão

Foi feita leitura dos 18 arquivos de `latex/editaveis`, do arquivo principal,
da bibliografia e de documentos de apoio relevantes, além de consulta aos
projetos GitHub 2 e 3. O quadro e seus estados foram consultados na data acima
e podem mudar. Não houve checagem exaustiva do conteúdo integral de todas as
fontes externas, nem auditoria de licenças, verificação jurídica ou revisão
institucional de normas. A compilação foi tentada com `make -C latex`, mas não
foi concluída porque o comando `latex` não está instalado no ambiente; o PDF
existente não foi usado para validar as alterações. A compilação em contêiner
e a inspeção visual do PDF permanecem pendentes. Os avisos mencionados provêm
do registro já existente. A revisão original não alterou arquivos de
`latex/editaveis`; as mudanças posteriores estão listadas no estado do Git.
