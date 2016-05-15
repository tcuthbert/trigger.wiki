# Goal

This is the draft roadmap for top priority features for Trigger 2.0

# Background.

This list of to-do items and plans came from a few meetings between @jathanism, @coxely and @johnfzc at SCaLE 14x. If you're interested in helping please drop by #trigger on Freenode and let us know!

# High Level Objectives

 - We want to move Trigger to a driver-based model; potentially utilizing Napalm or Netmiko (Issue: https://github.com/trigger/trigger/issues/178)
  
   - Prototype modular driver system (e.g. SNMP, SSH)
   - Binding the upstream layer, and registering as properties/methods
   - Move .to_, .from_ methods out of Commando to NetDevice objects
   - Maintaining persistent connections (explicit open/close)
   - Action on return ASAP, not waiting for all results

     - e.g. state of another device could affect another
     - register events/handlers on devices to other devices

 - Determine if we should stick with Twisted or switch to asyncio/trollius

 - We want to hide more of the internals and focus on streamlining the developer API

 - We want to increase user accessibility (improving the docs w/ recipes, guides)

 - OpenWRT Support (Issue: https://github.com/trigger/trigger/issues/85)

 - Automated Testing and CI of network device support "somehow" (Issue: https://github.com/trigger/trigger/issues/161)
 
- Support for different environments for devices, managing different credentials per device (Issue: https://github.com/trigger/trigger/issues/188)

 - Python 3 support; possibly dropping python 2 (Issue: https://github.com/trigger/trigger/issues/237)

## Feb 2016 Prototype

Focus on prototyping pluggable driver layer, moving to/parse stuff from Commando into NetDevice objects.

- NAPALM as driver layer
- Collect interface information from 2 platforms (Juniper, Cisco IOS, IOS-XE)

Here's a diagram showing the current proposed model:

![](https://www.lucidchart.com/publicSegments/view/d6cb124a-2dff-474a-889f-5fc8e14b6f3d/image.png)

# Performance Benchmarking

Prior to implementing any new features, we should do a performance analysis of various event-driven I/O implementations.

The goal is to determine if we want to stick with Twisted or move to asyncio, and also to validate Napalm and/or Netmiko as drivers for device connections are feasible solutions to eliminate duplication of efforts.

As a baseline we'll perform tests of:

 - Base test of `show ver` and `show running-config`
 - A few hundred devices with variable latency (dsl/cellular, IOS devices)
 - A few hundred devices in a Low Latency Environment (gig/10 G ethernet)

Options under consideration are:

 - Current Stock Trigger
 - Twisted + Napalm/Netmiko
 - Asyncio + Napalm/Netmiko
 - Replace Twisted w/ Asyncio
 - Iplementation of [Crochet](https://crochet.readthedocs.org/en/latest/) to run the Twisted reactor in its own background thread (Test if we stick with Trigger + Twisted)

## Profiling

We may want to use https://github.com/rkern/line_profiler to compare different options however this tool has an extremely substantial impact on python performance and it will deeply affect test performance, it helps to understand where you are spending time but I've seen 10 times slower execution if not longer when it's in use.

# Top Priorities

## Connection Persistance / On Device Event Loop

### Synopsis

Currently utils like johnfzc's normalisation functionality are blocking, all devices must return before you can parse results and initiate subsequent actions, users want to the ability to act upon responses and parse them immediately.

### Requirements

 - Connection to the device is persisted until closed, or until it times out
 - otherwise when new commands are provided for the device they will be executed
 - processing responses as they are returned
 - multi-channel coroutines ie pub/sub
 - Complete support of all existing vendors
 - Simple user facing API for interacting with NetDevice object
 - Easy to extend

### Architecture

#### Diagram of User Interaction
![](http://i.imgur.com/K6SNoJU.png)

## Connection Timeout Issues

johnfzc has had issues with timeouts that seem to occur when connecting to more than ten devices at once, they may have been caused by old bad techniques like deferred processing

 - Seem to have more timeouts when connecting to larger numbers of devices simultaneously
 - johnfzc will test the connection timeout bug on current code to confirm how timeouts are impacted, increasing 
 - Issue #207 - add details

## Unused / Underdocumented Features

There are a number of unused or poorly documented trigger features, we need to clean them up or remove them.

 - Get rid of all `__foo__` attributions at the top of *every single file*.
 - ACLs - Split out and removed
 - load_acl can be run from cron, can do periodic executions
 - 	Change Management Windows / Bounce Windows - need to be kept, better docked and explained
 - "Trigger" umbrella CLI util w/ sub-commmands 
  - (e.g. "trigger init" to setup a new env
  - "trigger go" to connect to a device (replaces "gong") (maybot not two commands for this one, we'll see)
 - remove unused code elements

### Trigger umbrella command

We're planning the Trigger umbrella command for the 1.6 release. This will take the opportunity to start renaming and having a little fun with metaphors for the various types of operations that the Trigger CLI suite can perform from the command-line.

Metaphors:

- "get" -> "recon"
- "set" -> "load"
- "run" -> "fire"
- "connect" -> "bang"
- "check" -> "??" (We need a metaphor for this one maybe?)

The following CLI utilities will be mapped to new command actions:

- `gong` -> `trigger bang <device>`
- `gnng` -> `trigger recon nets ...`
- `run_cmds` -> `trigger fire ...`
- `load_acl` -> `trigger load acl ...`
- `load_config` -> `trigger load config ...`
- `check_access` -> `trigger check acl ...`
- `check_syntax` -> `trigger check syntax ...`

## Backlog

There are some backlogged items that need to be seen to, these are fairly minor and may not depend on 2.0

 - Ubuntu Quick Start Guide - johnfzc
 - Replace hard-dcoded telnet connection for `gong --oob`, (Issue: https://github.com/trigger/trigger/issues/197)
 - Commando results should actually be a list of 2-tuples rather than a dictionary of commands and responses
   - This is backwards-incompatible to Trigger 1.x apps
   - Will be done with a flag (default to `False`) or in 2.0 depending on scope of 2.0 changes.
 - Consider implementation of 2-release deprecation schedule similar to how Django does it (See: [Django deprecation policy](https://docs.djangoproject.com/en/1.9/internals/release-process/#deprecation-policy))
