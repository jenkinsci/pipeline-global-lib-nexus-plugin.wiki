Contributing to this plugin is welcome!

See https://github.com/jenkinsci/pipeline-global-lib-nexus-plugin/blob/master/DEVELOPMENT.md for the first available documentation.

## Active versions

The below branches are actively maintained:

* master
* stable-3
* stable-2

To build them, at least the following tooling is known to work:

| Version  | Maven version | JDK version | Build command                        | Release command |
| -------- | ------------- | ----------- | ------------------------------------ | --------------- |
| master   | 3.9.16        | 17.0.6      | `mvn clean install`                  | See above       |
| stable-3 | 3.9.16        | 17.0.6      | `mvn clean install`                  | See above       |
| stable-2 | 3.6.3         | 11.0.10     | `mvn clean install -DskipTests=true` | `mvn release:prepare -Darguments="-DskipTests=true"` |