# Workshop with SonarQube


## Step 1 : Install SonarQube server
* [Docker image](https://hub.docker.com/_/sonarqube)
```
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192

$docker container run -d -p 9000:9000 sonarqube:25.2.0.102705-community
$docker ps
```
Access to URL
* http://[server ip]:9000
  * user=admin
  * password=admin

## Step 2 :: properties file of SonarQube

File `sonar-project.properties`
```
sonar.projectKey=demo-banking
sonar.projectName=demo-banking
sonar.projectVersion=1.0

sonar.sources=./src/main/java
sonar.java.binaries=./target/classes
sonar.language=java
sonar.sourceEncoding=UTF-8
```

## Step 3 :: Run with Apache Maven
```
$mvnw compile
$mvnw -DskipTests=true sonar:sonar -Dsonar.token=myAuthenticationToken -Dsonar.host.url=http://ipaddr:9000 -Dsonar.projectKey=somkiat -Dsonar.projectName=somkiat -Dsonar.java.binaries=./target

or

$mvn -DskipTests=true sonar:sonar -Dsonar.token=myAuthenticationToken -Dsonar.host.url=http://ipaddr:9000 -Dsonar.projectKey=somkiat -Dsonar.projectName=somkiat -Dsonar.java.binaries=./target
```

## Step 4 :: Run with Docker
```
$docker compose up sonarscanner_banking --abort-on-container-exit
```