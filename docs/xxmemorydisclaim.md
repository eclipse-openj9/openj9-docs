<!--
* Copyright (c) 2017, 2026 IBM Corp. and others
*
* This program and the accompanying materials are made
* available under the terms of the Eclipse Public License 2.0
* which accompanies this distribution and is available at
* https://www.eclipse.org/legal/epl-2.0/ or the Apache
* License, Version 2.0 which accompanies this distribution and
* is available at https://www.apache.org/licenses/LICENSE-2.0.
*
* This Source Code may also be made available under the
* following Secondary Licenses when the conditions for such
* availability set forth in the Eclipse Public License, v. 2.0
* are satisfied: GNU General Public License, version 2 with
* the GNU Classpath Exception [1] and GNU General Public
* License, version 2 with the OpenJDK Assembly Exception [2].
*
* [1] https://www.gnu.org/software/classpath/license.html
* [2] https://openjdk.org/legal/assembly-exception.html
*
* SPDX-License-Identifier: EPL-2.0 OR Apache-2.0 OR GPL-2.0-only WITH Classpath-exception-2.0 OR GPL-2.0-only WITH OpenJDK-assembly-exception-1.0
-->

# -XX:\[+|-\]MemoryDisclaim

**Linux&reg; only**

This option enables or disables the return of some of the unused physical memory pages back to the operating system.

## Syntax

        -XX:[+|-]MemoryDisclaim

|   Setting               |   Effect |  Default                                                                                   |
|-------------------------|----------|:------------------------------------------------------------------------------------------:|
|  `-XX:+MemoryDisclaim`  |  Enable  |   :fontawesome-solid-check:{: .yes aria-hidden="true"}<span class="sr-only">yes</span>     |
|  `-XX:-MemoryDisclaim`  |  Disable |                                                                                            |

## Explanation

OpenJ9 supports memory disclaiming, which allows the VM to release physical memory that is associated with some of its internal data structures when those data structures are unlikely to be used soon.

This feature is enabled by default. It can be disabled with the `-XX:-MemoryDisclaim` option. If both `-XX:+MemoryDisclaim` and `-XX:-MemoryDisclaim` are specified, the option that is specified last takes precedence.

Some preliminary Checkpoint/Restore In Userspace (CRIU) support is available for the memory disclaiming feature. You can specify `-XX:-MemoryDisclaim` post-restore to disable disclaiming on a checkpoint which had disclaiming enabled. However, you cannot enable disclaiming for an application for which this feature was disabled before the checkpoint.

Memory disclaiming is supported only on Linux operating system. On all other operating systems, disclaiming is disabled and this option has no effect.

## See also

- [CRIU support](criusupport.md)
- [`-XX:DisclaimDir`](xxdisclaimdir.md)

<!-- ==== END OF TOPIC ==== xxmemorydisclaim.md ==== -->
