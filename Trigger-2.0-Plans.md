High Level Objectives
 - We want to move trigger to a driver based model (hence napalm / netmiko)
 - Python 3 (possibly removing python 2)
 - We want to hide more of the internals
 - We want to increase user accessibility
 - OpenWrt Support
 - Automated Testing and CI

Performance Benchmarking

 - Base test of show ver/show run
 - a few hundred devices with variable latency (dsl/cellular, IOS devices)
 - a few hundred devices in a Low Latency Environment (gig/10 G ethernet)

 - Current Stock Trigger
 - Twisted + Napalm
 - Asyncio + Napalm
 - Netmiko
 - Trigger + Asyncio
 - Crochet library (Test if we stick with twisted/trigger)

Connection Persistance / On Device Event Loop
 - Connection to the device is persisted until closed, or until it times out
 - otherwise when new commands are provided for the device they will be executed
 - processing responses as they are returned

Connection Timeout Issues
 - Seem to have more timeouts when connecting to larger numbers of devices simultaneously
 - johnfzc will test the connection timeout bug on current code to confirm how timeouts are impacted, increasing 
 - Issue #207 - add details

Unused / Underdocumented Features
 - ACLs - Split out and removed
 - load_acl can be run from cron, can do periodic executions
 - 	Change Management Windows / Bounce Windows - need to be kept, better docked and explained
 - "Trigger" umbrella CLI util w/ sub-commmands 
  - (e.g. "trigger init" to setup a new env
  - "trigger go" to connect to a device (replaces "gong") (maybot not two commands for this one, we'll see)
 - remove unused code elements

Backlog
 - Ubuntu Quick Start Guide - johnfzc
 - Stop hard coding telnet access for backup, issue #197
 - Command responses should actually be a list of tuples rather than a dictionary of commands and responses, this is a big change, will be done with a variable or in 2.0 depending on scope of 2.0 changes
  - potentially do deprecation warnings like jango


Cool Stuff
 - https://github.com/rkern/line_profiler
 `- N1 by byls mail client where is this codey?
