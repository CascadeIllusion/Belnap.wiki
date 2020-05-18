### Negation / Logical NOT
**Function: Operator !**

Performs a logical NOT on its input. As with standard boolean logic, true becomes false, and false becomes true. Neither and Both are left unaffected, as they have neutral truth values on the Belnap diamond.

**Truth Table:**
| N | F | T | B |
| - | - | - | - |
| N | T | F | B |


***


### Conflation
**Function: Belnap::conflation()**

Performs conflation on its input. Both becomes neither, and neither becomes false. True and False are left unaffected, as they have neutral information values on the Belnap diamond. In this sense Conflation can be thought of as information negation, whereas traditional NOT can be thought of as truth negation.

**Truth Table:**
| N | F | T | B |
| - | - | - | - |
| B | F | T | N |