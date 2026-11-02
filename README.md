[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (-------------------------------------------------------------)
[comment]: <> (Copyright © 2023, 2024, 2025  Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (-------------------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the GNU Affero)
[comment]: <> (General Public License as published by the Free)
[comment]: <> (Software Foundation, either version 3 of the License.)

[comment]: <> (This program is distributed in the hope that it will be useful,)
[comment]: <> (but WITHOUT ANY WARRANTY; without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the)
[comment]: <> (GNU Affero General Public License for more details.)

[comment]: <> (You should have received a copy of the GNU Affero General Public)
[comment]: <> (License along with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# Aspe

Reference
[Ur](
  https://github.com/themartiancompany/ur)
application store universal recipes
retrieval tool.

This program is a core component
of the Ur,
[Life](
  https://github.com/archiso-profiles/tree/master/life),
[DogeOS](
  https://github.com/themartiancompany/dogeos)
and the
[Human Instrumentality Project](
  https://humaninstrumentalityproject.org).

As many other *hip* softwares,
by itself the name *aspe*  has many
meanings:

- it is a pun on
  [`asp`](
    https://github.com/archlinux/asp),
  the old Arch Linux source management tool,
  so while no indication is given about the
  exact meaning of the *asp* acronym (probably
  Arch Linux Source Provider) nor they share
  any code, *aspe* can be read as *asp extended*;
- it is an attempt to lighten up the discourse on
  [Asperger's syndrome](
    https://en.wikipedia.org/wiki/Asperger_syndrome);
- in Italian *aspè* means 'wait';
- other meanings become apparent when using the
  program in combination with other *hip* tools.

## Installation

The program in this source repo
can be installed from source using GNU Make.

```bash
make \
  install
```

The software has been officially published on the
the uncensorable
[Ur](
  https://github.com/themartiancompany/ur)
user repository and application store as
`aspe`.
The source code is published on the
[Ethereum Virtual Machine File System](
  https://github.com/themartiancompany/evmfs)
so it can't possibly be taken down.

To install it from there just type

```bash
ur \
  "aspe"
```

A censorable HTTP Github mirror of the recipe published there,
containing a full list of the software dependencies needed to run the
tools is hosted on
[aspe-ur](
  https://github.com/themartiancompany/aspe-ur).

Be aware the mirror may not be updated could go offline any time as
Github and more in general all HTTP resources are inherently
unstable and censorable.

## License

This program is released under the GNU Affero General
Public License version 3.
