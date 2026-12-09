# Jon Belinfante

I build tools and teaching aids that make modern software engineering more repeatable and easier to check. Each project below is public, and each has its own README.

## Projects

### [deterministic-standards-checker](https://github.com/JonBelinfante/deterministic-standards-checker)

**Version:** Bash, Docker Compose and Dockerfile checkers 1.1.0. Python checker 1.1.0. [README](https://github.com/JonBelinfante/deterministic-standards-checker/blob/main/README.md)

**What it does.** Four checkers judge whether Bash scripts, Docker Compose files, Dockerfiles and Python files are written to a house standard. There are 454 rules. Each failure names the rule behind it and says how to fix it. A checker never runs the code it reads.

**Why it exists.** Code review and AI-written code vary from one run to the next. Here the same input always gives the same pass or fail, so a standard can be enforced the same way every time and by anyone.

**Benefit.** A team can state what good looks like, check it automatically and show why a file failed. Each checker is one file with a checksum you can verify, and each also comes as a Claude Code plugin.

### [python_code_coverage_check](https://github.com/JonBelinfante/python_code_coverage_check) (covtrace)

**Version:** 1.2.0. [README](https://github.com/JonBelinfante/python_code_coverage_check/blob/main/README.md)

**What it does.** It checks line and branch coverage of Python code that is tested with `unittest`. It lists the lines that did not run and the branches that were not taken, and it exits with an error if there are any.

**Why it exists.** I wanted a coverage gate for releases that gives the same report for the same code and tests, and that needs nothing installed beyond Python. It is the tool behind the 100 per cent coverage of the checkers above.

**Benefit.** A release can be blocked mechanically when any code is untested. It is one file with a checksum you can verify, and it also comes as a Claude Code plugin.

### [markdown-utilities](https://github.com/JonBelinfante/markdown-utilities)

**Version:** 1.1.0. [README](https://github.com/JonBelinfante/markdown-utilities/blob/main/README.md)

**What it does.** It adds or refreshes a table of contents in a Markdown file.

**Why it exists.** A contents list written by hand goes out of date as soon as a heading changes. This keeps it correct with one command.

**Benefit.** Long documents stay easy to navigate. It needs only the Python standard library, and it comes as a single file with a checksum you can verify and as a Claude Code plugin.

### [backbone-resilience](https://github.com/JonBelinfante/backbone-resilience)

**Version:** No numbered release. The repository is archived and read-only. [README](https://github.com/JonBelinfante/backbone-resilience/blob/main/README.md)

**What it does.** It is a teaching aid for high availability and recovery in PostgreSQL. It has runnable tests that break a database pair on purpose, with measured recovery point and recovery time figures, a learning path and a command reference.

**Why it exists.** Most material on high availability describes designs. This shows the cost and the evidence: what each guarantee costs, where failure detection spends its time and where the dangerous gaps are.

**Benefit.** Platform and database engineers can learn from, review or teach resilient designs using results they can reproduce. It is paused until I have time to build the next features, and you are welcome to read, clone and fork it.

## Feedback

Feedback is welcome in Issues and Discussions on the first three projects. Changes are not accepted, but you are welcome to clone and fork them.
