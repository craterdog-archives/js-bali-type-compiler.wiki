<img src="https://craterdog.com/images/CraterDogLogo.png" width="50%">

### Welcome
You have arrived at version 2 of the _Bali Type Compiler™_ project.  This project provides an API that can
be used to compile the procedures defined in a type document into _bytecode_ associated with each procedure
such that the bytecode can be run on the
[Bali Virtual Machine™](https://github.com/craterdog-bali/js-bali-virtual-machine/wiki).  The type compiler
is built using the
[_Bali Component Framework™_](https://github.com/craterdog-bali/js-bali-component-framework/wiki). _Note:
This project is currently being upgraded to version 2 of the component framework and is not yet ready for
prime-time._

![Pyramid](docs/images/BaliPyramid.png)

Type documents are defined using
[Bali Document Notation™](https://github.com/craterdog-bali/js-bali-component-framework/wiki/Document-Notation)
to describe the attributes that make up documents of that type as well as the messages that that type of
document can receive and process using the
[Bali Virtual Machine™](https://github.com/craterdog-bali/js-bali-virtual-machine/wiki).

Version 2 will be the first stable version of the type compiler. There will likely be some bugs remaining
in the code so watch for _minor releases_ which fix bugs and add functionality, and for _emergency bug patches_.
Minor releases (e.g. v2.x) and emergency bug patches (e.g. v2.x.y) should **never break** the public interface
for the type compiler.

### An Example Type Document
To whet your appetite, here is a short example of a type document that implements the
[Tower of Hanoi](https://en.wikipedia.org/wiki/Tower_of_Hanoi) game.  The type compiler will compile the
procedures into assembly instructions that will then be turned into bytecode.
```
[
    $description: "
        This class encapsulates a /Tower of Hanoi/ game with three pegs (A, B, and C) and a
        parameterized number of disks. To play the game do the following:
         # Initialize a game with 3 disks.
        `
        $game := [:](
            $type: /bali/examples/TowerOfHanoi/v1
            $numberOfDisks: 3
        )
        `
         # Play the game.
        `game.play()`
        
        The output should be:
        `
         1. Move top disk on peg A to peg C
         2. Move top disk on peg A to peg B
         3. Move top disk on peg C to peg B
         4. Move top disk on peg A to peg C
         5. Move top disk on peg B to peg A
         6. Move top disk on peg B to peg C
         7. Move top disk on peg A to peg C
        `
    "(
        $mediatype: "application/bsmd"
    )
    $parameters: [
        $numberOfDisks: [
            $description: "The number of disks."
            $type: /bali/elements/Number/v1($range: [1..infinity])
            $default: 5
        ]
    ]
    $attributes: [
        $pegs: [
            $description: "The three pegs (A, B and C) that are used to hold the disks."
            $type: /bali/collections/Catalog/v1(
                $keyType: /bali/elements/Symbol/v1
                $valueType: /bali/collections/Stack/v1(
                    $itemType: /bali/elements/Number/v1($range: [1..infinity])
                )
            )
        ]
        $steps: [
            $description: "The steps needed to move the disks."
            $type: /bali/collections/List/v1(
                $itemType: /bali/elements/Text/v1
            )
        ]
    ]
    $procedures: [
        $play: [
            $description: "This procedure causes the game to (re)initialize itself and play the game."
            $result: /bali/collections/Catalog/v1(
                $keyType: /bali/elements/Number/v1($range: [1..infinity])
                $valueType: /bali/elements/Text/v1
            )
            $source: {
                target[$pegs] := [
                    "peg A": [](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1($range: [1..infinity])
                        )
                    )
                    "peg B": [](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1($range: [1..infinity])
                        )
                    )
                    "peg C": [](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1($range: [1..infinity])
                        )
                    )
                ]
                target[$steps] := []
                with each $n in [numberOfDisks..1] do {
                    target[$pegs, "peg A"].push(n)
                }
                target.moveTower(
                    numberOfDisks
                    "peg A"
                    "peg C"
                    "peg B"
                )
                return target[$steps].asCatalog()
            }
        ]
        $moveTower: [
            $description: "This procedure causes the game to move a tower of disks of a certain height from one peg to another peg using a third peg as a buffer."
            $parameters: [
                $height: [
                    $description: "The height of the tower to be moved."
                    $type: /bali/elements/Number/v1($range: [1..infinity])
                ]
                $fromPeg: [
                    $description: "The peg from which the disks originate."
                    $type: /bali/elements/Text/v1
                ]
                $toPeg: [
                    $description: "The peg to which the disks should be moved."
                    $type: /bali/elements/Text/v1
                ]
                $withPeg: [
                    $description: "The peg to use to buffer the disks during the move."
                    $type: /bali/elements/Text/v1
                ]
            ]
            $source: {
                if height then {
                    target.moveTower(height - 1, fromPeg, withPeg, toPeg)
                    target.moveDisk(fromPeg, toPeg)
                    target.moveTower(height - 1, withPeg, toPeg, fromPeg)
                }
            }(
                $height: /bali/elements/Number
                $fromPeg: /bali/elements/Symbol
                $toPeg: /bali/elements/Symbol
                $withPeg: /bali/elements/Symbol
            )
        ]($access: $private)
        $moveDisk: [
            $description: "This procedure causes the game to move the top disk from one peg to another."
            $parameters: [
                $fromPeg: [
                    $description: "The peg from which the disk originates."
                    $type: /bali/elements/Text/v1
                ]
                $toPeg: [
                    $description: "The peg to which the disk should be moved."
                    $type: /bali/elements/Text/v1
                ]
            ]
            $source: {
                $disk := target[$pegs, fromPeg].pop()
                target[$pegs, toPeg].push(disk)
                target[$steps].append(
                    "Move disk {disk} from {fromPeg} to {toPeg}."
                )
            }(
                $fromPeg: /bali/elements/Symbol
                $toPeg: /bali/elements/Symbol
            )
        ]($access: $private)
    ]
](
    $type: /bali/abstractions/Class/v1
    $name: /bali/examples/TowerOfHanoi/v1
    $tag: #1M9WB8VXAWP8A0T1K3MHWD4ZFBM3MG7T
    $version: v1
    $permissions: /bali/permissions/public/v1
    $previous: none
)
```

### In Summary
The Bali Type Compiler™ generates bytecode that can be run on the
[Bali Virtual Machine™](https://github.com/craterdog-bali/js-bali-virtual-machine/wiki).

To dive in deeper on the parts of the type compiler that interest you most, click on links listed in
the side bar in the upper right corner [↗️](Home) of this page.
