# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Author: Hannes Schulz <schulz@ais.uni-bonn.de>

__NVCC__ is a CUDA Compiler from nVidia.  See [the project's page][0]
for details.

## Checker options

The following options are supported:

<dl>
<dt>g:syntastic_cuda_check_header (boolean; default: 0)</dt>
<dd>Turn this on to check header files. The checker then creates an empty file <code>.syntastic_dummy.cu</code> in the base
directory of the file being checked.</dd>
<dt>g:syntastic_cuda_config_file (string; default: '.syntastic_cuda_config')</dt>
<dd>File containing additional compilation flags to be passed to the checker, [[one option per line|Configuration-Files]].</dd>
</dl>

[0]: https://developer.nvidia.com/cuda-llvm-compiler

