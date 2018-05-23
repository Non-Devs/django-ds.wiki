## Histórico de Revisão
|Data|Versão|Descrição|Autor|
|---|---|---|---|
|22/04/2018|0.0.1|Estrutura Inicial do Documento|Victor Arnaud|
|24/04/2018|0.0.2|Adições de tópicos e revisões|Elias Bernardo, Heron Rodrigues, Victor Arnaud|
|16/05/2018|1.0.0|Revisão técnica e lançamento da primeira versão estável do documento|João Pedro Sconetto|

## Modelo Entidade Relacionamento (MER)

O Modelo Entidade Relacionamento (também chamado Modelo ER, ou simplesmente MER), como o nome sugere, é um modelo conceitual utilizado na Engenharia de Software para descrever os objetos (entidades) envolvidos em um domínio de negócios, com suas características (atributos) e como elas se relacionam entre si (relacionamentos).

Em geral, este modelo representa de forma abstrata a estrutura que possuirá o banco de dados da aplicação. Obviamente, o banco de dados poderá conter várias outras entidades, tais como chaves e tabelas intermediárias, que podem só fazer sentido no contexto de bases de dados relacionais.

A partir das informações obtidas, esse modelo conceitual será utilizado para orientar o desenvolvimento propriamente dito, fornecendo informações sobre os aspectos relacionados ao domínio do projeto em questão. [[DEVMEDIA](http://www.devmedia.com.br/modelo-entidade-relacionamento-mer-e-diagrama-entidade-relacionamento-der/14332)]

### Entidades e Atributos

#### <a name="accounts">Accounts</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|username|String|obrigatório|Nome de usuário para logar no sistema.|
|email|String|obrigatório|Email do usuário|
|name|String|opcional|Nome do usuário|
|is_active|Boolean|valor padrão verdadeiro|Verifica se o usuário está ativo no sistema.|
|is_staff|Boolean|valor padrão falso|Verifica se o usuário é um usuário administrador.|
|date_joined|Date|obrigatorio e preenchimento automatico|Data do cadastro do usuário no sistema.|

#### <a name="password">PasswordReset</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|user|[User](#accounts)|obrigatório|Usuário que irá resetar a senha|
|key|String|obrigatório|Chave única criptografada para resetar a senha|
|created_at|DateTime|obrigatorio, preenchimento automatico|Data de criação|
|confirmed|Boolean|opcional|Confirma se a senha foi atualizada|

#### <a name="course">Course</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|name|String|opcional|Nome do curso|
|slug|String|obrigatório|Namespace da URL do curso|
|description|Text|opcional|Descrição do curso|
|start_date|Date|opcional|Data de inicio do curso|
|image|Image|opcional|Imagem do curso|
|created_at|DateTime|automatico|Data de criação do curso|
|updated_at|DateTime|automatico|Data de atualização do curso|

#### <a name="enrollment">Enrollment</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|user|[User](#accounts)|obrigatorio|Usuário que foi inscrito no curso|
|course|[Course](#course)|obrigatorio|Curso na qual o usuário foi inscrito|
|status|Inteiro|valor padrão Pendente|Status do curso, pode ser Pendente, Aprovado ou Cancelado|
|created_at|DateTime|automatico|Data de criação da inscrição|
|updated_at|DateTime|automatico|Data de atualização da inscrição|

#### <a name="lesson">Lesson</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|String|obrigatório|Título da lição|
|description|Text|opcional|Descrição da lição|
|number|Integer|opcional, valor padrão 0|Ordem da lição|
|release_date|Date|opcional|Data de liberação da lição|
|course|[Course](#course)|obrigatório|Curso que a lição está inserido|
|created_at|DateTime|automatico|Data de criação da lição|
|updated_at|DateTime|automatico|Data de atualização da lição|

#### <a name="material">Material</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|String|obrigatório|Título do material|
|embedded|Text|opcional|Vídeo embedded|
|file|File|opcional|Arquivo|
|lesson|[Lesson](#lesson)|obrigatório|Lição que o arquivo está inserido|
|created_at|DateTime|automatico|Data de criação do arquivo|
|updated_at|DateTime|automatico|Data de atualização do arquivo|

#### <a name="announcement">Announcement</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|course|[Course](#course)|obrigatório|Curso na qual está relacionado o aviso|
|title|String|obrigatório|Título do anúncio|
|content|Text|obrigatório|Conteúdo do anúncio|
|created_at|DateTime|automatico|Data de criação do anuncio|
|updated_at|DateTime|automatico|Data de atualização do anuncio|

#### <a name="comment">Comment</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|announcement|[Announcement](#announcement)|obrigatório|Anúncio na qual o comentário foi inserido|
|user|[User](#accounts)|obrigatório|Usuário que fez o comentário|
|comment|Text|obrigatório|Comentário do usuário no anúncio|
|created_at|DateTime|automatico|Data de criação do comentário|
|updated_at|DateTime|automatico|Data de atualização do comentário|

#### <a name="topic">Topic</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|String|obrigatório|Título do tópico do fórum|
|body|Text|obrigatório|conteúdo do tópico|
|slug|String|obrigatório|Identificador do tópico na URL|
|author|[User](#accounts)|obrigatório|Autor do tópico|
|views|Inteiro|valor padrão 0|Visualizações do tópico|
|answers|Inteiro|valor padrão 0|Quantidade de respostas do tópico|
|tags|TaggableManager|opcional|Tags do tópico|
|created_at|DateTime|automatico|Data de criação do tópico|
|updated_at|DateTime|automatico|Data de atualização do tópico|

#### <a name="reply">Reply</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|topic|[Topic](#topic)|obrigatório|Respostas ao tópico criado no fórum|
|body|Text|obrigatório|Mensagem de resposta ao tópico criado|
|author|[User](#accounts)|obrigatório|Autor da resposta|
|correct|Boolean|valor padrão falso|Verificar se a resposta do autor é a correta ao tópico proposto|
|created_at|DateTime|automatico|Data de criação da resposta|
|updated_at|DateTime|automatico|Data de atualização da resposta|

### Relacionamentos entre classes

ACCOUNTS tem PASSWORDRESET:

- Um usuário pode ter vários PasswordReset, porém um PasswordReset só pode estar em uma única conta.
- **Cardinalidade**: 1xN

ACCOUNTS faz ENROLLMENT:

- Um usuário pode fazer várias inscrições em cursos, porém uma inscrição só pertence a um único usuário.
- **Cardinalidade**: 1xN

COURSE tem ENROLLMENT:

- Um curso pode ter várias inscrições, porém uma inscrição só pertence a um único curso.
- **Cardinalidade**: 1xN

COURSE tem LESSON:

- Um curso pode ter várias lições, porém uma lição só pertence a um único curso.
- **Cardinalidade**: 1xN

LESSON tem MATERIAL:

- Uma lição pode ter vários materiais, porém um material só pertence a uma única lição.
- **Cardinalidade**: 1xN

COURSE tem ANNOUNCEMENT:

- Um curso pode ter várias anúncios, porém um anúncio só pertence a um único curso.
- **Cardinalidade**: 1xN

ANNOUNCEMENT tem COMMENT:

- Um anúncio pode ter várias comentários, porém um comentário só pertence a um único anúncio.
- **Cardinalidade**: 1xN

ACCOUNTS tem TOPIC:

- Um usuário pode ter várias tópicos no fórum de duvidas, porém um topico só pertence a um único usuário.
- **Cardinalidade**: 1xN

ACCOUNTS disponibiliza REPLY:

- Um usuário pode disponibilizar várias respostas no fórum de duvidas, porém uma resposta só pertence a um único usuário.
- **Cardinalidade**: 1xN

TOPIC tem REPLY:

- Um topico pode ter várias respostas, porém uma resposta só pertence a um único tópico do fórum.
- **Cardinalidade**: 1xN