# fleet-top

A live view, in the terminal, of what an [Infinitary](https://getinfinitary.com) fleet runs on a Linux
computer: the first mate, the app, each crew task, the heavy-run line and the containers, with what
each is doing, its processor and memory use, and how long it has run. It only reads. Written in
[Blood](https://github.com/anomalyco/blood).

![fleet-top showing an invented fleet: five crew tasks, three heavy runs and three containers](docs/fleet-top.png)

The picture shows `fleet-top --demo`, an invented fleet.

## Run it

You need Linux and Blood 0.0.19:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.19
git clone https://github.com/jeffrydegrande/fleet-top
cd fleet-top
./fleet-top --demo
```

The first start builds the program, which takes a few seconds. If you already have a newer Blood, skip
the first line: `./fleet-top` asks to download 0.0.19 beside it. The demo needs nothing else. For your
own fleet, run it on the computer where Infinitary runs. Task names need the `sqlite3` command, and
container names need `docker`; without them the rest still shows.

```sh
./fleet-top                # live screen
./fleet-top --once         # print one look and stop
./fleet-top --once --all   # the same, with the processes of every group
./fleet-top --demo         # an invented fleet, to try the screen
```

| Key | What it does |
| --- | --- |
| Up, down, page up, page down, home, end | Choose a line |
| Enter or space | Show or hide the processes of the chosen line |
| s | Sort by processor, memory or time |
| p | Hold the screen still, or let it move again |
| q | Quit |

## What it reads

It stops nothing and changes nothing. Every 2 seconds it reads `/proc` and the heavy-run line's file,
`~/.config/infinitary/load/holds.json`. Every 6 seconds it also runs `sqlite3 -readonly` on the app's
own task record for task names and latest progress (only while the app has it open, so no file is
created beside it), and `docker ps` for container names. When one of
these does not answer, the screen says which names are missing and shows the rest.

It never opens a process's environment. A command line can hold a password, so only
`src/words.blood` looks at one. What leaves that file is the program's own name and one of a fixed
list of wordings, such as "Go tests" or "Works with Git". To add a tool, add its name there.

## What the numbers mean

- **CPU** counts one processor as 100%, so a group can go above it. A dash means none since the last
  look.
- **Memory** is what a process holds for itself. Shared and swapped-out memory is left out, so it is
  lower than what other tools show.
- **Time** is the age of the oldest process in the group. For a heavy run it is how long it has run,
  or how long it has waited.
- **Colors** show load. For a group or process, green is light use, amber is one whole processor or an
  eighth of the memory, and red is half the computer. At the top, amber starts at three quarters in
  use and red at nine tenths. A heavy run that waits is amber too. Set `NO_COLOR=1` to turn colors off.
- A heavy run's processes also count in its task, because they belong to both.

## Work on it

```sh
export BLOOD_TOOLCHAIN=0.0.19   # only with a newer Blood
blood check
blood test
blood lint
```

`src/demo.blood` holds the invented fleet, and `src/words.blood` the names of known tools.

## License

[MIT](LICENSE)
