## Histórico de Revisão

|Data|Versão|Descrição|Autores|
|---|---|---|---|
|22/04/2018|0.0.1|Abertura do documento e adição da estrutura inicial|João Pedro Sconetto|
|23/04/2018|0.0.2|Adição do tópico introdutório|João Pedro Sconetto|
|24/04/2018|0.0.3|Inicio do posicionamento e descrição de partes|Júlia Pessoa|
|16/05/2018|0.0.4|Revisão Técninca do documento|João Pedro Sconetto|

# 1. Introdução
O presente documento tem por finalidade descrever, em partes, o desenvolvimento do projeto e apresentar a visão deste de forma a obter um entendimento comum, além de expor toda tecnologia e estudo aplicado para construção do sistema de cursos online que será entregue pela organização *Non-Devs*. Será explicitado os aspectos deste processo, seus pontos vitais e as técnicas utilizadas durante a execução, para então, na melhor forma, ir de encontro a uma visão bem definida do produto de software a ser construído, de forma simples e satisfatória.

### 1.1	Propósito
Este documento busca encontrar e explicitar para todas as partes envolvidas durante o desenvolvimento do sistema supracitado uma visão de comum acordo, apresentando então ambas partes, além do sistema e todas as demais informações relacionadas ou correlacionadas que venham a fazer parte de quaisquer dos processos envolvidos.

Tem por objetivo definir e levantar partes dos requisitos, do escopo inicial do projeto, selecionando pontos principais que deverão ser abordados durante as fases iniciais do desenvolvimento. Buscará a definição das necessidades dos usuários, do projeto e da equipe, especificando temas estratégicos e pontuando, onde necessário, as restrições e dificuldades. 

### 1.2	Escopo
Estão associados a este documento, primeiramente, o sistema de cursos online de nome **PED**, assim como todo suporte subjacente para os usuários do mesmo e as demais funcionalidades do sistema. Abrange também o processo de negócio da disponibilização de cursos online e demais processos envolvidos e inerentes a uma plataforma de ensino a distância.

### 1.3	Definições, acrônimos e abreviações
- **Siglas**
  - EAD - Ensino a Distância
  - DS - Desenvolvimento de Software
  - PED - Plataforma de ensino a distância

### 1.4	Referências
Para a elaboração do documento supracitado foi levado em consideração o acervo descrito sobre o tema pela empresa *IBM*, na subdivisão da *IBM Knowledge Center*, que apresenta de forma simples e estruturada os passos, tópicos e temas a serem seguidos na elaboração do mesmo, assim como guia para equipes que não tenham contato com este artefato. O material pode ser acessado via navegador web no seguinte link:

