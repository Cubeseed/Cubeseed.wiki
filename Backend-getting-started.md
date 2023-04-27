For now I won't link tutorials as I am not familiarized with most of the tech stack, so I prefer that we don't necessarily do the same things as introduction which might lead to some different approaches & hopefully better understanding.

So far as a backend we are thinking of microservices providing a RESTful API (to be defined).
Such microservices should be built using [Typescript](https://www.typescriptlang.org/), [Express](https://expressjs.com/) and [Sequelize](https://sequelize.org/) interacting with a [postgres](https://www.postgresql.org/) database.

[Here](https://github.com/Cubeseed/Cubeseed/wiki/Processor-and-storage-user-group-links) are some links I've gathered that might help to get into the project. As the title indicates those might be valid for the Processor and storage user group which is the one I'm in, but mostly valid for anyone (I hope).

- We should Understand:
  + **REST API**: check [this](https://aws.amazon.com/what-is/restful-api/) (or wikipedia also works) 
  + **[Typescript](https://www.typescriptlang.org/)**: do some hello world tutorial
  + **[Express](https://expressjs.com/)**: do some Typescript + express tutorial (or some express tutorial and translate to typescript)
  + **[Sequelize](https://sequelize.org/)** + **[postgres](https://www.postgresql.org/)**
    * Setup a local postgres server, I find it easyer using [Docker](https://www.docker.com/) ([check this](https://github.com/Cubeseed/Cubeseed/wiki/Postgre-over-docker)) but a local install should be fine.
    * do some hello world tutorial for Sequelize + Express + Typescript
    * Play with some basic operations 

Then pick an entity from [ERD](https://app.diagrams.net/#G1vB_J2Al59O_Fpy8BQ2ZZeXacyYvZ6l7Y) (anything, as simple as possible, maybe something you think relates to your assigned team) and Build a CRUD REST API going through everything.

