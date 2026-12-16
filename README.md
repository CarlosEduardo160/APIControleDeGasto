# API Controle Financeiro

---

[![Java](https://img.shields.io/badge/Java-%23ED8B00.svg?logo=openjdk&logoColor=white)](#)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=fff)](#)
[![Postgres](https://img.shields.io/badge/Postgres-%23316192.svg?logo=postgresql&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff)](#)

Desenvolvi uma API REST simples de controle financeiro que te permite registrar uma despesa com Data, Titulo, Valor e opcionalmente uma descrição.

O código foi desenvolvido utilizando:
- Java 25
- PostgreSQL
- Spring Boot
- Docker e Docker Compose

Esta é meu primeiro contato com o framework Spring e criação de APIs. Feedbacks, críticas e recomendações são muito bem vindos.

## Índice
- [Como executar](#como-executar)
- [API](#api)
- [Sistema](#sistema)

---

## Como executar

O projeto roda com Docker Compose: um único comando sobe a API e o banco PostgreSQL, sem precisar instalar Java, Maven ou PostgreSQL na máquina.

Todos os comandos abaixo devem ser executados na pasta do projeto, a mesma onde estão o `docker-compose.yaml` e o `pom.xml`.

### 1. Configure as credenciais

As credenciais do banco ficam em um arquivo `.env`, que não vai para o repositório por segurança. No lugar dele, o repositório traz o `.env.example`, que serve de modelo.

Copie o modelo para um arquivo chamado exatamente `.env`, na mesma pasta.


Depois abra o `.env` e defina os valores:

* **CHAVE_POSTGRES_DB** - nome do banco que será criado.
* **CHAVE_POSTGRES_USER** - usuário do banco (o padrão do PostgreSQL é `postgres`).
* **CHAVE_POSTGRES_PASSWORD** - senha do banco. Troque o valor de exemplo por uma senha sua.
* **CHAVE_POSTGRES_URL** - URL de conexão usada pela API dentro do Docker Compose. Não precisa alterar.

Você mesmo escolhe esses valores: o container do PostgreSQL cria o banco e o usuário com eles na primeira inicialização, e a API usa os mesmos para se conectar. Defina a senha **antes da primeira subida**, pois o PostgreSQL só aplica essas variáveis quando o volume do banco está vazio (veja [Solução de problemas](#solução-de-problemas)).

### 2. Suba o projeto

**Abra o terminal na pasta do projeto e digite:**

```
docker compose up --build
```

O build da API acontece dentro do Docker (o Dockerfile compila o projeto com JDK e executa com JRE), então não é preciso ter Java instalado. Quando os logs indicarem que a aplicação iniciou, a API estará disponível em `localhost:8080`.

Para parar, use `Ctrl + C` ou, em outro terminal, `docker compose down`.


### Como a configuração funciona

* O Docker Compose lê o `.env` automaticamente. Com esses valores, ele cria o banco e o usuário no container do PostgreSQL e entrega ao container da API a URL, o usuário e a senha, que sobrescrevem os do `application.properties`.
* Dentro do Docker Compose, a API encontra o banco pelo nome do serviço (`postgres`), e não por `localhost`. Por isso a URL do Compose é diferente da usada ao rodar fora do Docker.
* O `application.properties` usa `localhost:5432` e placeholders como `${CHAVE_POSTGRES_USER}`. Ao rodar fora do Docker (Opção B), esses valores vêm do `.env`, lido pelo `spring.config.import`. Ele está marcado como `optional` porque dentro do container o arquivo não existe, e as credenciais chegam pelo Compose.
* Não é necessário editar o `application.properties` para configurar credenciais.
* As tabelas são criadas automaticamente pelo Hibernate a partir das entidades, desde que a conexão com o banco esteja estabelecida.

### Comandos úteis

```
docker compose up --build  -> Sobe API e banco, reconstruindo a imagem da API (use após alterar o código)

docker compose ps  -> Lista os containers e as portas em uso

docker compose logs -f api  -> Acompanha os logs da API

docker compose down  -> Para e remove os containers (os dados do banco são mantidos)

docker compose down -v  -> Para e remove os containers e o volume (apaga os dados do banco)

docker compose config  -> Mostra o compose com as variáveis do .env já substituídas
```

### Solução de problemas

* **Erro "port is already allocated" ou "address already in use" na porta 5432:** já existe um PostgreSQL rodando na sua máquina. Pare o serviço local ou altere a porta publicada no `docker-compose.yaml` (o número da esquerda em `"5432:5432"`, por exemplo para `"5433:5432"`). A API dentro do Docker não é afetada, pois usa a rede interna. Na Opção B, ajuste também a porta na URL do `application.properties`.
* **Alterei a senha ou o nome do banco no `.env` e nada mudou:** o volume do banco guarda os valores da primeira inicialização. Para recomeçar do zero, use `docker compose down -v` e suba novamente (isso apaga os dados do banco).

---

## API

O arquivo "application.properties" possui a linha responsável pela URL do banco de dados e pela inserção de usuário e senha, que são lidos do `.env`, e a linha para criação automática das tabelas. Veja [Como executar](#como-executar) para configurar tudo.

Para testar essa API utilize o Postman. Com o projeto rodando, ela fica disponível no seguinte endereço:
```
localhost:8080
```

### Swagger

Caso deseje visualizar a documentação da API no formato Swagger/OpenAPI, inicie o código e entre no seguindo endereço pelo seu navegador:

```
http://localhost:8080/swagger-ui/index.html
```

### Endpoints

A API possui os seguintes endpoints:

```
GET /despesas  -> Busca todas as despesas que estiverem no banco
 -Para paginação, faça: /despesas?{página}&{numero de itens por página} caso queira alterar a exibição (Obs: a página inicial é a pagina 0)

GET /despesas/{id}  -> Busca uma despesas especifica pelo ID

POST /despesas  -> Registra uma nova despesa no banco

DELETE /despesas/{id}  -> Deleta uma despesa do banco pelo ID

PUT /despesas/{id}  -> Atualiza uma despesa (verbo PUT, então é preciso repassar todo o valor no JSON)

GET /despesas/dia?data=dd/MM/aaaa  -> Busca uma despesa no banco por uma data específica 

GET /despesas/periodo?inicio=dd/MM/aaaa&fim=dd/MM/aaaa  -> Busca despesas no banco dentro de um período específico 
```

Para registrar uma despesa, siga o seguinte modelo JSON:

```
    {
        "dataDespesa": "27/09/2026",
        "titulo": "Café da manhã",
        "valor": 12.00,
        "descricao": "Cafézinho de lanchonete"
    }
```

A descrição é um campo opcional então não tem problema não adicionar nada, mas será preciso remover ela do corpo.

---

## Sistema

O sistema segue uma arquitetura em camadas (Controller -> Service -> Repository), com DTOs fazendo a comunicação entre elas.

### Controller

No Controller esta toda a parte do código que recebe as requisições HTTP, cada método está marcado com seu respectivo verbo HTTP.

### Domain

No domain temos nossa "entidade original", é nela que estão os atributos a serem seguidos, assim como as suas anotações para persistência de dados.

### DTO

No pacote DTO temos as classes "DespesaCreateDto" e "DespesaResponseDto", importantes para transportar dados entres as diferentes camadas do sistema, e seguem o modelo da "entidade original".

O **DespesaCreateDto** é responsável pela criação do objeto, quando fazemos um POST é ele que recebe os dados e transforma em um objeto Despesa.

Possui anotações como:
* @JsonFormat(pattern = "dd/MM/yyyy") - para indicar a forma que a data deve ser inserida no JSON.
* NotNull/NotBlank - serve como uma segunda camada de proteção, caso algum dado esteja vazio, ele quebra e da erro antes de percorrer todo o caminho até o banco de dados.

Já o **DespesaResponseDto** é a entidade que retornamos para o usuário.

O DespesaResponse possui as anotações:
* @JsonInclude(JsonInclude.Include.NON_NULL) - Para não exibir o campo "descrição" no corpo do JSON caso o campo esteja vazio, já que descrição não é um campo obrigatório.
* @JsonFormat(pattern = "dd/MM/yyyy") - Apenas para exibir a data no mesmo formato da inserção.

### Exception e ExceptionHandler

No pacote "exception" temos 2 exceções personalizadas e um ErrorResponse que funciona basicamente como um ResponseDto. O trabalho do response é tornar o erro retornado pelo JSON em algo mais "amigável" e legível.


Já no pacote "handler" temos o **GlobalExceptionHandler** que é o responsável por lidar com essa "transformação" da mensagem de erro.

Tentei mapear o maior numero de erros possíveis, e deixei anotado em cima de cada método em qual ocasião aquela exceção seria lançada. Recomendo uma rápida checagem para saber os tipos de exceções que estão sendo tratadas.

### Repository

Aqui temos a interface IDespesaRepository que estende "JpaRepository", usando da especificação JPA e do Hibernate para aplicar a persistência de dados. Utilizei dos Query Methods para fazer 2 métodos de consultas relacionadas a uma data ou período específico:

```
 List<Despesa> findDespesaByDataDespesa(LocalDate dataDespesa);

 List<Despesa> findByDataDespesaBetween(LocalDate dataInicial, LocalDate dataFinal);
```

### Service

Seguindo a arquitetura, temos a service para toda lógica de negócio. Pela primeira vez utilizei funções Lambdas para simplificar o código e Stream junto de builders para transformação e criação dos objetos Entidade e EntidadeResponse.


**O lançamento das exceções próprias do sistema:**

A maioria das exceções tratadas na classe GlobalExceptionHandler, são exceções disparadas pelo próprio Spring, não temos controle de onde e quando vamos lançá-las, mas aqui, as nossas 2 exceções personalizadas entram em ação:

```
 DadoInvalidoException("")
 
 NaoEncontradoException("")
```

Elas são aplicadas em situações em que o JSON não identifica o erro com clareza (ou sequer identifica como erro), ou não sabe uma lógica sobre o dado inserido, por exemplo:
* O JSON não sabe que o valor de uma despesa não pode ser negativo.
* Em uma busca por coleção, uma lista vazia é um resultado válido. Mas em uma busca por um recurso específico, um retorno vazio se torna um erro.
* O filtro da URL não sabe que na busca por período, a data de início precisa ser anterior a data final.

Nesses cenários as 2 exceções personalizadas são úteis, apontando exatamente o que, e onde falhou.

### ControleDeGastoApplication

Por fim, a classe que é responsável por fazer a varredura de beans e identificar seus componentes, assim iniciando o sistema corretamente.