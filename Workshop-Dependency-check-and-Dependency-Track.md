# Workshop Dependency check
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