This list of todos and plans comes from a few meetings between jathanism, coxely and johnfzc at scale 14x. If you're interested in helping please drop by #trigger on freenode and let us know!

High Level Objectives
 - We want to move trigger to a driver based model (hence napalm / netmiko)
 - Python 3 (possibly removing python 2)
 - We want to hide more of the internals
 - We want to increase user accessibility
 - OpenWrt Support
 - Automated Testing and CI

Performance Benchmarking

The goal is to determine if we want to stick with twisted or move to Asyncio, also to validate Napalm and/or Netmiko as drivers for device connections. As a baseline we'll perform tests of:

 - Base test of show ver/show run
 - a few hundred devices with variable latency (dsl/cellular, IOS devices)
 - a few hundred devices in a Low Latency Environment (gig/10 G ethernet)

Options under consideration are:

 - Current Stock Trigger
 - Twisted + Napalm
 - Asyncio + Napalm
 - Netmiko
 - Trigger + Asyncio
 - Crochet library (Test if we stick with twisted/trigger)

We may want to use https://github.com/rkern/line_profiler to compare different options however this tool has an extremely substantial impact on python performance and it will deeply affect test performance, it helps to understand where you are spending time but I've seen 10 times slower execution if not longer when it's in use.

Connection Persistance / On Device Event Loop

Currently utils like johnfzc's normalisation functionality are blocking, all devices must return before you can parse results and initiate subsequent actions, we want to change this so that responses and be parsed and acted upon immediately.

 - Connection to the device is persisted until closed, or until it times out
 - otherwise when new commands are provided for the device they will be executed
 - processing responses as they are returned

Connection Timeout Issues

johnfzc has had issues with timeouts that seem to occur when connecting to more than ten devices at once, they may have been caused by old bad techniques like deferred processing

 - Seem to have more timeouts when connecting to larger numbers of devices simultaneously
 - johnfzc will test the connection timeout bug on current code to confirm how timeouts are impacted, increasing 
 - Issue #207 - add details

Unused / Underdocumented Features

There are a number of unused or poorly documented trigger features, we need to clean them up or remove them.

 - ACLs - Split out and removed
 - load_acl can be run from cron, can do periodic executions
 - 	Change Management Windows / Bounce Windows - need to be kept, better docked and explained
 - "Trigger" umbrella CLI util w/ sub-commmands 
  - (e.g. "trigger init" to setup a new env
  - "trigger go" to connect to a device (replaces "gong") (maybot not two commands for this one, we'll see)
 - remove unused code elements

Backlog

There are some backlogged items that need to be seen to, these are fairly minor and may not depend on 2.0

 - Ubuntu Quick Start Guide - johnfzc
 - Stop hard coding telnet access for backup, issue #197
 - Command responses should actually be a list of tuples rather than a dictionary of commands and responses, this is a big change, will be done with a variable or in 2.0 depending on scope of 2.0 changes
  - potentially do deprecation warnings like jango

Cool Stuff
 `- N1 by byls mail client where is this codey?
