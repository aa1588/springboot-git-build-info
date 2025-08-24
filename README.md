# Spring Boot Git Build Info

This is a simple Spring Boot demo project that shows how to expose **Git metadata** (commit id, branch, message, author) and **Build information** (artifact, version, timestamp) through the `/info` endpoint using:

- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [git-commit-id-plugin](https://github.com/git-commit-id/git-commit-id-maven-plugin)

---

Configuration

```xml
    <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```xml
    <plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>
                    build-info
                </goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

```xml
    <plugin>
    <groupId>io.github.git-commit-id</groupId>
    <artifactId>git-commit-id-maven-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>revision</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <failOnNoGitDirectory>false</failOnNoGitDirectory>
        <failOnUnableToExtractRepoInfo>false</failOnUnableToExtractRepoInfo>
        <generateGitPropertiesFile>true</generateGitPropertiesFile>
        <includeOnlyProperties>
            <includeOnlyProperty>^git.branch$</includeOnlyProperty>
            <includeOnlyProperty>^git.commit.id.abbrev$</includeOnlyProperty>
            <includeOnlyProperty>^git.commit.user.name$</includeOnlyProperty>
            <includeOnlyProperty>^git.commit.message.full$</includeOnlyProperty>
        </includeOnlyProperties>
    </configuration>
</plugin>
```

application.properties
```properties
management.endpoints.web.exposure.include=info,health
management.info.git.mode=full
```

Next ?
- mvn clean package
- Check target/classes/git.properties
- Check target/classes/META-INF/build-info.properties

- Visit http://localhost:8080/actuator/info

```json
{
  "git": {
    "commit": {
      "message": {
        "full": "add all git info"
      },
      "user": {
        "name": "aa1588"
      },
      "id": {
        "abbrev": "634bb0e"
      }
    },
    "branch": "main"
  },
  "build": {
    "artifact": "git-commit-id-demo",
    "name": "git-commit-id-demo",
    "time": "2025-08-24T19:37:43.836Z",
    "version": "0.0.1-SNAPSHOT",
    "group": "com.example.app"
  }
}
```