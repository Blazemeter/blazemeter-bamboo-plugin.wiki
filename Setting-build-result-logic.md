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
- test has no thresholds, but there were specific errors in `/ci-status` response:
  - `"errors":[{"code": 70404,"message": "Session ended without load report data","details": null}]`    
  - `"errors":[{"code":0,"Message":"Not enough resources"}]`
 
NOTE: 
If you have two BlazeMeter steps in one plan, 1rst was `SUCCESS` and 2nd was `FAILED`, than the whole build will be marked as `FAILED`. If 1st was `FAILED` than 2nd won't be executed by default. You can place it to `Final Tasks` in `Job Configuration` to make Bamboo execute it in this case. 
