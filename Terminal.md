### Escape sequence

ESC = `0x1b`

  * Clear screen: `ESC[2J`
  * Move cursor to the top left: `ESC[H`
  * Get cursor position: `ESC[6n` => `ESC[<col>;<row>R`
    * You can try: `echo -en '\033[6n'`

.
