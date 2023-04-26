* Create docker image with postgres
The =-p 5432:5432= is not necessary, it is to simplify connection (with this you can connect to your own IP address instead of the docker IP address).

#+begin_src bash
docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 -d postgres
#+end_src

** Connect using =psql= (client)
#+begin_src bash
psql -h <ip-address-or-localhost-if-you-mapped-the-port> postgres postgres
#+end_src

** create role cubeseed
#+begin_src sql
  CREATE ROLE cubeseed WITH LOGIN PASSWORD 'cubeseedsecret';
  ALTER ROLE cubeseed CREATEDB;
#+end_src

** exit and reconnect using cubeseed user
#+begin_src sql
  \q
#+end_src

** Use the pass set in =CREAT ROLE= (in my case "cubeseedsecret")
#+begin_src bash
  psql -h <ip-address-or-localhost-if-you-mapped-the-port> -d postgres -U cubeseed
#+end_src
