## Howdy y'all

I'm Nico — Lead Software Engineer at [@Resideo](https://github.com/resideo), based in Austin.

Been building software for over twenty years now. Started with PHP and MySQL back in '05, picked up iOS development early on, and it stuck. Spent time at Match, Shyp, Synack, and American Airlines before landing at Resideo, where I lead mobile engineering. Most of my work these days is in Flutter — and lately, in Dart everywhere else too.

### 2026, the recap

In January this page said I was "building digital circuses and assembling troupes of clowns. I mean agentic workflows." That was the whole plan. By December, an orchestrator written in Dart was building and merging more than half of its own changes. It took five versions to get there.

**Version one: the circus (January).** A cast of named agents on [OpenClaw](https://github.com/openclaw/openclaw), still called Clawdbot that week, with an agent named Chad coordinating. Within days it had a Go daemon, a web dashboard, and a README that needed a section on which parts actually worked. In March I deleted all of it.

**Version two: three skills (March).** One to plan, one to supervise, one to build, connected by nothing but [beads](https://github.com/gastownhall/beads). It lasted two weeks and taught me that agents skip prose. Scripts don't get skipped.

**Version three: factoryskills (April to June).** A Go CLI that enforced a lifecycle, later a [Gas City](https://github.com/gastownhall/gascity) pack. This is where the committee of critics showed up, and some version of it has reviewed the work ever since. It's also where I kept rebuilding the same state machine, until I worked out why: I was treating beads as Jira for agents. They're closer to RAM for agents, pointers to objects with edges between them.

**Version four: [the_grid](https://github.com/memento-engineering/the_grid) (June to October).** All Dart, and the start of [memento.engineering](https://github.com/memento-engineering). It began as a port of Gas City's reconciler, which worked but felt procedural. So I deleted 40,000 lines of port and made the running system a reconciled tree, the way Flutter treats widgets: **mount = spawn, unmount = kill**. That idea held up. Storing every step of every run as a bead did not. In August I found a 24-day-old database at 17 GB, and about 80% of its commits were twelve stuck steps retrying.

**Version five: grid (October to now).** A rewrite that treats the_grid as a spec, not a source. Work lives in beads, and what a run does at machine speed lives somewhere else. I started it October 4, and on October 13 it landed its first change to itself, with me standing over it. It has now merged more than 300 of its own pull requests, plus about 165 across six other repos. Specs get reviewed before anything is built, and critics return findings by severity instead of letter grades.

Along the way, Leonard started in May so agents could use the apps they were writing. Butane, a Bluetooth plugin I'd begun in 2023, finally shipped in July. And December went partly to proof: [dafny_dart](https://github.com/memento-engineering/dafny_dart) turns verified [Dafny](https://dafny.org) into plain Dart, and the citation graph inside `decisions` already runs on code it generated.

### The year in numbers

- **~3,350** commits on `main` across the org and Butane, about four in five written or co-written by agents
- **~2,300** pull requests merged
- **~5,000** beads tracked across thirteen work graphs, **~89%** closed
- **48** packages on pub.dev, up from zero in January. Sixteen belong to the first grid, which is now archived
- **5** orchestrators, four of them retired

### Where it all landed

Apps are built in Flutter. Leonard drives and debugs the apps. Leonard files bugs as beads into the grid. The grid builds everything.

| Repo | What it is |
|------|------------|
| [genesis](https://github.com/memento-engineering/genesis) | The substrate. Flutter's element model extracted to pure Dart: a `Component` → `Element` keyed-reconcile engine that runs on a bare VM, with a terminal renderer, the A2UI wire, and lints on top. |
| [leonard](https://github.com/memento-engineering/lenny) | An agent harness that drives a real running program. It taps, types, scrolls, and looks the way a person would, but waits for the frame to settle first. It started with Flutter apps and now also drives tmux, native mobile, and macOS. |
| grid | The orchestrator. It reconciles a graph of beads into supervised agents that specify, build, review, and land the work, each in its own git worktree. Still private. |
| [decisions](https://github.com/memento-engineering/decisions) | A decision register as a **citation graph with force**, not a folder of documents. It's plain markdown that degrades to grep, with a CLI you can `brew install memento-engineering/tap/decisions`. |
| [butcher](https://github.com/memento-engineering/butcher) | Mutation testing for Dart: break the source on purpose and see whether the tests notice. A fork of Ricardo Boss's [radioactive_dart](https://github.com/ricardoboss/radioactive_dart). |
| [dafny_dart](https://github.com/memento-engineering/dafny_dart) | A Dart backend for Dafny. Prove a piece of logic once, then use it as ordinary Dart, Flutter web included. Early: it's days old. |
| [beads_dart](https://github.com/memento-engineering/beads_dart) | Dart clients for beads stores and the controllers that drive them. |
| [the_grid](https://github.com/memento-engineering/the_grid) · [power_station](https://github.com/memento-engineering/power_station) · [space_station](https://github.com/memento-engineering/space_station) | The first grid, its asset packs, and memento's station. Archived in October, still worth reading. |

**[Butane](https://github.com/nicholasspencer/butane_flutter) 🔥**

A federated Flutter Bluetooth Low Energy plugin, with central *and* peripheral roles on iOS, macOS, Linux, and Android. It went from unpublished to **0.2.0** this year, and October's release was mostly the bugs you only find on real radios. Windows is still on the bench, waiting for me to want it badly enough.

The part I actually enjoy is how it gets tested. In a cross-device "burn," a grid station leases real hardware and launches an app on each of two machines, then Leonard drives both through a 15-step scenario while the screens record. One real radio stack against another catches things a mock never will.

**Local inference on Apple Silicon**

**swift-infer** serves several model backends behind one OpenAI-compatible API. It started the year as a project and ended it as plumbing: it sits behind Leonard's model provider, and as of last week grid can hand some of its read-only jobs to a model running at home. The catalog is on Qwen 3.8 and Qwen 4 these days.

---

*Last updated: December 28, 2026*
