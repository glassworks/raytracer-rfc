# 5. Failures

Status: Draft

## Questions this part must answer

- How does the controller know a worker is still alive?
- What starts the client's 30-second reassignment timer, and how does the controller meet the deadline?
- What happens to the work of a lost worker?
- A result that arrives after its task was given to someone else, or twice: what does the controller do?
- A worker that comes back: new, or the same?
- Slow workers near the end of a render: MAY the controller give their work to others too?

## Specification

This draft answers only the reassignment deadline.

### Reassignment deadline

For a worker with an unfinished tile, the controller MUST measure both the 15-second silence timeout and the 30-second reassignment deadline in [requirement 5](00-overview.md#the-clients-requirements) from the time it received that worker's last complete, valid protocol message. An incomplete frame leaves both timers unchanged. The controller MUST declare the worker lost when the silence timeout expires, or immediately if the connection closes first.

When a worker is declared lost, the controller MUST give its unfinished tile priority over new work. Under the pull model in [Part 04](04-tasks-and-results.md), the controller MUST send the replacement `task` in response to a `ready` from another worker. If no such worker is ready, the tile MUST stay queued for the next eligible `ready` while it remains unfinished, including if the deadline has elapsed.

The controller MUST finish sending the replacement `task` within the 30-second deadline. That send marks reassignment. The replacement attempt then follows the normal rendering rules.

## Examples

At t=0, the controller receives the last complete, valid message from worker A. At t=12 s, it receives only the length prefix of A's next message, and the frame remains incomplete. The controller declares A lost at t=15 s. Worker B sends `ready` at t=20 s and is sent the unfinished tile immediately. B returns a valid result at t=34 s. Reassignment happened at t=20 s, before the deadline at t=30 s.

## Rationale

The last complete, valid message is an event the controller can observe. It gives the same timing rule for a silent connection and one that stalls partway through a frame. After a silence timeout, the remaining 15 seconds cover both waiting for another worker's `ready` and sending the replacement `task`. Part 04's tile-sizing rule limits how long a healthy worker stays busy before it can request work again.
