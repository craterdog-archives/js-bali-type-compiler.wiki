<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Instruction Set
The Bali Virtual Machine™ supports an instruction set consisting of eight instructions, each
with up to four modifiers and an optional operand:
 * [JUMP](#JUMP) - Jump Conditionally
 * [PUSH](#PUSH) - Push onto Stack
 * [POP](#POP) - Pop from Stack
 * [LOAD](#LOAD) - Load from Environment
 * [STORE](#STORE) - Store to Environment
 * [INVOKE](#INVOKE) - Invoke an Intrinsic Function
 * [SEND](#SEND) - Send a Message
 * [HANDLE](#HANDLE) - Handle an Event

The bytecode for each instruction is two bytes (16 bits) long with the bits allocated as
follows:
```
  | opcode (3 bits) | modifier (2 bits) | operand (11 bits) |
```
The operand may represent one of the following:
 * unused with a value of `0`
 * an index in the range `1..2047`
 * an address in the range `0x1..0x7FF`

### JUMP
This instruction causes the address of the next instruction to be executed by the virtual
processor to be changed to the address of the specified label if the value on top of the
component stack meets a particular condition specified by a modifier. If the condition
is not met, the address is merely incremented to the next instruction.

#### SKIP INSTRUCTION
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
This instruction causes a component (or handler address) that is defined by the modifier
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

### POP
This instruction causes the component (or handler address) that is defined by the modifier
to be popped of the top of the component (or handler) stack and discarded.

#### POP HANDLER
The `POP` instruction with a `HANDLER` modifier pops the handler address that is currently
on the handler stack off and discards it.  The bytecode for this instruction has the form:
```
  [01000000][00000000]
```

#### POP COMPONENT
The `POP` instruction with a `COMPONENT` modifier pops the component that is currently on
the component stack off and discards it.  The bytecode for this instruction has the form:
```
  [01001000][00000000]
```

### LOAD
This instruction causes a component that is defined by the modifier and operand to be
retrieved and loaded onto the component stack.

#### LOAD VARIABLE variable
The `LOAD` instruction with a `VARIABLE` modifier loads, onto the component stack, the
value currently stored in the variable operand.  The bytecode for this instruction has
the form:
```
  [01100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### LOAD MESSAGE variable
The `LOAD` instruction with a `MESSAGE` modifier loads, onto the component stack, the
component currently at the head of the message queue whose name is stored in the variable
operand.  The bytecode for this instruction has the form:
```
  [01101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the queue name
```

#### LOAD DRAFT variable
The `LOAD` instruction with a `DRAFT` modifier loads, onto the component stack, the draft
document whose name is stored in the variable operand.  The bytecode for this instruction
has the form:
```
  [01110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the draft document name
```

#### LOAD DOCUMENT variable
The `LOAD` instruction with a `DOCUMENT` modifier loads, onto the component stack, the
document whose name is stored in the variable operand.  The bytecode for this instruction
has the form:
```
  [01111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the committed document name
```

### STORE
This instruction causes the component that on top of the component stack to be stored in
the location defined by the modifier and operand.

#### STORE VARIABLE variable
The `STORE` instruction with a `VARIABLE` modifier removes the component that is currently
on top of the component stack and stores it in the variable operand.  The bytecode for this
instruction has the form:
```
  [10000xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the variable
```

#### STORE MESSAGE variable
The `STORE` instruction with a `MESSAGE` modifier removes the component that is currently
on top of the component stack and adds it to the message queue whose name is stored in the
variable operand.  The bytecode for this instruction has the form:
```
  [10001xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the queue name
```

#### STORE DRAFT variable
The `STORE` instruction with a `DRAFT` modifier removes the component that is currently
on top of the component stack and saves it as a draft document whose name is stored in the
variable operand.  The bytecode for this instruction has the form:
```
  [10010xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the draft document name
```

#### STORE DOCUMENT variable
The `STORE` instruction with a `DOCUMENT` modifier removes the component that is currently
on top of the component stack and saves it as a committed document whose name is stored in
the variable operand.  The bytecode for this instruction has the form:
```
  [10011xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the committed document name
```

### INVOKE
This instruction causes the virtual processor to invoke the intrinsic function defined by
the modifier and operand. The result of the function is placed on top of the component
stack.

#### INVOKE symbol
The `INVOKE` instruction without a modifier invokes the intrinsic function identified by
the symbol operand. The result of the function is placed on top of the component stack.
The bytecode for this instruction has the form:
```
  [10100xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### INVOKE symbol WITH 1 ARGUMENT
The `INVOKE` instruction with the `WITH 1 ARGUMENT` modifier invokes the intrinsic function
identified by the symbol operand passing the top component on the component stack as the
argument to the function. The result of the function replaces the argument on top of the
component stack.  The bytecode for this instruction has the form:
```
  [10101xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### INVOKE symbol WITH 2 ARGUMENTS
The `INVOKE` instruction with the `WITH 2 ARGUMENTS` modifier invokes the intrinsic function
identified by the symbol operand passing the top two components on the component stack as the
arguments to the function. The result of the function replaces the arguments on top of the
component stack.  The bytecode for this instruction has the form:
```
  [10110xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

#### INVOKE symbol WITH 3 ARGUMENTS
The `INVOKE` instruction with the `WITH 3 ARGUMENTS` modifier invokes the intrinsic function
identified by the symbol operand passing the top three components on the component stack as
the arguments to the function. The result of the function replaces the arguments on top of
the component stack.  The bytecode for this instruction has the form:
```
  [10111xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the intrinsic function
```

### SEND
This instruction causes the virtual processor to send a message to the component defined by
the modifier and operand. This causes a new execution context to be pushed onto the context
stack and uses it for the next instruction.

#### SEND symbol TO COMPONENT
The `SEND` instruction with the `TO COMPONENT` modifier sends the message identified by
the symbol operand to the component that is currently on top of the component stack.
The bytecode for this instruction has the form:
```
  [11000xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### SEND symbol TO COMPONENT WITH ARGUMENTS
The `SEND` instruction with the `TO COMPONENT WITH ARGUMENTS` modifier sends the message
identified by the symbol operand to the component that is currently on top of the component
passing the list of arguments that is the next component on the component stack.
The bytecode for this instruction has the form:
```
  [11001xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### SEND symbol TO DOCUMENT
The `SEND` instruction with the `TO DOCUMENT` modifier sends the message identified by
the symbol operand to the commited document that is named by the component that is
currently on top of the component stack.  The message will be processed by a different
virtual processor.  The bytecode for this instruction has the form:
```
  [11010xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

#### SEND symbol TO DOCUMENT WITH ARGUMENTS
The `SEND` instruction with the `TO DOCUMENT WITH ARGUMENTS` modifier sends the message
identified by the symbol operand to the committed document that is named by the component
that is currently on top of the component passing the list of arguments that is the next
component on the component stack.  The message will be processed by a different virtual
processor.  The bytecode for this instruction has the form:
```
  [11011xxx][xxxxxxxx] where xxxxxxxxxxx is the index of the message
```

### HANDLE
This instruction causes the virtual processor to transfer the execution of the current
execution context to an exception handler or to the previous execution context in the
execution stack.

#### HANDLE EXCEPTION
The `HANDLE` instruction with the `EXCEPTION` modifier pops the handler address that is
currently on top of the handler stack and transfers control to that address.
The bytecode for this instruction has the form:
```
  [11100000][00000000]
```

#### HANDLE RESULT
The `HANDLE` instruction with the `RESULT` modifier pops the execution context that is
currently on top of the context stack and transfers control to that context.
The bytecode for this instruction has the form:
```
  [11101000][00000000]
```

