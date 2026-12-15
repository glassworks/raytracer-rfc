# 0. Overview

| | |
|---|---|
| Status | Draft |
| Version | 0.1 |
| Editors | One per group: name and group |

## Summary

The editors write it last: the farm in ten lines.

## The client's requirements

These come from the client and are not open to discussion. Every part of this RFC MUST satisfy them.

1. **One controller, many workers.** A worker starts knowing only the controller's address and who it belongs to: its group's name and its student's GitHub login. It connects to that address, over TCP, in the clear, and to nothing else. A controller never connects to a worker, and never relies on a worker's network address: in the studio, every worker reaches the controller through the client's [gateway](../client/gateway/), which records who rendered what.
2. **Any worker works for any controller.** Everything that goes between them follows this RFC.
3. **Only the controller is given the scene.** Workers learn everything else from it.
4. **Workers come and go.** A worker may start before the controller, join during a render, or disappear at any moment without warning: a crash, a freeze, a lost network. A worker is started once, and serves every render after it: when its controller goes away, it waits for the next, and tries to connect again at most once a second.
5. **No tile is lost.** The work of a worker that disappears is given to another worker within 30 seconds. The render finishes, complete and correct, as long as one worker is left. A worker that comes back is used again.
6. **The controller shows what's happening.** During the render: who is connected, and the progress. At the end, a summary: who connected, how the work was shared out, how long each part took, what failed and what was done about it.
7. **The controller keeps a record.** For each render, it saves the final image as PNG, and a report in the format of part 06, in `runs/` at the root of its project.
8. **Every result is checked.** Each result is compared with a reference image, with the criteria of part 07.
9. **No shortcuts.** A worker renders every piece of work it accepts: no results kept from an earlier render.
10. **In C++, in each group's project, run the client's way.** Every controller and every worker runs from its group's tag `m3`, in the project's own dev container, a Docker container:
    - the client builds the container's image from `.devcontainer/`, then runs `make build` in it. Features, Docker Compose and commands such as `postCreateCommand` are not run: everything the build needs is in the Dockerfile. The code runs as an ordinary user, not root;
    - `make worker CONTROLLER=host:port GROUP=name LOGIN=login` starts a worker;
    - `make controller SCENE=file PORT=port` starts a controller. It listens on that port on every interface, `0.0.0.0`, and starts the render by itself, without waiting for a keyboard. The scene's folder, with its models, is read-only;
    - once built, neither command downloads anything: the studio's network has no internet.

The client approves parts 06 and 07.

## Terms

The other parts use these words with this meaning only.

| Term | Meaning |
|---|---|
| Controller | The program that is given the scene. It cuts the image into tasks, gives them to workers, puts the results together, and saves the image and the report. Started with `make controller`. |
| Worker | A program that renders the tasks a controller gives it, and sends back the results. It knows only the controller's address, its group and its login. Started once with `make worker`, it serves every render after it. |
| Render | One run of a controller on one scene: from the moment it accepts the scene to the moment it has saved the image and the report. |
| Scene | A scene file in the format of part 01, with the OBJ models it names. Only the controller is given it. Part 04 says how workers receive it. |
| Task | One piece of the image that the controller gives to one worker to render. Part 04 defines it. |
| Tile | The piece of the image of one task. "No tile is lost" means every piece of the image ends up rendered. |
| Attempt | One sending of a task to one worker. A task given again to another worker is a new attempt of the same task. |
| Result | What a worker sends back for one task: the pixels of that piece, as bytes. Part 04 defines it. |
| Report | The record of one render, saved by the controller in that render's folder in `runs/`, in the format of part 06. |
| Gateway | The client's relay between the workers and the controller. Every worker connects through it, and it records who rendered what. |
