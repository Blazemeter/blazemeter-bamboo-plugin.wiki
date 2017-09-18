Plugin downloads two kind of reports after test session was over: `junit` & `jtl`.  
`junit` report contains data which is compatible with [any junit parser](http://www.junit.org/)  
`jtl` report contains data in [Apache Jmeter jtl format](https://wiki.apache.org/jmeter/JtlFiles)
`Download JTL report`&`Download Junit report` check-boxes are used for configuring whether or not reports 
should be downloaded.  
By default, reports are downloaded to `${BAMBOO_HOME}|${BAMBOO_AGENT_HOME}/xml-data/build-dir<PLAN_ID> - <PROJECT_ID> - <JOB_ID>/<build-number>`  
User can override this path in task configuration(`Path to JTL report`&`Path to Junit report` fields) both with absolute and relative paths.  
Also [Bamboo variables](https://confluence.atlassian.com/bamboo/bamboo-variables-289277087.html) can be used in paths.
