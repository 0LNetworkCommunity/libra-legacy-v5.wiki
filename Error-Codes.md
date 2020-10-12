Move does not have a string type. Errors are displayed as integers. This is the encoding of error codes 0L has standardized. Does not apply to Libra association code.

The error codes have four components:

- The file prefix (generally the first character and a counter). e.g `1801` in `Reconfig`module
- index of function (found in file). e.g. `06` for `process_outgoing`
- index of `Assert` in that function e.g. `02` for the second `Transaction::Assert`
- and the error issue code (similar to HTTP). `4010` for `unauthorized`.

For instance: `Reconfig` there could be a file prefix number e.g `1801` appended by an index for the function like e.g `06` for `process_outgoing`,  then an index of all errors within that function, e.g. on the second assert `02`.

The result is an error code `1801` & `06` & `02` & `4010` === `180106024010`

## File Prefix
The file prefix is generally based on first character and counter. Alphabet to number conversion: a=01, b=02, ... z=26. The next two digits form the counter, which starts at 0 and is incremented if two files have same first character.
For example: Reconfigure = r(18) + counter(00)
The prefix would be 1801.

The mapping of prefix is available in this table. 

| Code        | Filename           | 
| ------------- |:-------------:| 
| 0101     | Autopay |
| 0301     | Cases |
| 0701     | Globals |
| 1201     | LibraAccount |
| 1202     | LibraSystem |
| 1301     | MinerState |
| 1401     | NodeWeight |
| 1801     | Reconfigure |
|1901      | Subsidy |
| 1902     | Stats |
| 1903     | Stagingnet |
| 2001     | TransactionFee |
| 2002     | Testnet |
| 2200     | ValidatorConfig |
| 2201     | ValidatorUniverse |


## Issue Code
| Code        | Meaning           | 
| ----------- |:-------------:| 
| 1000        | Invalid input or value |
| 1010        | Confirmation check mismatch: Expected different value or entity |
| 1020        | Proof previously submitted |
| 1021        | UID already exists, try a different unique identifier |
| 1021        | Bad proof |
| 2040        | No content. Eg: the validator is not present |
| 4010        | Unauthorized - only 0x0 address can execute the function |
| 4011        | Unauthorized - only allowed in testnet |
| 4012        | Unauthorized - only sender must match address of struct queried |
| 5120        | Arithmetic error |

## For Test Asserts

- Prefix with leetspeak `7357` ("TEST")
- Append the prefix for the module being tested (e.g. NodeWeight `1401`). 
- Append the index of the `script` being tested, e.g.`01`.
- Append an index of the assert that should produce an error, e.g `01`.
- Append Error code e.g. 4010.

```
Transaction::assert(Vector::length<address>(&vec) == 6, 7357140101014010);
```
