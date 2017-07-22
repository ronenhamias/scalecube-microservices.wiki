# ARCHITECTURE:

Scalecube Docker packages:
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

# Deployment Examples

when coming to deploy ScaleCube dockers there are many flexible possible configuration of deployments and you should consider the best case for your relevant environment (development, testing, production) based on the required scale. 

the pictures bellow shows that its really does not matter where you deploy what service. its purely matter of configuration. using swarm enables the simplification of orchestrating the docker containers over hosts.

ScaleCube Cluster and service registry will create an overlay network for the services as long they have network access to remote hosts and are able to communicate. here comes swarm NAT to play.

when any scalecube docker container is starting it first needs to join the cluster using seed nodes make the cluster more predictable as their sole role is to form the cluster and less subject for versioning and upgrades. but in-fact any docker can serve as seed node and any service can join the cluster via any node.


## Docker Deployment Option 1: Full Scale Deployment

![image](https://user-images.githubusercontent.com/1706296/28489904-88673a0c-6ed6-11e7-99b1-157f6e7b5275.png)

![image](https://user-images.githubusercontent.com/1706296/28489850-82d33f38-6ed5-11e7-8626-a8bea46d780e.png)

## Docker Deployment Option 2: All in one docker

![image](https://user-images.githubusercontent.com/1706296/28489859-a499b372-6ed5-11e7-85df-896f69430ba9.png)

## Docker Deployment Option 3: All in one docker without seed.

![image](https://user-images.githubusercontent.com/1706296/28489864-bad59ed0-6ed5-11e7-9aa0-ae20da40a15b.png)

# RUNNING DOCKERS:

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