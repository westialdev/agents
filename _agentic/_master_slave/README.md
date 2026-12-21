# _agentic/_master_slave

**Choose this use case (in addition to `_agentic`) when** the human runs
several sessions at once and wants **one of them to lead all the others**: the
human gives orders to a single session, and every other session takes its work
and its decisions from that one. Recognition signals: "one session in charge of
the rest", "I only want to talk to one of them", "the others should obey it",
"don't prompt me in every terminal".

It is a lighter alternative to `_expert_vs_devs`, not a replacement for it: no
committed files, rounds or audits, just a lead and its followers talking session
to session.

## The schema

```
              the human (in the master's terminal, or a relay it names)
                     │ orders
                     ▼
                 the master ── does the risky steps itself
                │    ▲
     tasks,     │    │ reports, questions,
     answers    ▼    │ refused steps
          slave   slave   slave ...
```

- **One master at a time**, chosen by the human with `/master`.
- **Slaves obey the master fully** and leave every decision to it. They never
  prompt the human.
- **A step refused as risky in a slave goes to the master**, which does it in
  its own session, where the human approves it, or decides on another way. No
  hook and no shared approval file.

## What it provides

Two skills that are slash commands. Each runs only when the human types it:

- `master` (`/master`): makes the session the master.
- `slave` (`/slave <master session name>`): makes the session a slave of the
  named master.

## Usage

1. In the session that should lead, type `/master`. It prints its session name.
2. In every other session, type `/slave <that name>`.
3. From then on, talk only to the master.
