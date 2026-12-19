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

# Aspe

Reference
[Ur](
  https://ur.humaninstrumentalityproject.org)
application store universal recipes
retrieval tool.

This program is a core component
of the Ur,
[Life](
  https://github.com/archiso-profiles/tree/master/life),
[DogeOS](
  https://dogeos.humaninstrumentalityproject.org)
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
  https://ur.humaninstrumentalityproject.org)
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

A package stub has also been released on NPM as `asp-extended` which
is published on
[`aspe.js`](
  https://github.com/themartiancompany/aspe.js)
which can be installed with

```bash
npm \
  install \
    asp-extended
```

### Documentation

Ur application store documentation in HTML format
can be consulted on
[`ur.docs.humaninstrumentalityproject.org`](
  https://ur.docs.humaninstrumentalityproject.org);
a mirror of the HTML documentation is on
[`ur-docs`](
  https://github.com/themartiancompany/ur-docs)
repository's
[Github Pages](
  https://themartiancompany.github.io/ur-docs).

#### Manuals

Manual entries for the `aspe`
can be consulted using the `man` utility and are
automatically installed with the program.

```bash
man \
  aspe
```

The program manuals can be browsed in HTML format on
[`aspe.man.humaninstrumentalityproject.org`](
  https://aspe.man.humaninstrumentalityproject.org).

A mirror of the
[`man`](
  https://github.com/themartiancompany/aspe-man)
submodule repository containing manuals' source
code is on The Martian Company's
[Github Pages](
  https://themartiancompany.github.io/aspe-man). 


## License

This program is released by Pellegrino Prevete
under the terms of the
[GNU Affero General Public License version 3](
  COPYING).
