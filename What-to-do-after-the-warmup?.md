As soon as the warmup is over, follow these steps:

### 1. Secure the contest room

- Remove all team members from the contest rooms.
- Ensure that access is controlled and restricted to the organization group only.

### 2. Reset the machines with **Pre-contest**

The `hotconfig` page has a single button that prepares the machines for the official contest. In one shot it:

- **cleans the home directories** (erases everything the teams did during the warmup),
- **locks the screens** (the machines wait for the contest),
- **resets the editor counters**, and
- **enables the firewall**.

Steps:

1. Open the `hotconfig` page (same email as the `configureitor` link).
2. Click **Select all** — or click individual machine cards to pick a subset.
3. Click **Pre-contest**:

![hotconfig — the pre-contest button](img/hotconfig-precontest-button.png)

4. The confirmation explains what will happen and asks you to **type the number of machines** — this action erases the teams' work, so there is no one-click way to trigger it by accident:

![hotconfig — pre-contest confirmation](img/hotconfig-precontest.png)

The screens stay locked until you unlock them shortly before the contest starts (see [[The contest]]).

#### Alternative: doing each step by hand

The individual buttons are still there — **Clean home**, **Lock screen**, **Reset editor counters** — if you prefer to run the steps separately, on all machines or on a subset:

![hotconfig — machines panel](img/hotconfig-overview.png)

And if a specific machine cannot be reached from the panel, you can clean it locally: open a terminal on that machine and run, as the `icpc` user:

```bash
clean-home-now
```

### 3. Distribute materials

- Place three copies of the problem booklets near each team's computer.
- Ensure the booklets remain untouched until the official competition begins.

By following these steps, the competition environment is properly reset and ready for the official contest.
