# ARCHITECTURE:
## Sequance diagram:

![image](https://user-images.githubusercontent.com/1706296/28491291-62fa53e6-6ef7-11e7-8c99-9d30114fdd24.png)

## Scalecube Docker packages:

you may find ScaleCube docker images here: [Docker repository: Tags](https://cloud.docker.com/app/ronenna/repository/registry-1.docker.io/ronenna/scalecube/tags)

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-seed-[version]..................................................82 MB 
![image](https://user-images.githubusercontent.com/1706296/28489934-12042612-6ed7-11e7-8b71-440d79533e31.png)
![image](https://user-images.githubusercontent.com/1706296/28489955-c28b8a98-6ed7-11e7-82a3-81b9d2bcfc53.png)

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png) 
  scalecube-account-[version]............................................85 MB
![image](https://user-images.githubusercontent.com/1706296/28489934-12042612-6ed7-11e7-8b71-440d79533e31.png)
![image](https://user-images.githubusercontent.com/1706296/28489955-c28b8a98-6ed7-11e7-82a3-81b9d2bcfc53.png)

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-account-[version]............................................97 MB
![image](https://user-images.githubusercontent.com/1706296/28489934-12042612-6ed7-11e7-8b71-440d79533e31.png)
![image](https://user-images.githubusercontent.com/1706296/28489955-c28b8a98-6ed7-11e7-82a3-81b9d2bcfc53.png)

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-configuration-[version].................................82 MB
![image](https://user-images.githubusercontent.com/1706296/28489934-12042612-6ed7-11e7-8b71-440d79533e31.png)
![image](https://user-images.githubusercontent.com/1706296/28489955-c28b8a98-6ed7-11e7-82a3-81b9d2bcfc53.png)

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-configuration-gateway-[version]................97 MB
![image](https://user-images.githubusercontent.com/1706296/28489934-12042612-6ed7-11e7-8b71-440d79533e31.png)
![image](https://user-images.githubusercontent.com/1706296/28489955-c28b8a98-6ed7-11e7-82a3-81b9d2bcfc53.png)

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-gateway-all-[version]....................................99 MB
![image](https://user-images.githubusercontent.com/1706296/28489934-12042612-6ed7-11e7-8b71-440d79533e31.png)
![image](https://user-images.githubusercontent.com/1706296/28489955-c28b8a98-6ed7-11e7-82a3-81b9d2bcfc53.png)

# Deployment Guidelines

when coming to deploy ScaleCube dockers there are many flexible possible configuration of deployments and you should consider the best case for your relevant environment (development, testing, production) based on the required scale. 

the pictures bellow shows that its really does not matter where you deploy what service. its purely matter of configuration. using swarm enables the simplification of orchestrating the docker containers over hosts.

ScaleCube Cluster and service registry will create an group membership for the services as long they have network access to remote hosts and are able to communicate. here comes swarm NAT to play.

when any scalecube docker container is starting it first needs to join the cluster using seed nodes make the cluster more predictable as their sole role is to form the cluster and less subject for versioning and upgrades. but in-fact any docker can serve as seed node and any service can join the cluster via any node.

Scalebue cluster members are constantly tracking the service instances in the cluster and will know to route requests based on their availability when new service instance appears/disappears in the membership group it will automatically get into play or excluded from the routes. (read more about [scalecube cluster](http://scalecube.io/cluster.html)).
due to this behavior with scalecube you gain more flexibility when deploying a cluster and more control selecting service instances and endpoints and scaling specific service or entire stack independently.

### Seed Docker Container
Seed container is used to establish a cluster membership as well known entry point to any cluster members wish to join the cluster. When a new member is started it sends to all seed nodes SYNC message in order to synchronize membership tables until one of them answers, if all failed to answer it is decided that this member is the first member in the cluster.

It is possible to configure any node as a seed member in order to join the cluster, but it is recommended to configure nodes with most probability for maximum up-time so in such case cluster can be restored from network partitioning through SYNC messages with seed members (e.g. API Gateways can serve as a seed members of the cluster or dedicated seed members).

The seed nodes can be started in any order and it is not necessary to have all/or any seed nodes running, but when initially starting a cluster, the cluster will be initialized only when one or more seed-nodes will become initialized else no other node can join the cluster and nodes can only see themselves. Note that you can only join to an existing cluster member, which means that for bootstrapping some node must join itself, and then the following nodes could join them to make up a cluster.

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-seed-[version]

### API Gateway:
The API gateway abstract the dynamic behavior and complexity of microservices and Docker containers from the clients and consumers - it is the bridge between the internal cluster/services architecture-complexity and the client preferred protocols.

An API gateway is a cluster member that expose service API outside of the docker engine. this is where client specific protocol (example REST/API) is translated to scalecube service requests. its role is to route service requests within a membership group. it might be a specific service in a group or all services in a group.
since the api gateway is also a scalecube cluster member its on one hand communicate the service protocol and also a member of the cluster and aware on the cluster membership status at all times.
that means it is aware of any failures and changes of cluster status. the api gateway is responsible to decide what API to expose to clients and to govern the service requests while they trying to access the microservices cluster.

**Dockers:**

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-configuration-gateway-[version]

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-account-gateway-[version]

### Micro-services:
**Account service**: implements the account service API and uses redis as persistence storage. 

**Dockers:**

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-account-[version]


**Configuration service**: implements the configuration API and uses redis as persistence storage.

**Dockers:**

![image](https://user-images.githubusercontent.com/1706296/28489979-4ba2ea7e-6ed8-11e7-9f04-27e0dcb4d82a.png)
  scalecube-configuration-[version]

## Docker Deployment Option 1: Full Scale Deployment

![image](https://user-images.githubusercontent.com/1706296/28489904-88673a0c-6ed6-11e7-99b1-157f6e7b5275.png)

![image](https://user-images.githubusercontent.com/1706296/28489850-82d33f38-6ed5-11e7-8626-a8bea46d780e.png)

## Docker Deployment Option 2: All in one docker

![image](https://user-images.githubusercontent.com/1706296/28489859-a499b372-6ed5-11e7-85df-896f69430ba9.png)

## Docker Deployment Option 3: All in one docker without seed.

![image](https://user-images.githubusercontent.com/1706296/28489864-bad59ed0-6ed5-11e7-9aa0-ae20da40a15b.png)

# RUNNING DOCKERS:
Currently development is still at early stage and my be subject to changes:
you may find current state dockers:
[Microservices Tags at docker hub](https://hub.docker.com/r/scalecube/configuration/tags/)

### Seed Node:
run a redis instance:
```
docker run -t redis
```

run a seed node:
```
docker run -t ronenna/scalecube:scalecube-seed-0.0.5-SNAPSHOT
```

run a seed node that joins prev seed node:
```
docker run -e "SC_SEED_ADDRESS=172.17.0.3:4801" -t ronenna/scalecube:scalecube-seed-0.0.5-SNAPSHOT
```



### Running Microservices:
run an account service that joins the seed node and connects to the redis ip:
```
docker run -e "SC_SEED_ADDRESS=172.17.0.3:4801" -e "REDIS_ADDRESS=redis://172.17.0.2:6379" -t ronenna/scalecube:scalecube-account-0.0.5-SNAPSHOT
```

run a configuration service that joins the seed node and connects to the redis ip:
```
docker run -e "SC_SEED_ADDRESS=172.17.0.3:4801" -e "REDIS_ADDRESS=redis://172.17.0.2:6379" -t ronenna/scalecube:scalecube-configuration-0.0.5-SNAPSHOT
```



### Running Gateways:
run account gateway that joins the seed node and expose 8081 port:
```
docker run  -e "SC_SEED_ADDRESS=172.17.0.3:4801" -p 8081:8081 -t ronenna/scalecube:scalecube-account-gateway-0.0.5-SNAPSHOT
```

run configuration gateway that joins the seed node and expose 8082 port:
```
docker run  -e "SC_SEED_ADDRESS=172.17.0.3:4801" -p 8082:8081 -t ronenna/scalecube:scalecube-configuration-gateway-0.0.5-SNAPSHOT
```

Run the example Web app main from your development environment:
* io.scalecube.webapp.example.WebApplicationExample.main(args)
* from your browser open http://localhost:8080