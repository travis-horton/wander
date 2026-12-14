# wander — what changed, in plain words

Newest first, back to the project's first day.

## December 2026

**wander #46: library updates retry their merge instead of getting stuck** · [PR #46](https://github.com/travis-horton/wander/pull/46) · merged 26.1214.1000 · v1.0.20
- Behind the scenes: the automatic Dependabot merge now retries when another update lands first, so a near-simultaneous pair no longer leaves one waiting by hand.

**wander #45: Bump qs from 6.16.0 to 6.16.2** · [PR #45](https://github.com/travis-horton/wander/pull/45) · merged 26.1214.0933 · v1.0.19
- Behind the scenes: an automatic dependency update — "Bump qs from 6.16.0 to 6.16.2".

**wander #43: Bump serialize-javascript from 7.1.2 to 7.1.5** · [PR #43](https://github.com/travis-horton/wander/pull/43) · merged 26.1214.0928 · v1.0.18
- Behind the scenes: an automatic dependency update — "Bump serialize-javascript from 7.1.2 to 7.1.5".

**wander #44: Bump engine.io from 6.6.11 to 6.6.13** · [PR #44](https://github.com/travis-horton/wander/pull/44) · merged 26.1205.1443 · v1.0.17
- Behind the scenes: an automatic dependency update — "Bump engine.io from 6.6.11 to 6.6.13".

**wander #42: Bump ws, engine.io and socket.io-adapter** · [PR #42](https://github.com/travis-horton/wander/pull/42) · merged 26.1205.1443 · v1.0.16
- Behind the scenes: an automatic dependency update — "Bump ws, engine.io and socket.io-adapter".

**wander #41: Bump body-parser from 1.20.8 to 1.20.9** · [PR #41](https://github.com/travis-horton/wander/pull/41) · merged 26.1205.1443 · v1.0.15
- Behind the scenes: an automatic dependency update — "Bump body-parser from 1.20.8 to 1.20.9".

**wander #40: Bump cross-spawn from 7.0.6 to 7.1.2** · [PR #40](https://github.com/travis-horton/wander/pull/40) · merged 26.1205.1441 · v1.0.14
- Behind the scenes: an automatic dependency update — "Bump cross-spawn from 7.0.6 to 7.1.2".

## October 2026

**wander #39: the change log keeper, refreshed (current checkout step)** · [PR #39](https://github.com/travis-horton/wander/pull/39) · merged 26.1017.1355 · v1.0.13
- Behind the scenes: the automatic job that writes this change log now uses version 7 of GitHub's checkout step instead of version 4, and passes what it saves to GitHub as a list rather than one long line of text. The entries it writes, their version numbers and their tags are the same as before.

**wander #38: Dependabot's updates merge themselves** · [PR #38](https://github.com/travis-horton/wander/pull/38) · merged 26.1016.1117 · v1.0.12
- Behind the scenes: a new automatic job merges each library update from Dependabot as soon as it opens, then asks the change-log job to record it, so the updates keep landing without anyone clicking merge.

**wander #29: Bump form-data and jest** · [PR #29](https://github.com/travis-horton/wander/pull/29) · merged 26.1016.1035 · v1.0.11
- Behind the scenes: an automatic dependency update — "Bump form-data and jest".

**wander #37: Bump tough-cookie and jest** · [PR #37](https://github.com/travis-horton/wander/pull/37) · merged 26.1016.1034 · v1.0.10
- Behind the scenes: an automatic dependency update — "Bump tough-cookie and jest".

**wander #28: Bump uuid and jest** · [PR #28](https://github.com/travis-horton/wander/pull/28) · merged 26.1016.1034 · v1.0.9
- Behind the scenes: an automatic dependency update — "Bump uuid and jest".

**wander #31: Bump minimatch from 3.0.4 to 3.1.5** · [PR #31](https://github.com/travis-horton/wander/pull/31) · merged 26.1016.1032 · v1.0.8
- Behind the scenes: an automatic dependency update — "Bump minimatch from 3.0.4 to 3.1.5".

**wander #27: Bump tmp, eslint and eslint-config-airbnb-base** · [PR #27](https://github.com/travis-horton/wander/pull/27) · merged 26.1016.1030 · v1.0.7
- Behind the scenes: an automatic dependency update — "Bump tmp, eslint and eslint-config-airbnb-base".

**wander #23: Bump debug and socket.io** · [PR #23](https://github.com/travis-horton/wander/pull/23) · merged 26.1016.1001 · v1.0.6
- Behind the scenes: an automatic dependency update — "Bump debug and socket.io".

**wander #25: Bump js-yaml from 3.13.1 to 3.15.2** · [PR #25](https://github.com/travis-horton/wander/pull/25) · merged 26.1016.0956 · v1.0.5
- Behind the scenes: an automatic dependency update — "Bump js-yaml from 3.13.1 to 3.15.2".

**wander #24: Bump brace-expansion from 1.1.11 to 1.1.21** · [PR #24](https://github.com/travis-horton/wander/pull/24) · merged 26.1016.0956 · v1.0.4
- Behind the scenes: an automatic dependency update — "Bump brace-expansion from 1.1.11 to 1.1.21".

**wander #22: Bump serialize-javascript and mocha** · [PR #22](https://github.com/travis-horton/wander/pull/22) · merged 26.1016.0955 · v1.0.3
- Behind the scenes: an automatic dependency update — "Bump serialize-javascript and mocha".

**wander #26: the change log catches up on entries it missed** · [PR #26](https://github.com/travis-horton/wander/pull/26) · merged 26.1015.0728 · v1.0.2
- Behind the scenes: the robot that writes this file after each change now also writes in any earlier finished change it missed, oldest first, with a "recorded late" note when it is more than an hour late. If GitHub won't answer one of its lookups, it skips only that one, records the newest change anyway, and fills the gap on a later run.

