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
```
$mvnw org.owasp:dependency-check-maven:check
$mvnw install -DskipTests=true
```