### Boot process

  * bootasm.S
  * bootasm.c: bootmain()
  * entry.S
  * main.c: main()
  * proc.c: userinit() -> Spawn "initcode" proc
  * main.c: mpmain()
  * proc.c: scheduler()
  * initcode.S
  * init.c: main() -> Exec "sh"
  * sh.c: main()

.
