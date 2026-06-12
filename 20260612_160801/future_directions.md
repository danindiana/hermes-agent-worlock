# Future Directions & Deployment Hardening

This document lists future directions and hardening efforts for the local `worlock` deployment of the Hermes Agent.

---

## 1. Hardening Roadmap

![Future Directions Diagram](../diagrams/future_directions.png)

---

## 2. Hardening Measures

1.  **Pin Python explicitly**: Change the `./hermes` shebang to `/home/jeb/hermes-agent/.venv/bin/python` to prevent ambient interpreter issues.
2.  **Makefile Bootstrap**: Implement standard targets (`make setup`, `make run`) for repeatable setups.
3.  **Choose Extras Deliberately**: Selectively install packages like `[voice]` or `[messaging]` instead of bulk installing all dependencies.
4.  **Keep Fork Synced**: Fetch upstream regularly and merge changes back to the private fork.
5.  **Reproducibility**: Maintain a pinned `requirements.lock.txt` generated from `pip freeze`.
6.  **CI Smoke Tests**: Automate code imports and dependency validation.
7.  **Observability**: Integrate logs with host monitoring setups like Netdata.
