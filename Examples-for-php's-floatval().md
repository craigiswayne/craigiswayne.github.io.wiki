# Examples for php's floatval()

| Snippet             | Result | Description          |
|---------------------|--------|----------------------|
| floatval()          | null   | No Parameters passed |
| floatval(null)      | 0      |                      |
| floatval('null')    | 0      |                      |
| floatval(false)     | 0      |                      |
| floatval('false')   | 0      |                      |
| floatval(-1)        | -1     |                      |
| floatval('a-1')     | 0      |                      |
| floatval('-1a')     | -1     |                      |
| floatval('-1aaaaa') | -1     |                      |
| floatval('1+1')     | 1      |                      |
| floatval('00.01')   | 0.01   |                      |