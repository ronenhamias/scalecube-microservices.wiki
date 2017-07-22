# ARCHITECTURE:

Scalecube Docker packages:

* scalecube-seed-[version]...................................82 MB
* scalecube-account-[version].............................85 MB
* scalecube-account-[version].............................97 MB
* scalecube-configuration-[version]..................82 MB
* scalecube-configuration-gateway-[version].97 MB
* scalecube-gateway-all-[version].....................99 MB




## Docker Deployment Option 1: Full Scale Deployment

![image](https://user-images.githubusercontent.com/1706296/28489666-6f35097a-6ed0-11e7-8b2a-291c45a586f0.png)

## Docker Deployment Option 2: All in one docker

![image](https://user-images.githubusercontent.com/1706296/28489573-a817e9c6-6ece-11e7-828c-7f315210661e.png)

## Docker Deployment Option 3: All in one docker without seed.

![image](https://user-images.githubusercontent.com/1706296/28489714-e094a818-6ed1-11e7-8679-23773fd0cd64.png)

# RUNNING DOCKERS:

Docker repository: [Tags](https://cloud.docker.com/app/ronenna/repository/registry-1.docker.io/ronenna/scalecube/tags)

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