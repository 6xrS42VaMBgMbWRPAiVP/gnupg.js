[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

[comment]: <> (You should have received a copy of the)
[comment]: <> (GNU Affero General Public License)
[comment]: <> (with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)


# GNU Privacy Guard Javascript implementation (GNUPG.js)

Javascript implementation of GNUPG using
OpenPGPJS and GNUPG itself intended to be
compatible with GNUPG.

The reason this implementation is being written
is to minimize code changes in
[EVM GNUPG](
  https://github.com/themartiancompany/evm-gnupg),
reference implementation of the *OpenPGP on Ethereum*
specification.

GNUPG.js allows for using different pgp backends
and it's compatible with both LibrePG and IETF
keys.

## Installation

The program in this source repo
can be installed from source using GNU Make.

```bash
make \
  install
```

The program has been officially published on the
the uncensorable
[Ur](
  https://github.com/themartiancompany/ur)
user repository and application store as
`gnupg.js`.
The source code is published on the
[Ethereum Virtual Machine File System](
  https://github.com/themartiancompany/evmfs)
so it can't possibly be taken down.

To install it from there just type

```bash
ur \
  nodejs-gnupg
```

A censorable HTTP Github mirror of the recipe published there,
containing a full list of the software dependencies needed to run the
tools is hosted on
[nodejs-gnupg-ur](
  https://github.com/themartiancompany/nodejs-gnupg-ur).

Be aware the mirror could go offline any time as Github and more
in general all HTTP resources are inherently unstable and censorable.

### Documentation

Upon installation, manual can be consulted by typing:

```bash
  man \
    gpg.js
```

Notes and other documentation are in the
[`docs`](
  docs)
source tree directory and installed onto the
`<data_dir>/doc/evmfs` directory.

You can consult the manual from an online mirror of this
repository. The `rst` source files are located in the `man`
directory.

## License

This program is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
