
# Docker compose commands

### docker compose up 

### docker compose up --build 

### docker compose up --build -d


### docker compose up -d 

### docker compose down


### docker compose down -v

### docker compose logs


### docker compose logs

### docker compose logs -f specific-service

### docker compose build

### docker compose build server

### docker compose build --no-cache

### docker compose ps

### docker compose config

### docker compose exec server sh

### docker compose exec client sh

### docker compose exec mongo mongosh

### docker compose restart

for our project we use below commands
### docker compose up --build
### docker compose down
### docker compose logs -f
### docker compose ps

why we used 
stdin_open: true -->Keep STDIN open for the container.
tty: true --> Allocate a terminal for the container.
together they run like --> ### docker run -it ...
Because Create React App’s dev server sometimes stops immediately inside ### docker if it does not have an interactive terminal attached

we  usually need this for frontend dev servers like React/Create React App. For backend APIs like Express, you usually do not need it.