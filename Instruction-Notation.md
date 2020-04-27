<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Bali VM Instruction Notation™
The follow sections define the formal language specification for the _Bali VM Instruction Notation™_.
 * [Document](#Document)
 * [Instructions](#Instructions)
 * [Tokens](#Tokens)

#### Document
This section defines the rule that is used to define a _document_. For a graphical view of this rule click [here](docs/images/DocumentSyntaxDiagram.jpg).

```
document: EOL* instructions EOL* EOF;
```

#### Instructions
This section defines the rules that are used to define _instructions_. For a graphical view of these rules click [here](docs/images/InstructionSyntaxDiagrams.jpg).

```
instructions: step (EOL step)*;

step: label? instruction;

label: EOL? LABEL ':' EOL;

variable: SYMBOL;

instruction:
    skipInstruction |
    jumpInstruction |
    pushInstruction |
    popInstruction |
    loadInstruction |
    storeInstruction |
    invokeInstruction |
    sendInstruction |
    handleInstruction
;

// Skip this instruction and continue with the next instruction.
skipInstruction: 'SKIP INSTRUCTION';

// Jump to the address at the label if the value on the component stack
// matches the condition. Otherwise, continue execution at the next
// instruction. If there is no condition then jump unconditionally.
jumpInstruction:
    'JUMP' 'TO' LABEL |
    'JUMP' 'TO' LABEL 'ON' 'NONE' |
    'JUMP' 'TO' LABEL 'ON' 'TRUE' |
    'JUMP' 'TO' LABEL 'ON' 'FALSE'
;

// Push a literal component, constant or parameter onto the component stack,
// or push the handler address for the current exception handlers onto the
// handler stack.
pushInstruction:
    'PUSH' 'HANDLER' LABEL |
    'PUSH' 'LITERAL' LITERAL |
    'PUSH' 'CONSTANT' SYMBOL |
    'PUSH' 'ARGUMENT' SYMBOL
;

// Pop the component or handler address that is currently on top of it
// stack off of it.
popInstruction:
    'POP' 'HANDLER' |
    'POP' 'COMPONENT'
;

// Load the value from a variable, message queue, draft or document onto
// the top of the component stack.
loadInstruction:
    'LOAD' 'VARIABLE' variable |
    'LOAD' 'MESSAGE' variable |
    'LOAD' 'DRAFT' variable |
    'LOAD' 'DOCUMENT' variable
;

// Store the value that is on the top of the component stack into the
// local variable, message queue, draft or document.
storeInstruction:
    'STORE' 'VARIABLE' variable |
    'STORE' 'MESSAGE' variable |
    'STORE' 'DRAFT' variable |
    'STORE' 'DOCUMENT' variable
;

// Invoke the specified intrinsic function using the [0..3] arguments that
// are on the component stack. The resulting value of the invocation
// replaces the arguments that were on the top of the component stack.
invokeInstruction:
    'INVOKE' SYMBOL |
    'INVOKE' SYMBOL 'WITH' '1' 'ARGUMENT' |
    'INVOKE' SYMBOL 'WITH' NUMBER 'ARGUMENTS'
;

// Send a message with an optional list of arguments to the component or
// committed document name that is on top of the component stack. If the
// recipient is a named document, a new procedure context containing the
// message, arguments, and document name is placed on a queue to be executed
// by the next available processor. Otherwise, the current processor loads the
// bytecode for the procedure associated with the message defined in the
// component's type definition into a new procedure context and begins
// executing it using the target component and array of arguments.  When the
// new procedure context completes its execution, the resulting value replaces
// the component and array of arguments that were on the top of the component
// stack.
sendInstruction:
    'SEND' SYMBOL 'TO' 'COMPONENT' |
    'SEND' SYMBOL 'TO' 'COMPONENT' 'WITH' 'ARGUMENTS' |
    'SEND' SYMBOL 'TO' 'DOCUMENT' |
    'SEND' SYMBOL 'TO' 'DOCUMENT' 'WITH' 'ARGUMENTS'
;

// Pop the result that is currently on top of the component stack off
// and return it to the calling procedure as the result.  Or, pop the
// handler address that is currently on top of the handler stack off
// and transfer control to the first exception handler at that address.
handleInstruction:
    'HANDLE' 'EXCEPTION' |
    'HANDLE' 'RESULT'
;
```

#### Tokens
This section defines the rules that are used to define _tokens_. For a graphical view of these rules click [here](docs/images/TokenSyntaxDiagrams.jpg).

```
/* TOKEN RULES
 It's important to remember that tokens are recognized by the
 lexer in the order declared. The longest first matching token
 is returned regardless of how many others might match. Also,
 prefix any tokens that are just used as subtokens with the
 "fragment" keyword.
*/

LABEL: (NUMBER '.')+ IDENTIFIER;

NUMBER: '1'..'9' ('0'..'9')*;

LITERAL: '`' ('\\`' | ~'`')*? '`';

SYMBOL: '$' IDENTIFIER ('-' NUMBER)?;

EOL: '\r'? '\n';

// remove white space
SPACE: ('\t'..'\r' | ' ') -> channel(HIDDEN);

fragment
IDENTIFIER: ('a'..'z'|'A'..'Z') ('a'..'z'|'A'..'Z'|'0'..'9')*;
```