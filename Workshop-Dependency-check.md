# Workshop Dependency check
* https://github.com/jeremylong/DependencyCheck
* https://owasp.org/www-project-dependency-check/


### Working with Apache Maven

File `pom.xml`
```
<plugin>
	<groupId>org.owasp</groupId>
	<artifactId>dependency-check-maven</artifactId>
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
$./mvnw install -DskipTests=true
```