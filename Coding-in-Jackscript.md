coding in jackscript is a carbon copy of brainfuck ex dee, but here is the sgit

| Instruction | Description | Brainfuck equivalent |
| --- | --- | --- |
| `jack` | increment data pointer | `>` |
| `Jack` | decrement data pointer | `<` |
| `jAck` | +1 to data at current pos | `+` |
| `jacK` | -1 to data at current poss | `-` |
| `jACK` | rips ascii char based off number at current pos from throat | `.` |
| `JACk` | ask you for an ascii char | `,` |
| `JAck` | start of a loop | `[` |
| `jaCK` | end of a loop | `]` |

### how LOOps work

it loops until when it goes back to the `JAck` it chucks an oFRick abort because data at current pos == 0 == true