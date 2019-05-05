Projeto que demonstra como construir nas nuvens um conjunto de aplicações baseadas em arquitetura de micro serviços, utilizando o framework Spring! 

![Arquitetura do Projeto](https://github.com/wwenceslau/spring-cloud/blob/master/docs/Spring%20Cloud.png)

# Spring Cloud Config

O Spring Cloud Config fornece suporte do lado do servidor e do lado do cliente para configuração externalizada em um sistema distribuído. Com o Config Server, você tem um local central para gerenciar propriedades externas para aplicativos em todos os ambientes.
**by Pivotal Software**


No nosso exemplo estamos utilizando o **Spring Starter Project** para compor o projeto de construção do servidor de configurações na nuvem. Após informar todas as características do projeto como `nome, grupo, versão da aplicação, versão do java, etc.`, selecionamos apenas o **`Actuator`** e **`Config Server`**, como as dependências necessárias.

![Project Dependencies](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-project-dependencies.png)

Finalizando o processo de criação, temos a estrutura do projeto criada pelo Spring Starter.
 
![Project Structure](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-project-structure.png)

Como na criação do projeto definimos o **`Maven`** como o tipo do projeto, é criado o arquivo **POM** que possui as informações básicas, bem como as diretivas de como o artefato final deste projeto deve ser construído.

Abordaremos apenas configurações específicas do projeto. Para maiores informações sobre o maven e o pom, consulte a documentação oficial [aqui](http://maven.apache.org/guides/).

![Config Server Pom](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-pom.png)

Por ser um projeto spring-boot existe uma série de configurações que são previamente feitas, fazendo com que se atenha apenas com a implementação do produto. Todas as configurações impostas pelo Spring Boot podem ser sobrepostas estendendo a classe que a implementa ou em casos mais simples usando o `application.yml`.

Na declaração de dependências, temos:
* **spring-boot-starter-actuator:** Se trata de um sub projeto do Spring Boot. Ele adiciona vários serviços de qualidade de produção à sua aplicação com pouco esforço, como o _/health_ e /Infor por exemplo.
* **spring-cloud-config-server:** Se trata da dependência principal que irá transformar o MicroService em um Servidor de Configuração sem muito esforço adicional, apenas algumas configurações no `application.yml`.
* **spring-boot-starter-test:** Por último, temos a dependência de testes do Spring. Ela torna nosso projeto apto para a implementação de testes unitários, de API, integração, carga entre diversos outros.

Os próximos artefatos importantes para o projeto são, o arquivo `application.yml` e o `bootstrap.yml`.

![Application yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-application-yml.png)

* **application.yml:** Por padrão o arquivo originalmente criado pelo spring starter vem com o nome application.properties, que renomeamos para application.yml. Neste arquivo são declaradas as configurações que serão substituídas no starter do Spring boot e serão usadas no projeto.
Como estamos criando o servidor de configurações no ambiente, este é o único projeto que terá este arquivo definido na sua pasta de recursos (src/main/resources).

Aqui definimos que:
1. O servidor irá rodar na `porta 8760`;
2. O caminho onde serão armazenados e disponibilizados os arquivos de configurações centralizados. O `file:///+path`, informa o local de armazenamento dos arquivos de configurações.
3. Definimos como os arquivos serão armazenados. O `native`, informa que será usada uma pasta local no ambiente do próprio servidor. Existem outras possibilidades de armazenamento, como um repositório GIT. Para mais detalhes consulte a documentação oficial [aqui.](https://cloud.spring.io/spring-cloud-static/Greenwich.RELEASE/single/spring-cloud.html#_environment_repository) 

![Bootstrap yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-bootstrap-yml.png)

* **bootstrap.yml:** Esse arquivo deve ser criado, pois não vem por padrão do spring starter e é usado para realizar algumas configurações de inicialização do nosso parent, como o nome da aplicação no ecossistema do Spring Cloud e a conexão com um Servidor de Configuração. Todos os projetos que por definição forem utilizar os recursos do servidor de configurações na nuvem, devem ter esse arquivo definido.

### ConfigServerApplication

![Config Server Application](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-application.png)

Para o projeto ser um servidor de configurações, apenas a classe **ConfigServerApplication.java** é necessária e é criada automaticamente pelo `maven`. Nesta classe já vem por padrão a anotação `**@SpringBootApplication**` e precisa ser declarada apenas a anotação `**@EnableConfigserver**` para que as funcionalidades padrões para servidor de configurações fiquem ativas. 

![default](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-default.png)

Ao executar o micro serviço na nuvem, pode ser acessada a url **http://localhost:8760/config-server/default** e verificar se o serviço está ativo e suas configurações. Aqui temos o `nome` do micro serviço, a `versão`, o `caminho` onde os arquivos de configurações ficam disponíveis na rede ou na nuvem, etc..



# Spring Cloud Discovery

O Spring Cloud Discovery é um dos princípios fundamentais de uma arquitetura baseada em micros serviço. Tentar configurar manualmente cada cliente ou alguma forma de convenção pode ser difícil de fazer e pode ser frágil. Eureka é o Netflix Service Discovery Server. O servidor pode ser configurado e implementado para estar altamente disponível, com cada servidor replicando o estado sobre os serviços registrados para os outros.
**by Pivotal Software**

Para compor o projeto de construção do servidor de descoberta na nuvem, informamos todas as características do projeto como `nome, grupo, versão da aplicação, versão do java, etc.`, selecionamos apenas o **`Actuator`** e **`Config Client`** e o **`Eureka Server`**, como as dependências necessárias.

![Discovery Server Project Dependencies](https://github.com/wwenceslau/spring-cloud/blob/master/docs/discovery-server-project-dependencies.png)

Finalizando o processo de criação, temos a estrutura do projeto criada pelo Spring Starter.

![Discovery Server Prolect Structure](https://github.com/wwenceslau/spring-cloud/blob/master/docs/discovery-server-project-structure.png)

O arquivo **POM** do servidor de descoberta possui as informações básicas, bem como as diretivas de como o artefato final deste projeto deve ser construído.

![Discovery Server Pom](https://github.com/wwenceslau/spring-cloud/blob/master/docs/discovery-server-pom.png)

Na declaração de dependências, temos:
* **spring-boot-starter-actuator:** Se trata de um sub projeto do Spring Boot. Ele adiciona vários serviços de qualidade de produção à sua aplicação com pouco esforço, como o _/health_ e /Infor por exemplo.
* **spring-cloud-starter-config:** Se trata da dependência que o Spring fornece para que a conexão com esse servidor de configurações seja simples, somente configurando no arquivo `bootstrap.yml` qual o host do Config Server.
* **spring-cloud-starter-netflix-eureka-server:** Se trata da dependência principal que irá transformar o MicroService em um Servidor de descoberta sem muito esforço adicional, apenas algumas configurações no `discovery-server.yml`.
* **spring-boot-starter-test:** Por último, temos a dependência de testes do Spring. Ela torna nosso projeto apto para a implementação de testes unitários, de API, integração, carga entre diversos outros.

Os próximos artefatos importantes para o projeto são, o arquivo `discovery-server.yml` e o `bootstrap.yml`.

![Discovery Server Bootstrap yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/discovery-server-bootstrap-yml.png)

* **bootstrap.yml:** O arquivo que contém a configuração para o nome do micro serviço e a url para o local onde os arquivos de configurações estão disponibilizados pelo servidor de configurações. Todos os projetos que usam a configuração centralizada, devem configurar esse aquivo.

![Discovery Server yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/discovery-server-yml.png)

* **discovery-server.yml:** O arquivo que serve para configurar os parâmetros necessários que serão substituídos no starter do Spring boot e serão usadas no projeto.

Aqui definimos que:
1. O servidor irá rodar na `porta 8761`;
2. Host onde o será iniciado o servidor do Eureka.
3. Definimos que mesmo sendo um servidor de descoberta, ele deve se auto registrar.
4. Os clientes do Eureka obtêm as informações de registro do servidor e as armazenam no local. Depois disso, os clientes usam essa informação para encontrar outros serviços. Como essa aplicação é o próprio Servidor do Eureka, desabilitamos esta busca.
5. Como o servidor de descoberta se auto registrará, informamos a localização do servidor Eureka.

### DiscoveryServerApplication

![Discovery Server Application](https://github.com/wwenceslau/spring-cloud/blob/master/docs/discovery-server-application-new.png)

Para o projeto ser um servidor de descoberta, apenas a classe **DiscoveryServerApplication.java** é necessária e é criada automaticamente pelo `maven`. Nesta classe já vem por padrão a anotação `**@SpringBootApplication**` e precisa ser declarada a anotação `**@EnableEurekaServer**` para que as funcionalidades padrões para servidor de descoberta fiquem ativas. Declaramos também a anotação `**@RefreshScope**` para que o servidor de descoberta localize e utilize as suas configurações no servidor de configurações.

![Eureka Server](https://github.com/wwenceslau/spring-cloud/blob/master/docs/EurekaDashBoard.png)

Ao executar o micro serviço na nuvem, pode ser acessada a url **http://localhost:8761** e verificar se o serviço está ativo e auto registrado. O dashboard do servidor de descoberta será aberto no navegador.



# Spring Cloud Security

O Spring Cloud Security oferece um conjunto de primitivos para criar aplicativos e serviços seguros com o mínimo de problemas. Um modelo declarativo que pode ser fortemente configurado externamente (ou centralmente) presta-se à implementação de grandes sistemas de componentes remotos cooperativos, geralmente com um serviço central de gerenciamento de identidades. Com base no Spring Boot e no Spring Security OAuth2, podemos criar rapidamente sistemas que implementam padrões comuns, como logon único, relé de token e troca de tokens. 
**by Pivotal Software**

Para compor o projeto de construção do servidor de autorização e autenticação na nuvem, informamos todas as características do projeto como `nome`, `grupo`, `versão da aplicação`, `versão do java`, `etc.`, selecionamos apenas o **`Actuator`**,  **`Config Client`**, **`Eureka Discovery`**, **`Cloud OAuth2`**, **`JPA`** e **`MySql`**, como as dependências necessárias.

![Auth Server Project Dependencies](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-project-dependencies.png)

Finalizando o processo de criação, temos a estrutura do projeto criada pelo Spring Starter.

![Auth Server Project Structure](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-project-structure.png)

O arquivo POM do servidor de segurança possui as informações básicas, bem como as diretivas de como o artefato final deste projeto deve ser construído.

![Auth Server Pom](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-pom.png)

Na declaração de dependências, temos:

* **spring-boot-starter-actuator:** Se trata de um sub projeto do Spring Boot. Ele adiciona vários serviços de qualidade de produção à sua aplicação com pouco esforço, como o `/health` e `/Infor` por exemplo.
* **spring-cloud-starter-config:** Se trata da dependência que o Spring fornece para que a conexão com esse servidor de configurações seja simples, somente configurando no arquivo `bootstrap.yml` qual o host do Config Server.
* **spring-cloud-starter-eureka:** Se trata da dependência que o Spring fornece para que os micro serviços possam se registrar no servidor de descoberta e disponibilizar seus recursos de forma fácil através de um endpoint apenas.
* **spring-cloud-starter-oauth2:** Se trata da dependência principal que irá transformar o MicroService em um Servidor de segurança (Autorização e Autenticação) sem muito esforço adicional, apenas algumas configurações no `auth-server.yml`.
* **spring-boot-starter-data-jpa:** Se trata da dependência que o Spring fornece para trabalhar com nossa camada de persistência. Ela já fornece tudo que precisamos como por exemplo: `spring-data-jpa`, `spring-orm` e o `hibernate`.
* **mysql-connector-java:** Se trata da dependência para o driver `JDBC do MySql` (Banco de Dados que vamos utilizar).
* **spring-boot-starter-test:** Por último, temos a dependência de testes do Spring. Ela torna nosso projeto apto para a implementação de testes unitários, de API, integração, carga entre diversos outros.

Os próximos artefatos importantes para o projeto são, o arquivo `auth-server.yml` e o `bootstrap.yml`.

![Auth Server Bootstrap yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-bootstrap-yml.png)

* **bootstrap.yml:** O arquivo que contém a configuração para o nome do micro serviço e a url para o local onde os arquivos de configurações estão disponibilizados pelo servidor de configurações. Todos os projetos que usam a configuração centralizada, devem configurar esse aquivo.

![Auth Server yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-yml.png)

* **auth-server.yml:** O arquivo que serve para configurar os parâmetros necessários que serão substituídos no starter do Spring boot e serão usadas no projeto.

Aqui definimos que:

1. O servidor irá rodar na porta 8762;
2. Host e a porta onde está localizado o servidor do Eureka.
3. Definimos que o servidor de segurança deve se registrar no servidor de descoberta.
4. Os clientes Eureka buscam as informações do registro do servidor e armazenam-no localmente. Depois disso, os clientes usam essa informação para encontrar outros serviços. O servidor de segurança é um cliente Eureka mas comumente não tem interação com outros serviços na nuvem, desativamos essa propriedade fetchRegistry.
5. Informamos o caminho completo para localização do servidor Eureka no DefaultZone.
6. Informamos as configurações de segurança para o servidor:
* **access-token-validity-seconds:** Tempo, em segundos, de validade do token de acesso.
* **authorized-grant-types:** Qual o tipo do pedido de concessão de acesso. Se o Client vai solicitar um token utilizando usuário e senha.
* **client-id:** Identificador único que será usado pelo Client para solicitar concessão de acesso.
* **client-secret:** Uma senha usada em conjunto com o client-id como autenticação básica do client que está tentando obter um token de acesso.
* **resource-ids:** Identificador dos recursos disponíveis, se especificado aqui também deve ser especificado no servidor de recursos.
* **scope:** Os escopos que o Client terá acesso.
7. Configurações para acesso ao banco de dados:
* **spring.datasource.data:** Um arquivo .sql que será executado na inicialização da aplicação, ele será executado após a propriedade schema.
* **spring.datasource.driver-class-name:** Classe do driver JDBC.
* **spring.datasource.password:** Senha de acesso ao banco de dados.
* **spring.datasource.platform:** Plataforma de persistência.
* **spring.datasource.schema:** Arquivo com a estrutura do banco de dados. Como as classes que mapeiam os dados de segurança então nas bibliotecas do Spring, elas não são criadas automaticamente pelo JPA.
* **spring.datasource.url:** Url de acesso ao banco de dados.
* **spring.datasource.username:** Usuário de acesso ao banco de dados.
* **spring.datasource.jpa.database-platform:** Classe que possui a implementação que possibilita a geração SQL para a plataforma de persistência especificada, para que todo o SQL gerado pelo JPA seja compatível com o banco de dados escolhido.
* **spring.datasource.jpa.generate-ddl:** Informar se durante a inicialização será necessário gerar as estruturas do banco de dados com base nas anotações JPA.
* **spring.datasource.jpa.hibernate.ddl-auto:** Caso a propriedade generate-ddl esteja marcada como true, aqui deverá ser informada qual a política de geração do schema do banco de dados.
* **spring.datasource.jpa.hibernate.show-sql:** Se habilitada, será gerado um log com o sql gerado pelo JPA. Use somente em Homologação.

### AuthServerApplication

![Auth Server Application](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-application.png)

Para o projeto ser um servidor de segurança (Autorização e autenticação), a classe **AuthServerApplication.java** é criada automaticamente pelo maven e outras como `AuthorizationServerConfiguration.java`, `ResourceServerConfiguration.java`, `CorsFilterConfiguration.java` e `WebSecurityConfig.java`, que precisamos definir para especificar as configurações necessárias. Na classe principal da aplicação Spring boot já vem por padrão a anotação @SpringBootApplication e precisa ser declarada a anotação @EnableEurekaClient para que as funcionalidades padrões para registro no servidor de descoberta também fiquem ativas. Por fim, declaramos a anotação @RefreshScope para que o servidor de proxy localize e utilize as suas configurações no servidor de configurações.

### Estrutura completa do projeto:

![Auth Server Class](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-java-class.png)

### AuthorizationServerConfiguration

![Auth Server Authorization Class](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-authorization-server-class.png)

Na classe **AuthorizationServerConfiguration.java** vimos a anotação `@Configuration` que informa ao Spring boot que essa classe é uma classe de configuração e que deverá ser instanciada na inicialização da aplicação. Precisa ser declarada também a anotação` @EnableAuthorizationServer` para que as funcionalidades padrões do servidor de autorização **OAuth2 **fiquem ativas, disponibilizando um `AuthorizationEndpoint` e um `TokenEndpoint`.

### ResourceServerConfiguration

![Auth Server Resource Class](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-resource-server-class.png)

Na classe **ResourceServerConfiguration.java** definimos a anotação `@EnableResourceServer` que habilita um `FilterSpring Security` que autentica as requisições com base no token OAuth2 disponibilizado ao cliente. Temos um método configure que restringe as requisições com base nos escopos disponíveis.

Para ter acesso a todos os fontes relacionados ao projeto, acessem o repositório no [GitHub.](https://github.com/wwenceslau/spring-cloud)

Para saber mais sobre Spring Cloud Security acessem o [link.](https://spring.io/projects/spring-cloud-security)

### Teste do servidor de segurança

Utilizaremos o **Postman** como ferramenta de testes dos recursos dos micro serviços para o projeto.

![Auth Server Postman Teste 1](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-posrtman-teste1.png)

Para a solicitação do token pelo cliente ao servidor, algumas regras devem ser respeitadas, como:
1. O cliente deverá estar registrado no servidor de autorização e deve enviar o `client-id` e o `client-secret` que configuramos no arquivo `auth-server.yml` codificado no formato **Base64**, respeitando o padrão **`id:secret`**, separados por dois pontos.
2. Precisará enviar como `query params` (parâmetros passados após o sinal '?' na url do recurso), os valores para o `grant_type = password`, para o `username `e `password`, o nome de usuário e senha cadastrados na base de dados do OAuth2, respectivamente. Para ter acesso aos scripts sql (ddl e mdl) para a base OAuth2 do projeto, acessem o repositório no [GitHub.](https://github.com/wwenceslau/spring-cloud)
3. O `HTTP Method` como **POST**.
4. O `Content-type` como **application/json**.

Como resultado o OAuth2 envia uma resposta padrão no formato **JSON**:

* **access_token:** O token de acesso que o cliente irá utilizar para solicitar acesso aos recursos protegidos dos micro serviços.
* **token_type:** O tipo de token que o cliente deverá enviar no cabeçalho das requisições para os recursos.
* **refresh_token:** A cada interação entre cliente e o servidor de recurso esse token pode ser utilizado para renovar o token sendo utilizado atualmente. Isso evita que o token expire enquanto o usuário ainda está interagindo com o site.
* **expire_in:** O tempo de validade do token, em segundos.
* **scope:** O escopo de permissão que o token terá para acessar os recursos.


![Auth Server Postman Teste 2](https://github.com/wwenceslau/spring-cloud/blob/master/docs/auth-server-posrtman-teste2.png)

Com o token recebido, acessamos os recursos protegidos do micro serviço Order, para verificar se o mesmo estava em execução.
 


# Spring Cloud Routing and Filtering

A Spring Cloud criou um proxy Zuul incorporado para facilitar o desenvolvimento de um caso de uso comum em que um aplicativo de UI deseja fazer chamadas de proxy para um ou mais serviços de backend. Esse recurso é útil para uma interface de usuário fazer proxy para os serviços de backend, evitando a necessidade de gerenciar as preocupações de CORS e autenticação de forma independente para todos os backends.
**by Pivotal Software**

Para compor o projeto de construção do servidor de proxy na nuvem, informamos todas as características do projeto como `nome`, `grupo`, `versão da aplicação,` `versão do java`, etc., selecionamos apenas o **`Actuator`**, **`Config Client`**, **`Eureka Discovery`** e **`Zuul`**, como as dependências necessárias.

![Gateway Server Project Dependencies](https://github.com/wwenceslau/spring-cloud/blob/master/docs/gateway-server-project-dependencies.png)

Finalizando o processo de criação, temos a estrutura do projeto criada pelo **Spring Starter**.

![Gateway Server Project Structure](https://github.com/wwenceslau/spring-cloud/blob/master/docs/gateway-server-project-structure.png)

O arquivo **POM** do servidor de proxy possui as informações básicas, bem como as diretivas de como o artefato final deste projeto deve ser construído.

![Gateway Server Pom](https://github.com/wwenceslau/spring-cloud/blob/master/docs/gateway-server-pom.png)

Na declaração de dependências, temos:

* **spring-boot-starter-actuator:** Se trata de um sub projeto do Spring Boot. Ele adiciona vários serviços de qualidade de produção à sua aplicação com pouco esforço, como o `/health` e `/Infor` por exemplo.
* **spring-cloud-starter-config:** Se trata da dependência que o Spring fornece para que a conexão com esse servidor de configurações seja simples, somente configurando no arquivo `bootstrap.yml` qual o host do Config Server.
* **spring-cloud-starter-netflix-eureka-client:** Se trata da dependência que o Spring fornece para que os micro serviços possam se registrar no servidor de descoberta e disponibilizar seus recursos de forma fácil através de um endpoint apenas.
* **spring-cloud-starter-netfix-zuul:** Se trata da dependência principal que irá transformar o MicroService em um Servidor de proxy sem muito esforço adicional, apenas algumas configurações no `gateway-server.yml`.
* **spring-boot-starter-test:** Por último, temos a dependência de testes do Spring. Ela torna nosso projeto apto para a implementação de testes unitários, de API, integração, carga entre diversos outros.

Os próximos artefatos importantes para o projeto são, o arquivo `gateway-server.yml` e o `bootstrap.yml`.

![Gateway Server Bootstrap yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/gateway-server-bootstrap-yml.png)

* **bootstrap.yml:** O arquivo que contém a configuração para o nome do micro serviço e a url para o local onde os arquivos de configurações estão disponibilizados pelo servidor de configurações. Todos os projetos que usam a configuração centralizada, devem configurar esse aquivo.

![Gateway Server yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/gateway-server-yml.png)

* **gateway-server.yml:** O arquivo que serve para configurar os parâmetros necessários que serão substituídos no starter do Spring boot e serão usadas no projeto.

Aqui definimos que:

1. O servidor irá rodar na porta 8763;
2. Host e a porta onde está localizado o servidor do Eureka.
3. Definimos que o servidor de proxy deve se registrar no servidor de descoberta.
4. Os clientes Eureka buscam as informações do registro do servidor e armazenam-no localmente. Depois disso, os clientes usam essa informação para encontrar outros serviços. Como o servidor de proxy é um cliente Eureka, ativamos essa propriedade `fetchRegistry`.
5. Informamos o caminho completo para localização do servidor Eureka no `DefaultZone`.
6. Os cabeçalhos sensíveis são eliminados dos pedidos `zuulproxy `para cima e para baixo e são definidos como `Cookie,Set-Cookie,Authorization` por padrão. Como os cabeçalhos sensíveis são configuráveis ​​apenas por rota e não globalmente, o Proxy Zuul retira os cabeçalhos Authorization, o que significa que temos que definir manualmente as rotas para definir sensitiveHeaders=Cookie,Set-Cookie em cada.
7. Definimos o número máximo de conexões totais que o proxy pode manter aberto para os back-ends em `zuul.host.max-total-connections`.
8. Definimos o número máximo de conexões que podem ser usadas por uma única rota em `zuul.host.max-per-route-connections`.
9. Definimos o uso de Eureka com Ribbon em `ribbon.eureka.enabled=true`.

### GatewayServerApplication

![Gateway Server Application](https://github.com/wwenceslau/spring-cloud/blob/master/docs/gateway-server-application.png)

Para o projeto ser um servidor de proxy, apenas a classe **GatewayServerApplication.java** é necessária e é criada automaticamente pelo `maven`. Nesta classe já vem por padrão a anotação `@SpringBootApplication` e precisa ser declarada a anotação `@EnableZuulProxy` para que as funcionalidades padrões do servidor de proxy fiquem ativas, da mesma forma declaramos a anotação `@EnableEurekaClient` para que as funcionalidades padrões para registro no servidor de descoberta também fiquem ativas. Por fim, declaramos a anotação `@RefreshScope` para que o servidor de proxy localize e utilize as suas configurações no servidor de configurações.

### SimpleFilter

![Gateway Server Prefilter](https://github.com/wwenceslau/spring-cloud/blob/master/docs/gateway-server-prefilter-zuul.png)

Existem vários filtros Zuul disponíveis e também podemos criar nosso próprio personalizado:

Este filtro simples estende da classe abstrata `ZuulFilter` e apenas adiciona o cabeçalho chamado `"Authorization"` à solicitação, para que o token obtido no servidor de autorização e enviado no contexto da requisição, seja repassado ao micro serviço que foi solicitado, onde será usado no processo de validação de acesso ao recurso. Além disso, faz o log das informações no console da IDE - mas, é claro, os filtros podem ficar tão complexos quanto se precisar aumentar nossas solicitações aqui.


Para ter acesso a todos os fontes relacionados ao projeto, acessem o repositório no [GitHub.](https://github.com/wwenceslau/spring-cloud)

### Referências:

**Spring Cloud:** [https://spring.io/projects/spring-cloud](https://spring.io/projects/spring-cloud)

**JWT:** [https://jwt.io/introduction/](https://jwt.io/introduction/)

**NetFlix OSS:** [https://github.com/Netflix](https://github.com/Netflix)

**OAuth Authorization Framework:** [https://tools.ietf.org/html/rfc6749](https://tools.ietf.org/html/rfc6749)
