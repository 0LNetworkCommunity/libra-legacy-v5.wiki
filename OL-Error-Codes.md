The error codes have two components:
The file prefix and the error issue code. 

## File Prefix
The file prefix is based on first three characters.
For example: ReconfigureOL = r(18) + e(05) + c(03) + counter(00)
The prefix would be 18050301 + issue code.

The mapping of prefix is available in this table. 

| Code        | Filename           | 
| ------------- |:-------------:| 
| 18050301     | ReconfigureOL |

## Issue Code
| Code        | Meaning           | 
| ------------- |:-------------:| 
| 401      | Unauthorized - only 0x0 address can execute the function |
