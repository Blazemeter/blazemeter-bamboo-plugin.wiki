#### v2.1.77

##### Officially supported/verified setup:

Bamboo version 5.13.0.1
Server - Ubuntu 14.04.5; java version "1.8.0_131"
Agent - CentOS 7, java version "1.8.0_131"; atlassian-bamboo-agent-installer-5.13.0.1.jar

##### Features:

[Remote agents support](https://confluence.atlassian.com/bamboo/bamboo-remote-agent-installation-guide-289276832.html);

[OkHttp](square.github.io/okhttp/) migration;

Junit/Jtl report downloading from BlazeMeter server;

Pushing notes/jmeter properties to test session;


##### Known issues:

If test is stopped/aborted on Bamboo side then certain logs will not show up in Bamboo




#### v2.0.20

Supports single tests and tests collections;

Marks build status according to test result.

[Pipeline](https://jenkins.io/doc/book/pipeline/) support;