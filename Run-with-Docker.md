Install [docker and docker-compose](https://docs.docker.com/compose/install/)
```
sudo apt-get install docker docker-compose
```

### Run the project

```
docker-compose up
```

### Running the tests

```
bin/docker rspec
```

### Building API documentation

Building api documentation is pretty easy, just run:

```
bin/docker rails api:doc:v1
```

and find it into:

```
./public/api/docs/v1/index.html
```

### Running Rails console

```
bin/docker rails c
```