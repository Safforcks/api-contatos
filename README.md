# API de Contatos

API REST para gerenciar uma agenda de contatos, desenvolvida em Java com Spring Boot e PostgreSQL. O back-end permite cadastrar, listar, consultar, atualizar e desativar contatos por meio de requisições HTTP.

O projeto exercita a construção de endpoints, a comunicação com banco de dados via JDBC, o uso de SQL parametrizado e a organização das responsabilidades em classes. A persistência é feita com SQL explícito em um repositório.

**Um front-end será desenvolvido futuramente em outro repositório para consumir esta API.** A interface deverá utilizar os endpoints do back-end; o nome, a tecnologia e o endereço desse futuro repositório ainda estão a definir.

Este documento descreve o comportamento implementado no código. As propostas de evolução estão identificadas na seção de próximos passos.

## Sumário

- [Funcionalidades e escopo](#funcionalidades-e-escopo)
- [Tecnologias](#tecnologias)
- [Arquitetura e organização](#arquitetura-e-organização)
- [Regras de funcionamento](#regras-de-funcionamento)
- [Banco de dados](#banco-de-dados)
- [Infraestrutura com Docker](#infraestrutura-com-docker)
- [Como executar localmente](#como-executar-localmente)
- [Documentação Swagger e OpenAPI](#documentação-swagger-e-openapi)
- [Endpoints e exemplos](#endpoints-e-exemplos)
- [Respostas e tratamento de erros](#respostas-e-tratamento-de-erros)
- [Integração com o futuro front-end](#integração-com-o-futuro-front-end)
- [Testes e verificação manual](#testes-e-verificação-manual)
- [Problemas comuns](#problemas-comuns)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Imagem do projeto](#imagem-do-projeto)
- [Fontes e referências](#fontes-e-referências)

## Funcionalidades e escopo

| Operação | Comportamento atual |
| --- | --- |
| Cadastrar contato | Grava nome, e-mail e telefone; o banco gera o identificador, a data de cadastro e o estado ativo. |
| Listar contatos | Retorna todos os contatos ativos em um array JSON. |
| Consultar por identificador | Retorna um contato ativo ou uma resposta de recurso não encontrado. |
| Atualizar contato | Substitui nome, e-mail e telefone de um contato ativo. |
| Excluir contato | Realiza exclusão lógica, alterando `ativo` para `0`. |
| Consultar a documentação | Disponibiliza a interface Swagger UI e a especificação OpenAPI por meio do springdoc. |

A API trabalha com uma agenda compartilhada: não há usuários, autenticação ou associação de contatos a um proprietário. O projeto também não implementa busca por nome, paginação, restauração de contatos ou exclusão física pela API.

## Tecnologias

As versões abaixo correspondem aos arquivos de configuração deste repositório.

| Tecnologia | Versão/configuração | Função |
| --- | --- | --- |
| Java | 21 | Linguagem e ambiente de execução. |
| Spring Boot | 4.1.3 | Inicialização da aplicação e configuração do servidor web. |
| Spring Web MVC | `spring-boot-starter-webmvc` | Controllers, rotas HTTP e conversão das respostas. |
| JDBC e driver PostgreSQL | Driver com versão gerenciada pelo Spring Boot | Acesso ao banco com `DriverManager`, `Connection` e `PreparedStatement`. |
| PostgreSQL | Imagem `postgres:16` | Armazenamento relacional dos contatos. |
| springdoc-openapi | 3.2.0 | Geração de OpenAPI e interface Swagger UI. |
| Lombok | Versão gerenciada pelo Spring Boot | Geração de métodos da classe `Contato` com `@Data`. |
| Maven Wrapper | Wrapper 3.3.4; distribuição Maven 3.10.1 | Execução do Maven conforme a configuração versionada. |
| Docker Compose | Arquivo `docker-compose.yml` | Inicialização do PostgreSQL e do pgAdmin. |
| pgAdmin | Imagem `dpage/pgadmin4:latest` | Administração visual do PostgreSQL. |
| Spring Boot Test e JUnit Jupiter | Dependências de teste do projeto | Teste de carregamento do contexto Spring. |

As versões do driver e do Lombok não estão fixadas individualmente no `pom.xml`. A tag `latest` do pgAdmin também não fixa uma versão específica.

## Arquitetura e organização

| Componente | Arquivo | Responsabilidade |
| --- | --- | --- |
| Inicialização | [ApiContatosApplication.java](src/main/java/br/com/software/api_contatos/ApiContatosApplication.java) | Executa a aplicação Spring Boot. |
| Entrada HTTP | [ContatoController.java](src/main/java/br/com/software/api_contatos/controller/ContatoController.java) | Recebe os dados, chama o repositório e monta as respostas HTTP. |
| Modelo | [Contato.java](src/main/java/br/com/software/api_contatos/entities/Contato.java) | Representa o contato e controla os campos expostos no JSON. |
| Persistência | [ContatoRepository.java](src/main/java/br/com/software/api_contatos/repositories/ContatoRepository.java) | Executa as instruções SQL de cadastro, consulta, atualização e exclusão lógica. |
| Conexão | [ConnectionFactory.java](src/main/java/br/com/software/api_contatos/factories/ConnectionFactory.java) | Abre conexões JDBC com o PostgreSQL. |
| Configuração | [application.yaml](src/main/resources/application.yaml) | Define o nome da aplicação. |
| Estrutura do banco | [schema.sql](src/main/resources/scripts/schema.sql) | Define a tabela `contatos`. |
| Infraestrutura | [docker-compose.yml](docker-compose.yml) | Configura serviços, portas, volumes, rede e health checks. |
| Dependências e build | [pom.xml](pom.xml) | Define Java, Spring Boot, bibliotecas e plugins de compilação. |
| Teste existente | [ApiContatosApplicationTests.java](src/test/java/br/com/software/api_contatos/ApiContatosApplicationTests.java) | Verifica o carregamento do contexto Spring. |

Uma requisição chega ao controller, que instancia `ContatoRepository`. O repositório solicita uma conexão à `ConnectionFactory`, executa o SQL e devolve o resultado ao controller.

A implementação atual utiliza `new ContatoRepository()` e `new ConnectionFactory()`. Não há camada de serviço, DTOs, Spring Data JPA, Hibernate ou pool de conexões configurado pela aplicação. A classe `Contato` é um objeto Java utilizado na transferência e representação dos dados, sem mapeamento JPA.

Os comandos SQL usam parâmetros `?` preenchidos por `PreparedStatement`. As conexões são abertas em cada operação e fechadas pelo bloco `try-with-resources`.

## Regras de funcionamento

### Cadastro e atualização

- O contato possui nome, e-mail e telefone.
- O identificador é gerado pelo PostgreSQL. O cadastro não recebe nem devolve o ID gerado.
- O banco exige valores diferentes de `NULL` para nome, e-mail e telefone e limita seus comprimentos.
- O cadastro utiliza os valores padrão do banco para `datacadastro` e `ativo`.
- A atualização recebe `idContato` no corpo da requisição e substitui os três campos editáveis.
- Não existe atualização parcial com `PATCH`. Envie todos os campos editáveis no `PUT`; um campo ausente será lido como `null` e poderá violar as restrições do banco.
- A atualização mantém o identificador, a data original de cadastro e o estado ativo.

**Obrigatoriedade no banco não equivale a validação completa da entrada.** O código atual não utiliza Bean Validation, não valida o formato do e-mail ou telefone, não remove espaços e não impede strings vazias. Também não há regra de unicidade: contatos podem repetir nome, e-mail ou telefone.

### Contatos ativos e exclusão lógica

O campo `ativo` controla a disponibilidade do contato:

| Valor | Significado na aplicação |
| --- | --- |
| `1` | Contato ativo: pode ser listado, consultado, atualizado e excluído. |
| `0` | Contato desativado: permanece armazenado e deixa de aparecer nas consultas da API. |

Todas as consultas de contatos e as condições de atualização e exclusão incluem `ativo = 1`.

Ao receber `DELETE /api/contatos/{idContato}`, o repositório executa um `UPDATE` para definir `ativo = 0`. O registro continua no banco. Uma segunda exclusão do mesmo ID retorna `404`, assim como consultar ou atualizar um contato já desativado.

Não existe endpoint de reativação. A tabela também não possui uma restrição `CHECK` para limitar `ativo` a `0` e `1`, nem `NOT NULL` nesse campo; esses dois valores representam a convenção utilizada pelo código.

### Listagem e representação pública

- A listagem retorna somente contatos ativos.
- Se nenhum contato estiver ativo, a resposta é `200 OK` com `[]`.
- Não há `ORDER BY`, portanto a ordem da listagem não é garantida.
- Não há filtros ou paginação implementados.
- Os objetos JSON de consulta expõem `idContato`, `nome`, `email` e `telefone`.
- `dataCadastro` e `ativo` estão marcados com `@JsonIgnore`; além disso, os `SELECTs` atuais não carregam esses dois campos.

## Banco de dados

### Conexão utilizada pela API

A conexão está definida diretamente em [ConnectionFactory.java](src/main/java/br/com/software/api_contatos/factories/ConnectionFactory.java):

| Propriedade | Valor local |
| --- | --- |
| URL JDBC | `jdbc:postgresql://localhost:5435/bd-apicontatos` |
| Banco | `bd-apicontatos` |
| Usuário | `software` |
| Senha | `software` |
| Host visto pela API executada na máquina | `localhost` |
| Porta publicada na máquina | `5435` |
| Porta interna do PostgreSQL | `5432` |

O `application.yaml` contém apenas o nome da aplicação. Alterar `spring.datasource.*` não modifica a conexão aberta pela factory atual, pois ela utiliza as constantes da própria classe.

Essas credenciais fazem parte da configuração de desenvolvimento do repositório. Antes de disponibilizar a aplicação em outro ambiente, será necessário externalizar a conexão e configurar credenciais próprias.

### Estrutura da tabela

O [script versionado](src/main/resources/scripts/schema.sql) define uma única tabela, sem relacionamentos com outras tabelas:

```sql
CREATE TABLE contatos (
    idContato       INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome            VARCHAR(150) NOT NULL,
    email           VARCHAR(100) NOT NULL,
    telefone        VARCHAR(15) NOT NULL,
    datacadastro    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ativo           INT DEFAULT 1
);
```

| Coluna no PostgreSQL | Tipo | Restrição/valor padrão | Finalidade |
| --- | --- | --- | --- |
| `idcontato` | `INTEGER` | Identidade e chave primária | Identificação única do registro. |
| `nome` | `VARCHAR(150)` | `NOT NULL` | Nome do contato. |
| `email` | `VARCHAR(100)` | `NOT NULL` | Endereço de e-mail. |
| `telefone` | `VARCHAR(15)` | `NOT NULL` | Telefone como texto, preservando zeros e símbolos dentro do limite. |
| `datacadastro` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Data e hora de cadastro geradas pelo banco. |
| `ativo` | `INTEGER` | `DEFAULT 1` | Controle de exclusão lógica. |

O identificador `idContato` do script não usa aspas; o PostgreSQL o normaliza para `idcontato`. No Java e no JSON, a propriedade continua sendo `idContato`.

Não há restrição `UNIQUE` para e-mail ou telefone, validação de conteúdo via `CHECK` ou índice adicional declarado no script além do associado à chave primária.

### Inicialização do esquema

O Compose cria o banco `bd-apicontatos` na inicialização de um volume vazio. **A tabela precisa ser criada separadamente com o script SQL.**

O script está em `src/main/resources/scripts/schema.sql`, sem configuração de execução automática no Spring e sem montagem em `/docker-entrypoint-initdb.d` no Compose. A aplicação não usa Hibernate para gerar tabelas, e não há Flyway ou Liquibase configurado.

O script contém `CREATE TABLE` sem `IF NOT EXISTS`: execute-o uma vez por banco novo. Reexecutá-lo em um banco já preparado produz erro de tabela existente.

## Infraestrutura com Docker

O Compose inicia dois serviços. A aplicação Java é executada separadamente na máquina.

| Serviço | Imagem | Porta da máquina → contêiner | Persistência |
| --- | --- | --- | --- |
| `postgres` | `postgres:16` | `5435 → 5432` | `postgres_data:/var/lib/postgresql/data` |
| `pgadmin` | `dpage/pgadmin4:latest` | `5052 → 80` | `pgadmin_data:/var/lib/pgadmin` |

Os serviços compartilham a rede `contatos_network`, com driver `bridge`, e utilizam `restart: unless-stopped`.

O PostgreSQL é verificado com `pg_isready` a cada 10 segundos, com timeout de 5 segundos, 5 tentativas e período inicial de 30 segundos. O pgAdmin depende do PostgreSQL saudável e verifica `/misc/ping` a cada 30 segundos, com timeout de 10 segundos, 5 tentativas e período inicial de 60 segundos.

O health check do PostgreSQL verifica disponibilidade para conexão; ele não confirma que a tabela `contatos` foi criada.

### Acesso pelo pgAdmin

1. Abra [http://localhost:5052](http://localhost:5052).
2. Entre com `admin@software.com` e senha `software`.
3. Registre um servidor com nome de exibição livre, por exemplo, `API Contatos Local`.
4. Na aba de conexão, utilize os valores abaixo.

| Campo | Valor |
| --- | --- |
| Host name/address | `postgres` |
| Port | `5432` |
| Maintenance database | `bd-apicontatos` |
| Username | `software` |
| Password | `software` |

O pgAdmin está dentro da rede Docker e se conecta pelo nome do serviço `postgres`, na porta interna `5432`. A API Java e ferramentas executadas diretamente na máquina acessam `localhost:5435`.

## Como executar localmente

### 1. Preparar o ambiente

Tenha Git, JDK 21 e Docker com Compose disponíveis. O Maven Wrapper está incluído, dispensando uma instalação separada do Maven. A primeira execução precisa de acesso à internet para baixar a distribuição e as dependências.

```bash
git clone https://github.com/Safforcks/api-contatos.git
cd api-contatos
java -version
docker compose version
```

### 2. Iniciar a infraestrutura

```bash
docker compose up -d
docker compose ps
```

Aguarde o PostgreSQL ficar saudável antes de executar o script. Se necessário, acompanhe a inicialização:

```bash
docker compose logs postgres
```

### 3. Criar a tabela

Na raiz do repositório, em Bash:

```bash
docker compose exec -T postgres psql -U software -d bd-apicontatos -v ON_ERROR_STOP=1 < src/main/resources/scripts/schema.sql
```

No PowerShell:

```powershell
Get-Content -Raw .\src\main\resources\scripts\schema.sql | docker compose exec -T postgres psql -U software -d bd-apicontatos -v ON_ERROR_STOP=1
```

Também é possível abrir o Query Tool do pgAdmin, conectado ao banco `bd-apicontatos`, e executar o conteúdo do script.

Para verificar a estrutura criada:

```bash
docker compose exec postgres psql -U software -d bd-apicontatos -c "\d contatos"
```

### 4. Executar a API

Linux/macOS:

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

Windows/PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Como não há porta personalizada no `application.yaml`, a aplicação utiliza a porta padrão `8080`, desde que não seja sobrescrita pelo ambiente ou pelos argumentos de inicialização.

| Recurso | Endereço local padrão |
| --- | --- |
| Coleção de contatos | [http://localhost:8080/api/contatos](http://localhost:8080/api/contatos) |
| Swagger UI | [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html) |
| Especificação OpenAPI | [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs) |

### 5. Gerar e executar o JAR

Linux/macOS:

```bash
./mvnw clean package
java -jar target/api-contatos-0.0.1-SNAPSHOT.jar
```

Windows/PowerShell:

```powershell
.\mvnw.cmd clean package
java -jar target/api-contatos-0.0.1-SNAPSHOT.jar
```

### 6. Encerrar a execução

Use `Ctrl+C` no terminal da API e, para encerrar os serviços Docker:

```bash
docker compose down
```

Os volumes nomeados preservam os dados entre as execuções. A opção `docker compose down -v` remove esses volumes e apaga os dados persistidos do PostgreSQL e do pgAdmin; utilize-a somente quando quiser reiniciar o ambiente do zero.

## Documentação Swagger e OpenAPI

A dependência `springdoc-openapi-starter-webmvc-ui` está declarada no `pom.xml`. Ela disponibiliza uma interface para explorar e executar as operações HTTP e uma especificação OpenAPI para ferramentas clientes.

Na interface Swagger, abra uma operação, selecione **Try it out**, preencha os dados e execute a requisição. A API deve estar em execução e o banco preparado para que as operações de contatos funcionem.

Os corpos de cadastro e atualização são recebidos como `Map<String, String>`, sem DTOs ou anotações específicas de esquema. Por isso, consulte os exemplos deste README para os campos esperados; a documentação gerada pode representar esses corpos como mapas genéricos.

## Endpoints e exemplos

URL base local: `http://localhost:8080/api/contatos`.

| Método | Caminho | Entrada | Sucesso | Contato ausente/inativo |
| --- | --- | --- | --- | --- |
| `POST` | `/api/contatos` | JSON com nome, e-mail e telefone | `200` + mensagem de texto | Não se aplica. |
| `GET` | `/api/contatos` | Sem corpo | `200` + array JSON | Retorna `[]` se não houver contatos ativos. |
| `GET` | `/api/contatos/{idContato}` | ID no caminho | `200` + objeto JSON | `404` + mensagem de texto. |
| `PUT` | `/api/contatos` | JSON com ID e todos os campos editáveis | `200` + mensagem de texto | `404` + mensagem de texto. |
| `DELETE` | `/api/contatos/{idContato}` | ID no caminho | `200` + mensagem de texto | `404` + mensagem de texto. |

**A atualização é feita em `PUT /api/contatos`, com o ID no corpo.** Não há rota `PUT /api/contatos/{idContato}`.

Os comandos abaixo usam sintaxe Bash e dados fictícios. No PowerShell, você também pode testar pelo Swagger UI ou adaptar os exemplos com `Invoke-RestMethod`.

### Cadastrar um contato

```bash
curl -i -X POST http://localhost:8080/api/contatos \
  -H 'Content-Type: application/json' \
  -d '{"nome":"Ana Souza","email":"ana@example.com","telefone":"21999990000"}'
```

Corpo enviado:

```json
{
  "nome": "Ana Souza",
  "email": "ana@example.com",
  "telefone": "21999990000"
}
```

Resposta de sucesso: `200 OK`, com o corpo em texto:

```text
Contato cadastrado com sucesso.
```

O controller utiliza somente esses três campos. O ID, a data e o estado ativo são definidos pelo banco. A resposta atual não contém o contato criado, não retorna o ID e não inclui um cabeçalho `Location`.

### Listar os contatos ativos

```bash
curl -i http://localhost:8080/api/contatos
```

Exemplo ilustrativo de resposta `200 OK`:

```json
[
  {
    "idContato": 1,
    "nome": "Ana Souza",
    "email": "ana@example.com",
    "telefone": "21999990000"
  }
]
```

Use um ID retornado pela listagem nos próximos exemplos. O valor `1` é ilustrativo: identificadores gerados pelo banco podem ter lacunas.

### Consultar um contato pelo ID

```bash
curl -i http://localhost:8080/api/contatos/1
```

Exemplo ilustrativo de resposta `200 OK`:

```json
{
  "idContato": 1,
  "nome": "Ana Souza",
  "email": "ana@example.com",
  "telefone": "21999990000"
}
```

Se o contato não existir ou estiver inativo, retorna `404 Not Found`. O texto literal da implementação atual contém um erro de digitação:

```text
Contato não encotrado.
```

### Atualizar um contato

```bash
curl -i -X PUT http://localhost:8080/api/contatos \
  -H 'Content-Type: application/json' \
  -d '{"idContato":"1","nome":"Ana Souza Lima","email":"ana.lima@example.com","telefone":"21988880000"}'
```

Corpo enviado:

```json
{
  "idContato": "1",
  "nome": "Ana Souza Lima",
  "email": "ana.lima@example.com",
  "telefone": "21988880000"
}
```

O exemplo envia o ID como string porque a entrada é um `Map<String, String>`; o controller o converte com `Integer.valueOf`.

Resposta de sucesso: `200 OK` e `Contato atualizado com sucesso.`. Para um ID inexistente ou inativo, a resposta é `404 Not Found` e `Contato não encontrado para edição.`.

### Excluir logicamente um contato

```bash
curl -i -X DELETE http://localhost:8080/api/contatos/1
```

Resposta de sucesso: `200 OK` e `Contato excluído com sucesso.`. Para um ID inexistente ou já desativado, a resposta é `404 Not Found` e `Contato não encontrado para exclusão.`.

A operação mantém o registro no banco com `ativo = 0` e o retira das consultas da API.

## Respostas e tratamento de erros

| Situação | Comportamento atual |
| --- | --- |
| Consulta bem-sucedida | JSON: array na listagem ou objeto na consulta por ID. |
| Cadastro, atualização ou exclusão bem-sucedidos | Mensagem de texto, sempre com status `200`. |
| Contato inexistente ou inativo | `404` com texto definido pelo controller. |
| Exceção capturada ao acessar o banco | `500` com o conteúdo de `e.getMessage()`. |
| Entrada inválida antes de chegar ao SQL | Tratamento do Spring ou exceção sem padronização própria; depende do ponto da falha. |

O projeto não possui um formato JSON único para erros nem um tratador global de exceções. Não suponha que toda falha venha como `{"message":"..."}`.

A conversão de `idContato` no `PUT` acontece antes do bloco `try`: um ID ausente ou não numérico pode causar uma exceção fora do tratamento local. Restrições de banco violadas dentro do `try`, como um campo obrigatório ausente ou um valor maior que o limite, são devolvidas pelo controller como `500`, sem conversão para um erro de validação `400`.

Os textos derivados de exceções podem incluir detalhes internos do banco. A padronização e a sanitização dessas respostas são melhorias pendentes.

## Integração com o futuro front-end

O front-end será desenvolvido em **outro repositório** e consumirá a API por HTTP. Sua tecnologia e seu endereço ainda não foram definidos.

| Fluxo da interface | Operação do back-end |
| --- | --- |
| Exibir a agenda | `GET /api/contatos` |
| Abrir os dados de um contato ativo | `GET /api/contatos/{idContato}` |
| Salvar um novo contato | `POST /api/contatos` |
| Salvar a edição completa | `PUT /api/contatos`, incluindo `idContato` no JSON |
| Remover da agenda | `DELETE /api/contatos/{idContato}` |

### Contrato a considerar na interface

- Trate a listagem como um array, inclusive no caso vazio `[]`.
- Use o ID retornado pelas consultas para identificar cada contato.
- Mantenha o telefone como string e respeite os limites do banco nos formulários.
- Após cadastrar, atualizar ou excluir, consulte novamente a listagem para sincronizar a tela.
- O cadastro retorna uma mensagem; não tente obter `idContato` dessa resposta.
- Trate respostas de sucesso das consultas como JSON e as mensagens de escrita como texto.
- Para falhas, aceite corpos em texto e eventuais respostas padrão do Spring.
- Após a exclusão, o contato deixa de estar disponível nas consultas. Não há operação de desfazer implementada.
- Centralize a URL base da API na configuração do futuro front-end para facilitar a troca de ambiente.

A validação do formulário melhora a experiência, mas a API também precisará validar os dados para garantir as regras independentemente do cliente.

### Origens diferentes e CORS

Atualmente não há `@CrossOrigin` no controller nem configuração global de CORS no repositório.

Se a interface for servida em outra origem, como `http://localhost:3000`, será necessário configurar no back-end a origem permitida e os métodos utilizados, ou configurar um proxy no servidor de desenvolvimento do front-end.

Repositórios separados não obrigam o uso de origens diferentes em produção. Uma implantação pode expor a interface e encaminhar `/api` para o back-end sob a mesma origem.

### Exemplo de consumo com Fetch

O exemplo abaixo é uma referência para o futuro front-end. Ele pressupõe uma configuração de proxy que encaminhe `/api` para `http://localhost:8080`, ou uma implantação sob a mesma origem. Com uma URL absoluta de outra origem, configure CORS antes.

```javascript
const API_BASE = "/api/contatos";

async function requisitarContato(caminho = "", opcoes = {}) {
  const resposta = await fetch(API_BASE + caminho, opcoes);
  const texto = await resposta.text();

  if (!resposta.ok) {
    throw new Error(texto || `Falha HTTP ${resposta.status}`);
  }

  const tipo = resposta.headers.get("content-type") || "";
  return tipo.includes("json") && texto ? JSON.parse(texto) : texto;
}

async function listarContatos() {
  return requisitarContato();
}

async function cadastrarContato(contato) {
  return requisitarContato("", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      nome: contato.nome,
      email: contato.email,
      telefone: contato.telefone
    })
  });
}
```

Esse exemplo contempla a diferença entre JSON nas consultas e texto nas respostas de cadastro. A interface deverá apresentar mensagens legíveis, sem inserir o corpo de erros como HTML.

## Testes e verificação manual

O repositório contém um teste `contextLoads()` com `@SpringBootTest`. Ele verifica o carregamento do contexto, sem testar o CRUD, as restrições SQL ou os status HTTP.

Para executar os testes existentes:

```bash
./mvnw test
```

No Windows/PowerShell:

```powershell
.\mvnw.cmd test
```

Um teste de contexto aprovado não comprova a comunicação JDBC com o banco, pois as conexões são abertas quando as operações do repositório são chamadas.

### Roteiro manual sugerido

Com o banco preparado e a aplicação em execução:

1. Cadastre um contato com os exemplos desta documentação.
2. Liste os contatos e copie o ID do registro criado.
3. Consulte esse ID e confira os quatro campos públicos.
4. Atualize nome, e-mail e telefone e consulte novamente.
5. Exclua o registro e confirme que ele saiu da listagem.
6. Consulte, atualize e exclua novamente o mesmo ID; as operações devem retornar `404`.
7. No pgAdmin, execute a consulta abaixo e confirme que o registro permanece com `ativo = 0`.

```sql
SELECT idcontato, nome, email, telefone, datacadastro, ativo
FROM contatos
ORDER BY idcontato;
```

A consulta administrativa mostra também os campos internos e registros desativados; ela tem um propósito diferente dos endpoints públicos.

## Problemas comuns

| Sintoma | Causa provável | Como verificar ou resolver |
| --- | --- | --- |
| Conexão recusada em `localhost:5435` | PostgreSQL indisponível ou porta ocupada. | Verifique `docker compose ps`, os logs e a publicação da porta. |
| Erro `relation "contatos" does not exist` | A tabela ainda não foi criada ou foi criada em outro banco. | Execute o script em `bd-apicontatos` conforme as instruções. |
| Erro de tabela já existente ao executar o script | O esquema já foi criado. | Confira a tabela existente; não é necessário recriá-la a cada execução. |
| Falha de autenticação após mudar as credenciais no Compose | O volume já foi inicializado com outras credenciais. | Ajuste o usuário existente no banco; mudar as variáveis do Compose não reconfigura automaticamente os dados já persistidos. |
| pgAdmin não conecta usando `localhost:5435` | A conexão está sendo aberta de dentro do contêiner do pgAdmin. | Use host `postgres` e porta `5432` no cadastro do servidor. |
| API inicia, mas endpoints retornam `500` | A inicialização do Spring não exercita necessariamente as conexões JDBC. | Confira conexão, credenciais, nome do banco e existência da tabela. |
| Alterar `spring.datasource.url` não altera o destino da conexão | O código usa `DriverManager` com dados da factory. | Revise `ConnectionFactory.java`. |
| Navegador bloqueia o consumo em outra porta | Ausência de configuração de CORS para a origem da interface. | Configure a origem no back-end ou utilize um proxy no front-end. |
| Erro ao converter resposta para JSON no front-end | A operação devolveu mensagem de texto. | Use `response.text()` nas mensagens ou trate o `Content-Type`. |
| Contato desapareceu após a exclusão | Exclusão lógica funcionando. | Consulte o banco e verifique `ativo = 0`. |
| Falha no download do Maven ou na resolução das dependências | Falta de acesso aos repositórios ou configuração local de rede. | Confira o erro do Wrapper, a conexão e a distribuição declarada em `.mvn/wrapper/maven-wrapper.properties`. |

## Limitações e próximos passos

As funcionalidades abaixo são **propostas de evolução**, ainda não implementadas:

- [ ] Desenvolver o front-end em repositório próprio e adicionar o link aqui quando ele existir.
- [ ] Definir a integração entre os ambientes e configurar CORS ou proxy.
- [ ] Substituir os mapas de entrada por DTOs com validações de campos e limites.
- [ ] Definir regras de formato e normalização de e-mail e telefone.
- [ ] Decidir se e-mail ou telefone devem ser únicos e, se necessário, implementar as restrições.
- [ ] Criar tratamento global de exceções, com respostas consistentes e sem detalhes internos.
- [ ] Externalizar credenciais e parâmetros de conexão.
- [ ] Avaliar `DataSource` com pool e injeção de dependências.
- [ ] Separar regras de negócio em uma camada de serviço conforme a complexidade crescer.
- [ ] Automatizar a evolução do esquema com migrações versionadas.
- [ ] Implementar testes de integração do repositório e testes HTTP do CRUD.
- [ ] Definir ordenação, filtros e paginação para agendas maiores.
- [ ] Detalhar os esquemas e exemplos da documentação OpenAPI.
- [ ] Avaliar retorno `201 Created` com o identificador no cadastro e revisar a padronização dos status.
- [ ] Definir autenticação e autorização caso a aplicação passe a trabalhar com agendas privadas por usuário.

O contrato atual, incluindo status `200` no cadastro, entrada do `PUT` e respostas em texto, continua sendo o comportamento a considerar ao integrar um cliente. Mudanças nesse contrato devem ser coordenadas com o futuro front-end.

## Imagem do projeto

Imagem que já fazia parte do README original:

![Imagem do projeto](https://github.com/user-attachments/assets/bbefeaa5-4587-49f5-9209-0bd67b084eb2)

## Fontes e referências

### Implementação deste repositório

As regras, rotas e configurações descritas acima foram extraídas dos arquivos do próprio projeto:

- [Controller e contrato HTTP](src/main/java/br/com/software/api_contatos/controller/ContatoController.java).
- [SQL das operações e exclusão lógica](src/main/java/br/com/software/api_contatos/repositories/ContatoRepository.java).
- [Modelo e campos expostos no JSON](src/main/java/br/com/software/api_contatos/entities/Contato.java).
- [Conexão JDBC](src/main/java/br/com/software/api_contatos/factories/ConnectionFactory.java).
- [Esquema SQL](src/main/resources/scripts/schema.sql).
- [Infraestrutura Docker](docker-compose.yml).
- [Dependências e versões](pom.xml).
- [Configuração do Maven Wrapper](.mvn/wrapper/maven-wrapper.properties).

### Documentação oficial para aprofundamento

- [Spring Boot — servidor web e configuração da porta](https://docs.spring.io/spring-boot/how-to/webserver.html).
- [Spring Boot — inicialização de banco de dados](https://docs.spring.io/spring-boot/how-to/data-initialization.html).
- [Spring Framework — CORS no Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html).
- [springdoc-openapi — Swagger UI e OpenAPI](https://springdoc.org/).
- [PostgreSQL 16 — restrições de integridade](https://www.postgresql.org/docs/16/ddl-constraints.html).
- [PostgreSQL 16 — identificadores SQL](https://www.postgresql.org/docs/16/sql-syntax-lexical.html).
- [Imagem oficial PostgreSQL — configuração e inicialização dos volumes](https://hub.docker.com/_/postgres).
- [Docker Compose — ordem de inicialização e health checks](https://docs.docker.com/compose/how-tos/startup-order/).
- [Apache Maven — Maven Wrapper](https://maven.apache.org/tools/wrapper/).
