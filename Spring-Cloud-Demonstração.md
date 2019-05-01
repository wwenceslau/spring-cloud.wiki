Projeto que demonstra como construir nas nuvens um conjunto de aplicações baseadas em arquitetura de micro serviços, utilizando o framework Spring! 

![Arquitetura do Projeto](https://github.com/wwenceslau/spring-cloud/blob/master/docs/Spring%20Cloud.png)

# Spring Cloud Config

O Spring Cloud Config fornece suporte do lado do servidor e do lado do cliente para configuração externalizada em um sistema distribuído. Com o Config Server, você tem um local central para gerenciar propriedades externas para aplicativos em todos os ambientes.
**by Pivotal Software**

No nosso exemplo estamos utilizando o Spring Start Project para compor o projeto de construção do servidor de configurações na nuvem. Selecionamos apenas o Actuator e Config Server, como as dependências necessárias.  
![Project Dependencies](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-project-dependencies.png)

![Project Structure](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-project-structure.png)

![Config Server Pom](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-pom.png)

![Application yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-application-yml.png)

![Bootstrap yml](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-bootstrap-yml.png)

![Config Server Application](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-application.png)

![default](https://github.com/wwenceslau/spring-cloud/blob/master/docs/config-server-default.png)




# Spring Cloud Discovery

O Spring Cloud Discovery é um dos princípios fundamentais de uma arquitetura baseada em micros serviço. Tentar configurar manualmente cada cliente ou alguma forma de convenção pode ser difícil de fazer e pode ser frágil. Eureka é o Netflix Service Discovery Server. O servidor pode ser configurado e implementado para estar altamente disponível, com cada servidor replicando o estado sobre os serviços registrados para os outros.
**by Pivotal Software**

![Eureka Server](https://github.com/wwenceslau/spring-cloud/blob/master/docs/EurekaDashBoard.png)



# Spring Cloud Security

O Spring Cloud Security oferece um conjunto de primitivos para criar aplicativos e serviços seguros com o mínimo de problemas. Um modelo declarativo que pode ser fortemente configurado externamente (ou centralmente) presta-se à implementação de grandes sistemas de componentes remotos cooperativos, geralmente com um serviço central de gerenciamento de identidades.
**by Pivotal Software**


# Spring Cloud Routing and Filtering

A Spring Cloud criou um proxy Zuul incorporado para facilitar o desenvolvimento de um caso de uso comum em que um aplicativo de UI deseja fazer chamadas de proxy para um ou mais serviços de backend. Esse recurso é útil para uma interface de usuário fazer proxy para os serviços de backend, evitando a necessidade de gerenciar as preocupações de CORS e autenticação de forma independente para todos os backends.
**by Pivotal Software**