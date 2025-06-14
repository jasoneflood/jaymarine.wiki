## Setting up the JayMarine DB

Start by pulling the latest official PostgreSQL image from Docker Hub:
`docker pull postgres
`
Now that you have the PostgreSQL image, run a new Docker container with the following command:

`docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres
`
Replace some-postgres with a custom name for your PostgreSQL container and mysecretpassword with a secure password. This command will create and start a new PostgreSQL container.

To connect to the running PostgreSQL container, you can use the following command:

`docker exec -it some-postgres psql -U postgres`

Replace some-postgres with the name of your PostgreSQL container. You should now be connected to your PostgreSQL instance and able to run SQL commands.

### Persisting Data

By default, all data stored within the PostgreSQL Docker container will be removed when the container is deleted. To persist data, add a volume to your container using the -v flag:

`docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -v /path/to/host/folder:/var/lib/postgresql/data -d postgres`

Replace /path/to/host/folder with the directory path on your host machine where you would like the data to be stored.

### Accessing Remotely

To access your PostgreSQL container remotely, you’ll need to publish the port on which it’s running. The default PostgreSQL port is 5432. Use the -p flag to publish the port:

`docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 -d postgres`


Now you can connect to your PostgreSQL container using any PostgreSQL client by providing the host IP address or using the localhost address if you are connecting from the same machine and the given port.