**wander #21: the project's past, written down** · [PR #21](https://github.com/travis-horton/wander/pull/21) · merged 26.1010.1210 · v1.0.1
- Behind the scenes: the history file now covers every change from the project's first day (20.0207), not only those since 26.1010, numbered 0.1.0 through v0.1.9 so today's entry stays 1.0.0.

**wander #20: security updates for the borrowed building blocks, in one go** · [PR #20](https://github.com/travis-horton/wander/pull/20) · merged 26.1010.1150 · v1.0.0
- Behind the scenes: brought 17 borrowed building blocks (the web server, the live-connection library, the test runner and 14 smaller pieces they rely on) up to their makers' patched versions, replacing 15 separate automatic update requests. Known security warnings drop from 75 to 61; the game page and its live connection load the same as before.
  Behind the scenes: the project now keeps a plain-language history that adds an entry by itself each time a change is merged.

## April 2021

**Automatic security update: y18n** · [PR #4](https://github.com/travis-horton/wander/pull/4) · merged 21.0401.0935 · v0.1.9
- Behind the scenes: accepted an automatic update of y18n, a small piece the test tool relies on, from 4.0.0 to 4.0.1, which fixes a known security problem.

**Automatic security update: socket.io** · [PR #3](https://github.com/travis-horton/wander/pull/3) · merged 21.0401.0935 · v0.1.8
- Behind the scenes: accepted an automatic update of socket.io, the live-connection library meant to link players' browsers to the server (not yet wired into the game), from 2.3.0 to 2.4.0, which fixes a known security problem.

**Automatic security update: lodash** · [PR #2](https://github.com/travis-horton/wander/pull/2) · merged 21.0401.0934 · v0.1.7
- Behind the scenes: accepted an automatic update of lodash, a helper library several of the tools rely on, from 4.17.15 to 4.17.19, which fixes a known security problem.

**Automatic security update: acorn** · [PR #1](https://github.com/travis-horton/wander/pull/1) · merged 21.0401.0934 · v0.1.6
- Behind the scenes: accepted an automatic update of acorn, a code reader the test and style tools rely on, from 6.4.0 to 6.4.1, which fixes a known security problem.

## November 2020

**Runs in a Docker container** · [commit](https://github.com/travis-horton/wander/commit/c614825) · merged 20.1112.2210 · v0.1.5
- New: instructions for Docker, so the game's server can run inside a sealed container with its own copy of Node (version 13.12) and answer on the standard web port.
  Behind the scenes: brought back the test file removed on 20.0223, with its two checks (that the test tool runs at all, and that adding two arrows of movement gives the right result).

## April 2020

**Building blocks updated** · [commit](https://github.com/travis-horton/wander/commit/96f2cce) · merged 20.0427.0840 · v0.1.4
- Behind the scenes: moved the web server library (Express), the live-connection library (socket.io), and the test and code-style tools to their newest minor versions. Nothing in the game changed.

## February 2020

**Test notes** · [commit](https://github.com/travis-horton/wander/commit/f69789f) · merged 20.0223.1721 · v0.1.3
- Behind the scenes: the README gained a reminder to use jest-babel to get the test tool working, the test tool was told to look at the newer kind of code file too, and the test file was removed while you looked for a setup that worked. (Later restored on 20.1112.)

**Getting the tests to run** · [commit](https://github.com/travis-horton/wander/commit/f58be9f) · merged 20.0216.1020 · v0.1.2
- Behind the scenes: renamed the game's code files to the older, more common kind so the test tool could read them (the page loads them under their new names and plays the same), and added a test file with two checks: that the test tool runs at all, and that adding two arrows of movement gives the right result.

**Housekeeping and a first try at tests** · [commits](https://github.com/travis-horton/wander/commits/master?since=2020-02-14&until=2020-02-14) · merged 20.0214.2019 · v0.1.1
- **[Test tool setup](https://github.com/travis-horton/wander/commit/dfff9bc)** · merged 20.0214.2019
  Behind the scenes: moved the test tool (Jest) to a newer version, added a second test tool (Mocha) to try, created Jest's default settings file, and removed the first test file, which couldn't run yet.
- **[Files git leaves out](https://github.com/travis-horton/wander/commit/c266c96)** · merged 20.0214.1508
  Behind the scenes: the list of files git ignores grew to cover logs, npm's cache, the test tool's settings, and private settings files.

**The game begins** · [commits](https://github.com/travis-horton/wander/commits/master?since=2020-02-07&until=2020-02-07) · merged 20.0207.1844 · v0.1.0
- **[The first playable sketch](https://github.com/travis-horton/wander/commit/b92435b)** · merged 20.0207.1843
  New: Wander, your RPG idea, described in the README as "you and a group roam the internet and fight html elements", starts with a basic RPG. A small web server shows a square play area; you choose warrior, wizard or healer, then move with the arrow keys or W, A, S, D (Q and E step sideways). Space and 1 use your class's two abilities (sword swing and shield, fireball and teleport, or heal and drain), walking off an edge takes you to the next screen, and a side panel shows your health, abilities, screen and cooldown.
  Behind the scenes: the first test, which checks that adding two arrows of movement gives the right result, and a code-style checker.
- **[Old versions archived, then removed](https://github.com/travis-horton/wander/commit/09dbac5)** · merged 20.0207.1844
  Behind the scenes: the first commit also carried three older versions of the game from before you used git (a first version with its own live-connection server, a canvas version, and an attempt to rebuild it with React), kept in an archive folder. A minute later the folder was removed, since git now keeps the history; the old versions can still be found in that first commit ([b92435b](https://github.com/travis-horton/wander/commit/b92435b)).
