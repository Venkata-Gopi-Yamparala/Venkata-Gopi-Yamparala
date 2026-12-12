# Venkata Gopi Yamparala

I’m a cybersecurity systems engineer at [StepSecurity](https://www.stepsecurity.io/). I work on software supply chain security, with a focus on the machines that build and test code in GitHub Actions.

I’m especially interested in what happens when a build job moves into a virtual machine, which settings should survive between jobs, and how to make those behaviors easy to test.

## Selected work

- **[Keeping agent settings intact on Linux runners](https://github.com/step-security/gha-runner-job-hooks/pull/13)** · I fixed a bug that caused a runner to lose configuration settings between jobs. The merged change updates only the fields that belong to the current job.
- **[Runtime security inside Kata and Nitro runner pods](https://www.stepsecurity.io/blog/harden-runner-brings-runtime-security-inside-kata-and-nitro-runner-pods)** · I wrote about how to monitor a build job when it runs inside a virtual machine.

## Research interests

When a network connection fails, how can we tell whether a security policy blocked it or the service was unavailable? I’m exploring how observations from both ends of a connection can help answer that question.

I’d be happy to connect with people working on systems security, open-source tooling, and reproducible research.

[Connect with me on LinkedIn](https://www.linkedin.com/in/venkata-gopi-yamparala/)
