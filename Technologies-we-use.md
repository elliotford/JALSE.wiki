### Technology summary
* Written in [Java 8](http://www.oracle.com/technetwork/java/javase/overview/index.html)
* Developed using [Eclipse IDE](https://eclipse.org/)
* Built by [Gradle](https://gradle.org/)
* Source hosted on [GithHub](https://github.com/)
* Continuous integration with [Travis CI](https://travis-ci.com/)
* Code coverage analysis using [Coveralls](https://coveralls.io/)
* Binaries published at [Sonatype OSSRH](https://oss.sonatype.org/)
* Performance tuning using [JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html)

### How our builds work
When a new commit or pull request is sent over to [Ellzord/JALSE](https://github.com/Ellzord/JALSE) our CI **Travis** builds it using **Gradle**. If the build was successful and all our **JUnit** tests passed the code coverage analysis is sent to **Coveralls**. If it was not a pull request either a SNAPSHOT or release is published to **Maven central (OSSRH)**.

Our current state:

[![Build Status](https://travis-ci.org/Ellzord/JALSE.svg?branch=master)](https://travis-ci.org/Ellzord/JALSE)
[![Coverage Status](https://coveralls.io/repos/Ellzord/JALSE/badge.svg?branch=master)](https://coveralls.io/r/Ellzord/JALSE?branch=master)
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.ellzord/JALSE/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.ellzord/JALSE/)

### Why all the extra effort?
We want JALSE to be as easy to develop and maintain as possible but also allow anyone to contribute. With the above system whenever a pull request is sent to [Ellzord/JALSE](https://github.com/Ellzord/JALSE) the reviewer will know it compiles, doesn't break any logic tests and is properly unit tested (all before looking at the code).

To the students and rusty developers **bring it**.