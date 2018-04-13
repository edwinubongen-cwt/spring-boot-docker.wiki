Docker Toolbox for Windows Installation

https://docs.docker.com/toolbox/toolbox_install_windows/#step-1-check-your-version

Basic Docker Commands

https://docs.docker.com/develop/#develop-new-apps-on-docker

Build and Run Spring Boot Docker Image

https://spring.io/guides/gs/spring-boot-docker/#_containerize_it

Note for the following changes on this tutorial:

1. build.gradle
classpath("gradle.plugin.com.palantir.gradle.docker:gradle-docker:0.19.2")

group = 'com.cwt.cbr'

bootJar {
    baseName = 'spring-boot-docker'
    version =  '0.0.4-SNAPSHOT'
}

docker {
    name "${project.group}/${bootJar.baseName}"
    files bootJar.archivePath
    buildArgs(['JAR_FILE': "${bootJar.archiveName}"])
}