# Workshop with Docker

## Step 1 :: Start Database
```
$docker volume prune -f    
$docker compose up -d db
$docker compose ps
```

## Step 2 :: Start Spring Boot App
```
$docker compose build banking
$docker compose up -d 
$docker compose ps
```

## Step 3 :: Access to Web app
* http://localhost:8080

List of features
* Login/Logout
* Register
* Deposit
* Withdraw
* Transfer

## Step 4 :: Testing
* Unit testing
* Service component testing
* UI testing

## Step 5 :: Build artifact of app and push to Image registry server
* Image registry server = [Docker Hub](https://hub.docker.com/)
```
$cd banking
$docker image build -t <image name> .
```

Push to Image registry server
```
$docker login
$docker image push <image name>
```


