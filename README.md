## Howdy y'all

I'm Nico — Lead Software Engineer at [@Resideo](https://github.com/resideo), based in Austin.

Been building software for over twenty years now. Started with PHP and MySQL back in '05, picked up iOS development early on, and it stuck. Spent time at Match, Shyp, Synack, and American Airlines before landing at Resideo, where I lead mobile engineering. Most of my work these days is in Flutter — and lately, in Dart everywhere else too.

### 2026, the recap

In January this page said I was "building digital circuses and assembling troupes of clowns. I mean agentic workflows." That was the whole plan. By December, an orchestrator written in Dart was building and merging more than half of its own changes. It took about four rebuilds to get there.

**Winter: the circus.** It started with [OpenClaw](https://github.com/openclaw/openclaw) (still called Clawdbot that week), then [Gas Town](https://github.com/gastownhall/gastown) and [Beads](https://github.com/gastownhall/beads), and a swarm of agents with job titles like mayor, deacon, and polecat. In February I counted 55 commits. The swarm didn't stick. Beads did: every version since has tracked its work there. In March I started **swift-infer**, so some of the models could run at home.

**Spring: the factory.** The swarm became a loop: discover, specify, committee, build, review, merge. It ran first on a custom Go controller, then as a [Gas City](https://github.com/gastownhall/gascity) pack. Leonard started in May, because agents that write apps need a way to use them. In June, Chad, the agent who used to keep this README current, was put on ice.

**Summer: all Dart.** On June 11 I started [genesis](https://github.com/memento-engineering/genesis) and [the_grid](https://github.com/memento-engineering/the_grid), and [memento.engineering](https://github.com/memento-engineering) became the home for all of it. The idea was to treat a running system of agents as a reconciled tree, the way Flutter treats widgets: **mount = spawn, unmount = kill**. The first packages reached pub.dev four days later. Butane, a Bluetooth plugin I'd started in 2023, finally shipped at the end of July.

**Fall: the rewrite.** the_grid worked. It ran the org from July to October, and it had grown too big for a proof of concept with one operator. So I froze it and started **grid** on October 4, built on what the first one proved. Nine days later grid landed its first change to itself.

**December: closing the loop.** grid has now merged more than 300 of its own pull requests and about 165 more across six other repos. It also got pickier: a spec is reviewed before anything is built, critics return findings by severity instead of letter grades, and each pull request gets a note on how it got through review. The other December project was proof. [dafny_dart](https://github.com/memento-engineering/dafny_dart) turns verified [Dafny](https://dafny.org) into plain Dart, and the citation graph inside `decisions` already runs on code it generated.

### The year in numbers

- **~3,350** commits on `main` across the org and Butane, about four in five written or co-written by agents
- **~2,300** pull requests merged
- **~5,000** beads tracked across thirteen work graphs
- **48** packages on pub.dev, up from zero in January. Sixteen belong to the first grid, which is now archived
- **1** orchestrator retired by its own replacement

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