[IBM - Documento de Visão](https://www.ibm.com/support/knowledgecenter/pt-br/SSYMRC_4.0.6/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html).

### 1.5	Visão geral
Almejando a representação de forma simples o documento será descrito em estrutura de tópicos, subdividos em 10 categorias que vão de posicionamento do software e contexto inserido até requisitos de produto e documentação, quaisquer demais informações relacionadas estarão inseridade em _n_ apêndices ao final do documento (caso julgado necessário).

# 2. Posicionando

### 2.1 Oportunidade de Negócios
A **PED** busca propocionar conteúdos para alunos, contribuindo para o aprendizado de pessoas interessadas nas diversas áreas do conhecimento. Além de fornecer uma plataforma para disponibilização de cursos para profissionais que lecionam nas mesmas áreas, um ambiente onde possam divulgar materiais e afins. Com isso teremos um ambiente unificado onde os usuários poderão exercitar a troca de conhecimento.


### 2.2 Instrução do Problema


|||
| ------------- |:-------------:|
| **O problema é** | Pessoas interessadas em aprender, porém, com pouco tempo para fazer cursos presenciais.|
| **Quem afeta** | Trabalhadores e estudantes que desejam se especializar em suas áreas ou aprender mais sobre outras áreas. |
| **Isso causa**| A falta de oportunidade de pessoas se especializarem em algum assunto.|
| **Uma solução seria** | Uma plataforma com aulas disponíveis a qualquer hora que gera a possibilidade de aprender remotamente e apenas quando for possível.|

### 2.3 Instrução de Posição do Produto

|||
| ------------- |:-------------:|
| **Para** | Estudantes, trabalhadores e interessados em aprender mais |
| **Que**   | necessitam de uma plataforma de aprendizado de maneira flexível aos seus horários e locais |
| **O**| PED     |
|**É uma**| Aplicação que oferece aulas em vídeos sobre assuntos diversos e fórum de dúvidas para um melhor aprendizado.|
| **Diferente de**     | Outras aplicações de cursos online que não possuem fórum de debate de dúvidas.|

# 3. Descrições da Parte Interessada e do Usuário

### 3.1	Demográficos de Mercado
### 3.2	Resumo da Parte Interessada

| Nome        | Descrição    | Responsabilidade |
| ------------- |:-------------:| :-----:|
| Equipe     | Graduandos de Engenharia pela Universidade de Brasília e professores  | Desenvolver e manter o software, preparar aulas e tirar dúvidas dos usuários |
| Clientes      |Estudantes, trabalhadores e entusiastas| Utilizar o software para aprender novos conteúdos e tirar dúvidas |


### 3.3	Resumo do Usuário

|Nome     |Descrição | Parte Interessada  |
| ------------- |:-------------:|:-----:|
| Professores   | Equipe que trabalhará com a plataforma | Usuário|
| Estudantes    | Clientes que pretendem complementar seus estudos   | Usuário|
| Entusiastas | Interessados que procuram a plataforma para aprender novos assuntos | Usuário |
| Trabalhadores | Pessoas sem tempo para atender a cursos presenciais | Usuário |
| Equipe de desenvolvimento | Equipe que fará a manutenção da aplicação | Usuário |

### 3.4	Ambiente do Usuário

A proposta é uma aplicação web leve que possa ser acessada em navegadores de Internet. A plataforma deve conter opeções intuitivas que não trarão dificuldades para o usuário.

### 3.5	Perfis das Partes Interessadas

#### 3.5.1 Usuários

|||
| ------------- |:-------------:|
| **Representantes**| Estudantes, trabalhadores e interessados |
| **Descrição** | Usuários que irão utilizar os serviços da plataforma |
|**Tipo**| Usuário informal |
| **Responsabilidade** | Utilizar a plataforma para adquirir conhecimento|
| **Critérios de sucesso** |Aprendizado total de um assunto específico|
| **Envolvimento** |Alto|
| **Comentários** | -|


### 3.6	Perfis do Usuário

#### 3.6.1 Professores

|||
| ------------- |:-------------:|
| **Representantes**| Usuários |
| **Descrição** | Profissionais que buscam passar conhecimento |
|**Tipo**| Usuário avançado |
| **Responsabilidade** | Preparar conteúdos disponíveis na aplicação e sanar dúvidas de alunos |
| **Critérios de sucesso** |Alunos especializados|
| **Envolvimento** |Alto|
| **Comentários** | -|

### 3.7	Principais Necessidades da Parte Interessada ou do Usuário

| Necessidade     | Prioridade | Interesse  |Solução atual  |Solução proposta  |
| ------------- |:-------------:|:-----:| :-----:| :-----:| 
| Sanar dúvidas    | Alta | Ajudar a entender o conteúdo |Interesse da parte do usuário de procurar| Fórum de debate de dúvidas na pópria aplicação |
| Realizar exercícios | Alta     |  Melhora na fixação de conteúdos| Interesse do usuário de procurar |Exercícios na aplicação |



### 3.8	Alternativas e Concorrência

Há outras aplicações web de cursos online, porém, no PED o conteúdo das aulas será feito pelos próprios usuários, o que não é observado em outros sistemas. Isto ajuda a maior participação e integração dos usuários.

# 4. Visão Geral do Produto

### 4.1	Perspectiva do Produto

O PED é uma plataforma independente que fornece conteúdo para todo tipo de público. Tem a função de ensinar sem a necessidade de horários ou locais fixos, o que se resume em aulas e fórum de dúvidas online em um navegador de Internet. O sistema deve ter alguma forma de armazenar os dados para não haver a perda do progresso do usuário após a sua desconexão, além de salvar dados dos cursos, materiais e objetos relacionados com a operação e funcionamento da ferramenta. Assim, facilitará o aprendizado dos alunos.


### 4.2	Resumo das Capacidades

| Benefício para o cliente| Recursos de Suporte|
| ------------- |:-------------:|
| Comunicação entre alunos e professores | Fórum de debate e dúvidas |
| Memória do progresso do aluno | Banco de dados da aplicação (?) |
|Fixação do conteúdo | Exercícios disponíveis  |


### 4.3	Suposições e Dependências

- Acesso à Internet
- Máquina (_Desktops_, _Notebooks_ e etc.) com navegador de Internet.
- Dispositivo móvel com navegador de Internet.
- Cadastro no sistema.

# 5. Recursos do Produto
### 5.1 Cadastro
Para a utlização da plataforma é necessário efetuar o login, fazendo um cadastro, no qual ficará salvo seus progressos e exercícios.

### 5.2 Fórum
Haverá um fórum de debates e dúvidas dentro da aplicação.

# 6. Restrições

O sistema terá uma interface intuitiva de fácil usabilidade para que todos os tipos de usuário possam navegar sem dificuldade. A aplicação será desenvolvida para navegadores de Internet de qualquer dispositivo, por isso, será necessário ter conexão de Internet. Será desenvolvida no ambiente Django com  a linguagem Python.

# 7. Faixas de Qualidade

Para maior eficiência a aplicação será exclusivamente web, assim há maior facilidade para acessar de qualquer dispositivo com conexão. 
