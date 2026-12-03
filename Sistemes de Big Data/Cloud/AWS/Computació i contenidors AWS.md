# Computació i contenidors AWS

## Computacio
- Amazon EC2: màquines virtuals de mida ajustable en minuts. Amb EC2 Auto Scaling s'afegeixen o treuen instàncies segons les regles.
- Elastic Beanstalk: Desplega i escala aplicacions web Java, PHP, Python... sobre Apache, Nginx o IIS.
- AWS Lambda: Executa codi sense servidors. Només pagues el temps d'execució.

## Contenidors
Al cloud en té més sentit utilitzar Kubernetes més que Docker.
- Amazon ECS: Orquestració de contenidors Docker a gran escala.
- AWS Fargate: Motor per a ECS i EKS sense servidors ni clústers a gestionar.
- Amazon ECR: Registre privat d'imatges de contenidors.
- Amazon EKS: Kubernetes gestionat dins d'AWS.