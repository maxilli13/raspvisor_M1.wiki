Voici une fonction :


[el2_entry](https://github.com/maxilli13/raspvisor_M1/blob/eec39f5cd91165286d48031a6df5e85c6db9be76/src/boot.S#L38-L127)
```C
adr x0, bss_begin
  adr x1, bss_end
  sub x1, x1, x0
  bl  memzero
```