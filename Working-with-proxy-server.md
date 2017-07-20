Set up proxy on Atlassian Bamboo server;

Add to $BAMBOO_HOME/conf/catalina.properties the following:

`http.proxyHost=<IP>`

`http.proxyPort=<PORT>`

`http.proxyUser=<USER>`

`http.proxyPass=<PASSWORD>`

Set up proxy on Atlassiab Bamboo remote agent:

Open `${BAMBOO_REMOTE_AGENT_HOME}/conf/wrapper.conf`

Add the following entries to it:

`wrapper.java.additional.3=-Dhttp.proxyHost=<proxyIP>`

`wrapper.java.additional.4=-Dhttp.proxyPort=<proxyPort>`

`wrapper.java.additional.5=-Dhttp.proxyUser=<proxyName>`

`wrapper.java.additional.6=-Dhttp.proxyPassword=<proxyPassword>`

`wrapper.java.additional.7=-Dhttp.nonProxyHosts=<AtlassianBambooServerHost>`
