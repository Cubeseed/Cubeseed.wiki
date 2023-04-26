The `-p 5432:5432` is not necessary, it is to simplify connection (with this you can connect to your own IP address instead of the docker IP address).

    docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 -d postgres

# Connect using `psql` (client)

    psql -h <ip-address-or-localhost-if-you-mapped-the-port> postgres postgres

# create role cubeseed

    CREATE ROLE cubeseed WITH LOGIN PASSWORD 'cubeseedsecret';
    ALTER ROLE cubeseed CREATEDB;

# exit and reconnect using cubeseed user

    \q

# Use the pass set in `CREAT ROLE` (in my case "cubeseedsecret")

    psql -h <ip-address-or-localhost-if-you-mapped-the-port> -d postgres -U cubeseed

