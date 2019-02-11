Compatibility Matrix
--------------------
| Sonarqube version       | Mutation Analysis version  |
|-------------------------|----------------------------|
| Sonarqube 7.6           | (upcoming)
| Sonarqube 7.1-7.5       | 1.3 ([download](https://github.com/devcon5io/mutation-analysis-plugin/releases/download/v1.3/mutation-analysis-plugin-1.3.jar)) |
| Sonarqube 6.7.x*  (LTS) | 1.3 ([download](https://github.com/devcon5io/mutation-analysis-plugin/releases/download/v1.3/mutation-analysis-plugin-1.3.jar)) |
| Sonarqube < 6.7         | not supported              |

[All versions](https://github.com/devcon5io/mutation-analysis-plugin/releases)

*) the Kotlin support for 6.7 is limited to metrics. The rules are not active and can not be activated.

The minimum requirement is an arbitrary choice to encourage the use of the latest LTS release. We also aim to support the latest version, too.

If you're running on a version prior to 6.7, you could

- use the [sonar-pitest-plugin](https://github.com/VinodAnandan/sonar-pitest) which provides less features but runs on earlier version of SonarQube
- create a custom built/backport:
    - checkout the code
    - lower the sonar-api version
    - run `mvn clean install` and pray no modifications are required (which might actually be the case down to a specific version)
- send a mail to [DevCon5](mailto:info@devcon5.ch) to create a backport to a lower version (additional development will be charged by case)


