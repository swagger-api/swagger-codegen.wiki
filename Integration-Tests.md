## Integration Tests

To run integration tests manually, execute the following command:
```
mvn verify -Psamples
``` 
To run integration test for an API client or server stub, go to the sample directory which contains `pom.xml` and then run `mvn integration-test`.

To identify API client or server stub with pom.xml, run `find samples -name "pom.xml"`


## Continuous Integration

* Travis - [.travis.yml](https://github.com/swagger-api/swagger-codegen/blob/master/.travis.yml)
* Shippable - [shippable.yml](https://github.com/swagger-api/swagger-codegen/blob/master/shippable.yml)
* AppVeyor - [appveyor.yml](https://github.com/swagger-api/swagger-codegen/blob/master/appveyor.yml)