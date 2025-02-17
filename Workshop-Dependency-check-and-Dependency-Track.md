## 1.Workshop Dependency check
* https://github.com/jeremylong/DependencyCheck
* https://owasp.org/www-project-dependency-check/


### Working with Apache Maven

File `pom.xml`
```
<plugin>
	<groupId>org.owasp</groupId>
	<artifactId>dependency-check-maven</artifactId>
        <version>12.1.0</version>
	<executions>
		<execution>
			<goals>
				<goal>check</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```

### Run
* [Request API Key](https://nvd.nist.gov/developers/request-an-api-key)
* [Configuration](https://jeremylong.github.io/DependencyCheck/dependency-check-ant/config-update.html)
```
$mvnw org.owasp:dependency-check-maven:check -DnvdApiKey=<api-key>

or 

$mvnw install -DskipTests=true -DnvdApiKey=<api-key>
```

##  2. Workshop Dependency Track
* https://dependencytrack.org/

### Install with Docker
* Required memory > 4GB
```
$curl -LO https://dependencytrack.org/docker-compose.yml
$docker compose up -d
```

### Access to web
* http://localhost:8080
  * user=admin
  * password=admin


### Generate SBOM file from Apache Maven
```
$./mvnw package -DskipTests=true
```

Result file in `/target/application.cdx.json`

### Upload to Dependency Track with API
* Get API key
  * Go to menu Administration->Access Management->Teams->Administrators
```
$curl -X "POST" "http://143.198.95.38:8081/api/v1/bom" \
     -H 'Content-Type: multipart/form-data' \
     -H "X-Api-Key: odt_rDCeQVZEk6F73cK0ONqNerVUKbUfvByj" \
     -F "autoCreate=true" \
     -F "projectName=demo01" \
     -F "bom=@application.cdx.json"

```
