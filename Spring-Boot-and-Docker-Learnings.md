Docker Toolbox for Windows Installation

https://docs.docker.com/toolbox/toolbox_install_windows/#step-1-check-your-version


Basic Docker Commands

https://docs.docker.com/develop/#develop-new-apps-on-docker


Build and Run Spring Boot Docker Image

https://spring.io/guides/gs/spring-boot-docker/#_containerize_it


Note for the following changes on this tutorial:

1. build.gradle

_classpath("gradle.plugin.com.palantir.gradle.docker:gradle-docker:0.19.2")_

_group = 'com.cwt.cbr'_

_bootJar {_
    _baseName = 'spring-boot-docker'_
    _version =  '0.0.4-SNAPSHOT'_
_}_

_docker {_
    _name "${project.group}/${bootJar.baseName}"_
    _files bootJar.archivePath_
    _buildArgs(['JAR_FILE': "${bootJar.archiveName}"])_
_}_