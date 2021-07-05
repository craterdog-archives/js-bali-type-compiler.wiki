<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Instruction Set
The Bali Virtual Machine™ supports an instruction set consisting of eight instructions, each
with four modifiers and an optional operand:
 * [JUMP](#JUMP) - Jump Conditionally
 * [PUSH](#PUSH) - Push onto Stack
 * [PULL](#PULL) - PULL from Stack
 * [LOAD](#LOAD) - Load from Environment
 * [SAVE](#SAVE) - Save to Environment
 * [DROP](#DROP) - Drop from Environment
 * [CALL](#CALL) - Call an Intrinsic Function
 * [SEND](#SEND) - Send a Message

The bytecode for each instruction is two bytes (16 bits) long with the bits allocated as
follows:
```
  | opcode (3 bits) | modifier (2 bits) | operand (11 bits) |
```
The operand may represent one of the following:
 * unused with a value of `0`
 * an index in the range `1..2047` (uses _unit_ based indexing)
 * an address in the range `0x001..0x7FF` (the value `0x000` is not a valid address)

### JUMP
This instruction causes the address of the next instruction to be executed by the virtual
processor to be changed to the address of the specified label if the value on top of the
component stack meets a particular condition specified by the modifier. If the condition
is not met, the address is merely incremented to the next instruction.

#### JUMP TO NEXT INSTRUCTION
This is a degenerate version of the `JUMP` instruction. It simply moves on to the next
instruction. It is used when multiple labels would need to refer to the same address. The
bytecode for this instruction has the form:
```
  [00000000][00000000] note: 00000000000 is not a legal address
```

#### JUMP TO label
The `JUMP` instruction with no modifier performs an unconditional jump to the address at the
label operand. The bytecode for this instruction has the form:
```
  [00000aaa][aaaaaaaa] where aaaaaaaaaaa is the address of the label
```

#### JUMP TO label ON NONE
The `JUMP` instruction with an `ON NONE` modifier performs the jump to the address at the
label operand if the component on top of the component stack is `none`.
The bytecode for this instruction has the form:
```
  [00001aaa][aaaaaaaa] where aaaaaaaaaaa is the address of the label
```

#### JUMP TO label ON TRUE
The `JUMP` instruction with an `ON TRUE` modifier performs the jump to the address at the
label operand if the component on top of the component stack is `true`.
The bytecode for this instruction has the form:
```
  [00010aaa][aaaaaaaa] where aaaaaaaaaaa is the address of the label
```

#### JUMP TO label ON FALSE
The `JUMP` instruction with an `ON FALSE` modifier performs the jump to the address at the
label operand if the component on top of the component stack is `false`.
The bytecode for this instruction has the form:
```
  [00011aaa][aaaaaaaa] where aaaaaaaaaaa is the address of the label
```

### PUSH
This instruction causes a component (or handler address) defined by the modifier
and operand to be pushed onto the component (or handler) stack.

#### PUSH HANDLER label
The `PUSH` instruction with a `HANDLER` modifier pushes the handler at the address of
the label operand onto the handler stack.  The bytecode for this instruction has
the form:
```
  [00100aaa][aaaaaaaa] where aaaaaaaaaaa is the address of the label
```

#### PUSH LITERAL literal
The `PUSH` instruction with a `LITERAL` modifier pushes the literal operand onto the
component stack.  The bytecode for this instruction has the form:
```
  [00101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the literal value
```

#### PUSH CONSTANT symbol
The `PUSH` instruction with a `CONSTANT` modifier pushes the value of the constant
operand onto the component stack.  The bytecode for this instruction has the form:
```
  [00110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the constant value
```

#### PUSH ARGUMENT symbol
The `PUSH` instruction with an `ARGUMENT` modifier pushes the argument value of the argument
operand onto the component stack.  The bytecode for this instruction has the form:
```
  [00111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the argument value
```

### PULL
This instruction causes the component (or handler address) that is defined by the modifier
to be pulled of the top of the component (or handler) stack and optionally used for a
specific purpose. Note, there is no operand allowed for this instruction.

#### PULL HANDLER
The `PULL` instruction with a `HANDLER` modifier pulls the handler address that is currently
on the handler stack off and discards it.  The bytecode for this instruction has the form:
```
  [01000000][00000000]
```

#### PULL COMPONENT
The `PULL` instruction with a `COMPONENT` modifier pulls the component that is currently on
the component stack off and discards it.  The bytecode for this instruction has the form:
```
  [01001000][00000000]
```

#### PULL RESULT
The `PULL` instruction with a `RESULT` modifier pulls the component that is currently on
the component stack off and passed it as the result of the calling execution context.  The
bytecode for this instruction has the form:
```
  [01010000][00000000]
```

#### PULL EXCEPTION
The `PULL` instruction with a `EXCEPTION` modifier pulls the component that is currently on
the component stack off and passes it to the exception handler that is currently on top of
the handler stack.  The bytecode for this instruction has the form:
```
  [01011000][00000000]
```

### LOAD
This instruction causes a component that is defined by the modifier and operand to be
retrieved and loaded onto the component stack.

#### LOAD REGISTER symbol
The `LOAD` instruction with a `REGISTER` modifier loads, onto the component stack, the
value currently saved in the register identified by the symbol operand.  The bytecode for
this instruction has the form:
```
  [01100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### LOAD DOCUMENT symbol
The `LOAD` instruction with a `DOCUMENT` modifier loads, onto the component stack, the
document whose name or citation is saved in the register identified by the symbol operand.
The bytecode for this instruction has the form:
```
  [01101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### LOAD CONTRACT symbol
The `LOAD` instruction with a `CONTRACT` modifier loads, onto the component stack, the
contract whose name is saved in the register identified by the symbol operand.  The bytecode
for this instruction has the form:
```
  [01110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### LOAD MESSAGE symbol
The `LOAD` instruction with a `MESSAGE` modifier loads, onto the component stack, a message
randomly chosen from the message bag whose name is saved in the register identified by the
symbol operand.  The bytecode for this instruction has the form:
```
  [01111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

### SAVE
This instruction causes the component that is on top of the component stack to be saved in
the location defined by the modifier and operand.

#### SAVE REGISTER symbol
The `SAVE` instruction with a `REGISTER` modifier removes the component that is currently
on top of the component stack and saves it in the register identified by the symbol operand.
The bytecode for this instruction has the form:
```
  [10000xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### SAVE DOCUMENT symbol
The `SAVE` instruction with a `DOCUMENT` modifier removes the component that is currently
on top of the component stack and saves it in the document repository as a document whose
name or citation is saved in the register identified by the symbol operand.  The bytecode
for this instruction has the form:
```
  [10001xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### SAVE CONTRACT symbol
The `SAVE` instruction with a `CONTRACT` modifier removes the component that is currently
on top of the component stack and saves it in the document repository as a contract whose
name is saved in the register identified by the symbol operand.  The bytecode for this
instruction has the form:
```
  [10010xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### SAVE MESSAGE symbol
The `SAVE` instruction with a `MESSAGE` modifier removes the message that is currently
on top of the component stack and adds it to the message bag whose name is saved in the
register identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10011xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

### DROP
This instruction causes a component that is defined by the modifier and operand to be
dropped from the environment.

#### DROP REGISTER symbol
The `DROP` instruction with a `REGISTER` modifier drops the value currently saved in the
register identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### DROP DOCUMENT symbol
The `DROP` instruction with a `DOCUMENT` modifier drops the document whose citation is saved in
the register identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### DROP CONTRACT symbol
The `DROP` instruction with a `CONTRACT` modifier drops the contract whose name is saved in
the register identified by the symbol operand.  The bytecode for this instruction has the form:
```
  [10110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

#### DROP MESSAGE symbol
The `DROP` instruction with a `MESSAGE` modifier drops, from its message bag, the message
that is saved in the register identified by the symbol operand.  The bytecode for this
instruction has the form:
```
  [10111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the register
```

### CALL
This instruction causes the virtual processor to call the intrinsic function defined by
the modifier and operand. The result of the function is placed on top of the component
stack.

#### CALL symbol
The `CALL` instruction without a modifier calls the intrinsic function identified by
the symbol operand. The result of the function is placed on top of the component stack.
The bytecode for this instruction has the form:
```
  [11000xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### CALL symbol WITH 1 ARGUMENT
The `CALL` instruction with the `WITH 1 ARGUMENT` modifier calls the intrinsic function
identified by the symbol operand passing the top component on the component stack as the
argument to the function. The result of the function replaces the argument on top of the
component stack.  The bytecode for this instruction has the form:
```
  [11001xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### CALL symbol WITH 2 ARGUMENTS
The `CALL` instruction with the `WITH 2 ARGUMENTS` modifier calls the intrinsic function
identified by the symbol operand passing the top two components on the component stack as the
arguments to the function. The result of the function replaces the arguments on top of the
component stack.  The bytecode for this instruction has the form:
```
  [11010xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### CALL symbol WITH 3 ARGUMENTS
The `CALL` instruction with the `WITH 3 ARGUMENTS` modifier calls the intrinsic function
identified by the symbol operand passing the top three components on the component stack as
the arguments to the function. The result of the function replaces the arguments on top of
the component stack.  The bytecode for this instruction has the form:
```
  [11011xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

### SEND
This instruction causes the virtual processor to send a message with optional arguments to
the component or document defined by the modifier and operand. If the target is a component
a new execution context is pushed onto the context stack and used for the next instruction.
If the target is a document, a new task is created that causes the message to be processed
by a different processor asynchronously.

#### SEND symbol TO COMPONENT
The `SEND` instruction with the `TO COMPONENT` modifier sends the message identified by
the symbol operand to the component that is currently on top of the component stack.
The bytecode for this instruction has the form:
```
  [11100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### SEND symbol TO COMPONENT WITH ARGUMENTS
The `SEND` instruction with the `TO COMPONENT WITH ARGUMENTS` modifier sends the message
identified by the symbol operand to the component that is currently on top of the component
passing the list of arguments that is the next component on the component stack.
The bytecode for this instruction has the form:
```
  [11101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### SEND symbol TO DOCUMENT
The `SEND` instruction with the `TO DOCUMENT` modifier sends the message identified by
the symbol operand to the commited document that is named by the component that is
currently on top of the component stack.  The message will be processed by a different
virtual processor.  The bytecode for this instruction has the form:
```
  [11110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### SEND symbol TO DOCUMENT WITH ARGUMENTS
The `SEND` instruction with the `TO DOCUMENT WITH ARGUMENTS` modifier sends the message
identified by the symbol operand to the committed document that is named by the component
that is currently on top of the component passing the list of arguments that is the next
component on the component stack.  The message will be processed by a different virtual
processor.  The bytecode for this instruction has the form:
```
  [11111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```
