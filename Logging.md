Plugin has separate log file, which can simplify debugging process in case of any issues with running test.

`http-log` - contains plugin - BlazeMeter server communication.

It's located in (`$BAMBOO_HOME`/`$BAMBOO_AGENT_HOME`)`xml-data/build-dir/<PLAN_ID> - <PROJECT_ID> - <JOB_ID>/build # <buildId>/http-log`

If build was interrupted at the Bamboo server side, log will be available using link
`<server-host>/browse/<PLAN_ID> - <PROJECT_ID>-<JOB_ID>-<BUILD_ID>/log`
E.g. if you have plan `123` with project `234` with single job inside it, than log link will be
`<server-host>/browse/123-234-JOB1-<BUILD_ID>/log`
