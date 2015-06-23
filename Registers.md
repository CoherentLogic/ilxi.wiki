## Registers


```
        15              0            
       +--------+--------+
PC     |                 | Program Counter
       +--------+--------+

        15              0
       +--------+--------+
EC     |                 | Error Code 
       +--------+--------+
       +--------+--------+
ES     |                 | Error Severity
       +--------+--------+

        15              0
       +--------+--------+
FL     |--DSPplZ GLEICOTH| Flags
       +--------+--------+

       D   Debug (if set, will break after each instruction)
       S   Sign
       P   Parity
       pl  Privilege Level
       Z   Zero
       G   Greater Than
       L   Less Than
       E   Equality
       I   Interrupt Enable
       C   Carry
       O   Overflow
       T   Trace
       H   Halt

   
        15              0
       +--------+--------+
CP     |                 | Code Page
       +--------+--------+
       +--------+--------+
DP     |                 | Data Page
       +--------+--------+
       +--------+--------+
SS     |                 | Source Page
       +--------+--------+
       +--------+--------+
DS     |                 | Destination Page
       +--------+--------+
       +--------+--------+
SP     |                 | Stack Page
       +--------+--------+

        15              0
       +--------+--------+
SO     |                 | Stack Offset
       +--------+--------+
       +--------+--------+
BP     |                 | Base Pointer
       +--------+--------+

        15              0
       +--------+--------+
SI     |                 | Source Index
       +--------+--------+
       +--------+--------+
DI     |                 | Destination Index
       +--------+--------+

        15     8 7      0       
       +--------+--------+
GA     |   HA   |   LA   | General-Purpose A
       +--------+--------+
       +--------+--------+
GB     |   HB   |   LB   | General-Purpose B
       +--------+--------+
       +--------+--------+
GC     |   HC   |   LC   | General-Purpose C
       +--------+--------+
       +--------+--------+
GD     |   HD   |   LD   | General-Purpose D
       +--------+--------+
       +--------+--------+
GE     |   HE   |   LE   | General-Purpose E
       +--------+--------+

      
        15              0
       +--------+--------+
GF     |                 | General-Purpose F
       +--------+--------+
       +--------+--------+
GG     |                 | General-Purpose G
       +--------+--------+
       +--------+--------+
GH     |                 | General-Purpose H
       +--------+--------+
       +--------+--------+
GI     |                 | General-Purpose I
       +--------+--------+
       +--------+--------+
GJ     |                 | General-Purpose J
       +--------+--------+
       +--------+--------+
GK     |                 | General-Purpose K
       +--------+--------+
       +--------+--------+
GL     |                 | General-Purpose L
       +--------+--------+
       +--------+--------+
GM     |                 | General-Purpose M
       +--------+--------+
       +--------+--------+
GN     |                 | General-Purpose N
       +--------+--------+
       +--------+--------+
GO     |                 | General-Purpose O
       +--------+--------+
       +--------+--------+
GP     |                 | General-Purpose P
       +--------+--------+

```