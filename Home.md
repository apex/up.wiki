[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

Welcome!

## Articles

Releases:

- [Up v0.1.0](https://medium.com/@tjholowaychuk/up-b3db1ca930ee) — Introduction blog post covering the initial featureset
- [Up v0.2.0](https://medium.com/@tjholowaychuk/up-0-2-0-stack-updates-cost-metrics-deploy-size-and-more-9826fce1a89f) — Stack updates, cost metrics, deploy size, and more
- [Up v0.3.0](https://medium.com/p/up-0-3-0-custom-domains-logging-stability-improvements-and-more-6f9d3f7925f7) — Custom domains, logging & stability improvements and more.
- [Up v0.4.0](https://medium.com/@tjholowaychuk/up-0-4-0-alerting-encrypted-environment-variables-and-30-quicker-a81c012455bd) — Alerting, Encrypted Environment Variables, and 30% Quicker
- [Up v0.5.0](https://medium.com/@tjholowaychuk/up-0-5-0-custom-stages-and-instant-rollbacks-f66f8a5d6dbb) — Custom stages and instant rollbacks
- [Up v0.6.0](https://medium.com/@tjholowaychuk/up-0-6-0-iam-policies-git-versioning-development-improvements-and-more-2975a0e3f89d) — IAM policies, Git Versioning, Deployment History, and more
- [Up v1.2.0](https://medium.com/@tjholowaychuk/global-serverless-apps-with-aws-lambda-api-gateway-4642ef1f221d) — Global serverless apps with regional endpoints

Miscellaneous:

- [Creating Slack commands with Golang](https://t.co/SZT4Hn3EBz?amp=1)
- [Deploy infinitely scalable applications to AWS in minutes with Up & Semaphore CI](https://medium.com/@tjholowaychuk/deploy-infinitely-scalable-applications-in-minutes-with-up-semaphore-ci-c2a60f821207)
- [Deploying GraphQL Servers with Apex Up](https://blog.graph.cool/deploying-graphql-servers-with-apex-up-522f2b75a2ac)

## Videos

Videos & talks given about Up.

- [From Development to Production](https://youtu.be/1wnSNj-jmo4) — by [TJ Holowaychuk](https://twitter.com/tjholowaychuk) (15 minutes)
- [Rollbacks](https://youtu.be/M8aSG98NFnk) — by [TJ Holowaychuk](https://twitter.com/tjholowaychuk) (3 minutes)
- [Environment Variables](https://youtu.be/Uq410LrpaT8) — by [TJ Holowaychuk](https://twitter.com/tjholowaychuk) (8 minutes)
- [Introduction](https://engineers.sg/video/apex-gosg--1938) — by [Kai Hendry](https://mobile.twitter.com/kaihendry) (30 minutes)
- [Deploying a Serverless GraphQL API](https://www.youtube.com/watch?v=aNbxH9KQqiA&feature=youtu.be) — by [Sashko Stubailo](https://twitter.com/stubailo)

## Applications

Some applications using Up.

- [Apex Ping](https://apex.sh/ping/) – Uptime & performance monitoring
- [GitHub Polls](https://gh-polls.com) ([src](https://github.com/apex/gh-polls)) – SVG GitHub user polls service
- [Palettes](https://github.com/SpencerCDixon/palettes) – Discover what colors websites are using
- [Readme App](https://readmeapp.stream/) ([src](https://github.com/benhowdle89/readmeapp-api)) – Readme is a purposefully feature-lite Twitter reader.
- [Bins](https://github.com/tj/bins) – Golang programs cross-compiled on-demand
- [GUI](https://github.com/apex/gui) — GitHub readme UI components
- [Eclectica](https://eclectica.sh) — ([src](https://github.com/markelog/ec-site)) Version manager for any language
- [Saldo TUC](https://saldotuc.com/) - ([src](https://github.com/nerdify/tuc)) Check the balance of TUC cards
- [Bright](https://www.thinkbright.mx/) YC startup: Residential solar for the developing world
- [CloudQuery](https://github.com/cloudfetch/cloudquery) - Turn any website to serverless API

## Databases

Databases which are offered as managed clusters or entirely serverless.

### Managed

Hosted & managed databases usually require that you scale the cluster manually, and in some cases tune for performance or stability, thus manual intervention may be required.

- [AWS Elasticsearch](https://aws.amazon.com/elasticsearch-service/) – Managed analytics and full-text search
- [AWS RDS](https://aws.amazon.com/rds/) – Managed MySQL and Postgres
- [AWS ElastiCache](https://aws.amazon.com/elasticache/) – Redis & Memcached
- [Digital Ocean Postgres](https://www.digitalocean.com/products/managed-databases/) — Managed Postgres
- [Compose](https://www.compose.com/) – Myriad of managed databases (MongoDB, Redis, Postgres, etc)
- [Google Cloud SQL](https://cloud.google.com/sql/) – Fully-Managed PostgreSQL & MySQL
- [InfluxDB](https://www.influxdata.com/) – Timeseries database for low latency analytics
- [Elastic Cloud](https://www.elastic.co/cloud) – Elasticsearch provided by its creators

### Serverless

A "serverless" database is elastic and scales on-demand with your workload, and typically require no tuning of any kind. 

- [AWS Aurora](https://aws.amazon.com/rds/aurora/) – Large scale MySQL & Postgres
- [AWS DocumentDB](https://aws.amazon.com/documentdb/) - MongoDB Compatible, Fully managed document database service
- [AWS DynamoDB](https://aws.amazon.com/dynamodb/) – Document database with auto-scaling (though there is a delay)
- [Azure Cosmos](https://azure.microsoft.com/en-ca/services/cosmos-db/) – Multi-model globally distributed  (document, mongo protocol, graph)
- [Firebase Cloud Firestore](https://firebase.googleblog.com/2017/10/introducing-cloud-firestore.html) – Replicated document store
- [Firebase Realtime Database](https://firebase.google.com/products/database/) – Realtime NoSQL database
- [Google BigQuery](https://cloud.google.com/bigquery) – Serverless analytics for massive scale and low cost
- [Google Cloud Datastore](https://cloud.google.com/datastore/) – Highly Scalable NoSQL Database
- [Google Cloud Spanner](https://cloud.google.com/spanner/) – Horizontally scalable, strongly consistent, relational database
- [FaunaDB](https://fauna.com/) – Globally distributed relational NoSQL with ACID transactions

## Tools

Tools which you may find useful when working with Up.

- [node-prune](https://github.com/tj/node-prune) – Node.js node_modules file pruning utility 
- [Serverless Calculator](http://serverlesscalc.com/) – Calculator for serverless cost analysis
- [Direnv](http://direnv.net) – Automated project-specific environment variables 