# UI Testing


## 1. UI Testing with Playwright
* https://playwright.dev/

Start application with Docker
```
$docker compose build
$docker compose up -d banking

$docker compose ps
NAME                                   IMAGE                 COMMAND                  SERVICE   CREATED          STATUS                    PORTS
workshop-devops-springboot-banking-1   somkiat/bankapp:1.0   "java -jar /app/targ…"   banking   17 seconds ago   Up 8 seconds              0.0.0.0:8080->8080/tcp
workshop-devops-springboot-db-1        mysql:9.2.0           "docker-entrypoint.s…"   db        17 seconds ago   Up 17 seconds (healthy)   0.0.0.0:3306->3306/tcp, 33060/tcp
```

Open app in web browser
* http://localhost:8080

Create playwright project
```
$npm init playwright@latest
```

Run test with docker
```
$docker compose up ui_testing_playwright --abort-on-container-exit --build
```
Test report in folder `./ui-testing-playwright-report`

Delete all containers
```
$docker compose down
$docker volume prune -f
```

## 2. UI Testing with Robot framework and SeleniumLibrary
* https://robotframework.org/
* https://github.com/robotframework/SeleniumLibrary/
