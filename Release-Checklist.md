## Before Release

- Review [milestones](https://github.com/swagger-api/swagger-codegen/milestones) to ensure there are no outstanding issues/PRs that need to be urgently addressed before the release.

## Release

- update core, parser versions (e.g. [#4889](https://github.com/swagger-api/swagger-codegen/pull/4889)), if needed
- push the JAR to maven repository

## After Release

- update versions to next SNAPSHOT version  (e.g. [#4894](https://github.com/swagger-api/swagger-codegen/pull/4894))
- update README (e.g. [167b2f5](https://github.com/swagger-api/swagger-codegen/commit/167b2f59b811ba6780976a6e6764c1edf75a30f7), [1029b69](https://github.com/swagger-api/swagger-codegen/commit/1029b692e5fcfc2600433a85613ba42e2646826d))
- update Swagger Codegen Maven Plugin README (modules/swagger-codegen-maven-plugin/README.md) (e.g. [9c79297]( https://github.com/swagger-api/swagger-codegen/commit/9c79297d6a073790a90b6efedd32e8bebd177828))
- update Homebrew formula to use the latest version, e.g. https://github.com/Homebrew/homebrew-core/pull/15675
- update https://generator.swagger.io to run the latest version of Swagger Codegen
- add tag (e.g. 2.3.0) to docker image in Docker Hub
- update [milestones](https://github.com/swagger-api/swagger-codegen/milestones)