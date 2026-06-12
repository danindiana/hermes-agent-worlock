# How-To Guide: Operating Hermes-Agent on Worlock

This document outlines standard CLI operations and verification steps when hosting the Hermes Agent locally.

---

## 1. Operating Flowchart

![How-To Diagram](../diagrams/howto.png)

---

## 2. Command Reference

### Environment Activation
Ensure the Python 3.12 virtual environment is loaded by sourcing the helper script:
```bash
source /home/jeb/bin/v.sh
```

### CLI Subcommands
Run various system integrations and diagnostic tasks:
```bash
./hermes chat
./hermes status
./hermes sessions
./hermes doctor
```

### Model Swapping
Change the active backend model directly in chat or globally:
```bash
/model carnice-9b:latest
```

### Verification Layers
1.  **Request verification**: Ensure the agent builds the request payload correctly for `carnice-9b:latest`.
2.  **Ollama Verification**: Check the actual running GPU process memory:
    ```bash
    ollama ps
    ```
