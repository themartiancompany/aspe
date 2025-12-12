..
   SPDX-License-Identifier: AGPL-3.0-or-later

   ----------------------------------------------------------------------
   Copyright © 2023, 2024, 2025  Pellegrino Prevete

   All rights reserved
   ----------------------------------------------------------------------

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the License, or
   (at your option) any later version.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU Affero General Public License for more details.

   You should have received a copy of the GNU Affero General Public License
   along with this program.  If not, see <https://www.gnu.org/licenses/>.


==========================
aspe
==========================

----------------------------------------------------------------
asp Extended
----------------------------------------------------------------
:Version: aspe |version|
:Manual section: 1

Synopsis
========

aspe *[options]* *[packages]*


Description
===========

Reference Ur universal recipes
retrieval tool.

This program is a core component
of the Ur, Life, DogeOS and the
Human Instrumentality Project.

It depends on the Crash Bash
Library and the EVM Toolchain.


Networks
=========

All those supported by
'evm-chains-info' as
well as direct RPC addresses.


Options
============

-S  origin              Source origin ('ur', 'gur', 'archlinux',
                        'aur').
-P  publisher           Source publisher. Valid for origins
                        are 'ur' and 'gur'. For 'gur'it defaults to
                        'themartiancompany', for 'ur' to the
                        first trusted Ur publisher.
-r  revision            Target recipe revision to retrieve.
-f                      If enabled attempts to retrieve the
                        build recipes from any of the available
                        sources.
-U                      If enabled skips GPG signature check.
-o output-dir           Output directory.


Contract options
=====================

-A ur-address           Address of the UserRepository
                        contract on the network.
-V ur-version           Version of the target UserRepository
                        contract.


Credentials options
=====================

-N wallet_name          EVM wallet name.
-w wallet_path          EVM wallet file path.
-p wallet_path          EVM wallet password file.
-s wallet_seed          Standard 12-words seed phrase file.
-k api_key              Etherscan-like service key.


LibEVM options
===============

-a                      Whether to perform an authenticated
                        RPC call.
-n network              EVM network name. Accepted values
                        are all those supported by
                        evm-chains-info as well as RPC addresses.
-d deployments-dir      Contracts deployments directory.
-u                      Whether to retrieve user repository
                        address from user directory or custom
                        deployment.


Application options
====================

-h                      Displays help.
-c                      Enable color output
-v                      Enable verbose output

Bugs
====

https://github.com/themartiancompany/evm-contracts-tools/-/issues

Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.

See also
========

* evm-contract-call
* evm-contract-deployment-address
* evm-contract-deployments-dir
* evm-contract-deployment-networks
* evm-contract-deployment-versions
* evm-contracts-abi-get
* evm-wallet

.. include:: variables.rst
