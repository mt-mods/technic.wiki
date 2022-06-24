# Technic Plus

See [README.md](https://github.com/mt-mods/technic/blob/master/README.md) for basic introduction and overview of Technic Plus modpack.

![integration-test](https://github.com/mt-mods/technic/workflows/integration-test/badge.svg)
![luacheck](https://github.com/mt-mods/technic/workflows/luacheck/badge.svg)
![mineunit](https://github.com/mt-mods/technic/workflows/mineunit/badge.svg)
![mtinfo](https://github.com/mt-mods/technic/workflows/mtinfo/badge.svg)
![](https://byob.yarr.is/mt-mods/technic/coverage)
[![License](https://img.shields.io/badge/license-LGPLv2.0%2B-purple.svg)](https://www.gnu.org/licenses/old-licenses/lgpl-2.0.en.html)
[![ContentDB](https://content.minetest.net/packages/mt-mods/technic_plus/shields/downloads/)](https://content.minetest.net/packages/mt-mods/technic_plus/)

# Table of contents

* User documentation for players
  * [Resources](./technic/doc/resources.md)
  * [Substances](./technic/doc/substances.md)
  * [Processes](./technic/doc/processes.md)
  * [Chests](./technic/doc/chests.md)
  * [Radioactivity](./technic/doc/radioactivity.md)
  * [Electrical power](./technic/doc/power.md)
  * [Powered machines](./technic/doc/machines.md)
  * [Generators](./technic/doc/generators.md)
  * [Forceload anchor](./technic/doc/anchor.md)
  * [Digilines](./technic/doc/digilines.md)
  * [Mesecons](./technic/doc/mesecons.md)
  * [Tools](./technic/doc/tools.md)
* API documentation for modders
  * [API](./technic/doc/api.md)

# Chat commands

| Command                               | Description
| ------------------------------------- | --------------------
| /technic_get_active_networks [minlag] | List all active networks with additional network data
| /powerctrl [on\|off]                  | Enable/disable technic power distribution globally, stops globalstep execution but does not remove any data.
| /technic_flush_switch_cache           | Stops all active networks, networks in active areas will restart immediately.
| /technic_clear_network_data           | Removes all networks and network nodes from the cache
