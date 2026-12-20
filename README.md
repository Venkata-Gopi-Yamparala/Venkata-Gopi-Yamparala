# Venkata Gopi Yamparala

I’m a cybersecurity systems engineer at [StepSecurity](https://www.stepsecurity.io/). I work on software supply chain security, with a focus on the machines that build and test code in GitHub Actions.

I’m especially interested in what happens when a build job moves into a virtual machine, which settings should survive between jobs, and how to make those behaviors easy to test.

## Selected work

**[Shirudo · Tracking down a macOS bug in the license checker](https://github.com/shirudo-dev/shirudo/issues/528)**

I traced five failing tests to a `realpath` option that macOS doesn't support and reported the bug with steps to reproduce it. With a local patch, all 18 tests passed on both macOS and emulated Ubuntu, including eight new regression cases.

**[busfactor · Open-source dependency risk CLI](https://github.com/Yamparala-Venkata-Gopi/busfactor)**

I built busfactor to examine dependency maintenance risk and software supply chain threat signals. The source and engineering notes are public.

## Research interests

When a network connection fails, how can we tell whether a security policy blocked it or the service was unavailable? I’m exploring how observations from both ends of a connection can help answer that question.

I’d be happy to connect with people working on systems security, open-source tooling, and reproducible research.

[Connect with me on LinkedIn](https://www.linkedin.com/in/venkata-gopi-yamparala/)
