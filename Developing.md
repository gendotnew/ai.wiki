## API
We have an API you can play and make cool integrations with, you can find the documentation for all available endpoints at [docs.learn-anything.xyz](http://docs.learn-anything.xyz)

## Getting Started
These instructions will allow you to set up your own instance of Learn Anything
to develop with.

### Dependencies
DynamoDB is a database needed for managing and storing maps. On linux you can download and run it with the following commands.

    wget https://s3-us-west-2.amazonaws.com/dynamodb-local/dynamodb_local_latest.zip
    unzip -a dynamodb_local_latest.zip
    java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb


Elasticsearch is needed for fetching maps and suggestions on the website. On
Linux you can download and run it with the following commands.

    wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.5.2.tar.gz
    tar -zxf elasticsearch-5.5.2.tar.gz
    ./elasticsearch-5.5.2/bin/elasticsearch

### Running
Once you have Elasticsearch and DyamoDB up and running you can start your local instance of
Learn Anything with the commands below.

    git clone https://github.com/learn-anything/learn-anything
    cd learn-anything
    git checkout dev
    npm install
    npm run setup
    npm start

And then connect to [localhost:3000](http://localhost:3000).

The first time it may take a while, since all maps will be added to elasticsearch.
After that only `npm start` will be needed.


### Testing
To run automated tests you can use either `npm test` or `npm run test:watch`.
For now the tests are covering only reducers, action creators, and components.