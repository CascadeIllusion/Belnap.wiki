### Conjunction / Logical AND
**Function: Operator &&**

Performs logical AND on its inputs.

**Truth Table:**
| & | N | F | T | B |
| - | - | - | - | - |
| **N** | N | F | N | F |
| **F** | F | F | F | F |
| **T** | N | F | T | B |
| **B** | F | F | B | B |


***


### Disjunction / Logical OR
**Function: Operator ||**

Performs logical OR on its inputs.

**Truth Table:**
| v | N | F | T | B |
| - | - | - | - | - |
| **N** | N | N | T | T |
| **F** | N | F | T | B |
| **T** | T | T | T | T |
| **B** | T | B | T | B |


***


### Exclusive Disjunction / Logical XOR
**Function: Belnap::exclusiveOr()**

Performs logical XOR on its inputs.

**Truth Table:**
| ⊕ | N | F | T | B |
| - | - | - | - | - |
| **N** | N | N | N | F |
| **F** | N | F | T | B |
| **T** | N | T | F | B |
| **B** | F | B | B | B |


***


### Consensus
**Function: Belnap::consensus()**

Performs consensus on its inputs.

**Truth Table:**
| ⊠ | N | F | T | B |
| - | - | - | - | - |
| **N** | N | N | N | N |
| **F** | N | F | N | F |
| **T** | N | N | T | T |
| **B** | N | F | T | B |


***


### Gullibility
**Function: Belnap::gullibility()**

Performs gullibility on its inputs.

**Truth Table:**
| ⊞ | N | F | T | B |
| - | - | - | - | - |
| **N** | N | F | T | B |
| **F** | F | F | B | B |
| **T** | T | B | T | B |
| **B** | B | B | B | B |

