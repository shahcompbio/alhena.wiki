This page describes how to set up the project locally for development.

### System Requirements

- [Yarn](https://yarnpkg.com/en/) (or [npm](https://www.npmjs.com/))
- [Docker](https://docker.com)


### Elasticsearch

We will need to set up an Elasticsearch instance with encryption so we can access the security features.



Pull the docker image for Elasticsesarch and then run the container:

```
docker pull docker.elastic.co/elasticsearch/elasticsearch

docker run -d -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch
```

Please read the loading data page for more information on how to populate the database.


### GraphQL

Clone Alhena's graphQL repository:

```
git clone https://github.com/shahcompbio/alhena-graphql
```

Go into the directory and install the dependencies:

```
cd alhena-graphql
yarn install
```

Then start the development server.

```
yarn start
```

Following the URL `http://localhost:4000` should bring you to the GraphQL playground, where you can enter queries.

### React

Clone [Alhena React](https://github.com/shahcompbio/alhena) repository:

```
git clone https://github.com/shahcompbio/alhena.git
```

Install the dependencies:

```
yarn install
```

Then start the development server.

```
yarn start
```

This should automatically open `http://localhost:3000` on your browser. If not, then navigate to that URL.