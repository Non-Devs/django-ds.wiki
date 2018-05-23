## Histórico de Revisão
|Data|Versão|Descrição|Autor|
|---|---|---|---|
|22/04/2018|0.0.1|Estrutura Inicial do Documento|João Pedro Sconetto|
|24/04/2018|0.0.2|Adição da Visão Lógica|João Pedro Sconetto|
|16/05/2018|1.0.0|Revisão técnica e lançamento da primeira versão estável do documento|João Pedro Sconetto|

# 1. Introdução
## 1.1 Finalidade
Este documento tem como finalidade apresentar uma visão geral da arquitetura que será usada no desenvolvimento do projeto e permitir um maior entendimento do sistema **PED** e de como ele irá se comportar e se comunicar com as outras aplicações que compõem o projeto. Com o maior detalhamento da arquitetura, espera-se deixar explícitas as decisões arquiteturais feitas pela equipe.

## 1.2 Escopo
**PED** será uma ferramenta desenvolvida para gerenciar, auxiliar e facilitar a divulgação de cursos onlines das mais diversas áreas, provendo um ambiente onde as pessoas possam aprender mais sobre vários assuntos e que educadores possam disponibilizar seus materiais, cursos e afins. O presente documento apresentará toda a parte arquitetural para a confecção do software PED, a fim de tornar claras as características arquiteturais do projeto, assim como as decisões tomadas pela equipe.

## 1.3 Definições, acrônimos e abreviações
|Abreviação|Descrição|
|---|---|
|EAD|Ensino a Distância|
|PED|Plataforma de Ensino a Distância|
|MVT|_Model_, _View_, _Template_|
|DS|Desenvolvimento de Software|
|CBS|_Class Based View_|

