Codechain saves unlock condition for each asset, and anyone who can pass this condition can use it. Unlock condition is represented in byte array, and decoded as list of instructions before execution. Script language is intentionally designed to be not Turing-complete, and all scripts are ensured to be finished in finite time.

# Notation

Assets don’t hold full script describing its unlock condition, but only hash of it. We refer to this script as **lock script**, and hash as **script hash**. Before lock script is executed, some predefined values are inserted to stack. These values are called **parameters**, and saved along with script hash. To consume an asset, user must provide **unlock script**, a script which will be executed together with lock script.

Script is encoded as byte string, and each byte of this string is referred as script byte. Instructions are execution unit of CCVM, and can be composed of multiple script bytes. Frontmost byte of instruction is identifier of instruction, we call it as opcode.

# CCVM (CodeChain Virtual Machine)

Script language in CodeChain uses [[CodeChain Virtual Machine]] as underlying execution environment. 

# Script execution

## Overall process

Overall execution process is similar to P2SH in Bitcoin. Detailed execution process is as follows:

1. Check if asset’s script hash is equal to hash of provided lock script.
1. Decode lock script and unlock script into list of instructions
1. Insert provided parameters into stack. Order of insertion must be last to first, so that first parameter appears at top of the stack.
1. Execute unlock script, and then lock script.

If exception occurs in procedure described above, transaction is marked as failed.

## Execution result

Result is **SUCCESS** when **all** of the following conditions are met:

* There are no more instruction to execute
* Stack has only one item
* Stack’s topmost value is true when converted to integer

Result is **BURNT** when one of the following conditions are met:
* Self-burning instruction was executed

Result is **FAIL** for all other cases
