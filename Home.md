### Boot process

  * [bootasm.S](https://github.com/tyfkda/xv6-public/blob/master/bootasm.S)
  * [bootmain.c: bootmain()](https://github.com/tyfkda/xv6-public/blob/master/bootmain.c#L18)
  * [entry.S](https://github.com/tyfkda/xv6-public/blob/master/entry.S)
  * [main.c: main()](https://github.com/tyfkda/xv6-public/blob/master/main.c#L18)
  * [proc.c: userinit()](https://github.com/tyfkda/xv6-public/blob/master/proc.c#L121) -> Spawn "initcode" proc
  * [main.c: mpmain()](https://github.com/tyfkda/xv6-public/blob/master/main.c#L52)
  * [proc.c: scheduler()](https://github.com/tyfkda/xv6-public/blob/master/proc.c#L323)
  * [initcode.S](https://github.com/tyfkda/xv6-public/blob/master/initcode.S)
  * [init.c: main()](https://github.com/tyfkda/xv6-public/blob/master/init.c#L11) -> Exec "sh" (Loop forever)
  * [sh.c: main()](https://github.com/tyfkda/xv6-public/blob/master/sh.c#L145) : Shell process


### write to stdout

  * sysfile.c: sys_write()
  * file.c: filewrite()
  * fs.c: writei()  => `return devsw[ip->major].write(ip, src, n);`
    * console.c: consoleinit()  => `devsw[1].write = consolewrite`
  * console.c: consolewrite()
  * console.c: consputc()
  * uart.c: uartputc()
  * console.c: cgaputc()


### TODOs

  * Support `>>` in shell
    * Add file append mode
  * Add mtime to file info
    * RTC
  * Analyze ELF execution sequence (How to allocate memory, etc.)
  * Check pipe function
  * POSIX

.
