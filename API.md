The API consists of 4 services.

## /benchop/status 
Method: GET

This service returns the current status of the BENCHOP calculations.

## /benchop/run_all
Method: GET

This service executes all the problems.

## /benchop/run
Method: GET

Parameters: 
* problem: {"all", "1a", "1aII", "1b", "1bII", "1c", "1cII"} choose one.

This service can execute an individual problem.

## /benchop/ls
Method: GET

This service returns the current list of available problems to request.