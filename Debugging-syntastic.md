Syntastic can log a trace of its main activities to Vim's message buffer (see
`:help message-history`).  Logging is enabled by setting the global variable
`g:syntastic_debug` to the sum of one or more of the following flags:

| Value | Meaning |
|:-----:|:--------|
|  1    | trace general workflow             |
|  2    | dump location lists                |
|  4    | trace notifiers                    |
|  8    | trace autocommands                 |
| 16    | dump options                       |
| 32    | trace running of specific checkers |
