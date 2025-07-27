# Creating a new database

This section refers to the process of creating a new database in the cluster

### Port forward the postgres cluster

`kubectl port-forward cnpg-cluster-1 5432:5432 -n pg`

This will produce an output as such

<img width="1319" height="73" alt="image" src="https://github.com/user-attachments/assets/45b25902-3afa-453d-a81b-cc5f6047a9d0" />

You can then open another terminal with an SSH connection to the server to complete the next steps.

### Access the database using the superuser `ni` account

You will need the credentials which are located in the NIAEFEUP bitwarden. 

### Create the new database

After having the credentials for the `ni` superuser account you have to do the following command

`psql -h localhost -p 5432 -U ni -d postgres`

```
CREATE USER <user> WITH PASSWORD '<password>';
CREATE DATABASE <database> OWNER <user>;
GRANT ALL PRIVILEGES ON DATABASE <database> TO <user>;
```

**Do not forget to also update the cnpg-cluster.yaml and cnpg-secrets.yaml inside of the services/databases/postgresql folder in order to make it reproducible in future re-deployments**