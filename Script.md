Codechain saves unlock condition for each asset, and anyone who can pass this condition can use it. Unlock condition is represented in byte array, and decoded as list of instructions before execution. Script language is intentionally designed to be not Turing-complete, and all scripts are ensured to be finished in finite time.

# Notation

Assets don’t hold full script describing its unlock condition, but only hash of it. We refer to this script as **lock script**, and hash as **script hash**. Before lock script is executed, some predefined values are inserted to stack. These values are called **parameters**, and saved along with script hash. To consume an asset, user must provide **unlock script**, a script which will be executed together with lock script.

Script is encoded as byte string, and each byte of this string is referred as script byte. Instructions are execution unit of CCVM, and can be composed of multiple script bytes. Frontmost byte of instruction is identifier of instruction, we call it as opcode.

# CCVM (CodeChain Virtual Machine)

Script language in CodeChain uses [[CCVM]] as underlying execution environment. 
