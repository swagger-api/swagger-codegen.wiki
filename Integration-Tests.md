## Integration Tests

To run integration test for an API client or server stub, go to the sample directory which contains `pom.xml` and then run `mvn integration-test`.

To identify API client or server stub tests with pom.xml, run `find samples -name "pom.xml"` under Mac/Linux.

## Continuous Integration

| *CI* | *Config* | *Tests covered* |
|------|----------|-----------------|
| Travis | [.travis.yml](https://github.com/swagger-api/swagger-codegen/blob/master/.travis.yml) | Ruby, Swift, Swift3, Scala, Akka-Scala, JavaScript, Python,TypeScript, Scalatra |
| Shippable | [shippable.yml](https://github.com/swagger-api/swagger-codegen/blob/master/shippable.yml) | Mustache templates |
| AppVeyor | [appveyor.yml](https://github.com/swagger-api/swagger-codegen/blob/master/appveyor.yml) | C# (clients)|
| CircleCI | [circle.yml](https://github.com/swagger-api/swagger-codegen/blob/master/circle.yml) | Go, Clojure, Java (clients, servers) |