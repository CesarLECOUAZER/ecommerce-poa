# Projet POA : Application e-commerce microservices
Tiré du projet [Github suivant](https://github.com/benwilcock/spring-cloud-stream-demo)

## Objectif
L'objectif de ce projet est de voir une implémentation basique d'un site d'e-commerce sous Spring, à l'instar de la solution proposée dans l'article traitant l'entreprise otto.de pour son propre site.

[Lien de l'article](https://people.cs.pitt.edu/~chang/231/y20/ZhuBG.pdf)

## Utilisation
- Lancement de l'orchestrateur

-> Met en lien les différents microservices à l'aide d'une API ou Kafka/RabbitMQ
```bash
./start_servers.sh
```

-> Les applications communiquent à travers l'instance Kafka créée (serveur central). 
Le JavaBean Spring Cloud permet de simplifier la création de canaux entre les applications ( @StreamListener("nom") )

- Lancement de loansource/loancheck
  
Applications Publish / Subscribe
```bash
./loansource/mvnw clean package spring-boot:run -DskipTests=true -Pkafka
```
-> Publie des informations sur le canal Kafka

```bash
./loancheck/mvnw clean package spring-boot:run -DskipTests=true -Pkafka
```
-> Ecoute les informations sur le canal Kafka et les traite

# Extrait de la doc. du projet initial
## Pre-requisites

These event driven applications are built on: [Spring Boot][boot], [Spring Cloud Stream][stream], [Maven][maven], and [Java 8][java].

This server-side runs on [Docker for Mac][docker] and includes: [Kafka][kafka], [Zookeeper][zookeeper], [RabbitMQ][rabbit], and [KafDrop][kafdrop] (image by by Obsidian Dynamics).

[recipe]: https://benwilcock.github.io/spring-cloud-stream-demo/
[stream-docs]: https://docs.spring.io/spring-cloud-stream/docs/current/reference/htmlsingle/
[boot]: https://spring.io/projects/spring-boot
[stream]: https://spring.io/projects/spring-cloud-stream
[maven]: https://maven.apache.org/
[java]: https://adoptopenjdk.net/
[docker]: https://www.docker.com/
[kafka]: https://kafka.apache.org/
[zookeeper]: https://zookeeper.apache.org/
[rabbit]: https://www.rabbitmq.com/
[kafdrop]: https://hub.docker.com/r/obsidiandynamics/kafdrop
