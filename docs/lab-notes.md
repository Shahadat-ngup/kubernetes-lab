# Lab Notes

Record commands, observations, resource usage, incidents, and decisions here as the platform is built.

## VM baseline

- Date:
- OS and kernel:
- Docker version:
- Available memory:
- Available disk:
- Open ports:

## Decisions

- Initial logging stack: Loki, because the VM has limited memory.
- Initial cluster size: start with one server and one agent, then expand after measuring.
- No credentials are committed to Git.
