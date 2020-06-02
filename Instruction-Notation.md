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
instructions: (step EOL)*;

step: label? instruction;

label: EOL LABEL ':' EOL;

instruction:
    comment |
    skipInstruction |
    jumpInstruction |
    pushInstruction |
    pullInstruction |
    loadInstruction |
    saveInstruction |
    dropInstruction |
    callInstruction |
    sendInstruction
;

comment: COMMENT;

// Skip this instruction and continue with the next instruction.
skipInstruction: 'SKIP' 'INSTRUCTION';

// Jump to the address at the label if the value on the component stack
// matches the condition. Otherwise, continue execution at the next
// instruction. If there is no condition then jump unconditionally.
jumpInstruction:
    'JUMP' 'TO' LABEL (
        'ON' (
            'NONE' |
            'TRUE' |
            'FALSE'
        )
    )?
;

// Push a literal component, constant or parameter onto the component stack,
// or push the handler address for the current exception handlers onto the
// handler stack.
pushInstruction:
    'PUSH' (
        'HANDLER' LABEL |
        'LITERAL' LITERAL |
        'CONSTANT' SYMBOL |
        'ARGUMENT' SYMBOL
    )
;

// Pull whatever is currently on top of the handler or component stack off
// and either discard it or use it accordingly.
pullInstruction:
    'PULL' (
        'HANDLER' |
        'COMPONENT' |
        'RESULT' |
        'EXCEPTION'
    )
;

// Load onto the component stack a register value, message bag, document or contract
loadInstruction:
    'LOAD' (
        'REGISTER' |
        'DOCUMENT' |
        'CONTRACT' |
        'MESSAGE'
    ) SYMBOL
;

// Save the top of the component stack to a register, message bag, document or contract
saveInstruction:
    'SAVE' (
        'REGISTER' |
        'DOCUMENT' |
        'CONTRACT' |
        'MESSAGE'
    ) SYMBOL
;

// Drop a register value, message bag, document or contract
dropInstruction:
    'DROP' (
        'REGISTER' |
        'DOCUMENT' |
        'CONTRACT' |
        'MESSAGE'
    ) SYMBOL
;

// Call the specified intrinsic function using the [0..3] arguments that
// are on the component stack. The resulting value of the invocation
// replaces the arguments that were on the top of the component stack.
callInstruction:
    'CALL' SYMBOL (
        'WITH' (
            '1' 'ARGUMENT' |
            NUMBER 'ARGUMENTS'
        )
    )?
;

// Send a message with an optional list of arguments to the local component or
// committed contract whose name is on top of the component stack. If the
// recipient is a named contract, a new procedure context containing the
// message, arguments, and contract name is placed in a bag to be executed
// by the next available processor. Otherwise, the current processor loads the
// bytecode for the procedure associated with the message defined in the
// component's type definition into a new procedure context and begins
// executing it using the target component and array of arguments.  When the
// new procedure context completes its execution, the resulting value replaces
// the component and array of arguments that were on the top of the component
// stack.
sendInstruction:
    'SEND' SYMBOL 'TO' (
        'COMPONENT' ('WITH' 'ARGUMENTS')? |
        'DOCUMENT' ('WITH' 'ARGUMENTS')?
    )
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

LITERAL: '`' ('\\`' | CHARACTER)*? '`';

SYMBOL: '$' IDENTIFIER ('-' NUMBER)?;

EOL: '\r'? '\n';

// remove white space
SPACE: ('\t'..'\r' | ' ') -> channel(HIDDEN);

COMMENT: '--' ~[\r\n]*;

fragment
IDENTIFIER: ('a'..'z'|'A'..'Z') ('a'..'z'|'A'..'Z'|'0'..'9')*;

fragment
CHARACTER: .;

```