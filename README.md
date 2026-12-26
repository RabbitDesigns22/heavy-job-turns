# heavy-job-turns

**Many agents, one computer: heavy jobs take turns instead of fighting for the CPU.**

`heavy-job-turns` is an agent skill for Claude Code (and any agent that reads `SKILL.md` skills). You tell your sessions "one render at a time, wait your turn", but they can't see each other, so they all start. The machine sits at 100%, everything crawls, and healthy tests fail by timeout.

This skill gives every session on the computer the same line, through one small Python script.

## See the difference

> **You, to 14 sessions:** Render your video. One render at a time on this laptop.

**Without the skill:** each session guesses. In our test, the agent invented its own lock folder, in a place no other session knew about, with no order of arrival, and it would stay locked forever if the job crashed.

**With the skill:** every session runs the same command:

```bash
python scripts/turn.py run --name "render: client A" -- npx remotion render Video1 out/v1.mp4
```

It waits in line, runs when its turn comes and returns the command's own exit code. Anyone can ask who is ahead:

```text
$ python scripts/turn.py status
running    3.2 min  render: client A  (pid 4120)
waiting    1.1 min  full tests: shop app  (pid 7788)
```

**Skip it if** you run one session at a time, or your heavy work already goes to a cloud queue or CI.

**Status:** new. The script has 11 tests with real locks (order of arrival, simultaneous arrivals, slots, a killed job, giving up, exit codes). They pass on Windows 11; the macOS and Linux path is written but not tested yet. We compared answers with and without the skill on three real cases: better on the render case, the same on a timeout and on a load test measured with a busy CPU, where the agent already reasoned well. Python standard library only, local files only, no network. MIT.

## What it does

| Problem | How heavy-job-turns handles it |
|---|---|
| "Wait your turn" with no way to see whose turn it is | One shared line, first come, first served |
| A crashed job leaves the lock behind | Operating-system locks: the place frees itself when the process dies |
| The wait eats the tool's time limit | Runs in the background, and the agent does light work meanwhile |
| Tests time out because the machine is full | Check the CPU first; don't raise limits or retry on top |
| Speed numbers measured on a busy machine | Throw them away and measure again inside a turn |
| Everything goes in the line, even small things | A short table of what takes a turn and what doesn't |

## Install

With the [skills CLI](https://skills.sh):

```bash
npx skills@1.8.1 add https://github.com/RabbitDesigns22/heavy-job-turns/tree/431b800b9c5f9510b0f37055c08d914fa2b0ea4e
```

Or manually: copy `skills/heavy-job-turns/` into `~/.claude/skills/` for all your projects, or into `.claude/skills/` for one project.

It only coordinates sessions that use it, so put the command in your project rules or in the order you send.

## Works well with

- [`session-watchdog`](https://github.com/RabbitDesigns22/session-watchdog): finds the sessions that stopped halfway.
- [`model-per-chat`](https://github.com/RabbitDesigns22/model-per-chat): the right model for each session.

## Español

**Muchos agentes en una sola computadora: los trabajos pesados se turnan.** Les dices a tus chats "un render a la vez, espera tu turno", pero ninguno ve a los demás y arrancan todos. La máquina se queda al 100 %, todo va lento y fallan pruebas que estaban bien.

Con esta skill, todos los chats usan la misma fila: el trabajo espera, corre cuando le toca y, si se cae, su lugar se libera solo. También le enseña al agente a mirar si la máquina está llena antes de culpar al código, subir tiempos de espera o repetir.

Instalar: `npx skills@1.8.1 add https://github.com/RabbitDesigns22/heavy-job-turns/tree/431b800b9c5f9510b0f37055c08d914fa2b0ea4e`
