# NexoraAgent

**A lightweight Python agent for Linux hosts managed by Nexora.**

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Target-Linux-FCC624?logo=linux&logoColor=black)](https://www.kernel.org/)
[![License](https://img.shields.io/badge/License-MIT-64748B)](LICENSE)

[Project home](https://github.com/kapusta123b/Nexora) · [Backend](https://github.com/kapusta123b/NexoraBackend) · [Desktop](https://github.com/kapusta123b/NexoraDesktop)

NexoraAgent runs on a monitored machine. It collects telemetry and hardware information, sends heartbeats to NexoraBackend, polls for queued commands, validates each command payload locally, executes a registered handler and reports the result.

The agent initiates outbound HTTP requests; it does not run an inbound listener. This allows the normal polling model to work on hosts behind NAT or a firewall without opening an agent-side port.

## Responsibilities and features

### Telemetry

The heartbeat collector reports:

- CPU utilization and related CPU metrics;
- memory and swap usage;
- storage usage and I/O-related measurements;
- network interface counters and traffic data;
- thermal readings when supported sensors are exposed;
- host uptime.

The default heartbeat interval is **5 seconds**. Collection is best-effort: hardware, kernel and permission differences can result in missing metrics.

### Hardware discovery

During registration/setup, the agent gathers a structured host inventory:

- CPU model, architecture, core/thread counts, frequency and cache details;
- GPU devices, with NVIDIA VRAM and driver details when `nvidia-smi` is available;
- total system memory;
- motherboard and BIOS identifiers exposed through Linux sysfs;
- block devices and storage capacity;
- physical network adapters and link state.

The collector uses Linux sources such as `/sys`, `lscpu`, `lspci`, `lsblk`, `psutil` and optionally `nvidia-smi`. Missing utilities or restricted permissions reduce the amount of information returned; they do not imply that the host has no such device.

### Registered command execution

The agent contains **81 predefined command definitions** across 11 populated categories:

| Category | Commands | Examples |
| --- | ---: | --- |
| Docker | 18 | Containers, logs, stats, inspect and lifecycle |
| Docker Images | 4 | List, inspect, history and pull |
| Docker Networks | 2 | List and inspect |
| Docker Volumes | 2 | List and inspect |
| Docker Compose | 3 | Services, containers and logs |
| System | 12 | OS, uptime, CPU, memory, disk and kernel information |
| Processes | 4 | Process list, details, threads and tree |
| Services | 9 | `systemd` status, logs, start, stop and restart |
| Network | 11 | Interfaces, routes, sockets, DNS and ping |
| Storage | 7 | Filesystems, block devices, mounts, swap and disk usage |
| Diagnostics | 9 | Journal errors, boot status, failed units and time synchronization |
| **Total** | **81** | `Custom` is reserved and currently empty |

Each command is registered by a stable machine-readable ID. Its definition can describe typed fields, required values, defaults, ranges, patterns, risk level and timeout. Shared validators handle common input checks; Docker and system commands also have specialized validation.

The executor receives an argument list and calls `subprocess.run(..., shell=False)`. Command execution is moved to worker threads with `asyncio.to_thread`, so a long-running operation does not block the heartbeat loop. Output is bounded before it is sent back to the backend.

Risk labels and confirmation fields reduce accidental operations; **they are not access control**. A compromised backend, stolen agent token or over-privileged service account can still have serious consequences.

The Desktop repository currently keeps a parallel command-metadata map for building its forms. Until command capabilities are served centrally by the API, changes to command IDs, fields, labels or risk metadata must be coordinated between NexoraAgent and NexoraDesktop. The agent-side handler registry and validators remain authoritative for what can actually execute.

## How the agent works

```mermaid
flowchart TD
    Start[Agent starts] --> Config[Load local configuration]
    Config --> Parallel[Run asyncio tasks]
    Parallel --> Heartbeat[Collect metrics and uptime]
    Parallel --> Poll[Poll pending commands]
    Poll --> Validate[Resolve command ID and validate payload]
    Validate --> Execute[Run registered handler]
    Execute --> Result[Submit status, output and errors]
    Heartbeat --> API[NexoraBackend REST API]
    Result --> API
```

Default timing:

| Loop | Default interval | Setting |
| --- | ---: | --- |
| Heartbeat / metrics | 5 seconds | `NEXORA_HEARTBEAT_INTERVAL` |
| Pending command polling | 2 seconds | `NEXORA_COMMAND_INTERVAL` |

These intervals are configurable in the agent's local `.env` file.

## Requirements

- Linux is the supported target for the full monitoring and command feature set.
- Python 3.12 or newer is recommended for the current source.
- `python3-venv` (or the distribution package that provides `venv`) for an isolated environment.
- Network access from the agent host to the NexoraBackend API.
- Docker CLI and permission to access the Docker daemon for Docker-related operations.
- `systemd` and `journalctl` for service and journal commands.
- `lscpu`, `lspci`, `lsblk`, `iproute2` and related system utilities for the corresponding discovery/inspection features. `nvidia-smi` is optional and only relevant to supported NVIDIA hosts.

The installer script does not provision every optional host utility. Install only the tools required for the capabilities you intend to use.

## Run from source

The standalone repository is the source of the agent code. For a development installation:

### 1. Clone and create a virtual environment

```bash
git clone https://github.com/kapusta123b/NexoraAgent.git
cd NexoraAgent

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 2. Bootstrap the local configuration

The current setup flow reads its configuration object before displaying the interactive prompts. On a clean checkout, seed the required keys first:

```bash
cat > .env <<'ENV_VARS'
NEXORA_API_URL=https://your-backend.example.com/api/v1/
NEXORA_AGENT_ID=0
NEXORA_TOKEN=bootstrap-placeholder
NEXORA_HEARTBEAT_INTERVAL=5
NEXORA_COMMAND_INTERVAL=2
ENV_VARS

chmod 600 .env
```

`NEXORA_API_URL` must point to the API root and include `/api/v1/`. The placeholder ID and token are bootstrap values only. They are replaced by the values returned by the registration endpoint during setup.

Run the interactive registration:

```bash
python main.py setup
```

The setup flow asks for the API URL and machine display name, registers the host, saves the returned agent ID/token, and submits the hardware inventory. The configuration writer sets the `.env` file mode to `0600`.

### 3. Start the agent

```bash
python main.py run
```

Press `Ctrl+C` to stop the foreground process.

The agent loads the following settings:

| Variable | Purpose | Default |
| --- | --- | ---: |
| `NEXORA_API_URL` | Backend API URL, including `/api/v1/` | Required |
| `NEXORA_AGENT_ID` | Registered agent ID | Required |
| `NEXORA_TOKEN` | Agent bearer token | Required |
| `NEXORA_HEARTBEAT_INTERVAL` | Heartbeat interval in seconds | `5` |
| `NEXORA_COMMAND_INTERVAL` | Command polling interval in seconds | `2` |

Never commit `.env`, share an agent token in logs or screenshots, or reuse the same agent credentials on multiple machines.

## Installer status

`install.sh` is present, but it is **still a legacy monorepo installer**: its current source points to the old `NexoraControl` repository and sparse-checks out the former `agent/` directory. It has not yet been migrated to install directly from the standalone `NexoraAgent` repository. Do not treat it as the final standalone installation path until that script is updated and tested.

The legacy script creates a dedicated `nexora-agent` system account, installs files under `/opt/nexora-agent`, creates a virtual environment and registers a `systemd` service. Those behaviors are useful design references, but the repository URL and bootstrap flow need to be updated before relying on it.

## Repository layout

```text
NexoraAgent/
├── api/             # Async HTTP client for the backend
├── bootstrap/       # Interactive registration and local configuration
├── commands/
│   ├── docker/      # Docker, images, networks, volumes and Compose handlers
│   ├── system/      # System, process, service, network, storage and diagnostics
│   ├── validators/  # Shared and command-specific payload validation
│   ├── catalog.py   # Command schemas and metadata
│   ├── parser.py    # Resolve, validate, execute and report commands
│   └── executor.py  # Bounded subprocess execution
├── config/          # Agent runtime settings
├── loops/           # Heartbeat and command polling loops
├── services/        # Hardware parser and metric collectors
├── install.sh       # Legacy installer; see note above
├── main.py
└── requirements.txt
```

## Security model: current state

The current agent sends an `Authorization: Bearer ...` header using a per-agent UUID token received during registration. The token is stored in the local `.env` file. This is the current implementation, **not the target security design**.

The planned direction is individual agent keypairs and client certificates with mutual TLS, a short-lived enrollment process, certificate renewal and revocation. These features are not implemented in the current repository. Until they are, use the agent only in controlled development environments and only against a backend whose access is restricted.

Also note that access to the Docker socket or membership in the `docker` group can grant privileges effectively equivalent to root. Do not grant that access casually. Commands that manage services, inspect protected files or change host state may also require additional privileges and can fail when the agent runs as an unprivileged user.

## License

MIT. See [LICENSE](LICENSE).