# 2. Representação Arquitetural
![MVT - Django](https://d1jnx9ba8s6j9r.cloudfront.net/blog/wp-content/uploads/2017/08/Architecture-Django-Tutorial-Edureka-1.png)

O Django segue o Padrão Arquitetural MVT, um padrão proprietário, aderente ao MVC. De acordo com o Django Book, o Django segue o padrão MVC suficientemente para ser considerado um framework MVC. O MVT separa estruturalmente o projeto do software em três partes: Model, View e Template.

## 2.1 _Model_
É uma representação do banco de dados. Além disso, também inclui características, relações e outros comportamentos que os dados podem assumir.

O Django inclui varias ferramentas para automatizar tanto quanto possível o processo e a manipulação do banco de dados, de forma que o desenvolvedor não precise se preocupar tanto com o banco de dados, o que ajuda no foco do desenvolvimento da aplicação de forma mais rápida.

## 2.2 _View_
Estabelece uma ponte entre a Models e o Templates. Recebe as requisições do usuário a partir do template, acessa o banco de dados e então retorna a informação solicitada pelo usuário, por meio de HTML, XML e/ou os erros encontrados.

## 2.3 _Template_
Agrega toda a parte visual que estará visível para os usuários. Inclui os códigos HTML, CSS, JavaScript, entre outras linguagens que são utilizadas na apresentação da _View_ ao usuário.

## 2.4 Detalhes arquiteturais de projetos Django
* As resoluções de urls, responsabilidade dada as controllers no MVC, é feita pela própria estrutura do framework;
* O Django oferece uma interface com o banco de dados que permite ao desenvolvedor não se preocupar com a conexão entre suas classes de domínio e banco.

# 3. Requisitos e Restrições Arquiteturais
## 3.1 PED

|Requisito|Ferramenta/Solução|
|---|---|
|Linguagem|Python 3.6.4|
|Framework|Django 2.0.3|
|Plataforma|Web - Navegadores Google Chrome, Safari e Firefox|
|Segurança|O sistema terá informações dos usuários e dos instrutores, a aplicação deve ser capaz de tratar esses dados, será decidido quais dados dos usuários serão sensíveis e ficarão ocultos, e quais estarão aberto para a comunidade que fará uso da aplicação|
|Internacionalização (i18n)|A aplicação terá suporte ao idioma: Português do Brasil (sendo esta a linguagem padrão), mas será estudada a possibilidade da adição do idioma Inglês (_en-us_).|

# 4:	Visão Lógica

## 4.1	Visão Geral: Pacotes e Camadas

O framework Django organiza os projetos em apps, que são pastas que contêm uma funcionalidade independente do restante da aplicação. Além disso, existem arquivos de configuração e arquivos estáticos globais. A figura a seguir mostra a organização de pastas de um app.

* **apps**: cada _app_ tem uma pasta com as suas _models_, _views_, formulários, testes, _templates_ e arquivos estáticos. Além disso, também há um arquivo URLs que será incluso no URLs global.

    - **migrations** : pasta com as migrações para o banco de dados.

    - **static** : pasta com arquivos CSS, JavaScript e imagens.

    - **tests** : arquivos de testes refente ao app.

    - **templates** : arquivos html do app.

    - **locale** : traduções referentes ao app.

    - **models** : arquivos de models do app.

    - **views** : arquivos de views do app.

    - **forms** : arquivos de formulários do app.

    - **admin** : arquivo de conexão do app com o admin.

    - **urls.py** : arquivo que mapeia as as views com templates de cada app

    - **\__init\__** : arquivo que transforma o app em um pacote python.

    - **apps** : mapeia a pasta que o contém como um app.

    - **utils** : arquivos de validação dos apps.


* **config** : pasta com as configurações do projeto Django.

    - **urls.py** : inclui todos os URLs.py dos apps.

    - **\__init\__** : arquivo que transforma as configurações em um pacote python.

    - **settings** : arquivos com as configurações básicas da aplicação.

    - **wsgi** : especificação para uma interface simples e universal entre servidores web e aplicações web.

- **manage.py** : arquivo criado automaticamente pelo Django para gerênciamento de comandos.

- **requirements** : organiza todos os pacotes/componentes que a aplicação utiliza em arquivos.

# 5. Visão de Implementação
## 5.1 _Class-Based Views_
Proporcionam um método alternativo para implementar views como objetos ao invés de funções. As _Class-Based Views_ (CBV) são classes que implementam métodos e atributos que são comumente utilizados na programação das _views_. Dessa maneira, o programador pode utilizar métodos já implementados ou sobrescrevê-los e implementá-los da sua maneira. Para atender os mais variados casos de uso das _views_, as CBV oferecem diversos temas para implementação.

Podemos então agregar as funções básicas das _views_ dentro de classes, como métodos. Os recursos das _Class Based Views_ estão em algumas classes “pré-prontas”, as quais outras classes podem herdar. A partir daí as alterações que precisam ser feitas são mínimas!

## 5.2 Diagrama de Classe
O Diagrama de Classe da ferramenta PED está disponível na Wiki do projeto que pode ser acessada por esse link:

https://github.com/Non-Devs/django-ds/wiki/Diagrama-de-classe

## 5.3 MER (Modelo Entidade-Relacionamento)
O MER da ferramenta PED está disponível na Wiki do projeto que pode ser acessada por esse link:

https://github.com/Non-Devs/django-ds/wiki/MER

# Referências Bibliográficas

[1] HOLOVATY, Adrian; MOSS, Jacob K. Django: The Definitive Guide to Django: Web Development Done Right. Disponível em: <http://gsl.mit.edu/media/programs/south-africa-summer-2015/materials/djangobook.pdf>. Acesso em: 22 abr. 2018.

[2] Padrões Arquiteturais MVC X Arquitetura do Django. Disponível em: <https://github.com/fga-gpp-mds/A-Disciplina/wiki/Padr%C3%B5es-Arquiteturais---MVC-X-Arquitetura-do-Django>. Acesso em: 22 abr. 2018.

[3] _Class-Based Views_. DJANGO PROJECT. Disponível em: <https://docs.djangoproject.com/en/2.0/topics/class-based-views/>. Acesso em: 22 abr. 2018.