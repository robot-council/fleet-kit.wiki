Operator tools for a [Robot Council](https://github.com/robot-council/core) fleet. `seat-stage` brings a machine's seats back, resumed and joined to the fleet; `seat-pace` says whether the fleet's usage allowance is being spent faster or slower than a straight line to its reset. The code, the install instructions and what has and has not been verified are in the [repository README](https://github.com/robot-council/fleet-kit#readme).

## Pages

- [Getting started](Getting-started): for an operator. Install, keep your configuration in a private repository, point the tools at it, stage a machine's seats, pace the allowance, restart after a reboot, update.
- [Coordinator guide](Coordinator-guide): for whoever decides what the seats do. Who does what, how a verdict reaches a person, writing the policy, what a restart does to seats and tasks, and an adoption checklist.
- [Restarting a machine's seats](Restarting-a-machines-seats): the seats file, Codex seats, the first prompt, the command line, start modes, which process holds a conversation, `check` and `collect`, and what has been measured.
- [Pacing a usage allowance](Pacing-a-usage-allowance): the line, the commands, the log, running it on a schedule, a second machine reading when the first is down, and platform support.

The pacing policy you copy into your own configuration repository is a file, not a page: [`examples/pacing-policy.example.md`](https://github.com/robot-council/fleet-kit/blob/main/examples/pacing-policy.example.md).

## About this wiki

These pages are the documentation for fleet-kit. They are not in the Composer package, so an installed copy has no offline docs. A fleet-kit release refreshes them. Changing the tools themselves is a contribution to the [repository](https://github.com/robot-council/fleet-kit/issues).
