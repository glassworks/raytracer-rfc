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

### Reassignment deadline

To meet the 30-second deadline in [requirement 5](00-overview.md#the-clients-requirements), the controller MUST send the complete replacement `task` message to another worker within that deadline. [Part 04](04-tasks-and-results.md) defines the `task` message. The replacement worker may return its result after the deadline.

## Examples

Worker A freezes at t=0. Worker B becomes available at t=20 s, and the controller sends it the unfinished tile immediately. B returns a valid result at t=34 s. The controller meets the deadline by reassigning the tile at t=20 s.

## Rationale

The deadline measures how quickly the controller moves unfinished work to another worker. The time needed to render the tile depends on the scene and the replacement worker.
