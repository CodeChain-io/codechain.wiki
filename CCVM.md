CCVM is stack machine with limited memory size, and can save arbitrary length byte array as item.

## Machine specification
* All stack items are byte array of arbitrary length
* Maximum stack depth is 1024
* Maximum memory occupation of stack is 1KB
* If memory grows to be larger than 1KB, machine must fail immediately
* If script tries to pop when stack is empty, machine must fail immediately

## Type Conversion
Although CCVM itself doesn’t have any type notations, some instructions treat stack items as specific type (e.g. Integer, boolean). Following rules are applied when instruction tries to convert byte array to desired types.

### Integer

#### Byte array -> Integer:

* Byte array is decoded with little-endian byte ordering.
* All items are decoded as unsigned integer.
* Empty array is decoded as 0 in integer.

#### Integer -> Byte array:

Leading zeros must be truncated. Note that it is allowed to decode value with leading zeros as integer.

### Boolean

#### Byte array -> Boolean:
* true if it is decoded as non-zero value in integer
* false if it is decoded as zero in integer

#### Boolean -> Byte array:
* true is encoded as [0x01]
* false is encoded as []
