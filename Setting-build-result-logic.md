Plugin is using `/ci-status` request for setting build result.
Depending on this request, plugin sets one of the available in Bamboo build result: 

`SUCCESS`
This status is set in next cases:
- test has no thresholds;
- test has thresholds and they were not violated;
- there were no errors in `ci-status` response;

`ERROR`
- test was completed successfully, but there were errors in `/ci-status` response;

`FAILED`
- test has thresholds and they were violated;
- Bamboo job got error on `/test/start` request;