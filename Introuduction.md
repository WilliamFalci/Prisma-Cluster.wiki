<a name="top"></a>
<h1 align="center" style="border:none;">PRISMA CLUSTER</h1>


<p align="center">Created with love from Italy :green_heart::white_heart::heart:</p>

***

<p align="center">
   <a href="#disclaimer">Disclaimer</a>
   ・
   <a href="#what_is">What is Prisma Cluster</a>
   ・
   <a href="#features">Features</a>
   ・
   <a href="#global_requirements">Global Requirements</a>
   ・<a name="disclaimer"></a>
   <a href="#locigal_architecture">Logical Architecture</a>
   ・
   <a href="#workflow">Prdocution Workflow</a>
   ・
   <a href="#project_tree">Project Tree</a>
   ・
   <a href="#cli">CLI</a>
   ・
   <a href="#replication">Replication</a>
   ・
   <a href="#howtoclone">How to clone for dev/prod</a>
   ・
   <a href="#how-init-service-from-existing-schema">How init service from existing schema</a>
   ・
   <a href="#how-init-service-from-0">How init service from 0</a>
   ・
   <a href="#how-re-init-a-service">How re-init a service</a>
   ・
   <a href="#replicationchanges">What about if in replication mode the Parent DB change some columns?</a>
</p>


***
Created with: <p align="center">[![Generic badge](https://img.shields.io/badge/prisma-3.10.0-blue.svg)](https://www.prisma.io/) [![Generic badge](https://img.shields.io/badge/yarn-1.22.10-cyan.svg)](https://yarnpkg.com/) [![Generic badge](https://img.shields.io/badge/npx-8.5.1-red.svg)](https://www.npmjs.com/package/npx) [![Generic badge](https://img.shields.io/badge/node-16.0.0-green.svg)](https://nodejs.org/it) [![Generic badge](https://img.shields.io/badge/dotenvcli-5.0.0-magenta.svg)](https://www.npmjs.com/package/dotenv-cli) [![Generic badge](https://img.shields.io/badge/docker-20.10.12-blue.svg)](https://www.docker.com/) [![Generic badge](https://img.shields.io/badge/dockercompose-2.3.3-blue.svg)](https://docs.docker.com/compose/) [![Generic badge](https://img.shields.io/badge/jayson-3.6.6-blue.svg)](https://github.com/tedeh/jayson)</p>

***

<a name="disclaimer"></a>
## Disclaimer

Prisma Cluster is not officially Releated to Prisma.io , I named this project "Prisma Cluster" because it use the powerfull of Prisma's introspection and interfacing .

This project have the goal to make more "simple" make an Microservice infrastructure and use it with an RPC server to provide data. The same project is already pre-configured to be scalable in a Replication structure where this project has a slave DB from an exnternal Master.

The Repository will be updated everytime it's needed, the same project is released with Open Source License, The usage and configuration is your business.


[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FWilliamFalci%2FPrisma-Cluster.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2FWilliamFalci%2FPrisma-Cluster?ref=badge_large)


<a name="what_is"></a>

## What is Prisma Cluster? <a href="#top">(Back to Top)</a>

Prisma Cluster is an **Full Stack Service Manager**, using the Next-Generation ORM [Prisma](https://github.com/prisma/prisma) and the Powerfull of [Jayson RPC](https://github.com/tedeh/jayson) + Dockerized Postgres, Prisma Cluster allow you to create an cluster of Databases with: 

- (Optional Slave DB connected with external Parent DB)
- Unique Database per service with specify user / credentials
- Automatic link to Service DB with Service Controller and RPC server
- Automatic Storage creation for the service and auto-link with the service's controllers
- Full Backup creation
- Full Rollback to an specific Backup
- Service deletion tracker
- Service's data export (DB's data and files (files are optional) )
- Service's data import (DB's data and files (files are optional) )
- Gloabl's data export (DB's data and files (filese are optional) )
- Gloabl's data import (DB's data and files (filese are optional) )
- Import Tables / Data from existing projects
- Generate Model and Interface using Database Introspection

All that just using the CLI, allowing you to focus on logical service architecture without lose time on configurations and links.

**Prisma** is the **ORM**, generate the models and client interface (for client interface I mean the client library to retrieve database objects)

**Jayson** is the **RPC Compilant**, will be in listening on TCP Port (default: 3000) and will determinate the service's router, method and controler to invoke

**Node-Filestorage** is the **Storage Engine**, will handle the storage, please read the documentation here: [petersirka/node-filestorage](https://github.com/petersirka/node-filestorage)

**Cron** is the **Cron Job Tool**, will handle the cron jobs, please read the documentation here: [kelektiv/node-cron](https://github.com/kelektiv/node-cron#readme)

**Node-Cache** is a simple caching module [node-cache/node-cache](https://github.com/node-cache/node-cache)

<p align="center">Look at <a href="#locigal_architecture">Logical Architecture</a> to understand the pipeline</p>


- **Why Prisma Cluster is in listening on TCP and not on HTTP/s?**

Simple, many devs / sites / platforms are already stuctured with API, plus for security reasons many don't want expose directly the Database server, so... to make comfortable with the major realities outside here the most simple solution is to make the RPC call from your API server, in this way the API server will delivery directly the result of the RPC call without expose the database server